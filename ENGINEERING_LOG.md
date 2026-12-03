# Engineering Log — CRFC Center Robot

University of Evansville, Department of Electrical Engineering
EE-495 Senior Project Phase I
Team: CRFC Robot Alpha (Yiheng Ji, Yiyuan Chen, Mengyang Liu, Haoyang Li)

## Week 1 — Team Introduction & Proposal Development
- Met with the UE Robotic Football team, introduced members, and went over club goals and the CRFC competition overview.
- Developed the project proposal and confirmed our team's assignment for the Center Robot.

## Week 2 — Center Robot Rules Confirmation & Initial Design
- Confirmed the CRFC rules and constraints for the Center Robot position.
- Worked on initial design concepts for the offensive Center role (blocking and ball snapping).

## Week 3 — Component Research & Initial BOM
- Researched and compared key components, including drive motors, motor drivers, wheels, batteries, and the ESP32 controller.
- Confirmed major components (motors and motor driver) and put together the initial Bill of Materials: [Initial BOM](https://docs.google.com/spreadsheets/d/1q3JAmJztOiQMbTtoJvZPfLq6iDdpXRDn_iPsvx0iK1o/edit?usp=sharing).

## Week 4 — Component Selection
- Clarified final component selections and began ordering major parts.
- Started CAD work for the Center Robot.

## Week 5 — Initial CAD Design
- Completed the initial CAD design using Autodesk CAD and defined the overall outer profile and dimensions of the robot: [Initial CAD (`Robot_R9_FULL.step.zip`)](https://github.com/Mengyang915/CRFC-Center-Robot/blob/main/CAD/Robot_R9_FULL.step.zip).

## Week 6 — CAD Improvement
- Switched to SolidWorks to continue the 3D design for better accuracy and modified the motor design, focusing on the motor connection parts.
- Completed the System Requirements Specification (SyRS) for the CRFC Center Robot.

## Week 7 — Manufacturing Troubleshooting & Prototype Pivot
- **Troubleshooting:** The custom CAD design required metal mounting brackets, which were too expensive and would take too long to fabricate before the Combine. Switching those brackets to 3D-printed parts risked not having enough structural strength.
- **Solution:** Decided to build a temporary prototype using the basic starter-robot drivetrain layout first so we could qualify in time for the Fall Combine.
- Bench-tested the ESP32, motor controller interface, and PS4 Bluetooth pairing.

## Week 8 — Prototype BOM & Top Snap CAD Design
- Put together a temporary Prototype BOM (3S 11.1 V power setup, busbars, buck converter, ESP32 breakout, LED strip, HDPE base, and 3D-printing filament) specifically to get a working prototype ready to qualify for the Combine: [Prototype BOM](https://docs.google.com/spreadsheets/d/1azHrjtE-r2KG5p4m5sjl5SMAeUanqQK8LJKhm-RWEC8/edit).
- Designed the 3D CAD model for the top ball-snapping mechanism: [Top Snap CAD (`START_ROBOT_HOPPER_CLOSED.step`)](https://github.com/Mengyang915/CRFC-Center-Robot/blob/main/CAD/START_ROBOT_HOPPER_CLOSED.step).

## Week 9 — Robot Assembly & Integration
- Assembled the Combine prototype using the Prototype BOM parts (HDPE chassis, starter drivetrain, 150 A busbars, LM2596S buck converter, status LED strip, perimeter bumper, kill switch, and ESP32 electronics) and finished wiring.
- Integrated the top snapping mechanism and ran initial drive and control checks.

## Week 10 — Combine Preparation
- Modified the ball-snapping mechanism in both code and mechanical structure, including a new 3D design iteration.
- Finished final repairs, driver practice, and packing for the 2026 CRFC Fall Combine.

## Week 11 — 2026 CRFC Fall Combine
- Competed at the 2026 CRFC Fall Combine with the prototype robot and qualified in Combine testing (passed safety inspection, Block & Tackle at 12.77 s, Strength Test at 45 lbs): [2026 Fall Combine Results](https://stats.thecrfc.org/combine-results).
- Used this prototype's competition runs to evaluate real-world power needs, pushing force, wireless pairing in a crowded venue, and ball-snapping performance before ordering our final components.

## Week 12 — Combine Future Plan for Improving & Optimized BOM
- Reviewed our 2026 Fall Combine prototype results and finalized the design optimization plan for our actual Center Robot build:
  - **Power Supply, Voltage Allocation & Current Design:** Worked out the full power distribution and current budget. Separated the high-current propulsion bus (6S 22.2 V 10000 mAh 100C LiPo powering a RoboClaw 2×60A dual motor controller for up to 60 A per channel) from an independent 5 V logic rail (3.7 V LiPo with a PowerBoost 1000 boost converter) so heavy motor current draws do not cause voltage sag or resets on the ESP32.
  - **Drivetrain & Pushing Upgrade:** Replaced the temporary starter-robot drivetrain (45 lbs in the Combine Strength Test) with our actual target drivetrain—dual 24 V AmpFlow brushed motors, 6 in. HiGrip drive wheels, and 3 in. aluminum omni wheels—to increase pushing force, traction, and turning control.
  - **PS4 Pairing & Snapping Fixes:** Planned ESP32 Bluetooth MAC-address locking to stop the PS4 controller from connecting to nearby robots, along with structural and code refinements for cleaner first-press ball snapping.
- Submitted the design-optimized Bill of Materials (our actual target Center Robot components) and UE SECS Purchase Request Form: [Optimized Final BOM](https://docs.google.com/spreadsheets/d/1ndT6WgQQA6YJ2aLo2wD7SfrB0anf2QIKU5oD5_XRA3o/edit).
