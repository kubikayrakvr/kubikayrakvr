<div align="center">

<img src="assets/header.svg" alt="Kubilay Kayra Kıvrak: autonomous driving, LLM research, real-time systems" width="100%"/>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kubilay-kayra-k%C4%B1vrak-7a711b327/)

</div>

<br/>

I'm a Computer Engineering student at Yıldız Technical University. I build the **planning and decision-making software for autonomous vehicles** at YTÜ AESK, and I research **how large language models are trained and how they represent concepts** with the YTÜ CE COSMOS group. What ties it together is low-latency, modular software that works outside the simulator.

<img src="assets/focus.svg" alt="Focus areas" width="100%"/>

## 🏆 Highlights

| | |
|---|---|
| 🥇 **TEKNOFEST Robotaxi (Passenger Autonomous Vehicle)** | 1st place in both the Original Vehicle and Ready Vehicle categories, in 2025 and 2026 |
| 🥇🥈 **Shell Eco-marathon, Autonomous Urban Concept** | 1st in 2025, 2nd in 2026 |
| 🏁 **RoboRacer (F1TENTH) simulation race** | 9th in 2025 |

## 🧩 How my work fits together

**Behavior planning for the autonomous vehicle**
```mermaid
flowchart LR
    A[LiDAR + camera<br/>perception] --> M{{Mediator}}
    B[Localization<br/>+ Lanelet2 map] --> M
    M --> H[Hierarchical state machine<br/>lane change · intersections · obstacles]
    H --> T[Trajectory]
    T --> C[Control]
```
A loosely coupled design: a Mediator keeps perception, mapping and control isolated from each other, and a hierarchical state machine makes driving-mode transitions deterministic. It's validated in CARLA and AWSIM and on the real vehicle. Early prototype: [Lanelet2_Routing](https://github.com/kubikayrakvr/Lanelet2_Routing).

**Training a Turkish math-reasoning model**
```mermaid
flowchart LR
    P[Continued<br/>pretraining] --> S[SFT] --> D[DPO] --> G[GRPO]
    G --> E[GSM8K-style<br/>evaluation]
```
Multi-stage post-training of `turkish-gpt2-medium` on SLURM GPU clusters. Code: [Cosmos-Proje](https://github.com/kubikayrakvr/Cosmos-Proje).

**Autonomous turret: low-latency perception to UI**
```mermaid
flowchart LR
    CAM[Camera] --> Y[YOLO tracker]
    Y -- "JSON tracks<br/>POSIX shared memory" --> Q[Qt control UI]
    Y -- "annotated frames" --> Q
```
Code: [Teknofest-Autonomous-Turret](https://github.com/kubikayrakvr/Teknofest-Autonomous-Turret).

## 🚀 Projects

| Project | What it is | Stack |
|---|---|---|
| [**Cosmos-Proje**](https://github.com/kubikayrakvr/Cosmos-Proje) | Team pipeline for post-training a Turkish math-reasoning model: SFT, DPO, GRPO | `Python` `PyTorch` `TRL` `SLURM` |
| [**Teknofest-Autonomous-Turret**](https://github.com/kubikayrakvr/Teknofest-Autonomous-Turret) | YOLO target tracking with shared-memory IPC to a Qt live view | `C++` `Python` `Qt` `YOLO` |
| [**Lanelet2_Routing**](https://github.com/kubikayrakvr/Lanelet2_Routing) | Early prototype of the OSM/Lanelet2 routing behind my behavior planner, visualized in RViz | `C++` `ROS` |
| [**Robot-Marketplace-and-Remote-Control-System**](https://github.com/kubikayrakvr/Robot-Marketplace-and-Remote-Control-System) | Web app for selling robot units and operating the purchased hardware in real time | `Python` |
| [**teknofest_keyboard**](https://github.com/kubikayrakvr/teknofest_keyboard) | Keyboard teleoperation for an autonomous vehicle over its ROS topics | `C++` `ROS` |
| [**ros2_template_node**](https://github.com/kubikayrakvr/ros2_template_node) | Starter template for new ROS 2 nodes | `C++` `ROS 2` |
| [**optimizer-comparison**](https://github.com/kubikayrakvr/optimizer-comparison) | Hand-written GD, steepest descent, SGD and Adam on Turkish Q&A embeddings | `Python` `PyTorch` |
| [**nav_hackathon**](https://github.com/kubikayrakvr/nav_hackathon) | Turkish address matching for a Kaggle × Trendyol competition | `Python` `Transformers` |
| [**omniclicker**](https://github.com/kubikayrakvr/omniclicker) | Windows auto clicker and macro recorder with image and pixel triggers | `Python` `OpenCV` |
| [**university-coursework**](https://github.com/kubikayrakvr/university-coursework) | Coursework in C, Java, Verilog, assembly and Python | `C` `Java` `Verilog` |

## 🔭 Currently
- Localization and control for **F1TENTH / RoboRacer** racing: MPC, LQR and Pure Pursuit alongside a SAC reinforcement-learning policy, built to carry over between simulators
- **LLM-generated closed-loop control policies** for a simulated Unitree G1 humanoid (MuJoCo), using a cross-task experience memory
- Interpretability research on open-source LLMs

<img src="assets/footer.svg" alt="" width="100%"/>

<div align="center">

*Always happy to talk autonomous driving, robotics or AI engineering.*

</div>
