# Elevator Code Architecture

## General
- Internally, **ALL** units should be in meters. Only use inches/feet/millimeters/encoder counts when outputting and inputting to/from shuffleboard
- Logging should be put in Robot.java as an infrequent periodic (maybe every 100ms). We can interpolate between these values when viewing the logs as a graph

## Constants
- PID control
- Max acceleration/max velocity/other values needed for trapezoid profile
- Zone upper and lower limits including absolute min and absolute max, all as an enum
- Maximum forward/reverse output
- Control loop enum (closed loop joystick, open loop joystick, or closed loop button control?)
- 4 stages total: STOWED, MID, HIGH, and EXTENDED

## Pre-Constructor
- Two motors for left and right as an array
- Limit switch as digital input
- Configure trapezoid profile
- Declare shuffleboard publishers/subscribers
- Is elevating boolean (true = actively moving motors towards setpoint)
- Elevator height double

## Constructor
- No subsystem requirements/parameters
- Iterate over both motors in for loop
- Configure PID/other constant values from constants
- Set inversion types
- Set right motor to follow left motor

## Getters/Setters
- Values we can get/set:
- Percent output
- Encoder position
- Desired setpoint
- Desired zone/position
- Control mode
- Is elevating (should update automatically)

## Shuffleboard
- Add elevator subsystem to smartdashboard/shuffleboard
- All print-out values should be on shuffleboard in its own tab, **NOT** on smartdashboard or on the tabs of any other subsystems
- Init shuffleboard function called in constructor (required for NetworkTables 4)
- All values printed to shuffleboard. All in italics are still printed out even when CAN utilization is limited:
  - _Current elevator height (meters)_
  - Current elevator height (inches)
  - _Commanded elevator height (meters, taking limits into account)_
  - Commanded elevator height (inches, taking limits into account)
  - _Current elevator zone_
  - Desired elevator zone
  - Limit switch boolean
  - Control loop mode

## Periodic
- Update shuffleboard
- Switch statement for control loop
  - If in open loop 

## Commands
- Coming soon

## Button Bindings
- Coming soon

## Simulation
- Coming soon

## Autonomous
- Coming soon

## Test Mode
- Coming soon
