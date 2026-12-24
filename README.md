<div align="center">

# 👋 Hi, I'm Vo Hoang Minh Tri

[![AI Engineer at TMS · Zalo AI Challenge 2026 Winner](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=2F81F7&center=true&vCenter=true&width=650&lines=AI+Engineer+%40+TMS;Computer+Vision+%7C+LLM+Agents+%7C+Medical+Imaging;Winner+%40+Zalo+AI+Challenge+2026;Runner-up+%40+Zalo+AI+Challenge+2025)](https://vhmtri2401.github.io/portfolio/)

[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vhmtri2401@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=About.me&logoColor=white)](https://vhmtri2401.github.io/portfolio)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vhmtri2401)

</div>

---

## 🧑‍💻 About Me

**AI Engineer at TMS** · Ho Chi Minh City, Vietnam

I build computer vision systems for factory inspection and offline voice agents that turn spoken Vietnamese into actions on a phone. I’m also pursuing a research master’s in Computer Science at the Industrial University of Ho Chi Minh City, where I study medical imaging.

---

## 🏆 Zalo AI Challenge

### 🥇 2026 · [LifeMate Voice Agent](https://vhmtri2401.github.io/portfolio/#lifemate-voice-agent) · 1st of 2,300 teams

I built the agent that compares two speech transcripts, reads the app’s available tools and calls them to complete a request. It runs fully offline on a single RTX 5090.

To teach the model to use unfamiliar tools, I changed their names in the training examples. That way, it had to rely on the descriptions. Across 30+ experiments, I fine-tuned Qwen3.5-4B with LoRA on 11,600 examples and raised the public score from **58.84 to 80.20**.

### 🥈 2025 · AeroEyes Aerial Target Tracking · 2nd of 1,060 teams

Our drone had to find and track unfamiliar targets from just **three reference images per class**. I used YOLOE to detect candidates and MobileViT-S to reject look-alikes. When the detector missed a frame, the tracker estimated the target’s position from its recent motion. We ran the system on the drone during the live final.

## 🏭 [Computer vision at TMS](https://vhmtri2401.github.io/portfolio/#hat-defect-detection)

- **Defect inspection** · I built a system that checks **200+ hats a day** at about **20 FPS**. It compares DINOv2 features against examples from defect-free hats and shows operators a live heatmap of suspicious regions.
- **Product photography** · I automated shot selection and background removal for four photos per hat, cutting processing time in half. Moving segmentation to OpenVINO made that step **2.6× faster** on CPU.
- **Data collection** · I designed a capture system with a Rust camera service, FastAPI backend and React interface so operators can capture four synchronized views with one button press.

## 🔬 Medical imaging research

**[Multi-Scale Graph Neural Networks with Ordinal Supervision for Breast Density Assessment](https://vhmtri2401.github.io/portfolio/#breast-density-gnn)**<br>
First author · Under review at *Computer Methods and Programs in Biomedicine*

I represent each mammogram as a graph of image regions at multiple scales, then combine the available views to predict the ordered BI-RADS density categories. On VinDr-Mammo, the model achieved **71.1% macro-F1** and **0.954 AUC**.

[Mammography classification](https://github.com/vhmtri2401/mammo-density-classification) · [Breast ROI detection](https://github.com/vhmtri2401/ROI-Module)

## 🎓 Education at IUH

- **M.Sc. in Computer Science** · December 2025 – present
- **B.Sc. in Data Science** · October 2020 – July 2025 · GPA 3.22/4.0

---

## 🛠️ Tools I use

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169A1?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

### Vision and graph learning

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-4169A1?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-4169A1?style=for-the-badge&logo=ultralytics&logoColor=white)
![SAM](https://img.shields.io/badge/SAM-4169A1?style=for-the-badge&logo=meta&logoColor=white)

### Fine-tuning and inference

![LoRA](https://img.shields.io/badge/LoRA-4169A1?style=for-the-badge)
![Unsloth](https://img.shields.io/badge/Unsloth-4169A1?style=for-the-badge)
![vLLM](https://img.shields.io/badge/vLLM-4169A1?style=for-the-badge)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-4169A1?style=for-the-badge&logo=onnx&logoColor=white)
![OpenVINO](https://img.shields.io/badge/OpenVINO-4169A1?style=for-the-badge&logo=intel&logoColor=white)

### Services and storage

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-157A43?style=for-the-badge&logo=mongodb&logoColor=white)
![MinIO/S3](https://img.shields.io/badge/MinIO%2FS3-C72E49?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-222222?style=for-the-badge&logo=linux&logoColor=white)

---

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=vhmtri2401&show_icons=true&theme=tokyonight&hide_border=true&bg_color=1a1b27&title_color=70a5fd&icon_color=bf91f3&text_color=38bdae)

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=vhmtri2401&theme=tokyonight&hide_border=true&background=1a1b27&stroke=70a5fd&ring=bf91f3&fire=bf91f3&currStreakLabel=70a5fd)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=vhmtri2401&layout=compact&theme=tokyonight&hide_border=true&bg_color=1a1b27&title_color=70a5fd&text_color=38bdae)

</div>

---

<div align="center">

### 💬 Let’s connect!

[Portfolio](https://vhmtri2401.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/) · [Email](mailto:vhmtri2401@gmail.com)

</div>
