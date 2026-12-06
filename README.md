# Arduino Robotic Arm

A four-servo robotic arm prototype developed as part of a school robotics project. The build combines a 3D-printed structure, an Arduino Nano and servo-driven joints, with computer-based controls created using HTML and JavaScript.

The project documents the process of assembling, programming and testing a working arm prototype.

## Project overview

The arm demonstrates coordinated movement across four servo-driven joints. It was assembled and tested as a physical prototype and demonstrated during the school's robotics lab inauguration.

## Hardware

- Arduino Nano
- 4 servo motors
- 3D-printed arm components
- External servo power supply
- Connecting wires and mechanical fasteners

The repository does not currently specify the exact servo model or a complete wiring diagram. Confirm the actual hardware before reproducing the build.

## Control flow

~~~text
Computer Control Interface
          |
          v
   Arduino Nano
          |
          v
     Servo Outputs
          |
          v
  Four Arm Joints
~~~

The project notes describe an HTML/JavaScript interface used to control the arm from a computer. The exact communication protocol and interface source should be documented alongside the relevant code.

## Build and testing notes

The build involved assembling the printed parts, mounting and wiring the servos, programming the Arduino Nano and testing joint movement. During assembly, a damaged servo was replaced before the final prototype was tested.

The existing repository also contains project photographs and compiled firmware artifacts. A reproducible build guide, source sketch location and wiring diagram still need to be added.

## Future improvements

- Publish the complete Arduino sketch and wiring diagram.
- Document the computer-to-Arduino communication protocol.
- Add joint calibration and safe movement limits.
- Add inverse kinematics for target-position control.
- Explore camera-based object detection and pick-and-place automation.

## Project distinction

This repository documents the earlier Arduino Nano prototype. It is separate from the newer `Advance-Robotic-Arm` project, which is intended to add overhead-camera vision and computer-assisted pick-and-place.

## License

No open-source license is currently specified. All rights remain with the repository owner unless a license is added.
