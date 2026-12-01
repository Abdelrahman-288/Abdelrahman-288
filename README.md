<h1 align="center">Abdelrahman Ihab</h1>

<h3 align="center">
Computer Engineer • AI / ML • Computer Vision • Cybersecurity • Robotics
</h3>

<p align="center">
Building intelligent systems that <b>see, reason, act, and stay secure.</b>
</p>

<p align="center">
  <a href="https://abdelrahman-288.github.io">
    <img src="https://img.shields.io/badge/Portfolio-Visit-FF2233?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/abdelrahmanihab288">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/Abdelrahman-288">
    <img src="https://img.shields.io/badge/GitHub-Abdelrahman--288-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

---

## Professional Profile

I am a fifth-year **Computer Engineering student at the Egypt-Japan University of Science and Technology (E-JUST)** with a focus on **Artificial Intelligence, Machine Learning, Computer Vision, Cybersecurity, and Robotics**.

My work centers on building complete engineering systems rather than isolated models — from data preparation and model development to backend integration, deployment, testing, and real-world evaluation.

I have developed systems involving:

- Retrieval-Augmented Generation and Large Language Models
- Computer Vision and real-time object detection
- NLP and intelligent routing systems
- Malware classification and security analysis
- TinyML and edge AI
- Autonomous robotics and embedded systems
- Network security and enterprise cybersecurity

With Vortex Robotics, I built the Computer Vision pipeline for the Pioneer team **Nautix**, which won **1st Place, Best Design, and Best Presentation at the MATE ROV 2026 Pioneer Level competition**. For the 2027 season I joined the Explorer team **Titans** and now lead its 6-person Computer Vision team.

---

## Areas of Expertise

### Artificial Intelligence & Machine Learning

`Deep Learning` `NLP` `Transformers` `LLMs` `RAG` `CNNs` `BiLSTM` `Classical ML` `Model Evaluation`

### Computer Vision

`YOLO` `OpenCV` `Object Detection` `Tracking` `Homography` `Keypoint Detection` `3D Reconstruction` `Synthetic Data`

### Cybersecurity

`Malware Analysis` `Network Security` `FortiGate` `Incident Response` `Threat Detection` `VPN` `SD-WAN` `IPS` `Cryptography`

### Robotics & Edge AI

`ROS 2` `TinyML` `Embedded AI` `Arduino Portenta H7` `FOMO` `Autonomous Systems` `Sensor Integration`

### Software & Engineering

`Python` `C` `C++` `FastAPI` `Streamlit` `Git` `GitHub` `Linux` `Docker` `REST APIs`

---

# Selected Projects

## RAG-Based E-commerce Customer Support Chatbot

An end-to-end intelligent customer-support platform combining NLP classifiers, semantic retrieval, LLM generation, and confidence-aware routing.

**Key results**

- Language Detection — **99.5%**
- Intent Classification — **99.8%**
- DistilBERT Sentiment Classification — **97.7%**
- FAISS retrieval over **24K+ knowledge-base entries**
- Confidence- and sentiment-aware escalation system
- Grounded response generation using Groq-hosted LLMs
- FastAPI backend and Streamlit interface
- Adversarial testing for ambiguous and low-confidence inputs

**Technologies**

`Python` `PyTorch` `Hugging Face` `Sentence Transformers` `FAISS` `Scikit-learn` `Groq API` `FastAPI` `Streamlit` `Pytest`

