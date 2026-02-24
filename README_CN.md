[English](README.md) | **中文**

# 宇树科技 (Unitree Robotics) 2025年至今人形机器人论文完整清单

**检索日期：2026年2月22日** | 仅收录人形机器人（G1/H1/H1-2/H2）相关论文

## 分类说明

- **A类**：宇树科技直接参与 / 联合发布 / 官方项目
- **B类**：以宇树人形机器人作为核心实机验证平台的第三方论文
- 🔥 = 重点发布（顶会接收 / 里程碑式突破 / 高影响力开源项目）

---

## A类：宇树科技官方参与/发布（8篇）

| 编号 | 论文/项目名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|-------------|------|---------|------|------|
| A1 🔥 | [UnifoLM-WMA-0: A World-Model-Action Framework](https://github.com/unitreerobotics/unifolm-world-model-action) | 2025.09 | 宇树科技 | G1等 | 宇树首个开源世界模型-动作架构，核心为理解机器人-环境物理交互的世界模型，提供仿真引擎与策略增强两大功能，支持多种机器人本体。 |
| A2 🔥 | [UnifoLM-VLA-0: Vision-Language-Action 大模型](https://github.com/unitreerobotics/unifolm-vla) | 2026.01 | 宇树科技 | G1 | UnifoLM系列VLA大模型，面向通用人形操作，利用全动力学预测数据实现跨任务泛化，单策略完成12类复杂操作任务。 |
| A3 | [BeamDojo: Learning Agile Humanoid Locomotion on Sparse Footholds](https://arxiv.org/abs/2502.10363) | 2025.02 | 上海AI Lab、上海交大、浙大、港大 | G1 | 宇树提供硬件。两阶段RL框架，梅花桩/平衡木等稀疏落脚点地形敏捷运动，零样本Sim2Real成功率80%。 |
| A4 | [HoST: Learning Humanoid Standing-up Control across Diverse Postures](https://arxiv.org/abs/2502.08378) | 2025.02 | 上海AI Lab、上海交大 | G1 | 与BeamDojo团队高度重叠。从零学习多姿态站立控制，直接部署G1实机，户外/实验室平滑稳定站立。 |
| A5 | [Humanoid Whole-Body Locomotion on Narrow Terrain via Dynamic Balanced RL](https://arxiv.org/abs/2502.17219) | 2025.02 | 上海AI Lab、上海交大 | H1-2 | ZMP驱动奖励全身actor-critic框架，全尺寸H1-2窄道行走与抗干扰能力验证。 |
| A6 | [Clone: Closed-Loop Whole-Body Humanoid Teleoperation](https://arxiv.org/abs/2506.08931) | 2025.06 | 上海AI Lab | G1 | 致谢Unitree Robotics提供硬件。闭环全身遥操作，G1实现15m+连续路径追踪，挥手/蹲下/跳跃等多技能。 |
| A7 | [HOMIE: Humanoid Loco-Manipulation with Isomorphic Exoskeleton Cockpit](https://arxiv.org/abs/2502.13013) | 2025.02 | 上海AI Lab、CUHK | G1 | 专为G1定制7-DoF等距外骨骼臂的低成本遥操作系统，单人全身遥操作（蹲取/搬运/开烤箱/推人等）。 |
| A8 | [Learning a Unified Policy for Position and Force Control in Legged Loco-Manipulation](https://arxiv.org/abs/2505.20829) | 2025.05 | BIGAI、北邮、宇树联合实验室 | G1 | 首个无需力传感器的统一力位控制策略，RL从历史状态估计外力并补偿，力感知模仿学习提升39.5%成功率。 |

> **说明**：A3-A7为上海AI Lab与宇树深度合作项目（共享核心作者群），宇树深度参与硬件支持与实验。UnifoLM系列目前为技术报告+开源代码形式（GitHub发布，无arXiv论文）。

---

## B类：以宇树人形机器人为核心验证平台的第三方论文

### 一、运动控制 Locomotion（24篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B1 | [HumanUP: Learning Getting-Up Policies for Real-World Humanoid Robots](https://arxiv.org/abs/2502.12152) | 2025.02 | UTS、ANU、UCSD | G1 | 两阶段训练，G1从仰卧/俯卧姿态在草坡、石砖等多地形起身，超越出厂默认控制器。 |
| B2 | [HugWBC: Humanoid's Unified and General Whole-Body Control](https://arxiv.org/abs/2502.03206) | 2025.02 | 清华大学、上海期智研究院 | H1 | 统一通用全身控制器，多步态（行走/站立/跑步/跳跃）+精细指令空间，H1实机部署。 |
| B3 🔥 | [ALMI: Adversarial Locomotion and Motion Imitation](https://openreview.net/forum?id=hVoIz6xD9Q) **(NeurIPS 2025)** | 2025 | 上海交大 | H1-2 | 上下身对抗策略学习框架，全尺寸H1-2鲁棒运动+精确上身动作追踪，发布大规模数据集。 |
| B4 🔥 | [Learning Sim-to-Real Humanoid Locomotion in 15 Minutes](https://arxiv.org/abs/2512.01996) | 2025.12 | UT Austin | G1 | FastSAC/FastTD3，单张RTX 4090上15分钟训练完成，G1实机验证全身运动+动作追踪。训练效率里程碑。 |
| B5 | [E-SDS: Environment-aware RL for Humanoid Locomotion](https://arxiv.org/abs/2512.16446) | 2025.12 | Cornell | G1 | VLM+地形感知自动生成奖励函数，G1四种复杂地形测试，下楼梯成功率远超基线，速度误差降50%+。 |
| B6 🔥 | [HuB: Learning Extreme Humanoid Balance](https://arxiv.org/abs/2505.07294) | 2025.05 | UIUC、UC Berkeley | G1 | 极限平衡学习（燕式平衡、李小龙踢腿），G1抗强力足球踢击干扰，基线方法全部失败。 |
| B7 | [A Hierarchical Framework for Humanoid Locomotion with Supernumerary Limbs](https://arxiv.org/abs/2512.00077) | 2025.12 | Northeastern University | H1 | 额外辅助肢体增强人形稳定性，H1仿真验证CoM偏差降低47%。 |
| B8 🔥 | [HUSKY: Humanoid Skateboarding via Physics-Aware Whole-Body Control](https://arxiv.org/abs/2602.03205) | 2026.02 | 清华大学 | G1 | 首个人形滑板系统，物理感知全身控制+对抗运动先验，G1实机动态滑行演示。 |
| B9 | [RobotDancing: Residual-Action RL for Robust Long-Horizon Motion Tracking](https://arxiv.org/abs/2509.20717) | 2025.09 | 上海交大 | G1/H1/H1-2 | 残差动作RL框架纠正动力学偏差，G1追踪多分钟高能舞蹈（跳跃/旋转/侧手翻），零样本迁移H1/H1-2。 |
| B10 🔥 | [PHP: Perceptive Humanoid Parkour — Chaining Dynamic Human Skills via Motion Matching](https://arxiv.org/abs/2602.15827) | 2026.02 | Amazon FAR、UC Berkeley、Stanford、CMU | G1 | 运动匹配+DAgger+RL蒸馏，G1攀爬1.25m墙(96%身高)、猫跳翻越、60秒连续障碍跑，零样本Sim2Real。当前人形跑酷SOTA。 |
| B11 | [Humanoid Goalkeeper: Learning from Position Conditioned Task-Motion Constraints](https://arxiv.org/abs/2510.18002) | 2025.10 | 上海AI Lab | G1 | 对抗式运动先验+端到端RL，G1自主守门拦截高速飞球，全身类人扑救动作。 |
| B12 | [AdaMimic: Towards Adaptable Humanoid Control via Adaptive Motion Tracking](https://arxiv.org/abs/2510.14454) | 2025.10 | 上海AI Lab | G1 | 单参考运动→关键帧稀疏化+相位/追踪适配器，G1多任务多条件自适应（跳跃/球拍运动/后空翻）。 |
| B13 | [Safe Execution of RL Policies via Second-Order QP Constraint Enforcement](https://hal.science/hal-05362571v1/document) | 2025 | ETH Zurich | H1 | 二阶QP安全过滤器，H1运动任务中约束违规显著降低，保持策略性能。 |
| B14 | [SoFTA (Hold My Beer): Learning Gentle Humanoid Locomotion and End-Effector Stabilization Control](https://arxiv.org/abs/2505.24198) | 2025.05 | CMU | G1 | 双速率智能体（50Hz腿部+100Hz上身），G1端水/拍视频手部加速度降50-80%。 |
| B15 🔥 | [KungfuBot: Physics-Based Humanoid Whole-Body Control for Learning Highly-Dynamic Skills](https://arxiv.org/abs/2506.12851) **(NeurIPS 2025)** | 2025.06 | 清华大学等 | G1 | 自适应运动追踪+双层优化课程，G1实机展示功夫/舞蹈等高动态技能。 |
| B16 | [KungfuBot2 (VMS): Learning Versatile Motion Skills for Humanoid Whole-Body Control](https://arxiv.org/abs/2509.16638) | 2025.09 | 清华大学等 | G1 | KungfuBot续作，正交MoE（OMoE）架构统一多行为（走/跑/踢/功夫/舞蹈）单策略控制。 |
| B17 | [RuN: Residual Policy for Natural Humanoid Locomotion](https://arxiv.org/abs/2509.20696) | 2025.09 | — | G1 | 条件运动生成器+残差RL策略，G1自然步态与走-跑平滑切换（0–2.5 m/s）。 |
| B18 | [Keep on Going: Learning Robust Humanoid Motion Skills via Selective Adversarial Training (SA2RT)](https://arxiv.org/abs/2507.08303) | 2025.07 | — | G1 | 选择性对抗训练框架，G1地形通过率+40%、运动追踪误差-32%。 |
| B19 | [Deep Whole-body Parkour](https://arxiv.org/abs/2601.07701) | 2026.01 | — | G1 | 真实环境扫描+人类示范对齐→运动-地形配对数据，大规模RL训练，G1实机敏捷跑酷。 |
| B20 | [Hiking in the Wild: A Scalable Perceptive Parkour Framework for Humanoids](https://arxiv.org/abs/2601.07718) | 2026.01 | — | G1 | 端到端RL+MoE架构，G1户外徒步（楼梯/高台/草坡/深沟），走跑双步态切换。 |
| B21 | [Gait-Conditioned RL with Multi-Phase Curriculum for Humanoid Locomotion](https://arxiv.org/abs/2505.20619) | 2025.05 | UCL等 | G1 | 步态条件RL+多阶段课程统一站/走/跑/切换，无需微调零样本部署G1。 |
| B22 | [HiFAR: Multi-Stage Curriculum Learning for High-Dynamics Humanoid Fall Recovery](https://arxiv.org/abs/2502.20061) | 2025.02 | — | G1 | 多阶段课程学习，渐进式复杂度递增的跌倒恢复策略训练，G1实机高成功率恢复。 |
| B23 | [Traversing the Narrow Path: A Two-Stage RL Framework for Humanoid Beam Walking](https://arxiv.org/abs/2508.20661) | 2025.08 | 中科大等 | G1 | 物理模板+RL残差修正两阶段框架，G1在0.2m×3m平衡木上20/20成功率。 |
| B24 | [VisualMimic: Visual Humanoid Loco-Manipulation via Motion Tracking and Generation](https://arxiv.org/abs/2509.20322) | 2025.09 | Stanford | G1 | 自视觉+分层全身控制统一框架，G1零样本Sim2Real完成抬箱/推箱/运球/踢球等移动操作。 |

### 二、操作与遥操作 Manipulation & Teleoperation（17篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B25 🔥 | [FALCON: Learning Force-Adaptive Humanoid Loco-Manipulation](https://arxiv.org/abs/2505.06776) | 2025.05 | CMU | G1 | 双智能体RL+3D力课程，G1实机完成搬运/拉车/开门（0-100N力适应），力适应操作里程碑。 |
| B26 🔥 | [VIRAL: Visual Sim-to-Real for Humanoid Loco-Manipulation](https://arxiv.org/abs/2511.15200) | 2025.11 | UC Berkeley | G1 | 纯视觉Sim2Real，零样本部署G1，RGB策略连续54次循环操作无需微调。纯视觉操作突破。 |
| B27 | [PILOT: Perceptive Integrated Low-level Controller for Loco-Manipulation](https://arxiv.org/abs/2601.17440) | 2026.01 | 上海交大 | G1 | 统一RL框架集成地形感知+全身操作，MoE策略架构，G1实机验证。 |
| B28 🔥 | [TWIST: Teleoperated Whole-Body Imitation System](https://arxiv.org/abs/2505.02833) | 2025.05 | Stanford | G1 | 单网络全身遥操作控制器，MoCap在线流式重定向，G1实现行走/蹲下/拳击/华尔兹等多样技能。高影响力遥操作系统。 |
| B29 | [Learning Adaptive Neural Teleoperation for Humanoid Robots](https://arxiv.org/abs/2511.12390) | 2025.11 | 清华大学 | G1 | RL替代传统IK+PD遥操作，G1追踪误差降34%、动作平滑度+45%，50Hz实时。 |
| B30 | [Hierarchical Vision-Language Planning for Multi-Step Humanoid Manipulation](https://arxiv.org/abs/2506.22827) | 2025.06 | 上海交大 | G1 | VLM分层规划+监控，29-DoF G1实机多步pick-and-place成功率72.5%（40次试验）。 |
| B31 | [HumanoidVLM: Vision-Language-Guided Impedance Control](https://arxiv.org/abs/2601.14874) | 2026.01 | 同济大学 | G1 | VLM+RAG引导阻抗控制，G1上14个场景93%检索准确率，柔顺操作。 |
| B32 | [Modality-Augmented Fine-Tuning for Cross-Embodiment Manipulation](https://arxiv.org/abs/2512.01358) | 2025.12 | 清华大学 | G1 | 为G1构建多模态数据集（cuRobo+力反馈），微调基础策略成功率0%→94%。 |
| B33 🔥 | [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://arxiv.org/abs/2502.01143) **(RSS 2025)** | 2025.02 | CMU | G1 | 仿真→真实→仿真闭环，delta动作模型修正sim-to-real差距，G1足球射门等敏捷动作验证。 |
| B34 | [JAEGER: Dual-Level Humanoid Whole-Body Controller](https://arxiv.org/abs/2505.06584) | 2025.05 | 北大、上海期智研究院 | H1/H1-2 | 双层控制器（粗粒度速度追踪+细粒度关节角追踪），H1和H1-2双平台验证。 |
| B35 | [COLA: Learning Human-Humanoid Coordination for Collaborative Object Carrying](https://arxiv.org/abs/2510.14293) | 2025.10 | 清华大学 | G1 | 纯本体感觉残余RL，隐式学习人类意图与物体动态，G1人机协作搬运多地形多物体验证。 |
| B36 | [ResMimic: From General Motion Tracking to Humanoid Whole-body Loco-Manipulation via Residual Learning](https://arxiv.org/abs/2510.05070) | 2025.10 | Amazon FAR | G1 | 两阶段残差学习：通用运动追踪→残差精细化物体交互，G1搬4.5kg重物/坐椅子等。 |
| B37 🔥 | [HumanoidExo: Scalable Whole-Body Humanoid Manipulation via Wearable Exoskeleton](https://arxiv.org/abs/2510.03022) | 2025.10 | 国防科大、美的 | G1 | 轻量外骨骼采集人体运动→VLA策略训练，5次遥操作+195外骨骼数据→G1 80%成功率。低成本数据采集新范式。 |
| B38 | [GentleHumanoid: Learning Upper-body Compliance for Contact-rich Interaction](https://arxiv.org/abs/2511.04679) | 2025.11 | — | G1 | 阻抗控制融入全身运动追踪策略实现上身柔顺性，G1拥抱/辅助起身等接触丰富任务，峰值接触力显著降低。 |
| B39 🔥 | [EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data](https://arxiv.org/abs/2602.16710) | 2026.02 | — | G1 | 20,854小时自视角人类视频预训练VLA，发现对数线性数据缩放律，G1灵巧操作成功率+54%。数据缩放律里程碑。 |
| B40 | [EgoHumanoid: Unlocking In-the-Wild Loco-Manipulation with Robot-Free Egocentric Demonstration](https://arxiv.org/abs/2602.10106) | 2026.02 | — | G1 | 无需机器人的自视角人类数据协同训练，首次验证人→人形全身移动操作迁移，G1四项室内外任务性能+20%~51%。 |
| B41 | [DreamControl: Human-Inspired Whole-Body Humanoid Control for Scene Interaction via Guided Diffusion](https://arxiv.org/abs/2509.14353) | 2025.09 | — | G1 | 扩散模型+RL全身控制，仅需人类数据（无遥操作），G1开抽屉/双臂抓取/按电梯按钮等11项交互任务。 |

### 三、基础模型与技能学习 Foundation Models & Skill Learning（16篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B42 🔥 | [HumanX: Agile Humanoid Interaction Skills from Human Videos](https://arxiv.org/abs/2602.02473) | 2026.02 | HKUST、上海AI Lab | G1 | 人类视频→零样本10种互动技能（投篮/传球等），G1泛化成功率超基线8倍。视频-技能迁移突破。 |
| B43 | [ZEST: Zero-shot Embodied Skill Transfer](https://arxiv.org/abs/2602.00401) | 2026.02 | UC Berkeley | G1 | 零样本跨平台技能迁移（mocap/视频/动画→机器人），G1实现舞蹈、爬箱等动态行为。 |
| B44 | [EAGLE: Embodiment-Aware Generalist Specialist Distillation](https://arxiv.org/abs/2602.02960) | 2026.02 | UC Berkeley、CMU | H1+G1 | 迭代通才-专家蒸馏，无需逐平台奖励调优，H1和G1实机验证高精度追踪。 |
| B45 🔥 | [Humanoid-LLA: Large Language Action Model](https://arxiv.org/abs/2511.22963) | 2025.11 | 清华大学 | G1 | 自由语言指令→全身物理可行动作，统一运动词汇表，G1实机验证。语言-动作直连新范式。 |
| B46 | [FRoM-W1: General Humanoid Whole-Body Control with Language](https://arxiv.org/abs/2601.12799) | 2026.01 | 中科院自动化所 | H1+G1 | 开源语言驱动全身控制（H-GPT+H-ACT），H1和G1双平台Sim2Real验证。 |
| B47 | [BFM-Zero: Promptable Behavioral Foundation Model](https://arxiv.org/abs/2511.04131) | 2025.11 | UC Berkeley | G1 | 无监督RL行为基础模型，Forward-Backward模型构建潜空间，G1零样本多任务执行。 |
| B48 | [AMS: Agility Meets Stability](https://arxiv.org/abs/2511.17373) | 2025.11 | UC San Diego | G1 | 异构数据统一训练（mocap敏捷+合成平衡），G1同时实现舞蹈/跑步/叶问深蹲等。 |
| B49 | [AHC: Adaptive Humanoid Control via Multi-Behavior Distillation](https://arxiv.org/abs/2511.06371) | 2025.11 | 清华大学 | G1 | 多行为蒸馏+强化微调，单控制器适应多技能+不规则地形，G1实机。 |
| B50 | [GenMimic: From Generated Videos to Physically Plausible Robot Trajectories](https://arxiv.org/abs/2512.05094) | 2025.12 | 上海交大 | G1 | 生成视频零样本模仿，对称正则化RL策略，G1无需微调直接执行。 |
| B51 | [RoboGhost: From Language to Locomotion — Retargeting-free Humanoid Control via Motion Latent Guidance](https://arxiv.org/abs/2510.14952) | 2025.10 | 清华大学 | G1 | 无需运动重定向，语言生成的运动潜变量直接引导扩散策略生成动作，混合因果Transformer-扩散架构，G1实时语言引导运动。 |
| B52 🔥 | [MimicKit: A Reinforcement Learning Framework for Motion Imitation and Control](https://arxiv.org/abs/2510.13794) | 2025.10 | SFU (Xue Bin Peng) | G1/Go2 | 开源RL运动模仿框架，集成DeepMimic/AMP/ASE/ADD等方法，支持IsaacGym/IsaacLab多模拟器后端。社区标准工具。 |
| B53 🔥 | [Being-0: A Humanoid Robotic Agent with Vision-Language Models and Modular Skills](https://arxiv.org/abs/2503.12533) | 2025.03 | 北大、BAAI | G1 | 分层VLM智能体框架（基础模型+连接器VLM+模块化技能库），G1大规模室内长时任务验证。首个全栈人形VLM智能体。 |
| B54 🔥 | [Being-H0.5: Scaling Human-Centric Robot Learning for Cross-Embodiment Generalization](https://arxiv.org/abs/2601.12993) | 2026.01 | 北大、BAAI | G1+多平台 | UniHand-2.0（35,000+小时/30种本体）+MoF架构，LIBERO 98.9%，跨本体泛化。当前最大规模跨本体VLA。 |
| B55 | [UniTracker: Learning Universal Whole-Body Motion Tracker for Humanoid Robots](https://arxiv.org/abs/2507.07356) | 2025.07 | — | G1 | CVAE通用学生策略+快速适配模块三阶段训练，单网络追踪8,100+运动序列，G1实机验证。 |
| B56 | [From Experts to a Generalist (BumbleBee): Toward General Whole-Body Control](https://arxiv.org/abs/2506.12779) | 2025.06 | CMU等 | G1 | 自编码器聚类→专家策略→统一泛化控制器，迭代delta action模型改进Sim2Real。 |
| B57 | [Generative Predictive Control (GPC): Flow Matching Policies for Dynamic Tasks](https://arxiv.org/abs/2502.13406) | 2025.02 | — | G1 | 流匹配策略用于高动态/难示教任务，包含G1起立任务作为核心验证之一。 |

### 四、感知与导航 Perception & Navigation（3篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B58 | [FocusNav: Spatial Selective Attention for Humanoid Navigation](https://arxiv.org/abs/2601.12790) | 2026.01 | 北大 | G1 | 路点引导空间交叉注意力+稳定性感知选择门控，G1动态/复杂环境避障验证。 |
| B59 | [ReL-NWM: Efficient Image-Goal Navigation with Latent World Model](https://arxiv.org/abs/2511.11011) | 2025.11 | 上海交大 | G1 | DINOv3潜空间导航世界模型，避免像素级重建，G1实机高效鲁棒导航。 |
| B60 | [Vision-Language Models on the Edge for Real-Time Robotic Perception](https://arxiv.org/abs/2601.14921) | 2026.01 | King's College London | G1 | G1作为边缘VLM推理测试平台，WebRTC+Open RAN/MEC，边缘延迟显著低于云端。 |

### 五、安全与鲁棒性 Safety & Robustness（6篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B61 🔥 | [SafeFall: Learning Protective Control for Humanoid Robots](https://arxiv.org/abs/2511.18509) | 2025.11 | 上海交大 | G1 | GRU跌倒预测+损伤感知RL策略，G1峰值接触力↓68.3%，关节力矩↓78.4%。安全保护代表作。 |
| B62 | [Unified Humanoid Fall-Safety Policy from a Few Demonstrations](https://arxiv.org/abs/2511.07407) | 2025.11 | 北大 | G1 | 预防+缓冲+恢复统一策略，扩散记忆模块+RL，G1实机多种扰动下验证。 |
| B63 | [SPARK: Safe Protective and Assistive Robot Kit](https://arxiv.org/abs/2502.03132) | 2025.02 | CMU | G1 | 人形安全基准工具包，模块化安全控制算法框架，G1实机案例研究。 |
| B64 | [Dexterous Safe Control via Projected Safe Set Algorithm (p-SSA)](https://arxiv.org/abs/2502.02858) | 2025.02 | UC Berkeley | G1 | 多约束安全控制（p-SSA），G1杂乱环境避碰任务，零参数调优跨任务泛化。 |
| B65 | [RAPT: Model-Predictive OOD Detection for Sim-to-Real Humanoids](https://arxiv.org/abs/2602.01515) | 2026.02 | CMU | G1 | 轻量50Hz实时异常检测+LLM语义故障根因分析，G1四任务验证。 |
| B66 | [Humanoid Localization and Fault Tolerant Control via Nested CBF](https://openscholarship.wustl.edu/eseundergraduate_research/51/) | 2025 | Washington University | G1 | 无漂移EKF+嵌套控制壁垒函数，传感器故障下G1安全保障。 |

### 六、动作迁移与手势生成 Motion Retargeting & Gesture（5篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B67 🔥 | [GMR: General Motion Retargeting](https://arxiv.org/abs/2510.02252) **(ICRA 2026)** | 2025.10 | Stanford | G1/H1-2 | 通用运动重定向，CPU实时，支持G1/H1-2等多平台。 |
| B68 🔥 | [OmniRetarget: Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation](https://arxiv.org/abs/2509.26633) | 2025.09 | Amazon FAR、Stanford、CMU、UC Berkeley | G1/H1 | 交互网格保持人-物-地形空间关系的运动重定向引擎，生成8小时+高质量轨迹，G1零样本30秒长时跑酷+搬运。数据生成基础设施。 |
| B69 | [World-Coordinate Human Motion Retargeting via SAM 3D Body](https://arxiv.org/abs/2512.21573) | 2025.12 | 中科大 | G1 | 单目视频→世界坐标人体运动→G1重定向，轻量两阶段IK管线。 |
| B70 | [Semantic Co-Speech Gesture Synthesis for Humanoid Robots](https://arxiv.org/abs/2512.17183) | 2025.12 | 哈工大 | G1 | 语义共语手势生成（LLM+Motion-GPT+MotionTracker），G1实时同步手势执行。 |
| B71 | [Implicit Kinodynamic Motion Retargeting (IKMR)](https://arxiv.org/abs/2509.15443) | 2025.09 | — | G1 | 隐式运动动力学重定向，同时考虑运动学+动力学约束，G1实时大规模人类运动迁移。 |

### 七、技能空间与多平台 Skill Space & Multi-Platform（1篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B72 | [Unleashing Humanoid Reaching Potential via Real-world-Ready Skill Space (R²S²)](https://arxiv.org/abs/2505.10918) | 2025.05 | — | G1/H1 | 异构技能集成统一表征，G1(29-DoF)+H1(1.8m)多平台目标到达与全身遥操作。 |

### 八、安全审计 Security Audit（2篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B73 | [Cybersecurity AI: Humanoid Robots as Attack Vectors](https://arxiv.org/abs/2509.14139) | 2025.09 | Alias Robotics | G1 | 对G1系统安全评估，发现持续遥测数据外传、BLE命令注入、FMX加密漏洞等。 |
| B74 | [The Cybersecurity of a Humanoid Robot (Technical Report)](https://arxiv.org/abs/2509.14096) | 2025.09 | Alias Robotics | G1 | 与B73为姊妹论文，更详细的G1安全技术评估报告。 |

### 九、数据集与基准 Dataset & Benchmark（1篇）

| 编号 | 论文名称 | 时间 | 核心机构 | 平台 | 简介 |
|------|---------|------|---------|------|------|
| B75 🔥 | [Humanoid Everyday: A Comprehensive Robotic Dataset for Open-World Humanoid Manipulation](https://arxiv.org/abs/2510.08807) | 2025.10 | USC | G1+H1 | 260任务7大类大规模人形操作数据集，G1(Dex3-1灵巧手)+H1(INSPIRE手)双平台采集，30Hz多模态（RGB/深度/LiDAR/触觉/IMU），配套云端评估平台。当前最大人形操作数据集。 |

---

## 统计概览

| 维度 | 数据 |
|------|------|
| A类（官方参与） | 8篇 |
| B类（第三方验证） | 75篇 |
| **总计** | **83篇** |
| 🔥 重点发布 | 20篇 |

### 🔥 重点发布速览

| 类别 | 论文 | 亮点 |
|------|------|------|
| **顶会** | ALMI (B3)、KungfuBot (B15) | NeurIPS 2025 |
| **顶会** | ASAP (B33) | RSS 2025 |
| **顶会** | GMR (B67) | ICRA 2026 |
| **官方里程碑** | UnifoLM-WMA-0 (A1)、UnifoLM-VLA-0 (A2) | 宇树首个世界模型+VLA |
| **运动突破** | PHP (B10)、HuB (B6)、HUSKY (B8) | 跑酷翻墙/极限平衡/首个滑板 |
| **效率突破** | 15-Min Locomotion (B4) | 训练效率里程碑 |
| **操作突破** | VIRAL (B26)、FALCON (B25)、EgoScale (B39) | 纯视觉零样本/力适应/数据缩放律 |
| **范式创新** | TWIST (B28)、HumanoidExo (B37) | 全身遥操作/低成本外骨骼采集 |
| **基础模型** | Being-0 (B53)、Being-H0.5 (B54)、Humanoid-LLA (B45) | 全栈VLM智能体/最大跨本体VLA/语言-动作 |
| **开源工具** | MimicKit (B52) | 社区标准运动模仿框架 |
| **安全** | SafeFall (B61) | 接触力↓68%安全保护代表作 |
| **数据基建** | OmniRetarget (B68)、Humanoid Everyday (B75) | 8h+交互重定向/260任务最大数据集 |

### 按平台统计

| 平台 | 论文数量 | 说明 |
|------|---------|------|
| G1 | ~72篇 | 绝对主力，已成全球人形机器人研究标准平台 |
| H1/H1-2 | ~14篇 | 全尺寸人形，运动控制/全身控制为主 |
| 多平台 | ~10篇 | G1+H1同时验证 |

### 按研究方向统计

| 方向 | 数量 | 代表性工作 |
|------|------|-----------|
| 运动控制 | 24篇 | BeamDojo、HuB、HUSKY(滑板)、PHP(跑酷)、RobotDancing(舞蹈)、Goalkeeper(守门)、KungfuBot(功夫)、Deep Whole-body Parkour、Hiking in the Wild(户外徒步)、VisualMimic |
| 操作/遥操作 | 17篇 | FALCON、VIRAL、TWIST、HOMIE、COLA(协作搬运)、ResMimic、HumanoidExo(外骨骼)、GentleHumanoid(柔顺交互)、EgoScale、EgoHumanoid、DreamControl |
| 基础模型/技能学习 | 16篇 | UnifoLM系列、HumanX、Humanoid-LLA、RoboGhost(语言引导)、MimicKit(开源框架)、Being-0(VLM智能体)、Being-H0.5(跨本体VLA)、UniTracker、BumbleBee |
| 安全/鲁棒性 | 6篇 | SafeFall、SPARK、RAPT |
| 动作迁移/手势 | 5篇 | GMR、OmniRetarget(交互保持重定向)、Co-Speech Gesture、IKMR(隐式动力学重定向) |
| 感知/导航 | 3篇 | FocusNav、ReL-NWM |
| 安全审计 | 2篇 | Cybersecurity AI + Technical Report |
| 数据集/基准 | 1篇 | Humanoid Everyday(260任务大规模数据集) |
| 技能空间 | 1篇 | R²S²(统一技能表征) |

### 按核心机构统计（Top 10）

| 机构 | 论文数量 | 说明 |
|------|---------|------|
| 上海AI Lab | ~10篇 | A类+B类最大贡献者，深度合作宇树 |
| 清华大学 | ~9篇 | 全身控制/遥操作/技能学习/KungfuBot系列 |
| CMU | ~8篇 | 安全/操作/运动/BumbleBee/ASAP |
| UC Berkeley | ~6篇 | 基础模型/安全/操作/EgoHumanoid |
| 上海交大 | ~6篇 | 运动控制/操作/感知 |
| Stanford | ~5篇 | 遥操作/运动重定向/VisualMimic |
| 北大/BAAI | ~5篇 | 导航/安全/Being系列VLM智能体 |
| Amazon FAR | ~3篇 | 跑酷/残差操作/重定向 |
| 宇树科技 | 2篇 | UnifoLM系列官方发布 |
| HKUST | ~2篇 | 视频模仿学习 |

---

> **备注**：本清单基于arXiv、顶会、GitHub等公开渠道检索，可能不完全穷尽。部分机构归属基于论文第一作者/通讯作者单位标注，联合研究仅列核心机构。建议持续关注 [awesome-unitree-robots](https://github.com/shaoxiang/awesome-unitree-robots) 和 [awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning) 获取更新。欢迎通过 Issue 或 PR 补充遗漏论文。
