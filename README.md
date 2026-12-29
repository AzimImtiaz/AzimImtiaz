# Abdul Azim Imtiaz

Final-year student of Electrical and Electronic Engineering at Chittagong University of Engineering & Technology (CUET), Bangladesh. I work on power electronics and photovoltaics, mostly by building a simulation and checking it against a second, independent answer. My next step is digital control on real hardware.

[Website](https://azimimtiaz.github.io) · [LinkedIn](https://www.linkedin.com/in/azimimtiaz/) · [Email](mailto:abdulaziim84@gmail.com)

## Featured projects

**[Solar PV system with MPPT](https://github.com/AzimImtiaz/eee-matlab-portfolio/tree/main/Level-3/03-Solar-PV-MPPT)** · MATLAB, Simulink<br>
A PV string and boost converter with three maximum power point trackers. In simulation over 24 random static shading patterns, a particle swarm tracker reached 99.4 % of the global maximum on average, against 85.5 % for perturb and observe. For steps in irradiance without shading, perturb and observe collected slightly more energy (91.6 % against 89.6 %).

**[Webcam heart rate with self-monitored face tracking](https://github.com/AzimImtiaz/rppg-heart-rate-tracking)** · Python, OpenCV, MediaPipe<br>
Asks whether tracking a face can replace detecting it in every frame when heart rate is measured from video. On 32 held-out recordings of seated people, the mean error rose by 0.04 BPM and processing took about half the time. It was no more accurate than simpler methods, and it has not been tested on people who move. Built on a [prototype by rasadi71](https://github.com/rasadi71/Heart-beat-Detection-by-python), with their permission.

**[ECG and audio signal processing](https://github.com/AzimImtiaz/eee-matlab-portfolio/tree/main/Level-3/06-Biomedical-Audio-Signal-Processing)** · MATLAB<br>
Compares filters for baseline wander and mains interference by their effect on the ECG waveform, not only by SNR. Includes Pan-Tompkins heartbeat detection, tested on synthetic signals and on a 28-second excerpt of MIT-BIH record 200.

**[8086 microprocessor simulator](https://github.com/AzimImtiaz/eee-matlab-portfolio/tree/main/Level-3/04-8086-Microprocessor-Simulator)** · MATLAB, assembly<br>
An assembler and a processor model that run machine code for a documented subset of the 8086, with parallel I/O, timer and interrupt controller chips.

**[LIFEORA](https://github.com/AzimImtiaz/Lifeora)** · TypeScript, React, PostgreSQL, Capacitor<br>
A web app for study, money, tasks and health, also packaged for Android with Capacitor. It works offline, encrypts its backups on the device, and uses row-level security in the database. The tests run on every change. It is an early version with [published limits](https://github.com/AzimImtiaz/Lifeora/blob/main/docs/production-readiness.md).

**[Python projects](https://github.com/AzimImtiaz/python-projects)** · Python, SQLite, Flask, pandas<br>
Five small, tested applications. The one to open first is [TidyTrail](https://github.com/AzimImtiaz/python-projects/tree/main/projects/02-tidytrail), a folder organiser that never overwrites a file and can undo any run, even an interrupted one.

**[C++ problem solving](https://github.com/AzimImtiaz/cpp-problem-solving)** · C++17<br>
Explained solutions to 60 Codeforces, CSES and LeetCode problems, indexed by topic, with a one-command test runner.

## Engineering coursework

These projects have no public code yet.

| Project | Tools |
|---|---|
| 64 kVA distribution transformer design, 6.6 kV / 433 V, delta-star | AutoCAD Electrical, MATLAB |
| ECG monitor that sends readings over MQTT | ESP32, AD8232, Ubidots |
| Water level indicator with automatic pump control | 555 timer, Proteus |

## Research interests

- Power electronics, maximum power point tracking and digital control of converters
- Photovoltaics and solar cell modelling
- Biomedical signal processing, including heart rate from video

## Tools

| Area | Used in the work above |
|---|---|
| Simulation | MATLAB, Simulink, LTspice, Proteus |
| Programming | MATLAB, C, C++, Python, TypeScript, SQL |
| Computer vision | OpenCV, MediaPipe |
| Embedded | ESP32, MQTT |

## How results are checked

Each README describes how its results were checked and what they do not show.
