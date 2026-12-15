<!-- Hero / Intro -->
<h1 align="center">👋 Emil Hed</h1>
<p align="center">
    <b>Founding Robotics Engineer @ <a href="https://cotarobotics.com">Cota Robotics</a></b><br>
    <i>M.Sc. Systems, Control & Robotics</i> @ KTH Royal Institute of Technology<br>
    Embodied AI • ML • Perception • Control • Deployed Systems
</p>

---

<div align="center">

  <a href="https://github.com/hedemil">
    <img
      src="https://streak-stats.demolab.com?user=hedemil&theme=tokyonight&hide_border=true"
      height="160"
      alt="GitHub streak"
    />
  </a>

</div>

---

## Currently

**[Cota Robotics](https://cotarobotics.com)** — Founding Robotics Engineer *(since June 2026)*  
Building retail robots that receive deliveries, move goods to the right aisle and stock shelves in grocery stores.  
*Physical AI, delivered as a turnkey service to Nordic retailers.*

**Swirl** (co-founder) — Multimodal wine label recognition  
Built **98% accuracy** visual search with **≤400ms** end-to-end latency  
*Fully deployed on AWS (SageMaker/ECR/App Runner autoscaling).*

---

## 🎓 Master's Thesis

**[MeanFlow Action Heads for VLA: One-Step Generative Policies for Latency-Efficient Robot Control](https://github.com/hedemil/flower_vla_pret)**  
*KTH, 2026 · In collaboration with Modulai*

The multi-step Rectified Flow action head in **FLOWER**, a compact VLA, replaced by a **single-step Improved MeanFlow (iMF)** head. Both variants pretrained from scratch on the same data, then fine-tuned and evaluated in closed-loop simulation on **LIBERO** and **CALVIN**.

- **One step, same performance:** iMF@1 matches the multi-step RF baseline on LIBERO and CALVIN
- **~2× faster inference:** 67 ms → 33 ms per action chunk (RTX 4090)
- **Holds up on long tasks:** compared with one-step RF, the advantage grows with chain length (+7.8 pp at 5 chained tasks on CALVIN-D)
- **Reacts faster in real time:** when latency shows up as stale observations, the faster head recovers +0.42 mean chain length over 4-step RF

Code: [pretraining](https://github.com/hedemil/flower_vla_pret) · [fine-tuning & eval](https://github.com/hedemil/flower_vla_calvin)

---

## Technical Focus

**Embodied AI**  
Vision-Language-Action models • Flow matching / MeanFlow • Imitation learning  
LIBERO • CALVIN • Large-scale robot-data pretraining  

**Perception & Robotics**  
Graph-SLAM with GTSAM + custom DBSCAN landmark detection (Victoria Park dataset)  
ROS2 • OpenCV • State estimation • Robust control  

**Reinforcement Learning**  
Double DQN for long-horizon policy optimization (World3 dynamics)  
PyTorch • JAX • wandb  

**Production ML**  
Multimodal embeddings (CLIP fine-tuning)  
Low-latency inference stacks • Recommendation system  
AWS SageMaker/ECR/App Runner  

---

## 🧰 Stack

| **Core** | **ML/DL** | **Vision/Robotics** | **Cloud/DevOps** | **Hardware** |
|----------|-----------|---------------------|------------------|--------------|
| Python<br>C++<br>MATLAB<br>SQL | PyTorch<br>JAX<br>TensorFlow<br>ONNX<br>scikit-learn<br>wandb | ROS2<br>OpenCV<br>GTSAM<br>YOLOv8<br>CLIP<br>SLAM | AWS (SageMaker/ECR/App Runner)<br>Docker<br>FastAPI<br>PostgreSQL<br>GitHub Actions | Arduino<br>PCB Design<br>Power Electronics<br>Sensors |

---

## 📂 Featured Repos

| Project | What I Built | Tech | Impact |
|---------|--------------|------|--------|
| **[GraphSLAM](https://github.com/hedemil/GraphSLAM)** | Full pipeline + natural landmark detection | GTSAM • DBSCAN • Python | Robust loop closure on Victoria Park |
| **[MeanFlow VLA](https://github.com/hedemil/flower_vla_pret)** | 1-step MeanFlow action heads for FLOWER VLA (M.Sc. thesis) | PyTorch • Flow matching • LIBERO/CALVIN | ~2× lower latency, same task success |
| **[World3-DQN](https://github.com/hedemil/World3-DQN)** | Double DQN for sustainability policies | PyTorch • RL | Long-horizon control in nonlinear dynamics |
| **[Swirl](https://www.swirlyourwines.com/)** | Real-time label → embedding → info pipeline | YOLOv8 CLIP AWS | 98% acc, 400ms latency |

**Master's Thesis:** [MeanFlow Action Heads for VLA](https://github.com/hedemil/flower_vla_pret)  
**Bachelor's Thesis:** [Double Deep Q-Learning on World3](https://urn.kb.se/resolve?urn=urn:nbn:se:kth:diva-357839)

---

## 📫 Get In Touch

<p align="center">
  <a href="mailto:emilhed1993@gmail.com">
    <img src="https://img.shields.io/badge/email-emilhed1993%40gmail.com-blue.svg?style=for-the-badge&logo=gmail&logoColor=white" height="24">
  </a>
  <a href="https://www.linkedin.com/in/emil-hed">
    <img src="https://img.shields.io/badge/LinkedIn-emil--hed-0077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" height="24">
  </a>
</p>

<p align="center">
  <i>Stockholm, Sweden</i>
</p>
