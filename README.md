# AnbarBot-VHDL

A VHDL-based smart warehouse robot control system with six robots, mission assignment, collision detection, battery management, storage control, fault handling, and statistics tracking.

## Features

- Six-robot warehouse control system
- Automatic robot selection
- Mission assignment by target coordinates
- Collision detection between active robots
- Battery usage and charging logic
- Robot fault and repair handling
- Storage management for 24 locations
- System statistics counters
- Full testbench for simulation

## Project Files

| File | Description |
|---|---|
| `AnbarBot_Robot.vhd` | Controls each robot state, movement, battery, fault, and repair |
| `AnbarBot_EntekhabRobot.vhd` | Selects the best available robot for a mission |
| `AnbarBot_Barkhord.vhd` | Detects collision between busy robots |
| `AnbarBot_Anbar.vhd` | Manages 24 warehouse storage locations |
| `AnbarBot_Amar.vhd` | Counts missions, collisions, faults, and storage errors |
| `AnbarBot_Top.vhd` | Connects all modules together |
| `AnbarBot_tb.vhd` | Testbench for system simulation |

## Robot Selection Logic

A robot can be selected only if:

- It is not busy
- It is not faulty
- Its battery level is at least 20%

Among valid robots, the robot with the shortest Manhattan distance to the target is selected.

If no robot is available:
```text
selected_robot_out = 111

## Robot IDs

| Robot | ID |
| Robot 0 | `000` |
| Robot 1 | `001` |
| Robot 2 | `010` |
| Robot 3 | `011` |
| Robot 4 | `100` |
| Robot 5 | `101` |
| No robot available | `111` |

## Simulation

Compile the files in this order:

text
AnbarBot_Robot.vhd
AnbarBot_EntekhabRobot.vhd
AnbarBot_Barkhord.vhd
AnbarBot_Anbar.vhd
AnbarBot_Amar.vhd
AnbarBot_Top.vhd
AnbarBot_tb.vhd

Run in ModelSim:

tcl
vsim work.AnbarBot_tb
add wave *
run 600 ns

## Testbench Scenarios

The testbench includes:

- System reset
- Mission request
- Valid storage write
- Invalid storage write
- Robot fault
- Robot repair
- Second mission request

## Technologies

- VHDL
- ModelSim
- Digital Logic Design
- Finite State Machine

## Author

Marjan Abbasi  
Computer Engineering Student  
GitHub: [mrjnabbasii-glitch](https://github.com/mrjnabbasii-glitch)
