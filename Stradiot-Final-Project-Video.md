### This video demonstrates:
- SSH access to the device
- driver loading and initialization (modprobe)
- LCD screen initialization (on driver load)
- Write and read operations (using echo, cat and dedicated user application)
- IOCTL commands for clearing and configuring the screen (using dedicated user application)
- dynamic content (system uptime and CPU temperature) being continuously printed on the display
- driver release and cleanup (clearing and resetting the LCD, freeing RPi GPIO hardware, clearing driver artifacts like cdev, class, devnode, ...)

### Challenges and lessons learned:
- HD44780 LCD display uses different logic levels than the Raspberry Pi (5V vs 3.3V), so reading the display directly is not possible and could damage the Pi's GPIO. For reading the display internal DRAM or status registers, a bi-directional logic shifter is required.


https://github.com/user-attachments/assets/22e7b754-dcb1-40fa-a170-ced3d89f13eb


https://github.com/user-attachments/assets/27b9c4af-1ff2-4080-9465-76b1178bc2df



