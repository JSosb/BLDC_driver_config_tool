# PMSM drive: USB protocol and GUI plan

> Snapshot of 2026-12-25. The working copy, with the class diagram, is https://claude.ai/artifact/AcWB5QjhSXrq6BZxn7MV8F

Dec 25, 2026 · @BSD Janusz Soszyński

The drive and the PC exchange plain text lines over the USB serial port. Every request gets exactly one final answer, and the firmware alone decides what state the drive is in. The PC program is written in C++ with Qt 6 Widgets and built in small steps, starting with a serial terminal.

## Design decisions

| Decision | Reason |
| --- | --- |
| Text lines, not binary packets | Readable in PuTTY, so either side can be tested without the other. 8 values at 50 Hz is about 5 kB/s, far below what USB carries. |
| No checksum | USB bulk transfers already carry a CRC and are resent on error. TCP does the same for the Ethernet port on board v2. |
| One request at a time. During a long command only `status`, `get` and `stop` | The PC never has to work out which answer belongs to which question. |
| Integers only, unit declared per parameter | `%f` is not available in the reduced newlib-nano printf. mA, mV and rpm fit in 32-bit integers. |
| Firmware owns limits and state | A crashed or buggy GUI cannot push the drive outside its limits. |
| Speed on the wire is always mechanical rpm | The number means the same whether VELOCITY\_SELECTION (0x50) is 3 (electrical) or 9 (mechanical). |

## Protocol v1

The full specification is the file `PROTOCOL.md`. Keep one copy in the firmware repo and one in the GUI repo. This is the idea behind it:

```
> #7 set vel.target 1000          request with a number
< #7 ok vel.target=1000           exactly one answer, same number
< !state state=ready mode=none    event, comes any time
< ~48210 412 655                  telemetry, after "stream"
```

The drive holds one config in RAM. Defaults, profile files and the memory IC are only copies that get loaded into it. Bring-up is the same with and without a PC:

| Step | With the GUI | Without a PC |
|---|---|---|
| Fill the config | `cfg defaults` or `cfg load`, then `set` for each profile value | `cfg load` |
| Write both chips | `cfg apply` | The same |
| Calibrate, find the rotor angle, home if needed | `arm` | The same |
| Wait with the bridge off | `ready` | `ready` |
| Move | `run velocity`, then `set vel.target` | Waits for a host |

The states are `unconfigured`, `configured`, `calibrating`, `ready`, `running` and `fault`. The GUI never guesses the state. It shows what `!state` and `status` say.

## Firmware rewrite

The firmware is written again from scratch, following the file `FIRMWARE_PLAN.md`. It is split into milestones 0 to 10, each with a bench check. The GUI can talk to it from milestone 1 on. Until then steps 1 and 2 below use the current firmware.

## GUI class diagram

Each layer talks only to the one below it, so a button handler never touches the serial port and the parser never knows a window exists.

*Diagram: Six classes are enough for the first working version (GUI class diagram · 3 layers, 17 classes)*

Notation: `-` private, `#` protected, `+` public, `= 0` pure virtual. `Line`, `Answer`, `Sample`, `Parameter`, `Profile` and `DriveState` are plain data types without behaviour.

### Object-oriented ideas and where they are used

| Idea | Where | What it buys |
| --- | --- | --- |
| Encapsulation | `LineProtocol` hides the half-received line in a private buffer | The rest of the program only ever sees complete lines |
| Abstraction | `ITransport` says what a connection can do, not how | Ethernet on board v2 is one new class |
| Polymorphism | `DriveClient` calls `write()` without knowing whether a board or `SimTransport` answers | The GUI can be developed and demonstrated without hardware |
| Inheritance | Every screen is a `Page` and must implement `onState()` | No screen can forget to react to a fault |
| Composition | `MainWindow` owns `DriveClient`, which owns `LineProtocol` | Clear lifetime: closing the window closes everything below it |
| Observer pattern | Qt signals and slots | `DriveClient` announces a state change without knowing who listens |

No worker thread is needed. `QSerialPort` works asynchronously through the Qt event loop, so the window stays responsive as long as no handler waits.

## Learning plan

Each step ends with something that runs and a question you should be able to answer without looking at the code. Do not start the next step before that. Commit to git at the end of every step.

| Step | What you build | What you learn | Question to answer |
| --- | --- | --- | --- |
| 0. Hello Qt | A window with a button that changes a label | Classes, constructors, header and source files, signals and slots | What happens between the click and the label changing? |
| 1. Terminal | Port list, connect button, text log, input line. Works with the current firmware | `QSerialPort`, the event loop, collecting bytes into lines | Why can one `readyRead()` bring half a line, or three lines? |
| 2. Velocity panel | Speed field, Set, large Stop, measured speed. Still the current firmware commands | Layouts, input checks, turning text into numbers | What does the user see if the drive never answers? |
| 3. The new protocol | Firmware milestones 0 and 1, tested line by line with your own terminal | Requests, answers and events, ring buffers | Why must sending never block the main loop? |
| 4. Split into classes | The six highlighted classes, replacing the code in `MainWindow` | Interfaces, composition, unit tests for `LineProtocol` | Why does `DriveClient` receive its transport instead of creating it? |
| 5. State and parameters | Firmware milestone 3, then the state banner, buttons that follow the state, fields built from `params` | Inheritance, Qt models | Who decides that the drive is ready, and how does the GUI find out? |

Steps 1 and 2 put everything in `MainWindow` on purpose. In step 4 you feel why that does not scale, and the refactoring gives you a before and after to show.

For the first tests with a real motor: no chopper wheel on the shaft, supply current limit set low, and a way to cut power that does not depend on the PC.

### After step 5

The screen flow comes next: what the wizard shows and in which order, drawn as sequence diagrams. The start page, wizard, workspace and chopper pages are then filled one at a time, followed by profiles, live plots, PI tuning and motion scripts.
