# Drive firmware: rewrite plan

For Claude Code, working in a CubeMX-generated project. The host interface is in `PROTOCOL.md`. If the two files disagree, `PROTOCOL.md` wins.

Sources: TMC4671 datasheet IC V1.3 (19-101065 Rev 1, 02/24), TMC6200 datasheet Rev 1.08, and the project's source copy from 27 August to 1 September 2026, called "old code" here. The firmware running on the bench today is newer than that copy. Page numbers without a chip name refer to the TMC4671 datasheet.

## 0. Rules for Claude Code

Copy this section into `CLAUDE.md`.

1. Work on one milestone (section 12) at a time. Stop at its end, report what was tested and what was not, and wait for the bench result.
2. Own code lives in `App/`. In generated files, edit only between `USER CODE` markers. Never edit the `.ioc`. If a CubeMX setting is wrong, say which one and wait.
3. Register addresses, bit fields and units come from the two datasheets above. Put the page number in a comment. If the V1.3 datasheet does not list a register, do not use it: stop and ask.
4. No `HAL_Delay`, no waiting loops, no `malloc`, no `%f`. Every wait is a deadline checked from the main loop. The only blocking call allowed is one SPI transfer (5 bytes, 2 ms timeout).
5. Only `bridge.c` may write the EN pin, `PWM_SV_CHOP` (0x1A) or `MODE_RAMP_MODE_MOTION` (0x63). Only `state.c` may change the state.
6. All SPI access to the two chips happens in the main loop, never in an interrupt.
7. The old code is read-only reference in `legacy/`. Take values and measured facts from it, not structure. Section 11 lists what must not be copied.
8. `App/` compiles with `-Wall -Wextra -Werror`. Modules marked "host" in section 3 also compile on a PC, and their tests pass before every commit.
9. If something here contradicts a bench measurement, the measurement wins. Update this file in the same commit.

## 1. What the firmware does

- Holds one config, loads it from defaults, the memory IC or the host, and writes it to the TMC4671 and TMC6200 with read-back.
- Calibrates current sensing, finds the rotor angle from the encoder index, and homes if needed.
- Runs torque, velocity, position and open-loop modes, with ramps generated in the MCU.
- Runs a queue of motion segments without help from the host.
- Protects the hardware and reports one clear state.
- Works without a host: at power-on it can load, calibrate and wait in its intended mode.

Not included: step/dir input, reading the encoder over SPI, G-code parsing (the GUI does that), synchronising several drives.

## 2. Hardware and CubeMX

Target: board v2 with STM32G474CEU6. Everything board-specific sits in `bsp.c`, so board v1 (STM32H7RS) stays possible.

Milestone 0 checks the generated project against this list and reports differences:

| Item | Required |
|---|---|
| Drive SPI (TMC4671 + TMC6200) | Mode 3 (CPOL high, second edge), 8 bit, MSB first, software NSS, at most 2 MHz. At 170 MHz, prescaler 128 gives 1.33 MHz |
| Chip select pins | Output, **initial level high** |
| EN pin | Output, **initial level low**, with an external pull-down |
| Second SPI | W5500 and memory IC, both chip selects initially high |
| USB | Device, CDC, full speed |
| Timebase | TIM2, 32 bit, free running at 1 MHz |
| Watchdog | IWDG, about 200 ms |
| ADC | Bus voltage, with DMA or oversampling |
| Inputs | TMC6200 FAULT and TMC4671 STATUS, if routed |
| Stack | At least 4 kB |
| Toolchain | CMake, so Claude Code can build it |

Why 2 MHz: the TMC4671 reads up to 2 MHz without a pause after the address byte (p. 18), the TMC6200 up to 3.5 MHz on its internal clock (TMC6200 p. 20). One 40-bit transfer takes about 30 µs at 1.33 MHz, about 40 µs with overhead.

Wiring this plan relies on: ENI from the MCU, ENO through the safety jumper to DRV_EN. ENI low then switches the gate driver off. **ENI alone is not a safe off:** with ENI low the TMC4671 outputs 50% PWM (p. 53), which shorts the motor windings if the gate driver stays enabled. Check this on any board before the first power test.

## 3. Structure

```
Core/, USB_Device/   generated. main.c calls app_init() once and app_poll() in the loop
App/
  app.c              start-up order, main loop, 1 ms tick
  bsp.c              pins, SPI transfer, time, ADC, reset cause
  tmc4671.c          register read/write, indexed registers, unit conversion
  tmc6200.c          register read/write
  bridge.c           bridge_on(), bridge_off(), bridge_kill()
  state.c            state, flags, transitions, !state events          host
  params.c           parameter table, get, set, checks                 host
  config.c           defaults, checksum, storage format                host
  apply.c            cfg apply: check, register list, write, verify    host (register list)
  proc.c             runs one long command as a step machine
  proc_adc.c         adc test, adc calib
  proc_align.c       open-loop spin, enc align, index search           host (angle maths)
  proc_home.c        homing
  motion.c           velocity and position ramps, queue                host
  supervisor.c       fault checks and warnings                         host (decision logic)
  link.c             receive ring, line assembly, transmit ring
  proto.c            parser, command table, answers, stream, burst     host
  nvm.c              storage driver interface, one file per memory IC
tests/               PC tests with a fake clock and a fake TMC4671/TMC6200 register model
legacy/              old code, read only
docs/                PROTOCOL.md, this file, datasheets
```

