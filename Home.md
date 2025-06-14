---
## Project Title
Raspberry Pi Embedded System Status Display with Custom Character LCD Driver

---
## Overview
This project aims to develop a **system status display** using a Raspberry Pi and an HD44780-compatible character LCD. It involves writing a **custom Linux kernel character driver** that communicates directly with the LCD via GPIO pins, bypassing existing user-space libraries. This approach fosters a deep understanding of low-level hardware communication.

The primary goal is to enable a user-space application to **write** display text to the LCD. For LCD control commands (e.g., clear screen, set cursor position, backlight control), the application will utilize **`ioctl()`** calls, providing a clear separation of concerns. To ensure robust communication, the user-space application can **read** from the driver to obtain feedback on the LCD's status. This feedback might include confirmation of the last display operation's success or failure, or a simple "busy" or "idle" state of the LCD, as maintained and simulated by the driver. The motivation behind this project is to create a robust, direct-control display solution for embedded systems, emphasizing driver development skills and a fundamental understanding of hardware protocols.

### Hardware Block Diagram
![image](https://github.com/user-attachments/assets/e1eaea2d-1274-473e-9535-1a9cc94714d1)

---
## Target Build System
This project plans to use **Yocto** for its target build system.

---
## Hardware Platform
A **Raspberry Pi 4 Model B** is planned as the hardware platform.
This platform is directly supported by the Yocto Project through its various layers, such as `meta-raspberrypi`. Specific documentation for Yocto's Raspberry Pi support can be found within the Yocto Project documentation and the `meta-raspberrypi` layer's README. No additional external documentation links are required beyond the general Yocto Project documentation.

All of the necessary hardware components will be sourced independently.

---
## Open Source Projects Used
Beyond the base Yocto Project packages already utilized in assignments, no additional large open-source projects are intended for incorporation. The primary focus will be on the **custom kernel module** and a small user-space application written in C or Python, which will rely only on standard system libraries.

---
## Previously Discussed Content
This project builds heavily upon several concepts covered in previous assignments, lectures, or book sections, and will also draw from the content of the following course:
* **Linux Kernel Programming and Yocto Project (Coursera):** https://www.coursera.org/learn/linux-kernel-programming-yocto-project/
* **Linux Kernel Modules:** The entire project hinges on developing a custom kernel module for the LCD driver.
* **Character Drivers:** Implementing the `file_operations` structure, including `open()`, `release()`, `read()`, and `write()`.
* **GPIO Control:** Directly manipulating General Purpose Input/Output pins from kernel space.
* **`copy_from_user()` and `copy_to_user()`:** For safe data transfer between user and kernel space.
* **Device Node Creation:** Utilizing `alloc_chrdev_region()`, `cdev_init()`, `cdev_add()`, `class_create()`, and `device_create()` for proper device node management.
* **Yocto Configuration:** Using layers, recipes, and local configurations to build a custom root filesystem for the Raspberry Pi.

---
## New Content
This project will delve into new content beyond previous assignments:

### Discussed in Class, Not in Previous Assignments:
* **Kernel Timers/Delays:** While the concept of kernel timers (e.g., `udelay()`, `mdelay()`) has been discussed in class, their precise application for implementing hardware-specific timing requirements (such as those for the HD44780 protocol) has not been covered in previous assignments.

### Not Yet Discussed in Class:
* **Low-Level Hardware Protocol Implementation (HD44780):** This project requires direct bit-banging of a specific hardware protocol (HD44780 LCD) from within the kernel driver. This includes understanding and implementing its complex initialization sequence, instruction set, and busy flag logic.
* **GPIO Control for Hardware Protocols:** While basic GPIO manipulation has been covered, the intricate coordination and timing of multiple GPIO lines to implement a specific hardware communication protocol like the HD44780 has not been discussed in class.

---
## Additional External Documentation
The following external documentation will be crucial for the project's implementation, particularly for understanding and correctly interfacing with the HD44780 LCD controller:
* **HD44780 Datasheet:** The official datasheet for the Hitachi HD44780 LCD controller will be the primary reference for understanding its instruction set, timing diagrams, busy flag logic, and initialization sequence. Examples of relevant datasheets include those typically found on sites like Alldatasheet.com (e.g., the Hitachi HD44780U datasheet).
* **HD44780 Programming Guides/Application Notes:** Various online guides and application notes provide practical examples and explanations of how to program the HD44780, often simplifying the datasheet's information into more actionable steps. These resources will be used to cross-reference and confirm understanding of the protocol. Examples include tutorials on interfacing HD44780 with microcontrollers (like those found on SparkFun, Adafruit, or independent hobbyist sites).

---
## Shared Material
N/A - This project is an individual effort and does not leverage content from other coursework or previous semester components by others.

---
## Source Code Organization

Yocto Repository will be hosted at https://github.com/stradiot/lcdcontrol-yocto

Driver code will be hosted at https://github.com/stradiot/lcdcontrol

Userspace application will be hosted at https://github.com/stradiot/lcdcontrol-user

---
## Group Overview
N/A

---
## Schedule Page
https://github.com/users/stradiot/projects/1/views/1?groupedBy[columnId]=200301342
