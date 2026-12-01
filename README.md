<h1 align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=26&pause=1500&color=4FC3F7&center=true&vCenter=true&width=600&lines=Hi+%F0%9F%91%8B%2C+I'm+Soham+Kurkute;Mechatronics+M.Sc.+Student+%40+RWU;Ex-Design+Engineer+%40+Tata+Technologies" alt="Hi, I'm Soham Kurkute" />
  </a>
</h1>

<h3 align="center">🤖 M.Sc. Mechatronics @ RWU | Robotics · Computer Vision · Automotive Engineering</h3>

<p align="center"><b>Ex-Design Engineer, Tata Technologies</b> · 1.5 years on Jaguar Land Rover EV programmes</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=soham-kurkute&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />
  <a href="https://www.linkedin.com/in/soham-kurkute">
    <img src="https://img.shields.io/badge/-LinkedIn-0077B5?style=flat&logo=Linkedin&logoColor=white" />
  </a>
  <a href="mailto:sohamkurkute2012@gmail.com">
    <img src="https://img.shields.io/badge/-Email-D14836?style=flat&logo=gmail&logoColor=white" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🟢_Open_to-Werkstudent%20%2F%20Praktikum%20roles%20in%20Robotics%2C%20Computer%20Vision%20%26%20Mechatronics%20across%20Germany-success?style=for-the-badge" />
</p>

---

## 🚀 About Me

- 🎓 **M.Sc. Mechatronics** student at **Hochschule Ravensburg-Weingarten (RWU)**, Germany
- 🏭 **1.5 years of industry experience** as **Design Engineer at Tata Technologies**, designing production EV powertrain cooling parts for **Jaguar Land Rover** (Range Rover Sport, Defender)
- 👁️ Building **computer vision** projects on **KITTI** (YOLOv8, monocular distance) and **ArUco** marker AR (homography)
- 🦾 Robotics: **voice control of a KUKA KR4 R600** and Arduino builds (robotic arm, ultrasonic radar)
- 🔧 What I bring: the **mechanical and hardware side** next to the software
- 🌱 **Currently improving:** German (B1 → B2)
- 📍 Based in **Weingarten, Germany**
- 📫 Reach me at **[sohamkurkute2012@gmail.com](mailto:sohamkurkute2012@gmail.com)**

---

## 💼 Experience

| Role | Company | Duration | Location |
|------|---------|----------|----------|
| 🚗 Design Engineer | Tata Technologies, for Jaguar Land Rover | Feb 2024 – Sep 2025 (1.5 years) | Pune, India |

Velocity Internship (Feb – Jun 2024), then Design Engineer (Aug 2024 – Sep 2025), working with JLR's UK
**Powertrain Cooling and Fuels** team on EV cooling for **Range Rover Sport** and **Defender**.

- 🔧 **Serviceability bracket:** cut heat exchanger service time from **8 h to 3.48 h (OHX) and 2.88 h (LTR)**, a **56–64 %** reduction (details below)
- 📐 **Production design** of coolant hoses, air ducts, fan shrouds and brackets in **CATIA V6 / 3DEXPERIENCE**, from concept to release
- 🧩 **DMU clearance checks** against harness and chassis parts to resolve clashes; fixed a coolant leak with **O-ring sealing calculations**
- 📏 **GD&T (ISO/DIN)**, tolerance analysis, 2D drawing release, BOM, release and change management in **Siemens Teamcenter**
- 🔋 **Benchmarked 20+ European and Chinese EV battery packs** in **A2MAC1** (chemistry, cell layout, charging rate, cell-to-pack vs cell-to-module); presented to the project director and later used for battery pack improvement

<details>
<summary><b>Case study: heat exchanger serviceability bracket</b></summary>

<br>

**Problem.** Replacing a front-end heat exchanger meant a full front-end teardown: about **8 h** of service time.

**What I did.** Designed an **injection-moulded support bracket** with holding features for the fan
shroud, so the heat exchangers can come out without taking the whole front end apart. Designed for
manufacture, assembly and service (**DFM / DFA / DFS**) in CATIA V6, with clearance checks in DMU.

**Result.** Service time **3.48 h for the OHX** and **2.88 h for the LTR**, a **56–64 %** reduction from 8 h.

*Drawings and the project report belong to Tata Technologies / JLR and are not published.*

</details>

---

## 🏗️ Featured Projects