`proto.c` and `motion.c` never touch registers. They call functions such as `drive_set_velocity(rpm)`.

### Main loop

```
app_poll():
    link_poll()                 at most one request per pass, push transmit data
    if a 1 ms tick is due:
        motion_tick()           at most 1 SPI transfer
        proc_tick()             at most 4
        supervisor_tick()       at most 3
        telemetry_tick()        at most 6
        refresh the watchdog
```

That is about 560 µs of SPI per millisecond in the worst case. Measure the longest pass and count missed ticks, and expose both as `sys.loop_max` and `sys.tick_miss`. A missed tick is a bug, not a statistic.

A long command is a list of small steps with a deadline each. `proc_tick()` returns running, done or failed. Every exit path, including `stop`, goes through one clean-up function that switches the bridge off and restores the ADC input stage (0x0C) and the angle selection (0x52).

## 4. State machine

States are defined in PROTOCOL.md, section 2. While the bridge is off and nothing is running, the state is **computed** from flags, never set by hand:

```
if fault_latched                                     -> fault
else if not chips_ok                                 -> unconfigured
else if adc_ok and enc_ok and (homed or not required) -> ready
else                                                 -> configured
```

| Flag | Set by | Cleared by |
|---|---|---|
| `chips_ok` | `cfg apply` succeeded | Any `config` parameter changed, `cfg defaults`, `cfg load`, `reg write`, any fault |
| `adc_ok` | `adc calib` succeeded | `chips_ok` cleared |
| `enc_ok` | Rotor angle found | `chips_ok` cleared, encoder slip |
| `homed` | Homing succeeded | `enc_ok` cleared |

| From | Trigger | To |
|---|---|---|
| reset | start-up | `unconfigured` |
| `unconfigured`, `configured`, `ready` | `cfg apply` succeeds | `configured` |
| | `cfg apply` fails | `unconfigured` |
| `configured`, `ready` | `adc test`, `adc calib`, `enc align`, `arm`, `home` | `calibrating` |
| `calibrating` | done, failed or `stop` | computed |
| `ready` | `run` | `running` |
| `configured`, `ready` | `run openloop`, if `adc_ok` | `running` |
| `running` | `stop`, or `stop ramp` finished | computed |
| any | supervisor trips | `fault` |
| `fault` | `fault clear` and `cfg apply` succeeds | `configured` |

Rules that must always hold, each with a host test:

- The bridge is on only in `running`, and in `calibrating` during the steps `spinup`, `index`, `measure` and `home`.
- There is no path from reset to `running` without a `run` command.
- `unconfigured` means EN is low.
- Every state change sends exactly one `!state`.
- States are never compared with `<` or `>`.

### Bridge functions

- `bridge_off()`: mode 0 and `PWM_SV_CHOP` = 0 (all six FETs off, p. 87). EN stays high, because a low DRV_EN would clear the fault flags of the TMC6200.
- `bridge_kill()`: EN low by direct register write first, then the same SPI writes, ignoring errors. For faults. Safe to call from `HardFault_Handler`, `NMI_Handler` and `Error_Handler`, where only the pin write is done.
- `bridge_on(mode)`: the only way to switch on, see 5.5. Refuses while `sto` = 1 (`safety jumper open`) or, with a calibrated reading, while the bus is outside its limits.

## 5. Procedures

### 5.1 `cfg apply`

1. EN low.
2. Check the RAM config (below). On failure answer `err config` and write nothing.
3. TMC4671: ID (0x00) must be 0x34363731. Version must be 0x00010003, anything else is a warning.
4. TMC6200: version in IOIN (0x04) bits 31:24 must be 0x10.
5. TMC4671, in this order:
   1. Off: 0x1A = 0, 0x63 = 0. Targets and offsets 0x21, 0x24, 0x64, 0x65, 0x66, 0x67 = 0. STEP_WIDTH (0x78) = 0.
   2. PWM and motor: 0x17, 0x18, 0x19, 0x1B.
   3. ADC: 0x04 to 0x07, 0x0A, 0x0C. Scale in 0x08 and 0x09 with **offset 32768**, not 0, until `adc calib` has run.
   4. Encoder: 0x25, 0x26, 0x29 = 0. Selection: 0x50, 0x51 = 9, 0x52 = 2 (open loop).
   5. Gains 0x54, 0x56, 0x58, 0x5A. Limits 0x5D, 0x5E, 0x60, 0x61, 0x62. Filters through 0x4E/0x4D. Brake 0x75.
