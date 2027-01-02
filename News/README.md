# Industry Research News

Coverage: **2026-01-01—2027-01-02**. **87** complete company technical reports. Dates default to initial publication, with formal report releases labeled separately; month-only dates retain their actual precision. Inclusion requires an official company release and a complete technical document; affiliation alone is insufficient.

[Model landscape](../docs/model-landscape-2026.md) · [Model reading notes](../docs/model-notes.md) · [Benchmark-to-paper mapping](../benchmark/leaderboard.md) · [Daily update policy](update-policy.md)

## 2026-12

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-12-31 (report release) | MolinX | [Neso-Flash](https://raw.githubusercontent.com/molinx-ai/Neso/neso-flash/assets/Neso_Flash.pdf) | Uses one model as a subtask planner and a feedback controller. The controller adjusts motion from fresh camera views and returns an outcome before replanning. |
| 2026-12-31 | ZYT | [ZYT-MoBoT-0.5](https://arxiv.org/pdf/2612.50262) | Combines a mobility agent that reasons about space while moving with an optional general-purpose planner for route decomposition and verification. |
| 2026-12-30 (report release) | Primotion | [OpenLAM](https://primotion-ai.github.io/OpenLAM/OpenLAM.pdf) | Encodes a pair of video frames into seven latent action vectors and uses them to supervise motion generation and robot policies without command labels for pretraining. |
| 2026-12-28 (report release) | Dexmal | [DM1-Flash](https://dexmal.github.io/opendm/paper/DM1-Flash-Towards-Dexterous-Intelligence.pdf) | Trains a five-billion-parameter controller on demonstrations paired with reasoning to combine text reading, task planning and dexterous error correction. |
| 2026-12-28 | Genmo | [Mochi 2](https://www.genmo.ai/blog/mochi2/mochi2.pdf) | A causal next-frame model predicts synchronized views and robot actions, supporting both action-conditioned simulation and closed-loop control from a shared checkpoint. |
| 2026-12-28 | Noetix Robotics | [HERON-E0](https://arxiv.org/pdf/2612.44790) | Maps human and robot trajectories onto a common skeleton to pretrain a motion policy between task reasoning and low-level tracking. |
| 2026-12-28 | AGIBOT | [XMan-VLA](https://arxiv.org/pdf/2612.44350v2) | Adapts a policy to the AgiBot X2 with image-free motion training, target-region supervision, timestamp alignment and grasp recovery. |
| 2026-12-25 (report release) | Synthoid.ai | [Verifiable Experience](https://www.synthoid.cn/verifiable-experience-rsi/paper/Scaling_Physical_Intelligence_Technical_Report.pdf) | Evolves local controllers in calibrated simulation using deployment observations, then uses hardware errors to refine the simulator. Search runs offline. |
| 2026-12-24 (report release) | Light Origins | [LightManip-0](https://www.lightorigins.com/en/blog/lightmanip-0) | Generates spatial plans and discrete actions in one autoregressive sequence. Light Origins uses held-out action loss to choose data mixtures and reinforces recovery behavior in simulated rollouts. |
| 2026-12-24 (report release) | KRAFTON AI | [DexHarness](https://krafton.ai/blog/dexharness/dexharness-technical-report.pdf) | A coding agent revises shared perception and hand-motion tools from rollout failures, then optimizes one skill per task with frozen controller weights. |
| 2026-12-24 | Litchi AI | [LitchiCore](https://arxiv.org/pdf/2612.40699) | Composes task-specific physics solvers, fits parameters to measurements and tests policies trained in simulation on held-out hardware. |
| 2026-12-23 | Litchi AI | [Litchi](https://arxiv.org/pdf/2612.38163) | Combines reusable physics solvers, task construction and policy evaluation in a multiscale simulator. Agents expand the simulator as they encounter new interactions. |
| 2026-12-17 | X-Humanoid | [Pelican-Sim 2.0](https://arxiv.org/html/2612.28983) | Encodes waypoint motion and object manipulation as composable action videos. Three diffusion streams model the scene and controls, with keyframe retrieval for longer interactions. |
| 2026-12-15 | Horizon Robotics | [HWM-0](https://arxiv.org/pdf/2612.24933) | Learns embodied understanding, future video and shared task-space actions from egocentric video, real robot data and simulation. |
| 2026-12-14 | Meituan Robotics | [SPAR](https://arxiv.org/html/2612.22941) | Converts robot trajectories into pose tokens, then trains a vision-language model with continual pretraining, mixed supervision and reinforcement learning that rewards new progress. |
| 2026-12-14 | InSpatio | [InSpatio-R2S2R](https://arxiv.org/html/2612.21930) | Reconstructs a robot workcell, generates demonstrations in simulation and transfers three different control approaches to a physical dual-arm robot. |
| 2026-12-13 (report release) | X Square Robot | [XRZero-G1](https://raw.githubusercontent.com/X-Square-Robot/XRZero-G1/main/docs/XRZero-G1-Technical-Report.pdf) | Uses head and gripper tracking to collect mobile manipulation demonstrations. A relative control interface transfers them to robots and lets people record corrections to deployment failures by hand. |
| 2026-12-11 | UBTECH | [Thinker-RSI](https://arxiv.org/html/2612.18668) | Combines a reasoning agent, a skill library and a real-time controller. Harness updates retrieve past evidence and revise recovery guidance. Policy updates train on verified action segments and observed outcomes. |
| 2026-12-11 | DexForce | [EmbodiChain](https://arxiv.org/html/2612.18550) | Combines scene reconstruction, generative task construction, simulation and model training in one platform. The report measures scene coverage, simulation costs and transfer separately. |
| 2026-12-08 (report release) | NVIDIA | [Robota-RSI](https://arxiv.org/pdf/2612.13193) | Consolidates agent-authored tools into reusable skills and adapts harness strategies through execution feedback while holding model weights fixed. |
| 2026-12-04 (report release) | Amazon | [FAR-1](https://far.amazon/FAR_1_tech_report.pdf) | An autoregressive any-to-any model with native support for text, images, depth, segmentation, and robot actions, providing a shared foundation for embodied perception, understanding, and world generation. |
| 2026-12-04 | RoboScience | [BennuFork](https://arxiv.org/pdf/2612.07080) | Forks and selects agent-developed robot programs against held-out layouts to produce controllers that run without language-model inference. |
| 2026-12-03 (report release) | Tencent Robotics X / Futian Laboratory / Tencent Hy Team | [Hy-Embodied-Apexio-1.0](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) | Runs perception and action continuously while invoking higher-level reasoning in response to prediction errors, task progress, or external events. |
| 2026-12-02 | Runway | [Praxis-1](https://arxiv.org/pdf/2612.04352) | Adapts a pretrained mixture-of-experts video model to predict robot actions and tests transfer to other robot arms through fine-tuning. |
| 2026-12-02 (report release) | Xiaomi | [Xiaomi-Robotics-U1](https://arxiv.org/pdf/2612.01730) | Generates and edits controllable multiple views for embodied scenarios, modeling scene changes and relationships across views. |
| 2026-12-01 | KNOWIN AI | [KnowinAgent for RoboDojo](https://arxiv.org/pdf/2612.01893) | Builds bimanual skills during practice, freezes the resulting programs and allows bounded corrections within an episode. |
| 2026-12-01 | Kairos Team | [Kairos 3.2](https://arxiv.org/pdf/2612.00978) | Scales hierarchical instruction supervision and transfers latent motions into embodiment-specific control with single-pass visual forecasting. |
| 2026-12-01 (report release) | Horizon Robotics | [HoloMotion-2](https://arxiv.org/html/2611.41643v1) | Distills dense demonstrations into sparse-command whole-body control and optimizes a flow policy through a differentiable dynamics model. |
| 2026-12 (report release) | LatentVerse | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | Trains a dual-camera controller on public demonstrations with detailed language supervision. A shared tool-center-point action space supports different arms. A separate agent can plan and monitor subtasks asynchronously. |
| 2026-12 (report release) | Horizon Robotics | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | A planner uses live observations, tool feedback and task memory to delegate manipulation, navigate and coordinate multiple robots. Offline review revises tools and control logic. |

## 2026-11

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-11-30 (report release) | Horizon Robotics | [HoloMotion-1.5](https://arxiv.org/html/2611.39976v2) | Separates shared tracking, parallel residual specialists and reference-conditioned global routing while streaming compact motion targets. |
| 2026-11-30 (report release) | MolinX | [Neso](https://arxiv.org/pdf/2612.02557) | Trains a language model to use a robot through reinforcement learning on executable manipulation tasks and evaluates transfer to unseen scenarios. |
| 2026-11-27 | Microsoft | [CogACT2](https://arxiv.org/pdf/2611.37948) | Combines a simple 2.4B VLM and an action Transformer, unifying action spaces and expanding effective supervision to improve generalist manipulation. |
| 2026-11-26 | Ant Group / Robbyant | [LingBot-Map 2.0](https://arxiv.org/pdf/2611.36099) | Lower layers retain streaming processing; upper layers switch between causal and bidirectional attention, reprocess keyframes, and refresh the cache to correct accumulated drift. |
| 2026-11-26 | Ant Group / Robbyant | [LingBot-Navi](https://arxiv.org/pdf/2611.35914) | Uses scene representations with spatial memory to support navigation, maintaining environmental structure and action context across observations. |
| 2026-11-25 | Horizon Robotics | [HoloBrain-0.5](https://horizonrobotics.github.io/holobrain-0.5-homepage/assets/paper.pdf) | Uses calibrated cameras and standardized robot kinematic graphs to train continuous and discrete policies in a shared action space. |
| 2026-11-24 | Galaxea | [G0.7](https://www.galaxea-ai.com/images/g07-model-v1/Galaxea_G0_7.pdf) | Caches observation latents for up to five minutes and trains on future video and actions. Fast mode skips video generation at deployment. Inverse dynamics mode can generate future video from the same weights. |
| 2026-11-19 | ACE Robotics | [ACE-Brain-0.7](https://arxiv.org/pdf/2611.26519) | Learns execution-grounded reasoning from questions about progress and outcomes across video prefixes. |
| 2026-11-12 | AgiBot X-Lab | [X-Nav](https://arxiv.org/pdf/2611.17598) | Combines navigation goals, a skill interface, and obstacle avoidance for language-directed indoor-to-outdoor missions on a biped. |
| 2026-11-09 (report release) | NVIDIA | [GR00T 2](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf) | A world-action model jointly predicts future video and actions, using human video, UMI, and multi-robot data for skill transfer, dexterous manipulation, and few-shot adaptation. |
| 2026-11-09 | Ant Group / Robbyant | [LingBot-Touch](https://arxiv.org/pdf/2611.12806) | Encodes piezoresistive, magnetic, and visuotactile sensors into shared tactile tokens, then integrates them with diffusion policies or VLAs for contact-rich manipulation. |
| 2026-11-05 | Meituan | [Meituan-Robotics-0](https://arxiv.org/pdf/2611.08577) | Discrete-action pretraining connects multimodal semantics to continuous flow-matching control; Rollback pairs replaced policy segments with human corrections for post-training. |
| 2026-11-05 (report release) | HexaFuture | [HexaShell](https://hexafuture.ai/blog/hexashell-universal/assets/HexaShell-Universal-20261104.pdf) | Provides robot coding agents with a shared perception, state, and motion interface and studies how reusable task skills affect performance. |
| 2026-11-04 | NVIDIA | [Cosmos Simulation](https://research.nvidia.com/labs/cosmos-lab/cosmos-simulation/technical-report.pdf) | Adapts Cosmos into an interactive world simulator that responds to action and scene controls, supporting navigation, manipulation, and multiview driving. |

## 2026-10

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-10-31 | StellarEdge AI | [Auriga](https://auriga.stelledge.com/assets/docs/Auriga-Technical-Report.pdf) | Uses one robot execution interface to connect a persistent coding agent to trajectory preview, action and measured feedback. |
| 2026-10-25 | Alibaba DAMO | [RynnVLA-Latent](https://arxiv.org/pdf/2610.34356) | Learns latent actions from 3D motion cues and camera-motion compensation, scaling the transfer of human-video pretraining to robot control. |
| 2026-10-24 | Manifold AI | [WorldScape-R²SI](https://r2si.worldscape.io/report.pdf) | Improves a robot agent by revising reusable skills and retraining a reactive controller from selected execution records. |
| 2026-10-23 | Alibaba DAMO | [RynnUnify](https://arxiv.org/pdf/2610.32965) | Interleaved video-language reasoning connects spatial understanding to long-horizon visual planning, with extensions for agent decisions and world-action modeling. |
| 2026-10-19 | ACE Robotics | [ACE-Brain-0.6](https://arxiv.org/pdf/2610.27040) | Constructs verifiable spatial grounding supervision at scale to improve a compact embodied reasoning model. |
| 2026-10 (report release) | SenseTime / SenseNova | [SenseNova embodied agent study](https://sensenova.ai/gpt-6/assets/docs/has_gpt-6_achieved_embodied_intelligence.pdf?v=20261127) | Studies GPT-6-Astra as a planner across twelve benchmarks. The system combines frozen task guidance, action review and adaptive execution chunks. |

## 2026-09

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-09-14 | DeepCybo | [PhysBrain 1.5](https://arxiv.org/html/2609.14973) | Encodes text, end-effector motion and dense visual targets as discrete sequences. Shared next-token training connects physical understanding, action generation and visual prediction. |

## 2026-08

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-08-27 | Riemann Dynamics | [Riemann-1.0](https://arxiv.org/html/2608.27033) | Uses a causal sequence of visual observations, robot states and actions for online control and action-conditioned simulation. Pretraining moves from inferred actions in human video to measured robot trajectories. |

## 2026-07

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-07-29 (report release) | Google DeepMind | [Gemini Robotics 2 Safety](https://storage.googleapis.com/deepmind-media/gemini-robotics/Gemini-Robotics-2-Safety.pdf) | Evaluates whether embodied reasoning agents reject unsafe requests, trigger protective stops, recognize tasks beyond their capabilities, and ask humans for clarification. |
| 2026-07-25 (report release) | NeoteAI | [N0-Foundation](https://research.neoteai.com/assets/n0-foundation-report.pdf) | Synchronizes vision, touch and motion across six embodiments and converts sensor signals into force fields for action prediction. |
| 2026-07-25 (report release) | NeoteAI | [N0-VTLA](https://research.neoteai.com/assets/n0-vtla-report.pdf) | Pretrains on synchronized demonstrations, predicts latent tactile tokens and uses advantage labels to learn from stored corrections and recoveries. |
| 2026-07-25 (report release) | NeoteAI | [N0-TWAM](https://research.neoteai.com/assets/n0-twam-report.pdf) | Predicts contact and vision jointly while producing actions. Predicted contact also helps decide when to advance to the next manipulation stage. |
| 2026-07-20 | Alibaba DAMO | [RynnBrain 1.1](https://arxiv.org/pdf/2607.17977) | Adds contact-point prediction, 3D grounding, and cross-embodiment action masks to connect embodied understanding with executable actions. |
| 2026-07-16 | Xiaomi | [Xiaomi-Robotics-1](https://arxiv.org/pdf/2607.15330) | Scales real-robot trajectories beyond 100,000 hours to study how data growth affects VLA policy performance and generalization. |
| 2026-07-14 | Tencent | [Hy-Embodied-VLM 1.0](https://arxiv.org/pdf/2607.12894) | Organizes embodied reasoning around state understanding, action transitions, and sequential decisions for physical-world agents. |
| 2026-07-13 | Xiaomi | [Xiaomi-Robotics-U0](https://arxiv.org/pdf/2607.11643) | Synthesizes robot scenarios with a unified multimodal world model, emphasizing multiview consistency, geometry, and embodiment constraints. |
| 2026-07-09 | Ant Group / Robbyant | [LingBot-VA 2.0](https://arxiv.org/pdf/2607.08639) | Trains a causal video-action model from scratch with a semantic action tokenizer, sparse MoE, and asynchronous foresight, regrounding predictions in the latest observations. |
| 2026-07-08 | Ant Group / Robbyant | [LingBot-Video](https://arxiv.org/pdf/2607.07675) | Combines a sparse MoE video backbone, robot-oriented data curation, and physical-reasoning rewards to adapt generative pretraining to embodied tasks. |
| 2026-07-08 | Ant Group / Robbyant | [LingBot-World 2.0](https://arxiv.org/pdf/2607.07534) | Uses causal pretraining and distillation to extend interaction duration and improve responsiveness, with agents coordinating character behavior and environmental elements. |
| 2026-07-07 | Ant Group / Robbyant | [LingBot-VLA 2.0](https://arxiv.org/pdf/2607.06403) | Expands robot and human-video training, adds head, waist, base, and dexterous-hand action dimensions, and uses future semantics and depth as auxiliary dynamics supervision. |
| 2026-07-06 | Ant Group / Robbyant | [LingBot-Vision](https://arxiv.org/pdf/2607.05247) | Learns dense spatial visual tokens through self-supervised boundary modeling, preserving geometric detail for depth, segmentation, and related tasks. |
| 2026-07-01 | AMAP CV Lab | [ABot-M0.5](https://arxiv.org/pdf/2607.00678) | Uses intermediate latent actions to align local visual transitions, a two-level MoT to separate base and arm control, and dream-forcing to train inverse dynamics on model-predicted videos. |

## 2026-06

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-06-16 | Alibaba / Qwen | [Qwen-RobotNav](https://arxiv.org/pdf/2606.18112) | Exposes task modes, visual-history settings, and camera budgets to a higher-level agent, using a shared navigation backbone for instruction following, object search, and tracking. |
| 2026-06-16 | Alibaba / Qwen | [Qwen-RobotManip](https://arxiv.org/pdf/2606.17846) | Aligns representations, motion, and behavior, combining public robot data with human hand-video synthesis into multi-embodiment trajectories suitable for joint training. |
| 2026-06-15 | Alibaba / Qwen | [Qwen-RobotWorld](https://arxiv.org/pdf/2606.17030) | Uses language as an action interface and a two-stream diffusion backbone to couple vision-language semantics with video latents for embodied future generation. |
| 2026-06-15 | ACE Robotics / Kairos Team | [Kairos 3.1](https://arxiv.org/pdf/2606.16533) | Shares a cross-embodiment world-action architecture for predicting video and robot control from aligned observations and actions. |
| 2026-06-12 | Tencent | [Hy-Embodied-0.5-VLA](https://arxiv.org/pdf/2606.14409) | Places VLA policies within a complete robot-learning workflow covering data collection, training, memory, and physical deployment. |
| 2026-06-01 | NVIDIA | [Cosmos 3](https://research.nvidia.com/labs/cosmos-lab/cosmos3/technical-report.pdf) | Unifies text, images, video, audio, and actions to connect physical reasoning, video generation, robot policies, and forward/inverse dynamics. |

## 2026-05

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-05-28 | Alibaba / Qwen | [Qwen-VLA](https://arxiv.org/pdf/2605.30280) | Combines embodiment prompts, a unified action layout, and staged training to integrate manipulation, navigation, and language understanding in one generalist model. |
| 2026-05-14 | NVIDIA | [SANA-WM](https://arxiv.org/pdf/2605.15178) | Combines hybrid linear attention, two-branch camera control, and two-stage generation in a 2.6B model for minute-scale controllable 720p world modeling. |

## 2026-04

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-04-16 | Physical Intelligence | [π0.7](https://www.pi.website/download/pi07.pdf) | Trains a steerable generalist robot model with rich multimodal context, composing existing skills for new tasks and across embodiments. |
| 2026-04-15 | Ant Group / Robbyant | [LingBot-Map](https://arxiv.org/pdf/2604.14141) | Uses a geometric-context Transformer to aggregate video for streaming 3D reconstruction, supporting spatial memory and embodied localization. |
| 2026-04-14 | X Square Robot | [XRZero-G0](https://arxiv.org/html/2604.13001) | Records human demonstrations with a virtual reality interface, checks the recorded trajectories and tests how the ratio of human to robot demonstrations affects policy training. |
| 2026-04-08 | Tencent | [HY-Embodied 0.5](https://arxiv.org/pdf/2604.07430) | Trains multimodal foundation models for spatial, temporal, and embodied reasoning as cognitive components of physical-world agents. |

## 2026-03

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-03 (report release) | Microsoft | [Offload or Overload](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/03/Robotics_offloading.pdf) | Measures latency, memory, power, and networking trade-offs for complete mobile-manipulation workloads across onboard, edge, and cloud GPUs. |

## 2026-02

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-02-17 | NVIDIA | [DreamZero](https://arxiv.org/pdf/2602.15922) | Uses a pretrained video-diffusion backbone to jointly predict future video and robot actions, transferring dynamics priors to zero-shot task generalization. |
| 2026-02-13 | Alibaba DAMO | [RynnBrain](https://arxiv.org/pdf/2602.14979) | Unifies egocentric understanding, spatiotemporal localization, physical reasoning, and planning in an embodied foundation model, then adapts it to navigation, planning, or VLA tasks. |
| 2026-02-13 | Xiaomi | [Xiaomi-Robotics-0](https://arxiv.org/pdf/2602.12684) | Jointly pretrains on vision-language and cross-embodiment robot data, adapts to asynchronous action chunks during post-training, and aligns consecutive chunks to reduce waiting and jitter. |
| 2026-02-11 | AMAP CV Lab | [Abot-M0](https://arxiv.org/pdf/2602.11236) | Unifies six data sources into UniACT; action-manifold learning uses a DiT to predict clean continuous actions while combining semantic and geometric perception. |

## 2026-01

| Date | Company | Technical report | Technical focus |
|---|---|---|---|
| 2026-01-29 | Ant Group / Robbyant | [LingBot-VA](https://arxiv.org/pdf/2601.21998) | A mixture of Transformers jointly models video and actions, continually incorporates real observations, and overlaps action prediction with robot execution. |
| 2026-01-28 | Ant Group / Robbyant | [LingBot-World](https://arxiv.org/pdf/2601.20540) | Builds an interactive world simulator from video generation, supporting continuous scenes, persistent context, and real-time user control. |
| 2026-01-26 | Ant Group / Robbyant | [LingBot-VLA](https://arxiv.org/pdf/2601.18692) | Pretrains a generalist policy on roughly 20,000 hours of real data from multiple bimanual configurations, with a training framework designed for efficient adaptation. |
| 2026-01-25 | Ant Group / Robbyant | [LingBot-Depth](https://arxiv.org/pdf/2601.17895) | Treats depth-sensor gaps and errors as masked signals, using RGB context for depth completion and a real/simulated RGB-D data pipeline. |

## Sources and coverage

Report links lead to primary documents; official release evidence and inclusion decisions are recorded in [structured sources](../data/industry-news.json). Blogs and media are discovery aids, not substitutes for complete reports. Ordinary research papers remain in the paper catalog. Figure and Tesla have no qualifying report verified in this audit. Historical discovery updates are retained in [paper-updates.json](../data/paper-updates.json).

## Maintenance audit

- [2027-01-02](2027-01-02.md)
- [2027-01-01](2027-01-01.md)
- [2026-12-31](2026-12-31.md)
- [2026-12-30](2026-12-30.md)
- [2026-12-29](2026-12-29.md)
- [2026-12-28](2026-12-28.md)
- [2026-12-27](2026-12-27.md)
- [2026-12-26](2026-12-26.md)
- [2026-12-25](2026-12-25.md)
- [2026-12-23](2026-12-23.md)
- [2026-12-22](2026-12-22.md)
- [2026-12-21](2026-12-21.md)
- [2026-12-20](2026-12-20.md)
- [2026-12-19](2026-12-19.md)
- [2026-12-16](2026-12-16.md)
- [2026-12-15](2026-12-15.md)
- [2026-12-14](2026-12-14.md)
- [2026-12-13](2026-12-13.md)
- [2026-12-12](2026-12-12.md)
- [2026-12-11](2026-12-11.md)
- [2026-12-10](2026-12-10.md)
- [2026-12-09](2026-12-09.md)
- [2026-12-08](2026-12-08.md)
- [2026-12-07 initial import and subsequent updates](2026-12-07.md)
- [Three-board verification audit](../data/benchmark-audit.json)
- [Six resolved bibliography entries](../data/import-resolved.json)
