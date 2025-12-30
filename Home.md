## Project Purpose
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

**v1.0:**

[qt_joy.webm](https://github.com/serkanMzlm/QT-ROS2-Joystick/assets/74418302/1093c2bf-77d2-40e3-9b08-3631efae21ea)

**v2.0:**

[Screencast from 09-01-2025 21:21:28.webm](https://github.com/user-attachments/assets/9cb52734-c413-42d4-ae94-59be2bc1b3ea)

**v3.0:** Coming soon...

## Project Evolution and Versioning
**v1.0 – Basic Joystick Interface:** This version serves as the initial functional baseline of the project.

- Qt-based graphical interface
- ROS2 integration
- Publishing button and analog joystick inputs via ROS2 topics
- Proof-of-concept level functionality

---

**v2.0 – GUI Enhancement Attempt (Discontinued):** This version was intentionally discontinued in favor of a more comprehensive architectural redesign.

- Improved and more modern UI design
- Additional panels and layout components
- GUI-only development
- Communication and system integration not completed

---

**v3.0 – Integrated Ground Control System (Current):** With v3.0, the project transitions into a full-featured control and monitoring platform rather than a standalone joystick application. (Coming soon...)

**Key capabilities:**
- Modern, modular Qt-based interface
- Simultaneous ROS2 and MAVLink support
- Manual and joystick-based robot control
- Visualization of incoming robot data:
- Telemetry
- Sensor and status information
- Built-in camera display
- Automated USB-based communication with supported control boards
- Extensible protocol and hardware architecture
- This version is designed with operational deployment and future scalability in mind.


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


