<h1 align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Inter&weight=600&size=26&pause=1800&color=1F6FEB&center=true&vCenter=true&width=640&lines=Soham+Kurkute;M.Sc.+Mechatronics+Student+%40+RWU;Ex-Design+Engineer+%40+Tata+Technologies" alt="Soham Kurkute" />
  </a>
</h1>

<p align="center">
  <b>M.Sc. Mechatronics, Hochschule Ravensburg-Weingarten (RWU)</b><br>
  Robotics · Computer Vision · Automotive Engineering<br>
  Former Design Engineer, Tata Technologies · 1.5 years on Jaguar Land Rover EV programmes
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/soham-kurkute"><img src="https://img.shields.io/badge/LinkedIn-soham--kurkute-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sohamkurkute2012@gmail.com"><img src="https://img.shields.io/badge/Email-sohamkurkute2012%40gmail.com-555555?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Weingarten%2C%20Germany-555555?style=flat" alt="Location" />
</p>

<p align="center"><b>Open to Werkstudent and internship roles in robotics, computer vision and mechatronics across Germany.</b></p>

---

## About

- M.Sc. Mechatronics student at Hochschule Ravensburg-Weingarten (RWU), Germany
- 1.5 years of industry experience as Design Engineer at Tata Technologies, designing production EV powertrain cooling parts for Jaguar Land Rover (Range Rover Sport, Defender)
- Computer vision projects on KITTI (YOLOv8 detection, monocular distance) and ArUco marker AR (homography)
- Lidar and radar projects: camera-lidar fusion on KITTI and the influence of fog on lidar and radar
- Robotics: voice control of a KUKA KR4 R600, and Arduino builds (robotic arm, ultrasonic radar)
- Strength: the mechanical and hardware side next to the software
- Currently improving German from B1 to B2
- Contact: [sohamkurkute2012@gmail.com](mailto:sohamkurkute2012@gmail.com)

---

## Experience

**Design Engineer, Tata Technologies (for Jaguar Land Rover)** | Pune, India | Feb 2024 – Sep 2025

Velocity Internship (Feb – Jun 2024), then Design Engineer (Aug 2024 – Sep 2025), working with JLR's UK
Powertrain Cooling and Fuels team on EV cooling for Range Rover Sport and Defender.

- **Serviceability bracket:** cut heat exchanger service time from 8 h to 3.48 h (OHX) and 2.88 h (LTR), a 56–64 % reduction (details below)
- **Production design** of coolant hoses, air ducts, fan shrouds and brackets in CATIA V6 / 3DEXPERIENCE, from concept to release
- **DMU clearance checks** against harness and chassis parts to resolve clashes; fixed a coolant leak with O-ring sealing calculations
- **GD&T (ISO/DIN)**, tolerance analysis, 2D drawing release, BOM, release and change management in Siemens Teamcenter
- **Benchmarked 20+ European and Chinese EV battery packs** in A2MAC1 (chemistry, cell layout, charging rate, cell-to-pack vs cell-to-module); presented to the project director and later used for battery pack improvement

<details>
<summary><b>Case study: heat exchanger serviceability bracket</b></summary>

<br>

**Problem.** Replacing a front-end heat exchanger meant a full front-end teardown: about 8 h of service time.

**What I did.** Designed an injection-moulded support bracket with holding features for the fan
shroud, so the heat exchangers can come out without taking the whole front end apart. Designed for
manufacture, assembly and service (DFM / DFA / DFS) in CATIA V6, with clearance checks in DMU.

**Result.** Service time 3.48 h for the OHX and 2.88 h for the LTR, a 56–64 % reduction from 8 h.

*Drawings and the project report belong to Tata Technologies / JLR and are not published.*

</details>

---

## Featured Projects

### [Camera-LiDAR Fusion for 3D Car Detection (KITTI)](https://github.com/soham-kurkute/lidar-camera-fusion)
- Velodyne point clouds projected into the camera image; YOLOv8 instance masks cut one 3D point cloud per car
- Bleed-out removal (mask erosion + 3D clustering): correct points 74 % → 92 %, precision 0.69 → 0.87, recall 0.90
- Car distance from lidar: median error 0.16 m, 96 % within 10 %; confirmed on 300 further KITTI scenes
- *Python, YOLOv8-seg, NumPy, SciPy, KITTI*