6. TMC6200: GCONF (0x00) first, because the chip starts in single-line mode (TMC6200 p. 6). Then SHORT_CONF (0x09) and DRV_CONF (0x0A).
7. Read back every register written and compare through a mask. In 0x0C, bits 10, 14 and 18 are fixed to 1 (p. 30), so leave them out.
8. EN high, wait 20 ms. IOIN bit 6 shows DRV_EN: if it is 0, set `sto=1` and stop here without an error.
9. Clear GSTAT (0x01) by writing 1s, read it again, and require 0. The reset flag clears only while DRV_EN is high (TMC6200 p. 22), so repeat steps 8 and 9 when the safety jumper closes.

Derived values, never entered by hand:

| Value | Formula | At the defaults |
|---|---|---|
| PWM_MAXCNT (0x18) | 100 MHz / f − 1. **12-bit field on V1.3**, so f is at least 24.42 kHz | 3999 |
| MDEC A and B (0x07) | t_PWM / (3 × 40 ns) − 2, rounded (p. 34) | 331 |
| Dead time (0x19) | ns / 10, high and low side equal | 50 |
| ADC scale (0x08, 0x09) | 256000 / (shunt Ω × gain × 13107), sign from `board.i_invert`. Gives 1 mA per LSB | −195 at 10 mΩ, gain 10 |
| Velocity in chip units | rpm × pole pairs if `vel.src` = 3, rpm if 9. The same conversion for target, limit and actual | |

Checks before anything is written:

- `torque.limit` × shunt × gain is at most 1250 mV (linear range of the ADC, p. 38). `torque.limit` × shunt is inside the amplifier input range for that gain and VOFS (TMC6200 p. 39).
- `enc.cpr` / 4 × `vel.max` / 60 is at most 1.2 MHz. The chip limit is 2 MHz per channel (p. 138). 40000 counts at 6000 rpm gives 1.0 MHz.
- `ol.current` is at most `torque.limit`.
- `ol.speed` × pole pairs is at most 3000 rpm, so angle differences stay unambiguous at 5 ms sampling.
- `vbus.min` < `vbus.max` ≤ 60 V, `pos.min` < `pos.max`, `brake.off` < `brake.on`.

### 5.2 `adc test` and `adc calib`

Port the method from the old `tmc4671_adc_calib.c`. It works and its reasoning is documented there. Changes: no `HAL_Delay`, and refuse when the shaft is turning.

1. Bridge off. Wait until the encoder has moved less than 1/1000 turn in 200 ms (a magnetic encoder never stands perfectly still). After 30 s fail with `shaft turning`.
2. Self-test: switch both inputs to VDD/4, VDD/2 and 3·VDD/4 through 0x0C, wait 20 ms each. Expect 0x4000, 0x7FFF, 0xC000, each within 0x1800.
3. Inputs back to differential. Wait 100 ms, write STATUS_FLAGS = 0, take 128 samples 1 ms apart.
4. Accept when the noise is above 0 (a stuck channel shows exactly 0) and at most 400 LSB, the offset is within 6000 LSB of 32768, and no clipping flag is set.
5. Write offsets into 0x08 and 0x09 without touching the scale, read back, set `adc_ok`.

Run it at every power-up. The offset changes from start to start (TMC6200 p. 29), so it is never saved.

### 5.3 Open-loop spin (used by `run openloop`, `enc align`, `arm`)

Needs `adc_ok`, because the uncorrected amplifier offset can look like 2.5 A at gain 10.

1. Bridge off, targets 0, 0x52 = 2, `UQ_UD_EXT` (0x24) = 0, acceleration in 0x20, then `bridge_on(openloop)` (mode 8).
2. Raise **UD_EXT** (bits 15:0) by 20 every 5 ms. Stop when the current reaches `ol.current`. Current here means √(flux² + torque²) from 0x69, so a wrong channel mapping cannot hide it. The current is then right whatever the bus voltage or winding resistance.
   - Less than half the current at `ol.ud_max`: fail with `no current`. Motor unplugged, or `ol.ud_max` too low for this winding.
   - The supervisor trips `overcurrent` above 1.5 × `ol.current`.
   - Both checks trust the current sensing. If it reads too low, `ol.ud_max` = 3000 puts about 2.2 V across the winding at 24 V, which is 20 A at 0.1 Ω. For the first run with a motor, start with `ol.ud_max` = 500 and the supply limited to 1 A.
3. Set OPENLOOP_VELOCITY_TARGET (0x21). The chip ramps by itself here (p. 87).
4. **Check the current sensing** over the first electrical turn at speed. `flux.actual` must stay positive and make up most of the current.
   - Always negative: fail with `current sign`. `board.i_invert` is wrong.
   - Swinging between plus and minus: fail with `current channels swapped`. `board.i_select` is wrong.
