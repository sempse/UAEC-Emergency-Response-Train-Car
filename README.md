# Emergency Response Train Car – UAEC Senior Design (1st Place)

**Status:** Completed  
**Role:** Embedded Systems & Electrical Integration Lead  
**Team Size:** 3  
**Microcontroller:** Arduino Uno  
**Actuation:** VEX motors & servos  
**Control:** IR Remote  
**Competition Result:** 1st Place – University of Alberta Engineering Competition (Senior Design)

## Overview

This project was built for the University of Alberta Engineering Competition (UAEC) Senior Design Challenge.  
Our task was to design and prototype an emergency-response train car capable of:

- Navigating uneven ground terrain  
- Transitioning smoothly onto a rail system  
- Continuing operation along the track  
- Handling real-time commands through IR remote control  

Our system successfully completed all operational requirements and earned **1st place**.

## My Contributions

- Implemented Arduino-based firmware for motor, servo, and IR remote control.
- Designed the wiring and power distribution approach for Arduino + VEX components on a shared supply.
- Debugged brown-out and power instability issues under load.
- Led integration testing to ensure reliable ground-to-rail transitions.

## Repository Structure

```text
/firmware      → Arduino .ino code and supporting files
/hardware      → Design schematic
/media         → Prototype photos 

Reflection
This project highlighted how well our team functioned when each member took ownership of their area while staying closely coordinated. I led all electrical and embedded system work, which meant handling the Arduino firmware, wiring, power distribution, and the full testing process needed to stabilize the system. Many of our major challenges came from electrical behaviour during integration, inconsistent motor response, and resolving those required repeated testing and redesigning how power was shared across the components.

At the same time, the mechanical and structural work from my teammates fit together well with the electrical system once we aligned our testing cycles. Clear communication was critical as we connected subsystems and adjusted the design to improve reliability during the ground-to-rail transition. Our ability to combine individual strengths into a unified prototype is ultimately what made the system consistent and competition-ready.

This project reinforced the value of strong collaboration supported by clear technical ownership. By trusting each other’s strengths and integrating frequently, we delivered a stable, responsive emergency-response vehicle that performed successfully under competition conditions.