### [Influence of Fog on Lidar and Radar](https://github.com/soham-kurkute/fog-sensor-evaluation)
- Two lidars and a radar compared on 1,000 indoor frames (35 million points) recorded with and without fog
- Beyond 10 m the Velodyne lidar lost 85 % of its points in fog, the radar only 5 %
- Laser beams matched between recordings: at 10–15 m the Blickfeld lidar still measured 90 % of shared surfaces correctly, the Velodyne 19 %
- *Python, NumPy, SciPy, Matplotlib*

### [Car Detection and Monocular Distance Estimation (KITTI)](https://github.com/soham-kurkute/kitti-yolo-distance)
- YOLOv8 car detection evaluated against KITTI ground truth with IoU, precision, recall and AP
- AP 0.93 at IoU 0.5 on 300 KITTI images (moderate); recall 0.84 on the 20-scene course set
- Distance from one camera by projecting the box bottom onto the road plane: median error 2.1 m
- *Python, YOLOv8, OpenCV, NumPy, KITTI*

### [ArUco Marker Augmented Reality](https://github.com/soham-kurkute/aruco-poster-ar)
- Poster placed on a wall by homography from one ArUco marker, found in 10/10 photos
- Automatic vanishing-point check of the perspective: 6/10 within 1.5°, vs 2/10 for naive placement
- *Python, OpenCV, ArUco, homography*

### [Voice Control of a KUKA KR4 R600](https://github.com/soham-kurkute/kuka-voice-control)
- Jogs a simulated 6-axis KUKA KR4 R600 by voice across World, Base, Axis and TCP frames, with speed and LIN/PTP
- Safety gates: wake word, halt in every mode, joint-limit checks, bounded steps
- Most commands recognised in 50–80 % of attempts, 3–12 s to robot action; 4 weak commands analysed with fixes
- *Python, SpeechRecognition, Tkinter, OpenGLRobot*

### [Arduino Mechatronics Projects](https://github.com/soham-kurkute/arduino-mechatronics-projects)
- 3-axis, 4-servo robotic arm to replace manual grounding in a high-voltage lab (published, IJSREM 2022)
- Ultrasonic radar (180° servo sweep, LCD readout, 5–40 cm alert) and an obstacle-alert walking stick
- *Arduino, SolidWorks, HC-SR04, servos*

---

## Technical Skills

| Area | Tools and methods |
|---|---|
| Programming | Python (NumPy, SciPy), MATLAB/Simulink, C |
| Vision and perception | OpenCV, YOLOv8, NumPy, Pandas, lidar point clouds, sensor fusion (camera + lidar), camera geometry (intrinsics, homography, ground-plane projection), ArUco, KITTI evaluation |
| Robotics and embedded | KUKA robot frames (World, Base, Tool, Axis), LIN/PTP motion, speech interfaces, Arduino, sensors and servos |
| CAD, CAE and PLM | CATIA V5/V6, 3DEXPERIENCE, SolidWorks, ANSYS Fluent, Siemens Teamcenter |
| Engineering methods | DFM / DFA / DFS, GD&T (ISO/DIN), tolerance analysis, DMU packaging, competitor benchmarking (A2MAC1) |

<p align="center">
  <img src="assets/top-languages.svg" alt="Top Languages: Python 96.9%, C++ 3.1%" />
</p>

---

## Education

| Degree | Institution | Duration |
|---|---|---|
| M.Sc. Mechatronics | Hochschule Ravensburg-Weingarten (RWU), Germany | 2025 – Present |
| B.Tech Mechanical Engineering | Vishwakarma Institute of Technology (VIT), Pune, India | 2020 – 2024 |

Key areas: Robotics, Computer Vision, Simulation of Mechatronic Systems, Control Systems

---

## Languages

English (C1) · German (B1, telc; B2 in progress) · Marathi (native) · Hindi (fluent)

---

## Contact

<p align="center">
  <a href="https://www.linkedin.com/in/soham-kurkute"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sohamkurkute2012@gmail.com"><img src="https://img.shields.io/badge/Email-Write%20to%20me-555555?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center"><i>From production CAD to perception: building machines that see and move.</i></p>