5. **Check that the rotor follows.** Every 5 ms read OPENLOOP_PHI (0x23) and the encoder angle (0x2A), and add up both movements from the moment the speed is reached. The two sums must stay within 90° electrical of each other. A rotor that loses the field slips by whole turns, so this catches it at once, while cogging does not trigger it.
   - Encoder moved less than a tenth of the field: `encoder not counting`.
   - Otherwise: `rotor slipping, or wrong pole pairs or cpr`.

In `enc align` and `arm`, a failed check 4 or 5 ends the command with the bridge off. In `run openloop` it only sends a warning, so a motor can also be turned without an encoder.

OPENLOOP_VELOCITY_ACTUAL (0x22) shows only the generator. It says nothing about the rotor.

### 5.4 Rotor angle

The chip computes `PHI_M = COUNT × 65536 / CPR` and `PHI_E = PHI_M × pole_pairs + PHI_E_OFFSET` (p. 89). COUNT starts at 0 wherever the shaft happens to be at power-on, so an offset measured in one session is wrong in the next. The index pulse fixes that: at the index, COUNT is copied to COUNT_N (0x28) as long as `cln` (0x25 bit 8) is 0. The value that stays constant is the offset **relative to the index**:

```
offset_n = offset + COUNT_N × 65536 × pole_pairs / CPR      (mod 65536)   saved once
offset   = offset_n − COUNT_N × 65536 × pole_pairs / CPR    (mod 65536)   at each power-up
```

Use 64-bit arithmetic and wrap to signed 16 bit at the end. This was simulated with 2000 random shaft positions, including friction lag. The worst error was 0.26° electrical.

Keep `cln` = 0. With `cln` = 1 a noise spike on the index line would change the rotor angle in the middle of a turn.

**Finding the index:** write 0xFFFFFF, a value that cannot occur, to COUNT_N. Wait until it changes, then until it has stayed the same for 50 ms while the encoder keeps moving. The pulse has a width and may latch more than once, so always search in the positive direction. This does not depend on STATUS_FLAGS, which other code also reads and clears.

**`enc align`, once per motor:**

1. `adc calib` if needed. Direction bit 0, offset register 0, spin up forward.
2. If encoder and field move in opposite directions, stop, set `enc.dir`, and start again from step 1. A second mismatch is a failure.
3. Find the index (n1). Fail with `no index` after 1.2 turns.
4. Over the next full turn take 64 samples of field angle minus encoder angle. Read encoder, field, encoder, and average the two encoder values.
5. Find the index again (n2). |n1 − n2| must be at most `enc.slip_tol`, otherwise `cpr does not match`.
6. Stop, spin backwards, take another 64 samples over one turn.
7. Average each set relative to its first sample, so wrap-around does no harm. The friction lag has opposite signs in the two directions, so the mean of both is the true offset and half the difference is the lag.
8. Accept when the samples of each set stay within 45° electrical of their average and the lag is below 45°. If not, raise `ol.current`. Store `enc.offset_n`, `enc.dir`, `enc.lag` and `enc.key`. Bridge off.

**`arm`, at every power-up:** `adc calib`, spin up forward with the stored direction, find the index, compute and write the offset. Then check it: field angle minus encoder angle, averaged over 200 ms, must be within 30° electrical of `enc.lag`. If not, fail with `angle does not match saved offset` (wrong profile, or the magnet has slipped). Bridge off, 0x52 = 3, set `enc_ok`, then home if required.

`enc.key` is a 16-bit checksum over `enc.cpr`, `enc.n_pol`, `motor.pole_pairs` and `board.i_select` at the time of `enc align`, never 0. With `enc.method` = 1, `arm` compares it with the present values and fails with `run enc align first` when it differs. A checksum works in whatever order a profile sets its values. A flag that gets cleared on every change would not.

This procedure was simulated for a 1000 KV motor with 7 pole pairs, friction and cogging. The motor values were assumed, not measured. At 3 A the offset came out within 0.2° electrical at cogging up to 8 mNm and within 3.2° at 12 mNm. At 1 A the lag reached 30° and the rotor no longer followed at 12 mNm. That is why `ol.current` starts at 3 A.

For encoders without an index, `enc.method` = 0 measures the offset at every `arm`, forward only, as the old code does.

### 5.5 `run`

1. Refuse if the shaft turns faster than `run.max_start`. Switching on at 50% duty with a spinning rotor shorts its back-EMF.
2. With PWM still off: targets 0, `UQ_UD_EXT` = 0, 0x52 = 3. For position mode copy the actual position into the target.
3. Load the ramp with the actual speed or position.
4. Set the mode in 0x63, then `PWM_SV_CHOP` = 7 (plus bit 8 for SVPWM).
5. Read both registers back. A mismatch trips `internal`.

### 5.6 Homing

| `home.method` | What happens |
|---|---|
| 0 | None |
| 1 | The index position found by `arm` becomes `home.offset`. No extra motion |
| 2 | Slowly towards a reference switch, back off, approach again at a quarter of the speed, set the position |

