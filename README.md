<div align="center">

<img src="images/full/kshitij-kumar-singh-manzil-innovator.jpg" alt="Kshitij Kumar Singh — Innovator of Manzil Smart Wheelchair" title="Kshitij Kumar Singh" width="160">

# Kshitij Kumar Singh

**Innovator · Researcher · Hardware & Embedded Systems Builder**  
Varanasi, India

*"Why should someone lose their independence just because their body cannot move the way they want it to?"*

[🌐 **Live Portfolio**](https://kshitij1314.github.io/THE-KSHITIJ/) &nbsp;·&nbsp; [💼 **LinkedIn**](https://www.linkedin.com/in/kshitij-kumar-singh1314) &nbsp;·&nbsp; [𝕏 **X**](https://x.com/KSHITIJ1314) &nbsp;·&nbsp; [📝 **Dev.to**](https://dev.to/kshitij1314) &nbsp;·&nbsp; [✍️ **Medium**](https://medium.com/@kshitij1314) &nbsp;·&nbsp; [🧪 **ORCID**](https://orcid.org/0009-0004-0418-1467) &nbsp;·&nbsp; [📸 **Instagram**](https://www.instagram.com/kshitij.1314) &nbsp;·&nbsp; [✉️ **Email**](mailto:kshitijsinghrajputji@gmail.com)

<br>

| 🏆 INSPIRE MANAK | 📄 Research | 🚀 Flagship Builds | 🤖 Robotics |
| :---: | :---: | :---: | :---: |
| **3× Consecutive** (2023–26) | **5 Research Papers** (3 IRJET) | **4 Systems** Built & Tested | **5 TechnoXian** World Cup Events |

</div>

---

Building practical, high-impact hardware, autonomous systems, and assistive technologies — from smart wheelchairs and disaster-response drones to safety wearables, robotics, and board-level electronics repair.

**Recognised by:** IRJET · INSPIRE MANAK (Govt. of India) · IRIS National Fair (DST & Broadcom) · IIT Delhi · IIT BHU · CBSE · AFS Intercultural Programs

<details>
<summary>📑 <strong>Quick Navigation</strong></summary>

- [About Me](#-about-me)
- [Flagship Innovations](#-flagship-innovations) — [Manzil](#1-manzil--smart-wheelchair) · [AEROPATH](#2-aeropath--drone-medical-logistics) · [NeuroCom](#3-neurocom--neuro-assistive-communication) · [SHAKTI](#4-shakti--womens-safety-wearable-system)
- [Research Publications](#-research-publications)
- [Awards & Milestones](#-awards-competitions--milestones)
- [Engineering Lab & Skills](#-engineering-lab--crazy-builds)

</details>

---

## 👤 About Me

I am an innovator and researcher focused on turning complex real-world problems into working prototypes and research publications. My work spans assistive mobility, autonomous aerial logistics, wearable safety systems, robotics competitions, and low-level hardware engineering.

Alongside formal research and national competitions, I spend a lot of time in the workshop and lab — experimenting with microcontrollers, power supplies, custom lighting, drones, robots, and hands-on diagnostics and repair across laptops, desktops, and gaming consoles.

<p>
  <img src="images/thumb/lab.jpg" alt="In the school lab, working on a 3D print" height="145">
  <img src="images/thumb/e-council.jpg" alt="Student Council investiture 2024-25" height="145">
  <img src="images/thumb/e-tarana.jpg" alt="Sir Cyril Taylor Young Leader Award, TARANA 2023" height="145">
</p>

---

## 🚀 Flagship Innovations

### 1. Manzil — Smart Wheelchair

> *"Every person deserves a destination, and no physical limitation should decide how far someone can go."*

<table>
<tr>
<td width="68%" valign="top">

**Status:** Prototype built & tested (2 generations) · **Also pitched as:** SWASTH ("Move freely, live fully")

MANZIL was born from a simple question: *Why should someone lose their independence just because their body cannot move the way they want it to?* Rather than treating a wheelchair as just a mobility machine, Manzil combines navigation, continuous health monitoring, communication aids, and AI into an affordable assistive platform.

- **Generation 1 (2022–23)** *(with Syed Rayaan Alam)*: Built on Arduino UNO with five core frameworks — walking aid (joystick, Bluetooth, gyroscope gesture), speaking aid (LCD preset messages), ultrasonic obstacle stop, vitals monitoring (pulse, temperature, BP with GSM SMS alerts), and entertainment/medicine alarms. Published in **IRJET (Dec 2022)**.
- **Generation 2 (2024+)** *(with Navya Mishra)*: Production-oriented, fault-isolated dual-MCU architecture (**STM32F407** real-time safety propulsion + **ESP32-S3** telemetry/HMI over a **25.6V LiFePO4** bus), featuring 2× 24V 250W motors w/ fail-safe EM brakes, **JSN-SR04T** waterproof ultrasonic + **VL53L1X** downward ToF stair/cliff protection, cross-validated **AD8232 ECG + MAX30102 SpO2** with **4G LTE/GNSS** alerts, offline BLE 5.0 hearing/speaking aids, **10/10 SIL PASS** + 5-suite Monte Carlo validation, and a verified **₹40,000–₹55,000** Indian production BOM.
- **Mobility & Power:** 2× 24V 250W DC motors via IBT-2 drivers (<70 ms joystick response, 18–20 m Bluetooth range, ~90% head-tilt gesture accuracy, 10 s idle failsafe) powered by a 12V 18Ah battery (~3.5–4 h runtime).
- **Safety & Alerts:** Ultrasonic (slows at 50 cm, stops at 30 cm; median filtering cut false stops ~70%) + SIM800L GSM emergency SMS to 3 saved contacts in 15–18 s.
- **Highlights & Press:** **3DP CoE Hackathon 2024–25** prize winner (IIT BHU + TiE Delhi-NCR); **Youth Ideathon 2024** Top 500 of 6,000 schools; **CBSE National Science Exhibition** Certificate of Merit; **IIC Regional Meet BHU** 2nd position; **Witblox Young Inventor** finalist (IIT Bombay); featured in [**Live Hindustan**](https://www.livehindustan.com/uttar-pradesh/varanasi/story-smart-wheelchair-sting-in-district-science-exhibition-7305309.html).

**Stack:** `STM32F407` `ESP32-S3` `25.6V LiFePO4` `2× 24V 250W + EM Brakes` `JSN-SR04T` `VL53L1X Cliff ToF` `MPU6050` `BLE 5.0` `AD8232 ECG` `MAX30102 SpO2` `A7670C 4G/GNSS`

</td>
<td width="32%" valign="top" align="center">

<img src="images/thumb/m-qr.jpg" alt="Manzil Gen 2 in the lab" width="210"><br>
<sub><em>Gen 2 — Lab build</em></sub>

<br><br>

<img src="images/thumb/m-side.jpg" alt="Manzil Gen 2 at outdoor exhibition" width="210"><br>
<sub><em>Gen 2 — Outdoor exhibition</em></sub>

</td>
</tr>
</table>

<details>
<summary>📸 Manzil Gallery (Gen 1, Gen 2, SWASTH & Exhibitions)</summary>

<p>
  <img src="images/thumb/m-wc2.jpg" height="130" alt="Early Manzil prototype">
  <img src="images/thumb/m-front.jpg" height="130" alt="Manzil front view">
  <img src="images/thumb/m-later.jpg" height="130" alt="Later Manzil build">
  <img src="images/thumb/stall-sv.jpg" height="130" alt="Sunbeam School Varuna stall">
  <img src="images/thumb/m-stall2.jpg" height="130" alt="Manzil prototype with team">
  <img src="images/thumb/m-bhu.jpg" height="130" alt="Basic, Enhanced & Elite at IIT BHU">
  <img src="images/thumb/w-1.jpg" height="130" alt="Pitching SWASTH at 3DP CoE Hackathon">
  <img src="images/thumb/e-felic.jpg" height="130" alt="CBSE National felicitation">
  <img src="images/thumb/news-hl.jpg" height="130" alt="Live Hindustan coverage">
  <img src="images/thumb/witblox.jpg" height="130" alt="Witblox finalist, IIT Bombay">
</p>

</details>

---

### 2. AEROPATH — Drone Medical Logistics

> *"What if medical supplies could reach people even when roads are destroyed, areas are inaccessible, and conventional transportation fails?"*

<table>
<tr>
<td width="68%" valign="top">

**Status:** Prototype built & tested · **Team:** Kshitij Kumar Singh, Abhishek & Suchita

An autonomous, drone-based emergency medical delivery system designed to get critical supplies into disaster-stricken zones when ground routes fail — combining aerial robotics, real-time mapping, and coordinated dispatch.

- **Stage 1 — Survey Quadcopter:** Autonomously flies over disaster zones to assess structural damage and generate 3D terrain maps.
- **Stage 2 — Central Base Station:** Processes incoming SOS signals, tracks and prioritizes medical inventory, and computes optimal delivery routes from the 3D mapping data.
- **Stage 3 — VTOL Delivery Aircraft:** Transports prioritized medical payloads to affected locations using vertical take-off and landing where no runways exist.
- **Exhibitions & Publication:** Published in **IRJET (Nov 2024)**; exhibited at **CBSE Regional Science Exhibition 2024** (DPS Gomti Nagar, Lucknow) and **Amrita Vishwa Vidyapeetham Sustainable Innovators Season 2** (Faridabad, with Dainik Jagran inext).

**Stack:** `Multi-rotor Quadcopter` `VTOL Aircraft` `Flight Controllers` `GSM Telemetry` `3D Mapping` `Autonomous Routing`

</td>
<td width="32%" valign="top" align="center">

<img src="images/thumb/a-quad.jpg" alt="AEROPATH quadcopter" width="210"><br>
<sub><em>Survey quadcopter</em></sub>

<br><br>

<img src="images/thumb/a-vtol.jpg" alt="AEROPATH VTOL aircraft" width="210"><br>
<sub><em>VTOL delivery aircraft</em></sub>

<br><br>

<img src="images/thumb/a-box.jpg" alt="AEROPATH central base station" width="210"><br>
<sub><em>Central base station</em></sub>

</td>
</tr>
</table>

<details>
<summary>📸 AEROPATH Exhibition & Demo Photos</summary>

<p>
  <img src="images/thumb/a-1.jpg" height="130" alt="CBSE Regional Exhibition 2024">
  <img src="images/thumb/a-2.jpg" height="130" alt="AEROPATH poster">
  <img src="images/thumb/a-3.jpg" height="130" alt="Sustainable Innovators Season 2">
  <img src="images/thumb/a-4.jpg" height="130" alt="Drone, robotic arm & rover">
  <img src="images/thumb/a-5.jpg" height="130" alt="Explaining system to visitors">
  <img src="images/thumb/a-6.jpg" height="130" alt="AEROPATH team">
  <img src="images/thumb/x-drone.jpg" height="130" alt="Indoor drone demo">
</p>

</details>

---

### 3. NeuroCom — Neuro Assistive Communication

> *"Can the brain's own signals be turned into words for people who think clearly but cannot move or speak?"*

<table>
<tr>
<td width="68%" valign="top">

**Status:** Research proposal & system design · **Authors:** Kshitij Kumar Singh & Syed Rayaan Alam (TMED-02)

A non-invasive Brain-Computer Interface (BCI) communication system for individuals with **Locked-In Syndrome (LIS)**, combining scalp EEG, neural decoding, and language-model assistance with user-confirmed authorship and deliberate emotional tone selection.

- **Signal & Decoding:** Multichannel scalp EEG (≥250 Hz) with a visual **P300** speller (RSVP fallback), 0.5–30 Hz band-pass filtering, and artifact checks; **LDA** baseline compared against **EEGNet** (compact CNN).
- **EEG + Language Fusion & Authorship:** Probabilistic Bayesian fusion combines EEG evidence with language-model probabilities; word suggestions appear separately and **nothing is spoken until the user confirms**.
- **Deliberate Emotional Expression:** Users explicitly choose a tone (neutral, warm, happy, sad, frustrated, urgent; neutral default) — the system never guesses emotion from brain signals.
- **Staged Evaluation & Ethics:** 4-stage protocol (Offline P300 datasets → Feasibility → Supervised LIS pilot → Home study) aligned with **ICMR (2017)** and **UNESCO (Nov 2025)** neurotechnology ethics guidelines, with no claim of effectiveness in complete LIS.
- **Recognition:** Won **Public Choice Project 2024** at **IRIS National Fair 2024** (Delhi; DST Govt. of India & Broadcom) under Translational Medical Science, and **Most Public View Award 2024**.

**Stack:** `Scalp EEG (P300 / RSVP)` `LDA & EEGNet` `Bayesian EEG–LM Fusion` `User-Confirmed Authorship` `ICMR & UNESCO Ethics`

</td>
<td width="32%" valign="top" align="center">

<img src="images/thumb/n-1.jpg" alt="NeuroComm stall at IRIS National Fair 2024" width="210"><br>
<sub><em>IRIS National Fair 2024, Delhi</em></sub>

<br><br>

<img src="images/thumb/iris-cert.jpg" alt="IRIS Public Choice Project 2024 certificate" width="210"><br>
<sub><em>Public Choice Project 2024</em></sub>

</td>
</tr>
</table>

<details>
<summary>📸 IRIS National Fair 2024 Photos</summary>

<p>
  <img src="images/thumb/n-2.jpg" height="130" alt="Most Public View Award 2024">
  <img src="images/thumb/i-1.jpg" height="130" alt="IRIS National Fair 2024 entrance">
  <img src="images/thumb/i-2.jpg" height="130" alt="Finalists wall at IRIS 2024">
  <img src="images/thumb/i-3.jpg" height="130" alt="IRIS 2024 finalist badge">
</p>

</details>

---

### 4. SHAKTI — Women's Safety Wearable System

> *"What if technology could help someone get access to safety and assistance at the very moment they needed it most?"*

<table>
<tr>
<td width="68%" valign="top">

**Status:** Prototype built & tested · **Role:** Hardware Lead & Co-Ideator *(with Vedansh Pandey, Navya Mishra & Shreyansh Gupta)*

A discreet women's safety system disguised as everyday jewellery and accessories, engineered to trigger silent emergency alerts, share live location, and preserve crucial evidence without drawing attention.

- **My Contribution:** Initiated and shaped the early concept, led hardware architecture and component integration, built physical hardware modules, and designed the project's carrying suitcase.
- **GPS-Enabled Jewellery:** Necklace form factor housing tracking electronics to locate the wearer in real time and relay coordinates to emergency contacts.
- **Heart-Rate Bracelet & SOS:** Monitors heart-rate spikes alongside a manual SOS trigger to dispatch immediate alerts.
- **Evidence & Defence:** Hidden audio recording module for post-incident evidence preservation, paired with integrated self-defence concepts.
- **Publication:** Published in **IRJET (Vol. 11, Issue 10, Oct 2024)**.

**Stack:** `GPS Module` `Heart-Rate Sensor` `SOS Trigger` `Audio Recording` `Wearable Packaging`

</td>
<td width="32%" valign="top" align="center">

<img src="images/thumb/shakti-3.jpg" alt="SHAKTI necklace finished product" width="210"><br>
<sub><em>SHAKTI necklace</em></sub>

<br><br>

<img src="images/thumb/shakti-2.jpg" alt="SHAKTI suitcase and prototype build at Atal Tinkering Lab" width="210"><br>
<sub><em>SHAKTI suitcase & lab build</em></sub>

</td>
</tr>
</table>

<details>
<summary>📸 SHAKTI Build Photos</summary>

<p>
  <img src="images/thumb/shakti-4.jpg" height="130" alt="SHAKTI necklace lit up in the suitcase light box">
  <img src="images/thumb/x-arm.jpg" height="130" alt="Prototype build at Atal Tinkering Lab">
</p>

</details>

---

## 📄 Research Publications

| # | Title | Authors | Venue | Date | Link |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | *"Manzil" The Smart Wheelchair* | Kshitij Kumar Singh, Syed Rayaan Alam | IRJET Vol. 9, Issue 12 | Dec 2022 | [PDF](https://www.irjet.net/archives/V9/i12/IRJET-V9I12218.pdf) · [Issuu](https://issuu.com/irjet/docs/irjet-v9i12218) |
| 2 | *SHAKTI-Women Safety Device* | Vedansh Pandey, Navya Mishra, Shreyansh Gupta | IRJET Vol. 11, Issue 10 | Oct 2024 | [PDF](https://www.irjet.net/archives/V11/i10/IRJET-V11I1095.pdf) |
| 3 | *AEROPATH* | Kshitij Kumar Singh, Abhishek, Suchita | IRJET Vol. 11, Issue 11 | Nov 2024 | [PDF](https://www.irjet.net/archives/V11/i11/IRJET-V11I1128.pdf) |
| 4 | *Manzil: The Medically Advanced Electric Wheelchair* | Kshitij Kumar Singh, Navya Mishra | Engineering Paper (15 pp.) | 2024–26 | [DOI](https://doi.org/10.5281/zenodo.24725603) · [PDF](papers/Manzil-Advanced-Research-Paper.pdf) |
| 5 | *NeuroComm: A Non-Invasive Brain-Computer Interface System for Communication and Emotional Expression in Locked-In Syndrome* | Kshitij Kumar Singh, Syed Rayaan Alam | Zenodo Preprint (11 pp.) | 2024 | [DOI](https://doi.org/10.5281/zenodo.24725673) · [PDF](papers/NeuroComm-Research-Paper.pdf) |

---

## 🏆 Awards, Competitions & Milestones

### National Innovation Programs

| Award / Selection | Organisation | Year | Detail |
| :--- | :--- | :---: | :--- |
| **INSPIRE MANAK Award** (3×) | Ministry of Science & Technology, Govt. of India | 2023–26 | ₹10,000 each year (2023–24 DLEPCs, 2024–25, 2025–26) |
| **Public Choice Project 2024** | IRIS National Fair (DST + Broadcom) | Jan 2024 | NeuroCom — chosen via public review; Most Public View Award 2024 |
| **Prize Winner** | 3DP CoE Hackathon (IIT BHU + TiE Delhi-NCR) | Dec 2024 | Team Technoware — pitched SWASTH (Manzil) |
| **Top 500 of 6,000 Schools** | Youth Ideathon 2024 (Esri India + SIDBI) | 2024 | Team Technoware — project SWASTH (Manzil) |
| **Top 100 Selection** | Youth Ideathon 2023, IIT Delhi | Nov 2023 | Progressed from Top 1000 to Top 100 (Certificate of Excellence) |
| **Asia Book of Records** | Confirmed Duo Record | May 2023 | *"Youngest duo to publish a peer-reviewed research paper on Engineering and Technology"* (with S. R. Alam) |
| **India Book of Records** | 'IBR Achiever' Title | Apr 2026 | Confirmed record for 8 contest certificates & ₹10,000 DST/INSPIRE award |
| **Certificate of Merit** | CBSE National Science Exhibition 2022–23 | Feb 2023 | Lotus Valley International School, Gurugram |
| **Sir Cyril Taylor Young Leader Award** | AFS Effect+ Program | Jul 2023 | Winner — UN SDG-aligned social impact idea (TARANA 2023) |
| **Witblox Young Inventor — Finalist** | Techfest, IIT Bombay | 2023 | With Syed Rayaan Alam |
| **2nd Position** | IIC Regional Meet, BHU Varanasi | Feb 2024 | Innovation exhibition stall + special contribution certificate |
| **District Child Scientist** | National Children's Science Congress (NCSC) | Nov 2022 | *Jila Bal Vigyani* — Manzil ranked 1st in junior category |
| **National & Regional Exhibitor** | CBSE Science Exhibitions & Amrita Sustainable Innovators | 2022–24 | Lucknow (2022, 2023, 2024), Noida (2023–24), Faridabad (2024) |

<details>
<summary>🤖 Robotics & Technical Events</summary>

| Event | Date | Result / Tracks |
| :--- | :---: | :--- |
| **Sunfest 2022** | Jul 2022 | 🥇 1st Prize, Robotics Jr. (Team 2) |
| **TechnoXian World Robotics Championship** | Jul 2023 | 5 tracks: Bots Combat (60 kg), Fastest Line Follower, Jr. Innovation Contest, Jr. Robo Race, Drone Competition |

<p>
  <img src="images/thumb/tx-combat.jpg" height="125" alt="Bots Combat 60 kg">
  <img src="images/thumb/tx-line.jpg" height="125" alt="Fastest Line Follower">
  <img src="images/thumb/tx-innov.jpg" height="125" alt="Jr. Innovation Contest">
  <img src="images/thumb/tx-race.jpg" height="125" alt="Jr. Robo Race">
  <img src="images/thumb/tx-drone.jpg" height="125" alt="Drone Competition">
  <img src="images/thumb/sunfest.jpg" height="125" alt="Sunfest 2022 1st Prize">
</p>

</details>

<details>
<summary>🎓 Academic, Leadership & School Honours</summary>

- **Vice President, Technowares** — Sunbeam School Varuna Student Council (Investiture 2024–25)
- **Pragyan '25** (BHU, Aug 2025) — Certificate of Participation, National Space Day 2025
- **Most Innovative Child** (Feb 2023 & Feb 2024) — Citation of Appreciation
- **1st Position, Model Making** — Impetus '22 (Nov 2022)
- **Highest Marks in Computer Science** — Class VIII-D Citation of Excellence (Apr 2022)
- **Peer Educator Program** (Feb 2023) — Completed one-year program
- **2nd Position, Relay Race (Boys)** — Sports Honour '25
- **Ardent Reader** (Sep 2022) & **Impetus '23** (*The Smell of My Book*)

</details>

<details>
<summary>📸 Certificate Gallery</summary>

<p>
  <img src="images/thumb/inspire-2025-26.jpg" height="135" alt="INSPIRE MANAK 2025-26">
  <img src="images/thumb/inspire-2024-25.jpg" height="135" alt="INSPIRE MANAK 2024-25">
  <img src="images/thumb/inspire-2023-24.jpg" height="135" alt="INSPIRE MANAK 2023-24">
  <img src="images/thumb/inspire-district.jpg" height="135" alt="INSPIRE District certificate">
  <img src="images/thumb/iris-cert.jpg" height="135" alt="IRIS Public Choice 2024">
  <img src="images/thumb/ideathon23.jpg" height="135" alt="Youth Ideathon 2023 Top 100">
  <img src="images/thumb/cbse-national.jpg" height="135" alt="CBSE National Merit">
  <img src="images/thumb/afs.jpg" height="135" alt="AFS Young Leader Award">
  <img src="images/thumb/iic.jpg" height="135" alt="IIC Regional Meet BHU">
  <img src="images/thumb/pragyan.jpg" height="135" alt="Pragyan '25 BHU">
  <img src="images/thumb/ncsc.jpg" height="135" alt="NCSC 2022">
  <img src="images/thumb/compsci.jpg" height="135" alt="Computer Science Excellence">
  <img src="images/thumb/irjet-manzil.jpg" height="135" alt="IRJET Manzil">
  <img src="images/thumb/irjet-aeropath.jpg" height="135" alt="IRJET AEROPATH">
</p>

</details>

---

## 🔧 Engineering Lab & Crazy Builds

| Domain | Focus & Hands-on Work |
| :--- | :--- |
| **Embedded & Microcontrollers** | STM32F407, ESP32-S3/ESP8266, Arduino, WLED custom addressable lighting, waterproof ultrasonic/ToF cliff/ECG/SpO2 sensors |
| **Circuit Design & Power** | Schematic capture, simulation, custom PCB layout, soldering, PSUs, transformers, hardware bring-up |
| **UAVs & Robotics** | Multi-rotor drones, VTOL aircraft, flight controllers, combat/line-follower bots, fire-extinguishing robot |
| **3D Design & Fabrication** | Tinkercad, AutoCAD, Blender, mechanical enclosures, 3D printing & slicing |
| **Diagnostics & Repair** | Component-level troubleshooting for PCs, laptops, PlayStation (PS3, PS4, PS5), and Nintendo consoles |

<p>
  <img src="images/thumb/x-print1.jpg" height="130" alt="3D printer team">
  <img src="images/thumb/x-arm.jpg" height="130" alt="Robotic arm build">
  <img src="images/thumb/x-roof1.jpg" height="130" alt="RC jet roof test">
  <img src="images/thumb/x-jet1.jpg" height="130" alt="RC jet with transmitter">
  <img src="images/thumb/x-drone.jpg" height="130" alt="Indoor drone demo">
</p>

---

<p align="center">
  <strong>Let's build something that moves lives forward.</strong><br>
  Working on assistive technology, drones, or research? Reach out at <a href="mailto:kshitijsinghrajputji@gmail.com">kshitijsinghrajputji@gmail.com</a>.<br><br>
  <sub>© 2022–2026 Kshitij Kumar Singh · Varanasi, India</sub>
</p>
