# Drive protocol v1

The interface between the drive firmware and any host: the Qt GUI, a script, or a person in PuTTY. Keep one copy in the firmware repo and one in the GUI repo, and change both together.

Transport: USB CDC now, TCP (W5500) later. The protocol is the same on both.

## 1. Line types

The first character of a line says what it is.

```
request    [#id] command arg arg ...        host -> drive
answer     #id ok key=value ...             drive -> host, exactly one per request
           #id err code key=value ...
list item  #id + key=value ...              drive -> host, zero or more before the answer
event      !name key=value ...              drive -> host, any time
telemetry  ~time_ms value value ...         drive -> host, only after "stream"
log        anything else                    drive -> host, for the console only
```

- Lines are ASCII. The drive accepts CR, LF or CR LF as line end (PuTTY sends CR alone) and always sends CR LF. Empty lines are ignored.
- A request is at most 127 characters. Any other line is at most 255.
- `id` is 1 to 65535, chosen by the host. A request without an id is answered with `#0`.
- Commands, keys and names are lower case. Numbers are 32-bit integers, signed decimal or hex with `0x` (up to `0xFFFFFFFF`). There are no decimal points anywhere.
- `msg=` is always the last key and runs to the end of the line, so it may contain spaces.
- The host ignores keys, events and log lines it does not know.
- Lines arrive in the order the drive produced them.

### How many requests at once

The host sends one request and waits for its answer. While a long command runs (marked L below), it may still send `status`, `get` and `stop`. A second long command gets `err busy`.

Timeouts for the host:

- Normal request: 500 ms since the last line received.
- Long command: no fixed limit, because it depends on speeds and on the shaft coming to rest. The host sends `status` every 200 ms meanwhile. As long as `status` gets its answer, the command is still working.

The drive never drops a request. When its receive buffer is full it stops accepting USB data until there is room, so pasting a whole config into PuTTY works.

## 2. States

| State | Bridge | Meaning |
|---|---|---|
| `unconfigured` | off | The chips do not hold the current config. After reset, or after a `config` parameter was changed |
| `configured` | off | Chips written and verified. Calibration or rotor angle still missing |
| `calibrating` | off or on | A calibration, alignment, homing or `arm` is running. `step=` says which part |
| `ready` | off | Everything done. `run` works |
| `running` | on | Closed loop or open loop, see `mode=` |
| `fault` | off | Tripped. The reason stays until `fault clear` |

Modes: `none`, `openloop`, `torque`, `velocity`, `position`.
Steps: `none`, `adc`, `spinup`, `index`, `measure`, `home`.

## 3. Commands

"Allowed in" uses U, C, K, R, X, F for `unconfigured`, `configured`, `calibrating`, `ready`, `running`, `fault`. L marks a long command.

### General

| Command | Allowed in | Does | Answer |
|---|---|---|---|
| `hello` | all | Identifies the drive | `ok proto=1 fw=<git hash> board=<name>` |
| `help` | all | Prints the command list as log lines | `ok` |
| `status` | all | Everything the banner needs, in one line | see below |
| `diag` | all | Chip-side details: enable pins, status flags, PI errors and integrators | list items, `ok` |
| `link <ms>` | all | Link watchdog, 0 = off (default) | `ok` |
| `stop` | all | Bridge off at once, shaft coasts. Aborts any long command, clears the queue. Not a safety function, that is the jumper | `ok` |
| `stop ramp` L | X | Ramps to 0 rpm, then bridge off. Velocity and position mode only | `ok` |
| `fault clear` L | F | Clears the cause and writes the config to the chips again | `ok` |

`status` answers:

```
#5 ok state=ready mode=none step=none fault=none limit=none sto=0 vbus=24110 vbus_ok=1 homed=0 cfg=saved crc=0x8F21A3C4
```

- `limit`: `none`, `current`, `voltage` or `velocity`. Shows why the motor does not do what was asked.
- `sto=1`: the enable signal does not reach the gate driver (safety jumper open).
- `vbus_ok=0`: the bus voltage reading has not been calibrated, so do not trust `vbus`. The bus voltage trips are off as well.
- `cfg`: `default`, `modified` or `saved`. Compares the RAM config with the memory IC.
- `crc`: checksum over all saved parameters. The host compares it with a profile file to see whether they match.

### Config

The drive holds one config in RAM. Nothing else is the config: files, defaults and the memory IC are only copies that get loaded into it.