Method 2 reads the switches in 0x76 (bits 12 to 14) every 1 ms. Limit the travel with `home.max_travel`. Writing PID_POSITION_ACTUAL (0x6B) also sets the target (p. 101). Update the MCU ramp in the same step.

### 5.7 Start-up

1. Pins safe, watchdog on, USB up, `!boot`.
2. `cfg load`. If no valid record exists: defaults, plus `!warn code=no_config`.
3. `boot.mode`: 0 stay in `unconfigured`, 1 `cfg apply`, 2 `cfg apply` and `arm`. With no valid record always 0.

Mode 2 turns the motor by itself at power-on, so it is never the default. Even then the drive stops in `ready` and waits for `run`.

## 6. Supervisor

| Check | Every | Trips when | Reason |
|---|---|---|---|
| TMC6200 GSTAT (0x01) | 10 ms, FAULT pin every 1 ms | Short, or charge pump undervoltage | `gate_driver` |
| | | `drv_ot` | `overtemp` |
| | | reset flag | `gate_driver` |
| TMC4671 0x1A and 0x63 | 10 ms | Not what the firmware wrote: the chip was reset | `foc_reset` |
| ENI (0x76 bit 15) and DRV_EN (IOIN bit 6) | 10 ms | Low while EN is high and the bridge is on | `enable_lost` |
| SPI | each transfer | 3 failures in a row. A failure is a HAL error, or IOIN not showing version 0x10 | `spi` |
| Bus voltage, only if `vbus.valid` = 1 | 1 ms | Above `vbus.max`, or below `vbus.min` for 50 ms while running | `overvoltage`, `undervoltage` |
| Current, √(flux² + torque²) | 10 ms | Above 1.5 × `torque.limit`, in open loop above 1.5 × `ol.current` | `overcurrent` |
| Speed | 10 ms | Above 1.2 × `vel.max` | `overspeed` |
| Stall | 10 ms | Below 5% of target speed with current above 90% of the limit for `stall.ms`. Also catches a dead encoder | `stall` |
| Index | 20 ms | COUNT_N has moved by more than 15° electrical, compared only while turning in the positive direction | `enc_slip` |
| Host link | 10 ms | See PROTOCOL.md, section 7 | `comm_lost` |

The checks that read the chips run only while `chips_ok` is set.

On a trip: `bridge_kill()`, latch reason and text, clear `chips_ok`, one `!fault`, one `!state`. If the TMC6200 raised it, read GSTAT **before** dropping EN, because a low DRV_EN clears its flags (TMC6200 p. 22). It has already switched itself off by then.

With `vbus.valid` = 0 there is no bus protection at all, so every `run` sends `!warn code=vbus_uncalibrated`.

Warnings, once per occurrence: controller at a limit (STATUS_FLAGS), current ADC clipped, gate driver above 120 °C, index moved by more than `enc.slip_tol`.

STATUS_FLAGS (0x7C) cannot be cleared bit by bit (p. 71). Write 0 to the whole register. Writing a mask sets those flags.

**Overvoltage protection by slowing down less:** when the bus is above `vbus.max` − 3 V, freeze the deceleration ramp until it drops. This needs a calibrated bus reading (`vbus.valid` = 1).

## 7. Config storage

- All parameters are 32-bit integers with a fixed numeric ID that is never reused.
- Record: magic, format version, count, sequence number, CRC32, then pairs of ID and value. Unknown IDs are ignored, missing ones get the default. New firmware can therefore read old configs.
- Two slots. `cfg save` writes the older slot, reads it back, and only then counts it as valid. Losing power during a save keeps the previous config.
- Save only with the bridge off.
- The memory IC sits behind a small interface: size, page size, erase size (0 for EEPROM and FRAM), read, start write, start erase, busy. The part number comes later. Until then use a RAM version, which is also what the tests use.

## 8. Parameters

One table in `params.c` drives `get`, `set`, `params`, `stream`, `cfg dump`, storage and the GUI. One row: ID, name, unit, min, max, default, `when`, save, group, level, read function, write function.

Defaults marked * come from the old code or bench notes. **Compare them with a fresh `cfg dump` from the running firmware before the first power test.** "dump" means take the value from there.

