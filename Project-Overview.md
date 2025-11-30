# RPi4 System Health Monitor with Web Interface

## Project Overview

### Goals & Motivation
**Goal:** To develop a comprehensive system health monitoring solution for Raspberry Pi 4 that provides real-time telemetry through a web interface, demonstrating full-stack embedded Linux development.

**Motivation:** This project showcases the complete embedded software lifecycle - from custom Linux image creation with Buildroot to userspace application development and web service integration. It provides real world experience with system programming, web technologies, and embedded Linux deployment.

### System Architecture Diagram

<img width="698" height="732" alt="image" src="https://github.com/user-attachments/assets/0f34afeb-0176-41f7-a2cb-9299dadd4feb" />

### Target Build System
- **Buildroot** - Selected for its simplicity, fast build times, and minimal resource footprint, making it ideal for the Raspberry Pi 4 platform.

### Hardware Platform
- **Raspberry Pi 4 Model B (4GB)**

### Open Source Projects
- **lighttpd** - Lightweight web server for serving the monitoring interface
- **Linux Kernel** - Standard kernel with thermal and PWM subsystems enabled
- **No external libraries beyond base Buildroot packages**

### Previous Assignment Content
- **Buildroot customization** from earlier course assignment
- **System programming concepts** from character driver and userspace application development
- **Cross-compilation and deployment** workflows established in previous work

### Course Content Utilization
This project integrates multiple embedded Linux concepts covered throughout the course:
- Custom Linux image creation with Buildroot
- System configuration and kernel customization
- Userspace application development
- System programming (procfs, sysfs interfaces)
- Web server integration and network services
- Embedded deployment and debugging strategies

### New Content & Learning Outcomes
- **Web interface development** for embedded systems
- **Real-time system monitoring** techniques
- **JSON API design** for embedded applications
- **Lightweight web server** configuration and integration
- **Remote monitoring** and management strategies

## Source Code Organization

### Repository Structure





### Source Code Management
- **Primary Repository:** Contains Buildroot configuration and project documentation
- **Buildroot Integration:** Custom package for system monitor daemon
- **Web Content:** Static HTML/CSS/JS files served by lighttpd

## Team Members & Roles
**Project Lead - Jon Holmberg**
- **Role:** Full-stack embedded developer
- **Responsibilities:** 
  - Buildroot configuration and image creation
  - System monitor daemon development
  - Web interface design and implementation
  - System integration and testing
  - Documentation and demo creation

## Project Schedule

### Sprint Overview
The project is organized into three 1-week sprints following Agile methodology:

### Sprint 1: Foundation & Core Monitoring :white_check_mark: COMPLETED - [**Release**](https://github.com/cu-ecen-aeld/final-project-Holmberg18/releases/tag/sprint-1-complete)

**Goal:** Establish basic system monitoring capabilities
- [x] **Task 1:** Buildroot configuration for RPi4 with web server
  - *Definition of Done:* 
       - [x] Custom buildroot image was successfully compiled
       - [x] Raspberry Pi 4 boots to the network login prompt
       - [x] lighttpd web server starts automatically on boot
       - [x] Web interface is accessible via localhost
       - [x] Validated system monitor infrastructure is operational
  - *Status*: ✔️ Complete
  - *Verification*: Successful boot to login prompt, lighttpd auto-starts
  - *Blockers*: None
- [x] **Task 2:** System monitor daemon for temperature reading
  - *Definition of Done:*
       - [x] System monitor daemon starts automatically on boot
       - [x] Successfully reads CPU temperature from the thermal zone
       - [x] Logs temperature to console via `/dev/tty1` every 2 seconds
       - [x] Runs as background process
       - [x] Stable temperature readings (30.7°C - 33.6°C)
  - *Status*: ✔️ Complete
  - *Verification*: Daemon runs at startup, logs temperature every 2 seconds
  - *Blockers*: Sprint 1: Task 1

**Sprint 1 Outcome**: Build process is stable, hardware testing procedure documented. Sprint 1 Project Tasks updated.

### Sprint 2: Web Interface & Data API :white_check_mark: COMPLETED - [**Release**](https://github.com/cu-ecen-aeld/final-project-Holmberg18/releases/tag/sprint-2-complete)
**Goal:** Implement web-based monitoring interface
- **Task 1:** JSON API for system statistics
  -  *Definition of Done:*
     - [x] System monitor daemon updated to to write JSON data to `/tmp/system_stats.json`
     - [x] JSON includes temperature data with timestamp
     - [x] Data in JSON file includes format of: `{"temperature": 45.6, "timestamp": "2025-11-18 14:30:45", "unit": "celsius"}`
     - [x] JSON file updates every 2 seconds, same cadence as temperature readings
     - [x] Web server (lighttpd) has permissions to read
     - [x] JSON syntax is valid and is able to be parsed by standard JSON libraries
     - [x] Include screenshots of working build with no errors or crashes
  - *Status*: ✔️ Complete
  - *Blockers*: None
