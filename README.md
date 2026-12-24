<div align="center">

[![Vo Hoang Minh Tri · AI Engineer at TMS · Computer Vision, Voice Agents and Medical Imaging](./hero.svg)](https://vhmtri2401.github.io/portfolio/)

[![Portfolio](https://img.shields.io/badge/Portfolio-09695F?style=flat-square&logo=googlechrome&logoColor=white)](https://vhmtri2401.github.io/portfolio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/)
[![Gmail](https://img.shields.io/badge/Gmail-A33B49?style=flat-square&logo=gmail&logoColor=white)](mailto:vhmtri2401@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-222D45?style=flat-square&logo=github&logoColor=white)](https://github.com/vhmtri2401)

**Ho Chi Minh City, Vietnam** · M.Sc. student at IUH

</div>

I build computer vision systems for factory inspection and offline voice agents that turn spoken Vietnamese into actions on a phone. At the Industrial University of Ho Chi Minh City, I research how to assess breast density from mammograms.

## 🏆 Zalo AI Challenge

### 🥇 [LifeMate Voice Agent](https://vhmtri2401.github.io/portfolio/#lifemate-voice-agent)

**2026 · 1st of 2,300 teams**<br>`Qwen3.5-4B` `LoRA` `vLLM`

I built an agent that compares two speech transcripts and chooses which tools to call on a phone. It runs offline on one RTX 5090. Across 30+ experiments, I raised the public score from **58.84 to 80.20**.

<details>
<summary>How I trained the agent to use unfamiliar tools</summary>

I changed tool names in the training examples so the model had to read the descriptions. I then fine-tuned Qwen3.5-4B with LoRA on 11,600 examples drawn from real transcripts and simulated speech recognition errors.

</details>

### 🥈 AeroEyes Aerial Target Tracking

**2025 · 2nd of 1,060 teams**<br>`YOLOE` `MobileViT-S` `Docker`

Our drone had to track unfamiliar targets from just **three reference images per class**. I used YOLOE to detect candidates and MobileViT-S to reject look-alikes. We ran the tracker on the drone during the live final.

<details>
<summary>How the tracker handled missed detections</summary>

When the detector missed a frame, the tracker estimated the target’s position from its recent motion. It also refreshed the reference features as the target’s appearance changed.

</details>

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

## 🛠️ Tools I use

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Vision and graph learning**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-4169A1?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-4169A1?style=flat-square&logo=ultralytics&logoColor=white)
![SAM](https://img.shields.io/badge/SAM-4169A1?style=flat-square&logo=meta&logoColor=white)

**Fine-tuning and inference**<br>
![LoRA](https://img.shields.io/badge/LoRA-4169A1?style=flat-square)
![Unsloth](https://img.shields.io/badge/Unsloth-4169A1?style=flat-square)
![vLLM](https://img.shields.io/badge/vLLM-4169A1?style=flat-square)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-4169A1?style=flat-square&logo=onnx&logoColor=white)
![OpenVINO](https://img.shields.io/badge/OpenVINO-4169A1?style=flat-square&logo=intel&logoColor=white)

**Services and storage**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-157A43?style=flat-square&logo=mongodb&logoColor=white)
![MinIO/S3](https://img.shields.io/badge/MinIO%2FS3-C72E49?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-222222?style=flat-square&logo=linux&logoColor=white)

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=vhmtri2401&custom_title=GitHub%20Stats&card_width=495&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0C1B33&title_color=90BEFF&icon_color=58E4CE&text_color=D6E6FA)

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=vhmtri2401&theme=tokyonight&hide_border=true&background=0C1B33&stroke=90BEFF&ring=58E4CE&fire=58E4CE&currStreakLabel=90BEFF)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=vhmtri2401&layout=compact&card_width=495&theme=tokyonight&hide_border=true&bg_color=0C1B33&title_color=90BEFF&text_color=D6E6FA)

</div>

---

<div align="center">

### 💬 Let’s connect!

[Portfolio](https://vhmtri2401.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/) · [Email](mailto:vhmtri2401@gmail.com)

</div>