| Name | Unit | Default | When | Level | Goes to |
|---|---|---|---|---|---|
| `board.shunt` | mΩ | 10 * | config | expert | ADC scale |
| `board.gain` | V/V | 10 * (5, 10, 20) | config | expert | GCONF bits 5:4 = 0, 1, 3 |
| `board.vofs` | mV | 2500 *. Check the v2 schematic | config | expert | Range check only |
| `board.i_invert` | | 1 * | config | expert | Sign of the ADC scale |
| `board.i_select` | | 0x24000100 (v2). v1: 0x21000100 * | config | expert | 0x0A |
| `pwm.freq` | Hz | 25000 * | config | expert | 0x18, 0x07 |
| `pwm.deadtime` | ns | 500 * | config | expert | 0x19 |
| `pwm.svpwm` | | 1 * | config | expert | 0x1A bit 8 |
| `drv.strength` | | 2 * (0 to 3) | config | advanced | DRV_CONF 19:18 |
| `drv.ot` | | 2 * = 136 °C | config | expert | DRV_CONF 17:16 |
| `drv.s2vs`, `drv.s2g` | | 6, 6 * | config | expert | SHORT_CONF 3:0, 11:8 |
| `drv.filter`, `drv.delay`, `drv.retry` | | 1, 0, 3 * | config | expert | SHORT_CONF 17:16, 20, 25:24. Bit 28 (switch off all three phases) is always 1 |
| `vbus.gain`, `vbus.zero` | µV/LSB, LSB | from calibration | live | expert | MCU ADC conversion |
| `vbus.valid` | | 0 | live | expert | Set after a check against a meter |
| `vbus.min`, `vbus.max` | mV | 18000, 30000 * | live | advanced | Supervisor |
| `brake.enable`, `brake.on`, `brake.off` | mV | 0, 0, 0 | config | expert | 0x75, see section 11 |
| `motor.pole_pairs` | | 7 * | config | basic | 0x1B |
| `motor.r`, `motor.l` | mΩ, µH | 0 | live | advanced | Information for the GUI |
| `enc.cpr` | counts | 40000 * | config | basic | 0x26 |
| `enc.n_pol` | | 0 | config | expert | 0x25 bit 2 |
| `enc.method` | | 1 | config | advanced | 0 every time, 1 index |
| `enc.dir`, `enc.offset_n`, `enc.lag`, `enc.key` | | 0 | config, also written by `enc align` | expert | 0x25 bit 12, 0x29 |
| `enc.slip_tol` | counts | 50 | live | expert | Supervisor |
| `ol.speed`, `ol.accel` | rpm, rpm/s | 60, 60 * | live | advanced | 0x21, 0x20 |
| `ol.current`, `ol.ud_max` | mA, raw | 3000, 3000 * | live | advanced | Open-loop spin |
| `torque.limit` | mA | 5000 * | live | basic | 0x5E |
| `torque.p`, `torque.i`, `flux.p`, `flux.i` | raw | dump | live | advanced | 0x56, 0x54 |
| `torque.offset` | mA | 0 | live | advanced | 0x65 bits 31:16 |
| `volt.limit` | raw | 23169 * | live | expert | 0x5D |
| `pid.type` | | 0 * | config | expert | 0x63 bit 31 |
| `vel.max` | rpm | 6000 | config | basic | 0x60 (times 1.1), ramp, supervisor |
| `vel.accel`, `vel.decel` | rpm/s | 500, 500 | live | basic | MCU ramp |
| `vel.p`, `vel.i` | raw | dump | live | advanced | 0x58 |
| `vel.src` | | dump (3 or 9) | config | expert | 0x50 bits 7:0 |
| `vel.meter` | | 0 | config | expert | 0x50 bits 15:8 |
| `filt.v.en`, `filt.v.a1` to `filt.v.b2`, same for `t`, `f`, `x` | Q3.29 | 0 | live | expert | 0x4E / 0x4D |
| `pos.p`, `pos.i` | raw | dump | live | advanced | 0x5A |
| `pos.min`, `pos.max` | turn/65536 | full range * | config | basic | 0x61, 0x62 |
| `pos.speed`, `pos.accel` | rpm, rpm/s | 500, 500 | live | basic | Position ramp |
| `home.method`, `home.required` | | 0, 0 | live | advanced | Homing |
| `home.speed`, `home.dir`, `home.offset`, `home.max_travel` | | 60, 0, 0, 65536 | live | advanced | Homing |
| `run.max_start` | rpm | 100 | live | expert | `run` |
| `stall.ms` | ms | 1000 (0 = off) | live | expert | Supervisor |
| `drive.mode` | | 2 (1 torque, 2 velocity, 3 position) | live | basic | `run` without argument |
| `boot.mode` | | 0 | live | basic | Start-up |
| `vel.target`, `torque.target`, `pos.target` | rpm, mA, turn/65536 | 0 | target | basic | Ramp, then 0x66, 0x64, 0x68 |

Read only: `vel.actual` (rpm), `vel.avg` (1/1000 rpm, see 9), `torque.actual`, `flux.actual` (0x69), `pos.actual` (0x6B), `vbus`, `enc.count` (0x27), `enc.index` (0x28), `enc.phi_e` (0x2A), `ol.phi` (0x23), `i.u`, `i.v`, `i.w` (0x12, 0x13), `adc.raw0`, `adc.raw1`, `agpi.a`, `agpi.b` (raw, for the temperature sensors on v2), `vbus.raw`, `status.flags` (0x7C), `sys.loop_max`, `sys.tick_miss`.

