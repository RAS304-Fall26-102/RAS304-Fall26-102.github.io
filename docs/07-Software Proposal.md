

# Software Design

## Overview

The purpose of this software design (first written as the software proposal) is to explain how our team plans to control one leg of a six-legged robotic spider.

The design uses four PIC18F57Q43 Curiosity Nano microcontrollers. One Nano handles the main calculations and commands, while the other three control motors, actuators, and sensors.

The software is still in development. Component choices, pin assignments, and communication settings will be updated as the team completes the design.

## Table of Contents

1. [Software Architecture](#software-architecture)
2. [Software Flow](#software-flow)
3. [Communication Between Nanos](#communication-between-nanos)
4. [Safety and Error Handling](#safety-and-error-handling)
5. [Testing and Next Steps](#testing-and-next-steps)

---

## Software Architecture

The system uses one main controller and three driver controllers.

The main Nano calculates where the leg should move. The driver Nanos receive commands, control their assigned components, and return sensor information.

| Controller | Team Member | Responsibilities |
|---|---|---|
| Main Nano | Preston | Kinematics, IR remote, RGB LED, communication |
| Driver Nano 1 | Akshan | Servo motor and proposed display |
| Driver Nano 2 | Bex | Linear actuator A, pressure sensor, status LED |
| Driver Nano 3 | Kaushik | Linear actuator B joint (N20 gearmotor with rotary-pot position feedback), MPU-6050 (GY-521) IMU (acceleration and jerk), UART feedback |

### Leg Control Block Diagram

![Leg Control Block Diagram](images/leg-control-block-diagram.png)

*Figure 1: Proposed control architecture showing the main Nano and three driver Nanos.*

The main Nano acts as the central controller. Each driver Nano is responsible for its assigned hardware.

The final motor drivers, wiring, and display are still being selected.

**Note:** All communication between the Nanos uses UART. Any older I2C/Serial labels in the diagram will need to be updated. Each Nano has its own power supply; the ribbon cables carry only UART and a ground reference.

### Main Nano

The main Nano is responsible for:

- Reading commands from the IR remote
- Calculating the desired leg position
- Performing kinematics calculations
- Sending movement commands
- Receiving sensor feedback
- Updating the RGB status LED
- Detecting communication or system faults

### Driver Nano 1

Akshan's Nano is responsible for:

- Receiving servo position commands
- Controlling the servo motor
- Reporting servo status
- Operating the proposed diagnostic display

### Driver Nano 2

Bex's Nano is responsible for:

- Receiving actuator commands
- Controlling linear actuator A
- Reading the pressure sensor
- Updating the local status LED
- Sending feedback to the main Nano

### Driver Nano 3

Kaushik's Nano is responsible for:

- Receiving the linear actuator B joint target from the main Nano over UART (one byte: the joint angle in degrees)
- Driving the joint's N20 6 V gearmotor with closed-loop position control. The board's DRV8833 driver failed during bring-up, so an L298N module, driven from two of the board's debug-LED pins, runs the motor until it is replaced
- Reading rotary potentiometer P-3 for the joint's position (coupled to the motor for closed-loop position control; its angle is also reported)
- Monitoring motor current for stall detection when the DRV8833 is fitted (0.61 A current limit), and stopping the motor if the position sensor reads out of range
- Reading the MPU-6050 (GY-521) IMU module over I2C at 200 samples per second and computing jerk
- Sending IMU data (acceleration and jerk) to the main Nano over UART at 20 Hz

Driver Nano 3 is powered by its own 9 V supply. Its only connection to the main Nano is the UART link (pins 1 and 2 of the ribbon cable) and a ground reference (pin 8). Full details are on [Kaushik's datasheet](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/).

---

## Software Flow

The software will run continuously while the robotic leg is powered.

The main controller calculates movement and sends commands. The driver controllers carry out the commands while monitoring sensors and limits.

### Software Flow Diagram

![Software Flow Diagram](images/software-flow-diagram.png)

*Figure 2: Proposed software flow showing movement commands and sensor feedback.*

### Main Controller Process

1. Start the program.
2. Initialize communication and hardware.
3. Read input from the IR remote.
4. Determine the requested leg movement.
5. Calculate the joint positions using kinematics.
6. Send movement commands to the driver Nanos.
7. Receive feedback from the sensors.
8. Check for faults or limit conditions.
9. Update the RGB status LED.
10. Repeat the process.

### Driver Controller Process

1. Initialize the assigned hardware.
2. Wait for a valid command.
3. Check whether the requested movement is allowed.
4. Control the assigned motor or actuator.
5. Read the connected sensors.
6. Check the joint position against its allowed range.
7. Send feedback to the main Nano.
8. Repeat until the system is stopped.

Each driver Nano can handle its assigned tasks independently after receiving a valid command.

---

## Communication Between Nanos

The team currently plans to use UART communication between the Nanos.

UART allows controllers to exchange commands and feedback through serial communication.

The Driver Nano 3 link format is defined below for system verification. The channels, pin assignments and message formats of the other links have not been finalized.

### Proposed Communication Messages

| Message | Direction | Purpose |
|---|---|---|
| Position command | Main to driver | Requests movement |
| Speed command | Main to driver | Changes actuator or motor speed |
| Sensor feedback | Driver to main | Reports sensor readings |
| Limit warning | Driver to main | Reports that a joint reached its position limit or stalled |
| Motor status | Driver to main | Reports motor operation |
| Fault message | Either direction | Reports a problem |
| Stop command | Main to driver | Requests a safe stop |

### Proposed Message Structure

| Field | Description |
|---|---|
| Destination | Identifies the receiving Nano |
| Command | Identifies the requested action |
| Value | Contains the position, speed, or other data |
| Status | Reports completion or an error |

The final UART baud rate, wiring arrangement, and message structure will be determined during testing.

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

### Sensor Feedback

The driver Nanos will return information to the main controller.

Planned feedback includes:

- Joint or actuator position
- Pressure sensor readings
- IMU measurements
- Position-limit and stall status
- Motor or actuator status
- Error messages

This information will help the main controller determine whether the leg is operating correctly.

---

## Safety and Error Handling

Safety is an important part of the software because the robotic leg contains moving joints and actuators.

The software must prevent commands from moving the joints outside their allowed range.

### Joint Position Limits

The leg does not use limit switches. Each driver Nano knows its joint's position from its own feedback (servo position or the linear actuator's position sensor), and the software keeps every joint inside its allowed range.

Driver Nano 3's motor driver also limits motor current and detects a stall, so its joint is stopped before the motor overheats if it reaches a hard stop or jams.

If a command would move a joint past its allowed range, the driver Nano rejects it and stops at the limit.

### Communication Loss

If communication between the main Nano and a driver Nano is lost, the affected actuator should stop safely.

The system should also report a communication fault.

### Invalid Commands

The software should reject movement commands that are outside the allowed operating range.

### Fault Responses

| Condition | Proposed Response |
|---|---|
| Joint position limit reached | Stop movement farther into the limit |
| Motor stall or over-current | Stop the motor and report a fault |
| Communication lost | Stop the affected actuator |
| Invalid movement command | Reject the command |
| Sensor error | Report a fault |
| Startup | Keep motors stopped until initialization finishes |
| Emergency stop request | Stop commanded movement |

The exact fault handling will be tested once the hardware is connected.

---

## Testing and Next Steps

The team will test the individual controllers before combining them into the complete leg.

| Test | Expected Result |
|---|---|
| UART communication | Nanos exchange valid commands and feedback |
| Servo control | Servo responds to position commands |
| Linear actuator A | Actuator responds to movement commands |
| Linear actuator B | Actuator responds to movement commands |
| Pressure sensor | Nano receives pressure readings |
| IMU | Nano receives orientation data |
| Position limits | Movement stops at each joint's allowed range |
| IR remote | Main Nano recognizes user commands |
| RGB LED | LED displays the assigned system status |
| Communication failure | Actuators stop safely |

### Items Still Being Finalized

- Servo motor model
- Linear actuator models
- Motor driver circuits
- Final UART connections
- Pin assignments
- Power distribution
- Diagnostic display
- Final software testing

The software proposal will continue to be updated as the team finalizes the hardware and begins programming.


## Version 2.0: Hardware Improvements

Building and testing the first revision of the boards showed several hardware changes that would make the software simpler and the system more reliable. The references below are to [Kaushik's Driver Nano 3 schematic](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/04-Schematic/schematic/) and the [team block diagram](06-team-block-diagram.md); the full list for that board is on its [Hardware V2.0 page](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/08-Hardware-V2/Hardware-V2/).

1. **Star wiring instead of a daisy chain.** In the final system the main Nano's signal for Driver Nano 3 passes through two other boards before it arrives. Every extra connector is another place for a bad contact, and bytes were lost until the chain was reseated. Version 2 would give each driver its own ribbon from the main Nano's board, so a fault in one cable affects only one joint. This matches the one-UART-per-joint software design.

2. **Protected, keyed UART connectors.** On version 1 the ribbon header J2 on Driver Nano 3 connects the UART pins straight to the Nano (UART_RX to RC7 and TP6, UART_TX to RC6 and TP7). Version 2 would add a pull-up resistor and a small series resistor on each UART line, and a shrouded, keyed header on every board, so the cable cannot be inserted backwards or offset and an unplugged cable cannot create stray bytes. The software then no longer has to rely on a weak internal pull-up.

3. **Wire the return line to the main Nano.** The drivers can already send sensor data on ribbon pin 2, but the main Nano does not read it. Routing each driver's TX to a UART RX on the main Nano's board would let the main Nano show faults and IMU events on its status LED, completing steps 7 and 8 of the main controller process.

4. **Hand-solderable motor drivers.** Driver Nano 3's DRV8833 (HTSSOP-16 with a thermal pad, 0.65 mm pitch) failed after solder bridges and rework, and an external L298N module was used instead. Version 2 would use a driver package that can be hand-soldered and inspected, or a socket for a driver module, plus test points on the driver's internal supplies (VINT, VCP) and fault pin.

5. **Current sensing that works with any driver.** The stall check depends on the sense resistor and MCP601 amplifier on Driver Nano 3's schematic, which only see the DRV8833's current. Moving the sense resistor into the motor's ground return would restore current-based stall detection with any driver and let the software drop the move timeout as the only stall check.

6. **Sensors on board connectors, not loose wires.** The GY-521 IMU and the position pot are wired to header pins with loose jumpers. Keyed connectors for each sensor (or the IMU placed on the board) would prevent wiring mistakes and wires pulling loose while the leg moves.

7. **Power that allows USB and the board supply at once.** Driver Nano 3's JP1 shunt must be removed whenever USB is plugged in for programming or monitoring. An ideal-diode or power-mux part would let the board run from its own supply while a PC is connected, which makes debugging the running system safer.

## External Design Review — Software Design Rationale

The software is divided by hardware responsibility to match the four-controller block diagram. The main controller manages movement calculations and distributes commands, while the driver controllers translate those commands into local actuator or servo actions and return sensor and fault information. This organization avoids putting all peripheral handling into the main control loop and gives each team member a subsystem that can be tested independently.

The proposed sequence initializes communication and hardware first, checks relevant inputs, processes a command, applies the permitted output, and reports status. Checking limit switches before and during actuator commands is intended to prevent continued commanded motion into an active travel limit. Communication-loss handling is included because a driver must not continue an old movement command indefinitely when the main controller is no longer communicating.

### Relationship to product requirements

| Requirement | Proposed software behavior |
| --- | --- |
| Coordinate three-joint motion | Main controller computes and distributes joint commands |
| Control assigned motors | Driver controllers interpret and apply local commands |
| Communicate between boards | UART command and status messages |
| Monitor mechanical limits | Driver controllers read limit switches |
| Report operating conditions | Pressure, IMU, and status data returned to main controller |
| Handle faults | Stop commanded motion and report fault status |

### Implementation checks before testing

The team still needs to verify UART routing and message framing, define timeouts and recovery rules, configure the PIC peripherals, and test the stop response with actual actuator hardware. The diagrams above show the intended software flow rather than measured performance.
