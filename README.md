<div align="center">
<a name="profile-top"></a>

[![Vo Hoang Minh Tri · AI Engineer at TMS · Computer Vision, Voice Agents and Medical Imaging](./hero.svg)](https://vhmtri2401.github.io/portfolio/)

[![Portfolio](https://img.shields.io/badge/Portfolio-09695F?style=flat&logo=safari&logoColor=white)](https://vhmtri2401.github.io/portfolio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/)
[![Gmail](https://img.shields.io/badge/Gmail-A33B49?style=flat&logo=gmail&logoColor=white)](mailto:vhmtri2401@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-222D45?style=flat&logo=github&logoColor=white)](https://github.com/vhmtri2401)

**M.Sc. student at IUH** · Ho Chi Minh City, Vietnam

[Competitions](#zalo-ai-challenge) · [Industry](#industry-and-research) · [Research](#research) · [Toolkit](#toolkit) · [GitHub](#github-activity)

</div>

I build vision systems that catch defects on a factory line and voice agents that run offline. For my master’s research at the Industrial University of Ho Chi Minh City (IUH), I study how graph neural networks can combine multiple mammogram views.

## Zalo AI Challenge

<p align="center">
<a href="https://vhmtri2401.github.io/portfolio/#lifemate-voice-agent"><img width="364" src="./assets/lifemate.svg" alt="LifeMate · Zalo AI Challenge 2026 · 1st of 2,300 teams"></a> <a href="https://vhmtri2401.github.io/portfolio/#aeroeyes-tracking"><img width="364" src="./assets/aeroeyes.svg" alt="AeroEyes · Zalo AI Challenge 2025 · 2nd of 1,060 teams"></a>
</p>

**🥇 [LifeMate · Vietnamese voice agent](https://vhmtri2401.github.io/portfolio/#lifemate-voice-agent)**

What should a phone do when two speech transcripts disagree? I built an agent that reconciles both versions and calls the right app tools. It runs offline on one RTX 5090, with a **30-second limit per request**.

<details>
<summary>Public score · <strong>58.84 to 80.20</strong></summary>

I renamed tools in the training examples so the model had to read their descriptions. I kept a training trace only when replaying it reproduced the expected tool calls and final state.

Across 30+ experiments, I fine-tuned Qwen3.5-4B with LoRA on 11,600 examples and cut dataset preparation from 25 minutes to 70 seconds. I used vLLM for inference.

</details>

**🥈 [AeroEyes · Aerial target tracking](https://vhmtri2401.github.io/portfolio/#aeroeyes-tracking)**

Our search-and-rescue drone had **three reference images per class** to identify unfamiliar targets. I used YOLOE to find candidates and MobileViT-S to reject look-alikes. We ran the system on the drone during the live final.

<details>
<summary>Keeping track through missed detections</summary>

We deployed the tracker in Docker. It refreshed its reference features as the target changed appearance. When the detector missed a frame, it estimated the next position from the target’s recent velocity.

</details>

## Industry and research

<p align="center">
<a href="https://vhmtri2401.github.io/portfolio/#hat-defect-detection"><img width="364" src="./assets/inspection.svg" alt="TMS · Hat inspection · 200+ hats per day"></a> <a href="https://vhmtri2401.github.io/portfolio/#breast-density-gnn"><img width="364" src="./assets/density.svg" alt="IUH · Breast density research · 71.1% macro-F1 on VinDr-Mammo"></a>
</p>

### [Production inspection at TMS](https://vhmtri2401.github.io/portfolio/#hat-defect-detection)

**AI Engineer** · February 2026 – present

I built a system that compares each hat with examples of defect-free products. At **about 20 frames per second**, operators see a live heatmap showing where to inspect.

<details>
<summary>From camera capture to product photography</summary>

- **Capture** · One button triggers four synchronized views through a Rust camera service, FastAPI and React.
- **Detection** · I trained YOLOE on 711 images to locate components across five views. The model reached 99.5% mAP50 on the in-house dataset.
- **Inspection** · I compare DINOv2 features with their nearest neighbors in a bank of defect-free examples.
- **Photography** · Automated shot selection and background removal halved processing time. Moving segmentation to OpenVINO made that step 2.6× faster on CPU.

</details>

### Research

**[Multi-Scale Graph Neural Networks with Ordinal Supervision for Breast Density Assessment](https://vhmtri2401.github.io/portfolio/#breast-density-gnn)**

**First author** · Under review at *Computer Methods and Programs in Biomedicine*

I represent each mammogram as a graph of image regions at several scales. The model combines available views and learns the order of the four BI-RADS density categories. On VinDr-Mammo it reached **71.1% macro-F1** and **0.954 AUC**.

| Public code | What you’ll find |
| :--- | :--- |
| [Density classification](https://github.com/vhmtri2401/mammo-density-classification) | DICOM preprocessing, graph construction, training and patient-level inference |
| [Breast ROI detection](https://github.com/vhmtri2401/ROI-Module) | YOLOX conversion to TensorRT and cropping for DICOM and PNG images |

**Education · IUH**

- **M.Sc. in Computer Science** · Research track · Dec 2025 – present
- **B.Sc. in Data Science** · GPA 3.22/4.0 · Oct 2020 – Jul 2025

## Toolkit

**Languages**<br>
![Python](https://img.shields.io/badge/Python-254779?style=flat&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-254779?style=flat&logo=rust&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-254779?style=flat&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-254779?style=flat&logo=typescript&logoColor=white)

**Vision and graph learning**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-493987?style=flat&logo=pytorch&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-493987?style=flat)
![OpenCV](https://img.shields.io/badge/OpenCV-493987?style=flat&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-493987?style=flat&logo=ultralytics&logoColor=white)
![SAM](https://img.shields.io/badge/SAM-493987?style=flat&logo=meta&logoColor=white)

**Fine-tuning and inference**<br>
![LoRA](https://img.shields.io/badge/LoRA-09665E?style=flat)
![Unsloth](https://img.shields.io/badge/Unsloth-09665E?style=flat)
![vLLM](https://img.shields.io/badge/vLLM-09665E?style=flat)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-09665E?style=flat&logo=onnx&logoColor=white)
![OpenVINO](https://img.shields.io/badge/OpenVINO-09665E?style=flat&logo=intel&logoColor=white)

**Services and storage**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-324660?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-324660?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-324660?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-324660?style=flat&logo=mongodb&logoColor=white)
![MinIO/S3](https://img.shields.io/badge/MinIO%2FS3-324660?style=flat)
![Linux](https://img.shields.io/badge/Linux-324660?style=flat&logo=linux&logoColor=white)

## GitHub activity

<p align="center">
<img width="364" src="https://github-readme-stats.vercel.app/api?username=vhmtri2401&custom_title=GitHub%20Stats&card_width=380&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0C1B33&title_color=90BEFF&icon_color=58E4CE&text_color=D6E6FA&disable_animations=true&rank_icon=github" alt="GitHub contributions and repository statistics"> <img width="364" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vhmtri2401&layout=compact&card_width=380&theme=tokyonight&hide_border=true&bg_color=0C1B33&title_color=90BEFF&text_color=D6E6FA&disable_animations=true&langs_count=6" alt="Languages by code volume in public repositories">
<br>
<img width="495" src="https://streak-stats.demolab.com/?user=vhmtri2401&theme=tokyonight&hide_border=true&background=0C1B33&stroke=90BEFF&ring=58E4CE&fire=58E4CE&currStreakLabel=90BEFF&disable_animations=true&card_width=495" alt="Current and longest contribution streaks">
</p>

<div align="center">

![](./assets/signal.svg)

### Let’s connect

Working on offline Vietnamese agents, visual inspection or medical imaging? I’d love to compare notes.

[Email me](mailto:vhmtri2401@gmail.com) · [LinkedIn](https://www.linkedin.com/in/tri-vo-hoang-minh-2a03bb39a/) · [Portfolio](https://vhmtri2401.github.io/portfolio/) · [Back to top](#profile-top)

</div>