- Gains depend on `vel.src`: with 3 the speed error is larger by the number of pole pairs. Changing it means retuning `vel.p`, `vel.i` and `pos.p`.
- With the classic controller, a step in an I gain makes the output jump (p. 55). Move live I changes over 100 ms.
- P and I share a register. Always write the pair.

## 9. Motion

V1.3 has no ramp generator and no acceleration limit for closed loop. The MCU makes the ramps at 1 kHz:

- Velocity: move the internal setpoint by at most `vel.accel` or `vel.decel` per tick. Write 0x66 only when the value in chip units changes. At constant speed the MCU then writes nothing and cannot disturb the motor.
- Position: trapezoidal profile to 0x68 with `pos.speed` and `pos.accel`. It must also handle a new target, a lower speed and a reversal in mid-move.
- Fixed point: 32.32 for position, 16.16 for speed.
- Queue: 32 segments, run by the same two ramps.
- `stop ramp` uses the same ramps, so it exists only in velocity and position mode.

`vel.avg` is the position difference (0x6B) over 1 s divided by the TIM2 time difference. At 65536 steps per turn it resolves far better than 1 rpm, which the chopper display needs. The position register overflows after 5.5 minutes at 6000 rpm, so subtract as unsigned.

## 10. Host link

- Receive: the USB callback copies into a 1 kB ring. It asks for the next packet only when 64 bytes are free. That makes USB hold the sender back, so nothing is lost.
- Transmit: a static 2 kB ring, sent in chunks from the main loop when the previous transfer is done. No function waits for USB. If a transfer has been stuck for 1 s, the host is gone: empty the ring and carry on. Keep 512 bytes of the ring for answers and events, telemetry may only use the rest.
- Long lists (`params`, `cfg dump`, `help`, `diag`) are produced line by line as the ring empties, never built in one buffer. The next request is read when the list is finished.
- One place formats answers. Handlers return a result code and key/value pairs.
- The byte interface (write, read, connected) is separate, so the W5500 can be added as a second link.

What replaces the old commands:

| Old | New |
|---|---|
| `INIT` | `cfg apply` |
| `START_OPENLOOP`, `SET_VEL`, `SET_ACC`, `SET_UQ` | `run openloop`, `ol.*` |
| `ADC_TEST`, `ADC_INIT`, `ADC_MON` | `adc test`, `adc calib`, `get` |
| `ENCODER_INIT` | `enc align` once, then `arm` |
| `TORQUE_MODE`, `VEL_MODE`, `POS_MODE` | `run torque`, `run velocity`, `run position` |
| `SET_TORQUE`, `SET_VTARGET`, `SET_PTARGET` | `set torque.target`, `vel.target`, `pos.target` |
| `SET_PID_P`, `SET_PID_I`, `SET_VPID`, `SET_PPID` | `set torque.p` and so on |
| `SET_HOME` | `home` with method 1, or `home.offset` |
| `MONITOR_VEL`, `MONITOR_POS`, `MONITOR_ENC` | `stream` |
| `mon burst` | `burst`, with 64-bit integer sums |
| `DIAG`, `STATUS`, `HELP`, `FAULT_CLEAR` | `diag`, `status`, `help`, `fault clear` |

## 11. Known traps

Do not copy these from the old code. Check whether the running firmware still has them.

| # | Trap | Do instead |
|---|---|---|
| 1 | `PID_ACCELERATION_LIMIT` (0x5F) and the torque ddt limit (0x5C) are **not in the V1.3 register map** (p. 77). They probably come from an older document. The deceleration limit that was meant to protect the bus may do nothing | Ramp in the MCU |
| 2 | ADC_VM is always single-ended (p. 30). That mode uses half the range with an offset (p. 29), so 0 V very likely reads about 32768, not 0. With 100k/1k5 at 24 V expect a raw value near 37350. Firmware that assumes zero at 0 shows about 193 V. This fits the broken bus reading | Measure raw at two bus voltages. On v2 the MCU ADC measures the bus |
| 3 | The brake thresholds (0x75) are raw ADC_VM codes, so they need the same offset. Computed from zero they lie below every reading, and **the brake resistor stays on permanently** | Brake off (0x75 = 0, p. 62) until trap 2 is settled |
| 4 | Open loop is driven with UQ_EXT, which puts the field 90° electrical ahead of OPENLOOP_PHI. An offset measured that way is off by about 90° | UD_EXT, as on p. 42. Find out how the running firmware does it |
| 5 | The saved PHI_E offset depends on the power-on position | Section 5.4 |
| 6 | TMC6200 faults are never read. The poll looks at the first SPI byte, which the datasheet marks as unused (TMC6200 p. 18) | Read GSTAT |
| 7 | Sending over USB waits in a loop, and can stop the fault checks while the motor runs. It also hands USB a buffer that no longer exists | Section 10 |
| 8 | Both chip selects start low, so both chips drive MISO during the first transfer | CubeMX: initial level high |
| 9 | EN goes high before the chips are configured | Section 5.1 |
| 10 | `Error_Handler` stops the CPU and leaves the bridge as it is | `bridge_kill()` and the watchdog |
| 11 | `STOP` from open loop never writes 0x1A, so the gates keep switching | `bridge_off()` |
| 12 | `TMC6200_ReadRegister` waits 10 ms between two frames | No wait. One frame is enough (TMC6200 p. 18). Confirm in milestone 2 |
| 13 | `ADC_I_SELECT` = 0x00000100 (`main.c`) and 0x24000000 (project notes) are both wrong mappings | See `board.i_select` |
| 14 | `BBMCLKS` = 25 is out of range (0 to 15), and unused with separate high and low inputs | 4 |
| 15 | A header comment says equal position limits switch them off. They clamp the target to that one value | Full range = no limit |