### 🚗 [Car Detection & Monocular Distance Estimation (KITTI)](https://github.com/soham-kurkute/kitti-yolo-distance)
- **YOLOv8** car detection checked against KITTI ground truth with IoU, precision, recall and AP
- **AP 0.93 at IoU 0.5** on 300 KITTI images (moderate); recall 0.84 on the 20-scene course set
- Distance from one camera by projecting the box bottom onto the road plane: **median error 2.1 m**
- **Tech:** `Python` `YOLOv8` `OpenCV` `NumPy` `KITTI`

### 🎯 [ArUco Marker Augmented Reality](https://github.com/soham-kurkute/aruco-poster-ar)
- Poster placed on a wall by **homography from one ArUco marker**, found in **10/10** photos
- Automatic **vanishing-point check** of the perspective: **6/10 within 1.5°**, vs 2/10 for naive placement
- **Tech:** `Python` `OpenCV` `ArUco` `Homography`

### 🎙️ [Voice Control of a KUKA KR4 R600](https://github.com/soham-kurkute/kuka-voice-control)
- Jogs a simulated **6-axis KUKA KR4 R600** by voice across World, Base, Axis and TCP frames, with speed and LIN/PTP
- Safety gates: wake word, halt in every mode, joint-limit checks, bounded steps
- Most commands recognised in **50–80 %** of attempts, **3–12 s** to robot action; 4 weak commands analysed with fixes
- **Tech:** `Python` `SpeechRecognition` `Tkinter` `OpenGLRobot`

### ⚙️ [Arduino Mechatronics Projects](https://github.com/soham-kurkute/arduino-mechatronics-projects)
- **3-axis, 4-servo robotic arm** to replace manual grounding in a high-voltage lab (published, IJSREM 2022)
- **Ultrasonic radar** (180° servo sweep, LCD readout, 5–40 cm alert) and an **obstacle-alert walking stick**
- **Tech:** `Arduino` `SolidWorks` `HC-SR04` `Servos` `Processing`

---

## 🛠️ Tech Stack

### Languages
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/-MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)
![Simulink](https://img.shields.io/badge/-Simulink-FF6F00?style=for-the-badge&logoColor=white)
![C](https://img.shields.io/badge/-C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)

### Vision & Robotics
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/-YOLOv8-00FFFF?style=for-the-badge&logoColor=black)
![NumPy](https://img.shields.io/badge/-NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Arduino](https://img.shields.io/badge/-Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)

### CAD, CAE & PLM
![CATIA](https://img.shields.io/badge/-CATIA_V5%2FV6-005386?style=for-the-badge&logo=dassaultsystemes&logoColor=white)
![3DEXPERIENCE](https://img.shields.io/badge/-3DEXPERIENCE-005386?style=for-the-badge&logo=dassaultsystemes&logoColor=white)
![SolidWorks](https://img.shields.io/badge/-SolidWorks-E2231A?style=for-the-badge&logo=dassaultsystemes&logoColor=white)
![ANSYS](https://img.shields.io/badge/-ANSYS_Fluent-FFB71B?style=for-the-badge&logo=ansys&logoColor=black)
![Teamcenter](https://img.shields.io/badge/-Teamcenter-009999?style=for-the-badge&logo=siemens&logoColor=white)

**Methods:** DFM / DFA / DFS · GD&T (ISO/DIN) · tolerance analysis · DMU packaging · competitor benchmarking (A2MAC1)

---

## 📊 Top Languages

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=soham-kurkute&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />
</p>

---

## 🎓 Education

| Degree | Institution | Duration |
|--------|-------------|----------|
| M.Sc. Mechatronics | Hochschule Ravensburg-Weingarten (RWU), Germany | 2025 – Present |
| B.Tech Mechanical Engineering | Vishwakarma Institute of Technology (VIT), Pune, India | 2020 – 2024 |

**Key areas:** Robotics · Computer Vision · Simulation of Mechatronic Systems · Control Systems

---

## 🌍 Languages

🇬🇧 English (C1) · 🇩🇪 Deutsch (B1, telc; B2 in progress) · 🇮🇳 Marathi (Native) · 🇮🇳 Hindi (Fluent)

---

## 📬 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/soham-kurkute">
    <img src="https://img.shields.io/badge/-LinkedIn-0077B5?style=for-the-badge&logo=Linkedin&logoColor=white" />
  </a>
  <a href="mailto:sohamkurkute2012@gmail.com">
    <img src="https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/soham-kurkute">
    <img src="https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

---

<p align="center"><i>💡 "From production CAD to perception: building machines that see and move."</i></p>
