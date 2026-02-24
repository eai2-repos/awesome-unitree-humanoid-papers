**English** | [中文](README_CN.md)

# Unitree Robotics Humanoid Robot Papers 2025-Present: Complete List

**Retrieval Date: February 22, 2026** | Only includes papers related to humanoid robots (G1/H1/H1-2/H2)

## Classification Guide

- **Class A**: Directly participated by Unitree / Joint release / Official projects
- **Class B**: Third-party papers using Unitree humanoid robots as the core real-world verification platform
- 🔥 = Featured release (Top-tier conference acceptance / Milestone breakthrough / High-impact open-source project)

---

## Class A: Unitree Official Participation/Release (8 papers)

| ID | Paper/Project | Date | Institution | Platform | Description |
|------|-------------|------|---------|------|------|
| A1 🔥 | [UnifoLM-WMA-0: A World-Model-Action Framework](https://github.com/unitreerobotics/unifolm-world-model-action) | 2025.09 | Unitree Robotics | G1 etc. | Unitree's first open-source world model-action architecture. Core component is a world model for understanding robot-environment physics interactions, providing simulation engine and policy enhancement capabilities supporting multiple robot embodiments. |
| A2 🔥 | [UnifoLM-VLA-0: Vision-Language-Action Large Model](https://github.com/unitreerobotics/unifolm-vla) | 2026.01 | Unitree Robotics | G1 | UnifoLM series VLA large model for general humanoid manipulation. Achieves cross-task generalization using full dynamics prediction data, single policy completes 12 complex manipulation tasks. |
| A3 | [BeamDojo: Learning Agile Humanoid Locomotion on Sparse Footholds](https://arxiv.org/abs/2502.10363) | 2025.02 | Shanghai AI Lab、SJTU、Zhejiang University、HKU | G1 | Unitree provides hardware. Two-stage RL framework for agile locomotion on sparse footholds (plum blossoms, balance beams). Zero-shot Sim2Real success rate 80%. |
| A4 | [HoST: Learning Humanoid Standing-up Control across Diverse Postures](https://arxiv.org/abs/2502.08378) | 2025.02 | Shanghai AI Lab、SJTU | G1 | Highly overlapping team with BeamDojo. Learning multi-posture standing-up control from scratch, directly deployed on G1 real robot with smooth stable standing in outdoor/lab environments. |
| A5 | [Humanoid Whole-Body Locomotion on Narrow Terrain via Dynamic Balanced RL](https://arxiv.org/abs/2502.17219) | 2025.02 | Shanghai AI Lab、SJTU | H1-2 | ZMP-driven reward whole-body actor-critic framework. Verified on full-sized H1-2 with narrow corridor walking and disturbance rejection capabilities. |
| A6 | [Clone: Closed-Loop Whole-Body Humanoid Teleoperation](https://arxiv.org/abs/2506.08931) | 2025.06 | Shanghai AI Lab | G1 | Acknowledges Unitree Robotics for hardware provision. Closed-loop whole-body teleoperation enabling G1 to achieve 15m+ continuous path tracking with diverse skills (waving, squatting, jumping). |
| A7 | [HOMIE: Humanoid Loco-Manipulation with Isomorphic Exoskeleton Cockpit](https://arxiv.org/abs/2502.13013) | 2025.02 | Shanghai AI Lab、CUHK | G1 | Low-cost teleoperation system with custom 7-DoF isomorphic exoskeleton arm for G1. Single-operator whole-body teleoperation achieving squatting/carrying/opening ovens/pushing humans. |
| A8 | [Learning a Unified Policy for Position and Force Control in Legged Loco-Manipulation](https://arxiv.org/abs/2505.20829) | 2025.05 | BIGAI、BIT、Unitree Joint Lab | G1 | First unified force-position control policy without force sensors. RL estimates external forces from historical state for compensation; force-aware imitation learning improves success rate by 39.5%. |

> **Note**: A3-A7 are Shanghai AI Lab and Unitree deep collaboration projects (shared core author groups), with Unitree deeply involved in hardware support and experiments. UnifoLM series currently released as technical reports + open-source code (GitHub, no arXiv papers).

---

## Class B: Third-party Papers Using Unitree Humanoid Robots as Core Verification Platform

### I. Locomotion (24 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B1 | [HumanUP: Learning Getting-Up Policies for Real-World Humanoid Robots](https://arxiv.org/abs/2502.12152) | 2025.02 | UTS、ANU、UCSD | G1 | Two-stage training enabling G1 to get up from supine/prone postures on diverse terrains (grass slopes, brick pavement), surpassing factory default controller. |
| B2 | [HugWBC: Humanoid's Unified and General Whole-Body Control](https://arxiv.org/abs/2502.03206) | 2025.02 | Tsinghua University、SQAI | H1 | Unified general whole-body controller supporting multiple gaits (walking/standing/running/jumping) with fine-grained action space, deployed on H1 real robot. |
| B3 🔥 | [ALMI: Adversarial Locomotion and Motion Imitation](https://openreview.net/forum?id=hVoIz6xD9Q) **(NeurIPS 2025)** | 2025 | SJTU | H1-2 | Upper-lower body adversarial policy learning framework enabling robust locomotion and precise upper-body action tracking on full-sized H1-2, releases large-scale dataset. |
| B4 🔥 | [Learning Sim-to-Real Humanoid Locomotion in 15 Minutes](https://arxiv.org/abs/2512.01996) | 2025.12 | UT Austin | G1 | FastSAC/FastTD3 achieving 15-minute training on single RTX 4090, verified on G1 for whole-body locomotion and action tracking. Training efficiency milestone. |
| B5 | [E-SDS: Environment-aware RL for Humanoid Locomotion](https://arxiv.org/abs/2512.16446) | 2025.12 | Cornell | G1 | VLM-based terrain awareness for automatic reward function generation. G1 tested on four complex terrains, stair descent success rate far exceeds baseline, speed error reduced 50%+. |
| B6 🔥 | [HuB: Learning Extreme Humanoid Balance](https://arxiv.org/abs/2505.07294) | 2025.05 | UIUC、UC Berkeley | G1 | Extreme balance learning (swallow balance, Bruce Lee kicks), G1 resists strong soccer ball impacts, all baseline methods fail. |
| B7 | [A Hierarchical Framework for Humanoid Locomotion with Supernumerary Limbs](https://arxiv.org/abs/2512.00077) | 2025.12 | Northeastern University | H1 | Supplementary limbs enhance humanoid stability; simulation verification shows CoM deviation reduced by 47%. |
| B8 🔥 | [HUSKY: Humanoid Skateboarding via Physics-Aware Whole-Body Control](https://arxiv.org/abs/2602.03205) | 2026.02 | Tsinghua University | G1 | First humanoid skateboarding system with physics-aware whole-body control and adversarial motion priors, real robot dynamic skating demonstration. |
| B9 | [RobotDancing: Residual-Action RL for Robust Long-Horizon Motion Tracking](https://arxiv.org/abs/2509.20717) | 2025.09 | SJTU | G1/H1/H1-2 | Residual-action RL framework corrects dynamics bias, enabling G1 to track multi-minute energetic dances (jumps/spins/backflips), zero-shot transfer to H1/H1-2. |
| B10 🔥 | [PHP: Perceptive Humanoid Parkour — Chaining Dynamic Human Skills via Motion Matching](https://arxiv.org/abs/2602.15827) | 2026.02 | Amazon FAR、UC Berkeley、Stanford、CMU | G1 | Motion matching + DAgger + RL distillation enables G1 to climb 1.25m wall (96% body height), cat parkour over obstacles, 60-second continuous obstacle course, zero-shot Sim2Real. Current SOTA in humanoid parkour. |
| B11 | [Humanoid Goalkeeper: Learning from Position Conditioned Task-Motion Constraints](https://arxiv.org/abs/2510.18002) | 2025.10 | Shanghai AI Lab | G1 | Adversarial motion priors + end-to-end RL enabling G1 autonomous goalkeeper with human-like blocking saves. |
| B12 | [AdaMimic: Towards Adaptable Humanoid Control via Adaptive Motion Tracking](https://arxiv.org/abs/2510.14454) | 2025.10 | Shanghai AI Lab | G1 | Single reference motion → sparse keyframe extraction + phase/tracking adapters enabling G1 multi-task multi-condition adaptation (jumping/racket motion/backflips). |
| B13 | [Safe Execution of RL Policies via Second-Order QP Constraint Enforcement](https://hal.science/hal-05362571v1/document) | 2025 | ETH Zurich | H1 | Second-order QP safety filter significantly reduces constraint violations during H1 motion tasks while preserving policy performance. |
| B14 | [SoFTA (Hold My Beer): Learning Gentle Humanoid Locomotion and End-Effector Stabilization Control](https://arxiv.org/abs/2505.24198) | 2025.05 | CMU | G1 | Dual-rate agent (50Hz legs + 100Hz upper body) reducing hand acceleration by 50-80% during water carrying/video recording. |
| B15 🔥 | [KungfuBot: Physics-Based Humanoid Whole-Body Control for Learning Highly-Dynamic Skills](https://arxiv.org/abs/2506.12851) **(NeurIPS 2025)** | 2025.06 | Tsinghua University etc. | G1 | Adaptive motion tracking + two-level optimization curriculum enabling G1 to demonstrate highly-dynamic skills (kung fu/dancing). |
| B16 | [KungfuBot2 (VMS): Learning Versatile Motion Skills for Humanoid Whole-Body Control](https://arxiv.org/abs/2509.16638) | 2025.09 | Tsinghua University etc. | G1 | KungfuBot sequel with orthogonal MoE (OMoE) architecture unifying multiple behaviors (walking/running/kicking/kung fu/dancing) in single policy control. |
| B17 | [RuN: Residual Policy for Natural Humanoid Locomotion](https://arxiv.org/abs/2509.20696) | 2025.09 | — | G1 | Conditional motion generator + residual RL policy enabling natural gait and smooth walk-run transitions (0–2.5 m/s). |
| B18 | [Keep on Going: Learning Robust Humanoid Motion Skills via Selective Adversarial Training (SA2RT)](https://arxiv.org/abs/2507.08303) | 2025.07 | — | G1 | Selective adversarial training framework increasing terrain pass rate by 40% and reducing motion tracking error by 32%. |
| B19 | [Deep Whole-body Parkour](https://arxiv.org/abs/2601.07701) | 2026.01 | — | G1 | Real environment scans + human demonstrations alignment → motion-terrain paired data enabling large-scale RL training for agile parkour. |
| B20 | [Hiking in the Wild: A Scalable Perceptive Parkour Framework for Humanoids](https://arxiv.org/abs/2601.07718) | 2026.01 | — | G1 | End-to-end RL + MoE architecture enabling G1 outdoor hiking (stairs/platforms/grass slopes/crevasses) with walk-run dual-gait switching. |
| B21 | [Gait-Conditioned RL with Multi-Phase Curriculum for Humanoid Locomotion](https://arxiv.org/abs/2505.20619) | 2025.05 | UCL etc. | G1 | Gait-conditioned RL + multi-stage curriculum unifying standing/walking/running transitions, zero-shot deployment on G1 without fine-tuning. |
| B22 | [HiFAR: Multi-Stage Curriculum Learning for High-Dynamics Humanoid Fall Recovery](https://arxiv.org/abs/2502.20061) | 2025.02 | — | G1 | Multi-stage curriculum learning with progressively increasing complexity enabling high success rate fall recovery on G1 real robot. |
| B23 | [Traversing the Narrow Path: A Two-Stage RL Framework for Humanoid Beam Walking](https://arxiv.org/abs/2508.20661) | 2025.08 | USTC etc. | G1 | Physics template + RL residual correction two-stage framework achieving 20/20 success rate on 0.2m×3m balance beam. |
| B24 | [VisualMimic: Visual Humanoid Loco-Manipulation via Motion Tracking and Generation](https://arxiv.org/abs/2509.20322) | 2025.09 | Stanford | G1 | Vision-based + hierarchical whole-body control unified framework enabling zero-shot Sim2Real completion of mobile manipulation (box lifting/pushing/ball rolling/kicking). |

### II. Manipulation & Teleoperation (17 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B25 🔥 | [FALCON: Learning Force-Adaptive Humanoid Loco-Manipulation](https://arxiv.org/abs/2505.06776) | 2025.05 | CMU | G1 | Dual-agent RL + 3D force curriculum enabling G1 to adapt forces (0-100N) for carrying/pulling/door opening. Force adaptation milestone. |
| B26 🔥 | [VIRAL: Visual Sim-to-Real for Humanoid Loco-Manipulation](https://arxiv.org/abs/2511.15200) | 2025.11 | UC Berkeley | G1 | Pure vision Sim2Real achieving zero-shot G1 deployment with continuous 54-loop manipulation without fine-tuning. Pure vision manipulation breakthrough. |
| B27 | [PILOT: Perceptive Integrated Low-level Controller for Loco-Manipulation](https://arxiv.org/abs/2601.17440) | 2026.01 | SJTU | G1 | Unified RL framework integrating terrain awareness + whole-body manipulation with MoE policy architecture, verified on G1. |
| B28 🔥 | [TWIST: Teleoperated Whole-Body Imitation System](https://arxiv.org/abs/2505.02833) | 2025.05 | Stanford | G1 | Single-network whole-body teleoperation controller with online MoCap streaming redirection enabling diverse skills (walking/squatting/punching/waltzing). High-impact teleoperation system. |
| B29 | [Learning Adaptive Neural Teleoperation for Humanoid Robots](https://arxiv.org/abs/2511.12390) | 2025.11 | Tsinghua University | G1 | RL replaces traditional IK+PD teleoperation reducing tracking error by 34% and improving motion smoothness by 45% at 50Hz real-time. |
| B30 | [Hierarchical Vision-Language Planning for Multi-Step Humanoid Manipulation](https://arxiv.org/abs/2506.22827) | 2025.06 | SJTU | G1 | VLM hierarchical planning + monitoring achieving 72.5% success rate on 29-DoF G1 multi-step pick-and-place (40 trials). |
| B31 | [HumanoidVLM: Vision-Language-Guided Impedance Control](https://arxiv.org/abs/2601.14874) | 2026.01 | Tongji University | G1 | VLM + RAG-guided impedance control with 93% retrieval accuracy across 14 scenarios for compliant manipulation. |
| B32 | [Modality-Augmented Fine-Tuning for Cross-Embodiment Manipulation](https://arxiv.org/abs/2512.01358) | 2025.12 | Tsinghua University | G1 | Multi-modal dataset construction for G1 (cuRobo + force feedback) improving fine-tuned policy success from 0% to 94%. |
| B33 🔥 | [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://arxiv.org/abs/2502.01143) **(RSS 2025)** | 2025.02 | CMU | G1 | Closed-loop simulation → real → simulation using delta action models correcting sim-to-real gaps, verified on agile soccer goals. |
| B34 | [JAEGER: Dual-Level Humanoid Whole-Body Controller](https://arxiv.org/abs/2505.06584) | 2025.05 | PKU、SQAI | H1/H1-2 | Dual-level controller (coarse velocity tracking + fine joint angle tracking) verified on both H1 and H1-2 platforms. |
| B35 | [COLA: Learning Human-Humanoid Coordination for Collaborative Object Carrying](https://arxiv.org/abs/2510.14293) | 2025.10 | Tsinghua University | G1 | Pure proprioceptive residual RL implicitly learning human intent and object dynamics for G1 human-robot collaborative carrying across terrains. |
| B36 | [ResMimic: From General Motion Tracking to Humanoid Whole-body Loco-Manipulation via Residual Learning](https://arxiv.org/abs/2510.05070) | 2025.10 | Amazon FAR | G1 | Two-stage residual learning: general motion tracking → residual object interaction refinement enabling G1 to carry 4.5kg objects/sit on chairs. |
| B37 🔥 | [HumanoidExo: Scalable Whole-Body Humanoid Manipulation via Wearable Exoskeleton](https://arxiv.org/abs/2510.03022) | 2025.10 | NUDT、Midea | G1 | Lightweight exoskeleton for human motion capture → VLA policy training achieving 80% G1 success from 5 teleoperation + 195 exoskeleton demonstrations. Novel low-cost data collection paradigm. |
| B38 | [GentleHumanoid: Learning Upper-body Compliance for Contact-rich Interaction](https://arxiv.org/abs/2511.04679) | 2025.11 | — | G1 | Impedance control integrated in whole-body motion tracking strategy enabling G1 upper-body compliance for hugging/assisted getting up with significantly reduced peak contact forces. |
| B39 🔥 | [EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data](https://arxiv.org/abs/2602.16710) | 2026.02 | — | G1 | 20,854 hours egocentric human video pretraining for VLA discovering log-linear data scaling laws, improving G1 dexterous manipulation by 54%. Data scaling laws milestone. |
| B40 | [EgoHumanoid: Unlocking In-the-Wild Loco-Manipulation with Robot-Free Egocentric Demonstration](https://arxiv.org/abs/2602.10106) | 2026.02 | — | G1 | Robot-free egocentric human data co-training for human-to-humanoid mobile manipulation transfer, improving G1 four indoor/outdoor tasks by 20%~51%. |
| B41 | [DreamControl: Human-Inspired Whole-Body Humanoid Control for Scene Interaction via Guided Diffusion](https://arxiv.org/abs/2509.14353) | 2025.09 | — | G1 | Diffusion + RL whole-body control using only human data (no teleoperation) for G1 to perform 11 interaction tasks (drawer opening/dual-arm grasping/elevator button). |

### III. Foundation Models & Skill Learning (16 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B42 🔥 | [HumanX: Agile Humanoid Interaction Skills from Human Videos](https://arxiv.org/abs/2602.02473) | 2026.02 | HKUST、Shanghai AI Lab | G1 | Human videos → zero-shot 10 interactive skills (shooting/passing), G1 generalization success 8x baseline. Video-to-skill transfer breakthrough. |
| B43 | [ZEST: Zero-shot Embodied Skill Transfer](https://arxiv.org/abs/2602.00401) | 2026.02 | UC Berkeley | G1 | Zero-shot cross-platform skill transfer (mocap/video/animation → robot) enabling G1 dynamic behaviors (dancing/box climbing). |
| B44 | [EAGLE: Embodiment-Aware Generalist Specialist Distillation](https://arxiv.org/abs/2602.02960) | 2026.02 | UC Berkeley、CMU | H1+G1 | Iterative generalist-specialist distillation without per-platform reward tuning, verified on H1 and G1 with high-precision tracking. |
| B45 🔥 | [Humanoid-LLA: Large Language Action Model](https://arxiv.org/abs/2511.22963) | 2025.11 | Tsinghua University | G1 | Free-form language instructions → physically feasible whole-body actions with unified motion vocabulary, real robot verification. Novel language-action direct connection paradigm. |
| B46 | [FRoM-W1: General Humanoid Whole-Body Control with Language](https://arxiv.org/abs/2601.12799) | 2026.01 | CASIA | H1+G1 | Open-source language-driven whole-body control (H-GPT+H-ACT) with Sim2Real verification on both H1 and G1. |
| B47 | [BFM-Zero: Promptable Behavioral Foundation Model](https://arxiv.org/abs/2511.04131) | 2025.11 | UC Berkeley | G1 | Unsupervised RL behavioral foundation model using forward-backward models for latent space, zero-shot multi-task execution. |
| B48 | [AMS: Agility Meets Stability](https://arxiv.org/abs/2511.17373) | 2025.11 | UC San Diego | G1 | Unified training on heterogeneous data (mocap agility + synthetic balance) enabling G1 simultaneous dancing/running/deep squats. |
| B49 | [AHC: Adaptive Humanoid Control via Multi-Behavior Distillation](https://arxiv.org/abs/2511.06371) | 2025.11 | Tsinghua University | G1 | Multi-behavior distillation + RL fine-tuning for single controller adapting multiple skills + irregular terrains on G1. |
| B50 | [GenMimic: From Generated Videos to Physically Plausible Robot Trajectories](https://arxiv.org/abs/2512.05094) | 2025.12 | SJTU | G1 | Generated video zero-shot imitation with symmetric regularization RL enabling G1 direct execution without fine-tuning. |
| B51 | [RoboGhost: From Language to Locomotion — Retargeting-free Humanoid Control via Motion Latent Guidance](https://arxiv.org/abs/2510.14952) | 2025.10 | Tsinghua University | G1 | No motion retargeting needed. Language-generated motion latents directly guide diffusion policy for action generation using hybrid causal Transformer-diffusion architecture for real-time language-guided locomotion. |
| B52 🔥 | [MimicKit: A Reinforcement Learning Framework for Motion Imitation and Control](https://arxiv.org/abs/2510.13794) | 2025.10 | SFU (Xue Bin Peng) | G1/Go2 | Open-source RL motion imitation framework integrating DeepMimic/AMP/ASE/ADD supporting multiple simulator backends (IsaacGym/IsaacLab). Community standard tool. |
| B53 🔥 | [Being-0: A Humanoid Robotic Agent with Vision-Language Models and Modular Skills](https://arxiv.org/abs/2503.12533) | 2025.03 | PKU、BAAI | G1 | Hierarchical VLM agent framework (foundation model + connector VLM + modular skill library) verified on large-scale indoor long-horizon tasks. First end-to-end humanoid VLM agent. |
| B54 🔥 | [Being-H0.5: Scaling Human-Centric Robot Learning for Cross-Embodiment Generalization](https://arxiv.org/abs/2601.12993) | 2026.01 | PKU、BAAI | G1+multiple platforms | UniHand-2.0 (35,000+ hours/30 embodiments) + MoF architecture achieving LIBERO 98.9% with cross-embodiment generalization. Current largest scale cross-embodiment VLA. |
| B55 | [UniTracker: Learning Universal Whole-Body Motion Tracker for Humanoid Robots](https://arxiv.org/abs/2507.07356) | 2025.07 | — | G1 | CVAE universal student policy + fast adaptation module three-stage training for single network tracking 8,100+ motion sequences with real robot verification. |
| B56 | [From Experts to a Generalist (BumbleBee): Toward General Whole-Body Control](https://arxiv.org/abs/2506.12779) | 2025.06 | CMU etc. | G1 | Autoencoder clustering → expert policies → unified generalist controller with iterative delta action model refinement for Sim2Real. |
| B57 | [Generative Predictive Control (GPC): Flow Matching Policies for Dynamic Tasks](https://arxiv.org/abs/2502.13406) | 2025.02 | — | G1 | Flow matching policies for highly dynamic/difficult demonstration tasks including G1 getting-up as core verification. |

### IV. Perception & Navigation (3 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B58 | [FocusNav: Spatial Selective Attention for Humanoid Navigation](https://arxiv.org/abs/2601.12790) | 2026.01 | PKU | G1 | Waypoint-guided spatial cross-attention + stability-aware selection gate for dynamic/complex environment obstacle avoidance. |
| B59 | [ReL-NWM: Efficient Image-Goal Navigation with Latent World Model](https://arxiv.org/abs/2511.11011) | 2025.11 | SJTU | G1 | DINOv3 latent space navigation world model avoiding pixel-level reconstruction for efficient robust navigation. |
| B60 | [Vision-Language Models on the Edge for Real-Time Robotic Perception](https://arxiv.org/abs/2601.14921) | 2026.01 | King's College London | G1 | G1 as edge VLM inference test platform with WebRTC + Open RAN/MEC showing significantly lower edge latency than cloud. |

### V. Safety & Robustness (6 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B61 🔥 | [SafeFall: Learning Protective Control for Humanoid Robots](https://arxiv.org/abs/2511.18509) | 2025.11 | SJTU | G1 | GRU fall prediction + injury-aware RL policy reducing peak contact force by 68.3% and joint torque by 78.4%. Representative safety protection work. |
| B62 | [Unified Humanoid Fall-Safety Policy from a Few Demonstrations](https://arxiv.org/abs/2511.07407) | 2025.11 | PKU | G1 | Unified prevention + buffering + recovery policy with diffusion memory module + RL verified on G1 under various disturbances. |
| B63 | [SPARK: Safe Protective and Assistive Robot Kit](https://arxiv.org/abs/2502.03132) | 2025.02 | CMU | G1 | Humanoid safety benchmark toolkit with modular safety control algorithm framework and G1 real robot case studies. |
| B64 | [Dexterous Safe Control via Projected Safe Set Algorithm (p-SSA)](https://arxiv.org/abs/2502.02858) | 2025.02 | UC Berkeley | G1 | Multi-constraint safe control (p-SSA) enabling zero-parameter tuning cross-task generalization for G1 collision avoidance in cluttered environments. |
| B65 | [RAPT: Model-Predictive OOD Detection for Sim-to-Real Humanoids](https://arxiv.org/abs/2602.01515) | 2026.02 | CMU | G1 | Lightweight 50Hz real-time anomaly detection + LLM semantic failure root cause analysis verified on G1 four tasks. |
| B66 | [Humanoid Localization and Fault Tolerant Control via Nested CBF](https://openscholarship.wustl.edu/eseundergraduate_research/51/) | 2025 | Washington University | G1 | Drift-free EKF + nested control barrier functions for G1 safety under sensor failures. |

### VI. Motion Retargeting & Gesture (5 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B67 🔥 | [GMR: General Motion Retargeting](https://arxiv.org/abs/2510.02252) **(ICRA 2026)** | 2025.10 | Stanford | G1/H1-2 | General motion retargeting with CPU real-time support across multiple platforms including G1/H1-2. |
| B68 🔥 | [OmniRetarget: Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation](https://arxiv.org/abs/2509.26633) | 2025.09 | Amazon FAR、Stanford、CMU、UC Berkeley | G1/H1 | Interaction mesh-preserving motion retargeting engine maintaining human-object-terrain spatial relationships generating 8+ hours high-quality trajectories enabling zero-shot 30-second long-horizon G1 parkour+carrying. Data generation infrastructure foundation. |
| B69 | [World-Coordinate Human Motion Retargeting via SAM 3D Body](https://arxiv.org/abs/2512.21573) | 2025.12 | USTC | G1 | Monocular video → world-coordinate human motion → G1 retargeting with lightweight two-stage IK pipeline. |
| B70 | [Semantic Co-Speech Gesture Synthesis for Humanoid Robots](https://arxiv.org/abs/2512.17183) | 2025.12 | HIT | G1 | Semantic co-speech gesture synthesis (LLM + Motion-GPT + MotionTracker) for real-time synchronized gesture execution. |
| B71 | [Implicit Kinodynamic Motion Retargeting (IKMR)](https://arxiv.org/abs/2509.15443) | 2025.09 | — | G1 | Implicit motion kinodynamic retargeting considering both kinematics and dynamics constraints enabling real-time large-scale human motion transfer. |

### VII. Skill Space & Multi-Platform (1 paper)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B72 | [Unleashing Humanoid Reaching Potential via Real-world-Ready Skill Space (R²S²)](https://arxiv.org/abs/2505.10918) | 2025.05 | — | G1/H1 | Unified representation of heterogeneous skill sets enabling G1 (29-DoF) + H1 (1.8m) multi-platform goal reaching and whole-body teleoperation. |

### VIII. Security Audit (2 papers)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B73 | [Cybersecurity AI: Humanoid Robots as Attack Vectors](https://arxiv.org/abs/2509.14139) | 2025.09 | Alias Robotics | G1 | Security assessment of G1 systems identifying continuous telemetry exfiltration, BLE command injection, FMX encryption vulnerabilities. |
| B74 | [The Cybersecurity of a Humanoid Robot (Technical Report)](https://arxiv.org/abs/2509.14096) | 2025.09 | Alias Robotics | G1 | Sister paper to B73 with more detailed G1 security technical evaluation. |

### IX. Dataset & Benchmark (1 paper)

| ID | Paper | Date | Institution | Platform | Description |
|------|---------|------|---------|------|------|
| B75 🔥 | [Humanoid Everyday: A Comprehensive Robotic Dataset for Open-World Humanoid Manipulation](https://arxiv.org/abs/2510.08807) | 2025.10 | USC | G1+H1 | Large-scale humanoid manipulation dataset: 260 tasks, 7 categories collected on G1 (Dex3-1 dexterous hand) + H1 (INSPIRE hand), 30Hz multi-modal (RGB/depth/LiDAR/tactile/IMU), includes cloud evaluation platform. Current largest humanoid manipulation dataset. |

---

## Statistics Overview

| Dimension | Data |
|------|------|
| Class A (Official participation) | 8 papers |
| Class B (Third-party verification) | 75 papers |
| **Total** | **83 papers** |
| 🔥 Featured releases | 20 papers |

### 🔥 Featured Releases Overview

| Category | Paper | Highlights |
|------|------|------|
| **Top-Tier Conference** | ALMI (B3)、KungfuBot (B15) | NeurIPS 2025 |
| **Top-Tier Conference** | ASAP (B33) | RSS 2025 |
| **Top-Tier Conference** | GMR (B67) | ICRA 2026 |
| **Official Milestone** | UnifoLM-WMA-0 (A1)、UnifoLM-VLA-0 (A2) | Unitree's first world model + VLA |
| **Locomotion Breakthrough** | PHP (B10)、HuB (B6)、HUSKY (B8) | Parkour/wall climbing/extreme balance/first skateboarding |
| **Efficiency Breakthrough** | 15-Min Locomotion (B4) | Training efficiency milestone |
| **Manipulation Breakthrough** | VIRAL (B26)、FALCON (B25)、EgoScale (B39) | Pure vision zero-shot/force adaptation/data scaling laws |
| **Paradigm Innovation** | TWIST (B28)、HumanoidExo (B37) | Whole-body teleoperation/low-cost exoskeleton data collection |
| **Foundation Models** | Being-0 (B53)、Being-H0.5 (B54)、Humanoid-LLA (B45) | End-to-end VLM agent/largest cross-embodiment VLA/language-action |
| **Open-Source Tools** | MimicKit (B52) | Community standard motion imitation framework |
| **Safety** | SafeFall (B61) | 68% contact force reduction safety protection representative |
| **Data Infrastructure** | OmniRetarget (B68)、Humanoid Everyday (B75) | 8h+ interaction retargeting/260-task largest dataset |

### Platform Statistics

| Platform | Paper Count | Note |
|------|---------|------|
| G1 | ~72 papers | Absolute mainstream, established as global humanoid research standard platform |
| H1/H1-2 | ~14 papers | Full-sized humanoids, primarily locomotion/whole-body control |
| Multi-platform | ~10 papers | G1 + H1 simultaneous verification |

### Research Direction Statistics

| Direction | Count | Representative Work |
|------|------|-----------|
| Locomotion | 24 papers | BeamDojo、HuB、HUSKY(skateboarding)、PHP(parkour)、RobotDancing(dancing)、Goalkeeper(goalkeeping)、KungfuBot(kung fu)、Deep Whole-body Parkour、Hiking in the Wild(outdoor hiking)、VisualMimic |
| Manipulation/Teleoperation | 17 papers | FALCON、VIRAL、TWIST、HOMIE、COLA(collaborative carrying)、ResMimic、HumanoidExo(exoskeleton)、GentleHumanoid(compliant interaction)、EgoScale、EgoHumanoid、DreamControl |
| Foundation Models/Skill Learning | 16 papers | UnifoLM series、HumanX、Humanoid-LLA、RoboGhost(language guidance)、MimicKit(open-source framework)、Being-0(VLM agent)、Being-H0.5(cross-embodiment VLA)、UniTracker、BumbleBee |
| Safety/Robustness | 6 papers | SafeFall、SPARK、RAPT |
| Motion Retargeting/Gesture | 5 papers | GMR、OmniRetarget(interaction-preserving retargeting)、Co-Speech Gesture、IKMR(implicit kinodynamic retargeting) |
| Perception/Navigation | 3 papers | FocusNav、ReL-NWM |
| Security Audit | 2 papers | Cybersecurity AI + Technical Report |
| Dataset/Benchmark | 1 paper | Humanoid Everyday(260-task large-scale dataset) |
| Skill Space | 1 paper | R²S²(unified skill representation) |

### Core Institutions Statistics (Top 10)

| Institution | Paper Count | Note |
|------|---------|------|
| Shanghai AI Lab | ~10 papers | Largest contributor in Class A + B with deep Unitree collaboration |
| Tsinghua University | ~9 papers | Whole-body control/teleoperation/skill learning/KungfuBot series |
| CMU | ~8 papers | Safety/manipulation/locomotion/BumbleBee/ASAP |
| UC Berkeley | ~6 papers | Foundation models/safety/manipulation/EgoHumanoid |
| SJTU | ~6 papers | Locomotion control/manipulation/perception |
| Stanford | ~5 papers | Teleoperation/motion retargeting/VisualMimic |
| PKU/BAAI | ~5 papers | Navigation/safety/Being series VLM agents |
| Amazon FAR | ~3 papers | Parkour/residual manipulation/retargeting |
| Unitree Robotics | 2 papers | UnifoLM series official release |
| HKUST | ~2 papers | Video imitation learning |

---

> **Note**: This list is based on public channels (arXiv, top-tier conferences, GitHub). Coverage may not be exhaustive. Institution affiliations based on first/corresponding author declaration; joint research lists only core institutions. Continuous updates recommended via [awesome-unitree-robots](https://github.com/shaoxiang/awesome-unitree-robots) and [awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning). Contributions welcome via Issues or PRs.
