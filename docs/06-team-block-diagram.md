
# Block Diagram, Process Diagram, and Message Structure

This page explains the proposed hardware organization, software processes, and communication between the four PIC18F57Q43 Curiosity Nano microcontrollers used to control one robotic spider leg.

The team is responsible for designing and building one leg, which could eventually become part of a six-legged walking robot.

## Table of Contents

1. [Team Block Diagram](#team-block-diagram)
2. [Subsystem Responsibilities](#subsystem-responsibilities)
3. [Process Diagram](#process-diagram)
4. [Communication and Message Structure](#communication-and-message-structure)
5. [Sensors and Actuators](#sensors-and-actuators)
6. [Safety and Error Handling](#safety-and-error-handling)

---

## Team Block Diagram

The system uses four Curiosity Nano microcontrollers. One Nano handles the main calculations and coordinates the other three Nanos, which control individual motors, actuators, and sensors.

### Team 102 Block Diagram

![Original Team 102 Block Diagram](images/team-block-diagram.png)

*Figure 1: Team 102 block diagram showing the main controller (Preston) and three driver controllers (Akshan, Bex, Kaushik). Each link is an 8-pin ribbon cable carrying UART and a ground reference; every board has its own power supply.*

Block diagram source: [draw.io source (ZIP)](images/team-block-diagram-source.zip) · [draw.io file](images/team-block-diagram.drawio)

The main Nano acts as the central controller. The other Nanos receive movement commands and return sensor information.

Each driver Nano connects to its own connector on the main Nano with an 8-pin ribbon cable. The cables carry only the UART link (pin 1: commands to the driver, pin 2: feedback to the main Nano) and a ground reference on pin 8. No power is shared between boards: each board has its own supply.

### How the Block Diagram Was Structured

**Hub and spoke.** The kinematics have to coordinate every joint of the leg, so one central board (Preston's main Nano) computes them and sends commands out to the three joint boards. Each driver board has its own direct cable to the main Nano, so a fault on one cable doesn't cut off the other joints.

**One board per joint.** Each driver Nano owns one joint and the sensor that goes with it: Akshan the servo, Bex linear actuator A and the pressure sensor, and Kaushik linear actuator B and the IMU. This keeps motion control, sensing and communication separated, as Requirement 2.3 asks, and lets each teammate design, test and document a board independently.

**Minimal interconnections.** Each link needs at most two signal pins plus ground: UART receive for the command and UART transmit for feedback. Pins 3&ndash;7 stay free on every cable for future signals. Using UART on every link meets Requirement 2.2 (a standard communication protocol), and keeping power off the ribbon means a fault on one board's supply can't damage the others.

**Risk of losing a teammate.** If a driver board is lost, only that joint or sensor is affected, and the rest of the leg can still be commanded. The main Nano is the single point of failure: without it, no kinematics commands are generated. To reduce that risk, the kinematics code should be written so it can be moved onto another teammate's Nano if needed.

**How it meets the product requirements.** Separate boards with standard connectors support repair and modification (Requirements 4.3 and 4.4). The UART links meet Requirement 2.2. Each driver stops its actuator if UART commands stop arriving, which supports the fail-safe stop in Requirement 6.4.

---

## Subsystem Responsibilities

Each team member is responsible for a different portion of the robotic leg.

| Team Member | Controller | Responsibilities |
|---|---|---|
| Preston | Main Nano | Kinematics, IR remote, RGB LED, communication |
| Akshan | Driver Nano 1 | Servo motor and proposed display |
| Bex | Driver Nano 2 | Linear actuator A, pressure sensor, status LED |
| Kaushik | Driver Nano 3 | Linear actuator B joint (N20 gearmotor with rotary-pot position feedback), MPU-6050 (GY-521) IMU (acceleration and jerk), UART feedback |

### Main Nano — Preston

The main controller is responsible for:

- Receiving commands from the IR remote
- Calculating the desired leg position
- Performing kinematics calculations
- Sending movement commands to the driver Nanos
- Receiving sensor feedback
- Monitoring system status
- Controlling the RGB status LED
- Handling communication faults

### Driver Nano 1 — Akshan

This controller is responsible for:

- Receiving servo position commands
- Controlling the servo motor
- Reporting motor status
- Operating the proposed diagnostic display

The final servo model and display are still being selected.

### Driver Nano 2 — Bex

This controller is responsible for:

- Receiving movement commands
- Controlling linear actuator A
- Reading the pressure sensor
- Controlling a local status LED
- Sending sensor information to the main Nano

### Driver Nano 3 — Kaushik

This controller is responsible for:

- Receiving the linear actuator B joint target from the main Nano over UART (one byte: the joint angle in degrees)
- Driving the joint's N20 6 V gearmotor with closed-loop position control. The board's DRV8833 driver failed during bring-up, so an L298N module, driven from two of the board's debug-LED pins, runs the motor until it is replaced
- Reading rotary potentiometer P-3 for the joint's position (coupled to the motor for closed-loop position control; its angle is also reported)
- Monitoring motor current for stall detection when the DRV8833 is fitted (0.61 A current limit), and stopping the motor if the position sensor reads out of range
- Reading the MPU-6050 (GY-521) IMU module over I2C at 200 samples per second and computing jerk
- Sending IMU data (acceleration and jerk) to the main Nano over UART at 20 Hz

Driver Nano 3 is powered by its own 9 V supply. Its only connection to the main Nano is the UART link (pins 1 and 2 of the ribbon cable) and a ground reference (pin 8). Full details are on [Kaushik's datasheet](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/).

---

## Process Diagram

The proposed process begins when the system is powered on.

The main Nano initializes its hardware and communication, reads user input, calculates the required movement, and sends commands to the driver Nanos.

### Main Controller Process

1. Start the system.
2. Initialize the microcontroller.
3. Initialize communication with the driver Nanos.
4. Read commands from the IR remote.
5. Determine the desired leg position.
6. Calculate the required joint positions.
7. Send movement commands to the driver Nanos.
8. Receive sensor feedback.
9. Check for faults and movement limits.
10. Update the RGB status LED.
11. Repeat the process.

### Driver Controller Process

1. Initialize the assigned hardware.
2. Wait for a command from the main Nano.
3. Check the command against movement limits.
4. Control the assigned motor or actuator.
5. Read the connected sensors.
6. Check the joint position against its allowed range.
7. Send feedback to the main Nano.
8. Repeat until the system is stopped.

The driver Nanos are intended to operate independently after receiving valid commands, without waiting unnecessarily for the other drivers.

---

## Communication and Message Structure

The team currently plans to use UART communication between the Nanos.

UART allows the microcontrollers to send movement commands and return sensor information using serial communication.

Each link uses UART on ribbon pins 1 and 2 with a ground reference on pin 8. The Driver Nano 3 link runs at 9600 baud (see [Driver Nano 3 Link](#driver-nano-3-link-system-verification)); the baud rates of the other links have not been finalized.

### Communication Overview

| Sender | Receiver | Information |
|---|---|---|
| Main Nano | Driver Nano 1 | Servo position commands |
| Main Nano | Driver Nano 2 | Linear actuator A commands |
| Main Nano | Driver Nano 3 | Linear actuator B commands |
| Driver Nano 1 | Main Nano | Servo status |
| Driver Nano 2 | Main Nano | Pressure and actuator feedback |
| Driver Nano 3 | Main Nano | IMU and actuator feedback |

### Proposed Message Structure

The software will need a consistent message format so each Nano can identify commands and sensor readings.

| Field | Purpose |
|---|---|
| Destination | Identifies the receiving controller |
| Command | Identifies the requested action |
| Value | Contains position, speed, or sensor data |
| Status | Indicates normal operation or a fault |

### Proposed Commands

| Command | Description |
|---|---|
| MOVE | Request movement to a position |
| SPEED | Change the requested movement speed |
| STOP | Stop commanded movement |
| STATUS | Request controller status |
| SENSOR | Send or request sensor information |
| ERROR | Report a detected fault |

These command names are proposed examples. The final message format will be determined during programming and testing.

### Driver Nano 3 Link (System Verification)

For system verification, the joint angle the main Nano gets from the IR remote or its inverse kinematics drives Driver Nano 3's motor, and Driver Nano 3's IMU data goes back to the main Nano. This is the link where one teammate's sensor data changes another board's state.

```mermaid
flowchart LR
    P["Main Nano<br/>IR remote / kinematics"] --> M["Main Nano<br/>joint angle, degrees"]
    M -- "ribbon pin 1<br/>1 raw byte, 9600 8N1" --> R["Driver Nano 3<br/>target angle, degrees"]
    R --> C["Open-loop estimate<br/>drive time x speed"]
    C --> N["N20 motor<br/>turns to target"]
    I["Driver Nano 3<br/>IMU"] -- "ribbon pin 2<br/>I,ax,ay,az,jerk,ok,pot at 20 Hz" --> H["Main Nano<br/>(line not read yet)"]
```

*Figure: Data flow on the Main Nano &harr; Driver Nano 3 ribbon cable during system verification.*

| Direction | Ribbon pin | Format | Rate |
|---|---|---|---|
| Main Nano &rarr; Driver Nano 3 | 1 | One raw byte, no framing: the joint angle in whole degrees, written by the main Nano as `UARTn_Write((uint8_t)angle)`. Driver Nano 3 turns its motor to that angle and holds it until the next byte. | Once per new set of angles |
| Driver Nano 3 &rarr; Main Nano | 2 | ASCII line `I,<ax_mg>,<ay_mg>,<az_mg>,<peak_jerk_mgps>,<imu_ok>,<pot_deg>\n` (acceleration in milli-g, peak jerk since the previous line in mg/s, `imu_ok` = 0 or 1, pot P-3 angle in degrees). The main Nano's code does not read it yet | 20 Hz |

The IMU data comes from Driver Nano 3's MPU-6050 (GY-521) module. Both directions use UART at 9600 baud, 8N1, 3.3 V logic. The main Nano's C code does not set a baud rate, so the link uses the MCC UART default, 9600. Its code sends joint 3 on UART3 and does not read the IMU line, so Driver Nano 3 transmits onto an unused input; the line is kept for later use and for bench testing. Driver Nano 3's red and yellow LEDs light while the motor drives forward or in reverse, so a new angle entered on the main Nano can be seen during the demo without a PC. Because the main Nano may send a byte only when its input changes, Driver Nano 3's communication-loss stop is turned off for this build; the motor stops when it reaches the target. Pot P-3 is coupled to the motor, so Driver Nano 3 drives the joint until the pot reads the commanded angle (±3°), with a position-sensor fault stop and a 3 s move timeout; a build flag falls back to an open-loop estimate (drive time × a measured 433°/s). The signal reaches Driver Nano 3 through the daisy chain Preston's main Nano → Akshan's board → Bex's board (pass-through) → Driver Nano 3. The link was verified on 11 Dec 2026: angles entered on the main Nano (10, 10, 20, 10, 198 and 60) arrived as clean bytes and the motor turned to them. Firmware details are on [Kaushik's microcontroller code page](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/07-Microcontroller-Code/Microcontroller-Code/).

### Ribbon Cable Connections

Each driver Nano connects to the main Nano with an 8-pin ribbon cable using the class-standard pinout. Each board has its own power supply, so the ribbon carries only the UART link and the shared ground reference that UART needs.

| Pin | Use |
|---|---|
| 1 | UART: command from the main Nano to the driver Nano |
| 2 | UART: feedback from the driver Nano to the main Nano |
| 3&ndash;5 | Digital, not used |
| 6&ndash;7 | Analog, not used |
| 8 | Ground reference (no power is carried on the ribbon) |

### Team Connection Table

One table per ribbon cable. "From" is the board that drives the signal, "To" is the board that receives it. Main Nano pins are taken from the main Nano block diagram and are not yet confirmed by its schematic. Cells marked *TBD* have not been assigned on that board's datasheet yet.

#### Main Nano &harr; Driver Nano 3 (Kaushik, ribbon header J2 on the driver board)

| Pin | From | To | Type | Description |
|---|---|---|---|---|
| 1 | Main Nano UART TX: its code sends joint 3 on UART3 (`UART3_Write`); pin RC0 to be confirmed | Driver Nano 3 RC7 (UART1 RX, weak pull-up on), J2-1, test point TP6 | Digital, UART | Target for linear actuator B: one raw byte, the joint angle in whole degrees (0&ndash;255), sent once per new set of angles, 9600 8N1, 3.3 V logic. Driver Nano 3 turns the N20 to that angle |
| 2 | Driver Nano 3 RC6 (UART1 TX), J2-2, test point TP7 | Main Nano UART3 RX (pin RC1 to be confirmed) | Digital, UART | ASCII line `I,<ax_mg>,<ay_mg>,<az_mg>,<peak_jerk_mgps>,<imu_ok>,<pot_deg>\n` (MPU-6050 IMU and pot P-3), 20 Hz, 9600 8N1, 3.3 V logic; not read by the main Nano's code yet |
| 3 | &ndash; | Driver Nano 3 J3-1 (spare header, no Nano pin) | Digital | Not used |
| 4 | &ndash; | Driver Nano 3 J3-2 (spare header, no Nano pin) | Digital | Not used |
| 5 | &ndash; | Driver Nano 3 J3-3 (spare header, no Nano pin) | Digital | Not used |
| 6 | &ndash; | Driver Nano 3 J3-4 (spare header, no Nano pin) | Analog | Not used |
| 7 | &ndash; | Driver Nano 3 J3-5 (spare header, no Nano pin) | Analog | Not used |
| 8 | Main Nano GND | Driver Nano 3 GND | Ground | Shared ground reference for the UART; no power on the ribbon |

Status (11 Dec 2026): Driver Nano 3's side was tested in the MPLAB X debugger (IMU line data valid, a 90&deg; command reached its target, unplugged RC7 stays idle). The ribbon link was then verified with a direct ribbon from the main Nano: angles 10, 10, 20, 10 and 198 entered on its IR remote arrived as clean bytes on pin 1 and the motor turned to them. A loopback through J2 and the ribbon also passed. Through the daisy chain (Preston → Akshan → Bex → Driver Nano 3) the bytes first did not arrive; after the chain was reseated, a 60&deg; command came through and the motor followed it. Closed-loop control on the coupled pot P-3 is built but not yet run on the board.

#### Main Nano &harr; Driver Nano 1 (Akshan)

| Pin | From | To | Type | Description |
|---|---|---|---|---|
| 1 | Main Nano RA0 (UART TX, to be confirmed) | Driver Nano 1 RF0 (UART RX) | Digital, UART | Servo position commands |
| 2 | Driver Nano 1 RF1 (UART TX) | Main Nano RA1 (UART RX, to be confirmed) | Digital, UART | Servo status |
| 3&ndash;5 | &ndash; | &ndash; | Digital | Not used |
| 6&ndash;7 | &ndash; | &ndash; | Analog | Not used |
| 8 | Main Nano GND | Driver Nano 1 GND | Ground | Shared ground reference |

#### Main Nano &harr; Driver Nano 2 (Bex)

| Pin | From | To | Type | Description |
|---|---|---|---|---|
| 1 | Main Nano RB0 (UART TX, to be confirmed) | Driver Nano 2 UART RX (*TBD*) | Digital, UART | Linear actuator A commands |
| 2 | Driver Nano 2 UART TX (*TBD*) | Main Nano RB1 (UART RX, to be confirmed) | Digital, UART | Pressure and actuator feedback |
| 3&ndash;5 | &ndash; | &ndash; | Digital | Not used |
| 6&ndash;7 | &ndash; | &ndash; | Analog | Not used |
| 8 | Main Nano GND | Driver Nano 2 GND | Ground | Shared ground reference |

---|---|
| 1 | UART: command from the main Nano to the driver Nano |
| 2 | UART: feedback from the driver Nano to the main Nano |
| 3&ndash;5 | Digital, not used |
| 6&ndash;7 | Analog, not used |
| 8 | Ground reference (no power is carried on the ribbon) |

Each board has its own power supply, so the ribbon carries only the UART link and the shared ground reference that UART needs.

---

## Sensors and Actuators

The robotic leg will use multiple components to control movement and monitor its position.

### Actuators

| Component | Purpose | Controller |
|---|---|---|
| Servo motor | Controls one joint | Akshan |
| Linear actuator A | Controls one joint | Bex |
| Linear actuator B | Controls one joint | Kaushik |

The final actuator models and motor drivers have not been selected.

### Sensors

| Component | Purpose |
|---|---|
| IR sensor | Receives commands from a remote |
| Pressure sensor | Detects contact or applied pressure |
| IMU | Measures orientation and movement |
| Actuator position sensors | Measure joint position for closed-loop control and range limits |

### Status Indicators

The system will use LEDs to provide visual information about its operation.

| Indicator | Proposed Purpose |
|---|---|
| RGB LED | Displays overall system status |
| Local status LEDs | Display individual controller or joint status |

The final LED colors and meanings will be assigned during programming.

---

## Safety and Error Handling

Safety is important because the robotic leg contains moving joints and actuators.

The software must prevent commands from causing movement beyond the allowed joint range.

### Joint Position Limits

The leg does not use limit switches. Each driver Nano knows its joint's position from its own feedback (servo position or the linear actuator's position sensor), and the software keeps every joint inside its allowed range.

Driver Nano 3's motor driver also limits motor current and detects a stall, so its joint is stopped before the motor overheats if it reaches a hard stop or jams.

If a command would move a joint past its allowed range, the driver Nano rejects it and stops at the limit.

### Communication Loss

If a driver Nano loses communication with the main Nano, the affected actuator should stop safely.

The controller should report the communication fault when communication becomes available again.

### Invalid Movement Commands

The software should reject commands that request movement outside the allowed range.

### Fault Response Table

| Condition | Proposed Response |
|---|---|
| Joint position limit reached | Stop movement farther into the limit |
| Motor stall or over-current | Stop the motor and report a fault |
| Communication lost | Stop the affected actuator |
| Invalid command | Reject the command |
| Sensor error | Report a fault |
| Startup | Keep motors stopped until initialization finishes |
| Stop command | Stop commanded movement |

---

## Message Structure Design and Decisions (Final)

The proposal above planned a framed message with destination, command, value and status fields, and named commands such as MOVE, STOP and STATUS. The final design is much simpler, and the reasons are below.

* **One UART per joint instead of a shared bus with addresses.** The main Nano (PIC18F57Q43) has enough UART peripherals to give each driver Nano its own link: joint 1 on UART1, joint 2 on UART2 and joint 3 on UART3. Because each link has only one receiver, a destination field is not needed.
* **One raw byte per update.** The main Nano sends each joint angle as a single byte, `UARTn_Write((uint8_t)angle)`, in whole degrees (0&ndash;255), once each time a new set of angles is entered on the IR remote or solved by inverse kinematics. With only one command type (go to this angle), a command field and framing characters are not needed, and a driver acts on a new angle within about 1 ms of the byte arriving (one byte at 9600 baud).
* **Hold the last command.** Because the main Nano sends a byte only when an angle changes, the drivers hold the last target until a new byte arrives, instead of stopping on a communication timeout.
* **Return line kept, but optional.** Driver Nano 3 sends an ASCII line `I,<ax_mg>,<ay_mg>,<az_mg>,<peak_jerk_mgps>,<imu_ok>,<pot_deg>` at 20 Hz. The main Nano's code does not read it yet, so the line is used for bench testing and is kept for later use.
* **Robustness on the receiving end.** Each byte with a UART framing error is dropped, and the receive pin has a pull-up so an unplugged ribbon idles high instead of producing stray bytes.

## Top 5 Software Design Changes Since the Proposal

1. **Framed command messages replaced by a single raw byte.** The proposal's [message structure](#proposed-message-structure) had destination, command, value and status fields. When the main Nano's code was written, the only command any driver needed was a target angle, and each driver already had its own UART. Sending one byte per joint removed the parsing and framing code on both ends and made the link easy to test by sending single bytes from a PC. The cost is that there is no checksum, so the drivers drop bytes with framing errors and clamp each angle to the joint's safe range. This changes step 6 of the [main controller process](#main-controller-process) ("send movement commands") and step 2 of the [driver controller process](#driver-controller-process) ("wait for a valid command").

2. **Communication-loss stop turned off.** The proposal's [communication loss](#communication-loss) rule stopped a driver when commands stopped arriving. The main Nano sends a byte only when an angle changes, so with a timeout every joint would stop between remote entries. The drivers now hold the last target, and the motor stops when it reaches it. A comm-loss timeout can be turned back on with one build flag if the main Nano later sends angles periodically.

3. **Feedback is not read by the main Nano yet.** Step 7 of the [main controller process](#main-controller-process) ("receive feedback from the sensors") and step 7 of the driver process were planned as a two-way exchange. In the final code the main Nano only transmits. Driver Nano 3 still sends its IMU and pot data, which was used during testing to watch the joint from a PC, but fault checks now run on each driver board on its own (step 6 of the driver process) instead of on the main Nano.

4. **Stall detection moved from current sensing to a move timeout.** The proposal's [fault responses](#fault-response-table) used motor current to detect a stall. On Driver Nano 3 the on-board DRV8833 failed during bring-up, and the replacement L298N module's current bypasses the board's sense resistor. The driver software now stops the motor with a stall fault if a move has not reached its target within 3 s, which also catches a motor wired to turn its position pot the wrong way.

5. **Open-loop fallback for position.** Each joint was planned to run closed loop on its position sensor. To test the communication link before Driver Nano 3's pot P-3 was coupled to its motor, the driver software gained an open-loop mode that estimates the angle from drive time and a measured motor speed (433°/s). The final build runs closed loop on the coupled pot, and the open-loop mode remains as a build option for bench tests. This affects step 4 of the [driver controller process](#driver-controller-process) ("control the assigned motor or actuator").

## Development Status

The team's final design uses UART at 9600 baud, 8N1, on ribbon pins 1 (main Nano to driver), 2 (driver to main Nano) and 8 (GND), with the raw-byte angle format above. For the final system the main Nano's signal reaches Driver Nano 3 through a daisy chain: Preston's main Nano → Akshan's board → Bex's board (pass-through) → Driver Nano 3. This path was verified on 11 Dec 2026 (angles 10, 10, 20, 10, 198 and 60 received and followed). Details of each board are on the individual datasheets linked on the [home page](index.md).

## External Design Review — Architecture Rationale

The team selected four PIC18F57Q43 Curiosity Nano boards to separate movement planning from individual hardware control. Preston's main controller handles kinematics and system coordination. Akshan's controller handles the servo and proposed display. Bex's Driver Nano 2 handles linear actuator A, pressure feedback, limit switches, and its status indicator. Kaushik's controller handles the linear actuator B joint, IMU data, and sensor feedback. This allocation matches the team responsibilities documented above and makes it possible to develop and troubleshoot each subsystem separately.

UART is the planned method for sharing movement commands and status. The block diagram and message structure must be read together: the diagram identifies the devices and connections, while the message section describes what information is intended to cross those connections. Actual UART wiring, pin configuration, and communication timing must be verified before integration.

### Product requirement traceability

| Project need | Proposed implementation | Verification still required |
| --- | --- | --- |
| Coordinated leg movement | Main controller kinematics and commands to driver boards | Joint movement test |
| Actuator and servo control | Assigned driver controllers | Electrical and mechanical testing |
| Joint travel limits | Limit-switch inputs on driver boards | End-of-travel and fault tests |
| Sensor feedback | Pressure sensor and IMU routed through assigned controllers | Sensor calibration and reporting |
| Inter-controller communication | UART messages | End-to-end communication test |
| Safe response to communication loss | Planned motion-stop behavior | Timeout and recovery testing |

The current block diagram represents the intended design, not a completed verification of these requirements.

## Editable Diagram Source

[Download the team block diagram source](images/team-block-diagram.drawio)
