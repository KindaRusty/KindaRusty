<div align="center">

# Hello, I'm KindaRusty!

[![GitHub followers](https://img.shields.io/github/followers/KindaRusty?style=social)](https://github.com/KindaRusty)
[![Discord](https://img.shields.io/badge/Discord-kindarusty-7289DA?style=flat&logo=discord&logoColor=white)](https://discord.com/users/902697307101884416)

**Computer Science Student · AI Enthusiast · Problem Solver**

_Swinburne University of Technology — Da Nang Campus_

</div>

---

## About Me

Third-year Computer Science student with a passion for **Artificial Intelligence** and challenging programming problems. I thrive on building innovative solutions and exploring cutting-edge technologies.

- Currently focusing on **Computer Vision**, **Deep Learning** and **End-to-end ML systems**
- Led a 4-person team that built **SmartAttend**, a real-time face recognition attendance system with liveness and emotion detection
- **1st Runner-up** at the Swinburne Qualcomm Winter Bootcamp 2026 (Physical Edge AI) with **DriveGuard Q**, an offline driver drowsiness and crash co-pilot
- Building a strong foundation in Computer Science fundamentals
- Always eager to tackle complex problems and learn new technologies
- Goal: Become proficient in AI development and contribute to impactful projects

---

## Tech Stack

The tools I have written the most code with. Each project below lists its own stack.

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge)

**Machine Learning & Computer Vision**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Applications**

![.NET](https://img.shields.io/badge/ASP.NET_Core_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=for-the-badge&logo=qt&logoColor=white)

---

## Featured Projects

### SmartAttend: Face Recognition Attendance with Liveness & Emotion

> **COS30082 · Applied Machine Learning · Team Project (Team Leader)**

A real-time attendance app that recognises registered people by webcam and blocks check-ins from faces it classifies as fake. The team trained or fine-tuned all three models. The full pipeline runs at **33 FPS** with one face on a laptop CPU.

**My role:** I led a team of four, integrated every model, and built the desktop app, attendance logic and security alerts.

**What I did well**

- **Designed for teamwork:** I fixed the module interfaces in week 1 and used dummy models, so the whole app could be built and tested before any real model was ready.
- **Reliable check-ins:** one frame is never enough. A check-in needs 8 consecutive live frames and 5 of 8 matching identity votes.
- **Security alerts:** an unknown visitor who stays for 3 seconds, or a face flagged as fake for 1.5 seconds, raises an alert with a snapshot.

**What I improved**

- **Liveness:** I found that the first model had learned to spot the phone's edges, not the fake face. Mixing in CelebA-Spoof data and adding random zoom cut missed attacks on edge-free crops from **63.5% to 0%** for a person not used in training. AUC on CelebA-Spoof rose from **0.556 to 0.943**.
- **Speed on a small board:** I ported the system to an Arduino UNO Q. Moving the face models to ncnn and scheduling the heavy steps cut processing from **490 ms to 47 ms** per frame with one face.

**Team results:** face verification improved from AUC 0.951 to **0.963** in the deployed model, and emotion accuracy on FER-2013 rose from 59.9% to **66.7%**.

**Stack:** `Python` `PyTorch` `OpenCV` `PyQt5` `ncnn` `pytest`

🔗 [View repository](https://github.com/KindaRusty/Testing-Facial-Recognition-with-Emotion-and-Liveness)

---

### DriveGuard Q: Offline Driver Drowsiness & Crash Co-pilot

> **🥈 1st Runner-up · Swinburne Qualcomm Winter Bootcamp 2026 (Physical Edge AI) · Team of 4**

A safety device for cars and motorbikes that runs on an Arduino UNO Q. It watches the driver's eyes, switches to a motion sensor when dark sunglasses or low light hide them, and sends an SOS on Telegram if a crash is not cancelled within 10 seconds. All detection runs on the board, without internet.

**My role:** I built the camera and vision part: the four-model ONNX pipeline, the eye-state model and the vision tests.

**What I did well**

- **Small, accurate model:** I trained a **97 KB** eye-state classifier that reached AUC **0.997** and labelled 446 of 456 eye photos of unseen people correctly.
- **Real time on the board:** the detector rests while a face is tracked, and only the newest frame is kept. Four models run at about **7.6 FPS** on the CPU.
- **Hidden eyes as a signal:** the pipeline detected 71 of 76 photos with real sunglasses, which tells the system to rely on the motion sensor.

**Known limit:** the crash flow was tested with simulated sensor data, not in a real vehicle.

**Stack:** `Python` `ONNX Runtime` `OpenCV` `NumPy` `Arduino UNO Q`

🔗 [View repository](https://github.com/KindaRusty/Hackathon-Winter-Bootcamp-2026)

---

### TBRGS: Traffic-Based Route Guidance System

> **COS30019 · Introduction to Artificial Intelligence · Team Project**

A web app that predicts traffic flow from real Melbourne sensor data (SCATS, October 2006) and suggests the five fastest routes on a map.

**My role:** I wrote most of the pipeline, from data cleaning and model training to routing and the Flask web app.

**What I did well**

- **End-to-end system:** predicted flow becomes travel time on an OpenStreetMap road network, and Yen's K-shortest-paths algorithm ranks the routes.
- **Fair model comparison:** I tested LSTM and GRU against an XGBoost baseline. The simpler model scored slightly higher (R² **0.58** against 0.56), because lag features already captured the daily pattern.

**What I improved**

- **Features:** the first version used only traffic volume, one day at a time. I added lag, time-of-day and weekday features, and split the series wherever days were missing.
- **Response and testing:** I cached predictions for every site and 15-minute interval, so routing can skip live inference. The test suite covers 13 scenarios, including disconnected roads and missing data.

**Stack:** `Python` `TensorFlow/Keras` `XGBoost` `pandas` `Flask`

🔗 [View repository](https://github.com/KindaRusty/TBRGS-Traffic-Based-Route-Guidance-System)

---

## More Projects

| Project | What it is | Stack |
| ------- | ---------- | ----- |
| [Spam Detection Platform](https://github.com/THungB/Full-Stack-Web-Development-for-AI-Application-in-Cybersecurity) | Team project (COS30049): spam classifier served to a web dashboard, Telegram bot and browser extension | `scikit-learn` `FastAPI` `React` |
| [TensorTonic Solutions](https://github.com/KindaRusty/TensorTonic-Solutions) | Machine learning algorithms implemented from scratch | `Python` `NumPy` |

---

## Languages

| Language      | Proficiency                            |
| ------------- | -------------------------------------- |
| 🇻🇳 Vietnamese | Native                                 |
| 🇺🇸 English    | Proficient (6.5 IELTS or 120 Duolingo) |
| 🇯🇵 Japanese   | Learning (Currently N4 waiting for test result)  |

---

## Connect With Me

<div align="center">

[![Discord](https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/902697307101884416)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/KindaRusty)

</div>
