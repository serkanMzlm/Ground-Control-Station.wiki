This project aims to develop a modern, extensible, and multi-protocol Ground Control Interface for remote control and monitoring of robotic systems.

Initially designed as a simple joystick-based control interface, the project has evolved into an integrated platform that consolidates:

- Robot control
- Telemetry monitoring
- Camera visualization
- Hardware communication

The project is designed to serve as a flexible foundation rather than a closed-end product.

For feature requests, improvement suggestions, or issues related to the project, please use the relevant repository [issue or discussion](https://github.com/serkanMzlm/Ground-Control-Station/issues) sections to share your questions and feedback.

**Core objectives:**

- Enable centralized control of robots and autonomous systems
- Provide real-time telemetry, sensor, and camera data to operators
- Support scalable integration with multiple communication protocols and hardware
- Deliver a modern, clean, and operationally reliable user experience

## System Requirements
- **Operating System:** Ubuntu 22.04 LTS (Jammy Jellyfish)
- **Qt Version:** 6.8
- **ROS2:** Humble Hawksbill
- **MAVLink:** MAVLink C libraries are required on the system


**Note:** Development, testing, and integration have been validated exclusively on this version.

## Problems & Solutions

1. It fails to detect the ROS2 libraries:
    - Launch the QT Creator application from the terminal
    - Make sure to run `source /opt/ros/humble/setup.bash` in the terminal where QT Creator is launched
2. The application not working on the Windows side.
    - ROS2 launches for Linux should be initiated via the command prompt (cmd).