- **Task 2:** Dynamic web interface with auto-refresh
  - *Definition of Done:*
    - [x] Web page automatically refreshes temperature display every 2 seconds
    - [x] JavaScript fetches data from JSON API endpoint
    - [x] Temperature updates in real-time without a page reload
    - [x] Useful color coded temperature alerts (e.g. green < 50°C, yellow 50-70°C, red > 70°C)
    - [x] A useful visual indicator for showing the last update time
    - [x] Error handling in case of missing or unavailable JSON data
    - [x] Provide screenshots for each completed subtask of DoD w/ no errors or crashes
  - *Status*: ✔️ Complete
  - *Blockers*: Sprint 2: Task 1

**Sprint 2 Outcome**: Build process is stable, hardware testing procedure documented. Sprint 2 Project Tasks updated.


### Sprint 3: Polish & Advanced Features - :white_check_mark: COMPLETED - [Release](https://github.com/cu-ecen-aeld/final-project-Holmberg18/releases/tag/sprint-3-complete)
**Goal:** Complete all functionality and prepare demo
- **Task 1:** Virtual fan control algorithm implementation
  - *Definition of Done:*
    - [x] Define temperature thresholds for fan speed levels
    - [x] Implement fan control algorithm in the system monitor daemon
    - [x] Extend JSON API to include fan speed data
    - [x] Update web interface to display fan speed visually
    - [x] Test algorithm logic across all temperature boundaries
  - *Status*: ✔️ Complete
  - *Blockers*: None
- **Task 2:** System resource monitoring (CPU, memory)
  - *Definition of Done:*
    - [x] Identify /proc filesystem sources for CPU and memory metrics
    - [x] Implement data collection functions for system resources in the daemon
    - [x] Expand JSON structure to include CPU, memory, and load average data
    - [x] Design and implement comprehensive resource display on the web dashboard
    - [x] Add error handling for unavailable system metrics
    - [x] Test accuracy under system load and verify metric updates
   - *Status*: ✔️ Complete
   - *Blockers*: Sprint 3: Task 1
- **Task 3:** Final documentation and demo video
  - *Definition of Done:* 
    - [x] All wiki pages updated
    - [x] 3-5 minute demo video created - [Video Link](https://drive.google.com/file/d/1d-mI7Jxb0h_N9qw-jpRFSR6c_O4aE1n7/view?usp=sharing)
    - [x] Video Sections include
      -  Introduction and project overview (approx 30 sec)
      -  Hardware setup of RPi4 setup and boot (approx 45 sec)
      -  Software demo and core functionality demonstration (approx 2-3 min)
      -  Challenges and learnings including key takeaways (approx 45 sec)
      -  Conclusion, summary and future possibilities (approx 30 sec)
  - *Status*: ✔️ Complete
  - *Blockers*: Sprint 3: Tasks 1 and 2

### Timeline Adjustments
- *Original completion date*: 11.24.2025
- *Current projected completion*: 11.29.2025
- *Risks*: No major blockers identified in Sprint 1, 2 or 3

### GitHub Project Board
https://github.com/users/Holmberg18/projects/4/views/1

## Technical Implementation Details

### Key Components

1. **System Monitor Daemon**
   - Continuous background process
   - Reads thermal data from `/sys/class/thermal/thermal_zone0/temp`
   - Calculates system statistics from `/proc` filesystem
   - Implements virtual fan control logic
   - Outputs JSON data for web interface

2. **Web Interface**
   - Single-page application with auto-refresh
   - Real-time temperature display with color-coded alerts
   - Virtual fan speed visualization
   - System resource usage charts
   - Mobile-responsive design

3. **Buildroot Configuration**
   - Custom system image with minimal footprint
   - lighttpd web server integration
   - Automatic service startup configuration
   - Network connectivity setup

## Hardware Testing Procedure

This outlines the procedure for flashing and testing the custom Buildroot image on the Raspberry Pi 4 hardware.

## Required Equipment
- Raspberry Pi 4 Model B (4GB)
- MicroSD card (Recommended: 16GB or larger)
- USB SD Card Reader
- HDMI cable
- Monitor
- Power supply

### Flashing the Image

1.  **Use Raspberry Pi Imager:**
    - Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your host machine.
    - Open the Imager tool.
    - Click "Choose OS" and select "Use custom" at the bottom of the list. Navigate to and select your built `sdcard.img` file.
    - Insert the MicroSD card into your USB card reader.
    - Click "Choose Storage" and select the correct SD card device.
    - Click "Write" and wait for the process to complete. Do not remove the card during this process.

### Physical Setup and Boot Test

1.  **Insert the SD Card:** Safely eject the SD card from your computer and insert it into the Raspberry Pi 4.
2.  **Connect HDMI:** Connect one end of the HDMI cable to the Raspberry Pi and the other end to your monitor.
3.  **Apply Power:** Connect the power supply to the Raspberry Pi to boot it.
4.  **Verify Boot:** The monitor should display the kernel boot messages, followed by the Buildroot login prompt. A successful login confirms that the image was built and flashed correctly.

## Demonstration Plan
The final demo will showcase:
- Custom Buildroot image boot sequence
- System monitor daemon operation
- Web interface accessibility from external devices
- Real-time data updates
- Virtual fan control algorithm in action
- System resource monitoring under load

This project demonstrates a complete, professional-grade embedded monitoring solution using only the Raspberry Pi 4 hardware.