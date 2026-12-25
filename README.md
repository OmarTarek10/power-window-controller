# Power window controller

Controls a car's power window with FreeRTOS on a Tiva C microcontroller. The driver and passenger each have a switch, and both share one motor.

- **One-touch mode:** the window runs all the way by itself
- **Lock:** the driver can disable the passenger's switch
- **Jam protection:** an obstacle makes the window back off for half a second and stop
- **Limit switches** stop the motor at the top and bottom

Eight tasks coordinate through a queue, a mutex and semaphores. The lock has the highest priority, then jam protection, then the limit switches. The tasks are in `Window.c` and are started in `main.c`.

Open `project.uvprojx` in Keil µVision. Team project at Ain Shams University, 2023.
