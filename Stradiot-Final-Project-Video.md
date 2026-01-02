This video demonstrates:
- SSH access to the device
- driver loading and initialization (modprobe)
- LCD screen initialization (on driver load)
- Write and read operations (using echo, cat and dedicated user application)
- IOCTL commands for clearing and configuring the screen (using dedicated user application)
- dynamic content (system uptime and CPU temperature) being continuously printed on the display
- driver release and cleanup (clearing and resetting the LCD, freeing RPi GPIO hardware, clearing driver artifacts like cdev, class, devnode, ...)



https://github.com/user-attachments/assets/22e7b754-dcb1-40fa-a170-ced3d89f13eb