Facts from the bench that stay valid: 0x04 = 0x00100010 (with 0 the ADC rails). Inline shunts read inverted. Pole pairs = magnets / 2. PWM at 50 kHz is not worth it for this motor. The TMC6200 datasheet recommends gain 5 with the TMC4671 because of drift (p. 30), so compare 5 and 10 on the bench.

## 12. Milestones

Each one ends with a commit, passing host tests and a bench check. No motor before milestone 5. Set a low current limit on the supply, and take the chopper wheel off until milestone 7 has passed.

| # | Build | Bench check |
|---|---|---|
| 0 | CMake build, `App/` skeleton, main loop, watchdog, safe pins, host test runner, CubeMX report | EN stays low through reset, flashing and a forced hard fault (scope) |
| 1 | Link, parser, `hello`, `status`, `params`, `get`, `set`, `cfg defaults`, `cfg dump`, `stream` on RAM only | Paste 100 `set` lines into PuTTY: 100 answers. Stream `sys.loop_max`, close the terminal, open it again: still alive. **The GUI can start using this** |
| 2 | TMC4671 and TMC6200 access, `reg read`, `diag` | IDs read 1000 times without an error. Chip selects never overlap (scope) |
| 3 | `cfg apply` with checks and read-back, `!state` | Gate signals stay low (scope). Pull the safety jumper: `sto=1`. Put it back: `sto=0` |
| 4 | Bus voltage, `adc test`, `adc calib`, supervisor, faults | Bus against a meter at 3 voltages. Cause every fault you safely can, and check that EN falls |
| 5 | `run openloop` with current-limited start | First without a motor: `no current` after about 1 s. Capture dead time and frequency at the gates meanwhile (scope, single shot). Then with the motor: it turns at `ol.speed`. Hold the shaft: warning `rotor slipping`. With the encoder unplugged (power off first): warning `encoder not counting` |
| 6 | `enc align`, `arm`, `run torque` | Align 5 times: `offset_n` within ±200. Power off, turn the shaft, `arm`: 10 of 10. The same small torque in both signs accelerates about equally in opposite directions. An unloaded motor runs away in torque mode, so this also tests the `overspeed` trip |
| 7 | Needs `vbus.valid` = 1. `run velocity`, ramps, `stop ramp`, `burst`, link watchdog | 6000 rpm up and down with the bus on the scope. Pull USB while running: bridge off within 500 ms |
| 8 | Storage with the real memory IC, `boot.mode` | Cut power during `cfg save` 20 times: a valid config every time |
| 9 | Position mode, homing, motion queue | 10 turns one way, 200 the other, ends at the exact count |
| 10 | W5500 as second link | The same session over TCP |

## 13. Host tests

- Parser: split and joined lines, CR, LF, CR LF, too long, missing or extra arguments, `0x`, overflow, missing id.
- Parameters: limits, every `when` rule in every state, IDs unique, names unique, a full round trip through storage.
- Storage: damaged slot, both slots damaged, unknown and missing IDs, power loss after every single byte.
- State machine: the rules from section 4, checked over random command sequences.
- Register list for the default config, compared with a reviewed text file.
- Alignment and `arm` against a simple motor model with friction and cogging, including slipping, wrong pole pairs and swapped current channels.
- Angle maths: random power-on position, both directions, lag, wrap-around, against the formulas on p. 89.
- Ramps: never above speed or acceleration limits, exact end position, reversal, new target in mid-move.
- Long commands: `stop` at every step leaves the bridge off and 0x0C and 0x52 restored.

## 14. Needed from you

- [ ] The current firmware source in `legacy/`, and a fresh `cfg dump` with the motor running well.
- [ ] Part number of the memory IC (milestone 8).
- [ ] Board v2 schematic or pin list, above all EN, ENO, the safety jumper, DRV_EN, FAULT and STATUS.

To measure on the bench:

- [ ] Does 0x21 count mechanical or electrical rpm? Compare with the encoder in milestone 5.
- [ ] Does COUNT_N (0x28) accept a written value, and does the next index overwrite it? If not, use STATUS_FLAGS bit 28.
- [ ] Width of the index pulse in counts. It sets `enc.slip_tol`.
