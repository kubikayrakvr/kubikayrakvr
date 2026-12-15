# Hi, I'm Kayra 👋

I'm a third-year Computer Engineering student at Yıldız Technical University in İstanbul.

Most of my time goes into two things. With the student team **YTÜ AESK**, I work on autonomous driving software: planning, localization and control, from simulation to real vehicles. And with the **COSMOS research group** at YTÜ, I work on training language models and on figuring out what's going on inside them.

I'm most interested in work that carries over from simulation to a real vehicle on a real track.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## Highlights

- **TEKNOFEST Robotaxi:** 1st place in both the Original Vehicle and Ready Vehicle categories, in 2025 and 2026. A team effort, where I worked on the planning software.
- **Shell Eco-marathon, autonomous urban concept:** 1st in 2025 and 2nd in 2026.
- **RoboRacer (F1TENTH) simulation race:** 9th in 2025.

## What I've been building

**A behavior planner for our self-driving car.** It takes what the car sees (LiDAR and cameras) and what it knows about the road (Lanelet2 maps) and decides how to drive. I split it into a few independent pieces so we could swap sensors and algorithms without rewriting everything. I tested it in CARLA and AWSIM before it went on the real car. The first rough version is in [Lanelet2_Routing](https://github.com/kubikayrakvr/Lanelet2_Routing).

**A Turkish math model.** A team project where we took a small Turkish GPT-2 and taught it to reason through math problems step by step, using SFT, then DPO, then GRPO. We ran the training on a GPU cluster. Everything is in [Cosmos-Proje](https://github.com/kubikayrakvr/Cosmos-Proje).

**An autonomous turret.** I led the software for a turret that spots and tracks balloons. A YOLO model finds them, and a Qt app shows what the camera sees. The two talk through shared memory so nothing is copied around, which keeps it fast. See [Teknofest-Autonomous-Turret](https://github.com/kubikayrakvr/Teknofest-Autonomous-Turret).

## Other repos

| Repo | What it is |
|---|---|
| [Understood](https://github.com/kubikayrakvr/Understood) | Turns the code I write with AI agents into short lessons on my phone, so I can learn the ideas behind it and more in my daily life |
| [Robot-Marketplace-and-Remote-Control-System](https://github.com/kubikayrakvr/Robot-Marketplace-and-Remote-Control-System) | A web app for buying a robot and then driving it remotely |
| [teknofest_keyboard](https://github.com/kubikayrakvr/teknofest_keyboard) | Drive our test vehicle from the keyboard |
| [ros2_template_node](https://github.com/kubikayrakvr/ros2_template_node) | A starter skeleton for new ROS 2 nodes |
| [Optimizer_Comparison](https://github.com/kubikayrakvr/Optimizer_Comparison) | Gradient descent, steepest descent, SGD and Adam written by hand and compared on Turkish Q&A embeddings |
| [nav_hackathon](https://github.com/kubikayrakvr/nav_hackathon) | My entry for an address-matching competition (Kaggle × Trendyol), with its iterations |
| [OmniClicker](https://github.com/kubikayrakvr/OmniClicker) | An auto clicker and macro recorder for Windows |
| [University_Coursework](https://github.com/kubikayrakvr/University_Coursework) | Homework from C, Java, Verilog, assembly and signals classes |

## What I'm working on now

- Getting a car to race well in **F1TENTH / RoboRacer**: classic controllers (MPC, LQR, Pure Pursuit) against a learned policy, built so it works across different simulators.
- Seeing whether a language model can write and fix its own control code for a simulated **Unitree G1 humanoid**.
- Interpretability research: what open-source language models actually know, and how we can tell.

## Say hi

I'm always happy to talk about autonomous driving, robotics or language models. You can find me on [LinkedIn](https://www.linkedin.com/in/kubilay-kayra-k%C4%B1vrak-7a711b327/).
