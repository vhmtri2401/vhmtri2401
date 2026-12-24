# Hi, I'm Vo Hoang Minh Tri 👋

**AI Engineer at TMS** · Ho Chi Minh City, Vietnam

I build computer vision systems for factory inspection and offline voice agents that turn spoken Vietnamese into actions on a phone. I’m also pursuing a research master’s in Computer Science at the Industrial University of Ho Chi Minh City, where I study medical imaging.

[Portfolio](https://vhmtri2401.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/) · [Email](mailto:vhmtri2401@gmail.com)

## Zalo AI Challenge

### 🥇 2026 · [LifeMate Voice Agent](https://vhmtri2401.github.io/portfolio/#lifemate-voice-agent) · 1st of 2,300 teams

I built the agent that compares two speech transcripts, reads the app’s available tools and calls them to complete a request. It runs fully offline on a single RTX 5090.

To teach the model to use unfamiliar tools, I changed their names in the training examples. That way, it had to rely on the descriptions. Across 30+ experiments, I fine-tuned Qwen3.5-4B with LoRA on 11,600 examples and raised the public score from **58.84 to 80.20**.

### 🥈 2025 · AeroEyes Aerial Target Tracking · 2nd of 1,060 teams

Our drone had to find and track unfamiliar targets from just **three reference images per class**. I used YOLOE to detect candidates and MobileViT-S to reject look-alikes. When the detector missed a frame, the tracker estimated the target’s position from its recent motion. We ran the system on the drone during the live final.

## [Computer vision at TMS](https://vhmtri2401.github.io/portfolio/#hat-defect-detection)

- **Defect inspection** · I built a system that checks **200+ hats a day** at about **20 FPS**. It compares DINOv2 features against examples from defect-free hats and shows operators a live heatmap of suspicious regions.
- **Product photography** · I automated shot selection and background removal for four photos per hat, cutting processing time in half. Moving segmentation to OpenVINO made that step **2.6× faster** on CPU.
- **Data collection** · I designed a capture system with a Rust camera service, FastAPI backend and React interface so operators can capture four synchronized views with one button press.

## Medical imaging research

**[Multi-Scale Graph Neural Networks with Ordinal Supervision for Breast Density Assessment](https://vhmtri2401.github.io/portfolio/#breast-density-gnn)**<br>
First author · Under review at *Computer Methods and Programs in Biomedicine*

I represent each mammogram as a graph of image regions at multiple scales, then combine the available views to predict the ordered BI-RADS density categories. On VinDr-Mammo, the model achieved **71.1% macro-F1** and **0.954 AUC**.

[Mammography classification](https://github.com/vhmtri2401/mammo-density-classification) · [Breast ROI detection](https://github.com/vhmtri2401/ROI-Module)

## Education at IUH

- **M.Sc. in Computer Science** · December 2025 – present
- **B.Sc. in Data Science** · October 2020 – July 2025 · GPA 3.22/4.0

## Tools I use

| Area | Tools |
| --- | --- |
| Languages | Python, Rust, SQL, TypeScript |
| Vision and graph learning | PyTorch, PyTorch Geometric, OpenCV, YOLO, SAM |
| Fine-tuning and inference | LoRA, Unsloth, vLLM, ONNX Runtime, OpenVINO |
| Services and storage | FastAPI, Docker, PostgreSQL, MongoDB, MinIO/S3, Linux |
