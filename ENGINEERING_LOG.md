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

## Week 7 — Manufacturing Troubleshooting & Drivetrain Pivot
- **Troubleshooting:** The custom CAD design required metal mounting brackets, which were too expensive and would take too long to fabricate before the Combine. Switching those brackets to 3D-printed parts risked not having enough structural strength.
- **Solution:** Adopted the basic starter-robot motor/drivetrain layout first so we could build and qualify the robot in time for the Fall Combine.
- Bench-tested the ESP32, motor controller interface, and PS4 Bluetooth pairing.

## Week 8 — Combine Prototype BOM & Top Snap CAD Design
- Put together the revised Bill of Materials (BOM) for the Combine prototype build: [Combine Prototype BOM](https://docs.google.com/spreadsheets/d/1azHrjtE-r2KG5p4m5sjl5SMAeUanqQK8LJKhm-RWEC8/edit).
- Designed the 3D CAD model for the top ball-snapping mechanism: [Top Snap CAD (`START_ROBOT_HOPPER_CLOSED.step`)](https://github.com/Mengyang915/CRFC-Center-Robot/blob/main/CAD/START_ROBOT_HOPPER_CLOSED.step).

## Week 9 — Robot Assembly & Integration
- Assembled the HDPE chassis, installed the starter drivetrain, wheels, perimeter bumper, kill switch, status LED strip, and ESP32 electronics, and finished wiring.
- Integrated the top snapping mechanism and ran initial drive and control checks.

## Week 10 — Combine Preparation
- Modified the ball-snapping mechanism in both code and mechanical structure, including a new 3D design iteration.
- Finished final repairs, driver practice, and packing for the 2026 CRFC Fall Combine.

## Week 11 — 2026 CRFC Fall Combine
- Competed at the 2026 CRFC Fall Combine and qualified in Combine testing (passed safety inspection, Block & Tackle at 12.77 s, Strength Test at 45 lbs): [2026 Fall Combine Results](https://stats.thecrfc.org/combine-results).
- Used this robot as a working prototype and recorded competition observations on pushing force, wireless pairing in a crowded venue, and ball-snapping performance.

## Week 12 — Combine Future Plan for Improving & New BOM Submission
- Reviewed our 2026 Fall Combine results and organized the future improvement plan for the next Center Robot iteration:
  - **Drivetrain & Pushing Power:** Upgrade from the starter drivetrain (45 lbs in the Strength Test) to dual 24 V AmpFlow brushed motors, a RoboClaw 2×60A dual motor controller, 6S 22.2 V LiPo power, 6 in. HiGrip drive wheels, and 3 in. aluminum omni wheels to increase pushing force, traction, and turning agility.
  - **PS4 Bluetooth Exclusive Pairing:** Fix the cross-pairing issue seen at the Combine (where the PS4 controller occasionally connected to nearby robots) by locking the ESP32 firmware to a dedicated controller MAC address and re-testing with multiple active controllers nearby.
  - **Ball-Snapping Reliability:** Refine the top snapping geometry and actuator code so the football releases cleanly on the first button press without jiggling.
- Submitted the upgraded Bill of Materials (BOM) and UE SECS Purchase Request Form for the improved Center Robot: [New BOM](https://docs.google.com/spreadsheets/d/1ndT6WgQQA6YJ2aLo2wD7SfrB0anf2QIKU5oD5_XRA3o/edit).
