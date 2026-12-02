# mopo-robo
Code for the Mobridge-Pollock robotics team

**2026-2027 Code Documentation**

PURPOSE: 
- Allow the robot to move and interact with its environment, scoring as many points as possible as efficiently and quickly as possible while maintaining natural-feeling controls.

LAYOUT: 
- Axis 3: Left motor, channel 3
- Axis 2: Right motor, channel 11
- Buttons R1 and R2: Forklift motor, channel 2
- Button L1: Servo motor, channel H

TECHNIQUES: 
- Used the code from last year as a starting point, drastically reducing the time it took to test and fix.
- Uploaded code to GitHub instead of Google Drive for better organization

TOOLS:
- VEXcode in a web browser
- ChromeBook

VERSION NUMBER NAMING SYSTEM:
x.x.x
- The first digit is for final competition versions: 1 is for state, 2 is for region. Version 0 is for prototyping purposes only.
- The second digit is for major changes: adding/removing systems/devices, restructuring, major optimizations, etc. 
- The third digit is for minor changes: small bug fixes, minor optimizations, etc.

CHANGELOG:

v0.1.0:
- Created the first code version
- Created basic movement controls with placeholder values for voltage

v0.1.1:
- Flipped an inequality in motor 2, which made it so the motor could only move in reverse 
- Inverted values in motor 1 to make it go the correct direction

v0.2.0
- Converted code from Blocks to Python
- Added comments to make the code easier to read

v0.2.1
- Changed right motor from port 2 to port 11

v1.0.0
- Added servo motor
- Labelled as competition version

v1.1.0
- Readded motor groups that were lost during a programming device change
- Added fork motor

v1.2.0
- Changed servo motor so that it would actually move
- Made it so the default servo position was in instead of out
- Changed motors to motor controllers so the brain could read them better
- Changed voltage values in motor code from the original placeholders for optimal speed

v1.2.1
- Changed forklift motor controls to make it more intuitive to use.

v2.0.0
- Added a label to the brain screen
- Changed port 1 motor controller to port 3

v2.0.1
- Fixed screen label

v2.1.0
- Added code for autonomous driving with placeholder values for time
- Slightly edited screen display

v2.2.0
- Added second side for autonomous driving
- Edited times for autonomous driving

v2.2.1
- Changed times for autonomous again
