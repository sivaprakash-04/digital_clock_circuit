
# DIGITAL CLOCK USING DIGITAL LOGIC

A digital clock designed using counter ICs, logic gates, BCD-to-seven-segment drivers, and six display digits.

**Presented By:** SIVA PRAKASH M

## 1. PROJECT OVERVIEW
The project measures elapsed time and displays hours, minutes, and seconds in HH:MM:SS format.
The main objective is to create a digital clock using digital logic components.
It uses a stable clock signal and counter stages to maintain time.

## 2. SYSTEM ARCHITECTURE
The system consists of the following functional blocks:
- Clock / Pulse Input
- Counter Stages (74HC93)
- Logic Control (74HC08 / 74HC32)
- BCD Display Driver (CD4511)
- Six Seven-Segment Displays

## 3. HARDWARE COMPONENTS
| Component | Function |
|---|---|
| 74HC93 | 4-bit ripple counter |
| CD4511 | BCD-to-seven-segment decoder |
| 74HC08 | AND gate IC |
| 74HC32 | OR gate IC |
| Resistors | Limit display segment current |
| Seven-Segment Display | Displays time |
| Breadboard | Circuit implementation |
| Jumper Wires | Circuit connections |
| Clock Source | Provides timing pulses |

## 4. BUILD PROCESS
1. Planned the clock architecture and timekeeping stages.
2. Prepared breadboards and placed the ICs.
3. Built counter stages using 74HC93 ICs.
4. Added 74HC08 and 74HC32 for logic control.
5. Connected CD4511 display drivers.
6. Integrated six display digits for HH:MM:SS.
7. Applied clock pulses and checked time progression.

## 5. IMPLEMENTATION
The circuit is divided into three sections:
- Top Section: Six digits display HH:MM:SS.
- Middle Section: Counter, decoder, and resistor networks.
- Lower Section: Rollover logic and clock connections.

## 6. WORKING PRINCIPLE
1. Pulse Input: Clock source generates regular pulses.
2. Binary Counting: Counters track seconds, minutes, and hours.
3. Logic Control: AND/OR gates manage rollover conditions.
4. Digit Decoding: CD4511 converts BCD into display patterns.
5. Visual Output: Six displays show the current time.

## 7. TESTING AND VALIDATION
- Check power supply polarity and IC voltage.
- Verify clock pulse operation.
- Check correct digit mapping.
- Test seconds-to-minutes rollover.
- Test minutes-to-hours rollover.
- Verify hour-cycle transitions.
- Check display wiring and current-limiting resistors.

## 8. PROJECT OUTCOME
The project demonstrates digital timekeeping using counters and logic gates.
It combines modular counter design, logic control, and display decoding.
The breadboard implementation integrates all six display digits.

## 9. FUTURE IMPROVEMENTS
- Add a regulated power supply.
- Label clock, reset, and carry signals.
- Create a detailed circuit schematic.
- Implement the design using a PCB.
- Add a protective enclosure.

## CONCLUSION
A digital clock works through stable timing pulses, accurate counter sequencing, correct rollover logic, and reliable seven-segment decoding.