[View Repository](https://github.com/Abdelrahman-288/Rag-Ecommerce-Customer-Support-Chatbot)

---

## Nautix — MATE ROV 2026

Computer Vision and underwater robotics system developed for the MATE ROV competition.

As a member of Vortex Robotics' Pioneer team, I built the AI pipeline for biodiversity analysis and underwater scene understanding.

**2027 season:** Computer Vision Lead for the Explorer team (Titans), leading a 6-person team.

**Key contributions**

- European Green Crab detection using YOLOv8
- Synthetic-data augmentation for limited underwater datasets
- Occlusion recovery and trajectory interpolation
- **95%+ trajectory continuity**
- 3D coral garden reconstruction
- Real-world spatial calibration and metric scaling

**Achievements**

🥇 **1st Place — MATE ROV 2026 Pioneer Level**  
🏆 **Best Design Award**  
🎤 **Best Presentation Award**

**Technologies**

`Python` `YOLOv8` `OpenCV` `NumPy` `Synthetic Data` `Homography` `3D Reconstruction`

[View Repository](https://github.com/Abdelrahman-288/Mate-ROV-Pioneer-2026)

---

## Credit Card Fraud Detection — Kaggle Playground S6E11

A competition pipeline for fraud detection on 700K transactions (1.7% fraud), ranked by ROC AUC.

**Key results**

- **Private leaderboard rank 162** — climbed **819 places** from the public board
- Private AUC **0.94948**, 5-fold CV **0.95251**
- Final submissions chosen by honest cross-validation instead of the public leaderboard

**Pipeline**

- Nested target encoding of numeric values, digits, decimals and feature interactions
- GPU XGBoost, LightGBM and CatBoost, logistic regression and an MLP with periodic embeddings
- Target-first GPT-2 language model that scores each row under both labels with Bayes' rule
- Rank-normalized logistic stacker over ~290 out-of-fold models, fit on GPU with PyTorch L-BFGS

**Technologies**

`Python` `XGBoost` `LightGBM` `CatBoost` `PyTorch` `Transformers` `Scikit-learn` `Pandas`

[View Repository](https://github.com/Abdelrahman-288/kaggle-credit-card-fraud)

---

## Hybrid AI Malware Classification & Detection System

A multi-stage malware-analysis platform combining deep learning, binary analysis, opcode modeling, explainable AI, and security tooling.

**Key components**

- Binary-to-image malware visualization
- CNN feature extraction
- Opcode sequence analysis using BiLSTM
- Ensemble classification
- PE-header inspection
- Entropy analysis
- Static malware analysis
- Grad-CAM explainability
- Automated threat-report generation
- Interactive Streamlit dashboard

The system was developed using the **Microsoft BIG 2015 malware dataset**, containing more than 10,000 malware samples across nine malware families.

**Technologies**

`Python` `TensorFlow` `CNN` `BiLSTM` `Ghidra` `pefile` `Grad-CAM` `Streamlit`

[View Repository](https://github.com/Abdelrahman-288/malware-classification-system)

---

## VLM-Enhanced Autonomous AI Security Patrol

An autonomous security system combining **TinyML, Computer Vision, and Vision-Language Models** in an edge-cloud architecture.

**Key components**

- Edge object detection using TinyML
- FOMO-based inference
- Vision-Language Model reasoning
- INT8 model quantization
- Embedded inference on Arduino Portenta H7
- Cloud-assisted interpretation using Groq Vision
- Reduced unnecessary cloud inference through hierarchical AI routing

**Technologies**

`Arduino Portenta H7` `Portenta Vision Shield` `TinyML` `FOMO` `VLM` `Groq API` `Embedded AI`

[View Repository](https://github.com/Abdelrahman-288/VLM-Enhanced-Autonomous-AI-Security-Patrol)

---

## Tennis Match Analytics

A Computer Vision pipeline that converts fixed-camera tennis footage into automated match analytics.

**Capabilities**

- Player detection
- Ball detection and tracking
- Court keypoint regression
- Homography-based court mapping
- Trajectory interpolation
- Player-speed estimation
- Shot-direction analysis
- Rally and movement statistics

The system achieved **93.31% accuracy on computed match statistics**.

**Technologies**

`Python` `YOLOv8` `PyTorch` `OpenCV` `CNN` `Homography`

[View Repository](https://github.com/Abdelrahman-288/Tennis-Analysis)

---

## Deep Face Detection System

A custom face-detection system built using transfer learning with a pretrained VGG16 backbone.

**Pipeline**

- Custom dataset creation
- LabelMe annotation
- Bounding-box regression
- Binary classification
- VOC / COCO export
- Model training and evaluation
- Image inference
- Webcam inference
- Gradio deployment

**Technologies**

`Python` `TensorFlow` `VGG16` `OpenCV` `LabelMe` `Gradio`

[View Repository](https://github.com/Abdelrahman-288/Deep_Face_Detection_Project)

---

## Heart Disease Prediction

A complete Machine Learning pipeline for heart-disease prediction using the UCI Heart Disease dataset.

**Pipeline**

- Data preprocessing
- Exploratory Data Analysis
- Feature selection
- PCA
- Logistic Regression
- Decision Trees
- Random Forest
- Support Vector Machines
- GridSearchCV / RandomizedSearchCV
- Unsupervised clustering
- Streamlit deployment

**Technologies**

`Python` `Scikit-learn` `Pandas` `NumPy` `Matplotlib` `Streamlit`

[View Repository](https://github.com/Abdelrahman-288/Heart_Disease_Prediction)

---

# Technical Stack

### Languages

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
</p>

### AI / Machine Learning

<p>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
</p>

### Computer Vision

<p>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/YOLO-00FFFF?style=flat-square"/>
</p>

### Backend & Deployment

<p>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

### Engineering Tools

<p>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white"/>
</p>

---

# Experience & Professional Training

### Vortex Robotics — Computer Vision Lead
**Jan 2026 – Present**

- **2027 season — Explorer team (Titans):** joined Aug 2026; Computer Vision Lead since Oct 2026, leading a 6-person team
- Vision work for the 2027 MATE ROV Explorer missions: seagrass-bed change detection, mid-water organism identification versus marine snow, vision-guided autonomous cargo docking, and satellite-imagery hurricane tracking
- **2026 season — Pioneer team (Nautix):** built the YOLOv8 computer vision pipeline (European green crab detection, trajectory interpolation, 3D coral reconstruction)
- Nautix won 1st Place, Best Design and Best Presentation at the MATE ROV 2026 Pioneer Regional Competition

### Information Technology Institute — Applied AI Program, Level 2
**Aug 2026 – Sep 2026**

- Python for Artificial Intelligence
- Computer Vision
- YOLO object detection
- Pretrained models
- Natural Language Processing
- Large Language Models
- Generative AI
- Retrieval-Augmented Generation
- AI application development and deployment

### Information Technology Institute — Network & Cybersecurity
**Jul 2026 – Aug 2026**

- Advanced Networking
- Network Fundamentals
- Cybersecurity Essentials
- Ethical Hacking
- Huawei Cloud HCCDA — Tech Essentials

### National Telecom Institute / ITIDA — Fortinet Cybersecurity
**Aug 2025 – Sep 2025**

Completed an intensive **120-hour cybersecurity program** with an overall score of **93%**.

Worked with:

`FortiGate` `NAT` `FSSO` `Routing` `FortiManager` `SSL VPN` `IPSec VPN` `SD-WAN` `Security Fabric` `IPS` `Antivirus` `Web Filtering` `High Availability` `PKI`

### ITI — NVIDIA AI Program
**Sep 2025 – Oct 2025**

Completed:

- **Building LLM Applications with Prompt Engineering**
- **AI for All: From Basics to Generative AI**

---

# Achievements

| Achievement | Organization |
|---|---|
| 🥇 1st Place — Pioneer Level | MATE ROV 2026 |
| 🏆 Best Design Award | MATE ROV 2026 |
| 🎤 Best Presentation Award | MATE ROV 2026 |
| 📈 Rank 162 (+819) — Credit Card Fraud Detection | Kaggle Playground S6E11 |
| 🛡 Fortinet Cybersecurity Program — 93% | NTI / ITIDA |
| 🤖 Applied AI Program Level 2 | ITI |
| 🧠 NVIDIA AI & LLM Programs | NVIDIA / ITI |
| 🔐 Cybersecurity Certificate | IBM SkillsBuild |
| ☁️ HCCDA Tech Essentials | Huawei Cloud |

---

# Currently Exploring

- Advanced Retrieval-Augmented Generation
- AI Agents and agentic workflows
- Vision-Language Models
- Multi-robot collaboration
- Autonomous navigation
- ROS 2
- Cloud and AI security
- Security-focused AI systems

---

# GitHub Analytics

<p align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=Abdelrahman-288&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github"/>
</p>

<p align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abdelrahman-288&layout=compact&theme=tokyonight&hide_border=true"/>
</p>

---

# Connect

<p align="center">

<a href="https://www.linkedin.com/in/abdelrahmanihab288">
<img src="https://img.shields.io/badge/LinkedIn-Abdelrahman%20Ihab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="https://abdelrahman-288.github.io">
<img src="https://img.shields.io/badge/Portfolio-View%20Portfolio-FF2233?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>

<a href="https://github.com/Abdelrahman-288">
<img src="https://img.shields.io/badge/GitHub-Abdelrahman--288-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</p>

---

<p align="center">
<b>AI • Computer Vision • Cybersecurity • Robotics</b>
</p>

<p align="center">
Building intelligent systems from research and experimentation to deployment.
</p>
