<!-- File: solar-tracker/README.md -->
# Light-Seeking Solar Tracker

Prototype built in March 2024 during my Bachelor's programme in Embedded Systems and IoT (SEIoT) at IFRI, University of Abomey-Calavi, Benin.

![Solar tracker prototype](images/solar_tracker_1.jpg)

## Principle

The tracker keeps a small solar panel facing the light source to maximise the energy it receives.

- **Sensing:** four light sensors are placed around the panel, each inside a tube that shades it unless the light comes from its direction.
- **Decision:** the controller compares the light levels measured by the sensors. If one side receives more light than the other, the panel is not facing the source.
- **Actuation:** servomotors rotate and tilt the panel towards the brighter side until the readings are balanced.
- **Display:** an LCD screen shows the system status.
- **Power:** rechargeable lithium-ion cells.

This is a simple closed loop: measurements drive the actuators, and the actuators change the next measurements. The same principle is at the heart of robot control.

## Photos

| | |
|---|---|
| ![](images/solar_tracker_1.jpg) | ![](images/solar_tracker_2.jpg) |
| ![](images/solar_tracker_3.jpg) | ![](images/solar_tracker_4.jpg) |

Photos taken on 11 March 2024. The original source code and final documentation were not preserved.
