# ENERGY-THEFT-DETECTOR
File: 04-Documentation.md

Responsibility: Explain the technical background, working principle, mathematical basis, and applications of the project.
Sections to prepare
4.1 Introduction

Describe electricity theft as unauthorized use or interference with electricity supply and explain why monitoring systems are useful.

4.2 Existing system

Explain the general limitations of conventional electricity monitoring, such as:
- Limited remote monitoring.
- Difficulty identifying certain abnormal conditions quickly.
- Lack of integrated physical tamper monitoring.

4.3 Proposed system

Describe how the project combines current monitoring, physical tamper sensors, GPS, and alert indicators.

4.4 Working principle

Explain the process:
1. The first current sensor measures supply current.
2. The second current sensor measures load current.
3. The ESP32 compares the readings.
4. The system checks for physical tampering.
5. The GPS module provides location information when available.
6. The alert system indicates a detected abnormal condition.

4.5 Mathematical explanation
I(diff)=I_1-I_2.

Where:
- \(I_1\) = supply current
- \(I_2\) = load current
- \(I_diff\) = difference between the two readings
Explain that the system needs a calibrated threshold and appropriate filtering. A current difference may also arise from sensor error, timing mismatch, or wiring conditions, so it should not automatically be treated as proof of theft.

4.6 Advantages
- Real-time monitoring concept.
- Physical tamper detection.
- GPS-based location information.
- Visual and audible alerts.
- Low-cost prototype architecture.
- Microcontroller-based implementation.

4.7 Applications
- Electricity distribution monitoring.
- Smart energy monitoring prototypes.
- Electrical equipment monitoring.
- Remote infrastructure monitoring.
- Educational IoT demonstrations.

4.8 References

Include the datasheets and documentation used for the ESP32, ACS712, ZMPT101B, NEO-6M GPS, MicroPython, and Wokwi.

Expected contribution: Technical explanation, mathematical formula, working principle, advantages, applications, and references.