| Command | Allowed in | Does | Answer |
|---|---|---|---|
| `params` | all | Lists every parameter with value and limits | list items, `ok n=<count>` |
| `get <name>` | all | Reads one parameter | `ok <name>=<value>` |
| `set <name> <int>` | see section 4 | Changes one parameter | `ok <name>=<value>` |
| `cfg defaults` | U C R | RAM config = built-in defaults | `ok` |
| `cfg load` | U C R | RAM config = memory IC | `ok` |
| `cfg apply` L | U C R | Checks the config, writes both chips, reads everything back | `ok` |
| `cfg save` L | U C R F | Memory IC = RAM config | `ok` |
| `cfg dump` | all | Prints `set <name> <value>` log lines, ready to paste back | `ok` |

`cfg defaults` and `cfg load` lead to `unconfigured`.

### Bring-up

| Command | Allowed in | Does | Answer |
|---|---|---|---|
| `adc test` L | C R | Checks the TMC4671 ADC against its internal references | list items, `ok` |
| `adc calib` L | C R | Current-sense offsets. No motion | `ok i0=<offset> i1=<offset> noise=<pp>` |
| `enc align` L | C R | **Moves the motor**, about 3 turns forward and 1 back. Measures direction and the angle between index pulse and rotor. Run once per motor, then `cfg save` | `ok offset=<angle> dir=<0\|1> lag=<angle> spread=<angle>`, angles in 1/65536 of an electrical turn |
| `arm` L | C R | **Moves the motor**, up to about 2 turns. Runs `adc calib`, finds the index pulse, homes if `home.required=1` | `ok` |
| `home` L | R | Runs homing on its own | `ok pos=<position>` |

`enc align` runs `adc calib` first when it has not been done since `cfg apply`.

### Motion

| Command | Allowed in | Does | Answer |
|---|---|---|---|
| `run` | R | Bridge on in the mode set by `drive.mode` | `ok mode=<mode>` |
| `run velocity`, `run torque`, `run position` | R | Bridge on in that mode | `ok mode=<mode>` |
| `run openloop` L | C R | Bridge on without encoder. Needs `adc calib` first. Answers when the current is up, about 1 s | `ok mode=openloop` |

- `run` starts from standstill: velocity and torque targets are 0, the position target is the present position. It answers `err failed msg=shaft turning` when the shaft is faster than `run.max_start`.
- To change mode: `stop`, then `run` again.
- To slow down under control: `set vel.target 0`, or `stop ramp`. Both use the deceleration limit. `stop` does not brake.

### Motion queue

For demo scripts, spin recipes and G-code. The host turns the program into segments. The drive times and ramps them itself, so a slow PC cannot disturb the motion.

| Command | Allowed in | Does | Answer |
|---|---|---|---|
| `q clear` | all | Empties the queue. The current segment finishes | `ok free=<n>` |
| `q vel <rpm> <rpm/s> <hold_ms>` | R X | Ramp to a speed, hold it for a time. Velocity mode | `ok free=<n>` |
| `q pos <target> <rpm> <rpm/s>` | R X | Move to an absolute position. Position mode | `ok free=<n>` |
| `q move <distance> <rpm> <rpm/s>` | R X | Move by a distance. Position mode | `ok free=<n>` |
| `q wait <ms>` | R X | Hold | `ok free=<n>` |
| `q start` | X | Starts the queue | `ok` |

A segment that does not fit the mode gets `err state`. In `ready` the mode is not known yet, so there `q start` does the check after `run`. A full queue gets `err busy free=0`. After the last segment the drive holds its last speed or position. Events: `!q seg=<n>` when a segment starts, `!q done=1` at the end.

### Watching

| Command | Allowed in | Does | Answer |
|---|---|---|---|
| `stream <ms> <name> ...` | all | Sends 1 to 8 parameters every `<ms>`, minimum 10 | `ok` |
| `stream off` | all | Stops the stream | `ok` |
| `burst <name> <n>` L | all | Takes `<n>` samples at 1 kHz (10 to 10000) and returns statistics | `ok n= min= max= mean_milli= rms_milli=` |
| `reg read <chip> <addr>` | all | Raw register. Chip is `foc` or `drv` | `ok addr=0x6A value=0x000003E8` |
| `reg write <chip> <addr> <value>` | C | Raw write for debugging. The drive then goes to `unconfigured` | `ok addr= value=<read back>` |

## 4. Parameters

`params` describes everything the host needs to build its fields:

```
#3 + name=vel.p value=500 def=500 unit=raw min=0 max=32767 access=rw when=live save=1 group=velocity level=advanced
```

| Key | Values | Meaning |
|---|---|---|
| `when` | `live` | Takes effect at once. Allowed in every state except `calibrating` |
| | `config` | Changes RAM only and leads to `unconfigured`. Needs `cfg apply`. Allowed in U C R |
| | `target` | Setpoint. Allowed only while `running` in the matching mode |
| | `read` | Read only |
| `save` | 0, 1 | Part of the saved config and of profiles |
| `level` | `basic`, `advanced`, `expert` | What the host shows at each depth |
| `group` | text | Which page or box it belongs to |

- A value from the chip is read from the chip, never from a copy.
- Speeds are always mechanical rpm. Positions are in 1/65536 of a turn. Currents are mA, voltages mV.
- A profile file on the PC holds all parameters with `save=1`, plus `board`, `fw` and a name. Loading one: `cfg defaults`, `set` for each value, `cfg apply`. A partial file (only the motor, for example) skips `cfg defaults`.

The full list is in FIRMWARE_PLAN.md, section 8.

## 5. Error codes

| Code | Meaning | Extra keys |
|---|---|---|
| `unknown` | No such command or parameter | |
| `syntax` | Wrong number of arguments, or not a number | |
| `range` | Outside the limits, nothing changed | `min= max=` |
| `state` | Not allowed in this state or mode | `state= mode=` |
| `readonly` | Cannot be written | |
| `busy` | Another long command is running, or the queue is full | |
| `config` | `cfg apply` refused the values, nothing written | `name= msg=` |
| `verify` | A register or memory cell did not read back as written | `addr= msg=` |
| `failed` | The action ran and did not succeed | `msg=` |
| `spi` | No answer from a chip | `msg=` |
| `toolong` | Request longer than 127 characters | |

A long command aborted by `stop` answers `err failed msg=stopped`. `stop` gets its own `ok`. One aborted by a fault answers `err failed msg=fault <reason>`.

## 6. Events

| Event | When |
|---|---|
| `!boot proto=1 fw=<hash> cause=<power\|watchdog\|software>` | After reset |
| `!state state= mode= step=` | On every change, whatever caused it |
| `!fault reason=<code> msg=<text>` | When the drive trips |
| `!warn code=<code> msg=<text>` | Something needs attention but the motor keeps running. Once per occurrence |
| `!q seg=<n>`, `!q done=1` | Motion queue progress |

Fault reasons: `overvoltage`, `undervoltage`, `gate_driver`, `overtemp`, `foc_reset`, `spi`, `overcurrent`, `overspeed`, `stall`, `enc_slip`, `enable_lost`, `comm_lost`, `internal`.

When the send buffer is full, telemetry is dropped. Answers and events are not. The time stamp shows the gap.

## 7. Link watchdog

`link 500` means: when the bridge is on and no complete line arrives for 500 ms, the drive goes to `fault` with `comm_lost`. It is off after reset, so work in PuTTY is not affected. The GUI turns it on after `hello` and sends `status` every 200 ms.

A spin recipe that has to finish without the PC runs with `link 0`.

## 8. Example

```
> #1 hello
< #1 ok proto=1 fw=a3f91c2 board=v2
> #2 cfg load
< #2 ok
> #3 set torque.limit 4000
< #3 ok torque.limit=4000
> #4 cfg apply
< !state state=configured mode=none step=none
< #4 ok
> #5 arm
< !state state=calibrating mode=none step=adc
< !state state=calibrating mode=openloop step=spinup
< !state state=calibrating mode=openloop step=index
> #6 status
< #6 ok state=calibrating mode=openloop step=index fault=none limit=none sto=0 vbus=24110 vbus_ok=1 homed=0 cfg=modified crc=0x1B00C2D9
< !state state=ready mode=none step=none
< #5 ok
> #7 run velocity
< !state state=running mode=velocity step=none
< #7 ok mode=velocity
> #8 set vel.target 9000
< #8 err range min=-6000 max=6000
> #9 set vel.target 1000
< #9 ok vel.target=1000
> #10 stream 50 vel.actual torque.actual
< #10 ok
< ~48210 412 655
< ~48260 655 640
> #11 stop ramp
< ~48310 610 -120
< !state state=ready mode=none step=none
< #11 ok
```

`arm` works here because the stored config comes from an earlier `enc align`. The numbers are made up. Only the format matters.
