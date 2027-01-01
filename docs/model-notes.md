# Model Reading Notes

Each record separates methods, evaluation conditions, and interpretation limits. Sources include original abstracts, project pages, and explicitly identified paper tables; these notes do not claim independent reproduction.

[Model landscape](model-landscape-2026.md) · [Complete paper catalog](../README.md#papers)

## ZYT-MoBoT-0.5

[ZYT-MoBoT-0.5: A Generalist Robot Mobility System](https://arxiv.org/abs/2612.50262) · 2026-12-31 · Tables 1 to 3 and physical navigation trials · R2R, RxR, HM3D-OVON, RoboBench-MCQ, RoboBench-Planning

Combines a mobility agent that reasons about space while moving with an optional general-purpose planner for route decomposition and verification.

**Interpretation limits.** Table 2 mixes cited and re-evaluated systems. Flash and Lite are separate models. The navigation suite uses one camera view per step for the six rightmost columns.

- **vln-ce / MoBoT 0.5 Lite · R2R**: 78.9 Success (%); Primary · MoBoT 0.5 · R2R; primary-table-checked; paper date 2026-12-31. Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. [Original results](https://arxiv.org/html/2612.50262)
- **vln-ce / MoBoT 0.5 Flash · R2R**: 80.2 Success (%); Primary · MoBoT 0.5 · R2R; primary-table-checked; paper date 2026-12-31. Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. [Original results](https://arxiv.org/html/2612.50262)
- **vln-ce / MoBoT 0.5 Lite · RxR**: 79.1 Success (%); Primary · MoBoT 0.5 · RxR; primary-table-checked; paper date 2026-12-31. Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. [Original results](https://arxiv.org/html/2612.50262)
- **vln-ce / MoBoT 0.5 Flash · RxR**: 87.5 Success (%); Primary · MoBoT 0.5 · RxR; primary-table-checked; paper date 2026-12-31. Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. [Original results](https://arxiv.org/html/2612.50262)

[Source 1](https://zyt-aim.github.io/ZYT-MoBoT-0.5/) · [Source 2](https://arxiv.org/pdf/2612.50262) · [Source 3](https://arxiv.org/abs/2612.50262) · [Source 4](https://arxiv.org/html/2612.50262)

## RecoverScope

[RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](https://arxiv.org/abs/2612.49571) · 2026-12-31 · Tables I and II and physical tests · RoboCasa, LIBERO-Plus

Compiles recovery actions on development tasks and chooses which steps to repeat from the physical state after an execution failure.

**Interpretation limits.** The unseen-task comparisons use different task sets. Paired simulation seeds and Franka hardware trials measure distinct forms of transfer.


[Source 1](https://arxiv.org/html/2612.49571) · [Source 2](https://arxiv.org/abs/2612.49571)

## DexFacet

[DexFacet: Capability-Factored Learning for Long-Horizon Bimanual Dexterous Manipulation](https://arxiv.org/abs/2612.49599) · 2026-12-31 · Task decomposition and Table II · MuJoCo

Assigns each hand an intermediate goal, learns coordination from demonstrations and trains local reinforcement policies for difficult contacts.

**Interpretation limits.** The conditional success of one stage assumes earlier stages succeeded. End-to-end task completion requires all stages.


[Source 1](https://arxiv.org/html/2612.49599) · [Source 2](https://arxiv.org/abs/2612.49599) · [Source 3](https://aus.bot/research/dexfacet/)

## Budget-adaptive deployment

[A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision](https://arxiv.org/abs/2612.49644) · 2026-12-31 · Tables 4 to 9 · LIBERO, LIBERO-Plus

Allocates quantization precision according to action error and changes the runtime policy when memory budgets change.

**Interpretation limits.** Low-bit allocation affects language and action layers differently. Throughput and success depend on the device and model.


[Source 1](https://arxiv.org/html/2612.49644) · [Source 2](https://arxiv.org/abs/2612.49644)

## RoGE

[RoGE: Benchmarking Robot Adaptation in a Changing World](https://arxiv.org/abs/2612.49708) · 2026-12-31 · Tables 1 and 2 and adaptation evaluation · RoGE

Separates goal changes from environmental changes to measure when an agent must abandon part of an existing plan.

**Interpretation limits.** The oracle checks task design across 540 configurations. Its privileged information is unavailable to evaluated policies.


[Source 1](https://arxiv.org/html/2612.49708) · [Source 2](https://arxiv.org/abs/2612.49708)

## DexGenTransfer

[DexGenTransfer: Cross-Embodiment Dexterous Grasp Generation with Training-Free Interaction Adaptation](https://arxiv.org/abs/2612.49752) · 2026-12-31 · Tables 1 to 3 and physical transfer · SAPIEN

Generates a hand grasp from a partial point cloud and adapts it to another hand using semantic landmarks and contact refinement.

**Interpretation limits.** Physical deployment reaches 76% on the tested grasp set. The reported static metrics alone do not establish transfer.


[Source 1](https://arxiv.org/html/2612.49752) · [Source 2](https://arxiv.org/abs/2612.49752)

## TermiAgent-RSI

[Read, Act, Check: A Code-Writing Robot Agent with Task Knowledge from Human Demonstrations](https://arxiv.org/abs/2612.49828) · 2026-12-31 · Tables 1 and 2 · RoboCasa365

Builds task knowledge from simulator experience and checks progress while writing executable mobile manipulation code.

**Interpretation limits.** Test success is 1,398 of 1,500 attempts. The 34 seen tasks also supply development feedback. Unseen composites have separate results.

- **robocasa365 / TermiAgent-RSI**: 93.2 Success (%); Primary · TermiAgent-RSI · Household; primary-table-checked; paper date 2026-12-31. Checked Table 1. 30 trials each for 50 tasks. 1,398 successes over 1,500 attempts, including 448 of 480 unseen composites. [Original results](https://arxiv.org/html/2612.49828)

[Source 1](https://arxiv.org/html/2612.49828) · [Source 2](https://arxiv.org/abs/2612.49828)

## Simulation practice

[What Can a Robot Teach Itself in Simulation Between Real-World Trials?](https://arxiv.org/abs/2612.49850) · 2026-12-31 · Independent physical builds and matched ablations on three structures

Uses simulation between physical trials to design new building exercises, diagnose failed structures and revise the controller program.

**Interpretation limits.** Six independent development runs test transfer. The changed artifact is the program. The reruns cover a smaller selection of structures.


[Source 1](https://arxiv.org/html/2612.49850) · [Source 2](https://arxiv.org/abs/2612.49850)

## Midmotion

[Who Gets to Interrupt? A Measured-Latency Diagnostic Study of Simulated Audio-Visual Manipulation](https://arxiv.org/abs/2612.49881) · 2026-12-31 · Tables 1 and 2 and spoken intervention tests · LIBERO-OmniDuplex, ManiSkill3

Measures whether a controller can recognize an interruption and change its action while the instruction stream continues.

**Interpretation limits.** Speech generation, speaker holdout and system latency vary by suite. Hybrid operator speech is a separate condition.


[Source 1](https://arxiv.org/html/2612.49881) · [Source 2](https://arxiv.org/abs/2612.49881)

## Auto-Adapter

[Auto-Adapter: Physics-in-the-Loop Robot Driver Synthesis for Embodied LLM Agents](https://arxiv.org/abs/2612.49914) · 2026-12-31 · Robot interface and execution comparisons · MuJoCo

Generates driver code for robot models and tests the interface by executing physical simulation checks.

**Interpretation limits.** Ten driver artifacts cover a finite set of joint conventions. Simulated reach and pick tests do not establish hardware compatibility.


[Source 1](https://arxiv.org/html/2612.49914) · [Source 2](https://arxiv.org/abs/2612.49914)

## Consequence-grounded actions

[From Actions to Consequences: Consequence-Grounded Action Latents with Test-Time Alignment for Robot Policies](https://arxiv.org/abs/2612.49918) · 2026-12-31 · Tables 1 and 2 · LIBERO

Encodes actions by their physical consequences and corrects mismatches between commanded and realized changes at deployment.

**Interpretation limits.** The controller-perturbed comparison and standard four-suite evaluation use different transition dynamics.


[Source 1](https://arxiv.org/html/2612.49918) · [Source 2](https://arxiv.org/abs/2612.49918)

## InsertHarness

[InsertHarness: Active Contact Sensing and Seating Verification for Peg-in-Hole Assembly with a Frozen Robot-Use Agent](https://arxiv.org/abs/2612.49932) · 2026-12-31 · Tables I to V · MuJoCo

Gives a frozen agent contact probes to choose a recovery direction and a seating check before it declares insertion complete.

**Interpretation limits.** A probe costs physical steps. The available contact feedback and stopping test constrain the comparison.


[Source 1](https://arxiv.org/html/2612.49932) · [Source 2](https://arxiv.org/abs/2612.49932)

## KineBridge-WAM

[KineBridge-WAM: Bridging 3D Scene Geometry with Robot Actions via Kinematic 3D Velocity for Occlusion-Robust World Action Models](https://arxiv.org/abs/2612.49933) · 2026-12-31 · Tables 1 and 2 test LIBERO-Occ with and without a wrist camera and RoboTwin under clean and randomized evaluation. Table 3 isolates training components.

Aligns visual depth and action features through a scene-action bridge and forward kinematics during training. Deployment uses the action branch alone.

**Interpretation limits.** Wrist images change LIBERO-Occ success from 66.40% to 84.55%. These are two sensor conditions, independent of the geometry training objective.

- **libero-occ / KineBridge-WAM · No wrist camera**: 66.4 Success (%); Primary · KineBridge-WAM · No wrist camera; primary-table-checked; paper date 2026-12-31. Checked Table 1. Spatial, Goal, Object and LIBERO-10 in the source. Wrist-camera availability is fixed per row. Sensor input recorded per condition. [Original results](https://arxiv.org/html/2612.49933)
- **libero-occ / KineBridge-WAM · Wrist camera**: 84.55 Success (%); Primary · KineBridge-WAM · Wrist camera; primary-table-checked; paper date 2026-12-31. Checked Table 1. Spatial, Goal, Object and LIBERO-10 in the source. Wrist-camera availability is fixed per row. Sensor input recorded per condition. [Original results](https://arxiv.org/html/2612.49933)
- **robotwin / KineBridge-WAM**: 92.73 Success (%); Primary · KineBridge-WAM; primary-table-checked; paper date 2026-12-31. Checked Table 2. Action-only inference. The visual-depth pathway supports training. [Original results](https://arxiv.org/html/2612.49933)

[Source 1](https://arxiv.org/html/2612.49933) · [Source 2](https://arxiv.org/abs/2612.49933)

## DOTS

[DOTS: Demonstration-Guided Humanoid Obstacle Course Traversal from Single-Obstacle Motions](https://arxiv.org/abs/2612.49972) · 2026-12-31 · Obstacle traversal and observation ablations

Uses short human demonstrations to learn individual obstacle maneuvers that a humanoid can connect into a course.

**Interpretation limits.** The reported courses are built from demonstrated maneuvers. Their joint execution tests transitions as well as individual tracking.


[Source 1](https://arxiv.org/html/2612.49972) · [Source 2](https://arxiv.org/abs/2612.49972) · [Source 3](https://dots-humanoid.pages.dev/)

## OnCue

[Remember What Matters: On-Demand Memory for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.49986) · 2026-12-31 · Tables 1 and 2 · RMBench, RoboTwin-MeM

Retrieves task-relevant observations on demand to recover information missing from the current view.

**Interpretation limits.** The benchmarks use nine and six tasks respectively, each with 100 trials. Their averages use different denominators.

- **rmbench / OnCue**: 84 Success (%); Primary · OnCue · History; primary-table-checked; paper date 2026-12-31. Checked Table 1. Nine tasks and 100 trials per task. [Original results](https://arxiv.org/html/2612.49986)

[Source 1](https://arxiv.org/html/2612.49986) · [Source 2](https://arxiv.org/abs/2612.49986)

## MemoWrist

[MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera](https://arxiv.org/abs/2612.49995) · 2026-12-31 · Tables 1 and 2 and physical manipulation · LIBERO-RAND

Maintains spatial context across wrist-camera views so a policy can act on objects that have moved out of the current frame.

**Interpretation limits.** The hardware study covers 30 unseen layouts. The five-seed LIBERO-RAND comparison has its own randomized object placements.

- **libero-rand / MemoWrist · Easy**: 96.8 Success (%); Primary · MemoWrist · Easy; primary-table-checked; paper date 2026-12-31. Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. [Original results](https://arxiv.org/html/2612.49995)
- **libero-rand / MemoWrist · Hard**: 85.2 Success (%); Primary · MemoWrist · Hard; primary-table-checked; paper date 2026-12-31. Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. [Original results](https://arxiv.org/html/2612.49995)
- **libero-rand / MemoWrist · Unchanged**: 97.2 Success (%); Primary · MemoWrist · Unchanged; primary-table-checked; paper date 2026-12-31. Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. [Original results](https://arxiv.org/html/2612.49995)
- **libero-rand / MemoWrist · Floor height**: 86.2 Success (%); Primary · MemoWrist · Floor height; primary-table-checked; paper date 2026-12-31. Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. [Original results](https://arxiv.org/html/2612.49995)

[Source 1](https://arxiv.org/html/2612.49995) · [Source 2](https://arxiv.org/abs/2612.49995) · [Source 3](https://memowrist.github.io)

## StickRUA

[StickRUA: From Mind to Humanoid Motion with Stick Figures](https://arxiv.org/abs/2612.50021) · 2026-12-31 · Tables 1 to 3, simulated Unitree G1 in MuJoCo and physical AGIBOT X2.

Programs synchronized head, pelvis, wrist and ankle trajectories from onboard observations. StickMimic tracks the motion, and the agent observes the outcome before writing the next stage.

**Interpretation limits.** Each of six simulation categories includes 30 tasks and five attempts per task. Simulation success is 91.9%, compared with 83.1% on physical hardware.


[Source 1](https://arxiv.org/html/2612.50021) · [Source 2](https://arxiv.org/abs/2612.50021) · [Source 3](https://stickrua.github.io)

## OccluAfford

[OccluAfford: Structure-Aware Affordance Learning for Deformable Object Manipulation under Self-Occlusion](https://arxiv.org/abs/2612.50029) · 2026-12-31 · Tables I and II · Isaac Sim

Uses object structure to localize a second grasp when the first manipulation changes the visible geometry.

**Interpretation limits.** Localization accuracy and completion on a physical object are separate tests of the grasp proposal.


[Source 1](https://arxiv.org/html/2612.50029) · [Source 2](https://arxiv.org/abs/2612.50029) · [Source 3](https://occluafford.github.io)

## ConCap

[ConCap: Constraint- and Capability-Aware Brain-Cerebellum Collaboration for Robotic Manipulation](https://arxiv.org/abs/2612.50045) · 2026-12-31 · Tables 1 and 2 · LIBERO, LIBERO-PRO, RoboCasa365

Passes subtask constraints and successor requirements to a skill controller and uses its capabilities to guide planning.

**Interpretation limits.** ConCap uses initial states 20 to 29. Published comparisons differ in skill access, task-specific memory and policy checkpoint.

- **robocasa365 / ConCap**: 93.8 Success (%); Primary · ConCap · Household; primary-table-checked; paper date 2026-12-31. Checked Table 1b. Initial states 20 to 29. Atomic, seen and unseen composite tasks. The comparison rows use other settings. [Original results](https://arxiv.org/html/2612.50045)

[Source 1](https://arxiv.org/html/2612.50045) · [Source 2](https://arxiv.org/abs/2612.50045)

## RoboLesson

[RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](https://arxiv.org/abs/2612.50057) · 2026-12-31 · Tables 2 to 5, three training rounds, 104 R2R-CE episodes and 160 VIGIL episodes.

Diagnoses weaknesses, generates targeted practice and updates the model before independent re-evaluation.

**Interpretation limits.** The practice distribution evolves across rounds. External transfer and success on generated tasks have different evaluation populations.


[Source 1](https://arxiv.org/html/2612.50057) · [Source 2](https://arxiv.org/abs/2612.50057)

## DexTactile-Harness

[DexTactile-Harness: Visuotactile In-Context Learning for Dexterous Manipulation](https://arxiv.org/abs/2612.50100) · 2026-12-31 · Tables 1 to 4 · Bench2Dex, DexJoCo2

Extracts stage-specific interpretations of synchronized visual and tactile demonstrations for an online agent to consult during execution.

**Interpretation limits.** Bench2Dex reports both a 78-episode matched subset and 130 total attempts. The eleven selected DexJoCo2 tasks have different sensors.

- **bench2dex / DexTactile-Harness · All**: 88.5 Success (%); Primary · DexTactile · All; primary-table-checked; paper date 2026-12-31. Checked Table 3. 115 successes over 130 attempts. Standard step budget, visual and tactile demonstrations. [Original results](https://arxiv.org/html/2612.50100)
- **bench2dex / DexTactile-Harness · Matched**: 88.5 Success (%); Primary · DexTactile · Matched; primary-table-checked; paper date 2026-12-31. Checked Table 3. 69 successes over 78 matched attempts. Standard step budget, visual and tactile demonstrations. [Original results](https://arxiv.org/html/2612.50100)
- **dexjoco2-subset / DexTactile-Harness**: 90.5 Success (%); Primary · DexTactile · Contact subset; primary-table-checked; paper date 2026-12-31. Checked Table 4. 199 successes over 220 episodes under the same step budget as visual guidance. [Original results](https://arxiv.org/html/2612.50100)

[Source 1](https://arxiv.org/html/2612.50100) · [Source 2](https://arxiv.org/abs/2612.50100)

## EchoLoco

[EchoLoco: Adapting Kinematic Motion Planners to Pre-Trained Humanoid Whole-Body Controllers](https://arxiv.org/abs/2612.50194) · 2026-12-31 · Tables I and II · MuJoCo

Adapts a kinematic motion planner to a pretrained whole-body tracker using feedback about what the body actually executed.

**Interpretation limits.** The three tracking controllers have different dynamics. Drift relative to open-loop motion is measured under the tested trackers.


[Source 1](https://arxiv.org/html/2612.50194) · [Source 2](https://arxiv.org/abs/2612.50194)

## Conditional motion families

[Beyond Task Routing: Conditional Feasible Motion Families for Humanoid Locomotion](https://arxiv.org/abs/2612.50214) · 2026-12-31 · Tables I and II · Isaac Lab

Selects feasible body motions for the current route and reasons about stability after the next foot contact.

**Interpretation limits.** Route completion depends on the body and terrain. A feasible swing trajectory alone does not establish stable landing.


[Source 1](https://arxiv.org/html/2612.50214) · [Source 2](https://arxiv.org/abs/2612.50214)

## KalmanAgent

[KalmanAgent: Prediction and Update for Autonomous Dynamic Robotic Manipulation](https://arxiv.org/abs/2612.50234) · 2026-12-31 · Tables I and II and hardware experiment · MuJoCo

Alternates predictions and observation updates so the agent can decide when to inspect a moving target again.

**Interpretation limits.** The physical demonstration uses a quadruped manipulator. The simulation comparisons vary both model and reasoning budget.


[Source 1](https://arxiv.org/html/2612.50234) · [Source 2](https://arxiv.org/abs/2612.50234)

## ARMS

[ARMS: Alarm-triggered Routing with Matched Supervision for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2612.50263) · 2026-12-31 · Tables 1 and 2 · RoboCasa365, LIBERO-PRO

Triggers a recovery step on an alarm and trains routing decisions at the resulting state where the selected policy must resume control.

**Interpretation limits.** The RoboCasa pair uses GR00T N1.5 with π0.5. LIBERO-Pro uses π0 with π0.5 and a different episode budget.

- **libero-pro / ARMS**: 58.7 Success (%); Primary · ARMS · Five perturbations; primary-table-checked; paper date 2026-12-31. Checked Table 1. Routes between π0 and π0.5. Pooled 2,000 episodes, 400 per perturbation. [Original results](https://arxiv.org/html/2612.50263)
- **robocasa365 / ARMS**: 52.44 Success (%); Primary · ARMS · Household; primary-table-checked; paper date 2026-12-31. Checked Table 1. 50 seeds per task across 2,500 episodes. Routing between GR00T N1.5 and π0.5. [Original results](https://arxiv.org/html/2612.50263)

[Source 1](https://arxiv.org/html/2612.50263) · [Source 2](https://arxiv.org/abs/2612.50263)

## DUO

[DUO: Doubling Dexterity with Double the DoFs](https://arxiv.org/abs/2612.50302) · 2026-12-31 · In-hand manipulation and grasp stability with the DUO mechanism

Expands parallel-gripper dexterity with additional actuated degrees of freedom and couples grip force with position control.

**Interpretation limits.** Object reorientation and grasp stability are hardware outcomes. The controller relies on the proposed gripper.


[Source 1](https://arxiv.org/html/2612.50302) · [Source 2](https://arxiv.org/abs/2612.50302) · [Source 3](https://duo-gripper.github.io)

## Robometrics

[Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots](https://arxiv.org/abs/2612.50307) · 2026-12-31 · Section 3 and benchmark evaluation · Robometrics

Tests a simulated humanoid on developmental tasks with demonstrations and interactions in its own scene.

**Interpretation limits.** The suite has 150 tasks. Real-time evaluation in simulation cannot establish performance on a physical humanoid.


[Source 1](https://arxiv.org/html/2612.50307) · [Source 2](https://arxiv.org/abs/2612.50307)

## L²WAM

[L²WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation](https://arxiv.org/abs/2612.50474) · 2026-12-31 · Table 1 uses 500 rollouts per suite, including the two-block, four-loop variant. Table 2 tests recovery after mid-grasp object changes.

Predicts future visual features once per cycle and iterates a shared action transformer over cached keys and values. Replanning reuses the unexecuted motion after state alignment.

**Interpretation limits.** One unified checkpoint covers four suites. Loop count, warm-start noise and denoising steps change latency. Recovery uses a separate disturbance test.

- **libero / L²WAM · Four loops**: 96 Success (%); Primary · L²WAM · Four loops; primary-table-checked; paper date 2026-12-31. Checked Table 1. Two blocks, four loops, warm start 0.75 and noise 0.2. One checkpoint and 500 rollouts per suite. [Original results](https://arxiv.org/html/2612.50474)

[Source 1](https://arxiv.org/html/2612.50474) · [Source 2](https://arxiv.org/abs/2612.50474) · [Source 3](https://llwam.github.io)

## Touch selection

[Where to Touch to Grasp a Partially Occluded Part: Touching Where the Grasp Success Probability Rises Most](https://arxiv.org/abs/2612.50477) · 2026-12-31 · Tables I and II and physical grasping trials · MuJoCo

Selects where to probe a partly hidden object with one finger before committing to a grasp.

**Interpretation limits.** The sensor gives local height evidence. Confusing the container with the object can produce a plausible but incorrect grasp.


[Source 1](https://arxiv.org/html/2612.50477) · [Source 2](https://arxiv.org/abs/2612.50477)

## FlowTether

[FlowTether: Online Policy Distillation for Flow-Matching Vision-Language-Action Models under Nested Drift](https://arxiv.org/abs/2612.50536) · 2026-12-31 · Tables 1 to 3 · LIBERO, CALVIN

Distills a flow-based controller online through two scales of continuous supervision and regulates which rollout states supply updates.

**Interpretation limits.** Autonomous tests omit the teacher. The 0.24B and 0.45B students train different numbers of parameters. CALVIN uses completed sequence length.

- **libero / FlowTether · 0.24B**: 94.6 Success (%); Primary · FlowTether · Student size; primary-table-checked; paper date 2026-12-31. Checked Table 1. SmolVLA student with 37M trainable parameters. No teacher intervention during evaluation. [Original results](https://arxiv.org/html/2612.50536)
- **libero / FlowTether · 0.45B**: 97.3 Success (%); Primary · FlowTether · Student size; primary-table-checked; paper date 2026-12-31. Checked Table 1. SmolVLA student with 100M trainable parameters. No teacher intervention during evaluation. [Original results](https://arxiv.org/html/2612.50536)

[Source 1](https://arxiv.org/html/2612.50536) · [Source 2](https://arxiv.org/abs/2612.50536)

## SnakeVLA

[SnakeVLA: A Vision-Language-Action Model for Snake Robots](https://arxiv.org/abs/2612.50583) · 2026-12-31 · Tables I to IV · RubbleRoom, MuJoCo

Learns language-conditioned navigation from the low camera viewpoint of a snake robot and transfers the simulation policy to hardware.

**Interpretation limits.** Navigation errors in RubbleRoom and zero-shot physical trials measure different environments.


[Source 1](https://arxiv.org/html/2612.50583) · [Source 2](https://arxiv.org/abs/2612.50583) · [Source 3](https://snakevla.github.io/)

## π0.5 on Arc Pro B70

[Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes](https://arxiv.org/abs/2612.50598) · 2026-12-31 · Table III uses 500 trials per suite and timing setting. Table IV reports individual LIBERO-10 task counts.

Combines graph replay and fused operations to serve a manipulation policy on a single Intel GPU.

**Interpretation limits.** The 52.8 ms median uses ten denoising steps and BF16. A two-frame student changes the model and requires a separate comparison.

- **libero / π0.5 · B70 · Fine-tuned**: 96.1 Success (%); Primary · B70 · 0 ms; primary-table-checked; paper date 2026-12-31. Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 0 ms setting. The published LeRobot row uses a sibling checkpoint. [Original results](https://arxiv.org/html/2612.50598)
- **libero / π0.5 · B70 · Fine-tuned**: 97 Success (%); Primary · B70 · 100 ms; primary-table-checked; paper date 2026-12-31. Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 100 ms setting. The published LeRobot row uses a sibling checkpoint. [Original results](https://arxiv.org/html/2612.50598)
- **libero / π0.5 · B70 · FoldQuant W4A4**: 97.2 Success (%); Primary · B70 · 0 ms; primary-table-checked; paper date 2026-12-31. Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 0 ms setting. The published LeRobot row uses a sibling checkpoint. [Original results](https://arxiv.org/html/2612.50598)
- **libero / π0.5 · B70 · FoldQuant W4A4**: 98.2 Success (%); Primary · B70 · 100 ms; primary-table-checked; paper date 2026-12-31. Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 100 ms setting. The published LeRobot row uses a sibling checkpoint. [Original results](https://arxiv.org/html/2612.50598)
- **libero / π0.5 · B70 · W4A4 + W2A8**: 98.1 Success (%); Primary · B70 · 0 ms; primary-table-checked; paper date 2026-12-31. Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 0 ms setting. The published LeRobot row uses a sibling checkpoint. [Original results](https://arxiv.org/html/2612.50598)
- **libero / π0.5 · B70 · W4A4 + W2A8**: 97.3 Success (%); Primary · B70 · 100 ms; primary-table-checked; paper date 2026-12-31. Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 100 ms setting. The published LeRobot row uses a sibling checkpoint. [Original results](https://arxiv.org/html/2612.50598)

[Source 1](https://arxiv.org/html/2612.50598) · [Source 2](https://arxiv.org/abs/2612.50598)

## SafeRuna

[SafeRuna: A Benchmark for Safe Robot Motion Execution under Dynamic Human Intrusions](https://arxiv.org/abs/2612.50642) · 2026-12-31 · Section 4 and Tables 1 to 4 · SafeRuna, MuJoCo

Tests whether a humanoid can preserve prescribed motion as people enter its path or spatial restrictions change.

**Interpretation limits.** Safety and reference tracking are measured separately across four conditions. The tests use simulated human motion.


[Source 1](https://arxiv.org/html/2612.50642) · [Source 2](https://arxiv.org/abs/2612.50642)

## TaskJev

[TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents](https://arxiv.org/abs/2612.50648) · 2026-12-31 · Table I and Sections IV-A and IV-B · AgiBot IL, RoboReward, REASSEMBLE, RoboVoLo, LIBERO-10, RoboCerebra

Maintains a streaming score over visual history to decide whether to continue a skill, advance a subgoal or intervene after failure.

**Interpretation limits.** The physical result on an AgileX Piper arm is a relative change against periodic monitoring. The simulations use different task sequences.


[Source 1](https://arxiv.org/html/2612.50648) · [Source 2](https://arxiv.org/abs/2612.50648)

## RoboMME-Tempo

[RoboMME-Tempo: Benchmarking and Mitigating Temporal Shortcuts in Robotic Memory](https://arxiv.org/abs/2612.50651) · 2026-12-31 · Table 2 evaluates changes to waiting, speed and stuttering. Table 3 compares the time-decoupled state graph with time-indexed memory on π0.5.

Changes execution timing while preserving event order and tests whether a visual state graph can replace time-indexed memory.

**Interpretation limits.** The timing study uses 320 base episodes across 17 conditions. The standard RoboMME comparison uses 800 episodes. The two means are distinct.

- **robomme-tempo / TDSG**: 64.39 Success (%); Primary · RoboMME-Tempo · Matched backbone; primary-table-checked; paper date 2026-12-31. Checked Table 3a. π0.5 backbone with timing changes, 320 base episodes and 17 conditions. [Original results](https://arxiv.org/html/2612.50651)
- **robomme / TDSG · Standard**: 67.13 Success (%); Primary · RoboMME-Tempo · Standard; primary-table-checked; paper date 2026-12-31. Checked Table 3a. Standard timing with π0.5. The paired gain uses 799 episodes, distinct from this mean. [Original results](https://arxiv.org/html/2612.50651)
- **robomme-tempo / FrameSamp+Modul**: 31.86 Success (%); Primary · RoboMME-Tempo · Matched backbone; primary-table-checked; paper date 2026-12-31. Checked Table 3a. π0.5 backbone with timing changes, 320 base episodes and 17 conditions. [Original results](https://arxiv.org/html/2612.50651)
- **robomme / FrameSamp+Modul · Standard**: 46.38 Success (%); Primary · RoboMME-Tempo · Standard; primary-table-checked; paper date 2026-12-31. Checked Table 3a. Standard timing with π0.5. The paired gain uses 799 episodes, distinct from this mean. [Original results](https://arxiv.org/html/2612.50651)

[Source 1](https://arxiv.org/html/2612.50651) · [Source 2](https://arxiv.org/abs/2612.50651)

## StateKV

[StateKV: Visibility-Aware KV Cache Management for Vision-Language-Action Policies](https://arxiv.org/abs/2612.50662) · 2026-12-31 · Section 4.2 and Tables 1 to 2 · RoboMME

Keeps visual keys from before occlusion and updates a bounded cache when an object becomes visible again.

**Interpretation limits.** The main result allows 512 active slots. The 128-slot and 300-step wait experiments change memory or timing conditions.

- **robomme / StateKV · 512 slots**: 56.9 Success (%); Primary · StateKV · Active memory; primary-table-checked; paper date 2026-12-31. Checked Table 2. 512 active memory slots, 16 tasks and 50 trials per task. [Original results](https://arxiv.org/html/2612.50662)

[Source 1](https://arxiv.org/html/2612.50662) · [Source 2](https://arxiv.org/abs/2612.50662)

## PoseAdapt

[PoseAdapt: Pose-Conditioned Action Policy Learning with Test-Time Adaptation for Robotic Manipulation](https://arxiv.org/abs/2612.50682) · 2026-12-31 · Tables I and II and hardware tests · MetaWorld, DexArt

Conditions action prediction on the relative pose of the robot and its target and adapts at test time to changed configurations.

**Interpretation limits.** MetaWorld uses scripted demonstrations while DexArt uses an expert policy. Their different data sources complicate direct transfer comparisons.


[Source 1](https://arxiv.org/html/2612.50682) · [Source 2](https://arxiv.org/abs/2612.50682) · [Source 3](https://cnjianliu.github.io/PoseAdapt/)

## GraspProg

[Old Ideas, New Authors: Agent-Tuned Grasp Programs Rival Learned Models](https://arxiv.org/abs/2612.50692) · 2026-12-31 · Table I and simulated grasp comparisons · Isaac Sim

Uses a coding agent to tune geometry-based grasp programs and tests the resulting heuristics against learned methods.

**Interpretation limits.** Program development consumes search effort. Shape fitting and executed grasp success have separate metrics.


[Source 1](https://arxiv.org/html/2612.50692) · [Source 2](https://arxiv.org/abs/2612.50692) · [Source 3](https://rpm-lab-umn.github.io/graspprog/)

## NYU-FrodoBots-27K

[NYU-FrodoBots-27K: A Large-Scale Dataset and Benchmark for Critical Events in Sidewalk Navigation](https://arxiv.org/abs/2612.50803) · 2026-12-31 · Sections 3 and 4 · NYU-FrodoBots-27K

Aligns video, commands and robot states with human-verified critical events to evaluate early warning during sidewalk navigation.

**Interpretation limits.** A frozen-feature probe reaches 0.73 AUROC one second before flips on held-out robots. This does not measure avoided incidents.


[Source 1](https://arxiv.org/html/2612.50803) · [Source 2](https://arxiv.org/abs/2612.50803) · [Source 3](https://ai4ce.github.io/NYU-FrodoBots-27K)

## AutoStriking

[AutoStriking: Agile and Autonomous Robot Tennis with Onboard Perception](https://arxiv.org/abs/2612.50881) · 2026-12-31 · Tables 1 and 2 and physical rallies · MuJoCo

Coordinates base motion with swing timing to intercept a moving ball and direct its return.

**Interpretation limits.** Per-shot return rates and rally length depend on ball delivery and the displacement required before each strike.


[Source 1](https://arxiv.org/html/2612.50881) · [Source 2](https://arxiv.org/abs/2612.50881)

## Visual place recognition audit

[Test-Batch Leakage in Cross-Image Visual Place Recognition: Implications for Benchmarking and Robotic Localisation](https://arxiv.org/abs/2612.49549) · 2026-12-31 · Tables I and II · AmsterTime

Shuffles query batches to test whether visual place recognition gains depend on the original order of the test data.

**Interpretation limits.** The audit separates route context from cross-query leakage. Reported recall changes depend on model and dataset.


[Source 1](https://arxiv.org/html/2612.49549) · [Source 2](https://arxiv.org/abs/2612.49549)

## CellRUA

[CellRUA: A shared runtime for industrial robot-use agents](https://arxiv.org/abs/2612.47752) · 2026-12-30 · Tables 1 to 4 · MuJoCo

Coordinates dispatch, optional calibration and the acceptance of operation reports across a shared three-arm production line.

**Interpretation limits.** Rollout scheduling delivers 1,250 of 1,728 parts on time across 144 boards. A queue-aware trigger removes 39 calibrations at that output. These are simulated deadlines.


[Source 1](https://arxiv.org/html/2612.47752) · [Source 2](https://arxiv.org/abs/2612.47752)

## Reflex-RUA

[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/abs/2612.47935) · 2026-12-30 · Tables 1 and 2 · RoboDojo

Routes routine motion to a fast world action policy and difficult steps to a slower planner that specifies spatial waypoints. Execution feedback helps revise the interface.

**Interpretation limits.** Turbo and Flash trade success against cost. The four-category evaluation excludes Open and covers 34 tasks. The five-category result covers 42 tasks.

- **robodojo / Reflex-RUA-Turbo**: 85.3 Task progress score; Primary · Reflex-RUA · 34 tasks excluding Open; primary-table-checked; paper date 2026-12-30. Full success rate: 81.8%. Checked Table 1. Agent and world action model. 34 tasks excluding Open. Progress and terminal success are reported separately. [Original results](https://arxiv.org/html/2612.47935)
- **robodojo / Reflex-RUA-Turbo**: 83.5 Task progress score; Primary · Reflex-RUA · 42 tasks including Open; primary-table-checked; paper date 2026-12-30. Full success rate: 80.1%. Checked Table 1. Agent and world action model. 42 tasks including Open. Progress and terminal success are reported separately. [Original results](https://arxiv.org/html/2612.47935)
- **robodojo / Reflex-RUA-Flash**: 79 Task progress score; Primary · Reflex-RUA · 34 tasks excluding Open; primary-table-checked; paper date 2026-12-30. Full success rate: 72.5%. Checked Table 1. Agent and world action model. 34 tasks excluding Open. Progress and terminal success are reported separately. [Original results](https://arxiv.org/html/2612.47935)
- **robodojo / Reflex-RUA-Flash**: 77.6 Task progress score; Primary · Reflex-RUA · 42 tasks including Open; primary-table-checked; paper date 2026-12-30. Full success rate: 71.5%. Checked Table 1. Agent and world action model. 42 tasks including Open. Progress and terminal success are reported separately. [Original results](https://arxiv.org/html/2612.47935)

[Source 1](https://arxiv.org/html/2612.47935) · [Source 2](https://arxiv.org/abs/2612.47935)

## PhaseRUA

[Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents](https://arxiv.org/abs/2612.48877) · 2026-12-30 · Tables I to III · LIBERO-PRO

Assigns decisions by execution phase so a language model intervenes at transitions while the robot continues routine control locally.

**Interpretation limits.** The comparison covers 120 attempts per method. One additional success accompanies a fall in mean episode time from 655 to 461 seconds.

- **libero-pro / PhaseRUA**: 94.17 Success (%); Primary · PhaseRUA · 120 trials; primary-table-checked; paper date 2026-12-30. Checked Table I. 113 successes over 120 episodes. Mean time across all trials was 461 seconds. [Original results](https://arxiv.org/html/2612.48877)
- **libero-pro / Robo-Harness K1**: 93.33 Success (%); Primary · PhaseRUA · 120 trials; primary-table-checked; paper date 2026-12-30. Checked Table I. 112 successes over 120 episodes. Mean time across all trials was 655 seconds. [Original results](https://arxiv.org/html/2612.48877)

[Source 1](https://arxiv.org/html/2612.48877) · [Source 2](https://arxiv.org/abs/2612.48877)

## RoboDB

[RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations](https://arxiv.org/abs/2612.48582) · 2026-12-30 · Demonstration retrieval and evaluation sections · RoboDojo, RoboTwin

Retrieves examples from an online demonstration collection to condition in-context robot control without task-specific optimization.

**Interpretation limits.** On a physical SO-101, the authors report a change from 47% to 67% success. The progress score is a separate outcome.


[Source 1](https://arxiv.org/html/2612.48582) · [Source 2](https://arxiv.org/abs/2612.48582)

## Second Nature

[Second Nature: Consolidating Experience and Reasoning into the Habits of a Robot-Use Agent](https://arxiv.org/abs/2612.47702) · 2026-12-30 · Tables 1 to 4 · LIBERO, LIBERO-Plus, LIBERO-Pro, RoboDojo

Consolidates action decisions from deliberate practice into a faster response mode and studies when changing goals still require reasoning.

**Interpretation limits.** Table 2 separates held-out scenes, perturbations, Long and counterfactual goals. Removing deliberation can preserve familiar skills while weakening response to a changed goal.

- **libero / Second Nature · D0**: 83.7 Success (%); Primary · Second Nature · Held-out scenes; primary-table-checked; paper date 2026-12-30. Checked Table 2. 600 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero-plus / Second Nature · D0**: 64.5 Success (%); Primary · Second Nature · Plus; primary-table-checked; paper date 2026-12-30. Checked Table 2. 560 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero-pro / Second Nature · D0**: 62.7 Success (%); Primary · Second Nature · Pro; primary-table-checked; paper date 2026-12-30. Checked Table 2. 300 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero / Second Nature · D0**: 51 Success (%); Primary · Second Nature · Long only; primary-table-checked; paper date 2026-12-30. Checked Table 2. 100 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero / Second Nature · D0**: 48 Success (%); Primary · Second Nature · Counterfactual goals; primary-table-checked; paper date 2026-12-30. Checked Table 2. 200 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero / Second Nature · OPD-R-avg**: 84.7 Success (%); Primary · Second Nature · Held-out scenes; primary-table-checked; paper date 2026-12-30. Checked Table 2. 600 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero-plus / Second Nature · OPD-R-avg**: 65.8 Success (%); Primary · Second Nature · Plus; primary-table-checked; paper date 2026-12-30. Checked Table 2. 560 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero-pro / Second Nature · OPD-R-avg**: 51.1 Success (%); Primary · Second Nature · Pro; primary-table-checked; paper date 2026-12-30. Checked Table 2. 300 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero / Second Nature · OPD-R-avg**: 10.3 Success (%); Primary · Second Nature · Long only; primary-table-checked; paper date 2026-12-30. Checked Table 2. 100 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)
- **libero / Second Nature · OPD-R-avg**: 33.5 Success (%); Primary · Second Nature · Counterfactual goals; primary-table-checked; paper date 2026-12-30. Checked Table 2. 200 episodes. D0 uses full reasoning. OPD-R-avg includes replay. [Original results](https://arxiv.org/html/2612.47702)

[Source 1](https://arxiv.org/html/2612.47702) · [Source 2](https://arxiv.org/abs/2612.47702)

## AirDive

[AirDive: Selective Corrections for Frozen Robot Policies](https://arxiv.org/abs/2612.47757) · 2026-12-30 · Table 2 and controller analysis · LIBERO, LIBERO-PRO, LIBERO-90, LIBERO-Plus, RoboTwin 2.0, RoboCasa365, RoboDojo

Tests where a task-specific correction to a frozen controller improves a rollout and where it interferes with an otherwise successful action.

**Interpretation limits.** All RoboTwin starts informed development. On the 800 paired perturbation starts the difference is a single success.

- **libero / AirDive**: 95.25 Success (%); Primary · AirDive · Base; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. Base split. [Original results](https://arxiv.org/html/2612.47757)
- **libero-pro / AirDive**: 80.75 Success (%); Primary · AirDive · Shared starts; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. One more success than the comparison system on 800 shared starts. [Original results](https://arxiv.org/html/2612.47757)
- **libero / AirDive**: 92.22 Success (%); Primary · AirDive · LIBERO-90; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. Only one start per task. [Original results](https://arxiv.org/html/2612.47757)
- **libero-plus / AirDive**: 94.18 Success (%); Primary · AirDive · Plus; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. Perturbation suite. [Original results](https://arxiv.org/html/2612.47757)
- **robodojo / AirDive**: 62.29 Success (%); Primary · AirDive · Five abilities; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. RGB-D task-specific controllers on five abilities. [Original results](https://arxiv.org/html/2612.47757)
- **robotwin / AirDive**: 75.2 Success (%); Primary · AirDive · Randomized only; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. All randomized starts informed development. [Original results](https://arxiv.org/html/2612.47757)
- **robocasa365 / AirDive**: 68.89 Success (%); Primary · AirDive · Atomic; primary-table-checked; paper date 2026-12-30. Checked Table 2. Task-specific controllers. Atomic task setting. [Original results](https://arxiv.org/html/2612.47757)

[Source 1](https://arxiv.org/html/2612.47757) · [Source 2](https://arxiv.org/abs/2612.47757) · [Source 3](https://modaxiansheng.github.io/AirDive/)

## VisionCoder

[VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code](https://arxiv.org/abs/2612.48731) · 2026-12-30 · Simulation construction, transfer evaluation and Table 5 · VisionCoder-Sim, RoboTwin, RoboDojo, RoboCasa365

Uses programs that act on interactive objects and receive physical feedback to train a reasoning model for robot control.

**Interpretation limits.** The simulator contains 6,311 objects across 1,309 categories. Downstream gains depend on the benchmark and the reward used during training.


[Source 1](https://arxiv.org/html/2612.48731) · [Source 2](https://arxiv.org/abs/2612.48731)

## RoboMurphy

[RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](https://arxiv.org/abs/2612.47970) · 2026-12-30 · Tables 1 and 2 and full-suite evaluation · RoboMurphy, Isaac Sim

Pairs tabletop scenes with physical traps to test whether a robot detects a failure, explains its cause and recovers without restarting.

**Interpretation limits.** Only four evaluated models cover all 101 tasks. Their mean success falls from 64.4% with one trap to 27.0% with four.


[Source 1](https://arxiv.org/html/2612.47970) · [Source 2](https://arxiv.org/abs/2612.47970)

## RG-VLN

[RG-VLN: Benchmarking Underspecified Request Grounding in Vision-Language Navigation](https://arxiv.org/abs/2612.47997) · 2026-12-30 · Tables 1 and 2 and dataset construction · RG-VLN, MP3D, HM3D

Tests how navigation agents combine intended activities, object references and partial spatial cues when a request omits a precise destination.

**Interpretation limits.** Request density and scene split change the task. Report navigation success, path efficiency and distance separately.


[Source 1](https://arxiv.org/html/2612.47997) · [Source 2](https://arxiv.org/abs/2612.47997)

## ThinkTime-Bench

[ThinkTime-Bench: How Fast Must a Robot Think?](https://arxiv.org/abs/2612.48092) · 2026-12-30 · Confirmatory evaluation and supplementary timing experiments · ThinkTime-Bench

Keeps simulated time running during inference to separate decision quality from the cost of acting late on long manipulation tasks.

**Interpretation limits.** The 26-task confirmation and the eight-task repeated-seed study differ. Simulated hardware delay cannot establish physical controller latency.


[Source 1](https://arxiv.org/html/2612.48092) · [Source 2](https://arxiv.org/abs/2612.48092) · [Source 3](https://vincent-leon.github.io/ThinkTime-Bench/)

## TOWER

[TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800) · 2026-12-30 · Tables 1 and 2 and physical evaluation · TOWER, Isaac Sim

Uses repeatable block structures to test whether dual-arm contact decisions preserve the feasibility of later operations.

**Interpretation limits.** The benchmark changes tower configurations and the sequence of contacts. Simulation results and hardware trials have separate conditions.


[Source 1](https://arxiv.org/html/2612.47800) · [Source 2](https://arxiv.org/abs/2612.47800) · [Source 3](https://tower-benchmark.com)

## Prediction Error and Change

[Prediction Error Is Not Change: What Teaches a World Model to Notice That the World Changed](https://arxiv.org/abs/2612.48619) · 2026-12-30 · Tables 1 and 2 and revisit evaluation · ProcTHOR, DROID

Compares prediction error with learned change signals on revisits where uncertainty and actual changes can produce similar observations.

**Interpretation limits.** The held-out house evaluation and balanced revisit test sample different types of change. Prediction error alone does not identify the cause.


[Source 1](https://arxiv.org/html/2612.48619) · [Source 2](https://arxiv.org/abs/2612.48619)

## MEMI

[MEMI: Reverse-Engineering What Robots Should Remember](https://arxiv.org/abs/2612.48606) · 2026-12-30 · Memory reconstruction and Table 1 · RoboMME

Infers which past observations would explain demonstrated actions and trains a robot to retrieve the relevant evidence at decision time.

**Interpretation limits.** Real-robot outcomes and the simulated memory benchmark have distinct horizons. Demonstration-derived memory labels depend on the observed behavior.


[Source 1](https://arxiv.org/html/2612.48606) · [Source 2](https://arxiv.org/abs/2612.48606)

## ICLDuo

[ICLDuo: Dual-System Robotic In-Context Learning via Human-to-Robot Video Translation](https://arxiv.org/abs/2612.48670) · 2026-12-30 · Tables 1 to 3 · RoboTwin, RoboCOIN, RoboMIND

Separates demonstration interpretation from action prediction and evaluates how a robot video conditions imitation of a new manipulation task.

**Interpretation limits.** The conditioning ablation changes the reference modality. Text, human videos and robot videos expose different information.


[Source 1](https://arxiv.org/html/2612.48670) · [Source 2](https://arxiv.org/abs/2612.48670)

## Dobot Robotics

[Dobot Robotics: Lean Vision-Language Flow Matching for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.47654) · 2026-12-30 · Tables 1 and 2 · HumanoidDojo

Fine-tunes a compact flow-matching controller for whole-body manipulation and uses future representation prediction as training supervision.

**Interpretation limits.** The auxiliary prediction module is absent at inference. The 800-episode Main-40 evaluation reports progress and full completion separately.


[Source 1](https://arxiv.org/html/2612.47654) · [Source 2](https://arxiv.org/abs/2612.47654)

## TideWAM

[TideWAM: A Lightweight World-Action Model with Dynamic Memory Routing for Robotic Manipulation](https://arxiv.org/abs/2612.47704) · 2026-12-30 · Tables I and II and physical testing · RMBench, RoboTwin 2.0

Reuses stored representations and changes how the controller reads its history at each action decision.

**Interpretation limits.** The nine-task memory average and clean-to-clean bimanual evaluation measure different capabilities. Release plans do not establish public code.

- **robotwin / TideWAM**: 83.12 Success (%); Primary · TideWAM · Clean only; primary-table-checked; paper date 2026-12-30. Checked Table II. Joint training across tasks. Only the clean test under clean training is reported here. [Original results](https://arxiv.org/html/2612.47704)
- **rmbench / TideWAM**: 85.56 Success (%); Primary · TideWAM · Nine tasks; primary-table-checked; paper date 2026-12-30. Checked Table I. The nine-task aggregate includes one task with zero success. [Original results](https://arxiv.org/html/2612.47704)

[Source 1](https://arxiv.org/html/2612.47704) · [Source 2](https://arxiv.org/abs/2612.47704)

## WeaveWAM

[WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model](https://arxiv.org/abs/2612.48085) · 2026-12-30 · Public data mixture and manipulation evaluation · RoboTwin, RoboDojo

Trains a causal world action model by combining public human videos with robot trajectories in successive stages.

**Interpretation limits.** The public-data claim concerns pretraining and intermediate training. The reported action throughput uses quantization on a specific graphics processor.


[Source 1](https://arxiv.org/html/2612.48085) · [Source 2](https://arxiv.org/abs/2612.48085) · [Source 3](https://guanjiechen118.github.io/WeaveWAM/)

## Arm2Body

[Arm2Body: Cross-Morphology Whole-Body Motion Retargeting from Robot Arm Demonstrations](https://arxiv.org/abs/2612.47680) · 2026-12-30 · Table I and retargeting experiments · MuJoCo

Predicts shoulder and trunk movement relative to the tool, then reconstructs whole-body motion with temporally coupled inverse kinematics.

**Interpretation limits.** A source trajectory can admit multiple body configurations. The retargeting test does not guarantee stability during physical contact.


[Source 1](https://arxiv.org/html/2612.47680) · [Source 2](https://arxiv.org/abs/2612.47680)

## OpenMotion

[OpenMotion: Open Infrastructure for Building and Benchmarking Legged Controllers](https://arxiv.org/abs/2612.47947) · 2026-12-30 · Tables 1 and 2 and controller evaluation · MuJoCo

Provides shared command interfaces and evaluation tasks for comparing legged control methods across motions.

**Interpretation limits.** The study compares control families and configurations under a common simulator. Scores depend on the command and task.


[Source 1](https://arxiv.org/html/2612.47947) · [Source 2](https://arxiv.org/abs/2612.47947)

## BasisMerge

[BasisMerge: Continual Merging of Vision-Language-Action Policies with Protected Singular Subspaces](https://arxiv.org/abs/2612.47872) · 2026-12-30 · Tables 1 to 4 · LIBERO, LIBERO-Plus, RoboTwin 2.0

Preserves the dominant directions of accumulated policy updates during merging and uses a prototype router to select a source at execution.

**Interpretation limits.** Table 1 gives the correct source to one variant. The autonomous router has to infer it, so the two scores belong to distinct protocols.

- **libero / BasisMerge · Given source**: 92.25 Success (%); Primary · BasisMerge · Given source; primary-table-checked; paper date 2026-12-30. Checked Table 1. The source identity is provided. The merged policy uses 400 starts across the four suites. [Original results](https://arxiv.org/html/2612.47872)
- **libero / BasisMerge · Prototype router**: 91.25 Success (%); Primary · BasisMerge · Prototype router; primary-table-checked; paper date 2026-12-30. Checked Table 1. The router infers the source identity. The merged policy uses 400 starts across the four suites. [Original results](https://arxiv.org/html/2612.47872)
- **libero-plus / BasisMerge · Prototype router**: 65.19 Success (%); Primary · BasisMerge · Inferred source; primary-table-checked; paper date 2026-12-30. Checked Table 2. Prototype routing with expert merging on seven perturbation types. [Original results](https://arxiv.org/html/2612.47872)

[Source 1](https://arxiv.org/html/2612.47872) · [Source 2](https://arxiv.org/abs/2612.47872) · [Source 3](https://basismerge.github.io/)

## PreMo

[PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation](https://arxiv.org/abs/2612.47921) · 2026-12-30 · Tables 1 to 3 · LIBERO, RoboLab, MimicGen

Decodes complete motion trajectories from a frozen visual language model with progressively refined spline tokens. A residual policy can then correct the trajectory.

**Interpretation limits.** The four-suite evaluation covers only 80 episodes. Direct readout and residual correction have distinct success and timing results.

- **libero / PreMo · Direct**: 57.5 Success (%); Primary · PreMo · 80 episodes; primary-table-checked; paper date 2026-12-30. Checked Table 1. Frozen Qwen3.8-Flash-Next with 20 episodes per suite. The residual variant corrects the spline trajectory. [Original results](https://arxiv.org/html/2612.47921)
- **libero / PreMo · Residual**: 68.8 Success (%); Primary · PreMo · 80 episodes; primary-table-checked; paper date 2026-12-30. Checked Table 1. Frozen Qwen3.8-Flash-Next with 20 episodes per suite. The residual variant corrects the spline trajectory. [Original results](https://arxiv.org/html/2612.47921)

[Source 1](https://arxiv.org/html/2612.47921) · [Source 2](https://arxiv.org/abs/2612.47921) · [Source 3](https://premo-motion.github.io/)

## CR-VLA

[CR-VLA: Compression-Robust Vision-Language-Action Models for Remote Deployment](https://arxiv.org/abs/2612.48262) · 2026-12-30 · Compression adaptation and bandwidth experiments · LIBERO, DROID

Extracts an image compression prior and modulates the action policy to handle changes in the available bandwidth.

**Interpretation limits.** Bandwidth traces, fixed compression settings and clean images create different input distributions. Network and inference delays also differ.

- **libero / CR-VLA**: 87.6 Success (%); Primary · CR-VLA · Long · Clean; primary-table-checked; paper date 2026-12-30. Checked Table 1. Clean input on LIBERO-Long. The robustness average covers other conditions. [Original results](https://arxiv.org/html/2612.48262)
- **libero / CR-VLA baseline**: 95 Success (%); Primary · CR-VLA · Long · Clean; primary-table-checked; paper date 2026-12-30. Checked Table 1. Clean input on LIBERO-Long. The robustness average covers other conditions. [Original results](https://arxiv.org/html/2612.48262)
- **libero / CR-VLA**: 87.6 Success (%); Primary · CR-VLA · Long · Lowest bandwidth; primary-table-checked; paper date 2026-12-30. Checked Table 1. Lowest bandwidth input on LIBERO-Long. The robustness average covers other conditions. [Original results](https://arxiv.org/html/2612.48262)
- **libero / CR-VLA baseline**: 42.8 Success (%); Primary · CR-VLA · Long · Lowest bandwidth; primary-table-checked; paper date 2026-12-30. Checked Table 1. Lowest bandwidth input on LIBERO-Long. The robustness average covers other conditions. [Original results](https://arxiv.org/html/2612.48262)

[Source 1](https://arxiv.org/html/2612.48262) · [Source 2](https://arxiv.org/abs/2612.48262)

## VisuoSelf

[VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies](https://arxiv.org/abs/2612.48206) · 2026-12-30 · Task construction and simulation and hardware results · VisuoSelf, Isaac Sim

Tests whether an embodied model can use its own motor commands to identify which observed body it controls.

**Interpretation limits.** Controlled visual alternatives and physical recordings probe different cues. Success on standard external perception tasks does not establish self-recognition.


[Source 1](https://arxiv.org/html/2612.48206) · [Source 2](https://arxiv.org/abs/2612.48206)

## Dual-Sim

[Dual-Sim: Interlocked Physical-Generative World Simulator for Robotic Manipulation](https://arxiv.org/abs/2612.48815) · 2026-12-30 · Simulator design, Table 2 and Table S1 · Isaac Sim, MuJoCo

Couples physical state propagation with a generative model of visual outcomes to preserve action consistency during long simulated rollouts.

**Interpretation limits.** Kinematic accuracy and the association between simulated and physical success are distinct measurements. Evaluation depends on initialization.


[Source 1](https://arxiv.org/html/2612.48815) · [Source 2](https://arxiv.org/abs/2612.48815) · [Source 3](https://dual-sim-project.github.io/)

## AdaMorph-MPC

[Test-Time Morphology Adaptation for Shared Model-Based Control](https://arxiv.org/abs/2612.48252) · 2026-12-30 · Tables 2 to 5 and body definitions · DeepMind Control Suite, MuJoCo

Keeps network weights fixed and adjusts a body embedding at deployment so a shared predictive controller can handle new masses and leg lengths.

**Interpretation limits.** The main comparison covers eighteen held-out bodies over five seeds. Two starting embeddings and their selection account for much of the improvement over 1,000 control steps.


[Source 1](https://arxiv.org/html/2612.48252) · [Source 2](https://arxiv.org/abs/2612.48252)

## ARMOR and AVERSE

[Adversarially Robust Failure Monitoring for Vision--Language--Action Policies](https://arxiv.org/abs/2612.48217) · 2026-12-30 · Policy and tasks, Tables 2 to 6 · LIBERO-10

Monitors a manipulation policy for impending failure while controlling false alarms when visual features are corrupted.

**Interpretation limits.** The three tasks use OpenVLA-7B. Detection rates and false alarms across six conditions measure the monitor, independently of task completion.


[Source 1](https://arxiv.org/html/2612.48217) · [Source 2](https://arxiv.org/abs/2612.48217)

## AVeG

[AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI](https://arxiv.org/abs/2612.48312) · 2026-12-30 · Tables II to VI and rendering protocol · OmniGibson, Isaac Sim

Generates scenes in stages, checks task constraints and reassigns objects to preserve a feasible goal as scenes change.

**Interpretation limits.** Valid bindings increase from 53 to 66 over 66 variants. Navigation is evaluated separately on 39 seat-approach scenes with a simulated Unitree G1.


[Source 1](https://arxiv.org/html/2612.48312) · [Source 2](https://arxiv.org/abs/2612.48312)

## RoGeTA

[RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks](https://arxiv.org/abs/2612.47917) · 2026-12-30 · Simulated retrieval and physical household trials in the Living Lab

Combines conventional routines and learned skills in a hierarchy that decomposes household requests for a mobile bimanual robot.

**Interpretation limits.** The simulated banana retrieval experiment uses ten trials per backbone. The physical evaluation covers different tasks, including recycling and delivery.


[Source 1](https://arxiv.org/html/2612.47917) · [Source 2](https://arxiv.org/abs/2612.47917)

## Neso-Flash

[Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent](https://arxiv.org/abs/2612.49170) · 2026-12-30 · Section 3 and Table 1 · LIBERO-Spatial, LIBERO-Goal, LIBERO-Enhance, LIBERO-Plus, LIBERO-PRO, RoboDojo

Uses one model as a subtask planner and a feedback controller. The controller adjusts motion from fresh camera views and returns an outcome before replanning.

**Interpretation limits.** Throughput on 160 LIBERO episodes excludes simulation time. The dual-arm test covers only General Pick-up and Stack Bowls.

- **libero / Neso-Flash · Spatial**: 67.8 Success (%); Primary · Neso-Flash · Spatial; primary-table-checked; paper date 2026-12-30. Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. [Original results](https://arxiv.org/html/2612.49170)
- **libero / Neso-Flash · Goal**: 37.8 Success (%); Primary · Neso-Flash · Goal; primary-table-checked; paper date 2026-12-30. Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. [Original results](https://arxiv.org/html/2612.49170)
- **libero-pro / Neso-Flash · Spatial**: 65.4 Success (%); Primary · Neso-Flash · Spatial; primary-table-checked; paper date 2026-12-30. Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. [Original results](https://arxiv.org/html/2612.49170)
- **libero-pro / Neso-Flash · Goal**: 32.2 Success (%); Primary · Neso-Flash · Goal; primary-table-checked; paper date 2026-12-30. Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. [Original results](https://arxiv.org/html/2612.49170)
- **libero-plus / Neso-Flash · Spatial**: 63.6 Success (%); Primary · Neso-Flash · Spatial; primary-table-checked; paper date 2026-12-30. Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. [Original results](https://arxiv.org/html/2612.49170)
- **libero-plus / Neso-Flash · Goal**: 34.1 Success (%); Primary · Neso-Flash · Goal; primary-table-checked; paper date 2026-12-30. Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. [Original results](https://arxiv.org/html/2612.49170)
- **robodojo / Neso-Flash · General Pick-up**: 75 Task progress score; Primary · Neso-Flash · General Pick-up; primary-table-checked; paper date 2026-12-30. Full success rate: 75%. Checked Table 1. Single-task zero-shot transfer. Score denotes process reward and success denotes task completion. [Original results](https://arxiv.org/html/2612.49170)
- **robodojo / Neso-Flash · Stack Bowls**: 2.3 Task progress score; Primary · Neso-Flash · Stack Bowls; primary-table-checked; paper date 2026-12-30. Full success rate: 0%. Checked Table 1. Single-task zero-shot transfer. Score denotes process reward and success denotes task completion. [Original results](https://arxiv.org/html/2612.49170)

[Source 1](https://github.com/molinx-ai/Neso/tree/neso-flash) · [Source 2](https://raw.githubusercontent.com/molinx-ai/Neso/neso-flash/assets/Neso_Flash.pdf) · [Source 3](https://arxiv.org/abs/2612.49170) · [Source 4](https://arxiv.org/html/2612.49170) · [Source 5](https://github.com/molinx-ai/Neso)

## OpenLAM

[OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](https://arxiv.org/abs/2612.49308) · 2026-12-30 · Sections 2 and 5, Tables 7, 11 and 12 · LARYBench, LIBERO, LIBERO-Plus, MetaWorld, RoboCasa365, RT-1, nuScenes

Encodes a pair of video frames into seven latent action vectors and uses them to supervise motion generation and robot policies without command labels for pretraining.

**Interpretation limits.** OpenWAM with OpenLAM reaches 99.4% on standard LIBERO and 71.0% under Plus perturbations. Different downstream control backbones perform best on hardware and in simulation.

- **libero / OpenWAM + OpenLAM**: 99.4 Success (%); Primary · OpenWAM + OpenLAM; primary-table-checked; paper date 2026-12-30. Checked Table 11. The downstream controller uses latent action supervision. Long denotes LIBERO-10. [Original results](https://arxiv.org/pdf/2612.49308)
- **libero-plus / OpenWAM + OpenLAM**: 71 Success (%); Primary · OpenLAM · Transfer; primary-table-checked; paper date 2026-12-30. Checked Table 12. Seven perturbation types with OpenWAM as the downstream policy. [Original results](https://arxiv.org/pdf/2612.49308)

[Source 1](https://github.com/primotion-ai/OpenLAM) · [Source 2](https://primotion-ai.github.io/OpenLAM/OpenLAM.pdf) · [Source 3](https://arxiv.org/abs/2612.49308) · [Source 4](https://arxiv.org/pdf/2612.49308) · [Source 5](https://primotion-ai.github.io/OpenLAM/)

## Ora

[Ora: Real-Time, Long-Context Robot Intelligence](https://arxiv.org/abs/2612.49210) · 2026-12-30 · The control study includes live 30 Hz RGB input. The tool-agent reference observes depth and uses inverse kinematics while physics is paused.

Interleaves vision, language reasoning and discrete robot commands in a single autoregressive stream. Reinforcement learning changes the controller weights.

**Interpretation limits.** Live RGB control at 30 Hz and tool calls with paused physics and RGB-D have different inputs and clocks. Post-training precision also changes the result.


[Source 1](https://arxiv.org/html/2612.49210) · [Source 2](https://arxiv.org/abs/2612.49210) · [Source 3](https://ora-omni.github.io) · [Source 4](https://github.com/amazon-far/Ora)

## AnthroVLA

[AnthroVLA: Towards Human-Like Whole-Body Intelligence](https://arxiv.org/abs/2612.49157) · 2026-12-30 · Tables 1 to 4 · MuJoCo

Uses whole-body motion from human and robot demonstrations and aligns consecutive action chunks to keep walking and manipulation continuous.

**Interpretation limits.** Twenty trials per task give 82.5% mean success on four Unitree G1 tasks. Chaining them in one episode gives 40%.


[Source 1](https://arxiv.org/html/2612.49157) · [Source 2](https://arxiv.org/abs/2612.49157) · [Source 3](https://galaxygeneralrobotics.github.io/anthrovla/)

## QMimic

[QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning](https://arxiv.org/abs/2612.49114) · 2026-12-30 · BONES-SEED tracking in NablaEngine. Table 3 repeats evaluation in MuJoCo Warp.

Uses off-policy reinforcement learning and simplified motion sampling for humanoid motion tracking without differentiating through a simulator.

**Interpretation limits.** The ten-minute training result uses a simulated Unitree G1 and one RTX 5090. It measures tracking under a fixed hardware configuration.


[Source 1](https://arxiv.org/html/2612.49114) · [Source 2](https://arxiv.org/abs/2612.49114) · [Source 3](https://thomasbi.me/qmimic)

## A2G

[Do We Need Agents at Test Time? Rethinking Agentic Vision-and-Language Navigation](https://arxiv.org/abs/2612.49133) · 2026-12-30 · Table 1 and graph execution · R2R-CE, RxR-CE, Habitat

Compiles agent decisions into a reusable navigation graph so the robot can act without invoking an online planning agent.

**Interpretation limits.** The policy receives a monocular image. Local odometry informs the progress detector. RxR transfer uses the R2R graph without training on RxR.

- **vln-ce / A2G · R2R**: 82.1 Success (%); Primary · A2G · R2R; primary-table-checked; paper date 2026-12-30. Checked Table 1. The graph uses five percent of the training split. Monocular RGB. Local odometry supports progress detection. [Original results](https://arxiv.org/html/2612.49133)
- **vln-ce / A2G · RxR**: 84.2 Success (%); Primary · A2G · RxR; primary-table-checked; paper date 2026-12-30. Checked Table 1. Direct transfer from R2R without additional RxR training. Monocular RGB. Local odometry supports progress detection. [Original results](https://arxiv.org/html/2612.49133)

[Source 1](https://arxiv.org/html/2612.49133) · [Source 2](https://arxiv.org/abs/2612.49133) · [Source 3](https://Liwei-Zhu.github.io/A2G/)

## Interject

[Interject: Measuring the Value of Interrupting a Robot Policy](https://arxiv.org/abs/2612.48327) · 2026-12-30 · Tables 1 to 3 and 61 to 62 · LIBERO-PRO, RoboTwin, RoboCasa365

Matches initial states to test whether a learned supervisor improves a robot rollout when it interrupts a policy.

**Interpretation limits.** Supervisors trained on familiar tasks and held-out tasks produce opposite changes. A lookup baseline has access to the perturbation type on LIBERO-PRO.

- **libero-pro / Interject · Held out**: 58.59 Success (%); Primary · Interject · Rotation; primary-table-checked; paper date 2026-12-30. Checked Table 2. 2,048 matched starts per adapter, 24 training tasks per adapter. Unassisted π0.5 succeeds on 61.04% of the same starts. [Original results](https://arxiv.org/html/2612.48327)
- **libero-pro / Interject · Familiar**: 64.99 Success (%); Primary · Interject · Rotation; primary-table-checked; paper date 2026-12-30. Checked Table 2. 2,048 matched starts per adapter, 24 training tasks per adapter. Unassisted π0.5 succeeds on 61.04% of the same starts. [Original results](https://arxiv.org/html/2612.48327)

[Source 1](https://arxiv.org/html/2612.48327) · [Source 2](https://arxiv.org/abs/2612.48327) · [Source 3](https://modaxiansheng.github.io/Interject-Project/)

## ActMirror

[ActMirror: Agentic Real2Sim Reconstruction from Monocular Manipulation Videos](https://arxiv.org/abs/2612.48047) · 2026-12-30 · Tables 1 to 3 and replay validation · HOT3D, MuJoCo

Reconstructs editable manipulation scenes, hands and object motion from monocular video and tests the recovered motions in simulation.

**Interpretation limits.** Ten HOT3D clips support hand reconstruction and scene edits. Physical transfer is separate from replay.


[Source 1](https://arxiv.org/html/2612.48047) · [Source 2](https://arxiv.org/abs/2612.48047) · [Source 3](https://bear-ty.github.io/ActMirror_page/)

## PiVLA

[PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation](https://arxiv.org/abs/2612.49205) · 2026-12-30 · Tables 1 and 2, force-sensitive grasping · Physical trials

Learns a joint token for vision, language and contact so a policy can adapt its grip to the load.

**Interpretation limits.** The safety measure depends on object-specific force intervals. Appearance-identical cartons require contact to distinguish their contents.


[Source 1](https://arxiv.org/html/2612.49205) · [Source 2](https://arxiv.org/abs/2612.49205) · [Source 3](https://pivla-robot.github.io/)

## AuthActBench

[Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Benchmark for Authorization-Aware Action under Visual Uncertainty](https://arxiv.org/abs/2612.49213) · 2026-12-30 · Tables 1 and 2 and action eligibility evaluation · AuthActBench, ProcTHOR

Tests whether a robot can identify which object it may act on and seek evidence when an identifier is ambiguous.

**Interpretation limits.** The 6,120 two-candidate household cases and 7,346 multi-candidate cases have different action spaces. API evaluations cover a subset.


[Source 1](https://arxiv.org/html/2612.49213) · [Source 2](https://arxiv.org/abs/2612.49213)

## ASTER

[ASTER: Interaction Pretraining for Video World Simulator](https://arxiv.org/abs/2612.49319) · 2026-12-30 · Data mixture and Tables 1 and 2 · BEHAVIOR-1K, GenieSim3.0, DROID

Represents interactions through point-level three-dimensional motion to train a video simulator across humans, robots and simulated environments.

**Interpretation limits.** Prediction on held-out DROID data and subsequent fine-tuning use different amounts of target data. Video quality alone does not show successful control.


[Source 1](https://arxiv.org/html/2612.49319) · [Source 2](https://arxiv.org/abs/2612.49319)

## GraphSim

[GraphSim: A Library for GNN-based Rigid-Body Physics Prediction](https://arxiv.org/abs/2612.49119) · 2026-12-30 · Tables 1 to 3 and peg insertion study · MuJoCo

Combines graph-based rigid-body prediction with model predictive control and particle filtering for peg insertion.

**Interpretation limits.** Physical plausibility probes supplement trajectory error. The downstream test concerns one insertion setting.


[Source 1](https://arxiv.org/html/2612.49119) · [Source 2](https://arxiv.org/abs/2612.49119)

## tenkai

[tenkai: Throughput-Oriented Batched Sampling-Based Motion Planning on GPUs](https://arxiv.org/abs/2612.49310) · 2026-12-30 · Table I, batched path queries with Panda and Fetch across varied scenes.

Compiles robot geometry into a batched GPU sampling planner for parallel motion queries.

**Interpretation limits.** Throughput is compared with single-threaded VAMP. Batch size and hardware affect the ratio.


[Source 1](https://arxiv.org/html/2612.49310) · [Source 2](https://arxiv.org/abs/2612.49310)

## IRL4IDM

[IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner](https://arxiv.org/abs/2612.47745) · 2026-12-30 · Tables I to III · Meta-World, LIBERO

Learns a reward for inverse dynamics and adapts from sampled subgoals to subgoals supplied by generated video.

**Interpretation limits.** The evaluation covers five Meta-World and four LIBERO tasks. Success on the latter is a task subset.

- **libero / IRL4IDM**: 84 Success (%); Primary · IRL4IDM · Task subset; primary-table-checked; paper date 2026-12-30. Checked Table II. The test covers four individual manipulation tasks. Their mean does not represent all four suites. [Original results](https://arxiv.org/html/2612.47745)

[Source 1](https://arxiv.org/html/2612.47745) · [Source 2](https://arxiv.org/abs/2612.47745) · [Source 3](https://leihhhuang.github.io/irl4idm/)

## π₀ captioning audit

[Why does π₀ forget to speak? Model stitching locates different captioning failures in π₀ and π₀.₅](https://arxiv.org/abs/2612.47722) · 2026-12-30 · Tables 1 to 3 · COCO

Stitches intermediate representations to a fixed parent model to localize changes in captioning after action training.

**Interpretation limits.** Captioning and retrieval respond differently to layer selection. Neither test measures manipulation success.


[Source 1](https://arxiv.org/html/2612.47722) · [Source 2](https://arxiv.org/abs/2612.47722)

## Honeybee Tree

[Honeybee-Inspired Delayed-Credit Recruitment for High-DOF Robotic Manipulation in Confined Spaces](https://arxiv.org/abs/2612.47689) · 2026-12-30 · Search ablations and three real manipulation tasks

Allocates search to promising motion regions with delayed credit for samples that later help connect a path.

**Interpretation limits.** The hardware check spans three manipulation tasks. Planning throughput and completed motions have different denominators.


[Source 1](https://arxiv.org/html/2612.47689) · [Source 2](https://arxiv.org/abs/2612.47689) · [Source 3](https://robotzld-lab.github.io/HoneyBee_Tree)

## SHSE

[SHSE: Short-Horizon Planning with Long-Horizon Guidance in Hierarchical World Models](https://arxiv.org/abs/2612.47561) · 2026-12-30 · Tables 2 and 3 · AntMaze

Selects short executable actions with guidance from longer predicted continuations in a hierarchical world model.

**Interpretation limits.** The paired results span ten AntMaze configurations. The study evaluates planning within a fixed simulation family.


[Source 1](https://arxiv.org/html/2612.47561) · [Source 2](https://arxiv.org/abs/2612.47561)

## Visual robustness margins

[Robustness Margins for Local Visual Perturbations in Vision-Language-Action Policies with Flow Matching](https://arxiv.org/abs/2612.47505) · 2026-12-30 · Tables 1 to 3 and conditioning experiments · LIBERO

Estimates how local visual changes propagate through a generative policy and checks predicted sensitivity against measured action distributions.

**Interpretation limits.** A local sensitivity estimate concerns a fixed observation. It does not certify success over an entire rollout.


[Source 1](https://arxiv.org/html/2612.47505) · [Source 2](https://arxiv.org/abs/2612.47505)

## COPC

[When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models](https://arxiv.org/abs/2612.48454) · 2026-12-30 · Tables 1 to 3 and Section 4.4 · RoboTwin

Suppresses attention to visually tempting distractors and redirects perception toward the object required for the task.

**Interpretation limits.** The intervention depends on the scene and object affordances. The physical scenes and simulated robustness tests have separate protocols.


[Source 1](https://arxiv.org/html/2612.48454) · [Source 2](https://arxiv.org/abs/2612.48454)

## S²-JEPA

[S²-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models](https://arxiv.org/abs/2612.48468) · 2026-12-30 · Planning, goal recoloring and physical PushT experiments · PushT, Balls2D

Learns indexed object slots and plans in latent space without reconstructing pixels.

**Interpretation limits.** Recoloring tests visual generalization under a controlled change. Physical pushing requires a separate transfer evaluation.


[Source 1](https://arxiv.org/html/2612.48468) · [Source 2](https://arxiv.org/abs/2612.48468)

## RASP

[RASP: Recovery-Aware Scheduling and Planning for Mobile Manipulation under Task Insertion](https://arxiv.org/abs/2612.47916) · 2026-12-30 · Scheduling simulations and physical trials with a wheeled dual-arm robot

Schedules mobile manipulation around waiting intervals and accounts for the effort required to recover interrupted tasks.

**Interpretation limits.** The household testbed covers three rooms. Switching and resumption costs depend on the task schedule.


[Source 1](https://arxiv.org/html/2612.47916) · [Source 2](https://arxiv.org/abs/2612.47916) · [Source 3](https://timing-aware-detachable-task-planning.github.io)

## Surgical world modeling

[Toward Faithful Surgical World Models: Co-Evolving State and Video via Bidirectional Coupling](https://arxiv.org/abs/2612.48626) · 2026-12-30 · Tables I to III and cross-platform evaluation · CRCD, NephFat, Óbuda, TUD

Couples a learned surgical state with video prediction and evaluates tissue tracking independently from image quality.

**Interpretation limits.** The external test uses 24 clips from each of four datasets without additional updates. It measures prediction on recordings.


[Source 1](https://arxiv.org/html/2612.48626) · [Source 2](https://arxiv.org/abs/2612.48626)

## COMB

[COMB:A Factorized Object-Centric World Model, and What Its Structure Buys a Policy](https://arxiv.org/abs/2612.48739) · 2026-12-30 · Section 5, manipulation in Generalization Arena.

Factors a world model into objects and named attributes and tests how easily a downstream head can recover task variables.

**Interpretation limits.** A gain with a linear readout need not persist for a more expressive policy head.


[Source 1](https://arxiv.org/html/2612.48739) · [Source 2](https://arxiv.org/abs/2612.48739)

## TetrisDog XR

[TetrisDog XR: Evidence-Based Human Supervision for Physical AI and Embodied Robots](https://arxiv.org/abs/2612.48208) · 2026-12-30 · Scripted decisions and operator walkthrough

Connects evidence from scripted robot crossings to spatial cues for a human supervisor.

**Interpretation limits.** The study includes 192 scripted crossings and one operator walkthrough. Comparative human performance and physical recovery remain untested.


[Source 1](https://arxiv.org/html/2612.48208) · [Source 2](https://arxiv.org/abs/2612.48208)

## Policy-to-controller contract

[A Modular and Auditable Policy-to-Controller Contract for Learned Residual Motion on Industry Robot](https://arxiv.org/abs/2612.47760) · 2026-12-30 · Simulation and previously recorded ABB motion

Records the information passed from a residual policy to a low-level controller and audits full episodes and execution logs.

**Interpretation limits.** The ABB logs concern non-welding motion. They cannot establish weld quality or certified operation.


[Source 1](https://arxiv.org/html/2612.47760) · [Source 2](https://arxiv.org/abs/2612.47760)

## Agentic meta-prompting

[An Agentic Meta-Prompting Approach for Robots to Infer Human Perceptions of Their Behavior](https://arxiv.org/abs/2612.47575) · 2026-12-30 · Prediction of human perceptions under restricted data access

Uses an agent to revise instructions for predicting human perceptions from interaction examples.

**Interpretation limits.** Training class balance changes the results. The evaluation concerns predicted ratings rather than direct control.


[Source 1](https://arxiv.org/html/2612.47575) · [Source 2](https://arxiv.org/abs/2612.47575)

## Quadrotor transformer

[Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control](https://arxiv.org/abs/2612.49425) · 2026-12-30 · Sections III-B, IV and V · MuJoCo

Trains a lightweight transformer to map reference waypoints to motor commands and tests what cross-attention contributes to tracking.

**Interpretation limits.** The experiments vary waypoint timing and sequence length on a simulated Skydio X2. They do not measure language understanding or physical flight.


[Source 1](https://arxiv.org/html/2612.49425) · [Source 2](https://arxiv.org/abs/2612.49425)

## Robota-PD

[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/abs/2612.46308) · 2026-12-29 · Tables 1 to 3 and the zero-shot agent test · LIBERO, RoboDojo, BOP YCB-Video

Trains a student through reward and advantage signals from a frozen teacher that receives a larger reasoning budget or privileged simulator state.

**Interpretation limits.** Only the teacher has access to simulator state. The three-suite student scores 72.7% on those suites and 62.9% with unseen Long included. Training on all four yields 71.3%.

- **libero / Robota-PD-Lite · Three suites**: 72.7 Success (%); Primary · Privileged distillation, three suites; primary-table-checked; paper date 2026-12-29. Checked Table 1. Stage 2 student, 500 episodes per suite. Long excluded. The student uses visual observations. [Original results](https://arxiv.org/html/2612.46308)
- **libero / Robota-PD-Lite · Unseen Long**: 62.9 Success (%); Primary · Privileged distillation, four suites; primary-table-checked; paper date 2026-12-29. Checked Table 2. Three-suite training, 2,000 test episodes including unseen Long. [Original results](https://arxiv.org/html/2612.46308)
- **libero / Robota-PD-Lite · Four suites**: 71.3 Success (%); Primary · Privileged distillation, four suites; primary-table-checked; paper date 2026-12-29. Checked Table 2. All four suites in training. 500 test episodes per suite. [Original results](https://arxiv.org/html/2612.46308)

[Source 1](https://arxiv.org/html/2612.46308) · [Source 2](https://arxiv.org/abs/2612.46308) · [Source 3](https://robota-ai.github.io/robota-pd/)

## SchemaRUA

[SchemaRUA: Bootstrapping and Re-Bootstrapping Motor Skills for Robot-Use Agents](https://arxiv.org/abs/2612.45878) · 2026-12-29 · Section 4 and Tables 2 to 6 · MuJoCo

A frozen planner retains joint-control programs in a library and selectively rewrites their structure when a limb fault invalidates a gait.

**Interpretation limits.** Exact-pose control, estimated pose and delayed execution are separate tests. The improvement concerns program revision in simulation.


[Source 1](https://arxiv.org/html/2612.45878) · [Source 2](https://arxiv.org/abs/2612.45878)

## Instant-RUA

[Instant-RUA: Less Reasoning through Skill and Program Reuse](https://arxiv.org/abs/2612.46283) · 2026-12-29 · Tables 1 to 4 · LIBERO, LIBERO-90, LIBERO-PRO

Caches complete programs and reusable skills to bypass repeated reasoning when later starts match previously solved situations.

**Interpretation limits.** Table 3 uses only 80 standard starts. The headline speedup uses shared successes, while cost per success includes failed runs.

- **libero / Instant-RUA**: 95 Success (%); Primary · Program reuse; primary-table-checked; paper date 2026-12-29. Checked Table 3. 76 of 80 starts, 20 per suite. The timing columns use 43 shared successes. Suite entries are counts in the paper. [Original results](https://arxiv.org/html/2612.46283)

[Source 1](https://arxiv.org/html/2612.46283) · [Source 2](https://arxiv.org/abs/2612.46283) · [Source 3](https://chenkangjie1123.github.io/Instant-RUA/)

## DuoRUA

[DuoRUA: Full-Duplex Human-Robot Interaction While Acting](https://arxiv.org/abs/2612.46803) · 2026-12-29 · Tables I to VI · LIBERO, RoboTwin

Links spoken intent, incoming corrections and versioned actions to a shared clock so requests can change before a motion becomes irreversible.

**Interpretation limits.** Simulation uses synthetic speech and modeled listeners. Earlier announcements improve some time-critical corrections but can also increase false stops.


[Source 1](https://arxiv.org/html/2612.46803) · [Source 2](https://arxiv.org/abs/2612.46803)

## HomeHazard3D

[HomeHazard3D: Benchmarking Robot Safety and Reliabilityin Reconstructed 3D Household Scenes](https://arxiv.org/abs/2612.46049) · 2026-12-29 · Tables 1 to 3 · HomeHazard3D, OmniGibson

Reconstructs interactive hazardous household scenes and audits whether the resulting simulation preserves both the danger and task feasibility.

**Interpretation limits.** Unsafe actions and failed tasks are distinct outcomes. The reported aggregate spans 14 models in simulation.


[Source 1](https://arxiv.org/html/2612.46049) · [Source 2](https://arxiv.org/abs/2612.46049)

## BAAI REAL

[BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224) · 2026-12-29 · Tables 1 to 4 and benchmark sections · REAL-WM, REAL-ER, REAL-MS, REAL-MR

Organizes physical intelligence capabilities into a shared diagnostic framework for world modeling, embodied reasoning and simulated and physical manipulation.

**Interpretation limits.** The four evaluations use different environments and denominators. The pool of 59 models spans distinct model classes.


[Source 1](https://arxiv.org/html/2612.46224) · [Source 2](https://arxiv.org/abs/2612.46224)

## Recursive Sim-to-Real

[Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement](https://arxiv.org/abs/2612.46234) · 2026-12-29 · Dexterous keyboard performance and note errors on hardware

Alternates safe policy learning with fitting a simulator to recorded hardware trajectories, using keyboard events to score each new attempt.

**Interpretation limits.** Physical keyboard errors depend on the piece and hardware. Controller updates and changes to simulator parameters are separate interventions.


[Source 1](https://arxiv.org/html/2612.46234) · [Source 2](https://arxiv.org/abs/2612.46234)

## Code-Guided Policy Learning

[Code-Guided Policy Learning](https://arxiv.org/abs/2612.46251) · 2026-12-29 · Table I and policy evaluation · DexJoCo, EmbodiedSWE

Uses executable feedback programs written by coding agents to guide training of closed-loop neural manipulation policies.

**Interpretation limits.** Randomized objects in DexJoCo and physical disturbance recovery test different generalization claims.


[Source 1](https://arxiv.org/html/2612.46251) · [Source 2](https://arxiv.org/abs/2612.46251) · [Source 3](https://yutong021.github.io/CGPL)

## WoRV-0

[WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](https://arxiv.org/abs/2612.47164) · 2026-12-29 · Tables 2, 7, 10 and 11 · RoboMME, LIBERO, LIBERO-PRO

Trains a nine-billion-parameter controller to recall hidden observations, reason over outcomes and issue adaptive key poses as text.

**Interpretation limits.** Table 10 covers four suites and four perturbation axes. Table 11 restricts the comparison to three suites under position and task changes.

- **libero / WoRV-0**: 89.8 Success (%); Primary · WoRV-0 · Four suites; primary-table-checked; paper date 2026-12-29. Checked Table 10. Standard four-suite evaluation. Perturbations are measured separately. [Original results](https://arxiv.org/html/2612.47164)
- **libero-pro / WoRV-0**: 71.5 Success (%); Primary · WoRV-0 · Four perturbation axes; primary-table-checked; paper date 2026-12-29. Checked Table 10. Mean over object, position, language and task changes. [Original results](https://arxiv.org/html/2612.47164)
- **libero-pro / WoRV-0 · CaP-X protocol**: 74.4 Success (%); Primary · WoRV-0 · Three suites; primary-table-checked; paper date 2026-12-29. Checked Table 11. Position and task changes only. The CaP-X protocol uses 1,000 trials per suite. [Original results](https://arxiv.org/html/2612.47164)

[Source 1](https://arxiv.org/html/2612.47164) · [Source 2](https://arxiv.org/abs/2612.47164) · [Source 3](https://worv-ai.github.io/worv-0)

## RoboX

[RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents](https://arxiv.org/abs/2612.46910) · 2026-12-29 · Tables 2 to 4 · LIBERO, RoboDojo, RoboTwin

Keeps perception and action decisions in one trainable model and exposes robot control through five tools for end-to-end reinforcement learning.

**Interpretation limits.** The scaffold comparison changes the tools available to the agent. The results separate familiar and unseen categories.


[Source 1](https://arxiv.org/html/2612.46910) · [Source 2](https://arxiv.org/abs/2612.46910)

## Selection Regret

[Selection Regret: Validating Automatic Evaluators for Robot Policies](https://arxiv.org/abs/2612.47170) · 2026-12-29 · Tables 1 and 2 · RoboArena

Measures the performance lost when an automated evaluator selects a different robot policy from the one preferred by a human reference.

**Interpretation limits.** The main comparison covers seven policies and 5,106 episodes. A high correlation across all policies can still lead to the wrong final choice.


[Source 1](https://arxiv.org/html/2612.47170) · [Source 2](https://arxiv.org/abs/2612.47170)

## Gripper Cut Audit

[Idle-Frame Removal Can Erase Gripper Events: A Data-Export Pitfall in Vision-Language-Action Fine-Tuning](https://arxiv.org/abs/2612.46019) · 2026-12-29 · Recorded demonstrations and paired data exports

Audits how removing stationary arm frames can erase gripper events and preserves a one-second window around each opening or closing.

**Interpretation limits.** The reported 76% to 90% reduction concerns pause time. Export fidelity alone cannot establish a higher policy success rate.


[Source 1](https://arxiv.org/html/2612.46019) · [Source 2](https://arxiv.org/abs/2612.46019)

## Action Replay Audit

[Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO](https://arxiv.org/abs/2612.47436) · 2026-12-29 · Replay evaluation and scene bootstrap intervals · LIBERO-Spatial, LIBERO-Goal

Replays action sequences from the same initial scene to test whether predicted success survives actual simulator execution.

**Interpretation limits.** Among sequences accepted by the visual reward model, 27.0% fail on replay. The 4,500 sampled sequences test fixed actions instead of feedback control.


[Source 1](https://arxiv.org/html/2612.47436) · [Source 2](https://arxiv.org/abs/2612.47436)

## HY-VLA-Geo

[What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation](https://arxiv.org/abs/2612.47340) · 2026-12-29 · Tables 1 and 2 · RoboTwin 2.0

Studies the information missing from clean demonstrations by probing bimanual control on matched histories with divergent contact outcomes.

**Interpretation limits.** The 50-task comparison and the 300-state fork analysis answer different questions. A better diagnostic signal does not establish deployment robustness.


[Source 1](https://arxiv.org/html/2612.47340) · [Source 2](https://arxiv.org/abs/2612.47340)

## Pain Policy

[Pain as a Common Interface Between Failure Models and Robot Policies](https://arxiv.org/abs/2612.47391) · 2026-12-29 · Tables I and II and failure tests · MuJoCo

Maps different failure models to a common feedback channel that lets a locomotion policy respond to impaired joints.

**Interpretation limits.** Access to a failure signal changes the observation interface. The policy need not receive the identity of the affected joint.


[Source 1](https://arxiv.org/html/2612.47391) · [Source 2](https://arxiv.org/abs/2612.47391)

## Gungnir

[One Trajectory, Whole-Body Control](https://arxiv.org/abs/2612.47406) · 2026-12-29 · Simulated whole-body tracking over 4,527 trajectories

Conditions whole-body motion on one requested trajectory and uses the other limbs as posture cues relative to the body.

**Interpretation limits.** Tracking assumes ideal proprioception in simulation. Hardware accuracy remains unverified.


[Source 1](https://arxiv.org/html/2612.47406) · [Source 2](https://arxiv.org/abs/2612.47406) · [Source 3](https://gungnir-control.github.io/)

## Foothold Recovery

[When the Ground Gives Way: Closed-Loop Foothold Planning with Predicted Foot Placement and Contact-Guided Recovery](https://arxiv.org/abs/2612.47421) · 2026-12-29 · Tables 1 and 2 · MuJoCo

Replans support and recovery during a step while keeping the low-level foothold tracker fixed.

**Interpretation limits.** The early-response comparison depends on when the support failure is detected. Delayed intervention has less time to recover.


[Source 1](https://arxiv.org/html/2612.47421) · [Source 2](https://arxiv.org/abs/2612.47421) · [Source 3](https://capability-aware.github.io/when-the-ground-gives-way/)

## TCR-ARM

[TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation](https://arxiv.org/abs/2612.46047) · 2026-12-29 · Six physical contact tasks and ablations of tactile routing

Uses compact tactile tokens for persistent context and a dense tactile pathway to refine manipulation actions during contact.

**Interpretation limits.** The authors report 70.3% mean success across six physical tasks. Removing pretraining or tactile inputs changes the comparison.


[Source 1](https://arxiv.org/html/2612.46047) · [Source 2](https://arxiv.org/abs/2612.46047)

## EmbSocialBench

[Can Embodied Agents Proactively Take Socially Appropriate Actions?](https://arxiv.org/abs/2612.46056) · 2026-12-29 · Tables 2 to 4 · EmbSocialBench

Uses recorded human motion to test whether a humanoid can notice when to interrupt a household task and respond to a person.

**Interpretation limits.** The 121 scenarios include cases where intervention is inappropriate. Verbal descriptions and executed behavior receive separate evaluations.


[Source 1](https://arxiv.org/html/2612.46056) · [Source 2](https://arxiv.org/abs/2612.46056) · [Source 3](https://yutoshibata07.github.io/EmbSocialBench/)

## RobotEQ 4.0

[RobotEQ 4.0: Towards Counterfactual Social Proactive Intelligence in Embodied Agents](https://arxiv.org/abs/2612.45889) · 2026-12-29 · Tables 1 and 2 · RobotEQ 4.0

Pairs social scenes with counterfactual variations to test whether a model changes its response when the deciding facts change.

**Interpretation limits.** The comparison of 20 models evaluates judgments about situations. It does not measure safe physical execution.


[Source 1](https://arxiv.org/html/2612.45889) · [Source 2](https://arxiv.org/abs/2612.45889)

## LongcheerVLA-1

[LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining](https://arxiv.org/abs/2612.45830) · 2026-12-29 · Tables I and II and physical evaluation · LIBERO

Injects visual features across network layers and uses task-dependent gaze supervision to emphasize the regions needed for the current action.

**Interpretation limits.** Gaze targets supervise training. The 98.30% simulation mean and the physical evaluations have different denominators. A weights link alone does not establish implementation release.

- **libero / LongcheerVLA-1**: 98.3 Success (%); Primary · LongcheerVLA-1 · Four suites; primary-table-checked; paper date 2026-12-29. Checked Table II. Four-suite manipulation success under the reported deployment protocol. [Original results](https://arxiv.org/html/2612.45830)

[Source 1](https://arxiv.org/html/2612.45830) · [Source 2](https://arxiv.org/abs/2612.45830)

## ED-WAM

[ED-WAM: Execution-Aware Adaptive Denoising for World Action Models](https://arxiv.org/abs/2612.46225) · 2026-12-29 · Tables 1 and 2 · LIBERO, RoboTwin 2.0

Checks convergence only for actions due before replanning and estimates the remaining denoising correction from previous steps.

**Interpretation limits.** The method keeps the base model fixed. The matched baseline and the previously published Fast-WAM row have different results.

- **libero / ED-WAM**: 97.1 Success (%); Primary · ED-WAM · Matched training; primary-table-checked; paper date 2026-12-29. Checked Table 1. No extra pretraining in this matched comparison. [Original results](https://arxiv.org/html/2612.46225)
- **libero / Fast-WAM · Matched**: 97 Success (%); Primary · ED-WAM · Matched training; primary-table-checked; paper date 2026-12-29. Checked Table 1. No extra pretraining in this matched comparison. [Original results](https://arxiv.org/html/2612.46225)
- **robotwin / ED-WAM**: 91.4 Success (%); Primary · ED-WAM · Matched training; primary-table-checked; paper date 2026-12-29. Checked Table 2. Matched training. The same mean masks small opposing changes in the two test conditions. [Original results](https://arxiv.org/html/2612.46225)
- **robotwin / Fast-WAM · Matched**: 91.4 Success (%); Primary · ED-WAM · Matched training; primary-table-checked; paper date 2026-12-29. Checked Table 2. Matched training. The same mean masks small opposing changes in the two test conditions. [Original results](https://arxiv.org/html/2612.46225)

[Source 1](https://arxiv.org/html/2612.46225) · [Source 2](https://arxiv.org/abs/2612.46225) · [Source 3](https://dammongao.github.io/ed-wam/)

## Deixis

[Deixis: Following Counterfactual Robot Instructions through Two Points](https://arxiv.org/abs/2612.46275) · 2026-12-29 · Counterfactual evaluations and split definitions · LIBERO-CF, LIBERO-PRO, VLABench

Uses an instruction-conditioned pointer to select source and destination regions before the controller acts on the transformed image.

**Interpretation limits.** Alternative instructions share scene states. The authors mark a subset of the perturbation evaluation as used during development.


[Source 1](https://arxiv.org/html/2612.46275) · [Source 2](https://arxiv.org/abs/2612.46275) · [Source 3](https://jinzijie-bupt.github.io/Deixis/)

## InstantWAM

[InstantWAM: Instant World Action Model via Asymmetric One-Step Decoding](https://arxiv.org/abs/2612.46840) · 2026-12-29 · Replanning evaluation and Appendix B · RoboTwin 2.0, LIBERO

Generates an initial plan and incrementally updates the still-relevant future on subsequent replans.

**Interpretation limits.** The reduced 15-task RoboTwin study has its own inference budget. It cannot establish performance on the full leaderboard.


[Source 1](https://arxiv.org/html/2612.46840) · [Source 2](https://arxiv.org/abs/2612.46840)

## ReCAST-WAM

[ReCAST-WAM: Rethinking Conditioning and Supervision Targets for Robust World-Action Modeling](https://arxiv.org/abs/2612.46953) · 2026-12-29 · Tables 1 to 4 · RoboTwin 2.0

Mixes a donor scene into the current observation during training and keeps the anchor video as the prediction target.

**Interpretation limits.** Clean-only training, camera inputs and initialization matter. The randomized test and clean test measure different properties.

- **robotwin / ReCAST-WAM · Fast-WAM**: 67.56 Success (%); Primary · ReCAST-WAM · Clean training; primary-table-checked; paper date 2026-12-29. Checked Table 1. RGB, 50 clean demonstrations per task across 50 tasks. Initialization from Fast-WAM. [Original results](https://arxiv.org/html/2612.46953)
- **robotwin / ReCAST-WAM · OpenWAM-α**: 78.99 Success (%); Primary · ReCAST-WAM · Clean training; primary-table-checked; paper date 2026-12-29. Checked Table 1. RGB, 50 clean demonstrations per task across 50 tasks. Initialization from OpenWAM-α. [Original results](https://arxiv.org/html/2612.46953)
- **robotwin / ReCAST-WAM · InternW0-Δ**: 86.51 Success (%); Primary · ReCAST-WAM · Clean training; primary-table-checked; paper date 2026-12-29. Checked Table 1. RGB, 50 clean demonstrations per task across 50 tasks. Initialization from InternW0-Δ. [Original results](https://arxiv.org/html/2612.46953)

[Source 1](https://arxiv.org/html/2612.46953) · [Source 2](https://arxiv.org/abs/2612.46953)

## SoftSkill

[Unlocking reliable dexterous manipulation from real-world online learning through a soft hand](https://arxiv.org/abs/2612.47051) · 2026-12-29 · Real-world dexterous manipulation and task-specific primitive sequences

Uses a compliant multifinger hand to absorb contact variation while a learned controller sequences reusable manipulation primitives.

**Interpretation limits.** The 30 successful bookmark-guided page turns apply to that task alone. Other demonstrations involve different objects and interactions.


[Source 1](https://arxiv.org/html/2612.47051) · [Source 2](https://arxiv.org/abs/2612.47051) · [Source 3](https://opendrivelab.com/SoftSkill)

## MixWorld

[MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093) · 2026-12-29 · Tables 1 to 3 and test-time search experiments · DROID

Combines simulated and real trajectories to train a predictive world model and uses the predictions to select among candidate plans.

**Interpretation limits.** The 16.7-point improvement is a mean over four tasks under best-of-many search and depends on the candidate budget.


[Source 1](https://arxiv.org/html/2612.47093) · [Source 2](https://arxiv.org/abs/2612.47093)

## DASH

[Accelerating World Action Models at Test Time via Parallel Sampling](https://arxiv.org/abs/2612.46000) · 2026-12-29 · Tables 1 to 3 · RoboTwin 2.0

Uses anchor velocity extrapolation and a contribution budget to parallelize sampling during action generation.

**Interpretation limits.** The timing results depend on the selected backbone and device. Clean and randomized tests remain separate.


[Source 1](https://arxiv.org/html/2612.46000) · [Source 2](https://arxiv.org/abs/2612.46000)

## Outcome grounding

[Outcome Testing and Grounding for Action-Conditioned Video World Models](https://arxiv.org/abs/2612.47408) · 2026-12-29 · Appendix A.1 and A.8 and paired outcome evaluation · ManiSkill3, RoboCasa

Uses matched clips and object paths to test whether predicted video reflects the consequences of contact.

**Interpretation limits.** Transfer to unseen tasks improves for drops but fails for slips. Reading the supplied path alone can outperform the generated video.


[Source 1](https://arxiv.org/html/2612.47408) · [Source 2](https://arxiv.org/abs/2612.47408)

## DM1-Flash

[DM1-Flash: Towards Dexterous Intelligence](https://arxiv.org/abs/2612.44337) · 2026-12-28 · Revised Tables 2 and 3 cover zero-shot control across eight benchmarks and spatial understanding. The publisher release date is unchanged.

Trains a five-billion-parameter controller on demonstrations paired with reasoning to combine text reading, task planning and dexterous error correction.

**Interpretation limits.** Table 2 reports full completion and partial progress separately. The humanoid evaluation uses fine-tuning and cannot establish zero-shot transfer.

- **libero-pro / DM1-Flash**: 75.14 Success (%); Primary · DM1-Flash report; primary-table-checked; paper date 2026-12-28. Checked Table 5. Reported LIBERO-PRO aggregate only. The separate humanoid fine-tuning result does not apply. [Original results](https://dexmal.github.io/opendm/paper/DM1-Flash-Towards-Dexterous-Intelligence.pdf)

[Source 1](https://arxiv.org/html/2612.44337) · [Source 2](https://arxiv.org/abs/2612.44337) · [Source 3](https://github.com/dexmal/opendm) · [Source 4](https://dexmal.github.io/opendm/paper/DM1-Flash-Towards-Dexterous-Intelligence.pdf)

## Mochi 2

[Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398) · 2026-12-28 · Revised inference and hardware tables include B200 latency, embodiment-specific action spaces and joint versus end-effector control.

A causal next-frame model predicts synchronized views and robot actions, supporting both action-conditioned simulation and closed-loop control from a shared checkpoint.

**Interpretation limits.** MolmoSpaces and the 75 YAM trials use different tasks and denominators. Timing depends on the inference pipeline and hardware.


[Source 1](https://arxiv.org/html/2612.44398) · [Source 2](https://arxiv.org/abs/2612.44398) · [Source 3](https://www.genmo.ai/blog/mochi2) · [Source 4](https://www.genmo.ai/blog/mochi2/mochi2.pdf)

## AlphaBrain 2.0

[AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control](https://arxiv.org/abs/2612.45040) · 2026-12-28 · Simulation experiments and Tables 13 and 14 · RoboDojo, RoboTwin 2.0, RoboCasa365, LIBERO, LIBERO-Plus

Aligns demonstrations across embodiments and pairs a geometry-aware flow-matching expert with a fast-weight memory that adapts during long tasks.

**Interpretation limits.** The 93.06% perturbed result pools 10,030 episodes. The hardware mean and the partial-observability memory ablation use different conditions.

- **libero / AlphaBrain 2.0**: 98.3 Success (%); Primary · AlphaBrain 2.0; primary-table-checked; paper date 2026-12-28. Checked Table 13. Standard suite average. Long refers to LIBERO-10. [Original results](https://arxiv.org/html/2612.45040)
- **libero-plus / AlphaBrain 2.0**: 93.06 Success (%); Primary · AlphaBrain 2.0; primary-table-checked; paper date 2026-12-28. Checked Table 14. 9,334 successes in 10,030 episodes pooled across perturbations. [Original results](https://arxiv.org/html/2612.45040)

[Source 1](https://arxiv.org/html/2612.45040) · [Source 2](https://arxiv.org/abs/2612.45040)

## BEHAVIOR Humanoid

[BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence](https://arxiv.org/abs/2612.44088) · 2026-12-28 · Tables 2 to 4 and 6 · BEHAVIOR Humanoid

Scores ordered household subtasks and complete outcomes for agents and humanoid policies that must move and manipulate together.

**Interpretation limits.** Single-task, multitask and agentic experiments cover different subsets. Hardware transfer has a separate protocol.


[Source 1](https://arxiv.org/html/2612.44088) · [Source 2](https://arxiv.org/abs/2612.44088) · [Source 3](https://behavior-humanoid.stanford.edu/)

## ActBridge Agent

[ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation](https://arxiv.org/abs/2612.44558) · 2026-12-28 · Tables 1 to 3 and official submission logs · RoboDojo

Uses executable Python to measure a scene from camera views and masks, test reachability and coordinate two arms through a small control interface.

**Interpretation limits.** The board label ActBridge v1.0 maps to the reviewed v1.3 system. The authors separately identify an earlier nonconforming internal v1.0 run.

- **robodojo / ActBridge v1.0**: 43.48 Task progress score; sim · Agent; official-snapshot; board update 2026-12-21. Full success rate: 29.21%. The submission README ties the official 43.48 progress and 29.21% success to internal v1.3 on seed 3. The earlier internal v1.0 scored 63.29 outside the rules. Open is excluded. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/html/2612.44558) · [Source 2](https://arxiv.org/abs/2612.44558)

## RoboNCAP

[RoboNCAP: Would Your Robot Brake for a Hand? Contact, Recovery and Indirect Risk in Robot Manipulation](https://arxiv.org/abs/2612.44596) · 2026-12-28 · Main evaluation and suite breakdown · RoboNCAP, LIBERO

Replays matched encounters with a human hand to separate contact, interruption, recovery and indirect hazards during manipulation.

**Interpretation limits.** The 350 intervention groups cover 28 simulated tasks. A contact-free action can still trigger a delayed mechanism.


[Source 1](https://arxiv.org/html/2612.44596) · [Source 2](https://arxiv.org/abs/2612.44596) · [Source 3](https://blog.yanghai.xyz/RoboNCAP-Project/)

## GoodRUA

[GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents](https://arxiv.org/abs/2612.44628) · 2026-12-28 · Tables 1, 2 and 4 · LIBERO, LIBERO-PRO, LIBERO-Plus

Reallocates training rollouts toward informative layouts and distills corrections on failure-heavy cases to improve tool-use policies.

**Interpretation limits.** The matched comparison fixes the supervised initialization and optimization step. The 98.50% standard score has a different test distribution from either perturbation suite.

- **libero / Fast-RUA · Step 200**: 92 Success (%); Primary · Matched policy initialization; primary-table-checked; paper date 2026-12-28. Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. [Original results](https://arxiv.org/html/2612.44628)
- **libero / GoodRUA · Step 200**: 98.5 Success (%); Primary · Matched policy initialization; primary-table-checked; paper date 2026-12-28. Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. [Original results](https://arxiv.org/html/2612.44628)
- **libero-pro / Fast-RUA · Step 200**: 84.38 Success (%); Primary · Matched policy initialization; primary-table-checked; paper date 2026-12-28. Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. [Original results](https://arxiv.org/html/2612.44628)
- **libero-pro / GoodRUA · Step 200**: 88.12 Success (%); Primary · Matched policy initialization; primary-table-checked; paper date 2026-12-28. Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. [Original results](https://arxiv.org/html/2612.44628)
- **libero-plus / Fast-RUA · Step 200**: 83.93 Success (%); Primary · Matched policy initialization; primary-table-checked; paper date 2026-12-28. Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. [Original results](https://arxiv.org/html/2612.44628)
- **libero-plus / GoodRUA · Step 200**: 86.79 Success (%); Primary · Matched policy initialization; primary-table-checked; paper date 2026-12-28. Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. [Original results](https://arxiv.org/html/2612.44628)

[Source 1](https://arxiv.org/html/2612.44628) · [Source 2](https://arxiv.org/abs/2612.44628)

## ORA

[ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents](https://arxiv.org/abs/2612.45193) · 2026-12-28 · Controlled harness and sensing experiments · RoboDojo, RoboTwin, LIBERO-Pro

Varies calibrated spatial sensing, perception tools and program length to measure what open-weight models need to operate a robot.

**Interpretation limits.** The advantage of short programs depends on the model and the availability of calibrated measurements. The study does not isolate model scale alone.


[Source 1](https://arxiv.org/html/2612.45193) · [Source 2](https://arxiv.org/abs/2612.45193) · [Source 3](https://fastrua.ai/ora)

## OmniRUA

[OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents](https://arxiv.org/abs/2612.45239) · 2026-12-28 · Bilingual speech, interruption handling and six live tabletop tasks

Combines an anchored speech interface with adaptive computation and cache management so the robot can listen, speak and interrupt ongoing motion.

**Interpretation limits.** The six live tasks yield 167 successes in 180 trials. Issuing a halt command in 57 to 85 milliseconds does not measure mechanical stopping time.


[Source 1](https://arxiv.org/html/2612.45239) · [Source 2](https://arxiv.org/abs/2612.45239) · [Source 3](https://boss-server-ops.github.io/OmniRUA-Page/)

## η₀-RL

[η₀-RL Towards General Embodied Intelligence](https://arxiv.org/abs/2612.45317) · 2026-12-28 · Tables 1 and 5 and Appendix E · LIBERO, RoboCasa, RoboTwin 2.0, LIBERO-Pro, RoboDojo, VLABench

Uses verifiable simulator outcomes to train a general reasoning model to write, test and debug robot control programs.

**Interpretation limits.** Table 1 tests three RoboDojo tasks only. Training and evaluation budgets and the 200-task LIBERO-Pro test differ from standard LIBERO.

- **libero / η₀-RL**: 87 Success (%); Primary · Verifiable simulator rewards; primary-table-checked; paper date 2026-12-28. Checked Table 1. Standard 40 tasks. The comparison uses each agent’s native harness. See Appendix E for the token budget. [Original results](https://arxiv.org/html/2612.45317)
- **libero-pro / η₀-RL**: 82.2 Success (%); Primary · Verifiable simulator rewards; primary-table-checked; paper date 2026-12-28. Checked Table 1. 200 unseen test tasks. The comparison uses each agent’s native harness. See Appendix E for the token budget. [Original results](https://arxiv.org/html/2612.45317)

[Source 1](https://arxiv.org/html/2612.45317) · [Source 2](https://arxiv.org/abs/2612.45317) · [Source 3](https://openmoss.ai/OpenETA-RL/)

## PodeRUA

[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377) · 2026-12-28 · Tables 2 and 3 and evaluation section · LIBERO, LIBERO-PRO, RoboDojo

Interleaves image pointing and code generation so a small model can ground control primitives in the scene and check their outcomes.

**Interpretation limits.** The 2B model reports 90.2% in standard simulation and 58.7% under perturbations. The 84.4% physical result covers three Franka tasks.


[Source 1](https://arxiv.org/html/2612.45377) · [Source 2](https://arxiv.org/abs/2612.45377)

## Inverse Forcing

[Inverse Forcing for World Action Modeling](https://arxiv.org/abs/2612.44619) · 2026-12-28 · Tables 1 to 3 · RoboTwin 2.0, LIBERO-Plus, RoboCasa

Adds a training loss that reconstructs a noisy current observation from the model’s predicted future to strengthen dynamics learning.

**Interpretation limits.** The perturbation table compares each backbone with its own baseline. The extra reverse training step does not imply a required reverse rollout at deployment.

- **libero-plus / OpenWAM-α · baseline**: 67.3 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / OpenWAM-α · Inverse Forcing**: 81.9 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / Motus · baseline**: 69.6 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / Motus · Inverse Forcing**: 77.6 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / VPP2 · baseline**: 74.5 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / VPP2 · Inverse Forcing**: 75.8 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / LingBot-VA · baseline**: 68 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / LingBot-VA · Inverse Forcing**: 76.8 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / Fast-WAM · baseline**: 62.3 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)
- **libero-plus / Fast-WAM · Inverse Forcing**: 80.4 Success (%); Primary · Inverse Forcing; primary-table-checked; paper date 2026-12-28. Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. [Original results](https://arxiv.org/html/2612.44619)

[Source 1](https://arxiv.org/html/2612.44619) · [Source 2](https://arxiv.org/abs/2612.44619)

## ABot-Sim 0

[ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation](https://arxiv.org/abs/2612.45318) · 2026-12-28 · Tables 1 to 6 and real-robot evaluation · ABot-Sim 0

Uses interactive indoor assets to synthesize demonstrations and measure the effect of adding simulation data to fixed hardware datasets.

**Interpretation limits.** The transfer comparison covers three manipulation tasks. The number of object models does not specify the number of distinct object types.


[Source 1](https://arxiv.org/html/2612.45318) · [Source 2](https://arxiv.org/abs/2612.45318) · [Source 3](https://abot-world.amap.com/simulation-assets)

## MapNavBench

[MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps](https://arxiv.org/abs/2612.45578) · 2026-12-28 · Tables II and III · MapNavBench

Varies map fidelity and changes to the physical layout independently to distinguish localization errors from route selection errors.

**Interpretation limits.** Providing the current map position substantially changes performance. Pose-assisted runs should be compared separately.


[Source 1](https://arxiv.org/html/2612.45578) · [Source 2](https://arxiv.org/abs/2612.45578) · [Source 3](https://muxin-zhou.github.io/MapNavBench)

## Failure-Driven Flywheel

[Failure-Driven Flywheel](https://arxiv.org/abs/2612.46009) · 2026-12-28 · Tables 1 and 2 and challenge evaluation · RoboSynChallenge 2026

Uses diagnosed failures to decide whether to change synthetic demonstrations, retrain the representation or adjust execution rules.

**Interpretation limits.** Ten bimanual tasks yield separate outcomes for simulation and hardware. The real final covers 200 trials.


[Source 1](https://arxiv.org/html/2612.46009) · [Source 2](https://arxiv.org/abs/2612.46009)

## Gamma-Zero

[Gamma-Zero (γ₀): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265) · 2026-12-28 · Whole-body control and transfer experiments · LocoManiLab, HumanoidArena

Learns hand-object interactions from egocentric video and translates them into coordinated whole-body motion with a coarse-to-fine controller.

**Interpretation limits.** Atomic tasks, longer compositions and physical demonstrations require different coordination and evaluation budgets.


[Source 1](https://arxiv.org/html/2612.44265) · [Source 2](https://arxiv.org/abs/2612.44265) · [Source 3](https://gamma0-robotics.github.io/)

## MimicDuo

[MimicDuo: Co-Designed Differentiable Physics and Policy Learning for General Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.45358) · 2026-12-28 · Differentiable solver and motion tracking experiments · MuJoCo, MotrixSim

Propagates the state across long tracking rollouts while restricting differentiable optimization to short time windows.

**Interpretation limits.** The physics solver assumes a fixed rigid-body topology. Tracking and training speed depend on the reference library and solver implementation.


[Source 1](https://arxiv.org/html/2612.45358) · [Source 2](https://arxiv.org/abs/2612.45358) · [Source 3](https://mimicduo.github.io)

## FlashMimic

[FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL](https://arxiv.org/abs/2612.45543) · 2026-12-28 · Table 1 and cross-simulator evaluation · AMASS, Isaac Lab, MuJoCo

Pairs a residual tracking policy with channel-specific value estimates to train humanoid motion imitation efficiently.

**Interpretation limits.** The main comparison measures reference tracking. Fast training alone does not resolve contact or stability across simulators.


[Source 1](https://arxiv.org/html/2612.45543) · [Source 2](https://arxiv.org/abs/2612.45543) · [Source 3](https://flashmimic.github.io)

## HERON-E0

[HERON-E0: Scaling Unified Skill Learning for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44790) · 2026-12-28 · Tables 1 to 3 and physical loco-manipulation experiments · AMASS, CLAW, TEXEDO, OMG-Data, RoboCasa-GR1

Maps human and robot trajectories onto a common skeleton to pretrain a motion policy between task reasoning and low-level tracking.

**Interpretation limits.** The pretraining pool has roughly 10,000 hours of mixed motion. RoboCasa-GR1 uses a single seed per configuration. With full-policy fine-tuning, motion pretraining increases success from 47.7% to 59.5%.


[Source 1](https://github.com/Noetix-Robotics/HERON-E0) · [Source 2](https://arxiv.org/pdf/2612.44790) · [Source 3](https://arxiv.org/abs/2612.44790) · [Source 4](https://arxiv.org/html/2612.44790)

## VLMotion

[VLMotion: Geometry-Grounded Foundation-Model Planning for Training-Free Robotic Manipulation](https://arxiv.org/abs/2612.44968) · 2026-12-28 · Tables 1 to 3 · RoboTwin 2.0, RoboDojo, RoboCasa365

Uses geometry and language-guided visual crops to refine an agent plan from execution feedback.

**Interpretation limits.** RoboTwin and RoboDojo use fixed-base arms with RoboDawn. The mobile RGB-only RoboCasa365 study uses HexaShell instead.

- **robocasa365 / VLMotion + HexaShell**: 97.2 Success (%); Primary · VLMotion + HexaShell · Household; primary-table-checked; paper date 2026-12-28. Checked Table 3. 50 mobile single-arm RGB-only tasks. GPT-6.3-Astra high with HexaShell. Seen 97.1%, unseen 97.5%. [Original results](https://arxiv.org/html/2612.44968)
- **robotwin / VLMotion · GPT-6.3-Astra high**: 80.8 Success (%); Primary · VLMotion · Hard; primary-table-checked; paper date 2026-12-28. Checked Table 1. RoboDawn with frozen agents, no demonstrations. 50 tasks and 250 episodes. [Original results](https://arxiv.org/html/2612.44968)
- **robodojo / VLMotion · GPT-6.3-Astra high**: 30 Success (%); Primary · VLMotion · RGB-D; primary-table-checked; paper date 2026-12-28. Checked Table 2. RoboDawn harness and RGB-D observations, 210 episodes across 42 tasks. [Original results](https://arxiv.org/html/2612.44968)
- **robotwin / VLMotion · 6.1-sol max**: 46.4 Success (%); Primary · VLMotion · Hard; primary-table-checked; paper date 2026-12-28. Checked Table 1. RoboDawn with frozen agents, no demonstrations. 50 tasks and 250 episodes. [Original results](https://arxiv.org/html/2612.44968)
- **robodojo / VLMotion · 6.1-sol max**: 17.6 Success (%); Primary · VLMotion · RGB-D; primary-table-checked; paper date 2026-12-28. Checked Table 2. RoboDawn harness and RGB-D observations, 210 episodes across 42 tasks. [Original results](https://arxiv.org/html/2612.44968)

[Source 1](https://arxiv.org/html/2612.44968) · [Source 2](https://arxiv.org/abs/2612.44968)

## S²Ctrl

[S²Ctrl: Speculative Steering for Non-Blocking VLA Control](https://arxiv.org/abs/2612.45130) · 2026-12-28 · Tables 1 to 3 · LIBERO, LIBERO-PRO

Runs high-level steering alongside a frozen manipulation policy and redirects its action target when feedback warrants intervention.

**Interpretation limits.** The primary comparison uses 8,000 perturbed pairs and 2,000 standard pairs. Oracle anchors and matched runtime studies use smaller samples.

- **libero / Direct · RLinf**: 88.55 Success (%); Primary · S²Ctrl · Standard; primary-table-checked; paper date 2026-12-28. Checked Table 1c. Standard LIBERO. The two methods share 2,000 matched initial states. [Original results](https://arxiv.org/html/2612.45130)
- **libero-pro / Direct · RLinf**: 62.5 Success (%); Primary · S²Ctrl · Four perturbations; primary-table-checked; paper date 2026-12-28. Checked Table 1a. 8,000 pairs across position, task, object and language changes. Smaller steering studies have separate budgets. [Original results](https://arxiv.org/html/2612.45130)
- **libero / S²Ctrl**: 88.3 Success (%); Primary · S²Ctrl · Standard; primary-table-checked; paper date 2026-12-28. Checked Table 1c. Standard LIBERO. The two methods share 2,000 matched initial states. [Original results](https://arxiv.org/html/2612.45130)
- **libero-pro / S²Ctrl**: 65.81 Success (%); Primary · S²Ctrl · Four perturbations; primary-table-checked; paper date 2026-12-28. Checked Table 1a. 8,000 pairs across position, task, object and language changes. Smaller steering studies have separate budgets. [Original results](https://arxiv.org/html/2612.45130)

[Source 1](https://arxiv.org/html/2612.45130) · [Source 2](https://arxiv.org/abs/2612.45130) · [Source 3](https://chujie-wang.github.io/S2Ctrl/)

## MXI-Heft

[MXI-Heft: Outcome-Driven Dexterous Control from Incomplete Intents](https://arxiv.org/abs/2612.44851) · 2026-12-28 · Tables 1 to 3 · MuJoCo

Trains a dexterous controller to complete an intended outcome even when the commanded finger motion is incomplete.

**Interpretation limits.** The held-out evaluation separates tracking accuracy from completion. Success can require deviation from the specified finger positions.


[Source 1](https://arxiv.org/html/2612.44851) · [Source 2](https://arxiv.org/abs/2612.44851)

## Agent2Body

[Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots](https://arxiv.org/abs/2612.43096) · 2026-12-27 · Table 1 and whole-body evaluation · LocoManiLab

Exposes coordinated walking, posture, bimanual control and image measurements as commands that general software agents can compose.

**Interpretation limits.** The command interface supplies low-level control. Performance on unseen household tasks measures composition on that interface, separate from learning locomotion.


[Source 1](https://arxiv.org/html/2612.43096) · [Source 2](https://arxiv.org/abs/2612.43096)

## E5prit

[E5prit: Explore, Envision, Execute, Evaluate, and Evolve in 4D for Robot-Use Agents](https://arxiv.org/abs/2612.43366) · 2026-12-27 · Tables 1 to 4 · RoboDojo

An agent predicts spatial outcomes with a four-dimensional world model and stores execution experience as reusable skills and decision rules.

**Interpretation limits.** Table 2 separates the standard agent from the variant with prior benchmark practice. Their reported success rates of 96.98% and 92.83% use different conditions.


[Source 1](https://arxiv.org/html/2612.43366) · [Source 2](https://arxiv.org/abs/2612.43366) · [Source 3](https://e5prit.github.io/)

## SAGE-PhyRUA

[SAGE-PhyRUA: Physical Self-Improvement for Precision Manipulation and Force Control](https://arxiv.org/abs/2612.43622) · 2026-12-27 · Physical optical coupling and post-release power measurement

Refines contact and alignment skills from force feedback and the optical power measured after release.

**Interpretation limits.** The reported 3.467 mW is the best round mean, compared with 1.224 mW in the first successful round. It is not an average over all attempts.


[Source 1](https://arxiv.org/html/2612.43622) · [Source 2](https://arxiv.org/abs/2612.43622)

## REGAIN

[REGAIN: Understanding Failure Handling in Robot Foundation Models](https://arxiv.org/abs/2612.43849) · 2026-12-27 · Tables I to V · REGAIN

Pairs failed and repaired continuations from a common state to test streaming failure detection, takeover timing and recovery.

**Interpretation limits.** The offline repair tracks provide access to a selected intervention point. Paired online execution also measures harm to otherwise successful trials.


[Source 1](https://arxiv.org/html/2612.43849) · [Source 2](https://arxiv.org/abs/2612.43849) · [Source 3](https://regain-robotics.github.io/)

## Narua-0

[Narua-0: An Agentic-Native Model for Embodied Navigation](https://arxiv.org/abs/2612.42510) · 2026-12-26 · Tables 1 and 2 · R2R-CE, RxR-CE, Habitat

An onboard navigation model calls mapping, landmark and odometry tools to plan routes and backtrack after errors.

**Interpretation limits.** Unseen validation routes and physical deployments differ in scene layout and sensing. An external frontier model is unnecessary at deployment.


[Source 1](https://arxiv.org/html/2612.42510) · [Source 2](https://arxiv.org/abs/2612.42510)

## Masonry Dojo

[Masonry Dojo: Evaluating General-Purpose Large Language Models as Robot Policies for Precision Tasks in Construction](https://arxiv.org/abs/2612.42551) · 2026-12-26 · Tables 2 to 4 · Masonry Dojo, Isaac Sim

Tests whether direct language-model control and imitation policies can place a course of three bricks within millimeter tolerances.

**Interpretation limits.** The controller receives task dimensions and feedback. Learned baselines use 100 demonstrations. Center error alone does not measure structural quality.


[Source 1](https://arxiv.org/html/2612.42551) · [Source 2](https://arxiv.org/abs/2612.42551)

## LIBERO-Lens

[LIBERO-Lens: Benchmarking Vision-Language-Action Models under Lens Contamination](https://arxiv.org/abs/2612.42555) · 2026-12-26 · Tables II and III · LIBERO-Lens, LIBERO

Keeps lens contamination fixed throughout each rollout to measure how three defect families and three severity levels affect manipulation.

**Interpretation limits.** Each condition has 2,000 trials. Compare each model with its own clean run because camera coverage and action chunk lengths differ.

- **libero-lens / OpenVLA**: 4.9 Success (%); Primary · Lens contamination; primary-table-checked; paper date 2026-12-26. Checked Tables II and III. External camera only. Clean success is 75%. The reported mean covers nine contaminated settings at 2,000 episodes each. [Original results](https://arxiv.org/html/2612.42555)
- **libero-lens / OpenVLA-OFT**: 30 Success (%); Primary · Lens contamination; primary-table-checked; paper date 2026-12-26. Checked Tables II and III. External and wrist cameras. Clean success is 96.8%. The reported mean covers nine contaminated settings at 2,000 episodes each. [Original results](https://arxiv.org/html/2612.42555)
- **libero-lens / π0-FAST**: 42.8 Success (%); Primary · Lens contamination; primary-table-checked; paper date 2026-12-26. Checked Tables II and III. External and wrist cameras. Clean success is 84%. The reported mean covers nine contaminated settings at 2,000 episodes each. [Original results](https://arxiv.org/html/2612.42555)
- **libero-lens / π0**: 51.8 Success (%); Primary · Lens contamination; primary-table-checked; paper date 2026-12-26. Checked Tables II and III. External and wrist cameras. Clean success is 92.5%. The reported mean covers nine contaminated settings at 2,000 episodes each. [Original results](https://arxiv.org/html/2612.42555)
- **libero-lens / π0.5**: 59 Success (%); Primary · Lens contamination; primary-table-checked; paper date 2026-12-26. Checked Tables II and III. External and wrist cameras. Clean success is 96.8%. The reported mean covers nine contaminated settings at 2,000 episodes each. [Original results](https://arxiv.org/html/2612.42555)

[Source 1](https://arxiv.org/html/2612.42555) · [Source 2](https://arxiv.org/abs/2612.42555)

## LazyRUA

[LazyRUA: Why Plan Again When You Can Act?](https://arxiv.org/abs/2612.42814) · 2026-12-26 · Tables 1 and 2 · LIBERO

Updates a compact planner state after each tool result and calls the expensive planner again only when the controller needs a new decision.

**Interpretation limits.** The authors pair 400 starts. Calls drop from 8.99 to 6.62 per episode while success falls from 89.75% to 88.75%. Timing includes failures.

- **libero / Fast-RUA · Paired starts**: 89.75 Success (%); Primary · Selective replanning; primary-table-checked; paper date 2026-12-26. Checked Table 1. 400 common starts, 100 per suite. The mean of 8.99 planner calls includes failures. [Original results](https://arxiv.org/html/2612.42814)
- **libero / Static controller · Paired starts**: 86.75 Success (%); Primary · Selective replanning; primary-table-checked; paper date 2026-12-26. Checked Table 1. 400 common starts, 100 per suite. The mean of 6.76 planner calls includes failures. [Original results](https://arxiv.org/html/2612.42814)
- **libero / LazyRUA · Paired starts**: 88.75 Success (%); Primary · Selective replanning; primary-table-checked; paper date 2026-12-26. Checked Table 1. 400 common starts, 100 per suite. The mean of 6.62 planner calls includes failures. [Original results](https://arxiv.org/html/2612.42814)

[Source 1](https://arxiv.org/html/2612.42814) · [Source 2](https://arxiv.org/abs/2612.42814)

## Dive2Sky

[Dive2Sky: Onboard Closure for Agent-Operated Aerial Manipulation](https://arxiv.org/abs/2612.42826) · 2026-12-26 · Aerial manipulation experiments and Section VII · AM-Bench, CrossFly

An onboard controller checks clearance, verifies grasp outcomes and retries failed steps before continuing an aerial manipulation plan.

**Interpretation limits.** The authors report 39 successes in 40 AM-Bench trials and 36 complete missions in 48 CrossFly trials. These are simulation experiments.


[Source 1](https://arxiv.org/html/2612.42826) · [Source 2](https://arxiv.org/abs/2612.42826)

## CRANE

[CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](https://arxiv.org/abs/2612.42946) · 2026-12-26 · SO-101 hardware, per-unit calibration and transfer tasks

Grounds one demonstration per object in a wrist-camera view and executes reusable motion primitives under arm-specific calibration.

**Interpretation limits.** The seven-task transfer test succeeds in 27 of 35 attempts. Shared prompts still require local safety limits and per-unit setup.


[Source 1](https://arxiv.org/html/2612.42946) · [Source 2](https://arxiv.org/abs/2612.42946)

## MidRobo

[MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents](https://arxiv.org/abs/2612.43021) · 2026-12-26 · Tables 1, 2 and 5 to 7 · RoboTwin, LIBERO-120, RoboDojo-87

Converts heterogeneous robot logs into executable, verifiable coding examples for intermediate training before closed-loop policy optimization.

**Interpretation limits.** Table 2 separates valid programs and object displacement from successful grasps. On the unseen dual-arm setup displacement does not yield a completed grasp.


[Source 1](https://arxiv.org/html/2612.43021) · [Source 2](https://arxiv.org/abs/2612.43021) · [Source 3](https://humyushi.github.io/MidRobo/)

## RUA-RSI

[RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves](https://arxiv.org/abs/2612.43061) · 2026-12-26 · Tables 1 to 4 and transfer evaluation · LIBERO-MAX, LIBERO-PRO, LIBERO-Plus, RoboCasa365, RoboDojo

Builds a rehearsal scene from the opening observation and iteratively tests and edits control code before executing on the target.

**Interpretation limits.** The 640 simulated starts cover three perturbation suites. The Franka comparison uses ten trials per method, with 10, 5 and 0 successes for rehearsal, live control and one draft.


[Source 1](https://arxiv.org/html/2612.43061) · [Source 2](https://arxiv.org/abs/2612.43061) · [Source 3](https://rua-rsi.github.io/)

## ThinkBackVLA

[ThinkBackVLA: Reason What Broke, Return to the Familiar for Retraining-Free Adaptation to Compound Mid-Task Changes](https://arxiv.org/abs/2612.42533) · 2026-12-26 · Tables I and III · LIBERO-Object

Tracks what failed in an object manipulation plan, repairs the affected source, action or destination and retries the remaining steps.

**Interpretation limits.** The recovery study uses privileged simulator information. The results do not establish autonomous recovery from physical camera inputs.


[Source 1](https://arxiv.org/html/2612.42533) · [Source 2](https://arxiv.org/abs/2612.42533)

## FakeVLA

[FakeVLA: A Probe for Analyzing Visual Representations for Robot Actions](https://arxiv.org/abs/2612.42822) · 2026-12-26 · Tables 2 and 3 and transfer experiments · LIBERO-Spatial

Freezes visual encoders and varies the action learner and visual perturbations to test which pretraining signals transfer to manipulation.

**Interpretation limits.** A frozen representation probe has a different adaptation budget from training the entire policy.


[Source 1](https://arxiv.org/html/2612.42822) · [Source 2](https://arxiv.org/abs/2612.42822)

## AnchorWAM

[AnchorWAM: Imagining Key Events for Faster and Reliable Robotic Manipulation](https://arxiv.org/abs/2612.42918) · 2026-12-26 · Tables 1, 3 and 4 · LIBERO, LIBERO-Plus, RoboCasa

Preserves dense action targets near grasps and releases while skipping intermediate motion elsewhere and using predicted key events as goals.

**Interpretation limits.** The matched Fast-WAM comparison separates full-suite and Long results. The real-robot timing study uses a table-tidying task.

- **libero / Fast-WAM · Anchor study**: 97.2 Success (%); Primary · Key event timing; primary-table-checked; paper date 2026-12-26. Checked Table 1. The authors evaluate both methods. Long alone yields 95.2%. The aggregate is the paper value. [Original results](https://arxiv.org/html/2612.42918)
- **libero-plus / Fast-WAM · Anchor study**: 70.04 Success (%); Primary · Key event timing; primary-table-checked; paper date 2026-12-26. Checked Table 1. The authors evaluate both methods. Long alone yields 59.83%. The aggregate is the paper value. [Original results](https://arxiv.org/html/2612.42918)
- **libero / AnchorWAM · Anchor study**: 97.8 Success (%); Primary · Key event timing; primary-table-checked; paper date 2026-12-26. Checked Table 1. The authors evaluate both methods. Long alone yields 96.6%. The aggregate is the paper value. [Original results](https://arxiv.org/html/2612.42918)
- **libero-plus / AnchorWAM · Anchor study**: 80.41 Success (%); Primary · Key event timing; primary-table-checked; paper date 2026-12-26. Checked Table 1. The authors evaluate both methods. Long alone yields 76.18%. The aggregate is the paper value. [Original results](https://arxiv.org/html/2612.42918)

[Source 1](https://arxiv.org/html/2612.42918) · [Source 2](https://arxiv.org/abs/2612.42918)

## Physical inference audit

[What Physics Do Embodied In-Context Learners Infer from Demonstrations?](https://arxiv.org/abs/2612.42983) · 2026-12-26 · Tables 1 and 2 and object substitution tests · MuJoCo

Changes object identity and dynamics independently to test whether an in-context learner infers a physical law or relies on familiar appearance.

**Interpretation limits.** Inferring a continuous parameter does not guarantee that the learner replaces a familiar law of motion.


[Source 1](https://arxiv.org/html/2612.42983) · [Source 2](https://arxiv.org/abs/2612.42983)

## Verifiable Experience

[Scaling Physical Intelligence through Verifiable Experience](https://arxiv.org/abs/2612.41881) · 2026-12-25 · Tables 1 and 4 to 9 · RoboDojo, RoboLab-120, LIBERO, LIBERO-Plus, LIBERO-PRO, LIBERO-Pro 2.0, RoboTwin 2.0, NAVSIM v1, NAVSIM v2

Evolves local controllers in calibrated simulation using deployment observations, then uses hardware errors to refine the simulator. Search runs offline.

**Interpretation limits.** Development, blind holdout and full-suite episodes measure different degrees of exposure. The cloud-free controller still depends on upstream search.

- **libero / Verifiable Experience · v304**: 100 Success (%); Primary · Frozen v304; primary-table-checked; paper date 2026-12-25. Checked Table 6, panel A. Frozen full evaluation with 2,000 of 2,000 successes. Excludes development runs and the 56-episode blind subset. [Original results](https://arxiv.org/html/2612.41881)
- **libero-plus / Verifiable Experience · v304**: 87.7 Success (%); Primary · Frozen v304; primary-table-checked; paper date 2026-12-25. Checked Table 6, panel A. Frozen full evaluation with 8,797 of 10,030 successes. Excludes development runs and the 56-episode blind subset. [Original results](https://arxiv.org/html/2612.41881)
- **libero-pro / Verifiable Experience · v304**: 87.6 Success (%); Primary · Frozen v304; primary-table-checked; paper date 2026-12-25. Checked Table 6, panel A. Frozen full evaluation with 1,751 of 2,000 successes. Excludes development runs and the 56-episode blind subset. [Original results](https://arxiv.org/html/2612.41881)
- **libero-pro2 / Verifiable Experience · v304**: 79.3 Success (%); Primary · Frozen v304; primary-table-checked; paper date 2026-12-25. Checked Table 6, panel A. Frozen full evaluation with 8,068 of 10,170 successes. Excludes development runs and the 56-episode blind subset. [Original results](https://arxiv.org/html/2612.41881)

[Source 1](https://www.synthoid.cn/verifiable-experience-rsi/) · [Source 2](https://www.synthoid.cn/verifiable-experience-rsi/paper/Scaling_Physical_Intelligence_Technical_Report.pdf) · [Source 3](https://arxiv.org/abs/2612.41881) · [Source 4](https://arxiv.org/html/2612.41881)

## DexHarness

[DexHarness: Harness Learning for Dexterous Manipulation](https://arxiv.org/abs/2612.42300) · 2026-12-25 · Figure 5, Table 1 and physical transfer experiments · DexBench, HandsOn Core-50

A coding agent revises shared perception and hand-motion tools from rollout failures, then optimizes one skill per task with frozen controller weights.

**Interpretation limits.** The 300 DexBench trials use selected generalization scenes. Inference pauses simulation. Eight HandsOn tasks and ten physical trials have different interfaces.


[Source 1](https://krafton.ai/blog/dexharness/) · [Source 2](https://krafton.ai/blog/dexharness/dexharness-technical-report.pdf) · [Source 3](https://arxiv.org/abs/2612.42300) · [Source 4](https://arxiv.org/html/2612.42300)

## Uni-MemRSI

[Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents](https://arxiv.org/abs/2612.41662) · 2026-12-25 · Table 1 · RoboDojo

Stores reusable tools and task memories outside a fixed planner and binds them to objects in each new scene.

**Interpretation limits.** The authors flag different rules for their 94.89 progress and 93.79% success. The result is separate from standard Agent submissions.


[Source 1](https://arxiv.org/html/2612.41662) · [Source 2](https://arxiv.org/abs/2612.41662)

## JoyBench 1.0

[JoyBench 1.0: A Benchmark and Paired Egocentric Dataset for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.41875) · 2026-12-25 · Tables 1 and 2 · JoyBench 1.0, FastSim

Pairs egocentric human demonstrations with simulated household tasks that progress from stationary manipulation to cross-room execution.

**Interpretation limits.** The main evaluation spans twenty tasks. Tested policies did not complete the mobile tasks, so a fixed-arm score alone understates the difficulty.


[Source 1](https://arxiv.org/html/2612.41875) · [Source 2](https://arxiv.org/abs/2612.41875)

## EvoPMG-Nav

[EvoPMG-Nav: Recursive Self-Improvement for Navigation over Physical Memory Graphs](https://arxiv.org/abs/2612.42242) · 2026-12-25 · Table I and route evaluation · Isaac Sim

Combines a persistent depth-based spatial graph with a memory of failed navigation decisions and offline revisions to the recovery logic.

**Interpretation limits.** The evaluation uses nine unseen routes across four simulated buildings. Updating decision memory does not establish weight adaptation.


[Source 1](https://arxiv.org/html/2612.42242) · [Source 2](https://arxiv.org/abs/2612.42242)

## EEAfford

[EEAfford: A Benchmark for Multi-End-Effector 3D Affordance Grounding](https://arxiv.org/abs/2612.41753) · 2026-12-25 · Dataset construction and Table 2 · EEAfford

Predicts both feasible contact regions and whether a given end effector can perform the requested manipulation on a three-dimensional object.

**Interpretation limits.** The records include infeasible pairings. Mask overlap alone cannot score rejection of an unsuitable gripper.


[Source 1](https://arxiv.org/html/2612.41753) · [Source 2](https://arxiv.org/abs/2612.41753)

## DexWAR

[DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement](https://arxiv.org/abs/2612.41909) · 2026-12-25 · Tables I to III · DexSuite, DexJoCo

Uses a predictive world model to score the risk of failure and refine action sequences for dexterous manipulation.

**Interpretation limits.** The hardware experiment reports 41.5% mean success. The simulated tasks use distinct object and scene randomization settings.


[Source 1](https://arxiv.org/html/2612.41909) · [Source 2](https://arxiv.org/abs/2612.41909)

## ImiAgent

[ImiAgent: Geometry-Grounded Agentic Imitation for Robotic Manipulation](https://arxiv.org/abs/2612.41945) · 2026-12-25 · Tables I and II · RoboDojo

Extracts geometric constraints from demonstrations and uses measurement tools to reconstruct interactions in a new scene.

**Interpretation limits.** The four-task study provides demonstration information. It cannot be ranked against the full official Agent evaluation.


[Source 1](https://arxiv.org/html/2612.41945) · [Source 2](https://arxiv.org/abs/2612.41945)

## TrajScale-VLA

[TrajScale-VLA: Trajectory Aligned Scale Autoregressive Action Generation for Vision-Language-Action Models](https://arxiv.org/abs/2612.42222) · 2026-12-25 · Tables 1, 2 and 4 · LIBERO, RoboCasa-GR1

Supervises a hierarchy of action tokens with coarse trajectory targets and restores local motion detail through subsequent predictions.

**Interpretation limits.** Table 1 reports four standard suites. Inference latency is measured per action chunk and depends on decoding settings.

- **libero / TrajScale-VLA**: 98.4 Success (%); Primary · Trajectory hierarchy; primary-table-checked; paper date 2026-12-25. Checked Table 1. Four suites with coarse-to-fine action tokens. No additional pretraining indicated in this comparison. [Original results](https://arxiv.org/html/2612.42222)

[Source 1](https://arxiv.org/html/2612.42222) · [Source 2](https://arxiv.org/abs/2612.42222)

## Code2World2Action

[Code2World2Action: Code-Guided World Action Models](https://arxiv.org/abs/2612.42338) · 2026-12-25 · Tables 1 to 3 · RoboTwin 2.0, MuJoCo

Runs code in a scene twin to generate a reference video that conditions the downstream action model.

**Interpretation limits.** Seven unseen simulated tasks and the 30 physical can-placement trials cover different forms of transfer. Reference construction is part of the pipeline.


[Source 1](https://arxiv.org/html/2612.42338) · [Source 2](https://arxiv.org/abs/2612.42338)

## GroundedRUA

[GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.41331) · 2026-12-24 · Section 3.1 and main evaluation (BEHAVIOR-1K).

Checks coupled reachability, diagnoses failed effects after motion and preserves earlier progress using local observations and robot state.

**Interpretation limits.** The 300 episodes span 100 tasks. A second attempt changes the budget. The continuity ablation covers only 20 tasks.

- **behavior1k / GroundedRUA · Single attempt**: 70.7 Success (%); Primary · GPT-6.2-Sol Max; primary-table-checked; paper date 2026-12-24. Checked Table 1. 100 tasks in the 2026 challenge. Binary success with a fixed model. Mean progress is a separate metric. [Original results](https://arxiv.org/html/2612.41331)
- **behavior1k / GroundedRUA · Pass@2**: 78 Success (%); Primary · GPT-6.2-Sol Max; primary-table-checked; paper date 2026-12-24. Checked Table 1. 100 tasks in the 2026 challenge. Binary success with a fixed model. Mean progress is a separate metric. [Original results](https://arxiv.org/html/2612.41331)

[Source 1](https://arxiv.org/html/2612.41331) · [Source 2](https://arxiv.org/abs/2612.41331)

## AWKN-Mark

[AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation](https://arxiv.org/abs/2612.41209) · 2026-12-24 · Task definitions and real-to-simulation validation (AWKN-Mark).

Scores physical milestones in humanoid mobile manipulation and advances instructions as the robot satisfies each stage.

**Interpretation limits.** The 62 stages cover 18 tasks on the EngineAI T800 Pro. Agreement with hardware depends on the selected tasks and real-to-simulation alignment.


[Source 1](https://arxiv.org/html/2612.41209) · [Source 2](https://arxiv.org/abs/2612.41209) · [Source 3](https://engineai-robotics.github.io/Awaken)

## Anchor Preemption

[When Should Robot-Use Agents Forget?](https://arxiv.org/abs/2612.41181) · 2026-12-24 · Table 5 (LIBERO-MAX).

Uses visual evidence of a lost grasp to stop motion and clear obsolete dialogue before the agent plans again.

**Interpretation limits.** Success improves on scheduled slips but indiscriminate clearing harms intact grasps. The mixture of events affects the pooled rate.


[Source 1](https://arxiv.org/html/2612.41181) · [Source 2](https://arxiv.org/abs/2612.41181)

## MF-OPD

[MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs](https://arxiv.org/abs/2612.41128) · 2026-12-24 · Table 1 (RoboTwin 2.0).

Turns deterministic flow sampling into a stochastic process and distills specialist teachers into one multi-task policy on its own sampled actions.

**Interpretation limits.** The mean in Table 1 covers four tasks only. Single-task experts have a different parameter budget from the shared policy.

- **robotwin / MF-OPD**: 80.3 Success (%); Primary · Multi-task distillation; primary-table-checked; paper date 2026-12-24. Checked Table 1. One shared policy on the four listed tasks. The specialists are evaluated separately. [Original results](https://arxiv.org/html/2612.41128)

[Source 1](https://arxiv.org/html/2612.41128) · [Source 2](https://arxiv.org/abs/2612.41128)

## ETA0

[$η_0$: On the Emergence of Robot Use Capabilities in Agentic Models](https://arxiv.org/abs/2612.40976) · 2026-12-24 · Tables 3 and 4 (LIBERO, LIBERO-Pro, RoboCasa).

Operates through a shared measurement and motion interface. Fine-tuning on 2,083 successful trajectories from 38 simulation tasks tests transfer to kitchen manipulation.

**Interpretation limits.** Table 3 separates the Long subset from aggregate results. Table 4 covers five shifts and 1,000 trials. Physical transfer and one-shot writing have separate protocols.

- **libero / ETA0**: 88.5 Success (%); Primary · OpenETA; primary-table-checked; paper date 2026-12-24. Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. [Original results](https://arxiv.org/html/2612.40976)
- **libero / ETA0**: 69 Success (%); Primary · OpenETA; primary-table-checked; paper date 2026-12-24. Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. [Original results](https://arxiv.org/html/2612.40976)
- **libero-pro / ETA0**: 82 Success (%); Primary · OpenETA; primary-table-checked; paper date 2026-12-24. Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. [Original results](https://arxiv.org/html/2612.40976)
- **libero-pro / ETA0**: 51.6 Success (%); Primary · OpenETA; primary-table-checked; paper date 2026-12-24. Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. [Original results](https://arxiv.org/html/2612.40976)

[Source 1](https://arxiv.org/html/2612.40976) · [Source 2](https://arxiv.org/abs/2612.40976)

## MoRA-World

[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964) · 2026-12-24 · Mobile robot training data (AgiBotWorld2025).

Generates future views conditioned on actions and distills causal generation to four denoising steps per chunk for interactive practice.

**Interpretation limits.** Live virtual reality operation measures frame rate. Section 7.5 separately assesses policies operating on generated observations.


[Source 1](https://arxiv.org/html/2612.40964) · [Source 2](https://arxiv.org/abs/2612.40964) · [Source 3](https://morphi-ai.github.io/world-engine/)

## WorldPACE

[WorldPACE: Physically Aligned Post-Training for Reliable World Modeling](https://arxiv.org/abs/2612.40834) · 2026-12-24 · Evaluation (WorldArena 2.0).

Post-trains predictive models to improve physical consistency as well as perceptual quality in generated interactions.

**Interpretation limits.** Prediction scores on held-out scenes and physical manipulation video do not establish closed-loop task success.


[Source 1](https://arxiv.org/html/2612.40834) · [Source 2](https://arxiv.org/abs/2612.40834)

## ORIGIN-0

[ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796) · 2026-12-24 · Tables 8 through 11 (LIBERO, LIBERO-Plus, RoboTwin 2.0, RoboDojo). Table 7 (AlpaSim).

Pretrains a space-time-action transformer to predict future latent representations across embodiments and supports both action prediction and world modeling.

**Interpretation limits.** The 50-task bimanual evaluation and the three-seed RoboDojo study use different protocols. Table 10 includes Open and reports success before progress.

- **robotwin / ORIGIN-0**: 73.69 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-12-24. Checked Table 9. 1.3B policy trained jointly on clean demonstrations across 50 tasks. [Original results](https://arxiv.org/html/2612.40796)
- **robodojo / ORIGIN-0**: 27.07 Task progress score; Primary · Five dimensions with Open; primary-table-checked; paper date 2026-12-24. Full success rate: 21.75%. Checked Table 10. Five dimensions including Open. Table 10 places success before progress. No official submission inferred. [Original results](https://arxiv.org/html/2612.40796)
- **libero-plus / ORIGIN-0**: 78.1 Success (%); Primary · Zero-shot robustness; primary-table-checked; paper date 2026-12-24. Checked Table 8. Overall across seven perturbation types. [Original results](https://arxiv.org/html/2612.40796)

[Source 1](https://arxiv.org/html/2612.40796) · [Source 2](https://arxiv.org/abs/2612.40796)

## Obs2Act

[Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback](https://arxiv.org/abs/2612.40783) · 2026-12-24 · Simulation evaluation (RoboDojo, UniVTAC).

Updates perception programs and symbolic memory together across attempts while keeping the model parameters fixed.

**Interpretation limits.** Five RoboDojo tasks use three layouts each. An offline question study of hidden state tests memory separately from closed-loop manipulation.


[Source 1](https://arxiv.org/html/2612.40783) · [Source 2](https://arxiv.org/abs/2612.40783)

## R3M-WAM

[R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation](https://arxiv.org/abs/2612.40741) · 2026-12-24 · Table 1 (RMBench).

Uses auxiliary supervision beyond action denoising to teach recurrent memory to distinguish similar observations with different histories.

**Interpretation limits.** Table 1 uses different recurrent cores and history strides for task-specific and joint training. Physical experiments test a separate deployment setting.

- **rmbench / R3M-WAM · Per-task GRU**: 66.6 Success (%); Primary · History supervision; primary-table-checked; paper date 2026-12-24. Checked Table 2. Nine task-specific checkpoints in the GRU condition and one shared checkpoint in the Mamba2 condition. [Original results](https://arxiv.org/html/2612.40741)
- **rmbench / R3M-WAM · Joint Mamba2**: 61.1 Success (%); Primary · History supervision; primary-table-checked; paper date 2026-12-24. Checked Table 2. Nine task-specific checkpoints in the GRU condition and one shared checkpoint in the Mamba2 condition. [Original results](https://arxiv.org/html/2612.40741)

[Source 1](https://arxiv.org/html/2612.40741) · [Source 2](https://arxiv.org/abs/2612.40741)

## LitchiCore

[LitchiCore: A Task-Oriented Physics Engine for Real-to-Sim-to-Real Robot Learning](https://arxiv.org/abs/2612.40699) · 2026-12-24 · Table 2, six tasks across 120 physical trials.

Composes task-specific physics solvers, fits parameters to measurements and tests policies trained in simulation on held-out hardware.

**Interpretation limits.** Table 2 reports 99 successes in 120 physical trials across six tasks. The aggregate mixes policy types and task-specific sample sizes.


[Source 1](https://github.com/Litchi-AI/LitchiCore) · [Source 2](https://arxiv.org/pdf/2612.40699) · [Source 3](https://arxiv.org/abs/2612.40699)

## SteerWBC

[SteerWBC: Precise and Steerable Whole-Body Control for Humanoids](https://arxiv.org/abs/2612.40660) · 2026-12-24 · Domain-focused curation (MotionDecode, BONES-SEED). Demonstration replay evaluation (EgoDex, HiFi-UMI-2K, Humanoid Everyday H1-2).

Provides whole-body control from sparse motion commands so demonstrations from other robots can drive a humanoid.

**Interpretation limits.** Direct replay and execution under a closed-loop policy use different feedback. The physical evaluation uses a Unitree G1.


[Source 1](https://arxiv.org/html/2612.40660) · [Source 2](https://arxiv.org/abs/2612.40660) · [Source 3](https://steerwbc.github.io/)

## Auriga-Atom

[Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation](https://arxiv.org/abs/2612.40608) · 2026-12-24 · Tables 3 and D.4 (RoboDojo).

Coordinates a deliberative planner with a reactive manipulation policy using confidence checks to control delegation and handback.

**Interpretation limits.** Table 3 covers 800 episodes on 16 selected tasks. A separate planner substitution experiment disables the gate for 45 episodes.


[Source 1](https://arxiv.org/html/2612.40608) · [Source 2](https://arxiv.org/abs/2612.40608) · [Source 3](https://github.com/lose4578/Auriga)

## JASPER

[JASPER: Joint Action-State Prediction with Embedding Regularization](https://arxiv.org/abs/2612.40588) · 2026-12-24 · Table 1 and Section 4.1 (DOMINO, PushT).

Learns control-relevant latent states and actions jointly and lets the controller read imagined future representations during inference.

**Interpretation limits.** The 40-task ablation hides the imagined future. Pairwise wins against other policies measure a different comparison from the gain over this ablation.


[Source 1](https://arxiv.org/html/2612.40588) · [Source 2](https://arxiv.org/abs/2612.40588)

## LoopRUA

[LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](https://arxiv.org/abs/2612.40549) · 2026-12-24 · Tables I and II separate the PhyRC Phase 1 challenge ranking and an offline comparison of perception systems.

Tests hypotheses in simulation and revises programs, tools and memory for two mobile manipulators dressing a seated manikin. The coding model stays frozen.

**Interpretation limits.** The authors report full points on every hidden layout in Phase 1. The development loop includes human supervision and the challenge ranks throughput separately.


[Source 1](https://arxiv.org/html/2612.40549) · [Source 2](https://arxiv.org/abs/2612.40549)

## WEDex

[WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?](https://arxiv.org/abs/2612.40532) · 2026-12-24 · Sections 3 and 4 (WEDex).

Gives frontier models a common interface to two five-fingered hands and scores physical trials against task-specific steps.

**Interpretation limits.** The full comparison uses 2,310 runs across 33 tasks. The 4,305 total includes other settings. Human judgments of partial steps differ from full success.

- **wedex / Astra 6.3**: 45.2 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 149 of 330 physical trials succeeded. Human-rated step completion was 61.5%. [Original results](https://arxiv.org/html/2612.40532)
- **wedex / Astra 6.2**: 35.5 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 117 of 330 physical trials succeeded. Human-rated step completion was 49.9%. [Original results](https://arxiv.org/html/2612.40532)
- **wedex / Sol 6.2**: 20.3 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 67 of 330 physical trials succeeded. Human-rated step completion was 39.5%. [Original results](https://arxiv.org/html/2612.40532)
- **wedex / Fable 5.2**: 17.9 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 59 of 330 physical trials succeeded. Human-rated step completion was 32.9%. [Original results](https://arxiv.org/html/2612.40532)
- **wedex / Neon**: 15.5 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 51 of 330 physical trials succeeded. Human-rated step completion was 33.5%. [Original results](https://arxiv.org/html/2612.40532)
- **wedex / Opus 5.5**: 9.1 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 30 of 330 physical trials succeeded. Human-rated step completion was 20.6%. [Original results](https://arxiv.org/html/2612.40532)
- **wedex / Carbon**: 4.8 Success (%); Primary · Full harness; primary-table-checked; paper date 2026-12-24. Checked Table 2. 16 of 330 physical trials succeeded. Human-rated step completion was 14%. [Original results](https://arxiv.org/html/2612.40532)

[Source 1](https://arxiv.org/html/2612.40532) · [Source 2](https://arxiv.org/abs/2612.40532) · [Source 3](https://worldengine.ai/wedex/)

## Semi-Supervised IDM

[Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions](https://arxiv.org/abs/2612.40520) · 2026-12-24 · Action reconstruction from human video and transfer to policy training.

Uses unlabeled human videos alongside labeled examples to infer actions for policy training.

**Interpretation limits.** Agreement with tracked actions measures label quality. Downstream policy evaluation tests whether those errors affect control.


[Source 1](https://arxiv.org/html/2612.40520) · [Source 2](https://arxiv.org/abs/2612.40520) · [Source 3](https://semi-supervised-idm.github.io/)

## SkydivetoLab

[SkydivetoLab: From Screen Actions to Robot Motion and Scientific Measurements](https://arxiv.org/abs/2612.40507) · 2026-12-24 · Task setup (SkydivetoLab).

Links screen actions to simulated robot movements and measurements to locate errors between interface targeting and physical procedures.

**Interpretation limits.** Ten agents attempt four robot and four software tasks. The paired intervention examines 18 trials and changes how buttons are activated.


[Source 1](https://arxiv.org/html/2612.40507) · [Source 2](https://arxiv.org/abs/2612.40507) · [Source 3](https://haochengwang23.github.io/SkydivetoLab/)

## STARS*

[STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](https://arxiv.org/abs/2612.40330) · 2026-12-24 · Disassembly on previously unseen boards, including token cost per success.

Stages industrial disassembly and uses execution experience to refine precise actions on previously unseen products.

**Interpretation limits.** The unseen-board comparison covers five boards. Token use is measured per successful task and depends on failures.


[Source 1](https://arxiv.org/html/2612.40330) · [Source 2](https://arxiv.org/abs/2612.40330) · [Source 3](https://stars-disassembly.github.io)

## Open-Ended Capability Expansion

[Open-Ended Capability Expansion for Robots with General-Purpose Agents](https://arxiv.org/abs/2612.40243) · 2026-12-24 · Held-out execution and G1 skill acquisition with and without access to public resources.

Tests whether a general-purpose agent can acquire existing tools, adapt them to new robot requirements and save executable procedures.

**Interpretation limits.** Inspection requirements and the available external resources change across tasks. The agent can use pretrained skills or train specialist models.


[Source 1](https://arxiv.org/html/2612.40243) · [Source 2](https://arxiv.org/abs/2612.40243)

## VoxWAM

[VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB](https://arxiv.org/abs/2612.40194) · 2026-12-24 · Tables 1, 4 and 5 (LIBERO, LIBERO-Plus, RoboTwin 2.0).

Learns action-conditioned semantic occupancy from calibrated color views. A policy reads spatial memory without decoding future observations during control.

**Interpretation limits.** The geometric field supplies supervision. The deployment pipeline estimates depth from color. Table 4 uses only 1,506 shifted scenarios.

- **robotwin / VoxWAM · RGB**: 92.8 Success (%); Primary · Calibrated views; primary-table-checked; paper date 2026-12-24. Checked Table 1. Color observations with inferred geometry. The authors give separate test rates without a combined mean. [Original results](https://arxiv.org/html/2612.40194)
- **robotwin / VoxWAM · RGB**: 92.3 Success (%); Primary · Calibrated views; primary-table-checked; paper date 2026-12-24. Checked Table 1. Color observations with inferred geometry. The authors give separate test rates without a combined mean. [Original results](https://arxiv.org/html/2612.40194)
- **libero / VoxWAM · RGB**: 98.65 Success (%); Primary · Calibrated views; primary-table-checked; paper date 2026-12-24. Checked Table 1. Aggregate from calibrated color inputs with estimated geometry. [Original results](https://arxiv.org/html/2612.40194)
- **libero-plus / VoxWAM · RGB**: 82.51 Success (%); Primary · Calibrated views; primary-table-checked; paper date 2026-12-24. Checked Table 1. Full shifted suite. Table 4 uses a smaller ablation subset. [Original results](https://arxiv.org/html/2612.40194)

[Source 1](https://arxiv.org/html/2612.40194) · [Source 2](https://arxiv.org/abs/2612.40194)

## W-WAM and Q-VLA

[WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454) · 2026-12-24 · Tables 1 to 5 on LIBERO, LIBERO-Plus, LIBERO-Pro, RoboTwin 2.0, RoboCasa.

Pairs video and vision-language backbones with action experts of identical design. Standard W-WAM predicts future frames during training and acts directly on current observations at deployment.

**Interpretation limits.** The variant that attends to future video tokens during inference has another compute budget. Four physical tasks and 114 simulated tasks have different distributions.

- **libero / W-WAM**: 97.3 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 1. Matched demonstrations, training schedule and action expert design. Future supervision at training only. [Original results](https://arxiv.org/html/2612.41454)
- **robotwin / W-WAM**: 91.91 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 2. Matched demonstrations, training schedule and action expert design. Future supervision at training only. 50 tasks with 100 episodes per task under each condition. Joint training on 50 clean and 500 randomized demonstrations per task. [Original results](https://arxiv.org/html/2612.41454)
- **libero-plus / W-WAM**: 71.05 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 4. Matched demonstrations, training schedule and action expert design. Future supervision at training only. Seven perturbation categories. [Original results](https://arxiv.org/html/2612.41454)
- **libero-pro / W-WAM**: 43.55 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 5. Matched demonstrations, training schedule and action expert design. Future supervision at training only. Object, Swap, Language, Task and Environment. [Original results](https://arxiv.org/html/2612.41454)
- **libero / Q-VLA**: 96.25 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 1. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. [Original results](https://arxiv.org/html/2612.41454)
- **robotwin / Q-VLA**: 89.06 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 2. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. 50 tasks with 100 episodes per task under each condition. Joint training on 50 clean and 500 randomized demonstrations per task. [Original results](https://arxiv.org/html/2612.41454)
- **libero-plus / Q-VLA**: 64.62 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 4. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. Seven perturbation categories. [Original results](https://arxiv.org/html/2612.41454)
- **libero-pro / Q-VLA**: 34.47 Success (%); Primary · Matched backbones study; primary-table-checked; paper date 2026-12-24. Checked Table 5. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. Object, Swap, Language, Task and Environment. [Original results](https://arxiv.org/html/2612.41454)

[Source 1](https://arxiv.org/html/2612.41454) · [Source 2](https://arxiv.org/abs/2612.41454)

## Motion World Models

[Motion World Models for Robot Control](https://arxiv.org/abs/2612.41448) · 2026-12-24 · Control and video prediction experiments on CALVIN, DROID.

Predicts appearance, geometry and motion together across tiled camera views. An action expert reads the internal features to generate a chunk in one pass.

**Interpretation limits.** The one-pass claim applies to the action expert. The video model and the color-only baseline use different prediction targets.


[Source 1](https://arxiv.org/html/2612.41448) · [Source 2](https://arxiv.org/abs/2612.41448) · [Source 3](https://lostxine.github.io/MWMs/)

## Seasoned Place

[Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](https://arxiv.org/abs/2612.41439) · 2026-12-24 · Five place-history tasks on Seasoned Place.

Links recurring observations of objects with activity events to evaluate reasoning about how a familiar place changes over time.

**Interpretation limits.** The 180 sessions cover two rooms. Separating time from event context tests whether predictions depend on recurring schedules.


[Source 1](https://arxiv.org/html/2612.41439) · [Source 2](https://arxiv.org/abs/2612.41439)

## RUA-R1

[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437) · 2026-12-24 · Version 2, Tables 2, 10 and 13 to 15. Nine simulation benchmarks and transfer to four physical platforms.

Trains a 27B robot-use agent with online rewards across seven simulators. Shared coordinates and action chunks support asynchronous exploration across ten embodiments.

**Interpretation limits.** The 57.3 average mixes eight success rates with canvas similarity. The 89.0% standard and 83.8% perturbation results use 200 and 780 episodes respectively.

- **libero / RUA-R1 · Stage 2**: 89 Success (%); Primary · Seven simulators; primary-table-checked; paper date 2026-12-24. Version 2, Table 13. 200 episodes across four suites. Five starts per task at indices 40 to 44. Calibrated RGB-D with segmentation. [Original results](https://arxiv.org/html/2612.41437v2)
- **libero-pro / RUA-R1 · Stage 2**: 83.8 Success (%); Primary · Seven simulators; primary-table-checked; paper date 2026-12-24. Version 2, Table 13. 780 episodes on 156 valid tasks. Four empty initial-state arrays excluded. Appearance, spatial swap, language and task shifts. Up to four actions per call and 100 turns. [Original results](https://arxiv.org/html/2612.41437v2)
- **robotwin / RUA-R1 · Stage 2**: 60.2 Success (%); Primary · Cross-simulator agent; primary-table-checked; paper date 2026-12-24. Version 2, Tables 2 and 10. 50 tasks, 249 valid episodes out of 250. One simulator timeout excluded. Horizon of 100 turns. [Original results](https://arxiv.org/html/2612.41437v2)
- **robolab / RUA-R1 · Stage 2**: 66.7 Success (%); Primary · Seven simulators; primary-table-checked; paper date 2026-12-24. Version 2, Table 14. Task success across difficulty tiers. Native subgoal score is 78.7. [Original results](https://arxiv.org/html/2612.41437v2)
- **robodojo / RUA-R1 · Stage 2**: 16 Task progress score; Primary · Five dimensions; primary-table-checked; paper date 2026-12-24. Full success rate: 13.7%. Version 2, Table 14. 270 episodes with seed 0 and held-out layouts 20 to 24. Macro average includes Open. Uses calibrated depth. [Original results](https://arxiv.org/html/2612.41437v2)

[Source 1](https://arxiv.org/html/2612.41437v2) · [Source 2](https://arxiv.org/abs/2612.41437) · [Source 3](https://rua-r1.github.io)

## ProDigi

[ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](https://arxiv.org/abs/2612.41434) · 2026-12-24 · Simulation and transfer experiments on RoboLab-120, RoboLab-Dex.

Builds perception and grasping programs before seeing a task. During execution the agent replans one second of motion for 57 joints from camera images and joint measurements.

**Interpretation limits.** The simulated robot performs 120 tasks. The hardware comparison covers five tasks with 12 successes in 15 trials.

- **robolab-dex / ProDigi**: 91.7 Success (%); Primary · Default instructions; primary-table-checked; paper date 2026-12-24. Checked Table 1. 110 of 120 tasks with Proception 1. The authors separately report 113 after scoring corrections. The standard single-arm setup is different. [Original results](https://arxiv.org/html/2612.41434)

[Source 1](https://arxiv.org/html/2612.41434) · [Source 2](https://arxiv.org/abs/2612.41434) · [Source 3](https://github.com/Proception-AI/pro-digi)

## PPATO

[PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction](https://arxiv.org/abs/2612.41247) · 2026-12-24 · Trajectory tracking experiments on MuJoCo.

Includes a locomotion tracking policy inside whole-body trajectory optimization to generate interaction data that can be tracked.

**Interpretation limits.** The locomotion prior limits the solution space. Replay feasibility is distinct from end-to-end task learning.


[Source 1](https://arxiv.org/html/2612.41247) · [Source 2](https://arxiv.org/abs/2612.41247)

## YanLing

[YanLing: Contact-Centric Humanoid Skill Learning from Language and Human Demonstrations](https://arxiv.org/abs/2612.41243) · 2026-12-24 · Trajectory generation and hardware evaluation.

Searches for feasible contact sequences and refines whole-body trajectories before accepting motor demonstrations through independent replay.

**Interpretation limits.** The 325 accepted motions come from 400 layout requests. Hardware tests cover a small set of Unitree G1 tasks.


[Source 1](https://arxiv.org/html/2612.41243) · [Source 2](https://arxiv.org/abs/2612.41243) · [Source 3](https://forgeai-robotics.github.io/YanLing/)

## Manicraft

[Manicraft: Agentic Manipulation of Articulated Objects](https://arxiv.org/abs/2612.41040) · 2026-12-24 · Episode synthesis and motion transfer on Manicraft-20K.

Converts articulated assets and instructions into hand-object trajectories by selecting contacts and refining motion through simulation.

**Interpretation limits.** Motion-generation transfer evaluates synthetic pretraining. Physical manipulation requires separate validation.


[Source 1](https://arxiv.org/html/2612.41040) · [Source 2](https://arxiv.org/abs/2612.41040) · [Source 3](https://manicraft-agent.github.io)

## WSP4VLA

[WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models](https://arxiv.org/abs/2612.41035) · 2026-12-24 · Table 2 and transfer tests on LIBERO, Meta-World.

Edits policy weights using paired clean and perturbed views, then tests transfer of either the editing rule or the resulting update to new tasks.

**Interpretation limits.** The twelve-task rotation experiment tracks retained clean behavior separately. Task-specific calibration uses additional observations.


[Source 1](https://arxiv.org/html/2612.41035) · [Source 2](https://arxiv.org/abs/2612.41035) · [Source 3](https://dsba-lab.github.io/WSP4VLA/)

## EmbodiedPerf

[From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf](https://arxiv.org/abs/2612.40954) · 2026-12-24 · Workload definitions and measurement protocol on LIBERO-Spatial, RoboTwin, EmbodiedPerf.

Measures energy and delay from individual inference calls through task execution on server and edge hardware.

**Interpretation limits.** Manipulation, whole-body and concurrent workloads have different deadlines. Compare identical runtimes and hardware configurations.


[Source 1](https://arxiv.org/html/2612.40954) · [Source 2](https://arxiv.org/abs/2612.40954) · [Source 3](https://wan-research-group.github.io/EmbodiedPerf/)

## SplatWorlds

[SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948) · 2026-12-24 · Cross-environment physical transfer.

Separates recorded robot behavior from visual context using Gaussian splatting to generate additional environments for policy training.

**Interpretation limits.** The physical study measures transfer to new visual contexts. Rendering diversity alone does not vary interaction dynamics.


[Source 1](https://arxiv.org/html/2612.40948) · [Source 2](https://arxiv.org/abs/2612.40948)

## Hi-H2H

[Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning](https://arxiv.org/abs/2612.40758) · 2026-12-24 · Table 1 and supplementary Tables S1–S3 specify motion supervision, physical evaluation and adaptation for GR00T and FasterWAM.

Aligns first-person video with human whole-body and hand motion for an intermediate training phase before physical robot adaptation.

**Interpretation limits.** Demonstration savings depend on the policy backbone. Robot collection time does not include human capture and preprocessing.


[Source 1](https://arxiv.org/html/2612.40758) · [Source 2](https://arxiv.org/abs/2612.40758)

## GRAM

[GRAM: Geometric Relational Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.40603) · 2026-12-24 · Geometric generalization tests on RoboCasa GR1 Tabletop, RoboCasa-Geom.

Builds geometric relations between objects to propose actions and reduce reliance on visual shortcuts.

**Interpretation limits.** The relational height study isolates different kinds of spatial inference. The IRON hardware evaluation follows a separate protocol.


[Source 1](https://arxiv.org/html/2612.40603) · [Source 2](https://arxiv.org/abs/2612.40603) · [Source 3](https://xpeng-robotics.github.io/gram/)

## State-Centric Task Compilation

[Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists](https://arxiv.org/abs/2612.40577) · 2026-12-24 · Reuse with external goal images and local recompilation on PushT, PushObj.

Compiles a task family into a reusable specialist with separate interfaces for perception, retained state and control.

**Interpretation limits.** The specialist runs independently after compilation. Runtime cost excludes the code generation and testing spent on preparation.


[Source 1](https://arxiv.org/html/2612.40577) · [Source 2](https://arxiv.org/abs/2612.40577)

## SuTaR

[SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models](https://arxiv.org/abs/2612.40558) · 2026-12-24 · Tactile control and residual ablations.

Uses a frozen tactile encoder and small residual modules to adapt action features to contact. A surrogate objective guides training.

**Interpretation limits.** The controller requires tactile observations during execution. The matched comparison removes surrogate guidance while retaining residual adaptation.


[Source 1](https://arxiv.org/html/2612.40558) · [Source 2](https://arxiv.org/abs/2612.40558)

## LightManip-0

[LightManip-0: The Shape of Physical Intelligence](https://www.lightorigins.com/en/blog/lightmanip-0) · 2026-12-24 · Figures 10 to 12 separate three simulated robot platforms, zero-shot Open-8 and a paired seven-task planning ablation.

Generates spatial plans and discrete actions in one autoregressive sequence. Light Origins uses held-out action loss to choose data mixtures and reinforces recovery behavior in simulated rollouts.

**Interpretation limits.** Figure 10 averages six tasks across three digital twins. Figure 11 covers only the eight Open tasks on ARX X5. Figure 12 compares the same checkpoint with two prompt formats on seven RoboTwin tasks.

- **robotwin / LightManip-0 · Short prompts**: 57.4 Success (%); Primary · Plan conditioning; primary-table-checked; paper date 2026-12-24. Checked Figure 12. The same checkpoint runs with two instruction formats. The report specifies 100 episodes per task. No complete 50-task Clean or Randomized result is inferred. [Original results](https://www.lightorigins.com/en/blog/lightmanip-0)
- **robotwin / LightManip-0 · Grounded plans**: 75.1 Success (%); Primary · Plan conditioning; primary-table-checked; paper date 2026-12-24. Checked Figure 12. The same checkpoint runs with two instruction formats. The report specifies 100 episodes per task. No complete 50-task Clean or Randomized result is inferred. [Original results](https://www.lightorigins.com/en/blog/lightmanip-0)
- **robodojo / LightManip-0**: 31.9 Task progress score; Primary · Zero-shot ARX X5; primary-table-checked; paper date 2026-12-24. Full success rate: 28.5%. Checked Figure 11. Eight Open tasks with explicit reasoning and planning. Success over the seven tasks excluding general pickup is 22.0%. No full-board rank. [Original results](https://www.lightorigins.com/en/blog/lightmanip-0)

[Source 1](https://www.lightorigins.com/en/blog/lightmanip-0) · [Source 2](https://github.com/lightorigins/lightmanip-deploy)

## Axis-Lateral Keypoints

[One-shot contact-rich manipulation via keypoint-anchored retargeting](https://arxiv.org/abs/2612.41192) · 2026-12-24 · Figure 3 and Tables 1 to 3 cover five simulated counterparts to the physical tasks of Section 6.

Uses discrete visual questions to identify object endpoints. Four points from a mask and depth map determine the pose needed to transfer one demonstration.

**Interpretation limits.** The advantage over marked images depends on the model family. On the physical UR3 the system completes 34 of 50 attempts across five tasks.


[Source 1](https://arxiv.org/html/2612.41192) · [Source 2](https://arxiv.org/abs/2612.41192)

## DexTrust

[DexTrust: Learning Dexterous Manipulation from Noisy Hand-Object Estimates in Monocular Videos](https://arxiv.org/abs/2612.40788) · 2026-12-24 · Tables 1 to 3 on DexYCB, TACO, ACE-Data-0.

Corrects noisy demonstrations online and restarts from reachable states before contact. After contact the controller follows reference object motion.

**Interpretation limits.** Three hand designs are compared on two datasets. The separate ACE-Data-0 analysis tests sensitivity to the quality of the estimated reference.


[Source 1](https://arxiv.org/html/2612.40788) · [Source 2](https://arxiv.org/abs/2612.40788) · [Source 3](https://haoxuanxu1024.github.io/DexTrust/)

## UniTWM

[UniTWM: Unified Target-Centric World Modeling for Embodied Visual Tracking](https://arxiv.org/abs/2612.40159) · 2026-12-24 · Tables 1 to 3 on EVT-Bench, Gym-UnrealCV.

Tracks a designated person through a shared model of the scene and target. At deployment a single forward pass supplies predictive features without iterative video generation.

**Interpretation limits.** The 18.9-point difference concerns ambiguity tracking on EVT-Bench. Camera count and the Gym-UnrealCV protocol change the comparison.


[Source 1](https://arxiv.org/html/2612.40159) · [Source 2](https://arxiv.org/abs/2612.40159) · [Source 3](https://zjnhfut.github.io/unitwm/)

## COLD

[COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback](https://arxiv.org/abs/2612.41132) · 2026-12-24 · Section III and Tables II and III. Isaac Lab is used for simulation.

Uses operator comments, recorded video, point clouds and joint traces to edit the next open-loop trajectory. The original reinforcement learning policy stays fixed.

**Interpretation limits.** Corrections use feedback between attempts. The operator and repeated replays contribute to the reported physical result.


[Source 1](https://arxiv.org/html/2612.41132) · [Source 2](https://arxiv.org/abs/2612.41132) · [Source 3](https://prevalenter.github.io/COLD/)

## ForeGuard

[ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074) · 2026-12-24 · Tables 1 to 3 on UAV-ON.

Checks potential navigation decisions against the instruction, predicted spatial conflicts and visual evidence of the goal. The agent can reconsider a plan before execution.

**Interpretation limits.** Four agents are tested on aerial object navigation. Collision, mistaken stopping and successful arrival are separate outcomes.


[Source 1](https://arxiv.org/html/2612.41074) · [Source 2](https://arxiv.org/abs/2612.41074)

## IntelX

[IntelX: Autonomous Indoor Exploration via Local Coverage Gain Prediction and Structure-Aware Planning](https://arxiv.org/abs/2612.40651) · 2026-12-24 · Source maps and Tables 1 to 3 on KTH floor plans, AWS RoboMaker Small House.

Predicts the area a candidate viewpoint would reveal and uses that estimate to guide indoor exploration without synthesizing the missing map geometry.

**Interpretation limits.** The path-length target is 99% coverage. Three held-out plans and three external corpora test transfer across map layouts.


[Source 1](https://arxiv.org/html/2612.40651) · [Source 2](https://arxiv.org/abs/2612.40651) · [Source 3](https://irvlutd.github.io/IntelX/)

## EquiKey

[EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation](https://arxiv.org/abs/2612.40587) · 2026-12-24 · Section 3.2 and Tables 1 to 3 on RoboTwin 2.0.

Uses a single demonstration to adapt an object-centered keypose predictor. The initial color and depth observation supplies geometry to guide a frozen action policy.

**Interpretation limits.** Table 1 covers ten out-of-distribution tasks. Easy and Hard refer to this subset. The physical experiments have a separate protocol.


[Source 1](https://arxiv.org/html/2612.40587) · [Source 2](https://arxiv.org/abs/2612.40587) · [Source 3](https://ycsh15151.github.io/EquiKey-Page)

## LeanRetarget

[LeanRetarget: Are We Overcomplicating Physics-Based Dexterous Retargeting?](https://arxiv.org/abs/2612.40583) · 2026-12-24 · Tables I and II on DexRetargetBench.

Aligns the hand with the object before policy learning and initializes commands with inverse dynamics and trajectory optimization.

**Interpretation limits.** The 50 sequences test retargeting under specified reference motions. Tracking error and contact fidelity matter even when all trials pass.


[Source 1](https://arxiv.org/html/2612.40583) · [Source 2](https://arxiv.org/abs/2612.40583) · [Source 3](https://lean-retarget.github.io/)

## MAC-Nav

[MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing](https://arxiv.org/abs/2612.40565) · 2026-12-24 · Tables II and III on HM3D, Habitat-Sim.

Extracts short structured messages from navigation decisions, preserving negations when robots relay observations. The agents coordinate without a shared map.

**Interpretation limits.** Tests on 13 indoor scenes vary team size and message frequency. Longer or more frequent communication can reduce success.


[Source 1](https://arxiv.org/html/2612.40565) · [Source 2](https://arxiv.org/abs/2612.40565)

## Constrained Chunking

[Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement](https://arxiv.org/abs/2612.40531) · 2026-12-24 · Section III and Tables I to III.

Refines action chunks against predicted contact costs before execution. Storing the refined actions in replay lets subsequent reinforcement learning updates incorporate the corrections.

**Interpretation limits.** Four physical tasks measure peak forces and task success. The learned cost boundary cannot guarantee safe behavior on unseen contacts.


[Source 1](https://arxiv.org/html/2612.40531) · [Source 2](https://arxiv.org/abs/2612.40531)

## InteractionGym

[InteractionGym: Closed-Loop Simulation for Real-Time Omni Agents](https://arxiv.org/abs/2612.40251) · 2026-12-24 · Tables 1 to 3 and interaction trace on InteractionGym.

Models each participant and the shared environment separately. A clock records when observations arrive and when actions take effect so agents can respond to interruptions.

**Interpretation limits.** The paper traces a spoken request through tool calls and state changes. Its examples include simulated interfaces and do not establish physical robot control accuracy.


[Source 1](https://arxiv.org/html/2612.40251) · [Source 2](https://arxiv.org/abs/2612.40251)

## NeuROAM

[NeuROAM: A Dataset for Large-Scale, Heterogeneous, Multi-Robot SLAM with Real Communication Measurements](https://arxiv.org/abs/2612.40204) · 2026-12-24 · Tables 2 and 3 on NeuROAM.

Synchronizes observations from five heterogeneous robots across indoor and outdoor routes to study localization and mapping when robots reconnect intermittently.

**Interpretation limits.** Table 3 measures trajectory errors by sensor combination. The 67 recorded sequences cover 12.7 km on a single campus.


[Source 1](https://arxiv.org/html/2612.40204) · [Source 2](https://arxiv.org/abs/2612.40204) · [Source 3](https://neufieldrobotics.github.io/NeuROAM/)

## Tactile Token Pruning

[Fast Touch Processing via Tactile Token Pruning](https://arxiv.org/abs/2612.40345) · 2026-12-23 · Table I (SITR Object, SITR Pose, FeelAnyForce, Feeling of Success).

Selects informative tactile image patches to reduce computation in transformer-based contact perception.

**Interpretation limits.** The 3.5-fold speedup applies to the largest tested backbone on Jetson AGX Xavier. End-to-end robot cycle time includes other components.


[Source 1](https://arxiv.org/html/2612.40345) · [Source 2](https://arxiv.org/abs/2612.40345)

## BudgetMix

[What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing](https://arxiv.org/abs/2612.39999) · 2026-12-23 · Table I (Peg-Regions, Cube-3Task, Can-Skill, Lift-Sim2Real, LIBERO-3Task, G1-Real).

Allocates a limited demonstration budget across sources according to the task targets of one shared robot policy.

**Interpretation limits.** The cumulative cost depends on source prices and the chosen targets. Table II compares unit prices under a fixed protocol.


[Source 1](https://arxiv.org/html/2612.39999) · [Source 2](https://arxiv.org/abs/2612.39999) · [Source 3](https://liuuuxy.github.io/budgetmix/)

## O2RFlow

[O2RFlow: Object-to-Robot Flow for Embodiment-Agnostic One-Shot Imitation from Human Video](https://arxiv.org/abs/2612.39984) · 2026-12-23 · Training data (DROID).

Transfers a single human demonstration through object surface motion and maps that motion to a robot with a different embodiment.

**Interpretation limits.** The UR10 study covers rigid, articulated and deformable objects. Transfer depends on estimating surface correspondence despite scene changes.


[Source 1](https://arxiv.org/html/2612.39984) · [Source 2](https://arxiv.org/abs/2612.39984) · [Source 3](https://O2RFlow.github.io)

## SwiftRTC

[SwiftRTC: Accelerating Real-Time Chunking in World Action Models Without Retraining](https://arxiv.org/abs/2612.39884) · 2026-12-23 · Simulation evaluation (RoboTwin 2.0).

Accelerates real-time action chunking on pretrained world-action controllers while preserving the original correction update.

**Interpretation limits.** Deadline compliance on a dual-arm PiPER at 30 Hz depends on the checkpoint and execution pipeline.


[Source 1](https://arxiv.org/html/2612.39884) · [Source 2](https://arxiv.org/abs/2612.39884)

## SSPARC

[SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller](https://arxiv.org/abs/2612.39819) · 2026-12-23 · Motion experiments (AMASS, HumanML3D).

Streams text-conditioned motions while incorporating new commands and coordinating concurrent movement tracks.

**Interpretation limits.** The streaming, fall recovery and resumption demonstrations depend on the underlying humanoid controller.


[Source 1](https://arxiv.org/html/2612.39819) · [Source 2](https://arxiv.org/abs/2612.39819) · [Source 3](https://rcl-robotics.github.io/ssparc-project/)

## MimicNow

[MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](https://arxiv.org/abs/2612.39768) · 2026-12-23 · Tracking evaluation (BONES-SEED).

Trains humanoid motion tracking with a focus on covering the full reference library and retaining fast training.

**Interpretation limits.** The full coverage claim applies to 129,514 simulation clips. Transfer to a physical Unitree G1 is demonstrated on selected motions.


[Source 1](https://arxiv.org/html/2612.39768) · [Source 2](https://arxiv.org/abs/2612.39768) · [Source 3](https://mimicnow.github.io)

## Belief in Hand

[Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses](https://arxiv.org/abs/2612.39744) · 2026-12-23 · In-hand rotation in simulation and transfer to a torque-controlled hand.

Uses a learned particle filter to track uncertain object poses from joint positions and torques and conditions a reorientation policy on the resulting belief.

**Interpretation limits.** No camera input is used. Physical success varies with object geometry and the dynamics of the torque-controlled hand.


[Source 1](https://arxiv.org/html/2612.39744) · [Source 2](https://arxiv.org/abs/2612.39744)

## TacSpace

[TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation](https://arxiv.org/abs/2612.39639) · 2026-12-23 · Six physical contact tasks and out-of-distribution evaluation in Tables I and II.

Uses forward kinematics to align an articulated hand surface with scene geometry and fingertip tactile measurements in the robot frame.

**Interpretation limits.** Occlusion tests isolate hand-target accuracy and contact phase prediction. Deployment requires calibrated depth and three-axis tactile feedback.


[Source 1](https://arxiv.org/html/2612.39639) · [Source 2](https://arxiv.org/abs/2612.39639) · [Source 3](https://tacspace2026.github.io)

## Intuit-WAM

[Intuit-WAM: An Intuition-First World Action Model That Predicts Only What Its Memory Lacks](https://arxiv.org/abs/2612.39582) · 2026-12-23 · Tables 1, 3 and 5 (LIBERO, LIBERO-Plus).

Retrieves actions from demonstrations in familiar situations and invokes a generative world-action model selectively when retrieval becomes unreliable.

**Interpretation limits.** The shifted study samples 210 Spatial tasks. The compact and public model experiments have different inference costs.

- **libero-plus / Intuit-WAM · Fast-WAM**: 86.7 Success (%); Primary · Selective generation; primary-table-checked; paper date 2026-12-23. Checked Table 5. 30 tasks per shift dimension. The compact model in Table 3 uses a different budget. [Original results](https://arxiv.org/html/2612.39582)

[Source 1](https://arxiv.org/html/2612.39582) · [Source 2](https://arxiv.org/abs/2612.39582)

## SPM-Nav

[SPM-Nav: Persistent Space--Portal Memory for Zero-Shot Object Navigation](https://arxiv.org/abs/2612.39390) · 2026-12-23 · Object navigation evaluation (HM3D, MP3D).

Stores target evidence and unsuccessful searches by region and reuses portals verified by traversing them to allocate further search.

**Interpretation limits.** The agent relies on correctly connecting observations across rooms. Search success and route efficiency can respond differently to memory.


[Source 1](https://arxiv.org/html/2612.39390) · [Source 2](https://arxiv.org/abs/2612.39390)

## OpenXNav

[OpenXNav: A Generalist Physical Agent for Any Open-World Navigation](https://arxiv.org/abs/2612.39195) · 2026-12-23 · Figure 4e (OpenNav-100).

Combines panoramic observations, navigation history and access to digital maps through an agent interface for open-world route planning.

**Interpretation limits.** Sixteen field trials cover 5.270 km. Availability of digital tools and route information limits comparisons with policies using only onboard observations.


[Source 1](https://arxiv.org/html/2612.39195) · [Source 2](https://arxiv.org/abs/2612.39195)

## MARPLE

[MARPLE: Large Language Models Are Scalable Robot Policy Learners](https://arxiv.org/abs/2612.39169) · 2026-12-23 · Tables 1 to 3 (LIBERO, RoboTwin 2.0, RoboCasa). Table 1 (LIBERO-Plus).

Selects waypoints from demonstrations and trains a shared vocabulary for language, visual reasoning and next-waypoint prediction across robots.

**Interpretation limits.** Table 2 tests the 27B model on Clean only. Table 3 trains the 9B model for three epochs on a single benchmark. The joint recipe changes the training mix.

- **robotwin / MARPLE · 9B**: 52.05 Success (%); Primary · Waypoint selection; primary-table-checked; paper date 2026-12-23. Checked Table 3. Qwen3.5-9B trained on RoboTwin alone for three epochs at matched waypoint counts. [Original results](https://arxiv.org/html/2612.39169)
- **robotwin / MARPLE · 27B**: 78.8 Success (%); Primary · Next waypoint prediction; primary-table-checked; paper date 2026-12-23. Checked Table 2. Three million examples and 1,083 updates. Randomized scenes are absent from this cost comparison. [Original results](https://arxiv.org/html/2612.39169)
- **libero / MARPLE · 9B Joint**: 91 Success (%); Primary · Joint training; primary-table-checked; paper date 2026-12-23. Checked Table 1. One policy across embodiments. Original suites only. [Original results](https://arxiv.org/html/2612.39169)
- **libero-plus / MARPLE · 9B Joint**: 79.4 Success (%); Primary · Joint training; primary-table-checked; paper date 2026-12-23. Checked Table 1. One policy across embodiments. Shifted evaluation only. [Original results](https://arxiv.org/html/2612.39169)
- **libero / MARPLE · 9B Joint + More Data**: 92.5 Success (%); Primary · Joint training; primary-table-checked; paper date 2026-12-23. Checked Table 1. One policy across embodiments. Original suites only. [Original results](https://arxiv.org/html/2612.39169)
- **libero-plus / MARPLE · 9B Joint + More Data**: 80.3 Success (%); Primary · Joint training; primary-table-checked; paper date 2026-12-23. Checked Table 1. One policy across embodiments. Shifted evaluation only. [Original results](https://arxiv.org/html/2612.39169)

[Source 1](https://arxiv.org/html/2612.39169) · [Source 2](https://arxiv.org/abs/2612.39169)

## LatentBFM

[LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control](https://arxiv.org/abs/2612.39159) · 2026-12-23 · Table I and tracking evaluation (LAFAN1).

Trains a behavioral foundation model by predicting future latent states and learning representations of both tasks and states.

**Interpretation limits.** Eight simulated dynamics perturbations test tracking error. A frozen policy runs at 50 Hz through three interfaces on a physical Unitree G1.


[Source 1](https://arxiv.org/html/2612.39159) · [Source 2](https://arxiv.org/abs/2612.39159)

## MARLIN-VLA

[MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking](https://arxiv.org/abs/2612.39048) · 2026-12-23 · Docking and intermediate representation probes across three policy families.

Supervises intermediate representations with docking geometry while keeping deployment inputs limited to causal color observations.

**Interpretation limits.** Simulation evaluates strict docking across three controllers. Gains depend on the backbone and the layer receiving auxiliary supervision.


[Source 1](https://arxiv.org/html/2612.39048) · [Source 2](https://arxiv.org/abs/2612.39048)

## SKIM

[Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation](https://arxiv.org/abs/2612.39037) · 2026-12-23 · Tables I and II cover LIBERO-PRO, RoboCasa365 and the separate adaptive retention experiment on LIBERO-10.

Selects relevant past observations, plans and action feedback to control the context budget of a manipulation agent.

**Interpretation limits.** Table I uses paired trials. Table II separates the task used for adaptation from held-out Long tasks. Token savings and successful completion can diverge.


[Source 1](https://arxiv.org/html/2612.39037) · [Source 2](https://arxiv.org/abs/2612.39037) · [Source 3](https://rpent-skim.github.io/)

## RoboWeave

[RoboWeave: A Probabilistic Neural Skill Graph for Continual Decoupled Manipulation](https://arxiv.org/abs/2612.38929) · 2026-12-23 · Continual learning experiments (RoboCasa365).

Learns a probabilistic graph that composes frozen visuomotor skills, motion planners and geometric primitives across tasks.

**Interpretation limits.** The simulation evaluation samples 60 starts. Improvements concern skill selection and connectivity with a fixed motor library.


[Source 1](https://arxiv.org/html/2612.38929) · [Source 2](https://arxiv.org/abs/2612.38929)

## IFRoboEval

[IFRoboEval: Compositional Evaluation of Fine-Grained Instruction Following in Robotic Manipulation](https://arxiv.org/abs/2612.38776) · 2026-12-23 · Case construction (IFRoboEval). Base tasks (LIBERO).

Generates compositional instructions and evaluates compliance with fine-grained constraints separately from completing the underlying task.

**Interpretation limits.** Filtering 1,692 generated cases yields 416 unique cases over 40 base tasks. Basic success can conceal violations of added instructions.


[Source 1](https://arxiv.org/html/2612.38776) · [Source 2](https://arxiv.org/abs/2612.38776)

## Fast-CogNav

[Fast-CogNav: Efficient Cognitive Process Modeling for Object Goal Navigation with LLMs](https://arxiv.org/abs/2612.38771) · 2026-12-23 · Object navigation evaluation (HM3D, MP3D).

Reduces repeated perception and language model queries while preserving a five-state controller for object search.

**Interpretation limits.** The authors time individual navigation steps and demonstrate transfer on two physical robots. Per-step acceleration does not directly measure route completion.


[Source 1](https://arxiv.org/html/2612.38771) · [Source 2](https://arxiv.org/abs/2612.38771)

## ReTone

[ReTone: Online Joint Impedance Adaptation for Any Frozen Humanoid Motion Tracker](https://arxiv.org/abs/2612.38709) · 2026-12-23 · Tables I and II track success and joint jerk under fixed high-level controllers. The evaluation includes BodyShift.

Adapts joint impedance below a frozen humanoid policy to change how the robot responds to contact.

**Interpretation limits.** Transfer depends on the low-level controller and the physical response of the actuators. The upper policy remains fixed.


[Source 1](https://arxiv.org/html/2612.38709) · [Source 2](https://arxiv.org/abs/2612.38709) · [Source 3](https://sorenshi.github.io/retone-project-page/)

## IC²

[IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation](https://arxiv.org/abs/2612.38689) · 2026-12-23 · Tables 1 and 2 (AirGoal-10k). Evaluation setup (AirSim).

Compares imagined views against the goal image to infer a direction for correcting a candidate navigation trajectory.

**Interpretation limits.** The evaluation separates offline comparisons and closed-loop simulation. It assumes access to a target image and counts imagined rollouts.


[Source 1](https://arxiv.org/html/2612.38689) · [Source 2](https://arxiv.org/abs/2612.38689) · [Source 3](https://honghongres.github.io/ic2/)

## Agent-Guided Reinforcement Learning

[Agent-Guided Reinforcement Learning for Robot Policy Improvement](https://arxiv.org/abs/2612.38679) · 2026-12-23 · Policy improvement experiments (LIBERO-90).

Uses counterfactual suggestions from a reasoning agent to improve robot policies through reinforcement learning. The study compares this feedback with direct imitation.

**Interpretation limits.** The simulation study depends on the availability and quality of alternative actions. Its training conditions differ from deploying a standalone reasoning agent.


[Source 1](https://arxiv.org/html/2612.38679) · [Source 2](https://arxiv.org/abs/2612.38679)

## Robo-Pi

[What Makes a Good Harness for Robot-Use Agents?](https://arxiv.org/abs/2612.38661) · 2026-12-23 · Table 7 (RoboDojo, RoboCasa365, HumanCLAW, HumanoidBench).

Keeps a persistent Python session and lets local feedback handle deadlines and collision checks. The planner reasons about choices that are expensive to reverse.

**Interpretation limits.** Table 7 measures requests, delay and cost. The 54 RoboDojo trials do not cover a full leaderboard submission.


[Source 1](https://arxiv.org/html/2612.38661) · [Source 2](https://arxiv.org/abs/2612.38661) · [Source 3](https://henryliu0405.github.io/robo-pi/)

## JevBot

[JevBot: Embodied Decision Models as Efficient Robot-Use Agents](https://arxiv.org/abs/2612.38446) · 2026-12-23 · Table 1 (RLBench).

Predicts keyframe decisions as eight multiple-choice answers in a single forward pass and delegates motion to a planner.

**Interpretation limits.** Table 6 measures decision time on one A800. Success in 100 of 120 physical trials uses a separate protocol from the 18 simulated tasks.


[Source 1](https://arxiv.org/html/2612.38446) · [Source 2](https://arxiv.org/abs/2612.38446)

## NUDGE

[NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency](https://arxiv.org/abs/2612.38437) · 2026-12-23 · Table I (LIBERO).

Learns structured corrections offline for a frozen action controller executing with delayed observations.

**Interpretation limits.** Table I pools high delays of 12 and 16 steps with 200 episodes per suite. Their pooled scores describe delayed execution.

- **libero / NUDGE+**: 82.5 Success (%); Primary · High-delay correction; primary-table-checked; paper date 2026-12-23. Checked Table I. Pooled high-delay setting at 12 and 16 steps. 800 total episodes. [Original results](https://arxiv.org/html/2612.38437)

[Source 1](https://arxiv.org/html/2612.38437) · [Source 2](https://arxiv.org/abs/2612.38437) · [Source 3](https://hongyoungjin.github.io/nudge_website/)

## HIVE

[HIVE: History-Initialized Visuomotor Evolution with a Compact Visual Bottleneck for Robotic Manipulation](https://arxiv.org/abs/2612.38369) · 2026-12-23 · Table 1 (RoboTwin 2.0).

Initializes visuomotor predictions with past observations and uses a compact visual bottleneck to propagate state over time.

**Interpretation limits.** Table 1 reports a mean across 18 tasks. It does not cover all 50 tasks or the complete leaderboard protocol.


[Source 1](https://arxiv.org/html/2612.38369) · [Source 2](https://arxiv.org/abs/2612.38369)

## WorldRUA

[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306) · 2026-12-23 · Tables 1 and 2 (LIBERO-PRO, RoboTwin 2.0).

Builds a world model during the episode and rehearses programs before committing motion. When the predicted outcome is uncertain the agent can move a camera to gather evidence.

**Interpretation limits.** The position shift covers Long only. The Opus 5.5 variant takes eight minutes per RoboTwin episode on average, including repeated inspections.

- **robotwin / WorldRUA · DeepSeek**: 77 Success (%); Primary · Online world model; primary-table-checked; paper date 2026-12-23. Checked Table 2. Zero-shot program rehearsal with active views. Mean episode time 9.5 minutes. [Original results](https://arxiv.org/html/2612.38306)
- **libero-pro / WorldRUA · DeepSeek**: 71.4 Success (%); Primary · Position shift; primary-table-checked; paper date 2026-12-23. Checked Table 1. Position perturbation on LIBERO-10 with rehearsal and active observations. [Original results](https://arxiv.org/html/2612.38306)
- **robotwin / WorldRUA · Opus 5.5**: 90.6 Success (%); Primary · Online world model; primary-table-checked; paper date 2026-12-23. Checked Table 2. Zero-shot program rehearsal with active views. Mean episode time 8.0 minutes. [Original results](https://arxiv.org/html/2612.38306)
- **libero-pro / WorldRUA · Opus 5.5**: 82 Success (%); Primary · Position shift; primary-table-checked; paper date 2026-12-23. Checked Table 1. Position perturbation on LIBERO-10 with rehearsal and active observations. [Original results](https://arxiv.org/html/2612.38306)

[Source 1](https://arxiv.org/html/2612.38306) · [Source 2](https://arxiv.org/abs/2612.38306) · [Source 3](https://wuro-ai.github.io/WorldRUA/)

## DexGauge

[DexGauge: Benchmarking Dexterous Manipulation Beyond Task Success](https://arxiv.org/abs/2612.38303) · 2026-12-23 · Evaluation protocol (DexGauge).

Evaluates dexterous manipulation with paired simulation trials and compares suppressing tactile observations with training a controller without touch.

**Interpretation limits.** The seven tasks cover 110 paired trials. Masking a trained sensor changes its input distribution and cannot isolate the benefit of training with that sensor.


[Source 1](https://arxiv.org/pdf/2612.38303) · [Source 2](https://arxiv.org/abs/2612.38303) · [Source 3](https://github.com/linkerbot-org/DexGauge-Arena)

## Exo-UMI

[Exo-UMI: An In-the-Wild Robot Teaching System with Exoskeleton Tracking and the Action-Conditioned Tactile Expert](https://arxiv.org/abs/2612.38187) · 2026-12-23 · Data collection efficiency and physical stacking ablations in Tables I and II.

Records contact and motion during in-the-wild teaching and uses tactile pretraining to improve manipulation of deformable objects.

**Interpretation limits.** The soft-cube stacking comparison changes tactile inputs. Its 90% success is task-specific and differs from the multi-task average.


[Source 1](https://arxiv.org/html/2612.38187) · [Source 2](https://arxiv.org/abs/2612.38187)

## Litchi

[Litchi: A Multiscale Agentic Simulator for Physical AI](https://arxiv.org/abs/2612.38163) · 2026-12-23 · Solver reuse on 75 tasks and initial held-out physical transfer across three tests.

Combines reusable physics solvers, task construction and policy evaluation in a multiscale simulator. Agents expand the simulator as they encounter new interactions.

**Interpretation limits.** Section 6 tracks simulator reuse across 75 tasks. Three initial hardware tests have different trial counts and provide limited evidence for broader transfer.


[Source 1](https://arxiv.org/pdf/2612.38163) · [Source 2](https://arxiv.org/abs/2612.38163) · [Source 3](https://litchibot.com/world)

## ResetGuard

[ResetGuard: Preparing Context Resets Ahead of Demand in On-Device Streaming Vision-Language Navigation](https://arxiv.org/abs/2612.38133) · 2026-12-23 · Navigation experiments (Habitat).

Prepares a replacement key and value cache before a navigation agent reaches its context limit so execution can continue through resets.

**Interpretation limits.** The isolated Jetson Orin measurements characterize reset overhead. End-to-end navigation also depends on the environment and inference schedule.


[Source 1](https://arxiv.org/html/2612.38133) · [Source 2](https://arxiv.org/abs/2612.38133)

## Spatial Coding First Exam

[Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space](https://arxiv.org/abs/2612.39846) · 2026-12-23 · Tables 1 and 2 and scene reconstruction evaluation on Spatial Coding First Exam.

Evaluates whether a model can express measured scene geometry as executable three-dimensional programs from images.

**Interpretation limits.** Six datasets span driving, indoor and tabletop domains. Depth-assisted reconstruction has more input information than a single uncalibrated color view.


[Source 1](https://arxiv.org/html/2612.39846) · [Source 2](https://arxiv.org/abs/2612.39846) · [Source 3](https://ganwanshui.github.io/Spatial-Coding-First-Exam/)

## The Harness

[The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739) · 2026-12-23 · Tables 4 and 5 on RoboDojo.

Routes control through executable programs, learned policies and language reasoning. The Max configuration compiles skills and uses segmentation for joint control without runtime model calls.

**Interpretation limits.** Table 5 reports seed 3 on 34 tasks excluding Open. Its values match the starred Ghost Bot entry, but the manuscript names a configuration rather than the submitted adapter.

- **robodojo / Ghost Bot**: 72.12 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-21. Full success rate: 64.58%. Family reference only; not the exact checkpoint described in this paper. Table 5 matches all four progress and success pairs for The Harness Max, seed 3. The authors link Ghost Bot to the framework but do not specify this exact submitted adapter. Keep the official exception for scripted dispatch and budget access. Open is excluded. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / The Harness · Fast**: 45.35 Task progress score; Primary · Non-Open tasks; primary-table-checked; paper date 2026-12-23. Full success rate: 37.95%. Checked Table 5. Four dimensions excluding Open. Lower-cost configuration evaluated on the same task set. [Original results](https://arxiv.org/html/2612.39739)
- **robodojo / The Harness · Max**: 72.12 Task progress score; Primary · Non-Open tasks; primary-table-checked; paper date 2026-12-23. Full success rate: 64.58%. Checked Table 5. Four dimensions excluding Open. Compiled skill programs with SAM 3 and joint control, seed 3. [Original results](https://arxiv.org/html/2612.39739)

[Source 1](https://arxiv.org/html/2612.39739) · [Source 2](https://arxiv.org/abs/2612.39739)

## LeWM policy adaptation

[Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation](https://arxiv.org/abs/2612.39328) · 2026-12-23 · Tables I to IV and full-data check on LIBERO.

Tests how adapting a predictive encoder changes action learning. Two additional modules read recent history and predict gripper behavior.

**Interpretation limits.** Table III uses 1,693 demonstrations across 40 tasks. With 2,000 demonstrations the authors report 94.88% for five epochs per reader and 95.25% after extending history training to 20 epochs. The hardware test covers three Piper tasks.

- **libero / LeWM · Base**: 86.82 Success (%); Primary · LeWM reader ablations; primary-table-checked; paper date 2026-12-23. Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. [Original results](https://arxiv.org/html/2612.39328)
- **libero / LeWM · History**: 88.86 Success (%); Primary · LeWM reader ablations; primary-table-checked; paper date 2026-12-23. Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. [Original results](https://arxiv.org/html/2612.39328)
- **libero / LeWM · Gripper**: 89.33 Success (%); Primary · LeWM reader ablations; primary-table-checked; paper date 2026-12-23. Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. [Original results](https://arxiv.org/html/2612.39328)
- **libero / LeWM · Both**: 91.54 Success (%); Primary · LeWM reader ablations; primary-table-checked; paper date 2026-12-23. Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. [Original results](https://arxiv.org/html/2612.39328)

[Source 1](https://arxiv.org/html/2612.39328) · [Source 2](https://arxiv.org/abs/2612.39328) · [Source 3](https://oionus.github.io/brc)

## Ego2Dex

[Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents](https://arxiv.org/abs/2612.39252) · 2026-12-23 · Tables 1 to 3 on DexJoCo, Bench2Dex.

Encodes human and robot hands into shared articulation features. A world action model predicts future visual features, relative wrist motion and hand commands with separate hand decoders.

**Interpretation limits.** The two simulation benchmarks differ in their hand and task sets. The shared representation still requires a decoder for the target hand.


[Source 1](https://arxiv.org/html/2612.39252) · [Source 2](https://arxiv.org/abs/2612.39252) · [Source 3](https://robbyant-research.github.io/Ego2Dex)

## DreamTamer

[DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](https://arxiv.org/abs/2612.39173) · 2026-12-23 · Tables 3, 5 and 7 to 9 on AgiBotWorld, DROID, RoboArena.

Applies reinforcement learning to early denoising steps that influence the predicted outcome. The reward combines visual similarity, motion agreement and a penalty for poor samples.

**Interpretation limits.** The evaluation varies random seeds under fixed actions. The 90.6% recall on 128 RoboArena trajectories measures outcome prediction, not control success.


[Source 1](https://arxiv.org/html/2612.39173) · [Source 2](https://arxiv.org/abs/2612.39173)

## NetScribe

[NetScribe: Learning to Write Robot Policy Networks from Expert Networks](https://arxiv.org/abs/2612.40615) · 2026-12-23 · Tables 1 and 2 on Meta-World, ManiSkill3, RoboDojo.

Generates weight tokens from the instruction and starting images. Adding them to a shared network creates a visual controller that responds to new observations at every step.

**Interpretation limits.** The library covers 182 tasks. Table 2 uses 50 episodes per task and separates familiar tasks, within-task changes and held-out tasks. The RoboDojo training subset differs from Open.


[Source 1](https://arxiv.org/html/2612.40615) · [Source 2](https://arxiv.org/abs/2612.40615)

## Virtual Hand

[Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion](https://arxiv.org/abs/2612.40013) · 2026-12-23 · Tables II and III. MuJoCo is used for simulation.

Renders a canonical grasp from estimated poses before sending observations to a frozen policy. A transformed command compensates for how the gripper actually holds the object.

**Interpretation limits.** The 45-degree tilt result is simulated. The physical study uses two tasks with 2.5 mm radial clearance and reports 120 episodes.


[Source 1](https://arxiv.org/html/2612.40013) · [Source 2](https://arxiv.org/abs/2612.40013)

## FastWhirl

[FastWhirl: Accelerating and Stabilizing Policy Learning for In-Hand Manipulation](https://arxiv.org/abs/2612.39492) · 2026-12-23 · Tables I to III and command replay on MuJoCo.

Backpropagates through a differentiable hand and object model to train reorientation policies. The method controls gradients during rapid contact changes.

**Interpretation limits.** Training times for one object and multiple objects differ. The authors evaluate transfer to a physical hand separately from simulator replay.


[Source 1](https://arxiv.org/html/2612.39492) · [Source 2](https://arxiv.org/abs/2612.39492) · [Source 3](https://fastwhirl.github.io/)

## AI-MP

[Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives](https://arxiv.org/abs/2612.39146) · 2026-12-23 · Table III and outdoor evaluation on Isaac Lab.

Learns a single walking controller from one short level-ground motion clip per style. The controller adapts speed and terrain while preserving the reference style.

**Interpretation limits.** The training repertoire includes 12 styles. Outdoor stair testing spans seven styles and 42 crossings. Energy comparisons match speed.


[Source 1](https://arxiv.org/html/2612.39146) · [Source 2](https://arxiv.org/abs/2612.39146) · [Source 3](https://tohoku-neurobotics.github.io/aimp)

## CoCo

[Code of Conduct: Code-Only Policies for Embodied Urban Navigation](https://arxiv.org/abs/2612.38342) · 2026-12-23 · Tables 1 to 3 and transfer evaluation on ABotN-Bench, PointBench, CityNav.

A coding agent revises control functions offline. The resulting program navigates crowded streets on a shared clock without waiting for a language model during execution.

**Interpretation limits.** CityNav holds out entire districts. Its safe arrival metric differs from the reported outdoor PointBench success rate.


[Source 1](https://arxiv.org/html/2612.38342) · [Source 2](https://arxiv.org/abs/2612.38342)

## TouchICL

[TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation](https://arxiv.org/abs/2612.37035) · 2026-12-22 · Method and evaluation sections or original results tables

Segments demonstrations at changes in contact and selects tactile context that preserves key interactions for a new attempt.

**Interpretation limits.** Table 1 spans 49 simulation tasks. Physical reliability and inference time require separate measurement.


[Source 1](https://arxiv.org/html/2612.37035) · [Source 2](https://arxiv.org/abs/2612.37035) · [Source 3](https://jeffry-wen.github.io/TouchICL-Project-Page/)

## SCOPE

[Situating Memory for Embodied Navigation](https://arxiv.org/abs/2612.37020) · 2026-12-22 · The revised navigation study contrasts scene and episode memory on 128 tasks and checks transfer to a physical office.

Tests how scene knowledge and episode records support navigation by varying memory while holding the acting policy fixed.

**Interpretation limits.** The study compares 128 tasks in 64 indoor scenes with targeted corrections. The physical test covers 20 tasks.


[Source 1](https://arxiv.org/html/2612.37020) · [Source 2](https://arxiv.org/abs/2612.37020)

## VSAP

[VSAP: Visual Servoing as Policies -- Agentic Design for Real-Time Manipulation](https://arxiv.org/abs/2612.36946) · 2026-12-22 · Method and evaluation sections or original results tables

Builds a digital twin from observations and lets an offline agent select visual features and reference values for feedback control.

**Interpretation limits.** LIBERO-Dynamic uses 1,800 episodes across three motion speeds. The hardware study separately tests feasibility.


[Source 1](https://arxiv.org/html/2612.36946) · [Source 2](https://arxiv.org/abs/2612.36946) · [Source 3](https://vsap-robot.github.io)

## CoRe-WAM

[CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](https://arxiv.org/abs/2612.36925) · 2026-12-22 · Tables 1–4 separate RoboTwin 2.0, the LIBERO four-suite mean, LIBERO-Plus Long and generation latency.

Distills a sequential world-action model by conditioning action matching on student-generated video futures and recurrently refining actions.

**Interpretation limits.** Sampling budgets differ between RoboTwin runs. The Plus study pools 2,519 cases from Long only. The latency comparison uses one NVIDIA PRO 6000.

- **robotwin / CoRe-WAM**: 83.39 Success (%); Primary · Sampling budget 1 / 1; primary-table-checked; paper date 2026-12-22. Checked Table 1. One video evaluation and 1 action evaluations per chunk. [Original results](https://arxiv.org/html/2612.36925)
- **robotwin / CoRe-WAM**: 85.98 Success (%); Primary · Sampling budget 1 / 2; primary-table-checked; paper date 2026-12-22. Checked Table 1. One video evaluation and 2 action evaluations per chunk. [Original results](https://arxiv.org/html/2612.36925)
- **libero / CoRe-WAM**: 97.75 Success (%); Primary · Sampling budget 1 / 1; primary-table-checked; paper date 2026-12-22. Checked Table 2. One video evaluation and one action evaluation. [Original results](https://arxiv.org/html/2612.36925)
- **libero-plus / CoRe-WAM**: 74.35 Success (%); Primary · Long only; primary-table-checked; paper date 2026-12-22. Checked Table 3. Pooled success across Long under seven perturbations. [Original results](https://arxiv.org/html/2612.36925)

[Source 1](https://arxiv.org/html/2612.36925) · [Source 2](https://arxiv.org/abs/2612.36925)

## ReCASE

[ReCASE: Cross-Embodiment Evaluation of Robot Execution Quality](https://arxiv.org/abs/2612.36861) · 2026-12-22 · Method and evaluation sections or original results tables

Maps human demonstrations and robot executions to a shared quality scale by measuring similarity to an example of successful execution.

**Interpretation limits.** Perturbation robustness uses 220 RH20T validation episodes. Similarity scores depend on the reference and do not replace binary task success.


[Source 1](https://arxiv.org/html/2612.36861) · [Source 2](https://arxiv.org/abs/2612.36861)

## World Representation Policy

[World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction](https://arxiv.org/abs/2612.36783) · 2026-12-22 · Method and evaluation sections or original results tables

Predicts future semantic, geometric and temporal representations to supervise control without requiring future pixel reconstruction.

**Interpretation limits.** The RoboTwin comparison trains on Clean demonstrations only. Table 1 changes prediction targets under a separate ablation recipe.

- **libero-plus / World Representation Policy**: 84.2 Success (%); Primary · Predictive representations; primary-table-checked; paper date 2026-12-22. Checked Table 2. Full method with semantic, temporal and geometric targets. [Original results](https://arxiv.org/html/2612.36783)
- **robotwin / World Representation Policy**: 93.5 Success (%); Primary · Clean training only; primary-table-checked; paper date 2026-12-22. Checked Table 2. Clean training only. The table reports separate test settings. [Original results](https://arxiv.org/html/2612.36783)
- **robotwin / World Representation Policy**: 74.8 Success (%); Primary · Clean training only; primary-table-checked; paper date 2026-12-22. Checked Table 2. Clean training only. The table reports separate test settings. [Original results](https://arxiv.org/html/2612.36783)

[Source 1](https://arxiv.org/html/2612.36783) · [Source 2](https://arxiv.org/abs/2612.36783)

## Mira-Action

[Mira-Action: Canonical Visual Action Maps for Robotic World Models](https://arxiv.org/abs/2612.36781) · 2026-12-22 · Method and evaluation sections or original results tables

Encodes actions as canonical visual maps and learns to recover them from video or predict them jointly with future appearance.

**Interpretation limits.** Replaying recovered actions tests inverse decoding with recorded video. Closed-loop action generation has a different input budget.


[Source 1](https://arxiv.org/html/2612.36781v2) · [Source 2](https://arxiv.org/html/2612.36781) · [Source 3](https://arxiv.org/abs/2612.36781)

## HA-WAM

[HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models](https://arxiv.org/abs/2612.36753) · 2026-12-22 · Method and evaluation sections or original results tables

Routes different visual teachers to selected depths and camera views during training and removes the auxiliary heads at deployment.

**Interpretation limits.** Table 1 covers all 10,030 LIBERO-Plus cases. Smaller design ablations use different training conditions.

- **libero-plus / HA-WAM**: 81.9 Success (%); Primary · Full protocol; primary-table-checked; paper date 2026-12-22. Checked Table 1. All 10,030 cases, with auxiliary teachers removed during evaluation. [Original results](https://arxiv.org/html/2612.36753)

[Source 1](https://arxiv.org/html/2612.36753) · [Source 2](https://arxiv.org/abs/2612.36753)

## Brain-Body Models

[BBM: Brain-Body Models for Real-Time Embodied Intelligence](https://arxiv.org/abs/2612.36600) · 2026-12-22 · Method and evaluation sections or original results tables

Shares timestamped events between cloud reasoning and local motor controllers. A clock-driven decoder can issue multiple actions or defer a decision.

**Interpretation limits.** The preliminary interruption trials and 144 local grasp executions evaluate different components. These counts do not characterize sustained operation across devices.


[Source 1](https://arxiv.org/html/2612.36600) · [Source 2](https://arxiv.org/abs/2612.36600)

## CoMeBench

[CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.36576) · 2026-12-22 · Method and evaluation sections or original results tables

Connects memory-dependent decisions to physical execution through annotated key frames and multiview humanoid trajectories.

**Interpretation limits.** The G1-Dex1 collection contains 12 general tasks, four memory tasks and four long-horizon tasks. Those groups test different dependencies.


[Source 1](https://arxiv.org/html/2612.36576) · [Source 2](https://arxiv.org/abs/2612.36576) · [Source 3](https://ltjcherry.github.io/comebench/)

## FlashRobo

[FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning](https://arxiv.org/abs/2612.36461) · 2026-12-22 · Method and evaluation sections or original results tables

Post-trains a 27B model to shorten reasoning and accelerates execution with multi-token prediction and a two-device decoder.

**Interpretation limits.** Table 2 varies the generation budget. LIBERO and RoboDojo contain training tasks. RoboLab-120 changes both the arm and the tasks.

- **libero / FlashRobo-27B**: 73.1 Success (%); Primary · Generation budget · 64k; primary-table-checked; paper date 2026-12-22. Checked Table 2. 40 training tasks across four suites. Generation budget of 64k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **robodojo / FlashRobo-27B**: 66.2 Success (%); Primary · Generation budget · 64k; primary-table-checked; paper date 2026-12-22. Checked Table 2. Two training tasks in 328 layouts. Generation budget of 64k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **libero-pro / FlashRobo-27B**: 62.8 Success (%); Primary · Generation budget · 64k; primary-table-checked; paper date 2026-12-22. Checked Table 2. Four perturbations of the 40 tasks. Generation budget of 64k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **robolab / FlashRobo-27B**: 27.9 Success (%); Primary · Generation budget · 64k; primary-table-checked; paper date 2026-12-22. Checked Table 2. 120 unseen tasks on a new arm. Generation budget of 64k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **libero / FlashRobo-27B**: 74.3 Success (%); Primary · Generation budget · 128k; primary-table-checked; paper date 2026-12-22. Checked Table 2. 40 training tasks across four suites. Generation budget of 128k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **robodojo / FlashRobo-27B**: 69.5 Success (%); Primary · Generation budget · 128k; primary-table-checked; paper date 2026-12-22. Checked Table 2. Two training tasks in 328 layouts. Generation budget of 128k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **libero-pro / FlashRobo-27B**: 63.6 Success (%); Primary · Generation budget · 128k; primary-table-checked; paper date 2026-12-22. Checked Table 2. Four perturbations of the 40 tasks. Generation budget of 128k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)
- **robolab / FlashRobo-27B**: 33.3 Success (%); Primary · Generation budget · 128k; primary-table-checked; paper date 2026-12-22. Checked Table 2. 120 unseen tasks on a new arm. Generation budget of 128k tokens. Success rate only. [Original results](https://arxiv.org/html/2612.36461)

[Source 1](https://arxiv.org/html/2612.36461) · [Source 2](https://arxiv.org/abs/2612.36461) · [Source 3](https://xiyuanyang45.github.io/FlashRobo/)

## ForceDuplex

[ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting](https://arxiv.org/abs/2612.36391) · 2026-12-22 · Method and evaluation sections or original results tables

Accepts revised instructions during motion and uses contact feedback to detect stalls and decide when to retreat or inspect the scene again.

**Interpretation limits.** The paired simulation ablation covers 432 tasks. A physical demonstration with an unseen object provides narrower transfer evidence.


[Source 1](https://arxiv.org/html/2612.36391) · [Source 2](https://arxiv.org/abs/2612.36391)

## State-WAM

[Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models](https://arxiv.org/abs/2612.36341) · 2026-12-22 · Method and evaluation sections or original results tables

Retains sampled visual attention history and extracts instruction-relevant evidence to infer persistent task state.

**Interpretation limits.** RoboMME averages four suites equally. Four physical tasks test transfer with a different evaluation protocol.

- **robomme / State-WAM**: 53.75 Success (%); Primary · Visual memory; primary-table-checked; paper date 2026-12-22. Checked Table 1. Unweighted mean of imitation, permanence, reference and counting. [Original results](https://arxiv.org/html/2612.36341)

[Source 1](https://arxiv.org/html/2612.36341) · [Source 2](https://arxiv.org/abs/2612.36341)

## MemSeek

[MemSeek: Learning Whole-Body Search and Spatial-Memory Recall for Humanoid VLAs](https://arxiv.org/abs/2612.36166) · 2026-12-22 · Method and evaluation sections or original results tables

Combines visual search with a map of previously seen objects so whole-body manipulation can continue after targets leave view.

**Interpretation limits.** Training uses 2,167 demonstrations over 38 tasks. Hardware search time and successful manipulation measure different outcomes.


[Source 1](https://arxiv.org/html/2612.36166) · [Source 2](https://arxiv.org/abs/2612.36166) · [Source 3](https://dscho1234.github.io/MemSeek/)

## HomeBody

[HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own](https://arxiv.org/abs/2612.36163) · 2026-12-22 · Method and evaluation sections or original results tables

Maintains spatial memories during exploration and revises a humanoid task plan using execution feedback.

**Interpretation limits.** The simulated placement study counts tasks with all three objects placed and reports partial progress separately. Unitree G1 demonstrations use physical environments.


[Source 1](https://arxiv.org/html/2612.36163) · [Source 2](https://arxiv.org/abs/2612.36163)

## LongRua-Mech

[LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents](https://arxiv.org/abs/2612.36158) · 2026-12-22 · Method and evaluation sections or original results tables

A frozen perception model supports program generation while a deterministic controller enforces physical constraints and runs contact feedback at 25 Hz.

**Interpretation limits.** The authors report a single seed and 1,700 simulation episodes without Open. The four-dimensional mean and pooled episode average differ. Official board verification remains pending.

- **robodojo / LongRua-Mech · Astra high**: 90.43 Task progress score; Primary · Local Agent evaluation; primary-table-checked; paper date 2026-12-22. Full success rate: 88.27%. Checked Table 2. Single seed, 1,700 episodes, 46 ledgers. Equal dimension weights excluding Open. Pending official verification. Default guards off for the submitted configuration. [Original results](https://arxiv.org/html/2612.36158)
- **robodojo / LongRua-Mech · Sol high**: 74.44 Task progress score; Primary · Local Agent evaluation; primary-table-checked; paper date 2026-12-22. Full success rate: 69.1%. Checked Table 2. Single seed, 1,700 episodes, 46 ledgers. Equal dimension weights excluding Open. Pending official verification. Default guards off for the submitted configuration. [Original results](https://arxiv.org/html/2612.36158)
- **robodojo / LongRua-Mech · Sol xhigh**: 76.17 Task progress score; Primary · Local Agent evaluation; primary-table-checked; paper date 2026-12-22. Full success rate: 71.33%. Checked Table 2. Single seed, 1,700 episodes, 46 ledgers. Equal dimension weights excluding Open. Pending official verification. Default guards off for the submitted configuration. [Original results](https://arxiv.org/html/2612.36158)

[Source 1](https://arxiv.org/html/2612.36158) · [Source 2](https://arxiv.org/abs/2612.36158)

## WAM-Guard

[WAM-Guard: Three Weak Signals Make a Stronger Failure Monitor for World Action Models](https://arxiv.org/abs/2612.38068) · 2026-12-22 · Failure detection evaluation (LIBERO).

Combines complementary warning signals from a world-action model to detect failures during manipulation.

**Interpretation limits.** The evaluation spans ten long tasks and seven settings. Detecting a failure does not guarantee recovery.


[Source 1](https://arxiv.org/html/2612.38068) · [Source 2](https://arxiv.org/abs/2612.38068)

## NavInOne

[NavInOne: Joint Capability Learning for Sequential Multi-Object Navigation](https://arxiv.org/abs/2612.37792) · 2026-12-22 · Training data (NavInOne-Spatial). Multi-goal navigation (HM3D, MP3D).

Learns spatial reasoning, goal ordering, action selection and stopping jointly. A visual check validates proposed stops against persistent memory.

**Interpretation limits.** Full-episode success requires finding multiple targets. The larger models and training sets change together in some comparisons.


[Source 1](https://arxiv.org/html/2612.37792) · [Source 2](https://arxiv.org/abs/2612.37792)

## AT-RoPE

[Ordered Action Transport for Generative Robot Policies](https://arxiv.org/abs/2612.37738) · 2026-12-22 · Main comparison and robustness experiments (LIBERO, LIBERO-Pro, LIBERO-Plus). Table 3 (RoboTwin 2.0).

Encodes the order of preceding actions to transport information along a generated action sequence.

**Interpretation limits.** Compare each backbone against its own control. Smoothness, task success and robustness under distribution shift measure different effects.

- **libero / AT-RoPE · π0.5**: 97.4 Success (%); Primary · Ordered action transport; primary-table-checked; paper date 2026-12-22. Checked Table 1. Backbone-specific ordered action composition. [Original results](https://arxiv.org/html/2612.37738)
- **robotwin / AT-RoPE · π0.5**: 59.5 Success (%); Primary · Clean-to-random transfer; primary-table-checked; paper date 2026-12-22. Checked Table 3. Clean training with randomized transfer. Keep separate from mixed training. [Original results](https://arxiv.org/html/2612.37738)
- **libero / AT-RoPE · Fast-WAM**: 98.6 Success (%); Primary · Ordered action transport; primary-table-checked; paper date 2026-12-22. Checked Table 1. Backbone-specific ordered action composition. [Original results](https://arxiv.org/html/2612.37738)
- **robotwin / AT-RoPE · Fast-WAM**: 41.7 Success (%); Primary · Clean-to-random transfer; primary-table-checked; paper date 2026-12-22. Checked Table 3. Clean training with randomized transfer. Keep separate from mixed training. [Original results](https://arxiv.org/html/2612.37738)
- **libero / AT-RoPE · OpenWAM-α**: 99.4 Success (%); Primary · Ordered action transport; primary-table-checked; paper date 2026-12-22. Checked Table 1. Backbone-specific ordered action composition. [Original results](https://arxiv.org/html/2612.37738)
- **robotwin / AT-RoPE · OpenWAM-α**: 69.9 Success (%); Primary · Clean-to-random transfer; primary-table-checked; paper date 2026-12-22. Checked Table 3. Clean training with randomized transfer. Keep separate from mixed training. [Original results](https://arxiv.org/html/2612.37738)

[Source 1](https://arxiv.org/html/2612.37738) · [Source 2](https://arxiv.org/abs/2612.37738)

## PipeKV

[PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](https://arxiv.org/abs/2612.37657) · 2026-12-22 · Tables 1, 2 and 4 (LIBERO, RoboTwin 2.0).

Pipelines cache preparation with action generation to reduce latency in flow-matching controllers.

**Interpretation limits.** The four-suite experiment uses a different backbone from the bimanual experiment. Table 4 varies cache use and measures inference latency.

- **robotwin / PipeKV · Fast-WAM**: 91.06 Success (%); Primary · Pipelined cache; primary-table-checked; paper date 2026-12-22. Checked Table 2. Fast-WAM training protocol with pipelined cache inference. [Original results](https://arxiv.org/html/2612.37657)
- **libero / PipeKV · π0.5**: 96.45 Success (%); Primary · Pipelined cache; primary-table-checked; paper date 2026-12-22. Checked Table 1. Action generation with pipelined cache preparation. [Original results](https://arxiv.org/html/2612.37657)

[Source 1](https://arxiv.org/html/2612.37657) · [Source 2](https://arxiv.org/abs/2612.37657) · [Source 3](https://wu-didi.github.io/PipeKV/)

## SHINE

[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610) · 2026-12-22 · Benchmark construction and experiments (LIBERO-Goal-Switch\|Audio-Switch).

Coordinates speech interpretation, planning and policy execution when an instruction changes during manipulation.

**Interpretation limits.** Goal changes preserve the current scene. Spoken interaction adds recognition and timing errors, so its interaction score cannot be pooled with instruction success.

- **libero-goal-switch / SHINE · π0.5**: 77.34 Instruction success (%); Primary · Hard augmentation; primary-table-checked; paper date 2026-12-22. Checked Table 1. Instruction success requires all constraints. Target success alone is 85.06%. [Original results](https://arxiv.org/html/2612.37610)

[Source 1](https://arxiv.org/html/2612.37610) · [Source 2](https://arxiv.org/abs/2612.37610) · [Source 3](https://geyi-fan.github.io/Talk2Switch/)

## Body-of-Thought

[Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning](https://arxiv.org/abs/2612.37604) · 2026-12-22 · Benchmark design (BoTBench). Simulation setup (MuJoCo).

Evaluates whole-body reasoning by asking agents to program movements under coupled spatial and dynamic constraints. BoTSys tests and revises proposed programs.

**Interpretation limits.** The benchmark spans 20 task domains. Repeated physical refinement consumes extra attempts and changes the deployment budget.


[Source 1](https://arxiv.org/html/2612.37604) · [Source 2](https://arxiv.org/abs/2612.37604) · [Source 3](https://jaraxxus-me.github.io/BoTBench/)

## PER

[PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction](https://arxiv.org/abs/2612.37531) · 2026-12-22 · Table 1 (RoboTwin 2.0).

Trains bimanual policies to coordinate observation and manipulation through active perception.

**Interpretation limits.** Table 1 tests cooperative observation on eight selected tasks. The resulting rates do not represent all 50 tasks.

- **robotwin / PER +obs**: 57.38 Success (%); Primary · Cooperative observation; primary-table-checked; paper date 2026-12-22. Checked Table I. Equal weight per selected task. The second gripper assists observation. [Original results](https://arxiv.org/html/2612.37531)
- **robotwin / PER +obs**: 31.63 Success (%); Primary · Cooperative observation; primary-table-checked; paper date 2026-12-22. Checked Table I. Equal weight per selected task. The second gripper assists observation. [Original results](https://arxiv.org/html/2612.37531)

[Source 1](https://arxiv.org/html/2612.37531) · [Source 2](https://arxiv.org/abs/2612.37531) · [Source 3](https://hea1or.github.io/PER/)

## RUA-Arena

[RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](https://arxiv.org/abs/2612.37516) · 2026-12-22 · Benchmark design and Table 2 (RUA-Arena).

Compares how robot-use agents practice and transfer their accumulated skills to held-out tasks with further learning disabled.

**Interpretation limits.** Each harness and model pairing receives 210 evaluation episodes. Variation in inference time matters when comparing the seven harnesses.


[Source 1](https://arxiv.org/html/2612.37516) · [Source 2](https://arxiv.org/abs/2612.37516) · [Source 3](https://xwzhang221.github.io/RUA-Arena/)

## AgenDexGrasp

[AgenDexGrasp: Universal Cross-Embodiment Dexterous Grasping with Agent-Learned Skills](https://arxiv.org/abs/2612.37328) · 2026-12-22 · Grasping tasks with changes to hands, mounting and object sets in Tables I and II.

Generates grasp programs conditioned on hand geometry for transfer across hands, arms and mounting configurations.

**Interpretation limits.** A shared policy is evaluated per task. Optional few-shot adaptation uses additional examples and changes the zero-shot comparison.


[Source 1](https://arxiv.org/html/2612.37328) · [Source 2](https://arxiv.org/abs/2612.37328) · [Source 3](https://nus-lins-lab.github.io/AgenDexGraspWeb/)

## StreamingRUA

[StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents](https://arxiv.org/abs/2612.37232) · 2026-12-22 · Physical choice experiments (RoboSuite).

Quantifies which requests remain physically achievable while a robot moves before an instruction arrives. Shared commands can rule out future choices.

**Interpretation limits.** Delayed information can improve success when a movement clears a falling object. Results depend on timing and the distribution of requests.


[Source 1](https://arxiv.org/html/2612.37232) · [Source 2](https://arxiv.org/abs/2612.37232)

## InfoGainVLA

[InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification](https://arxiv.org/abs/2612.37219) · 2026-12-22 · Tables I and II (LIBERO).

Allocates a limited visual token budget across views according to their information content for action prediction.

**Interpretation limits.** Table I varies the retained token count. Jetson Thor hardware timing and the desktop measurements in Table II have different operating points.

- **libero / InfoGainVLA · OpenVLA-OFT**: 97 Success (%); Primary · 75% pruning; primary-table-checked; paper date 2026-12-22. Checked Table I. 128 visual tokens retained from 512. [Original results](https://arxiv.org/html/2612.37219)

[Source 1](https://arxiv.org/html/2612.37219) · [Source 2](https://arxiv.org/abs/2612.37219)

## RGBMimic

[RGBMimic: Direct Humanoid Control from Monocular RGB Video](https://arxiv.org/abs/2612.37182) · 2026-12-22 · Humanoid experiments (MuJoCo).

Uses a differentiable world model during training to learn humanoid control directly from monocular video.

**Interpretation limits.** The training model supplies gradients. Policy deployment does not require online generation of future video.


[Source 1](https://arxiv.org/html/2612.37182) · [Source 2](https://arxiv.org/abs/2612.37182)

## ForceSteer

[ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning](https://arxiv.org/abs/2612.37085) · 2026-12-22 · Physical assembly success and peak interaction forces.

Uses measured force to guide the initial action noise and adapt compliance during assembly.

**Interpretation limits.** The physical study measures both completion and peak force. Reducing peak force alone does not establish insertion success.


[Source 1](https://arxiv.org/html/2612.37085) · [Source 2](https://arxiv.org/abs/2612.37085)

## Navigate on the Fly

[Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map](https://arxiv.org/abs/2612.36778) · 2026-12-22 · Graph construction and localization in four scenes.

Builds a visual graph using keypoint matches and monocular depth and localizes new views by image similarity.

**Interpretation limits.** Four scenes support comparisons of graph construction time and memory. Estimated collision rates do not replace physical safety tests.


[Source 1](https://arxiv.org/html/2612.36778) · [Source 2](https://arxiv.org/abs/2612.36778) · [Source 3](https://spacetime-vision-robotics-laboratory.github.io/navigate-on-the-fly/)

## Demonstration Stress Tests

[Successful, but Lucky: Policy-Free Physical Health Checks and Repair for Robot Demonstrations](https://arxiv.org/abs/2612.36489) · 2026-12-22 · The revised tables track demonstration exclusions, physically verified reuse and evaluation under unaudited shifts.

Replays successful demonstrations under physical perturbations and repairs trajectories that depend on favorable contact conditions.

**Interpretation limits.** The audit covers 500 human and 800 generated demonstrations on two insertion tasks. The comparison with filtering depends on the number of retained examples.


[Source 1](https://arxiv.org/html/2612.36489) · [Source 2](https://arxiv.org/abs/2612.36489)

## 4DTac

[4DTac: Imagining Touch from Visual Geometry for Contact-Rich Manipulation](https://arxiv.org/abs/2612.36281) · 2026-12-22 · Tables 1 and 2 (LIBERO, LIBERO-Plus).

Infers contact from visual geometry and uses the synthetic tactile representation for manipulation without a physical tactile sensor.

**Interpretation limits.** Tables 1 and 2 separate the original four suites from seven perturbations. The inferred contact signal depends on geometric reconstruction.

- **libero / flex-π + 4DTac**: 98.7 Success (%); Primary · Geometry-derived contact; primary-table-checked; paper date 2026-12-22. Checked Table 1. Contact inferred from visual geometry. [Original results](https://arxiv.org/html/2612.36281)
- **libero-plus / flex-π + 4DTac**: 92.3 Success (%); Primary · Geometry-derived contact; primary-table-checked; paper date 2026-12-22. Checked Table 2. The reported Total excludes original LIBERO. [Original results](https://arxiv.org/html/2612.36281)

[Source 1](https://arxiv.org/html/2612.36281) · [Source 2](https://arxiv.org/abs/2612.36281) · [Source 3](https://haoming99.github.io/4DTac)

## PlanSpan

[PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models](https://arxiv.org/abs/2612.36206) · 2026-12-22 · Adaptive horizon experiments (LIBERO, FurnitureBench).

Learns how much of an action chunk to execute before requesting a new plan from a frozen controller.

**Interpretation limits.** Longer execution reduces replanning but delays reactions. Comparisons depend on action frequency and the policy used for training.


[Source 1](https://arxiv.org/html/2612.36206) · [Source 2](https://arxiv.org/abs/2612.36206) · [Source 3](https://alek5k.github.io/plan_span/)

## LVP

[Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](https://arxiv.org/abs/2612.36153) · 2026-12-22 · Table 1 (SimplerEnv).

Reuses the acting model as a visual question answering system to evaluate action choices without training another verifier.

**Interpretation limits.** Success comparisons depend on the number of candidate actions and the prompt. A separate evaluation measures the token budget.


[Source 1](https://arxiv.org/html/2612.36153) · [Source 2](https://arxiv.org/abs/2612.36153)

## PhysHear

[Learning Embodied Spatial Hearing in Physically Faithful Acoustic Worlds](https://arxiv.org/abs/2612.38003) · 2026-12-22 · Audio and visual perception experiments on PhysHear-Bench, PhysHear-Sim.

Simulates spatial audio and aligns it with visual observations and pose for sound-source and speaker reasoning.

**Interpretation limits.** The two tracks provide different evidence. Multi-source questions use panoramic views and spatial audio.


[Source 1](https://arxiv.org/html/2612.38003) · [Source 2](https://arxiv.org/abs/2612.38003) · [Source 3](https://physhear.github.io)

## Touch-AoE

[Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation](https://arxiv.org/abs/2612.37032) · 2026-12-22 · Sections IV and V cover Touch-AoE GT, FeelFormer Annotations and tactile forecasting.

FeelFormer estimates hand pose, interaction surfaces and touch together from egocentric video. Measured contact and geometry provide supervision for the visual model.

**Interpretation limits.** The ground-truth test and the larger set of predicted labels have different provenance. Transfer to a physical hand evaluates tactile forecasting.


[Source 1](https://arxiv.org/html/2612.37032) · [Source 2](https://arxiv.org/abs/2612.37032) · [Source 3](https://ant-research.github.io/Touch-AoE/)

## DexDual

[DexDual: Coordination-Aware and Contact-Guided Action Generation for High-DoF Bimanual Dexterous Manipulation](https://arxiv.org/abs/2612.36161) · 2026-12-22 · Table I on DexJoCo.

Represents coordination between hands in action tokens and uses predicted contact probabilities to weight the training loss for individual finger joints.

**Interpretation limits.** Table I tests five bimanual tasks. Object randomization and full randomization change different aspects of the scene.


[Source 1](https://arxiv.org/html/2612.36161) · [Source 2](https://arxiv.org/abs/2612.36161)

## Keep-In-Touch

[Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video](https://arxiv.org/abs/2612.37691) · 2026-12-22 · Tables I to III on MuJoCo Warp.

Transfers the timing and location of contacts from generated human demonstrations through reconstruction, retargeting and whole-body control.

**Interpretation limits.** Three tasks are demonstrated on a Unitree G1. The extended baseline changes training settings and uses more simulator steps.


[Source 1](https://arxiv.org/html/2612.37691) · [Source 2](https://arxiv.org/abs/2612.37691) · [Source 3](https://hojjunekim.github.io/kit)

## PIVOT

[PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations](https://arxiv.org/abs/2612.36440) · 2026-12-22 · Tables 4 and 5 on LIBERO, LIBERO-PRO.

Uses one successful demonstration to calibrate progress from frozen action-model features. The resulting score can select among short action previews or weight training examples.

**Interpretation limits.** Table 4 evaluates closed-loop selection over four complete suites and eight separate position-swap tasks. Offline behavior cloning changes the policy in a different experiment.

- **libero / PIVOT · Base policy**: 71.2 Success (%); Primary · Action selection; primary-table-checked; paper date 2026-12-22. Checked Table 4. Ten tasks and 300 episodes per suite. Equal suite weighting. This comparison changes preview selection and excludes offline cloning. [Original results](https://arxiv.org/html/2612.36440)
- **libero-pro / PIVOT · Base policy**: 49 Success (%); Primary · Action selection; primary-table-checked; paper date 2026-12-22. Checked Table 4. 400 episodes across eight tasks. Mean of task success rates. This is a position-only subset. [Original results](https://arxiv.org/html/2612.36440)
- **libero / PIVOT**: 74.3 Success (%); Primary · Action selection; primary-table-checked; paper date 2026-12-22. Checked Table 4. Ten tasks and 300 episodes per suite. Equal suite weighting. This comparison changes preview selection and excludes offline cloning. [Original results](https://arxiv.org/html/2612.36440)
- **libero-pro / PIVOT**: 64.8 Success (%); Primary · Action selection; primary-table-checked; paper date 2026-12-22. Checked Table 4. 400 episodes across eight tasks. Mean of task success rates. This is a position-only subset. [Original results](https://arxiv.org/html/2612.36440)

[Source 1](https://arxiv.org/html/2612.36440) · [Source 2](https://arxiv.org/abs/2612.36440)

## Pace Your Tokens

[Pace Your Tokens: Efficient Embodied Search in Open-world Indoor Scenes](https://arxiv.org/abs/2612.35894) · 2026-12-21 · Method and evaluation sections or original results tables

Maintains compact search evidence, retrieves details on demand and groups navigation actions to control how often the model reasons.

**Interpretation limits.** The GOAT-Bench evaluation selects one episode per house. Price assumptions and token caching affect the reported cost.


[Source 1](https://arxiv.org/html/2612.35894) · [Source 2](https://arxiv.org/abs/2612.35894)

## Scaling Reinforcement Learning in World Models

[Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](https://arxiv.org/abs/2612.35592) · 2026-12-21 · Method and evaluation sections or original results tables

Expands a training curriculum with image editing, validates initial scenes in a world model and learns from simulated rollouts with model-based rewards.

**Interpretation limits.** Scaling to 1,024 tasks and 16,384 starts is evaluated on 228 unseen physical tasks. The policy depends on the fidelity of generated experience.


[Source 1](https://arxiv.org/pdf/2612.35592) · [Source 2](https://arxiv.org/abs/2612.35592) · [Source 3](https://arxiv.org/pdf/2612.35592v2)

## SIMON

[Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514) · 2026-12-21 · Method and evaluation sections or original results tables

A coding agent revises humanoid motions from rollout feedback and retains verified reflections, tools and skills as language context across tasks.

**Interpretation limits.** The study separates motion retargeting and first-attempt performance on unseen tasks. Context transfer leaves model weights fixed.


[Source 1](https://arxiv.org/pdf/2612.35514) · [Source 2](https://arxiv.org/abs/2612.35514) · [Source 3](https://simon-agentic-humanoid.github.io/)

## DexWLA

[DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](https://arxiv.org/abs/2612.35449) · 2026-12-21 · Method and evaluation sections or original results tables

Connects a semantic planner to a dexterous controller that models physical dynamics across modalities and reacts to interaction feedback.

**Interpretation limits.** Bench2Dex uses vision alone in Table 1. Physical puzzle completion under disturbances uses a separate protocol.


[Source 1](https://arxiv.org/html/2612.35449v2) · [Source 2](https://arxiv.org/html/2612.35449) · [Source 3](https://arxiv.org/abs/2612.35449) · [Source 4](https://dexwla.github.io)

## RoboVIF

[RoboVIF: Do Robots Follow What They Are Shown?](https://arxiv.org/abs/2612.35352) · 2026-12-21 · Method and evaluation sections or original results tables

Tests whether a robot follows procedural and spatial information shown in demonstrations when either the environment or the mission changes.

**Interpretation limits.** The 22 task families have different test budgets for model agents and direct policies. Table 1 averages over twelve family groups.


[Source 1](https://arxiv.org/html/2612.35352) · [Source 2](https://arxiv.org/abs/2612.35352) · [Source 3](https://robovif.github.io)

## MoMaInf

[Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents](https://arxiv.org/abs/2612.35350) · 2026-12-21 · Method and evaluation sections or original results tables

Builds interactive simulation scenes with shared event definitions for observation, skill transfer, demonstration annotation, reward and evaluation.

**Interpretation limits.** Scene-specific rubrics and robot configurations determine the available signals. A shared interface alone does not guarantee transfer to hardware.


[Source 1](https://arxiv.org/html/2612.35350) · [Source 2](https://arxiv.org/abs/2612.35350)

## AALS-1T

[Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration](https://arxiv.org/abs/2612.35284) · 2026-12-21 · Method and evaluation sections or original results tables

Uses a single teleoperated demonstration and subsequent physical practice to refine manipulation skills that a coding agent invokes through tools.

**Interpretation limits.** The reference task rotates a supported tabletop. Reverse rotation tests transfer within that task rather than across objects.


[Source 1](https://arxiv.org/html/2612.35284) · [Source 2](https://arxiv.org/abs/2612.35284)

## RoboNemesis

[RoboNemesis: Active Testing of Agentic Robotics](https://arxiv.org/abs/2612.35259) · 2026-12-21 · Method and evaluation sections or original results tables

Inspects a fixed robot program and its rollouts to generate valid scenes that test the physical assumptions behind successful executions.

**Interpretation limits.** Table I focuses on programs that initially scored perfectly. Failure discovery depends on the search budget and does not estimate ordinary task success.


[Source 1](https://arxiv.org/html/2612.35259) · [Source 2](https://arxiv.org/abs/2612.35259) · [Source 3](https://research.nvidia.com/labs/agentic-robot-intelligence-lab/projects/robneme/)

## DR-JEPA

[DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision](https://arxiv.org/abs/2612.35193) · 2026-12-21 · Method and evaluation sections or original results tables

Tracks latent state from executed actions between camera observations and corrects the estimate when fresh images arrive.

**Interpretation limits.** The single-camera evaluation separates dropped, delayed, replayed and corrupted frames. Scene perturbations alter the underlying task.

- **libero / DR-JEPA**: 85.6 Success (%); Primary · Closed; primary-table-checked; paper date 2026-12-21. Checked Table 1. Single camera. One image per chunk. [Original results](https://arxiv.org/html/2612.35193)
- **libero / DR-JEPA**: 80.8 Success (%); Primary · Every 25 steps; primary-table-checked; paper date 2026-12-21. Checked Table 1. Single camera. Images sampled at fixed step intervals between latent updates. [Original results](https://arxiv.org/html/2612.35193)
- **libero / DR-JEPA**: 75.7 Success (%); Primary · Every 50 steps; primary-table-checked; paper date 2026-12-21. Checked Table 1. Single camera. Images sampled at fixed step intervals between latent updates. [Original results](https://arxiv.org/html/2612.35193)
- **libero-plus / DR-JEPA**: 43.4 Success (%); Primary · Scene perturbation; primary-table-checked; paper date 2026-12-21. Checked Table 1. Single-camera policy with perturbed scenes. [Original results](https://arxiv.org/html/2612.35193)

[Source 1](https://arxiv.org/html/2612.35193) · [Source 2](https://arxiv.org/abs/2612.35193)

## REARVIEW

[REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2612.35153) · 2026-12-21 · Method and evaluation sections or original results tables

Updates a fixed number of memory slots and selects a predicted future latent frame for action generation. An asynchronous world model provides lookahead without decoding image pixels.

**Interpretation limits.** Table 1 uses twelve rollouts per physical task. The reported 82.1% measures stage completion and can credit partially completed tasks.


[Source 1](https://arxiv.org/html/2612.35153) · [Source 2](https://arxiv.org/abs/2612.35153) · [Source 3](https://theia0001.github.io/rearview/)

## Datum-4B

[Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents](https://arxiv.org/abs/2612.35146) · 2026-12-21 · Method and evaluation sections or original results tables

Uses simulator state to script demonstrations that supervise reasoning and text actions. Reinforcement learning then improves command reliability using task rewards.

**Interpretation limits.** Table 2 averages four LIBERO suites. The reward-only baseline achieved four successes in 1,952 attempts, leaving too little signal for an initial update.

- **libero / Datum-4B · SFT**: 74.3 Success (%); Primary · Scripted demonstrations; primary-table-checked; paper date 2026-12-21. Checked Tables 2 and 10. Ten tasks per suite and fifty initial states per task. Supervised training only. [Original results](https://arxiv.org/html/2612.35146)
- **libero / Datum-4B · SFT+RL**: 80.6 Success (%); Primary · Scripted demonstrations; primary-table-checked; paper date 2026-12-21. Checked Tables 2 and 10. Ten tasks per suite and fifty initial states per task. Forty more reinforcement learning updates. [Original results](https://arxiv.org/html/2612.35146)
- **libero-plus / Datum-4B · SFT**: 63.6 Success (%); Primary · Scripted demonstrations; primary-table-checked; paper date 2026-12-21. Checked Figure 4 and Table 11. 784 trials over seven perturbations. The training scripts cover all 40 base tasks. [Original results](https://arxiv.org/html/2612.35146)
- **libero-pro / Datum-4B · SFT**: 63.4 Success (%); Primary · Scripted demonstrations; primary-table-checked; paper date 2026-12-21. Checked Figure 4 and Table 11. 112 trials for each of four conditions. The training scripts cover all 40 base tasks. [Original results](https://arxiv.org/html/2612.35146)
- **libero-plus / Datum-4B · SFT-RL**: 73.2 Success (%); Primary · Scripted demonstrations; primary-table-checked; paper date 2026-12-21. Checked Figure 4 and Table 11. 784 trials over seven perturbations. The training scripts cover all 40 base tasks. [Original results](https://arxiv.org/html/2612.35146)
- **libero-pro / Datum-4B · SFT-RL**: 68.3 Success (%); Primary · Scripted demonstrations; primary-table-checked; paper date 2026-12-21. Checked Figure 4 and Table 11. 112 trials for each of four conditions. The training scripts cover all 40 base tasks. [Original results](https://arxiv.org/html/2612.35146)

[Source 1](https://arxiv.org/html/2612.35146) · [Source 2](https://arxiv.org/abs/2612.35146) · [Source 3](https://bennidict23.github.io/Datum-4B/)

## Cross-Embodiment Loco-Manipulation Agent

[A Cross-Embodiment Agent for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.35138) · 2026-12-21 · Method and evaluation sections or original results tables

Writes programs to coordinate locomotion and manipulation and inspects execution feedback on wheeled and bipedal embodiments.

**Interpretation limits.** The agent passed 72 of 145 tasks across ten simulated benchmarks. One seed per task and local termination rules prevent direct leaderboard comparisons.


[Source 1](https://arxiv.org/html/2612.35138) · [Source 2](https://arxiv.org/abs/2612.35138)

## SafeRobo

[SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation](https://arxiv.org/abs/2612.35137) · 2026-12-21 · Method and evaluation sections or original results tables

Records physical risk scenarios and expected safe responses and tests how continued pretraining affects manipulation and recovery.

**Interpretation limits.** The 500-hour corpus covers 38,148 trajectories on four platforms. The hardware safety tests sample selected risks.


[Source 1](https://arxiv.org/html/2612.35137) · [Source 2](https://arxiv.org/abs/2612.35137)

## PreAct

[PreAct: Augmenting Robot-Use Agents with a Counterfactual Physical Reasoning Tool](https://arxiv.org/abs/2612.34891) · 2026-12-21 · Tables 1–3 cover the five-task paired simulation study, physical dual-arm trials and the separate tool ablation.

Uses a counterfactual physics model to predict contact and force outcomes before a robot-use agent selects its next bimanual action.

**Interpretation limits.** Twenty paired layouts per task yield 42.2 progress and 14% success. The custom four-stage evaluation is separate from the official Agent ranking.

- **robodojo / PreAct**: 42.2 Task progress score; Primary · Contact prediction; primary-table-checked; paper date 2026-12-21. Full success rate: 14%. Revised Table 1 retains 42.2 progress and 14% success over five tasks. Earlier manuscript label FoCo-WAM. The historical row ID is unchanged. [Original results](https://arxiv.org/html/2612.34891)

[Source 1](https://arxiv.org/html/2612.34891) · [Source 2](https://arxiv.org/abs/2612.34891)

## PARIS

[PARIS: A Physical Agent-in-the-Loop Recursive Improvement System for High-Precision Robotic Manipulation](https://arxiv.org/abs/2612.34830) · 2026-12-21 · Method and evaluation sections or original results tables

Learns when to request physical intervention and switch from a pretrained policy to a specialist. Executed actions during takeovers and handbacks train the specialist.

**Interpretation limits.** The physical comparison separates corrective experience from regularization alone. Request timing changes which actions enter training.


[Source 1](https://arxiv.org/html/2612.34830) · [Source 2](https://arxiv.org/abs/2612.34830)

## LiveRUA

[LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811) · 2026-12-21 · Method and evaluation sections or original results tables

Separates a frozen planner, a learned telemetry monitor and an interruptible controller. The monitor can stop or redirect motion without waiting for the planner.

**Interpretation limits.** The 40-task study distinguishes handling an interruption from completing the revised task. The hardware stopping tests and offline audio classification have different endpoints.

- **libero-live / LiveRUA · Fast-RUA-9B-SFT**: 77.5 Success (%); Primary · 2 Hz · Static; primary-table-checked; paper date 2026-12-21. Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. [Original results](https://arxiv.org/html/2612.34811)
- **libero-live / LiveRUA · Fast-RUA-9B-SFT**: 45 Success (%); Primary · 2 Hz · Target shift; primary-table-checked; paper date 2026-12-21. Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. [Original results](https://arxiv.org/html/2612.34811)
- **libero-live / LiveRUA · Fast-RUA-9B-SFT**: 17.5 Success (%); Primary · 2 Hz · Goal switch; primary-table-checked; paper date 2026-12-21. Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. [Original results](https://arxiv.org/html/2612.34811)
- **libero-live / LiveRUA · Fast-RUA-27B-RL**: 88.3 Success (%); Primary · 2 Hz · Static; primary-table-checked; paper date 2026-12-21. Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. [Original results](https://arxiv.org/html/2612.34811)
- **libero-live / LiveRUA · Fast-RUA-27B-RL**: 54.2 Success (%); Primary · 2 Hz · Target shift; primary-table-checked; paper date 2026-12-21. Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. [Original results](https://arxiv.org/html/2612.34811)
- **libero-live / LiveRUA · Fast-RUA-27B-RL**: 55.8 Success (%); Primary · 2 Hz · Goal switch; primary-table-checked; paper date 2026-12-21. Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. [Original results](https://arxiv.org/html/2612.34811)

[Source 1](https://arxiv.org/html/2612.34811) · [Source 2](https://arxiv.org/abs/2612.34811)

## FS-Nav

[FS-Nav: A Parallel Fast-Slow Dual-System Framework for Large-Model-Based Zero-Shot Object Navigation](https://arxiv.org/abs/2612.34800) · 2026-12-21 · Method and evaluation sections or original results tables

Runs fast local navigation in parallel with slower scene-graph reasoning for zero-shot search.

**Interpretation limits.** Table 1 compares object search on three validation sets. Runtime depends on the frequency of slower scene updates.


[Source 1](https://arxiv.org/html/2612.34800) · [Source 2](https://arxiv.org/abs/2612.34800)

## SemMimic

[SemMimic: Language as the Reference for Humanoid Control](https://arxiv.org/abs/2612.34482) · 2026-12-21 · Method and evaluation sections or original results tables

Maps a language instruction directly to continuous humanoid control codes and uses semantic alignment to guide the executed movement.

**Interpretation limits.** Caption retrieval on the combined test set measures motion and language agreement. A high rank does not establish task completion.


[Source 1](https://arxiv.org/html/2612.34482) · [Source 2](https://arxiv.org/abs/2612.34482)

## Unisis

[Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment](https://arxiv.org/abs/2612.34431) · 2026-12-21 · Method and evaluation sections or original results tables

Coordinates simulation and rendering through a common interface that records clipped commands and separates policy execution across physics engines.

**Interpretation limits.** Nine trials per engine give limited evidence of cross-engine consistency. Public repository access could not be verified.


[Source 1](https://arxiv.org/html/2612.34431) · [Source 2](https://arxiv.org/abs/2612.34431)

## TreeHarness

[TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement](https://arxiv.org/abs/2612.34417) · 2026-12-21 · Method and evaluation sections or original results tables

Uses verified task decomposition trees for retrieval and separates successful search branches from failed attempts to construct learning data.

**Interpretation limits.** The controller stays frozen. Checkpoint restoration increases success and must be separated from continuous execution in unseen kitchens.


[Source 1](https://arxiv.org/html/2612.34417v2) · [Source 2](https://arxiv.org/html/2612.34417) · [Source 3](https://arxiv.org/abs/2612.34417)

## AfterImage

[AfterImage: Object-Grounded Attention for Vision-Language-Action Policies](https://arxiv.org/abs/2612.34384) · 2026-12-21 · Method and evaluation sections or original results tables

Isolates positional rotations in frozen attention and tests object-grounded retrieval of visual features for control.

**Interpretation limits.** The Plus comparison pools 10,030 perturbation instances after 20,000 adaptation steps. Frozen-policy interventions use a different protocol.

- **libero-plus / CORA · π0**: 26.32 Success (%); Primary · 20,000 adaptation steps; primary-table-checked; paper date 2026-12-21. Checked Table 3. Pooled over 10,030 cases after LIBERO fine-tuning. [Original results](https://arxiv.org/html/2612.34384)
- **libero-plus / CORA · π0.5**: 77.21 Success (%); Primary · 20,000 adaptation steps; primary-table-checked; paper date 2026-12-21. Checked Table 3. Pooled over 10,030 cases after LIBERO fine-tuning. [Original results](https://arxiv.org/html/2612.34384)

[Source 1](https://arxiv.org/html/2612.34384) · [Source 2](https://arxiv.org/abs/2612.34384) · [Source 3](https://cyanhaze.github.io/projects/AfterImage/)

## StateVLA

[StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models](https://arxiv.org/abs/2612.34336) · 2026-12-21 · Method and evaluation sections or original results tables

Maintains a metric three-dimensional state across views and separates task identity from changing scene geometry.

**Interpretation limits.** RLBench and physical transfer probe viewpoint changes and unseen tasks under different conditions.


[Source 1](https://arxiv.org/html/2612.34336v2) · [Source 2](https://arxiv.org/html/2612.34336) · [Source 3](https://arxiv.org/abs/2612.34336)

## PLATO

[PLATO: A Unified World-State Representation for VLA Perception and Prediction](https://arxiv.org/abs/2612.34276) · 2026-12-21 · Method and evaluation sections or original results tables

Learns world-state tokens with multiview geometry, semantics and dynamics supervision. The action-only path skips tokenization and future-state generation at deployment.

**Interpretation limits.** Table 2 separates use of continuous context from supervision alone. The context adds information at inference and changes the LIBERO-Plus result.

- **libero-plus / PLATO**: 88.82 Success (%); Primary · Supervision only; primary-table-checked; paper date 2026-12-21. Checked Table 2. Supervision only. Same seven perturbation categories. [Original results](https://arxiv.org/html/2612.34276)
- **libero-plus / PLATO**: 89.88 Success (%); Primary · Continuous context; primary-table-checked; paper date 2026-12-21. Checked Table 2. Continuous context. Same seven perturbation categories. [Original results](https://arxiv.org/html/2612.34276)
- **robotwin / PLATO**: 89.72 Success (%); Primary · Pretraining supervision; primary-table-checked; paper date 2026-12-21. Checked Table 1. Actions with world-state supervision. The authors report each evaluation split separately. [Original results](https://arxiv.org/html/2612.34276)
- **robotwin / PLATO**: 89.18 Success (%); Primary · Pretraining supervision; primary-table-checked; paper date 2026-12-21. Checked Table 1. Actions with world-state supervision. The authors report each evaluation split separately. [Original results](https://arxiv.org/html/2612.34276)

[Source 1](https://arxiv.org/html/2612.34276) · [Source 2](https://arxiv.org/abs/2612.34276) · [Source 3](https://yuyinyang3y.github.io/PLATO/)

## Rehearsal

[Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence](https://arxiv.org/abs/2612.34257) · 2026-12-21 · Method and evaluation sections or original results tables

Coordinates distributed world-model rollouts with offline policy optimization. Saros predicts the consequences of actions using heterogeneous robot experience.

**Interpretation limits.** The physical comparison spans 200 tasks and three embodiments. World-model training hours differ from the data budget used for policy improvement.


[Source 1](https://arxiv.org/html/2612.34257) · [Source 2](https://arxiv.org/abs/2612.34257)

## RING-Nav

[A Recursive Self-Improving Harness for Training-Free Generalist Navigation](https://arxiv.org/abs/2612.34244) · 2026-12-21 · Method and evaluation sections or original results tables

A frozen model selects shared navigation tools with episodic memory and feedback. A cross-episode experience graph changes how the agent chooses tools.

**Interpretation limits.** Route following, object search and heterogeneous multi-stage navigation have different success criteria. Memory gains depend on the experience available across episodes.


[Source 1](https://arxiv.org/html/2612.34244) · [Source 2](https://arxiv.org/abs/2612.34244)

## Embodied Interaction Harness

[Embodied Interaction Harness: A Real-Time Runtime for Multimodal Human-Robot Interaction](https://arxiv.org/abs/2612.34237) · 2026-12-21 · Method and evaluation sections or original results tables

Routes asynchronous sensor events to rapid reflexes and slower reasoning modules and coordinates interruption recovery with speech and motion.

**Interpretation limits.** Trace-based recovery and interaction fluency on one humanoid do not establish transfer to another robot.


[Source 1](https://arxiv.org/html/2612.34237) · [Source 2](https://arxiv.org/abs/2612.34237)

## DRIBench

[DRIBench: A Benchmark for Distributed Robot Interaction in Manipulation](https://arxiv.org/abs/2612.34176) · 2026-12-21 · Method and evaluation sections or original results tables

Replaces one of two expert robots with the policy under test while keeping its partner fixed across trials. Interaction requires independent, sequential or coordinated behavior.

**Interpretation limits.** Thirty tasks have Easy and Hard variants. Testing with a fixed expert does not measure how two learned policies adapt to one another.


[Source 1](https://arxiv.org/html/2612.34176) · [Source 2](https://arxiv.org/abs/2612.34176) · [Source 3](https://zgca-hmi-lab.github.io/DRIBench/)

## EmbodiGrade

[EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works](https://arxiv.org/abs/2612.34004) · 2026-12-21 · Method and evaluation sections or original results tables

Tests transfer from laboratory manipulation to a wider range of work tasks under zero-shot, few-shot and single-demonstration conditioning.

**Interpretation limits.** Table 2 weights laboratory and real-world tasks 30% and 70%. The few-shot track fine-tunes on a 95-task subset.


[Source 1](https://arxiv.org/html/2612.34004) · [Source 2](https://arxiv.org/abs/2612.34004)

## Anatomy of Embodied Agent Harnesses

[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/abs/2612.33998) · 2026-12-21 · Method and evaluation sections or original results tables

Organizes the interface between reasoning and execution by action abstraction, feedback and adaptation in closed-loop systems.

**Interpretation limits.** The taxonomy compares six abstraction levels. It offers a framework for analyzing designs without a controlled ranking of implementations.


[Source 1](https://arxiv.org/html/2612.33998) · [Source 2](https://arxiv.org/abs/2612.33998)

## EmbodiMind

[EmbodiMind: Advancing Physical Intelligence with Dense Learning through Bidirectional Self-Improvement](https://arxiv.org/abs/2612.33875) · 2026-12-21 · Method and evaluation sections or original results tables

Derives progress criteria from simulated attempts and applies them to earlier experience to recover lessons that guide future actions.

**Interpretation limits.** RoboCasa365 covers 2,500 episodes across 50 tasks. The 16 held-out composite tasks are a subset.


[Source 1](https://arxiv.org/html/2612.33875) · [Source 2](https://arxiv.org/abs/2612.33875)

## JEPA (8 frames)

[Boosting Compositional Generalization in VLAs with World Understanding from JEPA](https://arxiv.org/abs/2612.33834) · 2026-12-21 · Method and evaluation sections or original results tables

Transfers predictive representations from video to action learning and compares how much temporal context helps compose familiar skills.

**Interpretation limits.** RoboCasa separates atomic and compositional tasks. The LIBERO mean uses 50 episodes per task.

- **libero / JEPA (8 frames)**: 97.65 Success (%); Primary · Eight frames; primary-table-checked; paper date 2026-12-21. Checked Table 4. 50 episodes per task, mean of four suites. [Original results](https://arxiv.org/html/2612.33834)

[Source 1](https://arxiv.org/html/2612.33834) · [Source 2](https://arxiv.org/abs/2612.33834)

## PRIME

[Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds](https://arxiv.org/abs/2612.33800) · 2026-12-21 · Method and evaluation sections or original results tables

Uses reinforcement learning in programmable environments to teach a 27B model to write and execute Python for measurement, planning and action from color and depth.

**Interpretation limits.** Table 2 adds tools at test time in a separate condition. Five physical xArm7 tasks have a different distribution from the held-out simulations.

- **libero / PRIME**: 56.5 Success (%); Primary · Zero-shot programming with RGB-D; primary-table-checked; paper date 2026-12-21. Checked Table 2. Extended control budget. No training on this benchmark. Original tool set. [Original results](https://arxiv.org/html/2612.33800)
- **robolab / PRIME**: 46.4 Success (%); Primary · Zero-shot programming with RGB-D; primary-table-checked; paper date 2026-12-21. Checked Table 2. Default protocol. No training on this benchmark. Original tool set. [Original results](https://arxiv.org/html/2612.33800)
- **robodojo / PRIME**: 11.7 Success (%); Primary · Zero-shot programming with RGB-D; primary-table-checked; paper date 2026-12-21. Checked Table 2. Extended budget and detailed instructions. No training on this benchmark. Original tool set. [Original results](https://arxiv.org/html/2612.33800)
- **libero / PRIME + tools**: 61.5 Success (%); Primary · Zero-shot programming with RGB-D; primary-table-checked; paper date 2026-12-21. Checked Table 2. Extended control budget. No training on this benchmark. Additional tools supplied at test time. [Original results](https://arxiv.org/html/2612.33800)
- **robolab / PRIME + tools**: 51.7 Success (%); Primary · Zero-shot programming with RGB-D; primary-table-checked; paper date 2026-12-21. Checked Table 2. Default protocol. No training on this benchmark. Additional tools supplied at test time. [Original results](https://arxiv.org/html/2612.33800)
- **robodojo / PRIME + tools**: 17.4 Success (%); Primary · Zero-shot programming with RGB-D; primary-table-checked; paper date 2026-12-21. Checked Table 2. Extended budget and detailed instructions. No training on this benchmark. Additional tools supplied at test time. [Original results](https://arxiv.org/html/2612.33800)

[Source 1](https://arxiv.org/html/2612.33800) · [Source 2](https://arxiv.org/abs/2612.33800) · [Source 3](https://umass-embodied-agi.github.io/PRIME/)

## FOVI-Dex

[FOVI-Dex: Foveation enables efficient perceptive learning of dexterous manipulation in simulation](https://arxiv.org/abs/2612.35975) · 2026-12-21 · Rendering setup (IsaacLab).

Concentrates image resolution around selected regions during simulation training for language-conditioned dexterous control.

**Interpretation limits.** Training throughput and zero-shot physical transfer have different denominators. Camera placement and visual target selection affect deployment.


[Source 1](https://arxiv.org/pdf/2612.35975) · [Source 2](https://arxiv.org/abs/2612.35975) · [Source 3](https://fovi-dex.github.io/)

## Low-Bit Policy Sensitivity

[Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial](https://arxiv.org/abs/2612.35884) · 2026-12-21 · Tables 1 and 2 and robustness checks (LIBERO, LIBERO-Plus).

Isolates quantization effects by changing particular tensors under paired simulation initializations.

**Interpretation limits.** The first timestep projection can dominate a 50-episode panel. The experiments do not measure memory footprint or hardware speed.


[Source 1](https://arxiv.org/html/2612.35884) · [Source 2](https://arxiv.org/abs/2612.35884)

## CPAR

[CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models](https://arxiv.org/abs/2612.35237) · 2026-12-21 · Tables 1 and 2 on LIBERO, LIBERO-Plus, LIBERO-Pro.

Starts prediction from a noisy version of the present state and progressively refines proposed actions with future dynamics.

**Interpretation limits.** Table 2 averages four perturbation categories. This protocol differs from the five-category comparison in other studies.

- **libero / CPAR**: 98.1 Success (%); Primary · Current-state initialization; primary-table-checked; paper date 2026-12-21. Checked Table 1. The paper reports a four-suite average with no large-scale embodied pretraining. [Original results](https://arxiv.org/html/2612.35237)
- **libero-plus / CPAR**: 78.2 Success (%); Primary · Current-state initialization; primary-table-checked; paper date 2026-12-21. Checked Table 1. Seven perturbation categories. [Original results](https://arxiv.org/html/2612.35237)
- **libero-pro / CPAR**: 50.3 Success (%); Primary · Current-state initialization; primary-table-checked; paper date 2026-12-21. Checked Table 2. Object, position, semantic and task perturbations. Position alone is 0.6%. [Original results](https://arxiv.org/html/2612.35237)

[Source 1](https://arxiv.org/html/2612.35237) · [Source 2](https://arxiv.org/abs/2612.35237)

## AsyncRUA

[Keep Moving, Robot](https://arxiv.org/abs/2612.35234) · 2026-12-21 · Tables 1 to 9 cover SPAR scheduling on LIBERO, LIBERO-Plus and LIBERO-PRO.

Overlaps planning with motion by forecasting handoff states and correcting commands as new observations arrive. Motion blending reduces stops between targets.

**Interpretation limits.** Across 2,000 standard episodes, mean time falls from 11.47 to 7.92 seconds and success changes from 1,989 to 1,986 trials. Speedups use all attempts. Joint successes count a different subset.

- **libero / AsyncRUA · Synchronous**: 99.45 Success (%); Primary · SPAR scheduling; primary-table-checked; paper date 2026-12-21. Checked Tables 1 and 6. Synchronous SPAR schedule. 1,989 successes in 2,000 trials. Mean episode time of 11.47 seconds includes failures. Table 6 separates joint successes. [Original results](https://arxiv.org/html/2612.35234)
- **libero / AsyncRUA · Asynchronous**: 99.3 Success (%); Primary · SPAR scheduling; primary-table-checked; paper date 2026-12-21. Checked Tables 1 and 6. Asynchronous SPAR schedule. 1,986 successes in 2,000 trials. Mean episode time of 7.92 seconds includes failures. Table 6 separates joint successes. [Original results](https://arxiv.org/html/2612.35234)
- **libero-plus / AsyncRUA · Synchronous**: 90.15 Success (%); Primary · SPAR scheduling; primary-table-checked; paper date 2026-12-21. Checked Tables 1 and 6. Synchronous SPAR schedule. 9,042 successes in 10,030 trials. Mean episode time of 12.91 seconds includes failures. Table 6 separates joint successes. [Original results](https://arxiv.org/html/2612.35234)
- **libero-plus / AsyncRUA · Asynchronous**: 90.5 Success (%); Primary · SPAR scheduling; primary-table-checked; paper date 2026-12-21. Checked Tables 1 and 6. Asynchronous SPAR schedule. 9,077 successes in 10,030 trials. Mean episode time of 9.51 seconds includes failures. Table 6 separates joint successes. [Original results](https://arxiv.org/html/2612.35234)
- **libero-pro / AsyncRUA · Synchronous**: 77.85 Success (%); Primary · SPAR scheduling; primary-table-checked; paper date 2026-12-21. Checked Tables 1 and 6. Synchronous SPAR schedule. 6,228 successes in 8,000 trials. Mean episode time of 14.86 seconds includes failures. Table 6 separates joint successes. [Original results](https://arxiv.org/html/2612.35234)
- **libero-pro / AsyncRUA · Asynchronous**: 79.4 Success (%); Primary · SPAR scheduling; primary-table-checked; paper date 2026-12-21. Checked Tables 1 and 6. Asynchronous SPAR schedule. 6,352 successes in 8,000 trials. Mean episode time of 11.59 seconds includes failures. Table 6 separates joint successes. [Original results](https://arxiv.org/html/2612.35234)

[Source 1](https://arxiv.org/html/2612.35234) · [Source 2](https://arxiv.org/abs/2612.35234) · [Source 3](https://suhzhang.github.io/AsyncRUA/)

## From Dive to Rise

[From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery](https://arxiv.org/abs/2612.35238) · 2026-12-21 · Tables 1 to 3 and hardware evaluation. MuJoCo Warp is used for simulation.

Detects ball release and predicts the interception point with a filter. A recovery policy learns from a privileged teacher and uses robot sensors after a dive.

**Interpretation limits.** The simulated 400-shot study uses calibrated latency. Sixty recovery trials and live shots on hardware measure different stages.


[Source 1](https://arxiv.org/html/2612.35238) · [Source 2](https://arxiv.org/abs/2612.35238)

## Visual Projection

[When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models](https://arxiv.org/abs/2612.35168) · 2026-12-21 · Tables 1 to 3 and S1 on RoboTwin, LIBERO-10, VLA-Arena.

Measures how strongly visual features contribute to action decisions and whether their updates align with the total attention update. Aggregating the signal over time yields a failure score.

**Interpretation limits.** The analysis covers 4,800 trajectories. Failure detection metrics depend on the model and benchmark pair and do not measure control success.


[Source 1](https://arxiv.org/html/2612.35168) · [Source 2](https://arxiv.org/abs/2612.35168)

## DyFlow

[DyFlow: Learning Motion-aware Representations for Vision-Language-Action Flow Policies](https://arxiv.org/abs/2612.35065) · 2026-12-21 · Tables 1 to 4 on CALVIN, LIBERO, SIMPLER.

Extracts motion features from adjacent observations during pretraining and distills them into learned queries. The policy predicts motion information without observing a future frame at deployment.

**Interpretation limits.** Table 2 reports 50 episodes per task on the four LIBERO suites. Sequence completion on CALVIN and the SIMPLER trials follow separate protocols.

- **libero / DyFlow**: 98 Success (%); Primary · Motion distillation; primary-table-checked; paper date 2026-12-21. Checked Table 2. Official demonstrations with 50 test episodes per task across four suites. The motion teacher sees adjacent observations during training. [Original results](https://arxiv.org/html/2612.35065)

[Source 1](https://arxiv.org/html/2612.35065) · [Source 2](https://arxiv.org/abs/2612.35065)

## Universal Dynamics Alignment

[UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.34636) · 2026-12-21 · Tables I to III.

Learns a direct mapping from world-frame human motion to the commands of a whole-body controller. A motion prior regularizes commands so demonstrations can be reused after controller changes.

**Interpretation limits.** Body and hand tracking errors are evaluated separately. Downstream task success depends on the controller used to convert the demonstrations.


[Source 1](https://arxiv.org/html/2612.34636) · [Source 2](https://arxiv.org/abs/2612.34636)

## MirrorMan

[MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation](https://arxiv.org/abs/2612.34555) · 2026-12-21 · Tables I to III and deployment on MuJoCo.

Optimizes the complete video-to-motion pipeline with a differentiable world model and a motion prior. Pressure supervision helps resolve foot contact during training. Deployment takes monocular video.

**Interpretation limits.** Table I compares two tracking controllers. The reported 30 frames per second and 0.26-second delay measure throughput and lag separately.


[Source 1](https://arxiv.org/html/2612.34555) · [Source 2](https://arxiv.org/abs/2612.34555) · [Source 3](https://yeelou.github.io/MirrorMan-web)

## LoopSync

[LoopSync: Kinematics-Aligned Retrieval and Zero-Leakage KV Attention for Persistent Video World Models](https://arxiv.org/abs/2612.35269) · 2026-12-21 · Tables 1 and 2 and closure ablations · WBench-Long, WorldMemBench

Retrieves prior views using estimated camera motion and restricts attention to prevent future information from entering the rollout.

**Interpretation limits.** The blind closure ablation and the backbone audits use different sequence budgets. Causal and scripted camera paths must be distinguished.


[Source 1](https://arxiv.org/html/2612.35269) · [Source 2](https://arxiv.org/abs/2612.35269)

## Free-RUA

[Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding](https://arxiv.org/abs/2612.32974) · 2026-12-20 · Method and evaluation sections or original results tables

Uses visual grounding and geometry to decide when to inspect a target again, refine a point or execute the current manipulation plan.

**Interpretation limits.** Table I uses only Spatial, Object and Long with a 300-second cap. Table II evaluates Object alone under four perturbations.

- **libero / Free-RUA**: 56.7 Success (%); Primary · Time-limited execution; primary-table-checked; paper date 2026-12-20. Checked Table I. 34 successes in 60 episodes with a 300-second limit. Goal excluded. [Original results](https://arxiv.org/html/2612.32974)
- **libero-pro / Free-RUA · Qwen3.8-27B**: 67 Successes (out of 80); Primary · Object perturbations; primary-table-checked; paper date 2026-12-20. Checked Table II. Four perturbations, ten tasks and two starts per task. Raw count over 80 attempts. [Original results](https://arxiv.org/html/2612.32974)
- **libero-pro / Free-RUA · InternVL3.5-14B**: 64 Successes (out of 80); Primary · Object perturbations; primary-table-checked; paper date 2026-12-20. Checked Table II. Four perturbations, ten tasks and two starts per task. Raw count over 80 attempts. [Original results](https://arxiv.org/html/2612.32974)

[Source 1](https://arxiv.org/html/2612.32974) · [Source 2](https://arxiv.org/abs/2612.32974)

## Think Slow, Act Fast

[Think Slow, Act Fast: Distilling Slow Frontier Agents for Dynamic Manipulation](https://arxiv.org/abs/2612.32909) · 2026-12-20 · Method and evaluation sections or original results tables

Reconstructs a dynamic task in simulation and lets an agent choose how far to advance time between decisions before distilling its demonstrations.

**Interpretation limits.** The physical policy must act in real time. Reconstruction fidelity limits transfer from the slower simulation demonstrations.


[Source 1](https://arxiv.org/html/2612.32909v2) · [Source 2](https://arxiv.org/html/2612.32909) · [Source 3](https://arxiv.org/abs/2612.32909) · [Source 4](https://think-slow-act-fast.github.io/)

## InfiniRUA

[InfiniRUA: Asynchronous Context Compaction for Continuous Robot Use](https://arxiv.org/abs/2612.32891) · 2026-12-20 · Method and evaluation sections or original results tables

Summarizes completed tasks in the background while retaining the active task in working memory. A controller predicts context growth and budgets summary length.

**Interpretation limits.** The first 80 instances are matched. The full ten-hour runs contain different numbers of attempts. The separate bowl test exposes stale instruction recall.

- **libero / InfiniRUA**: 70 Success (%); Primary · Continual session; primary-table-checked; paper date 2026-12-20. Checked Table 1. 56 of 80 matched instances. The full ten-hour session has 74 successes in 106 attempts with unmatched coverage. [Original results](https://arxiv.org/html/2612.32891)

[Source 1](https://arxiv.org/html/2612.32891) · [Source 2](https://arxiv.org/abs/2612.32891)

## WBC-Agent

[WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control](https://arxiv.org/abs/2612.32725) · 2026-12-20 · Method and evaluation sections or original results tables

Develops whole-body skill programs from simulator feedback and tests whether they can be grounded or distilled for humanoid execution.

**Interpretation limits.** The simulation benchmark includes individual and long-horizon skills. Unitree G1 examples illustrate physical deployment under separate conditions.


[Source 1](https://arxiv.org/html/2612.32725) · [Source 2](https://arxiv.org/abs/2612.32725) · [Source 3](https://wbc-agent.github.io/)

## Embodied Studio

[Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation](https://arxiv.org/abs/2612.33569) · 2026-12-20 · Method and evaluation sections or original results tables

Turns task descriptions and scoring rules into executable simulation scenes and uses independent critics to refine the generated physics and scoring code.

**Interpretation limits.** RoboCha-40 evaluates agents on 40 tasks and direct policies on 29. The policy subset excludes R01 and cooperation tasks.


[Source 1](https://arxiv.org/html/2612.33569) · [Source 2](https://arxiv.org/abs/2612.33569) · [Source 3](https://ys-imtech.github.io/projects/EmbodiedStudio/)

## CHEF

[No Single Recipe: Agentic Configuration Selection for Post-Training Vision-Language-Action Policies](https://arxiv.org/abs/2612.33472) · 2026-12-20 · Method and evaluation sections or original results tables

An agent proposes post-training configurations. A selection rule compares new-task success and changes in flow-matching loss on stored demonstrations.

**Interpretation limits.** The preregistered study uses sequential adaptation on LIBERO. A single recipe transferred poorly to three new tasks.


[Source 1](https://arxiv.org/html/2612.33472) · [Source 2](https://arxiv.org/abs/2612.33472)

## Demo2Eval

[Demo2Eval: From a Single Demonstration to Faithful Real-World Robot Policy Evaluation](https://arxiv.org/abs/2612.33436) · 2026-12-20 · Method and evaluation sections or original results tables

Reconstructs a scene from one demonstration and simulates sensing delay and ongoing physical changes while a policy computes actions.

**Interpretation limits.** The timing comparison uses 15 RoboDojo tasks per model. The 27-task factorial study measures a different combination of execution settings.


[Source 1](https://arxiv.org/html/2612.33436) · [Source 2](https://arxiv.org/abs/2612.33436)

## Democritus

[Democritus: Hierarchical Semantic Post-Training for World-Action Models](https://arxiv.org/abs/2612.33364) · 2026-12-20 · Method and evaluation sections or original results tables

Reuses demonstrations to teach a pretrained world-action model atomic language grounding and then compositional instructions and semantic stopping.

**Interpretation limits.** RoboTwin full training includes 500 randomized demonstrations per task. Clean-only training uses none. RMBench uses ten tasks.

- **libero / Democritus**: 99.6 Success (%); Primary · Semantic post-training; primary-table-checked; paper date 2026-12-20. Checked Tables 1 and 3. 40 tasks with 50 trials each. Same demonstrations as OpenWAM. [Original results](https://arxiv.org/html/2612.33364)
- **robotwin / Democritus**: 97.8 Success (%); Primary · Semantic post-training; primary-table-checked; paper date 2026-12-20. Checked Tables 1 and 3. 50 Clean demonstrations per task. Adds 500 randomized demonstrations per task and tests both conditions. [Original results](https://arxiv.org/html/2612.33364)
- **robotwin / Democritus**: 93.5 Success (%); Primary · Semantic post-training; primary-table-checked; paper date 2026-12-20. Checked Tables 1 and 3. 50 Clean demonstrations per task. No randomized training examples. One hundred trials per task per condition. [Original results](https://arxiv.org/html/2612.33364)
- **robotwin / Democritus**: 71 Success (%); Primary · Semantic post-training; primary-table-checked; paper date 2026-12-20. Checked Tables 1 and 3. 50 Clean demonstrations per task. No randomized training examples. One hundred trials per task per condition. [Original results](https://arxiv.org/html/2612.33364)
- **rmbench / Democritus**: 91 Success (%); Primary · Semantic post-training; primary-table-checked; paper date 2026-12-20. Checked Tables 1 and 3. Fifty Clean demonstrations and twenty trials per task. [Original results](https://arxiv.org/html/2612.33364)

[Source 1](https://arxiv.org/html/2612.33364) · [Source 2](https://arxiv.org/abs/2612.33364)

## WeavePace

[WeavePace: Multiscale Wavelet Flow for Adaptive Action Pacing in Vision-Language-Action Models](https://arxiv.org/abs/2612.33332) · 2026-12-20 · Method and evaluation sections or original results tables

Uses multiscale wavelet representations to vary the timing of policy actions and reduce steps spent following human demonstration pacing.

**Interpretation limits.** Table II reports both success and mean steps. Faster execution under one pacing setting does not establish hardware latency.

- **libero / WeavePace**: 97.7 Success (%); Primary · Pacing coefficient 1; primary-table-checked; paper date 2026-12-20. Checked Table II. Adaptive pacing with coefficient 1. [Original results](https://arxiv.org/html/2612.33332)
- **libero / WeavePace**: 98.2 Success (%); Primary · Pacing coefficient 2.5; primary-table-checked; paper date 2026-12-20. Checked Table II. Adaptive pacing with coefficient 2.5. [Original results](https://arxiv.org/html/2612.33332)

[Source 1](https://arxiv.org/html/2612.33332) · [Source 2](https://arxiv.org/abs/2612.33332) · [Source 3](https://liwq229.github.io/WeavePace/)

## NoteVLA

[NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks](https://arxiv.org/abs/2612.33253) · 2026-12-20 · Method and evaluation sections or original results tables

Marks relevant objects on the current image and updates structured language notes at three levels to retain task history.

**Interpretation limits.** RoboMemArena separates complete tasks from successful subtasks. The Dobot experiment covers three memory-dependent tasks.

- **libero-mem / NoteVLA**: 93 Success (%); Primary · Structured notes; primary-table-checked; paper date 2026-12-20. Checked Table II. Mean success across the ten memory tasks using structured language memory. [Original results](https://arxiv.org/html/2612.33253)

[Source 1](https://arxiv.org/html/2612.33253) · [Source 2](https://arxiv.org/abs/2612.33253) · [Source 3](https://notevla-proj.github.io/)

## Movens-Live

[Movens-Live: Humanoid Full-Duplex Interaction with Concurrent Speech and Whole-Body Motion](https://arxiv.org/abs/2612.33213) · 2026-12-20 · Method and evaluation sections or original results tables

Generates speech and whole-body motion concurrently while handling interruptions and switching interaction state.

**Interpretation limits.** Movens-Duplex scores interaction decisions and motion quality separately. Interruption handling alone cannot establish physical task success.


[Source 1](https://arxiv.org/html/2612.33213) · [Source 2](https://arxiv.org/abs/2612.33213) · [Source 3](https://movens-live.github.io/)

## EvoDex

[EvoDex: Unlocking Complex Dexterous Manipulation with Self-Evolving Agents](https://arxiv.org/abs/2612.32395) · 2026-12-19 · Method and evaluation sections or original results tables

Uses physical predictions to screen candidate actions and revises dexterous manipulation strategies from diagnosed execution failures.

**Interpretation limits.** Object randomization, bimanual hand transfer and task transfer have different evaluation sets.


[Source 1](https://arxiv.org/html/2612.32395) · [Source 2](https://arxiv.org/abs/2612.32395) · [Source 3](https://matrix0721.github.io/Evodex_page/)

## CodeMotion

[CodeMotion: Agentic, Teleop-Free Humanoid Loco-Manipulation Data Generation with Human Motion Priors](https://arxiv.org/abs/2612.32134) · 2026-12-19 · Method and evaluation sections or original results tables

Generates training motions for humanoid locomotion and manipulation with programs in simulation, reducing the need for teleoperated demonstrations.

**Interpretation limits.** The authors compare downstream policies at matched episode counts. Program completion is a separate measurement.


[Source 1](https://arxiv.org/html/2612.32134) · [Source 2](https://arxiv.org/abs/2612.32134)

## EDT-Bench

[Embodied Drone Tracking in the Wild: Benchmark and Baseline](https://arxiv.org/abs/2612.31889) · 2026-12-19 · Method and evaluation sections or original results tables

Tracks a moving target from a drone using several prompt types. A reference tracker predicts waypoints using spatial features and compressed memory.

**Interpretation limits.** The benchmark contains 10,016 trajectories. Results depend on prompt type and scene. Daytime transfer to another dataset has separate conditions.


[Source 1](https://arxiv.org/html/2612.31889) · [Source 2](https://arxiv.org/abs/2612.31889)

## MXI-RoboICL

[MXI-RoboICL: Geometry-Aware Embodied In-Context Learning](https://arxiv.org/abs/2612.31854) · 2026-12-19 · Method and evaluation sections or original results tables

Aligns a visual demonstration with the current camera and gripper geometry and allocates context to demonstrated transitions and current interactions.

**Interpretation limits.** The four-category evaluation includes 597 scored layouts. Adding eight zero-shot Open tasks changes the mean. The input protocol differs from other published systems.

- **robodojo / MXI-RoboICL**: 75.93 Task progress score; Primary · Visual demonstration; primary-table-checked; paper date 2026-12-19. Checked Table 1. One visual demonstration on the main tasks. 34 tasks with 597 scored layouts. Open excluded. [Original results](https://arxiv.org/html/2612.31854)
- **robodojo / MXI-RoboICL**: 75.37 Task progress score; Primary · Visual demonstration; primary-table-checked; paper date 2026-12-19. Checked Table 2. One visual demonstration on the main tasks. Adds eight zero-shot Open tasks. [Original results](https://arxiv.org/html/2612.31854)

[Source 1](https://arxiv.org/html/2612.31854) · [Source 2](https://arxiv.org/abs/2612.31854)

## Action Panel

[Act by Drawing: Robot Actions as Pixels for World Action Models](https://arxiv.org/abs/2612.32223) · 2026-12-19 · Method and evaluation sections or original results tables

Encodes control targets as a visual panel so a video generator can predict robot actions alongside visual content.

**Interpretation limits.** Table 1 uses a 1,003-task shard with standard instructions. The score cannot substitute for a complete LIBERO-Plus evaluation.

- **libero-plus / Action Panel**: 88.1 Success (%); Primary · Panel only; primary-table-checked; paper date 2026-12-19. Checked Table 1. Standard task instructions. This shard is a subset of the full benchmark. [Original results](https://arxiv.org/html/2612.32223)

[Source 1](https://arxiv.org/html/2612.32223) · [Source 2](https://arxiv.org/abs/2612.32223)

## AcrossWAM2.0

[AcrossWAM2.0: A Compact Adapter-Based Predictive Interface for Robot Policies](https://arxiv.org/abs/2612.31402) · 2026-12-19 · Method and evaluation sections or original results tables

Tests direct and residual predictive adapters against a parameter-matched action head on paired robot policy executions.

**Interpretation limits.** The study covers LIBERO-10 with three training seeds. Cross-family and matched runtime benefits remain unverified.

- **libero / AcrossWAM2.0**: 85.7 Success (%); Primary · Residual prediction; primary-table-checked; paper date 2026-12-19. Checked Table 1. Three training seeds with 100 matched LIBERO-10 episodes per seed. [Original results](https://arxiv.org/html/2612.31402)

[Source 1](https://arxiv.org/html/2612.31402) · [Source 2](https://arxiv.org/abs/2612.31402)

## Instruction Following or Behavior Selection

[Instruction Following or Behavior Selection? An Empirical Study of $π_{0.5}$ on LIBERO](https://arxiv.org/abs/2612.32277) · 2026-12-19 · Tables 3 to 5 on LIBERO.

Perturbs language and visual scenes separately to test what drives behavior in a fine-tuned manipulation policy.

**Interpretation limits.** The 24 experiments cover 10,059 simulated episodes of a specific π0.5 policy. An observed response to a new scene does not establish language comprehension.


[Source 1](https://arxiv.org/html/2612.32277) · [Source 2](https://arxiv.org/abs/2612.32277) · [Source 3](https://bu-depend-lab.github.io/pi05-capability-map/)

## Solver dependency audit

[Hidden Solver Dependencies in LLM-Generated Manipulation Controllers](https://arxiv.org/abs/2612.32182) · 2026-12-19 · Tables I and II and held-out drawer layouts · MuJoCo

Replays generated manipulation programs after an inverse kinematics solver change to isolate control-flow differences.

**Interpretation limits.** A newly feasible candidate can skip a successful fallback. Regressions depend on layout as well as the program.


[Source 1](https://arxiv.org/html/2612.32182) · [Source 2](https://arxiv.org/abs/2612.32182)

## Agentic Reset Synthesis

[Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis](https://arxiv.org/abs/2612.31359) · 2026-12-18 · Method and evaluation sections or original results tables

An agent constructs and checks reset conditions for training whole-body humanoid skills with reinforcement learning without reference motions.

**Interpretation limits.** The simulation study examines learning dynamics. A physical humanoid tests transfer under the selected reset distribution.


[Source 1](https://arxiv.org/html/2612.31359) · [Source 2](https://arxiv.org/abs/2612.31359)

## AuroRUA

[AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning](https://arxiv.org/abs/2612.31345) · 2026-12-18 · Method and evaluation sections or original results tables

Restarts exploration at the decision that caused a failure and trains a multimodal robot agent on trajectories that recover using reflection.

**Interpretation limits.** The 27B model uses no experience from the LIBERO-PRO evaluation tasks in Table I. Tool ablations and real-robot trials have different scopes.

- **libero-pro / AuroRUA-27B**: 80.9 Success (%); Primary · No evaluation task experience; primary-table-checked; paper date 2026-12-18. Checked Table I. Task average 78.8%, position average 83.0%. No experience from the evaluation tasks. [Original results](https://arxiv.org/html/2612.31345)

[Source 1](https://arxiv.org/html/2612.31345) · [Source 2](https://arxiv.org/abs/2612.31345) · [Source 3](https://auro-rua.github.io/)

## Continual Robot-Use Agents

[From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2612.31068) · 2026-12-18 · Method and evaluation sections or original results tables

Shares a spatial representation, coordinates ongoing operations and stores execution evidence across successive mobile manipulation requests while keeping the model and executor fixed.

**Interpretation limits.** Three scenes contain eight requests each. Navigation transfer is a separate experiment. Response count, travel and tokens measure distinct costs.


[Source 1](https://arxiv.org/html/2612.31068) · [Source 2](https://arxiv.org/abs/2612.31068)

## ExecWorld

[ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback](https://arxiv.org/abs/2612.31059) · 2026-12-18 · Method and evaluation sections or original results tables

Executes demonstrated actions and additional probes to find discrepancies in reconstructed worlds and revise the scene and its controller.

**Interpretation limits.** The Video2World score combines several properties of the simulation. A reconstructed scene alone cannot establish physical robot success.


[Source 1](https://arxiv.org/html/2612.31059) · [Source 2](https://arxiv.org/abs/2612.31059) · [Source 3](https://execworld.github.io/)

## ManiCycle

[ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing](https://arxiv.org/abs/2612.30834) · 2026-12-18 · Method and evaluation sections or original results tables

Edits policy weights and evaluates the updated controller in closed-loop trials, using the observed outcomes to guide further changes.

**Interpretation limits.** Held-out starts cover 17 tasks. Physical handover, placement and insertion have distinct demonstration budgets.

- **libero / ManiCycle R3**: 84.68 Success (%); Primary · Policy editing; primary-table-checked; paper date 2026-12-18. Checked Table II. Held-out starts across 17 selected LIBERO-90 and Spatial tasks. [Original results](https://arxiv.org/html/2612.30834)

[Source 1](https://arxiv.org/html/2612.30834) · [Source 2](https://arxiv.org/abs/2612.30834) · [Source 3](https://manicycle.github.io/)

## Flow-GRO

[Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models](https://arxiv.org/abs/2612.30686) · 2026-12-18 · Method and evaluation sections or original results tables

Jointly learns a conditional starting distribution and the flow to actions with a group-relative optimization objective.

**Interpretation limits.** The four-suite LIBERO result uses the 0.5B model. Long-horizon and real multi-task deployment require separate interpretation.

- **libero / Flow-GRO**: 99.2 Success (%); Primary · 0.5B; primary-table-checked; paper date 2026-12-18. Checked Table 3. Conditioned-source flow head with the 0.5B model. [Original results](https://arxiv.org/html/2612.30686)

[Source 1](https://arxiv.org/html/2612.30686) · [Source 2](https://arxiv.org/abs/2612.30686)

## Progressive Sparse Forcing

[Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs](https://arxiv.org/abs/2612.30683) · 2026-12-18 · Method and evaluation sections or original results tables

Selects when to condition world predictions on actions during denoising to reduce the computation required for visual grounding.

**Interpretation limits.** The FastWAM manipulation comparison averages three training runs on LIBERO. Driving uses a different evaluation protocol.

- **libero / FastWAM + PSF**: 97.3 Success (%); Primary · Sparse conditioning; primary-table-checked; paper date 2026-12-18. Checked Table 1. Mean over three training runs. [Original results](https://arxiv.org/html/2612.30683)

[Source 1](https://arxiv.org/html/2612.30683) · [Source 2](https://arxiv.org/abs/2612.30683)

## REPEAT

[REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials](https://arxiv.org/abs/2612.30665) · 2026-12-18 · Method and evaluation sections or original results tables

Uses physical fixtures with automated resets and programmatic success detection to standardize initial conditions across repeated manipulation trials.

**Interpretation limits.** Five task designs cover rigid and deformable objects. The authors report different rollout counts and leave USB plugging unscored in Table II.


[Source 1](https://arxiv.org/html/2612.30665) · [Source 2](https://arxiv.org/abs/2612.30665)

## AeroDive

[AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.30655) · 2026-12-18 · Method and evaluation sections or original results tables

Combines five synchronized views and motion feedback to plan short flights and select a depth-guided descent before deciding whether the target was reached.

**Interpretation limits.** The unseen-object result covers 19 tasks on one map. The authors report planned oracle success separately from actual stopping.


[Source 1](https://arxiv.org/html/2612.30655) · [Source 2](https://arxiv.org/abs/2612.30655)

## Solis

[Solis: Streaming Unified World Models for Robotic Interaction](https://arxiv.org/abs/2612.30630) · 2026-12-18 · Method and evaluation sections or original results tables

Learns causal streaming video and action generation with independent noise levels for each chunk. Repeated updates refine predictions as observations arrive.

**Interpretation limits.** LIBERO compares one and ten passes per update. RoboTwin reports separate splits. Value estimation and future prediction have different endpoints.

- **libero / Solis**: 98.4 Success (%); Primary · Streaming · passes per update = 10; primary-table-checked; paper date 2026-12-18. Checked Table 1. Streaming policy evaluated with 10 forward passes per update. [Original results](https://arxiv.org/html/2612.30630)
- **libero / Solis**: 98.3 Success (%); Primary · Streaming · passes per update = 1; primary-table-checked; paper date 2026-12-18. Checked Table 1. Streaming policy evaluated with 1 forward pass per update. [Original results](https://arxiv.org/html/2612.30630)
- **robotwin / Solis**: 88.94 Success (%); Primary · Streaming at 9.1 Hz; primary-table-checked; paper date 2026-12-18. Checked Table 2. 50 tasks and 100 episodes per task per condition. The authors report each split separately. [Original results](https://arxiv.org/html/2612.30630)
- **robotwin / Solis**: 87.6 Success (%); Primary · Streaming at 9.1 Hz; primary-table-checked; paper date 2026-12-18. Checked Table 2. 50 tasks and 100 episodes per task per condition. The authors report each split separately. [Original results](https://arxiv.org/html/2612.30630)

[Source 1](https://arxiv.org/html/2612.30630) · [Source 2](https://arxiv.org/abs/2612.30630) · [Source 3](https://solis-robotics.github.io/)

## TacMimic

[TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control](https://arxiv.org/abs/2612.30622) · 2026-12-18 · Method and evaluation sections or original results tables

Uses a regional tactile encoder to teach contact patterns across fingers and palm and transfers the skill to a controller without tactile inputs.

**Interpretation limits.** The MuJoCo study and a run of 23 consecutive Wuji Hand 2 rotations test a particular dexterous skill. The count measures consecutive rotations.


[Source 1](https://arxiv.org/html/2612.30622) · [Source 2](https://arxiv.org/abs/2612.30622)

## NaviWAM

[NaviWAM: Coupled World-Action Prediction for Embodied Navigation](https://arxiv.org/abs/2612.30565) · 2026-12-18 · Method and evaluation sections or original results tables

Couples world prediction with navigation and supplements trajectory supervision with video and instruction pairs.

**Interpretation limits.** Habitat evaluations distinguish fine and coarse navigation and examine transfer without target-scene trajectory labels.


[Source 1](https://arxiv.org/html/2612.30565) · [Source 2](https://arxiv.org/abs/2612.30565)

## Robot Design-and-Use Agent

[Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators](https://arxiv.org/abs/2612.30328) · 2026-12-18 · Method and evaluation sections or original results tables

Jointly selects robot modules and writes control policies for each task under feasibility constraints.

**Interpretation limits.** The benchmark tracks physical feasibility, effort and module cost alongside success. A fixed robot changes the design space.


[Source 1](https://arxiv.org/html/2612.30328) · [Source 2](https://arxiv.org/abs/2612.30328) · [Source 3](https://rdu-agent.github.io)

## The Evaluator Within

[The Evaluator Within: Uncovering Emergent Self-Evaluation in Embodied Models](https://arxiv.org/abs/2612.30320) · 2026-12-18 · Method and evaluation sections or original results tables

Examines whether action confidence and consistency can identify unreliable execution by varying token selection, alignment, normalization and temporal aggregation.

**Interpretation limits.** Reliability scores depend on the aggregation protocol and the mix of failed and successful trajectories. These are diagnostic tests.


[Source 1](https://arxiv.org/html/2612.30320) · [Source 2](https://arxiv.org/abs/2612.30320)

## CrossMemVLA

[CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models](https://arxiv.org/abs/2612.30283) · 2026-12-18 · Method and evaluation sections or original results tables

Pairs visual features from selected anchor frames with semantic descriptions of events so the policy can recover earlier task state.

**Interpretation limits.** Nine RMBench tasks, RoboTwin-MeM and physical bimanual trials test memory with different platforms. The hardware comparison uses a shared setup.


[Source 1](https://arxiv.org/html/2612.30283) · [Source 2](https://arxiv.org/abs/2612.30283)

## Near-Miss Evaluation

[Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation](https://arxiv.org/abs/2612.30279) · 2026-12-18 · Method and evaluation sections or original results tables

Constructs failures just outside the success boundary and compares how well video reward judges detect these errors and more obvious failures.

**Interpretation limits.** Thirteen judges are evaluated across four suites. The blinded human study uses the frames the judges saw.


[Source 1](https://arxiv.org/html/2612.30279) · [Source 2](https://arxiv.org/abs/2612.30279)

## CHARM

[CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies](https://arxiv.org/abs/2612.30271) · 2026-12-18 · Method and evaluation sections or original results tables

Pairs tasks that require similar manipulation skills but differ in their safety consequences to measure how capability and safety vary together.

**Interpretation limits.** The evaluation covers 50 curated scenarios and 17 policies. The results depend on the simulated hazard criteria.


[Source 1](https://arxiv.org/html/2612.30271) · [Source 2](https://arxiv.org/abs/2612.30271)

## Etak

[Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness](https://arxiv.org/abs/2612.30218) · 2026-12-18 · Method and evaluation sections or original results tables

Associates route fragments with semantic regions and corrects those associations as the robot follows new requests. Local navigation and task supervision run at different levels.

**Interpretation limits.** Instance search on MMI-Nav requires identifying the requested target. Category navigation and question answering have different goals.


[Source 1](https://arxiv.org/html/2612.30218v2) · [Source 2](https://arxiv.org/html/2612.30218) · [Source 3](https://arxiv.org/abs/2612.30218)

## WorldWalker

[WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents](https://arxiv.org/abs/2612.30215) · 2026-12-18 · Method and evaluation sections or original results tables

Adds navigation tools to a general agent and trains it with navigation trajectories, distillation and closed-loop reinforcement learning.

**Interpretation limits.** The 35B and 122B results correspond to different training paths. The four benchmarks span instruction following and goal search.


[Source 1](https://arxiv.org/html/2612.30215) · [Source 2](https://arxiv.org/abs/2612.30215)

## AstraBrain-Agent

[AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles](https://arxiv.org/abs/2612.30173) · 2026-12-18 · Method and evaluation sections or original results tables

Keeps spoken interaction and stop handling responsive while a slower asynchronous planner maintains an ongoing role. An arbiter controls which outputs reach the robot.

**Interpretation limits.** The environment continues to change during deliberation. The study separates timing failures from proactive interaction decisions.


[Source 1](https://arxiv.org/html/2612.30173) · [Source 2](https://arxiv.org/abs/2612.30173)

## RelVerify

[RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications](https://arxiv.org/abs/2612.30140) · 2026-12-18 · Method and evaluation sections or original results tables

Infers expected changes in object relations and monitors whether the observed state transitions remain consistent with task progress.

**Interpretation limits.** Failure recall and false-positive rate evaluate the monitor. Physical trials and simulated long tasks have distinct conditions.


[Source 1](https://arxiv.org/html/2612.30140) · [Source 2](https://arxiv.org/abs/2612.30140)

## DexSkydive

[DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model](https://arxiv.org/abs/2612.30130) · 2026-12-18 · Method and evaluation sections or original results tables

Maps interface commands to continuous joint trajectories that a contact simulator advances and previews for in-hand manipulation.

**Interpretation limits.** The browser loop frequency and the time between agent commands describe different parts of the system.


[Source 1](https://arxiv.org/html/2612.30130) · [Source 2](https://arxiv.org/abs/2612.30130) · [Source 3](https://gulucaptain.github.io/DexSkydive/)

## AgentRel3D

[Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning](https://arxiv.org/abs/2612.30012) · 2026-12-18 · Method and evaluation sections or original results tables

Conditions spatial judgments on numerical agent pose and physical properties to test which actions are geometrically feasible from a specified viewpoint.

**Interpretation limits.** Eleven situated reasoning tasks measure perception, distance and action feasibility. Transfer to robot scenes is a separate test.


[Source 1](https://arxiv.org/html/2612.30012) · [Source 2](https://arxiv.org/abs/2612.30012)

## InterHarness

[InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.29980) · 2026-12-18 · Method and evaluation sections or original results tables

Combines planned motion references, simulated hand grasps and a whole-body tracker. A visual critic converts rollout errors into reusable execution checks.

**Interpretation limits.** The authors measure contact artifacts and motion quality on generated trajectories. These checks apply to the modeled embodiment.


[Source 1](https://arxiv.org/html/2612.29980) · [Source 2](https://arxiv.org/abs/2612.29980)

## EventVLA (Action Events)

[EventVLA: Where Actions Meet the World](https://arxiv.org/abs/2612.29910) · 2026-12-18 · Method and evaluation sections or original results tables

Supervises world-frame tool positions at the ends of interactions and masks action tails after contact settles.

**Interpretation limits.** The 60,000-step checkpoint uses a nine-category macro average over 1,350 RoboDojo trials. This differs from the public board protocol.

- **robodojo / EventVLA (Action Events)**: 31.73 Task progress score; Primary · Bimanual auxiliary supervision; primary-table-checked; paper date 2026-12-18. Full success rate: 23.47%. Checked Table I. Macro average over nine categories at 60,000 steps with 1,350 rollouts. Separate from official board scoring. [Original results](https://arxiv.org/html/2612.29910)

[Source 1](https://arxiv.org/html/2612.29910) · [Source 2](https://arxiv.org/abs/2612.29910) · [Source 3](https://augwrite.github.io/EventVLA/)

## GeoFirst

[GeoFirst: Learning World-Consistent Geometry for Robust Robot Manipulation](https://arxiv.org/abs/2612.29886) · 2026-12-18 · Method and evaluation sections or original results tables

Trains GC-WAM with per-view normalized depth targets and cross-view contrastive alignment. At deployment it requires no future depth input.

**Interpretation limits.** RoboTwin uses clean training only. Randomized success remains far lower, even with pretraining. LIBERO and Plus have separate protocols.

- **libero / GC-WAM**: 98.5 Success (%); Primary · No embodied pretraining; primary-table-checked; paper date 2026-12-18. Checked Table 1. No embodied pretraining. Depth supervision is applied during training. [Original results](https://arxiv.org/html/2612.29886)
- **libero-plus / GC-WAM**: 79.7 Success (%); Primary · No embodied pretraining; primary-table-checked; paper date 2026-12-18. Checked Table 1. No embodied pretraining. Separate shifted evaluation. [Original results](https://arxiv.org/html/2612.29886)
- **robotwin / GC-WAM**: 45.1 Success (%); Primary · No embodied pretraining; primary-table-checked; paper date 2026-12-18. Checked Table 2. No embodied pretraining. Clean demonstrations only during task training. [Original results](https://arxiv.org/html/2612.29886)
- **libero / GC-WAM**: 98.4 Success (%); Primary · Embodied pretraining; primary-table-checked; paper date 2026-12-18. Checked Table 1. Embodied pretraining. Depth supervision is applied during training. [Original results](https://arxiv.org/html/2612.29886)
- **libero-plus / GC-WAM**: 82.3 Success (%); Primary · Embodied pretraining; primary-table-checked; paper date 2026-12-18. Checked Table 1. Embodied pretraining. Separate shifted evaluation. [Original results](https://arxiv.org/html/2612.29886)
- **robotwin / GC-WAM**: 58 Success (%); Primary · Embodied pretraining; primary-table-checked; paper date 2026-12-18. Checked Table 2. Embodied pretraining. Clean demonstrations only during task training. [Original results](https://arxiv.org/html/2612.29886)

[Source 1](https://arxiv.org/html/2612.29886) · [Source 2](https://arxiv.org/abs/2612.29886)

## DexPrism

[DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs](https://arxiv.org/abs/2612.29869) · 2026-12-18 · Method and evaluation sections or original results tables

Distills action flows from a branch that sees recorded future visual latents into a policy that can operate without those privileged targets.

**Interpretation limits.** DexJoCoX and VTLA-Bench use distinct hand models and task definitions. Placement accuracy in simulation does not establish physical reliability.


[Source 1](https://arxiv.org/html/2612.29869) · [Source 2](https://arxiv.org/abs/2612.29869)

## Drift-WAM

[Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models](https://arxiv.org/abs/2612.29867) · 2026-12-18 · Method and evaluation sections or original results tables

Aligns one-step visual features with future video targets while training a separate action objective.

**Interpretation limits.** RoboTwin and LIBERO test manipulation without embodied pretraining. The reported 45.5 ms is per action chunk. Hardware evaluation spans four tasks.

- **robotwin / Drift-WAM**: 92.6 Success (%); Primary · One step; primary-table-checked; paper date 2026-12-18. Checked Table 1. No embodied pretraining. Reported latency is 45.5 ms per action chunk. [Original results](https://arxiv.org/html/2612.29867)
- **libero / Drift-WAM**: 98.9 Success (%); Primary · One step; primary-table-checked; paper date 2026-12-18. Checked Table 2. No embodied pretraining, one-step prediction. [Original results](https://arxiv.org/html/2612.29867)
- **libero-plus / Drift-WAM**: 73.2 Success (%); Primary · One step; primary-table-checked; paper date 2026-12-18. Checked Table 2. Shifted evaluation with no embodied pretraining. [Original results](https://arxiv.org/html/2612.29867)

[Source 1](https://arxiv.org/html/2612.29867) · [Source 2](https://arxiv.org/abs/2612.29867) · [Source 3](https://63days.github.io/drift-wam)

## LOGIC

[Code as Policies via Geometry-Conditioned Evolution](https://arxiv.org/abs/2612.30258) · 2026-12-18 · Tables 1 to 3 on RLBench.

Searches over executable policies that use interaction points and directions to compute target poses and gripper commands. Execution feedback guides program revision.

**Interpretation limits.** Table 1 evaluates 18 tasks. Table 2 tests 20 tasks with geometry estimated from color and depth images. The sensor inputs differ from simulator geometry.


[Source 1](https://arxiv.org/html/2612.30258) · [Source 2](https://arxiv.org/abs/2612.30258)

## WAMology

[WAMology: What Matters in World Action Modeling](https://arxiv.org/abs/2612.29375) · 2026-12-17 · Method and evaluation sections or original results tables

Separates the effects of video pretraining, joint video loss and conditioning actions on future predictions through controlled architecture comparisons.

**Interpretation limits.** Removing the video objective affects real transfer from DROID much more than in-domain LIBERO performance. The effect of pretraining also depends on data volume.


[Source 1](https://arxiv.org/html/2612.29375) · [Source 2](https://arxiv.org/abs/2612.29375)

## HERON-WorldRUA-Preview

[HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks](https://arxiv.org/abs/2612.29099) · 2026-12-17 · Method and evaluation sections or original results tables

Maintains explicit scene and grasp state so an agent can preview motions and check contacts before execution.

**Interpretation limits.** The authors evaluate five RoboDojo dimensions including Open with and without hints. The official four-category Agent submission has different scores. The paper also tests transfer to 126 RoboVoLo tasks.

- **robodojo / HERON-WorldRUA**: 85.87 Task progress score; sim · Agent; official-snapshot; board update 2026-12-15. Full success rate: 82.81%. Family reference only; not the exact checkpoint described in this paper. The paper evaluates five dimensions with and without hints. The board excludes Open. The paper does not identify the exact four-category submission. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / WorldRUA · with hints**: 79.56 Task progress score; Primary · Agent · preview · with hints; primary-table-checked; paper date 2026-12-17. Full success rate: 74.44%. Checked Table 1. The authors report 2,100 episodes and seeds 0, 1 and 2. Uses calibrated RGB views and proprioception without depth. Open changes the denominator relative to the Agent board. [Original results](https://arxiv.org/html/2612.29099)
- **robodojo / WorldRUA · without hints**: 77.34 Task progress score; Primary · Agent · preview · without hints; primary-table-checked; paper date 2026-12-17. Full success rate: 71.74%. Checked Table 1. The authors report 2,100 episodes and seeds 0, 1 and 2. Uses calibrated RGB views and proprioception without depth. Open changes the denominator relative to the Agent board. [Original results](https://arxiv.org/html/2612.29099)

[Source 1](https://arxiv.org/html/2612.29099) · [Source 2](https://arxiv.org/abs/2612.29099)

## URA

[URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.29055) · 2026-12-17 · Method and evaluation sections or original results tables

Fits a dynamics model to short real rollouts and differentiates through imagined motions to adapt humanoid trackers.

**Interpretation limits.** The study measures tracking error on held-out motions using healthy and aged Unitree G1 hardware. Results depend on the tracker and robot condition.


[Source 1](https://arxiv.org/html/2612.29055v2) · [Source 2](https://arxiv.org/html/2612.29055) · [Source 3](https://arxiv.org/abs/2612.29055) · [Source 4](https://ura-humanoid.github.io/)

## ForceLab

[ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation](https://arxiv.org/abs/2612.28978) · 2026-12-17 · Method and evaluation sections or original results tables

Compares ways of encoding and fusing force history under matched demonstrations and contact-rich control conditions.

**Interpretation limits.** The fusion comparison uses four tasks. The history study evaluates eight tasks. Diffusion policies train from scratch while GR00T N1.7 starts from pretrained weights.


[Source 1](https://arxiv.org/html/2612.28978) · [Source 2](https://arxiv.org/abs/2612.28978)

## SOFT-VLA

[SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation](https://arxiv.org/abs/2612.28667) · 2026-12-17 · Method and evaluation sections or original results tables

Controls a soft arm from images, task instructions and previous pressure commands without direct proprioceptive feedback.

**Interpretation limits.** Trajectory tracking error and pick-and-place completion come from two simulated tasks on a two-module arm. The evaluation does not establish hardware transfer.


[Source 1](https://arxiv.org/html/2612.28667) · [Source 2](https://arxiv.org/abs/2612.28667)

## Graph2Act-VLA

[Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals](https://arxiv.org/abs/2612.28606) · 2026-12-17 · Method and evaluation sections or original results tables

Predicts a graph of target object positions and pairwise spatial relations to guide coarse waypoints and fine actions.

**Interpretation limits.** The reported simulation average mixes tasks evaluated with 50 trials on RLBench and 100 on VLABench. Stage completion is measured separately.


[Source 1](https://arxiv.org/html/2612.28606v2) · [Source 2](https://arxiv.org/html/2612.28606) · [Source 3](https://arxiv.org/abs/2612.28606)

## GAF-WAM

[GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models](https://arxiv.org/abs/2612.28387) · 2026-12-17 · Method and evaluation sections or original results tables

Conditions an action expert directly on current geometry from a frozen encoder and predicted geometry from a video feature adapter.

**Interpretation limits.** The action expert reads current and predicted geometry at inference. RoboTwin training uses clean and randomized demonstrations. The ablation uses approximately 20% of the data.

- **libero / GAF-WAM**: 99.15 Success (%); Primary · GAF-WAM · standard; primary-table-checked; paper date 2026-12-17. Checked Table 1. Matched training data and video initialization. Current and predicted geometry directly condition the action expert. [Original results](https://arxiv.org/html/2612.28387)
- **robotwin / GAF-WAM**: 92.37 Success (%); Primary · Clean and randomized demonstrations; primary-table-checked; paper date 2026-12-17. Checked Table 1. All 50 tasks. Both clean and randomized demonstrations from Fast-WAM are included during training. [Original results](https://arxiv.org/html/2612.28387)

[Source 1](https://arxiv.org/html/2612.28387) · [Source 2](https://arxiv.org/abs/2612.28387) · [Source 3](https://chaiying1.github.io/projects/GAF-WAM/)

## GrimoDex

[GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344) · 2026-12-17 · Method and evaluation sections or original results tables

Combines object-centric grasp knowledge with reusable gestures and compiles dexterous policies into standalone programs.

**Interpretation limits.** The Bench2Dex evaluation includes touch and cross-task transfer. The reported success rate, stage completion and efficiency measure different outcomes.

- **bench2dex / GrimoDex**: 80.3 Success (%); Primary · Agent · tactile transfer; primary-table-checked; paper date 2026-12-17. Checked Table 1. Tactile input and task transfer enabled, 50 episodes per category. The composite score is 86.4 and measures additional outcomes. [Original results](https://arxiv.org/html/2612.28344)

[Source 1](https://arxiv.org/html/2612.28344) · [Source 2](https://arxiv.org/abs/2612.28344) · [Source 3](https://oscarhuangwind.github.io/GrimoDex/)

## GoWAM

[GoWAM: World Action Models with Subgoal Imagination](https://arxiv.org/abs/2612.28160) · 2026-12-17 · Method and evaluation sections or original results tables

Supervises local dynamics and subgoal imagery jointly, then distills a history-conditioned teacher into a student that needs no history at deployment.

**Interpretation limits.** The five-category RoboDojo comparison includes Open. The zero-shot Plus protocol and physical handbag-packing experiment have different success criteria.

- **robodojo / GoWAM**: 10.64 Task progress score; Primary · Multi-task policy · memory distillation; primary-table-checked; paper date 2026-12-17. Full success rate: 7.25%. Checked Table 2. Policy trained without prior embodied robot-data pretraining. The mean includes Open. [Original results](https://arxiv.org/html/2612.28160)
- **libero-plus / GoWAM**: 78.7 Success (%); Primary · Zero-shot robustness · memory distillation; primary-table-checked; paper date 2026-12-17. Checked Table 1. The student has no explicit history input at deployment. Zero-shot evaluation on perturbations. [Original results](https://arxiv.org/html/2612.28160)

[Source 1](https://arxiv.org/html/2612.28160) · [Source 2](https://arxiv.org/abs/2612.28160) · [Source 3](https://go-wam.github.io/)

## Flint

[Benchmarking Embodied Fluid Intelligence](https://arxiv.org/abs/2612.29393) · 2026-12-17 · Method and evaluation sections or original results tables

Tests whether an agent can infer the objective of a first-person physical puzzle by investigating objects and manipulating mechanisms.

**Interpretation limits.** The 283 environments measure discovery and solution under a given interaction budget. Quiz accuracy and the fraction of solved environments answer different questions.


[Source 1](https://arxiv.org/html/2612.29393) · [Source 2](https://arxiv.org/abs/2612.29393) · [Source 3](https://apple-aiml-research.github.io/ml-flint/)

## PEAR-Go

[PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/abs/2612.29072) · 2026-12-17 · Method and evaluation sections or original results tables

Trains an agent on atomic manipulation tasks with a reward for reasoning within a token allowance. At inference it drops reasoning and images for completed subtasks.

**Interpretation limits.** Table 2 measures success and token counts over three separate protocols. Training hardware also changes between systems. Table 3 isolates the context choice on additional tasks.

- **libero / PEAR-Go**: 76.5 Success (%); Primary · Atomic training and limited reasoning; primary-table-checked; paper date 2026-12-17. Checked Table 2. 2,000 episodes. Generated tokens per episode and context per turn measure different costs. [Original results](https://arxiv.org/html/2612.29072)
- **libero-pro / PEAR-Go**: 63.3 Success (%); Primary · Atomic training and limited reasoning; primary-table-checked; paper date 2026-12-17. Checked Table 2. 8,000 episodes. Generated tokens per episode and context per turn measure different costs. [Original results](https://arxiv.org/html/2612.29072)
- **libero-plus / PEAR-Go**: 64.8 Success (%); Primary · Atomic training and limited reasoning; primary-table-checked; paper date 2026-12-17. Checked Table 2. 10,030 episodes. Generated tokens per episode and context per turn measure different costs. [Original results](https://arxiv.org/html/2612.29072)

[Source 1](https://arxiv.org/html/2612.29072) · [Source 2](https://arxiv.org/abs/2612.29072)

## Native-RUA

[Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879) · 2026-12-17 · Method and evaluation sections or original results tables

Lifts image points into three-dimensional anchors. The agent plans guarded motions relative to objects and updates memory when scene state changes.

**Interpretation limits.** The 32k context experiment reports both four categories and all five on RoboDojo. Only the latter includes Open. RoboTwin training uses Clean examples and the RGB agent uses no external modules.

- **robodojo / Native-RUA-9B**: 61.7 Task progress score; Primary · 32k context · four categories; primary-table-checked; paper date 2026-12-17. Full success rate: 52.9%. Checked Table 2. The full experiment uses 42 tasks, three seeds and 50 episodes per task per seed. The two aggregates differ in their treatment of Open. [Original results](https://arxiv.org/html/2612.28879)
- **robodojo / Native-RUA-9B**: 59.8 Task progress score; Primary · 32k context · five categories; primary-table-checked; paper date 2026-12-17. Full success rate: 51.3%. Checked Table 2. The full experiment uses 42 tasks, three seeds and 50 episodes per task per seed. The two aggregates differ in their treatment of Open. [Original results](https://arxiv.org/html/2612.28879)
- **robotwin / Native-RUA-9B**: 63.2 Success (%); Primary · RGB · Clean training only; primary-table-checked; paper date 2026-12-17. Checked Table 3. RGB agent without external modules. Only Clean examples used in RoboTwin training. [Original results](https://arxiv.org/html/2612.28879)
- **libero / Native-RUA-9B**: 95.8 Success (%); Primary · Standard LIBERO training · 32k context; primary-table-checked; paper date 2026-12-17. Checked Table 4. 2,000 episodes after standard LIBERO training. The reported four-suite mean excludes both shifts. [Original results](https://arxiv.org/html/2612.28879)
- **libero-pro / Native-RUA-9B**: 74.2 Success (%); Primary · Standard LIBERO training · 32k context; primary-table-checked; paper date 2026-12-17. Checked Table 4. 7,900 episodes after standard LIBERO training. Equal weight across four axes with 40, 40, 39 and 39 nonempty variants. [Original results](https://arxiv.org/html/2612.28879)
- **libero-plus / Native-RUA-9B**: 83.3 Success (%); Primary · Standard LIBERO training · 32k context; primary-table-checked; paper date 2026-12-17. Checked Table 4. 10,030 episodes after standard LIBERO training. Episode-weighted result over seven axes. [Original results](https://arxiv.org/html/2612.28879)

[Source 1](https://arxiv.org/html/2612.28879) · [Source 2](https://arxiv.org/abs/2612.28879)

## ARC-AGI-3D

[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817) · 2026-12-17 · Method and evaluation sections or original results tables

Pairs explicit instructions with abstract goals while holding the initial scene and success conditions fixed in a physical simulation.

**Interpretation limits.** High-level pose interaction and native joint control expose different interfaces. The 96 prompt variants cover 48 underlying tasks.


[Source 1](https://arxiv.org/html/2612.28817) · [Source 2](https://arxiv.org/abs/2612.28817) · [Source 3](https://www.cardinal-agi.com/benchmark/arc-agi-3d)

## RAC-Nav

[RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments](https://arxiv.org/abs/2612.28726) · 2026-12-17 · Method and evaluation sections or original results tables

Pairs a social navigation benchmark with a runtime controller that checks pedestrian avoidance and spatial rules as a robot moves toward its goal.

**Interpretation limits.** The paired comparison separates safe arrival from reaching a destination despite a violation. Route and crowd loading must match.


[Source 1](https://arxiv.org/pdf/2612.28726) · [Source 2](https://arxiv.org/abs/2612.28726) · [Source 3](https://rac-nav.github.io/)

## SuperServo

[SuperServo: How Can Precise System 0 Empower System 2 for Robotics?](https://arxiv.org/abs/2612.28275) · 2026-12-17 · Method and evaluation sections or original results tables

Executes trajectories with a local 500 Hz servo loop between slower decisions from a foundation model.

**Interpretation limits.** Directional control time and tracking error under a lateral push measure different properties. The disturbance comparison uses the same trajectory.


[Source 1](https://arxiv.org/html/2612.28275v2) · [Source 2](https://arxiv.org/html/2612.28275) · [Source 3](https://arxiv.org/abs/2612.28275)

## Act, Observe, Evolve

[Act, Observe, Evolve: Dynamics-Grounded Real2Sim2Real for Adaptive Deformable Manipulation](https://arxiv.org/abs/2612.28265) · 2026-12-17 · Method and evaluation sections or original results tables

Reconstructs an interactive simulation from physical observations and replays actions to refine manipulation behavior with dynamics feedback.

**Interpretation limits.** The authors measure the change from 69.2% to 84.6% across four real tasks. Simulation reconstruction and hardware task success have different denominators.


[Source 1](https://arxiv.org/html/2612.28265) · [Source 2](https://arxiv.org/abs/2612.28265) · [Source 3](https://tsingqingyun.github.io/AOE-Act-Observe-Evolve/)

## ATHENA

[ATHENA: A Task-agnostic Harness for Embodied Navigation Agents](https://arxiv.org/abs/2612.27944) · 2026-12-17 · Method and evaluation sections or original results tables

Lets a navigation agent decide whether to inspect a scene, use a movement tool or issue a primitive action directly.

**Interpretation limits.** Six Habitat evaluations use selected episodes across four task families. The physical G1 transfer study does not use the same sampled episodes.


[Source 1](https://arxiv.org/html/2612.27944) · [Source 2](https://arxiv.org/abs/2612.27944) · [Source 3](https://miicheyang.github.io/athena-nav/)

## Lessons, Not Gradients

[Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents](https://arxiv.org/abs/2612.27860) · 2026-12-17 · Method and evaluation sections or original results tables

Distills experience into lessons that a frozen robot agent reads in context on later attempts.

**Interpretation limits.** Five iterations change the context supplied to the model. Table 1 averages five capability scores including Open, with no official four-category rank.

- **robodojo / Lessons, Not Gradients**: 57.82 Success (%); Primary · Lessons in context; primary-table-checked; paper date 2026-12-17. Checked Table 1. Success averaged over all five dimensions including Open. The frozen model reads lessons from practice. [Original results](https://arxiv.org/html/2612.27860)

[Source 1](https://arxiv.org/html/2612.27860) · [Source 2](https://arxiv.org/abs/2612.27860)

## SwiftWAM

[SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://arxiv.org/abs/2612.29342) · 2026-12-17 · Method and evaluation on RoboTwin 2.0, LIBERO, LIBERO-Plus, LIBERO-PRO, LIBERO-Para

Rolls near-term and distant latent predictions forward with a single denoising update on compact frozen visual features. An asynchronous variant overlaps planning and control.

**Interpretation limits.** The RoboTwin comparison separates original Clean trajectories from pixel augmentation and three-dimensional rerendering. The smaller parameter-matched variant has its own result.

- **robotwin / SwiftWAM · Clean**: 47.94 Success (%); Primary · From scratch · Clean; primary-table-checked; paper date 2026-12-17. Checked Table 1. 50 tasks and 100 episodes per task for each setting. 50 Clean examples per task. [Original results](https://arxiv.org/html/2612.29342)
- **robotwin / SwiftWAM-Async · Clean**: 48.52 Success (%); Primary · From scratch · Clean; primary-table-checked; paper date 2026-12-17. Checked Table 1. 50 tasks and 100 episodes per task for each setting. 50 Clean examples per task. [Original results](https://arxiv.org/html/2612.29342)
- **robotwin / SwiftWAM · 2D**: 60.95 Success (%); Primary · From scratch · 2D; primary-table-checked; paper date 2026-12-17. Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories with pixel augmentation. [Original results](https://arxiv.org/html/2612.29342)
- **robotwin / SwiftWAM-Async · 2D**: 59.89 Success (%); Primary · From scratch · 2D; primary-table-checked; paper date 2026-12-17. Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories with pixel augmentation. [Original results](https://arxiv.org/html/2612.29342)
- **robotwin / SwiftWAM · 3D**: 78.73 Success (%); Primary · From scratch · 3D; primary-table-checked; paper date 2026-12-17. Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories rerendered in three dimensions. Excludes the separate parameter alignment experiment. [Original results](https://arxiv.org/html/2612.29342)
- **robotwin / SwiftWAM-Async · 3D**: 78.4 Success (%); Primary · From scratch · 3D; primary-table-checked; paper date 2026-12-17. Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories rerendered in three dimensions. Excludes the separate parameter alignment experiment. [Original results](https://arxiv.org/html/2612.29342)
- **libero / SwiftWAM · Std**: 94.6 Success (%); Primary · From scratch · Std; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Standard training on 2,000 demonstrations. [Original results](https://arxiv.org/html/2612.29342)
- **libero-plus / SwiftWAM · Std**: 52.3 Success (%); Primary · From scratch · Std; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Standard training on 2,000 demonstrations. [Original results](https://arxiv.org/html/2612.29342)
- **libero / SwiftWAM · 2D**: 96.5 Success (%); Primary · From scratch · 2D; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Standard demonstrations with pixel augmentation. [Original results](https://arxiv.org/html/2612.29342)
- **libero-plus / SwiftWAM · 2D**: 67.4 Success (%); Primary · From scratch · 2D; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Standard demonstrations with pixel augmentation. [Original results](https://arxiv.org/html/2612.29342)
- **libero / SwiftWAM · Synth**: 96.2 Success (%); Primary · From scratch · Synth; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. [Original results](https://arxiv.org/html/2612.29342)
- **libero-plus / SwiftWAM · Synth**: 81.1 Success (%); Primary · From scratch · Synth; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. [Original results](https://arxiv.org/html/2612.29342)
- **libero / SwiftWAM-Async · Synth**: 95.5 Success (%); Primary · From scratch · Synth; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. [Original results](https://arxiv.org/html/2612.29342)
- **libero-plus / SwiftWAM-Async · Synth**: 80.4 Success (%); Primary · From scratch · Synth; primary-table-checked; paper date 2026-12-17. Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. [Original results](https://arxiv.org/html/2612.29342)

[Source 1](https://arxiv.org/html/2612.29342) · [Source 2](https://arxiv.org/abs/2612.29342) · [Source 3](https://dagroup-pku.github.io/SwiftWAM/)

## Spec-WAM

[Spec-WAM: Efficient World-Action Models with Feedback-Grounded Speculative Inference](https://arxiv.org/abs/2612.29141) · 2026-12-17 · Method and evaluation on RoboTwin 2.0, LIBERO-Plus

Uses spare time during execution to draft future video and action states. The same pretrained model verifies the draft against the arriving observation.

**Interpretation limits.** The authors measure mean latency and success separately for three backbones. The physical Franka trial has a separate latency baseline.

- **robotwin / Spec-WAM · LingBot-VA**: 90.56 Success (%); Primary · Self-verification · LingBot-VA; primary-table-checked; paper date 2026-12-17. Checked Table 2. The pretrained model drafts and checks video and action states. The comparison uses matched seeds over 50 tasks. Mean latency is 176.14 ms. [Original results](https://arxiv.org/html/2612.29141)
- **robotwin / Spec-WAM · Next Forcing**: 93.23 Success (%); Primary · Self-verification · Next Forcing; primary-table-checked; paper date 2026-12-17. Checked Table 2. The pretrained model drafts and checks video and action states. The comparison uses matched seeds over 50 tasks. Mean latency is 146.68 ms. [Original results](https://arxiv.org/html/2612.29141)
- **robotwin / Spec-WAM · OpenWAM-α**: 94.01 Success (%); Primary · Self-verification · OpenWAM-α; primary-table-checked; paper date 2026-12-17. Checked Table 2. The pretrained model drafts and checks video and action states. The comparison uses matched seeds over 50 tasks. Mean latency is 224 ms. [Original results](https://arxiv.org/html/2612.29141)
- **libero-plus / Spec-WAM · OpenWAM-α**: 70.8 Success (%); Primary · Self-verification; primary-table-checked; paper date 2026-12-17. Checked Table 3. Seven distribution shifts with the OpenWAM-α model. The reported mean latency is 220.40 ms. [Original results](https://arxiv.org/html/2612.29141)

[Source 1](https://arxiv.org/html/2612.29141) · [Source 2](https://arxiv.org/abs/2612.29141)

## DirectAct

[DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037) · 2026-12-17 · Method and evaluation on RoboTwin 2.0, LIBERO

Zeros the projected action content embeddings and directly supervises the full action chunk, removing repeated sampling and integration from the action expert.

**Interpretation limits.** The RoboTwin experiment uses Fast-WAM with Clean and Randomized data. LIBERO uses a different action architecture. One expert call need not imply identical latency across architectures.

- **robotwin / DirectAct · Fast-WAM**: 91.03 Success (%); Primary · Clean and Randomized training; primary-table-checked; paper date 2026-12-17. Checked Table 1. One action expert call per chunk. Training uses 2,477 Clean and 24,748 Randomized trajectories after validation holdout. [Original results](https://arxiv.org/html/2612.29037)
- **libero / DirectAct · π-style**: 94.15 Success (%); Primary · Direct action supervision; primary-table-checked; paper date 2026-12-17. Checked Table 2. One action expert call per chunk. The RoboTwin experiment uses a different backbone. [Original results](https://arxiv.org/html/2612.29037)

[Source 1](https://arxiv.org/html/2612.29037) · [Source 2](https://arxiv.org/abs/2612.29037)

## Pelican-Sim 2.0

[Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](https://arxiv.org/abs/2612.28983) · 2026-12-17 · Method and evaluation on WorldOracle, HTEWorld, WorldSimProbe, RoboTwin, TriWorldBench

Encodes waypoint motion and object manipulation as composable action videos. Three diffusion streams model the scene and controls, with keyframe retrieval for longer interactions.

**Interpretation limits.** The reported metrics cover visual consistency, control and simulated task behavior. WorldSimProbe uses RoboTwin rollouts to assess the simulator. These scores do not measure robot policy success.


[Source 1](https://arxiv.org/html/2612.28983) · [Source 2](https://arxiv.org/abs/2612.28983) · [Source 3](https://arxiv.org/html/2612.28983v2) · [Source 4](https://zoushilong1024.github.io/Pelican-Sim2.0/)

## STAGE-WAM

[STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models](https://arxiv.org/abs/2612.29539) · 2026-12-17 · Method and evaluation sections or original results tables

Replays prior skills by generating experience from intermediate task stages without reconstructing each preceding trajectory.

**Interpretation limits.** Continual LIBERO transfer and forgetting depend on task order. A Franka study separately tests transfer to hardware.


[Source 1](https://arxiv.org/html/2612.29539) · [Source 2](https://arxiv.org/abs/2612.29539) · [Source 3](https://youssef-ghallab.github.io/STAGE-WAM)

## EdgeRunner

[Targeted Reinforcement Learning via Agentic Programmatic Exploration](https://arxiv.org/abs/2612.29497) · 2026-12-17 · Method and evaluation sections or original results tables

Builds a graph of candidate subtasks and tests their difficulty to direct reinforcement learning toward individual bottlenecks.

**Interpretation limits.** BoxBlock and a physical whole-body task test different parts of the pipeline. Performance depends on which bottlenecks the graph exposes.


[Source 1](https://arxiv.org/html/2612.29497) · [Source 2](https://arxiv.org/abs/2612.29497)

## WISP

[WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming](https://arxiv.org/abs/2612.29333) · 2026-12-17 · Method and evaluation sections or original results tables

An agent inspects images and sensor traces and directly revises policy weights after physical attempts without gradient updates.

**Interpretation limits.** Six physical tasks take two to thirteen attempts each to develop. Only three policies succeed in all thirty evaluation trials.


[Source 1](https://arxiv.org/html/2612.29333) · [Source 2](https://arxiv.org/abs/2612.29333)

## ReSoccer

[ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement](https://arxiv.org/abs/2612.28589) · 2026-12-17 · Simulation and physical kicking comparisons on Isaac Lab.

Combines human review with repeated offline-to-online learning to improve a humanoid kicking policy without motion-capture supervision.

**Interpretation limits.** The faster hardware kick and equal simulation success measure different properties. Human input remains part of development.


[Source 1](https://arxiv.org/html/2612.28589) · [Source 2](https://arxiv.org/abs/2612.28589) · [Source 3](https://rsi-humanoid-soccer.github.io/rsi_humanoid_soccer/)

## Ego2Robot

[Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra](https://arxiv.org/abs/2612.28251) · 2026-12-17 · Paired replay experiments on MuJoCo.

Extracts contact constraints, support surfaces and intended outcomes from first-person video to generate object-centric simulation replays.

**Interpretation limits.** The paired evaluation covers 145 perturbations. Passing a simulation check does not establish hardware feasibility.


[Source 1](https://arxiv.org/html/2612.28251) · [Source 2](https://arxiv.org/abs/2612.28251) · [Source 3](https://spencerjlsun.github.io/ego2robot-sim/)

## COHERE

[Scaling Unattended Evolution of Robot-Use Agents in the Real World](https://arxiv.org/abs/2612.27471) · 2026-12-16 · Phase-specific tests and Table I cover ten manipulation tasks. The appendix specifies their evaluation rules.

Pipelines a task executor and a scene resetter through a shared controller. A separate writer and reviewer turn episode traces into reusable skills.

**Interpretation limits.** The physical bimanual study uses the reset process as additional practice. Skill library changes and controller retraining would require separate evidence.


[Source 1](https://arxiv.org/html/2612.27471) · [Source 2](https://arxiv.org/abs/2612.27471) · [Source 3](https://arxiv.org/html/2612.27471v2) · [Source 4](https://hydrofoooil.github.io/COHERE/)

## MOSAIC

[MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226) · 2026-12-16 · Method and evaluation sections or original results tables

Pairs the same history and initial scene with different instructions revealed later. ReWAM retrieves only the relevant parts of the history.

**Interpretation limits.** The seven tasks test both memory retrieval and execution. The oracle condition supplies evidence unavailable to a deployed retriever.


[Source 1](https://arxiv.org/html/2612.27226) · [Source 2](https://arxiv.org/abs/2612.27226) · [Source 3](https://yty101.github.io/mosaic/)

## StreamRUA

[StreamRUA: Full-Duplex Streaming Robot-Use Agents](https://arxiv.org/abs/2612.26902) · 2026-12-16 · Method and evaluation sections or original results tables

Streams control instructions while checking each command against current object tracks and proprioception. Drift triggers pose correction or replanning.

**Interpretation limits.** The agent reuses a frozen policy interface. Perturbed tasks, standard suites and paced overrides have distinct episode budgets and latency definitions.

- **libero / StreamRUA**: 62.5 Success (%); Primary · StreamRUA · standard; primary-table-checked; paper date 2026-12-16. Checked Table 5. The authors use state=0 for 40 tasks, ten per suite. Reference rows with state=1 have different initial conditions. [Original results](https://arxiv.org/html/2612.26902)
- **libero-pro / StreamRUA**: 63.8 Success (%); Primary · Streaming agent; primary-table-checked; paper date 2026-12-16. Checked Table 4. 51 successes in 80 tasks. The streamed policy checks current tracks before committing each command. [Original results](https://arxiv.org/html/2612.26902)

[Source 1](https://arxiv.org/html/2612.26902v2) · [Source 2](https://arxiv.org/html/2612.26902) · [Source 3](https://arxiv.org/abs/2612.26902)

## WAIM

[WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models](https://arxiv.org/abs/2612.26898) · 2026-12-16 · Method and evaluation sections or original results tables

Represents actions as images alongside future camera frames and decodes them with lightweight modules specific to each robot.

**Interpretation limits.** The RoboTwin transfer comparison uses clean training. Separate physical trials compare a joint model with individually trained policies on Franka and AgiBot G2.

- **libero / WAIM**: 99.2 Success (%); Primary · WAIM · standard; primary-table-checked; paper date 2026-12-16. Checked Table 1. Shared visual planner with robot-specific action decoding. Plus scores use separate perturbations. [Original results](https://arxiv.org/html/2612.26898)
- **libero-plus / WAIM**: 86.86 Success (%); Primary · WAIM · perturbations; primary-table-checked; paper date 2026-12-16. Checked Table 1. Shared visual planner with robot-specific action decoding. Plus scores use separate perturbations. [Original results](https://arxiv.org/html/2612.26898)
- **robotwin / WAIM**: 81.5 Success (%); Primary · Clean to randomized transfer; primary-table-checked; paper date 2026-12-16. Checked Table 2. Clean-only training with evaluations under both conditions. [Original results](https://arxiv.org/html/2612.26898)

[Source 1](https://arxiv.org/html/2612.26898) · [Source 2](https://arxiv.org/abs/2612.26898)

## GigaBrain-R0

[GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation](https://arxiv.org/abs/2612.26856) · 2026-12-16 · Method and evaluation sections or original results tables

Updates a lightweight actor and critic online while freezing the base manipulation policy and its progress estimator. Committed actions condition subsequent chunks.

**Interpretation limits.** The physical study separates human feedback from automated reward and reset decisions. The comparison includes a separate timing ablation.


[Source 1](https://arxiv.org/html/2612.26856) · [Source 2](https://arxiv.org/abs/2612.26856) · [Source 3](https://gigaai.cc/blog/gigabrain-r0)

## Astra on RoboMME

[Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation](https://arxiv.org/abs/2612.26742) · 2026-12-16 · Method and evaluation sections or original results tables

Uses an agent to schedule policy reviews, install state monitors and intervene during execution. Episode history revises supervision decisions without updating policy weights.

**Interpretation limits.** All 16 RoboMME tasks contribute to 800 episodes. Prior experience changes the review schedule, so the results depend on the order and amount of practice.

- **robomme / Astra on RoboMME**: 97.1 Success (%); Primary · Agent · evolving review schedule; primary-table-checked; paper date 2026-12-16. Checked Table 5. 800 episodes with experience-dependent review timing and intervention. Base policy weights remain frozen. [Original results](https://arxiv.org/html/2612.26742)

[Source 1](https://arxiv.org/html/2612.26742) · [Source 2](https://arxiv.org/abs/2612.26742) · [Source 3](https://legend717.github.io/astra-guide-vla-website/)

## CoLa-WAM

[CoLa-WAM: Learning Compact Task-Aware Latents for Real-Time World Action Models](https://arxiv.org/abs/2612.26488) · 2026-12-16 · Method and evaluation sections or original results tables

Compresses visual object features and geometry into task-conditioned latent tokens for predicting future states and actions.

**Interpretation limits.** The compact latent model is evaluated on manipulation suites and three physical tasks. Reported latency depends on the encoder and measurement boundary.

- **libero / CoLa-WAM-B**: 98.8 Success (%); Primary · CoLa-WAM-B · standard; primary-table-checked; paper date 2026-12-16. Checked Table 1. The 0.5B variant uses compressed task-conditioned features. Keep the small variant separate. [Original results](https://arxiv.org/html/2612.26488)
- **libero-plus / CoLa-WAM-B**: 87.4 Success (%); Primary · CoLa-WAM-B · perturbations; primary-table-checked; paper date 2026-12-16. Checked Table 2. The 0.5B variant uses compressed task-conditioned features. Keep the small variant separate. [Original results](https://arxiv.org/html/2612.26488)

[Source 1](https://arxiv.org/html/2612.26488) · [Source 2](https://arxiv.org/abs/2612.26488)

## XR-Harness

[XR-Harness: Unified Embodiment Primitives for Physical Foundation Models](https://arxiv.org/abs/2612.26417) · 2026-12-16 · Method and evaluation sections or original results tables

Exposes robot capabilities through a runtime protocol that lets a planning agent discover tools and monitor execution across embodiments.

**Interpretation limits.** RoboDojo progress and success are separate from tool discovery time. Startup latency on a desktop configuration cannot establish closed-loop control speed.


[Source 1](https://arxiv.org/html/2612.26417) · [Source 2](https://arxiv.org/abs/2612.26417) · [Source 3](https://arxiv.org/html/2612.26417v2)

## RoboRookie

[RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks](https://arxiv.org/abs/2612.26252) · 2026-12-16 · Method and evaluation sections or original results tables

Evaluates whether agents can search occluded scenes and decide when to stop without knowing how many targets are present.

**Interpretation limits.** Five simulated manipulation tasks include episodes without targets. Color, depth and oracle tracks expose different information.


[Source 1](https://arxiv.org/html/2612.26252) · [Source 2](https://arxiv.org/abs/2612.26252)

## EffectVLA

[EffectVLA: Grounding Action Representations through Effect Prediction](https://arxiv.org/abs/2612.25986) · 2026-12-16 · Method and evaluation sections or original results tables

Uses an auxiliary objective to predict the action-induced change in latent visual features from the action expert.

**Interpretation limits.** The prediction target is a latent change. LIBERO-Plus evaluates robustness after supervised fine-tuning. Dexterous transfer uses a separate benchmark.

- **libero / EffectVLA**: 97.8 Success (%); Primary · Action-conditioned feature changes; primary-table-checked; paper date 2026-12-16. Checked Table 1. The auxiliary effect predictor supervises the action representation with changes in visual features. [Original results](https://arxiv.org/html/2612.25986)
- **libero-plus / EffectVLA**: 88.2 Success (%); Primary · Action-conditioned feature changes; primary-table-checked; paper date 2026-12-16. Checked Table 2. Perturbation evaluation after supervised fine-tuning. [Original results](https://arxiv.org/html/2612.25986)

[Source 1](https://arxiv.org/html/2612.25986) · [Source 2](https://arxiv.org/abs/2612.25986)

## ProBE

[Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing](https://arxiv.org/abs/2612.25949) · 2026-12-16 · Method and evaluation sections or original results tables

Adapts a policy using inverse dynamics on self-collected probing motions with regularization to preserve learned tasks.

**Interpretation limits.** LIBERO covers six configuration changes. Physical tests use a UR10e. The approach requires interaction data even when task demonstrations are absent.


[Source 1](https://arxiv.org/html/2612.25949) · [Source 2](https://arxiv.org/abs/2612.25949) · [Source 3](https://donghyun1228.github.io/projects/probe/)

## LIBERO-Belt

[LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving](https://arxiv.org/abs/2612.25945) · 2026-12-16 · Method and evaluation sections or original results tables

Moves objects or goal containers on a conveyor while charging policies for inference time and testing repeated actions without an explicit count.

**Interpretation limits.** The simulation changes belt speed and repetition depth. Physical conveyor trials cover a smaller selection of policies.


[Source 1](https://arxiv.org/html/2612.25945) · [Source 2](https://arxiv.org/abs/2612.25945)

## Web-VLA

[Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](https://arxiv.org/abs/2612.25745) · 2026-12-16 · Method and evaluation sections or original results tables

Filters internet videos and estimates human motion to obtain action supervision across egocentric and third-person views.

**Interpretation limits.** The physical generalization study includes tabletop and dexterous platforms. The RoboTwin replay ablation changes the mixture of pretraining data.


[Source 1](https://arxiv.org/html/2612.25745) · [Source 2](https://arxiv.org/abs/2612.25745) · [Source 3](https://fffstrong.github.io/Web-VLA/)

## COOK-E

[COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks](https://arxiv.org/abs/2612.27404) · 2026-12-16 · Method and evaluation sections or original results tables

Pairs a robot with an adaptive partner in a shared kitchen and charges inference time while the partner continues to work.

**Interpretation limits.** Five recipes test communication and timing. Completion can hide extra recovery work by the partner, so the study also tracks human burden and robot contribution.


[Source 1](https://arxiv.org/html/2612.27404) · [Source 2](https://arxiv.org/abs/2612.27404) · [Source 3](https://worv-ai.github.io/COOK-E/)

## ToyBlocks

[ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation](https://arxiv.org/abs/2612.27334) · 2026-12-16 · Method and evaluation sections or original results tables

Generates demonstrations, training tasks and evaluation conditions from shared symbolic descriptions of contact-rich block manipulation.

**Interpretation limits.** Controlled changes in camera pose, layout and skill composition probe distinct failure modes. The authors separately test zero-shot transfer to hardware.


[Source 1](https://arxiv.org/html/2612.27334) · [Source 2](https://arxiv.org/abs/2612.27334) · [Source 3](https://allenai.github.io/ToyBlocks/)

## TrustIntervene

[TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning](https://arxiv.org/abs/2612.26920) · 2026-12-16 · Method and evaluation sections or original results tables

Uses a world model to screen proposed interventions for progress and task-role consistency before allowing a correction during reinforcement learning.

**Interpretation limits.** The physical evaluation covers six tasks. The reported success and human takeover rates depend on when the intervention gate accepts proposals.


[Source 1](https://arxiv.org/html/2612.26920) · [Source 2](https://arxiv.org/abs/2612.26920)

## FreeStrike

[FreeStrike: Learning Humanoid Badminton with Compatible Task Objectives](https://arxiv.org/abs/2612.26546) · 2026-12-16 · Method and evaluation sections or original results tables

Conditions a badminton reward on valid racket contact and body state while giving the controller freedom to balance and approach the shuttle.

**Interpretation limits.** The hardware criterion requires outgoing speed and direction. Across 27 sessions, 54 of 84 identified feeds qualify. Simulated hit and target rates use separate criteria.


[Source 1](https://arxiv.org/html/2612.26546) · [Source 2](https://arxiv.org/abs/2612.26546)

## MooM

[MooM: A Unified Multimodal Motion Engine for Heterogeneous Humanoids](https://arxiv.org/abs/2612.26521) · 2026-12-16 · Method and evaluation sections or original results tables

Maps video, motion capture, text and keyframes to a shared representation and decodes joint trajectories directly for each humanoid.

**Interpretation limits.** Reference pose reconstruction, simulated tracking and text generation use separate protocols. Adding a humanoid still requires training its decoder.


[Source 1](https://arxiv.org/html/2612.26521) · [Source 2](https://arxiv.org/abs/2612.26521) · [Source 3](https://bear-ty.github.io/MooM_web)

## Fast Monitor, Slow Agent

[Fast Monitor, Slow Agent: Learning Phase-Aware Monitors for Robot Code Policies via Dynamically Stratified GRPO](https://arxiv.org/abs/2612.26338) · 2026-12-16 · Method and evaluation sections or original results tables

Trains a phase-aware monitor with group relative policy optimization to detect failures as the robot acts. A slower agent can then edit the program.

**Interpretation limits.** The 35 trials with unfamiliar objects and layouts test detection. The simulated ASPIRE recovery is a separate example of closed-loop correction.


[Source 1](https://arxiv.org/html/2612.26338) · [Source 2](https://arxiv.org/abs/2612.26338)

## HOI2ROI

[HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction](https://arxiv.org/abs/2612.26246) · 2026-12-16 · Method and evaluation sections or original results tables

Keeps human motion generation frozen, steers the tracker online and trains a separate interaction controller on corrupted motions. A gate switches controllers for walking and object handling.

**Interpretation limits.** Box pickup and delivery are different endpoints. Physical Unitree G1 trials test the execution pipeline under tracker drift.


[Source 1](https://arxiv.org/html/2612.26246v2) · [Source 2](https://arxiv.org/html/2612.26246) · [Source 3](https://arxiv.org/abs/2612.26246)

## ExtendBFM

[Extending Behavior Foundation Models for Interaction-Aware Humanoid Control](https://arxiv.org/abs/2612.26057) · 2026-12-16 · Method and evaluation sections or original results tables

Trains a humanoid behavior model on locomotion, varied terrain and object interactions so whole-body control can respond to contact with the environment.

**Interpretation limits.** The three evaluation suites have different motion distributions and sizes. The object suite covers 365 box carrying clips.


[Source 1](https://arxiv.org/html/2612.26057) · [Source 2](https://arxiv.org/abs/2612.26057) · [Source 3](https://extendbfm.github.io)

## RoboQuiz 1.0

[RoboQuiz 1.0: Towards General Physical Agents](https://arxiv.org/abs/2612.25717) · 2026-12-16 · Tables 1–5 define the evaluation units and distinguish the 391-case diagnostic panel from the main simulation tracks.

Tests whether an agent can translate scene judgments and predictions of future events into successful execution under changes and failures.

**Interpretation limits.** Three simulation tracks share 600 cases per entry. The hardware track uses independently constructed cases for three tasks, with 23 cases per task and policy.


[Source 1](https://arxiv.org/html/2612.25717) · [Source 2](https://arxiv.org/abs/2612.25717)

## WMsysID

[World-Model-Based System Identification and Adaptive Humanoid Control](https://arxiv.org/abs/2612.25700) · 2026-12-16 · Method and evaluation sections or original results tables

Fits physical parameters by differentiating the prediction error of a learned dynamics model over recorded hardware trajectories. The estimated parameters can condition the controller online.

**Interpretation limits.** The parameter identification study includes nine retargeted motion clips. The payload test measures extra steps after stopping on hardware.


[Source 1](https://arxiv.org/html/2612.25700) · [Source 2](https://arxiv.org/abs/2612.25700) · [Source 3](https://wenxichen2746.github.io/WMsysID/)

## Cardea

[Cardea: Learning How Much Robot Policies Should Rely on Imagination](https://arxiv.org/abs/2612.27229) · 2026-12-16 · Method and evaluation on RoboTwin 2.0

Learns a gate from task success that regulates how strongly action prediction attends to imagined future states at each decision.

**Interpretation limits.** The base model trains on Clean demonstrations for 50 tasks. The authors train a gate per selected hard task and separate seven-task and full means.

- **robotwin / Cardea**: 81.5 Success (%); Primary · Clean only · All 50 tasks; primary-table-checked; paper date 2026-12-16. Checked Table 2. Clean-to-clean evaluation on 100 held-out scenes per task with separate gate policies. Checkpoints use smoothed validation success. [Original results](https://arxiv.org/html/2612.27229)
- **robotwin / Cardea**: 63.8 Success (%); Primary · Clean only · Seven hard tasks; primary-table-checked; paper date 2026-12-16. Checked Table 2. Clean-to-clean evaluation on 100 held-out scenes per task with separate gate policies. Checkpoints use smoothed validation success. [Original results](https://arxiv.org/html/2612.27229)

[Source 1](https://arxiv.org/html/2612.27229) · [Source 2](https://arxiv.org/abs/2612.27229) · [Source 3](https://orangesodahub.github.io/Cardea/)

## L1FT

[You Only Denoise Once: L1 Fine-Tuning for One-Step Action Prediction in World Action Models](https://arxiv.org/abs/2612.27170) · 2026-12-16 · Method and evaluation on RoboTwin 2.0, LIBERO

Fine-tunes a pretrained action denoiser to recover the demonstrated chunk in one step with absolute error supervision while retaining the other training objectives.

**Interpretation limits.** Three base models have separate control and latency results. The timing statistic is the median. RoboTwin uses 100 cases per task and condition and LIBERO uses 50 per task.

- **robotwin / L1FT · FastWAM**: 91.3 Success (%); Primary · Single denoising step · FastWAM; primary-table-checked; paper date 2026-12-16. Checked Table 2. 50 tasks and 100 fixed cases per task in each condition. The table reports median latency separately. [Original results](https://arxiv.org/html/2612.27170)
- **libero / L1FT · FastWAM**: 97.3 Success (%); Primary · Single denoising step · FastWAM; primary-table-checked; paper date 2026-12-16. Checked Table 3. 40 tasks and 50 fixed starts per task. The authors fine-tune the pretrained action denoiser. [Original results](https://arxiv.org/html/2612.27170)
- **robotwin / L1FT · ImageWAM**: 93.54 Success (%); Primary · Single denoising step · ImageWAM; primary-table-checked; paper date 2026-12-16. Checked Table 2. 50 tasks and 100 fixed cases per task in each condition. The table reports median latency separately. [Original results](https://arxiv.org/html/2612.27170)
- **libero / L1FT · ImageWAM**: 98.5 Success (%); Primary · Single denoising step · ImageWAM; primary-table-checked; paper date 2026-12-16. Checked Table 3. 40 tasks and 50 fixed starts per task. The authors fine-tune the pretrained action denoiser. [Original results](https://arxiv.org/html/2612.27170)
- **robotwin / L1FT · FasterWAM**: 92.5 Success (%); Primary · Single denoising step · FasterWAM; primary-table-checked; paper date 2026-12-16. Checked Table 2. 50 tasks and 100 fixed cases per task in each condition. The table reports median latency separately. [Original results](https://arxiv.org/html/2612.27170)
- **libero / L1FT · FasterWAM**: 98.9 Success (%); Primary · Single denoising step · FasterWAM; primary-table-checked; paper date 2026-12-16. Checked Table 3. 40 tasks and 50 fixed starts per task. The authors fine-tune the pretrained action denoiser. [Original results](https://arxiv.org/html/2612.27170)

[Source 1](https://arxiv.org/html/2612.27170) · [Source 2](https://arxiv.org/abs/2612.27170) · [Source 3](https://haodong2000.github.io/L1FT)

## Explicit Intelligence

[Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](https://arxiv.org/abs/2612.26639) · 2026-12-16 · Method and evaluation under the conditions described in the primary study

Compiles reusable robot skills into explicit statecharts that can react to observations during execution without requesting a new plan for each step.

**Interpretation limits.** The 19-subtask table-setting demonstration runs in a kitchen twin. The timing examples describe individual skills.


[Source 1](https://arxiv.org/html/2612.26639) · [Source 2](https://arxiv.org/abs/2612.26639)

## Narcissus

[Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution](https://arxiv.org/abs/2612.26114) · 2026-12-16 · Method and evaluation under the conditions described in the primary study

Builds a digital twin from video, rehearses control programs and feeds physical execution logs back into the simulator to capture hardware behavior.

**Interpretation limits.** The mosaic program transferred to five unseen layouts. Successful replay alone does not demonstrate transfer of a control program to another robot.


[Source 1](https://arxiv.org/html/2612.26114) · [Source 2](https://arxiv.org/abs/2612.26114) · [Source 3](https://jin-cao-tma.github.io/narcissus/)

## FetchBench++

[Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++](https://arxiv.org/abs/2612.25782) · 2026-12-16 · Method and evaluation under the conditions described in the primary study

Separates grasp generation from motion planning and checks whether a robot can retrieve an object without collisions in clutter.

**Interpretation limits.** The benchmark fixes 52 tasks and a 35 N gripper setting. Exact meshes, partial point clouds and oracle grasps expose different information.


[Source 1](https://arxiv.org/html/2612.25782) · [Source 2](https://arxiv.org/abs/2612.25782) · [Source 3](https://irmvlab.github.io/fetchbench-leaderboard/)

## RoboTouch

[RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures](https://arxiv.org/abs/2612.24575) · 2026-12-15 · Method and evaluation sections or original results tables

Injects controlled tactile observation faults while keeping the manipulation task fixed to measure sensitivity to touch failures.

**Interpretation limits.** Four policies support different subsets of eight tasks. Table 4 reports relative degradation both on supported tasks and on the five common tasks.


[Source 1](https://arxiv.org/html/2612.24575) · [Source 2](https://arxiv.org/abs/2612.24575) · [Source 3](https://yanglei18.github.io/RoboTouch-Project/)

## SIFT-VLA

[SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference](https://arxiv.org/abs/2612.23894) · 2026-12-15 · Method and evaluation sections or original results tables

Selects visual tokens using language relevance and feature diversity directly in hidden states without extracting attention maps.

**Interpretation limits.** LIBERO and SIMPLER use different backbones. Throughput comparisons depend on the pruning layer, token budget and attention implementation.


[Source 1](https://arxiv.org/html/2612.23894) · [Source 2](https://arxiv.org/abs/2612.23894)

## RUABench

[RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents](https://arxiv.org/abs/2612.25287) · 2026-12-15 · Method and evaluation sections or original results tables

Links simulation time to actual inference latency to measure how deliberation changes manipulation in moving scenes.

**Interpretation limits.** Offline and real-time pacing impose different deadlines. Compare within the same arm, gripper and timing conditions.


[Source 1](https://arxiv.org/html/2612.25287v2) · [Source 2](https://arxiv.org/html/2612.25287) · [Source 3](https://arxiv.org/abs/2612.25287) · [Source 4](https://ruabench.github.io/)

## RoboRSIBench

[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122) · 2026-12-15 · Method and evaluation sections or original results tables

Separates task-specific practice from transfer by organizing manipulation skills in dependency graphs and freezing acquired experience before each evaluation.

**Interpretation limits.** Single-attempt evaluation tests frozen experience. Practice receives graded feedback. Zero-shot, direct practice and prerequisite transfer have separate budgets.


[Source 1](https://arxiv.org/html/2612.25122) · [Source 2](https://arxiv.org/abs/2612.25122) · [Source 3](https://scalelab-evolve.github.io/roborsibench.github.io)

## NavMoments

[NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.25045) · 2026-12-15 · Six tasks cover more than ten thousand questions about recorded and simulated navigation.

Breaks navigation reasoning into local traversability, next-step planning and progress monitoring using recorded and simulated observations.

**Interpretation limits.** Answers evaluate temporal understanding. The benchmark does not measure closed-loop control.


[Source 1](https://arxiv.org/html/2612.25045v2) · [Source 2](https://arxiv.org/abs/2612.25045)

## Sage-DexMan

[Grounding Dexterous World Action Models in Physical Representations](https://arxiv.org/abs/2612.24998) · 2026-12-15 · Method and evaluation sections or original results tables

Connects video prediction to hand actions through three-dimensional point flow and kinematic representations of contact.

**Interpretation limits.** Simulated Bench2Dex results and real dexterous trials use separate tasks. Full success and stage completion differ on partially executed trajectories.


[Source 1](https://arxiv.org/html/2612.24998) · [Source 2](https://arxiv.org/abs/2612.24998) · [Source 3](https://sage-physicalai.github.io/sage-dexman.github.io/)

## RehearseBot

[RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation](https://arxiv.org/abs/2612.24939) · 2026-12-15 · Method and evaluation sections or original results tables

Reconstructs an observed scene in a sandbox and rehearses programs against explicit goal and safety checks before acting.

**Interpretation limits.** The task comparison samples four tasks each from RoboDojo and RoboLab. The ManiGuard safety measure requires both task completion and constraint satisfaction.


[Source 1](https://arxiv.org/html/2612.24939) · [Source 2](https://arxiv.org/abs/2612.24939)

## ReSET

[Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention](https://arxiv.org/abs/2612.24820) · 2026-12-15 · Method and evaluation sections or original results tables

Accumulates sequential evidence from action chunks to trigger robot-use agent recovery, resetting the statistic after short-lived anomalies.

**Interpretation limits.** The offline detector study covers seven frozen policy cohorts. The paired LIBERO-10 takeover experiment conditions on alarms and cannot establish unconditional success.


[Source 1](https://arxiv.org/html/2612.24820v3) · [Source 2](https://arxiv.org/html/2612.24820) · [Source 3](https://arxiv.org/abs/2612.24820)

## WeaveVLA

[WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?](https://arxiv.org/abs/2612.24678) · 2026-12-15 · Method and evaluation sections or original results tables

Generates low-rank adapters from the current instruction, images and state. All sampling steps within an action chunk share those adapters.

**Interpretation limits.** The backbone stays frozen. The four-activity BEHAVIOR-1K comparison separates complete tasks from partial goal progress. RoboTwin tests a different ablation.


[Source 1](https://arxiv.org/html/2612.24678) · [Source 2](https://arxiv.org/abs/2612.24678)

## Glancer

[Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents](https://arxiv.org/abs/2612.24607) · 2026-12-15 · Method and evaluation sections or original results tables

Uses a compact streaming visual judge to check for completion and execution errors while a slower planner handles decisions.

**Interpretation limits.** Offline question accuracy and closed-loop intervention effects measure different capabilities. The reported 29 ms is the time per check on the tested hardware.


[Source 1](https://arxiv.org/html/2612.24607) · [Source 2](https://arxiv.org/abs/2612.24607) · [Source 3](https://jackie-li-0228.github.io/glancer-page/)

## PHASE

[PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation](https://arxiv.org/abs/2612.24579) · 2026-12-15 · Method and evaluation sections or original results tables

Conditions the visual tokens of a manipulation policy on a history of observations without changing the host policy architecture.

**Interpretation limits.** RoboTwin uses clean demonstrations only. The LIBERO-ICL experiment supplies a single RGB demonstration and has a different information budget from memory-only control.

- **robotwin / PHASE-X-VLA · Clean**: 82.8 Success (%); Primary · History-conditioned policy · clean training; primary-table-checked; paper date 2026-12-15. Checked Table 2. 50 tasks with clean training demonstrations only. Test splits are separate. [Original results](https://arxiv.org/html/2612.24579)
- **robotwin / PHASE-X-VLA · Randomized**: 23.9 Success (%); Primary · History-conditioned policy · clean training; primary-table-checked; paper date 2026-12-15. Checked Table 2. 50 tasks with clean training demonstrations only. Test splits are separate. [Original results](https://arxiv.org/html/2612.24579)

[Source 1](https://arxiv.org/html/2612.24579) · [Source 2](https://arxiv.org/abs/2612.24579) · [Source 3](https://phase-policy.github.io/)

## Knowing Where to Go

[Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video](https://arxiv.org/abs/2612.24470) · 2026-12-15 · Method and evaluation sections or original results tables

Uses a prerecorded tour to infer target bearings and plan mobile manipulation in unfamiliar environments.

**Interpretation limits.** The agent has access to a prior tour. Object-placement fractions and complete task success have different denominators.


[Source 1](https://arxiv.org/html/2612.24470) · [Source 2](https://arxiv.org/abs/2612.24470) · [Source 3](https://pairlab.github.io/know-where-to-go)

## Realtime-VLA TURBO

[Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining](https://arxiv.org/abs/2612.24127) · 2026-12-15 · Method and evaluation sections or original results tables

Stabilizes exposure, adjusts action timing using demonstration speeds and follows timed waypoints with feedforward control without retraining the policy.

**Interpretation limits.** The 30-trial physical study reports elapsed time and success together. Speed relative to demonstrations and speed relative to nominal policy execution have different denominators.


[Source 1](https://arxiv.org/html/2612.24127) · [Source 2](https://arxiv.org/abs/2612.24127) · [Source 3](https://dexmal.github.io/realtime-vla-turbo/)

## DAWN

[Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation](https://arxiv.org/abs/2612.23828) · 2026-12-15 · Method and evaluation sections or original results tables

Distills predictive information from a world model into an action policy that can run without the video model at inference.

**Interpretation limits.** The RoboTwin evaluation covers ten jointly trained tasks in clean scenes. Latency was measured on one RTX 4090. The always-on world model is a separate ablation.

- **libero / DAWN**: 97.2 Success (%); Primary · DAWN · standard; primary-table-checked; paper date 2026-12-15. Checked Table I. Distilled policy without the world model at inference. Standard evaluation uses 50 episodes per task. [Original results](https://arxiv.org/html/2612.23828)
- **libero-plus / DAWN**: 78.7 Success (%); Primary · DAWN · perturbations; primary-table-checked; paper date 2026-12-15. Checked Table II. Distilled policy without the world model at inference. Standard evaluation uses 50 episodes per task. [Original results](https://arxiv.org/html/2612.23828)
- **robotwin / DAWN**: 71.3 Success (%); Primary · Joint training · ten tasks; primary-table-checked; paper date 2026-12-15. Checked Table III. One policy jointly trained across ten tasks. Clean test only. The always-on world model is a separate ablation. [Original results](https://arxiv.org/html/2612.23828)

[Source 1](https://arxiv.org/html/2612.23828) · [Source 2](https://arxiv.org/abs/2612.23828) · [Source 3](https://logosintelligencelab.github.io/DAWN/)

## Super Visual Mimic

[Super Visual Mimic: Learning Perceptive Humanoid Control in Hours](https://arxiv.org/abs/2612.23596) · 2026-12-15 · Method and evaluation sections or original results tables

Learns visually guided whole-body control from reference motions and local terrain information, allowing the controller to compose motions on new terrain.

**Interpretation limits.** The cross-simulator study evaluates transfer between physics engines. Its scores do not measure deployment reliability on physical hardware.


[Source 1](https://arxiv.org/html/2612.23596) · [Source 2](https://arxiv.org/abs/2612.23596) · [Source 3](https://supervisualmimic.github.io/)

## SkillGEM

[SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation](https://arxiv.org/abs/2612.25417) · 2026-12-15 · Method and evaluation sections or original results tables

Compares intended and observed garment motion to discover reusable unfolding instructions for the agent.

**Interpretation limits.** The transfer test covers seven unseen T-shirts. A public collection of skills alone cannot establish that the full robot runtime is available.


[Source 1](https://arxiv.org/html/2612.25417) · [Source 2](https://arxiv.org/abs/2612.25417) · [Source 3](https://whiteeurya.github.io/SkillGEM/)

## EgoTrack

[EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations](https://arxiv.org/abs/2612.25410) · 2026-12-15 · Method and evaluation sections or original results tables

Retargets human video and renders robot arms into the original view to pretrain joint video and motion prediction. Iterative tracking corrections support task adaptation.

**Interpretation limits.** The 308,000 rendered episodes are pretraining data. The hardware study compares intermediate process success and overall completion at a matched teleoperation budget.


[Source 1](https://arxiv.org/html/2612.25410) · [Source 2](https://arxiv.org/abs/2612.25410)

## AMiND

[Mind the Cache: Agentic KV Memory Control for World Action Models](https://arxiv.org/abs/2612.24836) · 2026-12-15 · Method and evaluation sections or original results tables

A reasoning agent selects keyframes, task progress and regions, then writes that information into the action expert’s native key and value memory before each action chunk.

**Interpretation limits.** RMBench and RoboTwin-MeM require different kinds of recall. Physical dual-arm tests use a separate protocol. The agent changes working memory at inference.

- **rmbench / AMiND**: 95.8 Success (%); Primary · Agent-selected memory; primary-table-checked; paper date 2026-12-15. Checked Table 1. Five tasks require one past observation and four require multiple observations or events. [Original results](https://arxiv.org/pdf/2612.24836)

[Source 1](https://arxiv.org/pdf/2612.24836) · [Source 2](https://arxiv.org/abs/2612.24836) · [Source 3](https://artificer-ai-lab.github.io/AMiND/)

## ARISE (Action Rehearsal)

[ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree](https://arxiv.org/abs/2612.24235) · 2026-12-15 · Method and evaluation sections or original results tables

Rehearses proposed actions before execution and revises a tree of stage checks that can transfer to another action source.

**Interpretation limits.** The base policy stays frozen. RoboTwin Hard covers 500 episodes and RoboDojo spans five dimensions. The physical Franka test of self-rehearsal uses only ten attempts.

- **robodojo / ARISE · InternW0-Δ**: 58.1 Success (%); Primary · Action rehearsal; primary-table-checked; paper date 2026-12-15. Checked Table I(b) and Section V-B. The frozen controller receives stage-specific rehearsal checks. This is a success rate. [Original results](https://arxiv.org/html/2612.24235)
- **robotwin / ARISE · π0.5**: 94.2 Success (%); Primary · Action rehearsal; primary-table-checked; paper date 2026-12-15. Checked Table I(a) and Section V-B. 50 tasks, 500 episodes with a frozen policy and rehearsal before execution. [Original results](https://arxiv.org/html/2612.24235)

[Source 1](https://arxiv.org/html/2612.24235) · [Source 2](https://arxiv.org/abs/2612.24235)

## SCALPEL

[SCALPEL: a SCoped Action-Level Patching and Evaluation Loop for Robot Code Policies](https://arxiv.org/abs/2612.23648) · 2026-12-15 · Method and evaluation sections or original results tables

Traces a failed action to a small section of controller code, restricts the patch to its intended context and checks affected behavior without updating model weights.

**Interpretation limits.** Table 1 measures complete task success and time per iteration in nine simulated settings. Faster checks do not establish safety on hardware.

- **libero / SCALPEL · HarnessPAI**: 98.8 Success (%); Primary · Scoped code patches · Spatial, Object and Goal; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of HarnessPAI. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **libero-pro / SCALPEL · HarnessPAI**: 97.9 Success (%); Primary · Scoped code patches · Object, Goal and Spatial under Swap and Task; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of HarnessPAI. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **robodojo / SCALPEL · HarnessPAI**: 58.8 Success (%); Primary · Scoped code patches · 42 simulated tasks; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of HarnessPAI. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **libero / SCALPEL · ASPIRE**: 98.6 Success (%); Primary · Scoped code patches · Spatial, Object and Goal; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of ASPIRE. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **libero-pro / SCALPEL · ASPIRE**: 98.7 Success (%); Primary · Scoped code patches · Object, Goal and Spatial under Swap and Task; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of ASPIRE. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **robodojo / SCALPEL · ASPIRE**: 41.8 Success (%); Primary · Scoped code patches · 42 simulated tasks; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of ASPIRE. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **libero / SCALPEL · COAP**: 99.4 Success (%); Primary · Scoped code patches · Spatial, Object and Goal; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of COAP. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **libero-pro / SCALPEL · COAP**: 98.9 Success (%); Primary · Scoped code patches · Object, Goal and Spatial under Swap and Task; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of COAP. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)
- **robodojo / SCALPEL · COAP**: 66.7 Success (%); Primary · Scoped code patches · 42 simulated tasks; primary-table-checked; paper date 2026-12-15. Checked Table 1. Complete-task success after scoped refinement of COAP. Average time per iteration is reported separately. [Original results](https://arxiv.org/html/2612.23648)

[Source 1](https://arxiv.org/html/2612.23648) · [Source 2](https://arxiv.org/abs/2612.23648)

## SynREACH

[SynREACH: A Synthetic Dataset and Benchmark for Embodiment-Conditioned Motion-Inducing Contactability](https://arxiv.org/abs/2612.24500) · 2026-12-15 · Method and evaluation under the conditions described in the primary study

Simulates contact to predict which regions of an object a specific robot can move and which body part can make that contact.

**Interpretation limits.** Four robot embodiments interact with 385 objects. Contact region overlap and body-part accuracy measure different predictions.


[Source 1](https://arxiv.org/html/2612.24500) · [Source 2](https://arxiv.org/abs/2612.24500)

## WMH

[When to Observe Again: Adaptive Execution Horizons for World Action Models](https://arxiv.org/abs/2612.24268) · 2026-12-15 · Method and evaluation on RoboTwin, RoboCasa

Uses relative attention to observed and imagined visual tokens to decide when a frozen controller should stop executing its current chunk and request a fresh observation.

**Interpretation limits.** The RoboTwin experiment uses 15 tasks and a 16-action prediction horizon. Physical success counts come from 60 attempts.

- **robotwin / WMH · Motus**: 89.22 Success (%); Primary · Adaptive observation timing; primary-table-checked; paper date 2026-12-15. Checked Table 1. Frozen policy with a 16-action horizon. The authors report a sample standard deviation of 0.69. [Original results](https://arxiv.org/html/2612.24268)

[Source 1](https://arxiv.org/html/2612.24268) · [Source 2](https://arxiv.org/abs/2612.24268)

## Embodied-AD

[Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition](https://arxiv.org/abs/2612.24290) · 2026-12-15 · Dataset construction and anomaly detection experiments · RoboIAD

Uses motion across views to gather evidence of defects that a single inspection image can hide.

**Interpretation limits.** The collection covers 64,896 images across 40 categories. Image counts do not represent independent robot trials.


[Source 1](https://arxiv.org/html/2612.24290) · [Source 2](https://arxiv.org/abs/2612.24290) · [Source 3](https://jam-cc.github.io/Embodied-AD/)

## CapabilityBench

[CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities](https://arxiv.org/abs/2612.23203) · 2026-12-14 · Method and evaluation sections or original results tables

Tests household agents in a persistent grid simulation where residents and objects continue to change between instructions.

**Interpretation limits.** The 23 scenarios span 34 episodes. A grid simulator isolates memory, adaptation and timing from physical contact and perception.


[Source 1](https://arxiv.org/html/2612.23203) · [Source 2](https://arxiv.org/abs/2612.23203)

## AtomHarness

[AtomHarness: Atomic-Level Harnessing for Efficient Robot-Use Agents](https://arxiv.org/abs/2612.22959) · 2026-12-14 · Method and evaluation sections or original results tables

Breaks a manipulation plan into short actions and assigns each to an analytic primitive or a learned controller.

**Interpretation limits.** The eight LIBERO-PRO columns use 100 episodes each. The RoboTwin result covers randomized conditions. Call counts depend on how often the planner intervenes.

- **libero-pro / AtomHarness**: 92 Success (%); Primary · Agent · eight perturbation columns; primary-table-checked; paper date 2026-12-14. Checked Table 1. Ten episodes per task. The harness allows eight planner calls and 9,000 environment steps. Provider errors trigger reruns. [Original results](https://arxiv.org/html/2612.22959)
- **robotwin / AtomHarness**: 62.6 Success (%); Primary · Agent · randomized scenes; primary-table-checked; paper date 2026-12-14. Checked Table 2. Ten scenes per task, 500 in total. Scanning and scripted motions consume the task step budget. No clean evaluation in this row. [Original results](https://arxiv.org/html/2612.22959)

[Source 1](https://arxiv.org/html/2612.22959v2) · [Source 2](https://arxiv.org/html/2612.22959) · [Source 3](https://arxiv.org/abs/2612.22959)

## SPAR

[Scaling Native Robot Use in Foundation Models from Pre-Training to Real-Time Deployment](https://arxiv.org/abs/2612.22941) · 2026-12-14 · Method and evaluation sections or original results tables

Converts robot trajectories into pose tokens, then trains a vision-language model with continual pretraining, mixed supervision and reinforcement learning that rewards new progress.

**Interpretation limits.** Fast and Think modes use different decoding budgets. Table 3 reports LIBERO performance. Table 7 uses separate dual-arm training. The 92 ms latency applies to single-arm control on one RTX 5090D.

- **libero / SPAR-9B · Fast**: 99.55 Success (%); Primary · Native control · Fast; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final 9B policy with zero reasoning tokens. Separate from the RoboDojo transfer checkpoints in Table 7. [Original results](https://arxiv.org/html/2612.22941)
- **libero-plus / SPAR-9B · Fast**: 89.64 Success (%); Primary · Native control · Fast; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final 9B policy with zero reasoning tokens. Separate from the RoboDojo transfer checkpoints in Table 7. [Original results](https://arxiv.org/html/2612.22941)
- **libero-pro / SPAR-9B · Fast**: 80.25 Success (%); Primary · Native control · Fast; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final 9B policy with zero reasoning tokens. Separate from the RoboDojo transfer checkpoints in Table 7. [Original results](https://arxiv.org/html/2612.22941)
- **libero / SPAR-9B · Think**: 99.15 Success (%); Primary · Native control · Think; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final 9B policy with explicit reasoning. Separate from the RoboDojo transfer checkpoints in Table 7. [Original results](https://arxiv.org/html/2612.22941)
- **libero-plus / SPAR-9B · Think**: 89.71 Success (%); Primary · Native control · Think; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final 9B policy with explicit reasoning. Separate from the RoboDojo transfer checkpoints in Table 7. [Original results](https://arxiv.org/html/2612.22941)
- **libero-pro / SPAR-9B · Think**: 78.11 Success (%); Primary · Native control · Think; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final 9B policy with explicit reasoning. Separate from the RoboDojo transfer checkpoints in Table 7. [Original results](https://arxiv.org/html/2612.22941)

[Source 1](https://arxiv.org/html/2612.22941v2) · [Source 2](https://arxiv.org/html/2612.22941) · [Source 3](https://arxiv.org/abs/2612.22941) · [Source 4](https://manyuan97.github.io/spar/)

## PRIORA

[PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation](https://arxiv.org/abs/2612.22936) · 2026-12-14 · Method and evaluation sections or original results tables

Lets a multimodal planner inspect, execute or revise trajectory proposals from a learned action model.

**Interpretation limits.** Full uses RGB-D and fingertip forces on 42 simulated tasks. RGB excludes depth and fingertip forces. The four-category mean excludes Open and measures success. Neither figure establishes an official submission.

- **robodojo / PRIORA-RGB**: 85.42 Success (%); Primary · Agent · RGB; primary-table-checked; paper date 2026-12-14. Checked Table 3. Excludes simulator depth and fingertip forces. GPT-6.3 Astra and WALL-OSS 1.0 Lite have fixed weights. This is binary success averaged across dimensions. [Original results](https://arxiv.org/html/2612.22936)
- **robodojo / PRIORA-Full**: 89.31 Success (%); Primary · Agent · Full; primary-table-checked; paper date 2026-12-14. Checked Table 3. Uses RGB-D and fingertip forces. The authors flag a rule difference. GPT-6.3 Astra and WALL-OSS 1.0 Lite have fixed weights. This is binary success averaged across dimensions. [Original results](https://arxiv.org/html/2612.22936)

[Source 1](https://arxiv.org/html/2612.22936) · [Source 2](https://arxiv.org/abs/2612.22936) · [Source 3](https://echo-nn.github.io/PRIORA/)

## Bayesian-RUA

[Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](https://arxiv.org/abs/2612.22791) · 2026-12-14 · Method and evaluation sections or original results tables

Tracks uncertainty about depth and grasp failures to decide when to request wrist views or explore alternative grasps.

**Interpretation limits.** Table 1 pairs episodes under separate observation conditions. Pooled degradation includes multiple failure regimes. Phase 2 adds interventions beyond the initial calibration.


[Source 1](https://arxiv.org/html/2612.22791) · [Source 2](https://arxiv.org/abs/2612.22791)

## LinkAgent 1.0

[LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution](https://arxiv.org/abs/2612.22771) · 2026-12-14 · Method and evaluation sections or original results tables

Connects multi-user conversation to a task graph that replans from visual feedback and resumes interrupted requests.

**Interpretation limits.** Dialogue tests and task execution use distinct metrics. Hotel reception and guided tours illustrate deployment without establishing a general manipulation success rate.


[Source 1](https://arxiv.org/html/2612.22771) · [Source 2](https://arxiv.org/abs/2612.22771)

## Uni-MapX

[Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents](https://arxiv.org/abs/2612.22483) · 2026-12-14 · Version 3, Tables 1, 4 and 5

Builds a shared metric point cloud from moving wrist cameras, tracks confidence and removes points contradicted by new observations.

**Interpretation limits.** Version 3 evaluates five valid layouts per task for both planners. Each has 230 episodes, with 229 identical layouts across planners. Version 2 used different sampling budgets.

- **robodojo / Uni-MapX · GPT-6.3 Astra · v2**: 91.02 Task progress score; Primary · Agent · RGB wrist mapping · v2; primary-table-checked; paper date 2026-12-14. Checked Table 1. Four non-Open categories. No depth sensor. Each episode starts with an empty map. The two planners have different sample sizes. [Original results](https://arxiv.org/html/2612.22483v2)
- **robodojo / Uni-MapX · Gemini 4 Neon · v2**: 77.17 Task progress score; Primary · Agent · RGB wrist mapping · v2; primary-table-checked; paper date 2026-12-14. Checked Table 1. Four non-Open categories. No depth sensor. Each episode starts with an empty map. The two planners have different sample sizes. [Original results](https://arxiv.org/html/2612.22483v2)
- **robodojo / Uni-MapX · GPT-6.3 Astra · v3**: 98.58 Task progress score; Primary · Agent · wrist RGB · v3; primary-table-checked; paper date 2026-12-14. Full success rate: 98.7%. Checked Tables 1 and 5. Four-category graded score and 230-episode pooled success. The planners share 229 identical layouts. The earlier version has different samples. [Original results](https://arxiv.org/html/2612.22483v3)
- **robodojo / Uni-MapX · Gemini 4 Neon · v3**: 92.36 Task progress score; Primary · Agent · wrist RGB · v3; primary-table-checked; paper date 2026-12-14. Full success rate: 86.1%. Checked Tables 1 and 5. Four-category graded score and 230-episode pooled success. The planners share 229 identical layouts. The earlier version has different samples. [Original results](https://arxiv.org/html/2612.22483v3)

[Source 1](https://arxiv.org/html/2612.22483) · [Source 2](https://arxiv.org/abs/2612.22483) · [Source 3](https://github.com/zhaolin-Sun-AI/Uni-MapX)

## Emerge-ICL

[Emerge-ICL: A Unified Interaction Context for Robot Use Agent System](https://arxiv.org/abs/2612.22199) · 2026-12-14 · Method and evaluation sections or original results tables

Combines past interaction outcomes with a projected robot path so a frozen agent can check a frozen policy before executing a chunk.

**Interpretation limits.** The paper calls the evaluated method RUA-ICL. RoboDojo progress and binary completion come from a small sample. LIBERO uses 2,000 episodes.

- **libero / Emerge-ICL · RUA-ICL**: 98.3 Success (%); Primary · Agent · proposal review; primary-table-checked; paper date 2026-12-14. Checked Table 2. Frozen agent and policy with interaction history and trajectory previews. The paper lists Goal before Spatial. [Original results](https://arxiv.org/html/2612.22199)
- **robodojo / Emerge-ICL · RUA-ICL**: 69.9 Task progress score; Primary · Agent · G1/P1; primary-table-checked; paper date 2026-12-14. Full success rate: 60%. Checked Tables 1 and 4. Five fixed initial states per task. 30 of 50 episodes reached full completion. The average gives equal weight to each task. [Original results](https://arxiv.org/html/2612.22199)

[Source 1](https://arxiv.org/html/2612.22199) · [Source 2](https://arxiv.org/abs/2612.22199)

## Emerge-Harness

[Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System](https://arxiv.org/abs/2612.22178) · 2026-12-14 · Method and evaluation sections or original results tables

Routes subtasks to specialized manipulation policies and uses execution feedback to adapt individual skills.

**Interpretation limits.** The paper labels the system Skill4Harness. Table 1 leaves the adapted original-suite cell blank. Keep its perturbation score separate from the unadapted policy.

- **libero-plus / Skill4Harness · with adaptation**: 92.5 Success (%); Primary · Specialized skills · with adaptation; primary-table-checked; paper date 2026-12-14. Checked Table 1. The Overall column covers perturbations. Only the unadapted row includes an original-suite measurement. [Original results](https://arxiv.org/html/2612.22178)
- **libero-plus / Skill4Harness · without adaptation**: 89.3 Success (%); Primary · Specialized skills · without adaptation; primary-table-checked; paper date 2026-12-14. Checked Table 1. The Overall column covers perturbations. Only the unadapted row includes an original-suite measurement. [Original results](https://arxiv.org/html/2612.22178)

[Source 1](https://arxiv.org/html/2612.22178) · [Source 2](https://arxiv.org/abs/2612.22178)

## Auto-Insert

[Auto-Insert: A Code-as-Policies Framework for Contact-Rich Manipulation](https://arxiv.org/abs/2612.22108) · 2026-12-14 · Method and evaluation sections or original results tables

Uses a coding agent to calibrate and revise executable contact routines from trial outcomes for rigid and flexible insertion.

**Interpretation limits.** The intervention edits programs. Each simulated condition uses one development session. Physical flower-ring stacking and USB insertion have separate development budgets.


[Source 1](https://arxiv.org/html/2612.22108) · [Source 2](https://arxiv.org/abs/2612.22108)

## Embodied-SafeWorld

[Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI](https://arxiv.org/abs/2612.21936) · 2026-12-14 · Method and evaluation sections or original results tables

Generates hazardous scenes to test how agents respond to human consequences of otherwise executable actions.

**Interpretation limits.** ESW-Vista measures generated behavior. ESW-Arena evaluates interactive actions. Separate refusal, attempt and commitment rates from task completion.


[Source 1](https://arxiv.org/html/2612.21936) · [Source 2](https://arxiv.org/abs/2612.21936)

## InSpatio-R2S2R

[InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930) · 2026-12-14 · Method and evaluation sections or original results tables

Reconstructs a robot workcell, generates demonstrations in simulation and transfers three different control approaches to a physical dual-arm robot.

**Interpretation limits.** Real pick-and-place trials vary objects, placements and lighting. The pipeline uses a privileged simulator planner. Several physical parameters come from assumed priors.


[Source 1](https://arxiv.org/html/2612.21930) · [Source 2](https://arxiv.org/abs/2612.21930) · [Source 3](https://r2s2r.inspatio.com)

## TurboRUA

[Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents](https://arxiv.org/abs/2612.21840) · 2026-12-14 · Method and evaluation sections or original results tables

Trains a compact vision-language model to predict actions directly using supervised examples and reinforcement learning with intermediate rewards.

**Interpretation limits.** Privileged simulator state supplies training rewards. The deployed model uses no external tools. The 280-episode Plus subset and paraphrase tests have separate denominators.

- **libero / TurboRUA · RL**: 74.7 Success (%); Primary · Tool-free 4B agent; primary-table-checked; paper date 2026-12-14. Checked Table 1. Final reinforcement learning checkpoint. Privileged feedback is used during training. Evaluation uses direct action generation. [Original results](https://arxiv.org/html/2612.21840)
- **libero-plus / TurboRUA · RL**: 68.9 Success (%); Primary · Tool-free 4B agent; primary-table-checked; paper date 2026-12-14. Checked Table 2. Final reinforcement learning checkpoint. Privileged feedback is used during training. Evaluation uses direct action generation. [Original results](https://arxiv.org/html/2612.21840)
- **libero-para / TurboRUA · RL**: 63.3 Success (%); Primary · Tool-free 4B agent; primary-table-checked; paper date 2026-12-14. Checked Table 3. Final reinforcement learning checkpoint. Privileged feedback is used during training. Evaluation uses direct action generation. [Original results](https://arxiv.org/html/2612.21840)

[Source 1](https://arxiv.org/html/2612.21840) · [Source 2](https://arxiv.org/abs/2612.21840) · [Source 3](https://littleor.github.io/TurboRUA/)

## AuxGeoWAM

[AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models](https://arxiv.org/abs/2612.21728) · 2026-12-14 · Method and evaluation sections or original results tables

Trains an auxiliary geometry denoiser with one-way attention. Geometry gradients shape visual features while action tokens cannot read the geometry targets.

**Interpretation limits.** The auxiliary path supplies supervision during training. The main RoboTwin comparison and clean-only transfer experiment use different data. The physical study also changes the backbone.

- **libero / AuxGeoWAM**: 99.25 Success (%); Primary · Auxiliary geometry during training; primary-table-checked; paper date 2026-12-14. Checked Table 2. No robot policy pretraining. The table lists Object and Goal before Spatial. The policy cannot read the auxiliary geometry tokens. [Original results](https://arxiv.org/html/2612.21728)
- **libero-plus / AuxGeoWAM**: 74.72 Success (%); Primary · Auxiliary geometry during training; primary-table-checked; paper date 2026-12-14. Checked Table 3. Unweighted mean across categories. The LIBERO checkpoint is evaluated without adaptation. [Original results](https://arxiv.org/html/2612.21728)
- **robotwin / AuxGeoWAM · main**: 93.17 Success (%); Primary · Main training · auxiliary geometry; primary-table-checked; paper date 2026-12-14. Checked Table 2. Benchmark demonstrations with simulator depth for training targets. The evaluation split names alone do not establish the training mixture. [Original results](https://arxiv.org/html/2612.21728)
- **robotwin / AuxGeoWAM · clean only**: 50.64 Success (%); Primary · Clean-only training · auxiliary geometry; primary-table-checked; paper date 2026-12-14. Checked Table 4. Training uses 50 clean demonstrations per task across 50 tasks. Evaluation uses 100 trials per task in each condition without adaptation. [Original results](https://arxiv.org/html/2612.21728)

[Source 1](https://arxiv.org/html/2612.21728) · [Source 2](https://arxiv.org/abs/2612.21728)

## DexMem

[DexMem: Powering Dexterity with Visual and Tactile Memory](https://arxiv.org/abs/2612.21537) · 2026-12-14 · Method and evaluation sections or original results tables

Tests how dexterous policies retain visual cues and contact events after occlusion. DexMemer uses memory to guide finger motion.

**Interpretation limits.** DexMemArena spans four simulated hands. Standard trials and trials with explicit memory text test different information budgets. Current touch and tactile history are separate inputs.


[Source 1](https://arxiv.org/html/2612.21537) · [Source 2](https://arxiv.org/abs/2612.21537)

## RoboWorld4D

[RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation](https://arxiv.org/abs/2612.23210) · 2026-12-14 · Method and evaluation sections or original results tables

Forecasts the changing geometry of manipulation scenes with a coherent four-dimensional representation for online robot guidance.

**Interpretation limits.** ManiSkill3 evaluates simulated success and consistency. The hardware study reports guidance at 10 Hz for the tested configuration.


[Source 1](https://arxiv.org/html/2612.23210) · [Source 2](https://arxiv.org/abs/2612.23210) · [Source 3](https://cnlintum.github.io/RoboWorld4D/)

## Spotlight-WAM

[Spotlight-WAM: Interaction Grounding for Few-Shot Robot Manipulation](https://arxiv.org/abs/2612.22905) · 2026-12-14 · Method and evaluation sections or original results tables

Uses signed distance to the interaction region to ground a world action model from a single demonstration per task.

**Interpretation limits.** The LIBERO study uses robot pretraining and 40 demonstrations. The point map with simulator masks and the estimated grounding variant have different access to scene geometry.

- **libero / Spotlight-WAM · mask**: 88 Success (%); Primary · One demonstration per task · mask; primary-table-checked; paper date 2026-12-14. Checked Table 1. Robot pretraining, 40 demonstrations and ten rollouts per task with point maps and simulator masks. [Original results](https://arxiv.org/html/2612.22905)
- **libero / Spotlight-WAM · estimated**: 85.2 Success (%); Primary · One demonstration per task · estimated; primary-table-checked; paper date 2026-12-14. Checked Table 1. Robot pretraining, 40 demonstrations and ten rollouts per task with estimated grounding. [Original results](https://arxiv.org/html/2612.22905)

[Source 1](https://arxiv.org/html/2612.22905) · [Source 2](https://arxiv.org/abs/2612.22905) · [Source 3](https://gtk-lab-sw.github.io/SpotlightWAM/)

## PCAT

[Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier](https://arxiv.org/abs/2612.21809) · 2026-12-14 · Method and evaluation sections or original results tables

Starts with a student policy rollout. A teacher repairs the trajectory and verifies replay before adding demonstrations to the next round of policy training.

**Interpretation limits.** The student acts alone on held-out randomized seeds. Two rounds add 15 teacher trajectories each. The average applies to the selected tasks.

- **robotwin / PCAT · round 2**: 29.7 Success (%); Primary · Teacher demonstrations; primary-table-checked; paper date 2026-12-14. Checked Table 1. Student alone after two rounds, each adding 15 teacher trajectories. Held-out seeds on move_can_pot, stamp_seal and rotate_qrcode. [Original results](https://arxiv.org/html/2612.21809)

[Source 1](https://arxiv.org/html/2612.21809) · [Source 2](https://arxiv.org/abs/2612.21809)

## AGenCode

[AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control](https://arxiv.org/abs/2612.20951) · 2026-12-13 · Method and evaluation sections or original results tables

Coding agents test candidate control scripts on training instances and revise them using execution feedback. The final controller is a fixed program that responds to observations.

**Interpretation limits.** All five tasks receive simulation tests. Only selected tasks have physical trials. The development budget and the cost of executing a fixed script are separate.


[Source 1](https://arxiv.org/html/2612.20951) · [Source 2](https://arxiv.org/abs/2612.20951)

## RTGR

[RTGR: Request, Teach, Ground, and Reuse for Agentic Robot Skill Learning through Kinesthetic Teaching](https://arxiv.org/abs/2612.20904) · 2026-12-13 · Method and evaluation sections or original results tables

Requests hands-on guidance for failed motion segments, grounds the taught movements in code and retrieves the skills for different objects and placements.

**Interpretation limits.** The physical study requires an available teacher. Transfer is measured separately from task completion after teaching.


[Source 1](https://arxiv.org/html/2612.20904) · [Source 2](https://arxiv.org/abs/2612.20904) · [Source 3](https://rtgr-robot.github.io/)

## APXInf-RACE

[APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution](https://arxiv.org/abs/2612.20788) · 2026-12-13 · Method and evaluation sections or original results tables

Learns when a small local model should hand a decision to a cloud model. Offline search produces routing rules for each task and the edge engine executes them during deployment.

**Interpretation limits.** The search and evaluation seeds differ. Fewer remote calls need not shorten total episode time. The physical latency study covers two tasks.

- **libero-pro / APXInf-RACE**: 86.8 Success (%); Primary · Edge and cloud routing · search before testing; primary-table-checked; paper date 2026-12-13. Checked Tables I and II. Search uses seed 0. Evaluation uses seed 1 with three repeats. Table II reports 3.73 cloud calls and 416 seconds per episode. [Original results](https://arxiv.org/html/2612.20788)
- **robotwin / APXInf-RACE**: 57 Success (%); Primary · Edge and cloud routing · search before testing; primary-table-checked; paper date 2026-12-13. Checked Tables I and II. The first seed is reserved for search and the next two for evaluation. The reported 0.68 cloud calls per episode refer to this workload. [Original results](https://arxiv.org/html/2612.20788)

[Source 1](https://arxiv.org/html/2612.20788) · [Source 2](https://arxiv.org/abs/2612.20788)

## Nav2Manip

[Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model](https://arxiv.org/abs/2612.20732) · 2026-12-13 · Method and evaluation sections or original results tables

Connects route following and grasping with asymmetric temporal memory. Historical observations inform current features while correlated action noise supports whole-body coordination.

**Interpretation limits.** Success requires avoiding violations. Fine and coarse instruction results each average four splits. The hardware demonstration is separate from the simulated protocol.

- **nav2manip / Nav2Manip · Fine**: 45.6 Violation-free success (%); Primary · Navigation to grasp · fine instructions; primary-table-checked; paper date 2026-12-13. Checked Table 1. Average across seen and unseen scenes under short and long routes. Success requires satisfying the task without violations. [Original results](https://arxiv.org/html/2612.20732)
- **nav2manip / Nav2Manip · Coarse**: 38.5 Violation-free success (%); Primary · Navigation to grasp · coarse instructions; primary-table-checked; paper date 2026-12-13. Checked Table 1. Average across seen and unseen scenes under short and long routes. Success requires satisfying the task without violations. [Original results](https://arxiv.org/html/2612.20732)

[Source 1](https://arxiv.org/html/2612.20732) · [Source 2](https://arxiv.org/abs/2612.20732) · [Source 3](https://pku-epic.github.io/Nav2Manip-Web/)

## Nav-RUA

[Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks](https://arxiv.org/abs/2612.20497) · 2026-12-13 · Method and evaluation sections or original results tables

Uses a frozen model and navigation tools to build a persistent scene atlas. Geometry and semantic evidence can be reloaded across tasks in the same environment.

**Interpretation limits.** The controlled instruction and object search studies use separate 100-episode samples. The sequential atlas experiment changes the time budget and cannot isolate the effect of memory.


[Source 1](https://arxiv.org/html/2612.20497) · [Source 2](https://arxiv.org/abs/2612.20497)

## MemoryDP

[MemoryDP: Memory-Augmented Causal Diffusion Policy for State-Ambiguous Manipulation](https://arxiv.org/abs/2612.20459) · 2026-12-13 · Method and evaluation sections or original results tables

Uses memory tokens and a prefix of past actions to distinguish repeated observations that require different next moves.

**Interpretation limits.** Table I evaluates only five RMBench tasks. The four SABench tasks have distinct clean and randomized evaluations.

- **rmbench / MemoryDP3**: 80 Success (%); Primary · History disambiguation · clean; primary-table-checked; paper date 2026-12-13. Checked Table I. Point-cloud variant. The five-task RMBench subset and the four clean SABench tasks have separate averages. [Original results](https://arxiv.org/html/2612.20459)
- **sabench / MemoryDP3**: 96.8 Success (%); Primary · History disambiguation · clean; primary-table-checked; paper date 2026-12-13. Checked Table I. Point-cloud variant. The five-task RMBench subset and the four clean SABench tasks have separate averages. [Original results](https://arxiv.org/html/2612.20459)
- **sabench / MemoryDP3 · randomized**: 64 Success (%); Primary · History disambiguation · randomized; primary-table-checked; paper date 2026-12-13. Checked Table I. The row marked (r) tests the randomized configuration. The clean score uses the same four task names. [Original results](https://arxiv.org/html/2612.20459)

[Source 1](https://arxiv.org/html/2612.20459) · [Source 2](https://arxiv.org/abs/2612.20459) · [Source 3](https://memorydp.github.io/)

## DuplexWAM

[DuplexWAM: Memory Deserves Its Own Expert in World Action Models](https://arxiv.org/abs/2612.20826) · 2026-12-13 · Method and evaluation sections or original results tables

Separates current-window video denoising from a dedicated memory transformer that encodes earlier observations for control.

**Interpretation limits.** RMBench uses 50 demonstrations per task. Its simulated comparison and the physical trials have different task sets.


[Source 1](https://arxiv.org/html/2612.20826) · [Source 2](https://arxiv.org/abs/2612.20826) · [Source 3](https://duplex-wam.github.io/)

## I-WAM

[I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens](https://arxiv.org/abs/2612.21000) · 2026-12-13 · Method and evaluation sections or original results tables

Supervises interaction and progress tokens with paired human and robot examples so a video can specify an unfamiliar manipulation without test-time weight updates.

**Interpretation limits.** The study uses 4,400 paired examples. Recorded human prompts on unseen simulator tasks and ten unseen hardware tasks provide separate transfer tests.


[Source 1](https://arxiv.org/html/2612.21000) · [Source 2](https://arxiv.org/abs/2612.21000)

## R²-WAM

[R²-WAM: Functional Reuse and Refinement of Historical Adaptations for WAMs](https://arxiv.org/abs/2612.20948) · 2026-12-13 · Method and evaluation sections or original results tables

Adapts a world action model by selecting and refining historical adapters for the new task under a limited demonstration budget.

**Interpretation limits.** The task-weighted adaptation comparison covers 35 tasks. The separate robot study uses 30 demonstrations. Neither experiment yields a standard four-suite result.


[Source 1](https://arxiv.org/html/2612.20948) · [Source 2](https://arxiv.org/abs/2612.20948)

## XRZero-G1

[XRZero-G1: Cross-Embodiment Whole-Body Loco-Manipulation from Robot-Free Data](https://raw.githubusercontent.com/X-Square-Robot/XRZero-G1/main/docs/XRZero-G1-Technical-Report.pdf) · 2026-12-13 · Capture calibration, tactile transfer and whole-body trials on QUANTA X1 Pro in Section 6.4 and Figure 11.

Uses head and gripper tracking to collect mobile manipulation demonstrations. A relative control interface transfers them to robots and lets people record corrections to deployment failures by hand.

**Interpretation limits.** The report covers 18 physical tasks and 740 trials. On the eight mobile tasks, replacing 5% of the nominal training data with handheld recoveries changes mean success from 53.75% to 63.75% at fixed budget. Each policy gets ten attempts per task.


[Source 1](https://raw.githubusercontent.com/X-Square-Robot/XRZero-G1/main/docs/XRZero-G1-Technical-Report.pdf) · [Source 2](https://github.com/X-Square-Robot/XRZero-G1)

## Self-Shot

[Self-Shot In-Context Learning for Robot-Use Agents](https://arxiv.org/abs/2612.20074) · 2026-12-12 · Method and evaluation sections or original results tables

Builds an in-context demonstration during deployment. A review step checks before-and-after images and keeps successful gripper interactions with their actions for later episodes.

**Interpretation limits.** Each stream starts empty and carries experience across episodes. The 42-task progress score includes Open. One-shot expert demonstrations are available only for a 34-task subset.

- **robodojo / Self-Shot**: 53.82 Task progress score; Primary · Self-generated context · all tasks; primary-table-checked; paper date 2026-12-12. Checked Table 2. GPT-6.2 Astra at medium reasoning effort. Starts with empty context, then reuses experience. The 34-task expert-data comparison is a different subset. [Original results](https://arxiv.org/html/2612.20074)

[Source 1](https://arxiv.org/html/2612.20074) · [Source 2](https://arxiv.org/abs/2612.20074) · [Source 3](https://ai-nuts.github.io/self-shot/)

## DemoEvo

[DemoEvo: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills](https://arxiv.org/abs/2612.19550) · 2026-12-12 · Method and evaluation sections or original results tables

Starts from one demonstration and edits a program in simulation, first with privileged poses and then with camera observations. A separate step distills the edits into reusable instructions.

**Interpretation limits.** The transfer study uses two target words. Results for offline programs and online agents with distilled skills have different execution budgets.


[Source 1](https://arxiv.org/html/2612.19550) · [Source 2](https://arxiv.org/abs/2612.19550) · [Source 3](https://xinchen-stars.github.io/demoevo-website/)

## CurrentDojo

[Tabletop Benchmarks Hide the Gap: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands](https://arxiv.org/abs/2612.19531) · 2026-12-12 · Method and evaluation sections or original results tables

Tests how language models coordinate viewpoint changes, walking, reaching and finger contact across four physical platforms.

**Interpretation limits.** The benchmark averages task progress and full completion separately. Platform-specific tasks have different degrees of freedom and locomotion capabilities.


[Source 1](https://arxiv.org/html/2612.19531) · [Source 2](https://arxiv.org/abs/2612.19531) · [Source 3](https://current-robotics.com/currentdojo)

## RAS-WAM

[Fast Inference, Better Generalization: Region-Aware Supervision for World Action Models](https://arxiv.org/abs/2612.18449) · 2026-12-11 · Method and evaluation sections or original results tables

Weights future video supervision by task region during training. At deployment the controller uses the Fast-WAM action path without region masks or future video generation.

**Interpretation limits.** Table 1 separates pooled success from a category mean. Table 2 tests only five RoboTwin tasks with unseen instructions. Video fidelity and control success can move in different directions.

- **libero-plus / RAS-WAM**: 58.67 Success (%); Primary · Region-weighted supervision · pooled perturbation trials; primary-table-checked; paper date 2026-12-11. Checked Table 1. At weight 0.75 the pooled success is 58.67%. The equally weighted category mean is 60.16%. Fast-WAM under the same recipe reports 50.25% pooled. No future video generation at deployment. [Original results](https://arxiv.org/html/2612.18449)
- **robotwin / RAS-WAM**: 86.6 Success (%); Primary · Five randomized tasks · unseen instructions; primary-table-checked; paper date 2026-12-11. Checked Table 2. Each task uses 500 randomized training demonstrations. The five task rates are 65, 88, 95, 96 and 89 percent in paper order. Fast-WAM averages 82.20% on this subset. No full-suite comparison. [Original results](https://arxiv.org/html/2612.18449)

[Source 1](https://arxiv.org/html/2612.18449) · [Source 2](https://arxiv.org/abs/2612.18449)

## AL-PPO

[Active Listening: Learning to Move for Embodied Target Speech Extraction](https://arxiv.org/abs/2612.18140) · 2026-12-11 · Method and evaluation sections or original results tables

Learns to reposition a microphone array from recent audio and beamformer observations to isolate a target speaker. Motion changes the sound captured at the next step.

**Interpretation limits.** The 3,000 simulated test episodes vary reverberation. The additional interferer test measures separation and collisions, leaving transfer to physical rooms open.


[Source 1](https://arxiv.org/html/2612.18140) · [Source 2](https://arxiv.org/abs/2612.18140)

## Bri4Dge

[Bri4Dge: Bridging Agent Reasoning with World Model Prediction through 4D Point Steering](https://arxiv.org/abs/2612.19475) · 2026-12-11 · Method and evaluation sections or original results tables

Generates video and point trajectories together. A reasoning agent edits predicted points before regeneration, and the controller decodes actions from the resulting trajectory representation.

**Interpretation limits.** Anticipating an error before execution depends on the world model. Stage completion and closed-loop task success have different denominators.


[Source 1](https://arxiv.org/html/2612.19475) · [Source 2](https://arxiv.org/abs/2612.19475) · [Source 3](https://lol-png.github.io/bri4dge/)

## PLAMI

[PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](https://arxiv.org/abs/2612.19034) · 2026-12-11 · Method and evaluation sections or original results tables

Delegates subtasks to a frozen controller. A monitoring agent reviews structured execution reports and visual summaries to decide whether to retry or intervene directly.

**Interpretation limits.** Success and intervention cost depend on the available control tools. RoboCasa365 and RoboVoLo results are separate from the physical UR5 experiments.


[Source 1](https://arxiv.org/html/2612.19034) · [Source 2](https://arxiv.org/abs/2612.19034) · [Source 3](https://www.di.ens.fr/willow/research/plami/)

## Visual Thought Action

[Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.19032) · 2026-12-11 · Method and evaluation sections or original results tables

Generates a visual plan and compresses it into action-conditioned memory through inverse dynamics. A faster controller reuses the plan during feedback control.

**Interpretation limits.** RoboDojo-Open averages eight tasks. The clean-only RoboTwin training protocol measures generalization to randomized scenes. Hardware tests use separate conditions.

- **robotwin / Visual Thought Action**: 85.08 Success (%); Primary · Clean-only training · visual planning; primary-table-checked; paper date 2026-12-11. C2C 86.36%, C2R 83.8%. Checked Table II. Clean demonstrations only. The clean and randomized success rates differ by 2.56 percentage points. [Original results](https://arxiv.org/html/2612.19032)

[Source 1](https://arxiv.org/html/2612.19032) · [Source 2](https://arxiv.org/abs/2612.19032) · [Source 3](https://visual-thought-action-model.github.io/)

## Thinker-RSI

[Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668) · 2026-12-11 · Method and evaluation sections or original results tables

Combines a reasoning agent, a skill library and a real-time controller. Harness updates retrieve past evidence and revise recovery guidance. Policy updates train on verified action segments and observed outcomes.

**Interpretation limits.** The ten-task color and depth review and the two-task self-improvement study use different samples. Walker C1 hardware results have their own protocol. The two-task success rate cannot represent the full RoboDojo board.

- **robodojo / Thinker-RSI · base**: 45 Success (%); Primary · Forecast review · ten tasks; primary-table-checked; paper date 2026-12-11. Checked Table 1. Color and depth forecasts for trajectory review. Reports 45 successes in 100 trials. This is a study subset. [Original results](https://arxiv.org/html/2612.18668)
- **robodojo / Thinker-RSI · both updates**: 90 Success (%); Primary · Memory and policy improvement · two tasks; primary-table-checked; paper date 2026-12-11. Checked Table 2. 18 successes in 20 trials on stacking bowls and pouring balls into a vase. The color and depth baseline reaches 60% and harness updates alone reach 80% on these same two tasks. [Original results](https://arxiv.org/html/2612.18668)

[Source 1](https://arxiv.org/html/2612.18668v4) · [Source 2](https://arxiv.org/html/2612.18668) · [Source 3](https://arxiv.org/abs/2612.18668) · [Source 4](https://thinkercosmos.ubtrobot.com/thinker-rsi)

## Lento 1.0

[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](https://arxiv.org/abs/2612.18627) · 2026-12-11 · Method and evaluation sections or original results tables

Trains a compact robot-use agent to generate executable commands through a small interface for grounding, action and feedback. The runtime limits visual history and monitors the ongoing motion.

**Interpretation limits.** The ten simulation splits use different metrics. LIBERO and RoboTwin appear in training. LIBERO-Pro is held out. The reported physical latency excludes network time.

- **libero / Lento 1.0**: 84.87 Success (%); Primary · Minimal interface · three seeds; primary-table-checked; paper date 2026-12-11. Checked Table 1 and Table 9. Agent trained on executable cells. The training mixture includes LIBERO-130 and RoboTwin. The table reports aggregate success without a four-suite breakdown or an official rank. [Original results](https://arxiv.org/html/2612.18627)
- **libero-pro / Lento 1.0**: 76.67 Success (%); Primary · Minimal interface · three seeds; primary-table-checked; paper date 2026-12-11. Checked Table 1 and Table 9. Agent trained on executable cells. The training mixture includes LIBERO-130 and RoboTwin. The table reports aggregate success without a four-suite breakdown or an official rank. [Original results](https://arxiv.org/html/2612.18627)
- **robotwin / Lento 1.0**: 64 Success (%); Primary · Minimal interface · three seeds; primary-table-checked; paper date 2026-12-11. Checked Table 1 and Table 9. Agent trained on executable cells. The training mixture includes LIBERO-130 and RoboTwin. The table reports aggregate success without a four-suite breakdown or an official rank. [Original results](https://arxiv.org/html/2612.18627)

[Source 1](https://arxiv.org/html/2612.18627) · [Source 2](https://arxiv.org/abs/2612.18627) · [Source 3](https://lento-1.github.io/)

## EmbodiChain

[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550) · 2026-12-11 · Method and evaluation sections or original results tables

Combines scene reconstruction, generative task construction, simulation and model training in one platform. The report measures scene coverage, simulation costs and transfer separately.

**Interpretation limits.** The startup comparison retains caches and uses one launch per configuration. Throughput, scene construction coverage and robot task completion measure different stages.


[Source 1](https://arxiv.org/html/2612.18550v2) · [Source 2](https://arxiv.org/html/2612.18550) · [Source 3](https://arxiv.org/abs/2612.18550)

## SHADOW

[SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients](https://arxiv.org/abs/2612.18505) · 2026-12-11 · Method and evaluation sections or original results tables

Uses contact and terrain guidance to train whole-body motion tracking. A student controller reads onboard depth images during physical locomotion.

**Interpretation limits.** The physical demonstration uses a Unitree G1. Simulated tracking errors and push recovery trials do not directly measure field reliability.


[Source 1](https://arxiv.org/html/2612.18505v2) · [Source 2](https://arxiv.org/html/2612.18505) · [Source 3](https://arxiv.org/abs/2612.18505)

## WorldMemory

[WorldMemory: Unifying Recall and Prediction in World Action Models](https://arxiv.org/abs/2612.18403) · 2026-12-11 · Method and evaluation sections or original results tables

Uses a recurrent visual diffusion transformer to predict future observations and reconstruct selected past clips. Both objectives train the memory used for action selection.

**Interpretation limits.** RMBench uses joint training on nine tasks. RoboMemArena uses a separate 26-task policy and a larger demonstration budget. Physical trials follow another protocol.

- **rmbench / WorldMemory · with memory pretraining**: 86.67 Success (%); Primary · Joint nine-task training · memory pretraining ablation; primary-table-checked; paper date 2026-12-11. Checked Table 1. One policy jointly trained on 50 demonstrations per task. Keep per-task baselines and physical trials separate. [Original results](https://arxiv.org/html/2612.18403)
- **rmbench / WorldMemory · without memory pretraining**: 85.22 Success (%); Primary · Joint nine-task training · memory pretraining ablation; primary-table-checked; paper date 2026-12-11. Checked Table 1. One policy jointly trained on 50 demonstrations per task. Keep per-task baselines and physical trials separate. [Original results](https://arxiv.org/html/2612.18403)

[Source 1](https://arxiv.org/html/2612.18403) · [Source 2](https://arxiv.org/abs/2612.18403) · [Source 3](https://liujiahao2077.github.io/WorldMemory.github.io/)

## Σ-0

[Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration](https://arxiv.org/abs/2612.18396) · 2026-12-11 · Method and evaluation sections or original results tables

Translates human and robot demonstrations into achieved body, wrist and fingertip geometry. Whole-body tracking converts these common targets into movements on the deployment robot.

**Interpretation limits.** The study includes a first-stage result for a longer sorting sequence. It cannot establish completion of the entire sequence.


[Source 1](https://arxiv.org/html/2612.18396) · [Source 2](https://arxiv.org/abs/2612.18396) · [Source 3](https://shengyin1224.github.io/sigma0-humanoid/)

## Sound2Place

[Sound2Place: Learning Gentle and Stable Robotic Placement from Contact Audio Rewards](https://arxiv.org/abs/2612.18391) · 2026-12-11 · Method and evaluation sections or original results tables

Uses audio as feedback on object contact and trains placement behavior to reduce impact while keeping the object stable.

**Interpretation limits.** The physical trials use an audio criterion across four object categories. The simulation study also checks outcomes using an independent physics criterion.


[Source 1](https://arxiv.org/html/2612.18391) · [Source 2](https://arxiv.org/abs/2612.18391) · [Source 3](https://sound2place.github.io/Sound2Place)

## MiroHand

[MiroHand: A Unified Multimodal Model for Egocentric Hand Reconstruction](https://arxiv.org/abs/2612.18207) · 2026-12-11 · Method and evaluation sections or original results tables

Combines image, depth and camera geometry to recover metric hand meshes from first-person recordings. The model separates camera-space reconstruction from world-space placement.

**Interpretation limits.** Table 1 distinguishes camera and world errors. The initial checkpoint and the camera pose estimation variant have different outputs. Robot retargeting examples do not measure task success.


[Source 1](https://arxiv.org/html/2612.18207) · [Source 2](https://arxiv.org/abs/2612.18207) · [Source 3](https://mirod.ai/en/blog/mirohand-1-0)

## CoGrow

[CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks](https://arxiv.org/abs/2612.18192) · 2026-12-11 · Method and evaluation sections or original results tables

Uses execution feedback to find weak steps in long tasks. The planner revises executable instructions while affected controllers learn the skills those steps require.

**Interpretation limits.** The available skills differ across environments. Reorganizing pretrained skills and training new controllers are distinct interventions.


[Source 1](https://arxiv.org/html/2612.18192) · [Source 2](https://arxiv.org/abs/2612.18192)

## VENOM

[VENOM: A Persistent Embodied Agent with Continuous Presence, Multi-Horizon Tasks, and Evidence-Preserving Memory](https://arxiv.org/abs/2612.18131) · 2026-12-11 · Method and evaluation sections or original results tables

Coordinates continuous perception, dialogue, task deadlines and memory through shared state. Event subscriptions let components respond at different rates.

**Interpretation limits.** The evaluation protocol tracks fulfillment, historical evidence and truthful reporting separately. A proposed scoring protocol does not establish a physical manipulation success rate.


[Source 1](https://arxiv.org/html/2612.18131) · [Source 2](https://arxiv.org/abs/2612.18131)

## GLA

[A Generalist via Latent Actions for Real-World Robot Manipulation](https://arxiv.org/abs/2612.18079) · 2026-12-11 · Method and evaluation sections or original results tables

Infers latent actions from heterogeneous videos and uses them alongside robot action prediction for pretraining. The action-labeled data and video streams provide different supervision.

**Interpretation limits.** LIBERO uses joint training on four suites with more trials for Long. Plus and Para reuse the checkpoint without adaptation. The zero-shot evaluations use other environments.

- **libero / GLA**: 99.2 Success (%); Primary · Joint four-suite fine-tuning · unequal episode counts; primary-table-checked; paper date 2026-12-11. Checked Table 2 and simulation setup. One policy trained jointly for 30,000 steps. The authors specify 20 episodes per task on the first three suites and 50 on Long. Keep their reported cells and average. [Original results](https://arxiv.org/html/2612.18079)
- **libero-plus / GLA**: 92.9 Success (%); Primary · Unadapted transfer · seven factors; primary-table-checked; paper date 2026-12-11. Checked Table 4 and evaluation setup. Reuses the standard LIBERO checkpoint. The episode count differs from the 10,030 trials reported by other studies. [Original results](https://arxiv.org/html/2612.18079)
- **libero-para / GLA**: 85 Success (%); Primary · Unadapted transfer · paraphrases; primary-table-checked; paper date 2026-12-11. Checked Table 1 and evaluation setup. Maximum 300 steps per episode using the standard LIBERO checkpoint with no further training. [Original results](https://arxiv.org/html/2612.18079)

[Source 1](https://arxiv.org/html/2612.18079) · [Source 2](https://arxiv.org/abs/2612.18079)

## DexGS

[DexGS: Learning Dynamic Dexterous Grasping via Large-Scale Reverse Trajectory Pre-Training](https://arxiv.org/abs/2612.18062) · 2026-12-11 · Method and evaluation sections or original results tables

Learns dynamic grasp trajectories by reversing synthesized motions and adapts a goal-free controller for tabletop picking and human handovers.

**Interpretation limits.** Physical transfer follows fine-tuning on the full RealDex set. The public implementation verified here covers reverse trajectory generation.


[Source 1](https://arxiv.org/html/2612.18062) · [Source 2](https://arxiv.org/abs/2612.18062)

## RePract

[Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice](https://arxiv.org/abs/2612.18043) · 2026-12-11 · Method and evaluation sections or original results tables

Selects simulation models that reproduce observed failures and perturbs initial layouts to collect recovery states for repeated practice.

**Interpretation limits.** The six-task transfer study moves from Isaac Sim to MuJoCo. The hardware experiments report smaller per-task trial counts.


[Source 1](https://arxiv.org/html/2612.18043) · [Source 2](https://arxiv.org/abs/2612.18043) · [Source 3](https://repract.github.io/)

## ReCaP

[ReCaP: Resumable Code as Policy with On-Demand LLM Recovery](https://arxiv.org/abs/2612.17848) · 2026-12-11 · Method and evaluation sections or original results tables

Compiles routine robot behavior into resumable programs. A runtime monitor calls a recovery agent when a disturbance interrupts execution.

**Interpretation limits.** The taxonomy covers 38 single-event disturbances. Repeated deployment amortizes initial synthesis costs. Simultaneous faults are outside this comparison.


[Source 1](https://arxiv.org/html/2612.17848) · [Source 2](https://arxiv.org/abs/2612.17848)

## Weight-Space Programming

[Sim-to-Real Policy Repair using Weight-Space Programming](https://arxiv.org/abs/2612.17806) · 2026-12-11 · Method and evaluation sections or original results tables

Uses logged training and deployment rollouts to guide a language model that edits controller parameters to compensate for deployment shifts.

**Interpretation limits.** The comparison fixes the available rollout budget across repairs. The 16 simulated shifts and the physical Spot tasks have distinct success criteria.


[Source 1](https://arxiv.org/html/2612.17806) · [Source 2](https://arxiv.org/abs/2612.17806)

## iKUN

[One More Look and It'll Explode: LLM-Controlled Robots Lose Reachable Goals Before They Look Again](https://arxiv.org/abs/2612.18240) · 2026-12-11 · Method and evaluation under the conditions described in the primary study

Enumerates continuations from saved simulator states to detect the first irreversible action and uses a gate to screen the initial command.

**Interpretation limits.** The recoverability certificate depends on exhaustive search in a finite setting. The two-call comparison uses 189 decisions.


[Source 1](https://arxiv.org/html/2612.18240) · [Source 2](https://arxiv.org/abs/2612.18240)

## EgoReal2Sim

[EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation](https://arxiv.org/abs/2612.18100) · 2026-12-11 · Method and evaluation on ARCTIC, H2O, EgoPressure

Reconstructs hand-object interactions from first-person recordings and simulates variations to generate force supervision for new manipulation examples.

**Interpretation limits.** The authors test held-out participants. The comparison with pressure pads concerns force on carried frames and has a narrower scope than the generative task study.


[Source 1](https://arxiv.org/html/2612.18100) · [Source 2](https://arxiv.org/abs/2612.18100)

## GAS

[Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations](https://arxiv.org/abs/2612.17334) · 2026-12-10 · Official abstract and bibliographic record

Learns the gap between observed finger positions and joint commands from teleoperation, then samples residuals to label kinematic demonstrations.

**Interpretation limits.** Relabeling uses past and future observations. Hardware evaluation includes insertion, cap twisting and folding.


[Source 1](https://arxiv.org/abs/2612.17334)

## PhysHow

[PhysHow: Grounding Procedural Knowledge into Physical Experience](https://arxiv.org/abs/2612.17324) · 2026-12-10 · Official abstract and bibliographic record

Grounds written procedures in simulated physical experience that can guide an agent or supply demonstrations for training a policy.

**Interpretation limits.** The real tube-insertion example includes five trials per condition. Its small sample limits conclusions about general deployment.


[Source 1](https://arxiv.org/abs/2612.17324)

## CanonMimic

[CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317) · 2026-12-10 · Official abstract and bibliographic record

Maps different humanoid bodies into canonical coordinates and uses differentiable world-model training across randomized morphologies.

**Interpretation limits.** The reported 94.4% tracking result covers 16 unseen humanoids. Physical transfer is not established by the reviewed abstract.


[Source 1](https://arxiv.org/abs/2612.17317)

## WarpGeo-VLA

[Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206) · 2026-12-10 · Version 2 method and experimental sections

Predicts future scene geometry from color observations and uses it to refine navigation actions for an aerial robot.

**Interpretation limits.** Navigation success and path agreement measure different properties. Results are specific to the evaluated aerial navigation suites.


[Source 1](https://arxiv.org/html/2612.17206) · [Source 2](https://arxiv.org/abs/2612.17206)

## PyRUA-Coder 1.0

[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172) · 2026-12-10 · Method and evaluation sections or original results tables

Encodes motion, function calls and memory in executable code with short semantic annotations. The agent learns from distilled examples and reinforcement learning in simulation.

**Interpretation limits.** RoboTwin uses an unseen robot and engine with five infeasible seeds removed. The unseen physical Franka test includes a separate external goal-image condition.

- **robotwin / PyRUA-Coder 1.0**: 57.1 Success (%); Primary · Zero-shot robot-use agent on an unseen robot; primary-table-checked; paper date 2026-12-10. Checked Tables 3 and 5. No RoboTwin adaptation. Five seeds per Aloha-AgileX task yielded 245 valid episodes after five expert-feasibility exclusions. Baseline policies from other work used different budgets. [Original results](https://arxiv.org/html/2612.17172)

[Source 1](https://arxiv.org/html/2612.17172) · [Source 2](https://arxiv.org/abs/2612.17172) · [Source 3](https://dagroup-pku.github.io/PyRUA-Lean/coder/)

## TouchMeter

[TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events](https://arxiv.org/abs/2612.17163) · 2026-12-10 · Official abstract and bibliographic record

Trains reward models to recognize physical contact events and studies when optical tactile signals help distinguish subtle manipulation outcomes.

**Interpretation limits.** Color-only inference and tactile-assisted variants have different inputs. Reward ranking and downstream policy improvement use different metrics.


[Source 1](https://arxiv.org/abs/2612.17163)

## WM4VLA

[Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132) · 2026-12-10 · Method and evaluation sections or original results tables

Forecasts the visual observation at the start of the next action chunk while the robot executes its current commands. The policy plans from this forecast.

**Interpretation limits.** Inference includes the world model. Its latency extends the necessary forecast horizon. Simulated tasks and physical conveyor picking are evaluated separately.


[Source 1](https://arxiv.org/html/2612.17132) · [Source 2](https://arxiv.org/abs/2612.17132)

## L2M-RC

[L2M-RC: Calibration-Free Language-to-Motion Control under Hardware Variation via Residual Reinforcement Learning](https://arxiv.org/abs/2612.17077) · 2026-12-10 · Official abstract and bibliographic record

Parses natural language into motion commands and learns residual wheel-speed corrections from onboard observations across differing robot geometries.

**Interpretation limits.** The study separates command parsing accuracy from trajectory error on differential-drive hardware variants.


[Source 1](https://arxiv.org/abs/2612.17077)

## OpenSauce

[From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072) · 2026-12-10 · Version 2 method and experimental sections

Distills local robot development experience into reusable written skills and keeps platform-specific operations in separate interfaces.

**Interpretation limits.** Transfers across eight simulators and two physical embodiments involve adapting explicit skills. The receiving agent does not retrain model weights.


[Source 1](https://arxiv.org/html/2612.17072) · [Source 2](https://arxiv.org/abs/2612.17072)

## Re-noise-and-label

[Diagnose Before You Distill: Few-Step World-Action Models Without Training](https://arxiv.org/abs/2612.17052) · 2026-12-10 · Method and evaluation sections or original results tables

Corrects the noise level and conditioning label of predicted video latents before action generation to reduce inference steps without retraining.

**Interpretation limits.** The LingBot-VA study separates matched clean and randomized episodes from additional tasks. A one-step video prediction still runs at inference.

- **robotwin / LingBot-VA · re-noise-and-label**: 91.1 Success (%); Primary · Paired step correction, main task set; primary-table-checked; paper date 2026-12-10. Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 999 matched pairs in the main set. Released and uncorrected settings are reference values. [Original results](https://arxiv.org/html/2612.17052)
- **robotwin / LingBot-VA · re-noise-and-label**: 92.9 Success (%); Primary · Paired step correction, main task set; primary-table-checked; paper date 2026-12-10. Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 1,000 matched pairs in the main set. Released and uncorrected settings are reference values. [Original results](https://arxiv.org/html/2612.17052)
- **robotwin / LingBot-VA · re-noise-and-label**: 86.8 Success (%); Primary · Paired step correction, further task set; primary-table-checked; paper date 2026-12-10. Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 1,400 matched pairs in the further set. Released and uncorrected settings are reference values. [Original results](https://arxiv.org/html/2612.17052)
- **robotwin / LingBot-VA · re-noise-and-label**: 96.4 Success (%); Primary · Paired step correction, further task set; primary-table-checked; paper date 2026-12-10. Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 900 matched pairs in the further set. Released and uncorrected settings are reference values. [Original results](https://arxiv.org/html/2612.17052)

[Source 1](https://arxiv.org/html/2612.17052) · [Source 2](https://arxiv.org/abs/2612.17052)

## DoS-VLA

[DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024) · 2026-12-10 · Official abstract and bibliographic record

Distills an adaptive teacher into a manipulation policy by weighting events in successful trajectories during flow matching.

**Interpretation limits.** Safe success and ordinary task success differ. The teacher and student evaluations use different information at execution.


[Source 1](https://arxiv.org/abs/2612.17024)

## MIRACLE

[MIRACLE: A Benchmark for Robot Imitation from Actionless Demonstrations under Embodiment Shift](https://arxiv.org/abs/2612.16936) · 2026-12-10 · Method and evaluation sections or original results tables

Reuses demonstrations without action labels across controllers and varies starting states to study imitation under changes of embodiment.

**Interpretation limits.** The main comparison crosses three tasks with three bodies. The 600 physical trials and an additional hardware stress test are reported separately.


[Source 1](https://arxiv.org/html/2612.16936) · [Source 2](https://arxiv.org/abs/2612.16936)

## MiDiVLA

[MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918) · 2026-12-10 · Official abstract and bibliographic record

Extracts latent actions at multiple scales from unlabeled video and adapts the resulting representations using limited robot data.

**Interpretation limits.** Representation tests, simulated policy success and four physical Franka tasks measure different stages of transfer.


[Source 1](https://arxiv.org/abs/2612.16918)

## CodeScaff

[CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies](https://arxiv.org/abs/2612.16912) · 2026-12-10 · Method and evaluation sections or original results tables

Uses agent-written programs as temporary training support and learns where a teacher should correct a mobile bimanual student.

**Interpretation limits.** The student executes without the programs. Evaluation covers ten simulated tasks and six physical tasks with no further hardware training.


[Source 1](https://arxiv.org/html/2612.16912) · [Source 2](https://arxiv.org/abs/2612.16912) · [Source 3](https://123qwedsa123.github.io/CodeScaff/)

## REVEAL

[REVEAL: Agentic In-Hand Manipulation for Visual Exploration](https://arxiv.org/abs/2612.16866) · 2026-12-10 · Official abstract and bibliographic record

Selects in-hand object motions to expose new camera views for visual inspection.

**Interpretation limits.** Tests cover six simulated objects and four real objects. The value of a new view depends on the current grasp and occlusion.


[Source 1](https://arxiv.org/abs/2612.16866)

## ALTER

[Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](https://arxiv.org/abs/2612.16706) · 2026-12-10 · Official abstract and bibliographic record

Learns a task through low-rank adaptation and then lets a language-model agent edit policy weights to retain earlier tasks.

**Interpretation limits.** The reported transfer concerns sequential object changes. Direct parameter editing changes the deployed policy itself.


[Source 1](https://arxiv.org/abs/2612.16706)

## SHEAR

[SHEAR: Shaping Contact-Rich Assembly Policies with 1-DOF Compressive Force Feedback at Demonstration Time](https://arxiv.org/abs/2612.16675) · 2026-12-10 · Official abstract and bibliographic record

Returns a single component of compressive force to a demonstrator through a haptic control during contact-rich assembly.

**Interpretation limits.** The intervention targets demonstration collection. The reported reduction in stalling differs between human demonstrations and the trained policy.


[Source 1](https://arxiv.org/abs/2612.16675)

## BriLL

[BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion](https://arxiv.org/abs/2612.16671) · 2026-12-10 · Official abstract and bibliographic record

Reconstructs terrain geometry across successive laser scans to give a humanoid locomotion policy more consistent elevation maps.

**Interpretation limits.** The study evaluates terrain perception and locomotion in simulation and on hardware. Stair geometry and scan history affect the results.


[Source 1](https://arxiv.org/abs/2612.16671)

## LoopROS

[LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints](https://arxiv.org/abs/2612.16642) · 2026-12-10 · Full text, methods and Tables 1 and S1–S3

Uses demonstration-derived logical constraints to select and assess motion segments, then adjusts individual trajectories to correct physical execution errors.

**Interpretation limits.** The paper averages five categories including Open over a 42-task simulation evaluation. The 10-task ablation is separate. The official Agent protocol excludes Open and no matching board entry was found.

- **robodojo / LoopROS**: 83.88 Task progress score; Primary · LoopROS five-category simulation study; primary-table-checked; paper date 2026-12-10. Full success rate: 80.33%. Checked Table 1 and Tables S1–S3. Ten scored episodes per task with equal weighting across five categories. Includes Open. The official Agent comparison omits Open. No official rank assigned. [Original results](https://arxiv.org/html/2612.16642)

[Source 1](https://arxiv.org/html/2612.16642) · [Source 2](https://arxiv.org/abs/2612.16642)

## PhAIL

[PhAIL: Real-Robot Policy Benchmarking from First Principles](https://arxiv.org/abs/2612.16633) · 2026-12-10 · Method and evaluation sections or original results tables

Schedules shared physical trials by expected information gain and estimates calibrated completion rates while accounting for task and session effects.

**Interpretation limits.** The platform uses a pool of 289 DROID instructions. The physical study covers 266 of them. Calibrated completion with uncertainty differs from a raw average or simulation ranking.


[Source 1](https://arxiv.org/html/2612.16633) · [Source 2](https://arxiv.org/abs/2612.16633) · [Source 3](https://phail.ai/)

## ASRC

[Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware](https://arxiv.org/abs/2612.16584) · 2026-12-10 · Official abstract and bibliographic record

Coordinates asynchronous simulation and physical rollouts with a latest-first buffer and corrects for delays between collection and policy updates.

**Interpretation limits.** Experiments on three physical tasks distinguish direct policy optimization from residual adaptation of a frozen π0.5 policy.


[Source 1](https://arxiv.org/abs/2612.16584)

## REUSE

[REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation](https://arxiv.org/abs/2612.16579) · 2026-12-10 · Official abstract and bibliographic record

Learns when to change an in-hand grasp before using a tool and trains the policy with demonstrations of the intermediate manipulation.

**Interpretation limits.** The value of regrasping varies by tool. Wrist-view ablations and planner question accuracy measure different parts of the system.


[Source 1](https://arxiv.org/abs/2612.16579)

## AssetWeave

[AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning](https://arxiv.org/abs/2612.16464) · 2026-12-10 · Official abstract and bibliographic record

Varies simulated asset mechanics and sensor readouts, then uses learner feedback to select informative contact experiments.

**Interpretation limits.** The reported gains concern simulated dynamics estimation and information recovery. Tactile resolution alone does not determine recovery quality.


[Source 1](https://arxiv.org/abs/2612.16464)

## FocalRoute

[FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models](https://arxiv.org/abs/2612.16444) · 2026-12-10 · Official abstract and bibliographic record

Routes selected visual tokens to the policy and compresses the remaining visual context to preserve information outside the main focus.

**Interpretation limits.** The comparisons use matched token budgets on a π0.5 backbone. Latency on an RTX 4090 depends on the implementation and hardware.


[Source 1](https://arxiv.org/abs/2612.16444)

## ReasonGrasp

[ReasonGrasp: Grounded Vision-Language Reasoning for Constraint-Aware and Multi-Stage Task-Oriented Grasping](https://arxiv.org/abs/2612.16436) · 2026-12-10 · Official abstract and bibliographic record

Grounds a visual reasoning model in segmented objects and geometric grasp candidates, then checks selected grasps with a learned stability predictor.

**Interpretation limits.** The evaluation separates 88 offline cases from 124 physical trials on a custom parallel robot.


[Source 1](https://arxiv.org/abs/2612.16436)

## TrackBack

[TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback](https://arxiv.org/abs/2612.16392) · 2026-12-10 · Official abstract and bibliographic record

Uses gradients from closed-loop execution through a learned world model to refine humanoid motion references anchored to the original pose estimates.

**Interpretation limits.** Tests across video inputs and tracking controllers address motion executability. The refined reference and the tracking controller have different roles.


[Source 1](https://arxiv.org/abs/2612.16392)

## Unified-RUA

[Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent](https://arxiv.org/abs/2612.16356) · 2026-12-10 · Method and evaluation sections or original results tables

Uses a dedicated output sub-vocabulary to decode continuous trajectory chunks in one pass while retaining language and tool outputs.

**Interpretation limits.** The four-suite LIBERO test uses color images and offline supervised training. Bimanual trajectory windows, live execution and stale-state recovery are distinct tests.

- **libero / Unified-RUA-4B**: 95.4 Success (%); Primary · Four-suite color-only robot-use agent; primary-table-checked; paper date 2026-12-10. Checked Section 4 and Table 1. 2,000 episodes with an offline supervised agent using color images, no external 3D tools and direct continuous action chunks. [Original results](https://arxiv.org/html/2612.16356)

[Source 1](https://arxiv.org/html/2612.16356) · [Source 2](https://arxiv.org/abs/2612.16356)

## STARFlow Policy

[STARFlow Policy: Learning Robot Actions with Normalizing Flows](https://arxiv.org/abs/2612.16334) · 2026-12-10 · Method and evaluation sections or original results tables

Alternates temporal order in invertible autoregressive flow blocks to model robot action chunks and compute conditional likelihoods.

**Interpretation limits.** One checkpoint covers nominal and perturbed LIBERO. RoboTwin results depend on demonstration diversity and plan generation. The RoboDojo run was conducted by the authors.

- **libero / STARFlow Policy**: 98.35 Success (%); Primary · Single checkpoint across nominal and Plus; primary-table-checked; paper date 2026-12-10. Checked Tables 1 and 6. Table 1 reports 1,967 of 2,000 episodes as 98.35%. Table 6 rounds the same result to 98.4%. [Original results](https://arxiv.org/html/2612.16334)
- **libero-plus / STARFlow Policy**: 72.6 Success (%); Primary · Seven perturbations, nominal checkpoint; primary-table-checked; paper date 2026-12-10. Checked Table 7. Same checkpoint as nominal LIBERO. The overall figure is computed across instances. [Original results](https://arxiv.org/html/2612.16334)
- **robodojo / STARFlow Policy**: 11.31 Task progress score; Primary · Paper-only simulation policy; primary-table-checked; paper date 2026-12-10. Full success rate: 6.79%. Checked Table 17. The authors evaluated their own policy in simulation and cited November 22 reference rows. No board rank assigned. [Original results](https://arxiv.org/html/2612.16334)
- **robotwin / STARFlow Policy · clean**: 67.2 Success (%); Primary · STARFlow Clean training, actions only; primary-table-checked; paper date 2026-12-10. Checked Tables 1 and 3. Clean training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. [Original results](https://arxiv.org/html/2612.16334)
- **robotwin / STARFlow Policy · clean**: 8.8 Success (%); Primary · STARFlow Clean training, actions only; primary-table-checked; paper date 2026-12-10. Checked Tables 1 and 3. Clean training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. [Original results](https://arxiv.org/html/2612.16334)
- **robotwin / STARFlow Policy · plans**: 72 Success (%); Primary · STARFlow Clean training, generated plans; primary-table-checked; paper date 2026-12-10. Checked Table 3. Clean training, generated plans. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. [Original results](https://arxiv.org/html/2612.16334)
- **robotwin / STARFlow Policy · plans**: 10.8 Success (%); Primary · STARFlow Clean training, generated plans; primary-table-checked; paper date 2026-12-10. Checked Table 3. Clean training, generated plans. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. [Original results](https://arxiv.org/html/2612.16334)
- **robotwin / STARFlow Policy · augmented**: 91.8 Success (%); Primary · STARFlow Clean and randomized training, actions only; primary-table-checked; paper date 2026-12-10. Checked Table 1. Clean and randomized training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. Training adds 500 randomized demonstrations per task. [Original results](https://arxiv.org/html/2612.16334)
- **robotwin / STARFlow Policy · augmented**: 88.6 Success (%); Primary · STARFlow Clean and randomized training, actions only; primary-table-checked; paper date 2026-12-10. Checked Table 1. Clean and randomized training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. Training adds 500 randomized demonstrations per task. [Original results](https://arxiv.org/html/2612.16334)

[Source 1](https://arxiv.org/html/2612.16334) · [Source 2](https://arxiv.org/abs/2612.16334) · [Source 3](https://starflow-policy.github.io/)

## SAVER

[SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery](https://arxiv.org/abs/2612.16278) · 2026-12-10 · Official abstract and bibliographic record

Uses successful demonstrations to identify abnormal execution factors and guide local corrections while keeping the policy frozen.

**Interpretation limits.** Anomaly discrimination and recovered task success use different metrics. Simulation and physical recovery trials are separate.


[Source 1](https://arxiv.org/abs/2612.16278)

## INOVG

[Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments](https://arxiv.org/abs/2612.16268) · 2026-12-10 · Official abstract and bibliographic record

Plans selective interactions with objects that block paths to open-vocabulary navigation goals in cluttered spaces.

**Interpretation limits.** The physical mobile manipulation examples probe sensing and mapping errors. The simulation tests measure navigation under obstruction.


[Source 1](https://arxiv.org/abs/2612.16268)

## Equation-Based Dynamics

[Equations, Not Networks: LLM-Written Robot Models for Data-Efficient Control from One Video](https://arxiv.org/abs/2612.16265) · 2026-12-10 · Official abstract and bibliographic record

Generates symbolic dynamics from a demonstration video and estimates the parameters from recorded interactions for closed-loop control.

**Interpretation limits.** The authors compare a neural ensemble trained on matched recordings. Prediction error on recorded states and control performance on newly visited states differ.


[Source 1](https://arxiv.org/abs/2612.16265)

## Reflexshield

[Reflexshield: force-estimated action blending for compliant humanoid control](https://arxiv.org/abs/2612.16264) · 2026-12-10 · Official abstract and bibliographic record

Estimates interaction forces from proprioceptive history and blends a frozen locomotion policy with a relaxed joint target.

**Interpretation limits.** The simulation and hardware experiments address response to contact, suspension and release under the tested conditions.


[Source 1](https://arxiv.org/abs/2612.16264)

## GeoAlign-WAM

[GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior](https://arxiv.org/abs/2612.16256) · 2026-12-10 · Method and evaluation sections or original results tables

Combines color images and robot-frame pointmaps. During training, an auxiliary action prediction from future latents must agree with the current action expert.

**Interpretation limits.** Deployment removes the future branch and auxiliary head while retaining the geometric input. Nominal, perturbed and occluded suites are separate from three physical tasks.

- **libero / GeoAlign-WAM**: 97.4 Success (%); Primary · Four suites with pointmap inputs; primary-table-checked; paper date 2026-12-10. Checked Tables 2–3. The 6.3B model receives images and pointmaps. The aggregate follows Table 2 and suite values follow Table 3. [Original results](https://arxiv.org/html/2612.16256)
- **libero-plus / GeoAlign-WAM**: 81 Success (%); Primary · Pointmap inputs under seven perturbations; primary-table-checked; paper date 2026-12-10. Checked Table 2. Overall LIBERO-Plus result with geometry-action alignment during training. The auxiliary future head is removed for execution. [Original results](https://arxiv.org/html/2612.16256)
- **libero-occ / GeoAlign-WAM**: 83.1 Success (%); Primary · Occlusion with pointmap inputs; primary-table-checked; paper date 2026-12-10. Checked Table 4. Four-suite occlusion evaluation using robot-frame pointmaps alongside color images. [Original results](https://arxiv.org/html/2612.16256)

[Source 1](https://arxiv.org/html/2612.16256) · [Source 2](https://arxiv.org/abs/2612.16256) · [Source 3](https://lzrbit.github.io/GeoAlign-WAM/)

## Emelia

[Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation](https://arxiv.org/abs/2612.16207) · 2026-12-10 · Official abstract and bibliographic record

Expands a humanoid reference library with exploration, checks mastery and distills the expanded behaviors into a deployable policy.

**Interpretation limits.** The three-round coverage study and the final Unitree G1 trials use different denominators. The distilled policy completed 122 of 128 physical trials across six tasks.


[Source 1](https://arxiv.org/abs/2612.16207)

## Spatial Risk Memory

[Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents](https://arxiv.org/abs/2612.16165) · 2026-12-10 · Official abstract and bibliographic record

Stores hazards at persistent spatial locations and retrieves them when an embodied planner revisits a scene or needs to replan.

**Interpretation limits.** The experiments distinguish task completion, safe completion and violation frequency in simulation and on physical robots.


[Source 1](https://arxiv.org/abs/2612.16165)

## VSAS

[Visual State-Attention Stagnation for Detecting and Escaping VLA Failures](https://arxiv.org/abs/2612.16143) · 2026-12-10 · Official abstract and bibliographic record

Detects stalled execution from stagnant visual attention and amplifies visual state changes to help the policy escape repeated actions.

**Interpretation limits.** Detection and recovery are evaluated separately on four policies. Tests include distribution shifts and a real robot.


[Source 1](https://arxiv.org/abs/2612.16143)

## Live Imitation

[Live Imitation: Robot Learning in Minutes](https://arxiv.org/abs/2612.16126) · 2026-12-10 · Method and evaluation sections or original results tables

Trains from scratch while a human intervenes and refreshes the deployed policy at every query, including during an episode.

**Interpretation limits.** The authors time nine physical bimanual tasks from robot startup. The optional residual reinforcement learning stage uses the collected experience separately.


[Source 1](https://arxiv.org/html/2612.16126) · [Source 2](https://arxiv.org/abs/2612.16126) · [Source 3](https://aneeshers.github.io/live-imitation/video/)

## IGAC

[How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies](https://arxiv.org/abs/2612.16123) · 2026-12-10 · Official abstract and bibliographic record

Combines disagreement between candidate actions with gripper and wrist feedback to choose how much of each action chunk to execute.

**Interpretation limits.** The execution horizon depends on the estimated interaction phase. The results do not establish a single optimal fixed horizon.


[Source 1](https://arxiv.org/abs/2612.16123)

## ExFlow

[ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models](https://arxiv.org/abs/2612.16079) · 2026-12-10 · Official abstract and bibliographic record

Learns compact executable control plans through world-model rollouts and fits a goal-conditioned flow to generate candidate plans.

**Interpretation limits.** The reported speedups measure batched online inference on four tasks. The five-task success average and additional world-model variants have separate scopes.


[Source 1](https://arxiv.org/abs/2612.16079)

## OnCue

[OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation](https://arxiv.org/abs/2612.16075) · 2026-12-10 · Version 2 method and experimental sections

Feeds counterfactual arm joint states to a frozen whole-body policy so a separate controller can execute precise arm movements.

**Interpretation limits.** The manipulation controller changes the joint feedback supplied to the policy while retaining physical inertial measurements. Billiards on hardware is separate from the simulated tasks.


[Source 1](https://arxiv.org/html/2612.16075) · [Source 2](https://arxiv.org/abs/2612.16075)

## BodyHarness

[BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](https://arxiv.org/abs/2612.16041) · 2026-12-10 · Method and evaluation sections or original results tables

Pairs a pretrained visual planner with motor experts optimized through differentiable world-model rollouts. The planner can preview a proposed motion and revise motor tokens.

**Interpretation limits.** Motion preview is selective. The paper reports 96.7% in simulation and 85% on hardware under different test conditions.


[Source 1](https://arxiv.org/html/2612.16041) · [Source 2](https://arxiv.org/abs/2612.16041)

## UMI Pose Noise

[When Does Tracking Error Matter in UMI? An Empirical Study of Pose Noise and Manipulation Performance](https://arxiv.org/abs/2612.16040) · 2026-12-10 · Official abstract and bibliographic record

Compares tracking systems for handheld manipulation demonstrations and injects pose noise to isolate its effect on learned control.

**Interpretation limits.** The noise sweeps separate relative motion errors from absolute pose errors. The reported tolerances depend on the manipulation task.


[Source 1](https://arxiv.org/abs/2612.16040)

## DexReach

[DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering](https://arxiv.org/abs/2612.17331) · 2026-12-10 · Method and evaluation sections or original results tables

Evaluates whole-body reachability and contact feasibility jointly when selecting dexterous grasps and planning object relocation.

**Interpretation limits.** Depth fusion, tactile feedback and replanning run under distinct hardware and timing conditions. Solver time excludes the full communication round trip.


[Source 1](https://arxiv.org/html/2612.17331) · [Source 2](https://arxiv.org/abs/2612.17331) · [Source 3](https://clintonenwerem.com/dexreach)

## COMPASS

[What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy](https://arxiv.org/abs/2612.17166) · 2026-12-10 · Method and evaluation sections or original results tables

Uses guided diffusion to preview distinct outcomes a robot policy can reach so that an operator can select an intended behavior.

**Interpretation limits.** The evaluation concerns mode discovery and shared autonomy. An operator still selects the desired outcome.


[Source 1](https://arxiv.org/html/2612.17166) · [Source 2](https://arxiv.org/abs/2612.17166) · [Source 3](https://compass-hri.github.io/)

## OPTIC

[What to Follow in In-Context Imitation Learning](https://arxiv.org/abs/2612.16879) · 2026-12-10 · Method and evaluation sections or original results tables

Changes which object or position a demonstration shares with a test scene to identify what an imitation policy follows. The training pairings reuse recorded episodes.

**Interpretation limits.** Three simulated suites isolate object and spatial cues. Their controlled conflicts limit extrapolation to demonstrations with other relevant cues.


[Source 1](https://arxiv.org/html/2612.16879) · [Source 2](https://arxiv.org/abs/2612.16879) · [Source 3](https://xianjiedai.github.io/what-to-follow-page)

## LabFixer

[LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories](https://arxiv.org/abs/2612.16223) · 2026-12-10 · Official abstract and bibliographic record

Adds a shared execution layer that corrects localization and alignment errors without retraining the underlying manipulation policies.

**Interpretation limits.** The abstract reports five policies across 17 simulated tasks. The measurements do not establish transfer to physical workspaces.


[Source 1](https://arxiv.org/abs/2612.16223)

## DebrisBench

[DebrisBench: Evaluating and Improving Robotic Grasping and Sorting of Construction and Demolition Waste](https://arxiv.org/abs/2612.16100) · 2026-12-10 · Method and evaluation sections or original results tables

Combines repeated grasp attempts with material recognition to study sorting irregular debris. The planner uses depth and remembers unsuccessful attempts.

**Interpretation limits.** Pile clearance depends on the allowed attempts. Material recognition uses photographs. The physical trial counts 84 pieces separately from simulated grasp success.


[Source 1](https://arxiv.org/html/2612.16100) · [Source 2](https://arxiv.org/abs/2612.16100)

## CollaParte

[Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners](https://arxiv.org/abs/2612.17541) · 2026-12-10 · Method and evaluation sections or original results tables

Splits bimanual demonstrations between a controlled arm and an independent partner. Pauses and speed changes reveal when the controller leaves a waiting pose prematurely.

**Interpretation limits.** Each policy has a 2,000-episode simulation budget. Physical pause trials and interventions that use privileged timing must be interpreted separately.


[Source 1](https://arxiv.org/html/2612.17541) · [Source 2](https://arxiv.org/abs/2612.17541) · [Source 3](https://worv-ai.github.io/collaparte/)

## starRoboEval

[What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark?](https://arxiv.org/abs/2612.17522) · 2026-12-10 · Method and evaluation sections or original results tables

Measures how an unmodified frontier model behaves through a common control interface across eleven simulation benchmarks, retaining their native success criteria.

**Interpretation limits.** Five initial states per LIBERO task and five layouts per RoboDojo task support a harness comparison. The latter measures completion across all tasks, including Open.

- **robodojo / GPT-6 Astra · starRoboEval**: 20 Success (%); Primary · Native policy · all tasks; primary-table-checked; paper date 2026-12-10. Checked Table 1. 42 successes in 210 trials including Open. Different harness and aggregation from the official Agent board. [Original results](https://arxiv.org/html/2612.17522)
- **libero / GPT-6 Astra · starRoboEval**: 34.5 Success (%); Primary · Native policy · four suites; primary-table-checked; paper date 2026-12-10. Checked Tables 1 and 4. 69 successes in 200 cases. Each suite uses 50 initial states. [Original results](https://arxiv.org/html/2612.17522)
- **robotwin / GPT-6 Astra · starRoboEval**: 17.2 Success (%); Primary · Native policy · short evaluation; primary-table-checked; paper date 2026-12-10. Checked Table 1. 43 successes in 250 trials. The paper does not report an official Clean50 rank for this experiment. [Original results](https://arxiv.org/html/2612.17522)

[Source 1](https://arxiv.org/html/2612.17522) · [Source 2](https://arxiv.org/abs/2612.17522) · [Source 3](https://starvla.github.io/blogs/starRoboEval/)

## FORM-HOI

[FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions](https://arxiv.org/abs/2612.15683) · 2026-12-09 · Version 2 method and experimental sections

Reconstructs four-dimensional human and object motion without markers to supply interaction data for embodied learning.

**Interpretation limits.** The dataset covers 43.6 hours, 50 participants and 96 objects. The reported robot transfer evidence is from simulation.


[Source 1](https://arxiv.org/html/2612.15683) · [Source 2](https://arxiv.org/abs/2612.15683)

## FoosBench

[FoosBench: A Real-Robot Adversarial Benchmark](https://arxiv.org/abs/2612.15836) · 2026-12-09 · Method and evaluation sections or original results tables

Tests real-time physical play and language-conditioned control with independent robots, an automatic referee and a ball return system.

**Interpretation limits.** Open Play ranks policies by Elo. Simon Says measures corrected instruction success. Opponent strength and instruction groups matter.


[Source 1](https://arxiv.org/html/2612.15836) · [Source 2](https://arxiv.org/abs/2612.15836)

## AHa-3D

[AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim](https://arxiv.org/abs/2612.15487) · 2026-12-09 · Method and evaluation sections or original results tables

Uses geometric feedback to identify misaligned scene elements, fits poses and lighting numerically, and lets a coding agent accept or reject changes.

**Interpretation limits.** Photo geometry, video reconstruction and held-out room views use different metrics. The edits change scene programs and fitted parameters.


[Source 1](https://arxiv.org/html/2612.15487) · [Source 2](https://arxiv.org/abs/2612.15487) · [Source 3](https://kevinxu02.github.io/real2sim-indoor-site/aha3d/)

## SLA-TriMix

[SLA-TriMix: A RoboSynChallenge Technical Report](https://arxiv.org/abs/2612.14281) · 2026-12-09 · Method and evaluation sections or original results tables

Aligns synthetic bimanual demonstrations with real camera and control settings, then trains on synthetic tasks before real multi-task adaptation and task-specific tuning.

**Interpretation limits.** The authors report 106 successes in 200 physical finals trials across ten tasks. Synthetic demonstrations and real evaluation trials serve different purposes.

- **robosynchallenge / SLA-TriMix**: 53 Success (%); Primary · 2026 physical finals; primary-table-checked; paper date 2026-12-09. Checked Table 4. 106 successes in 200 physical finals trials. Three stages of training use both synthetic and physical demonstrations. [Original results](https://arxiv.org/html/2612.14281)

[Source 1](https://arxiv.org/html/2612.14281) · [Source 2](https://arxiv.org/abs/2612.14281)

## Action Chunking and Activity Sparsity

[Human Demonstrations and RL Data Yield Different Chunking Effectiveness: Activity Sparsity as a Key Indicato](https://arxiv.org/abs/2612.15903) · 2026-12-09 · Method and evaluation sections or original results tables

Compares how chunk length affects imitation from human demonstrations and reinforcement learning trajectories. The analysis relates inactive action dimensions to open-loop error.

**Interpretation limits.** The study separates prediction and execution horizons. Correlations across the selected tasks do not establish a universal optimal chunk length.


[Source 1](https://arxiv.org/html/2612.15903) · [Source 2](https://arxiv.org/abs/2612.15903)

## SimNet++

[SimNet++: From Real Captures to Physically Interactive Worlds](https://arxiv.org/abs/2612.13621) · 2026-12-08 · Method and evaluation sections or original results tables

Reconstructs editable, articulated scene models from multi-view captures and checks their geometry and physical consistency against the observations.

**Interpretation limits.** Reconstructed physical properties are estimates. The 1,006 source scenes establish reconstruction coverage rather than robot control success.


[Source 1](https://arxiv.org/html/2612.13621) · [Source 2](https://arxiv.org/abs/2612.13621) · [Source 3](https://kaldir.vc.cit.tum.de/simnetpp)

## CIVI

[Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation](https://arxiv.org/abs/2612.13510) · 2026-12-08 · Method and evaluation sections or original results tables

Distills a teacher that fuses force and torque histories with visual tokens into a renderer. Contact signals gate the image changes passed to the downstream policy.

**Interpretation limits.** Contact sensing remains necessary at execution. The simulation comparisons and physical trials have distinct trial budgets. Each task shares a frozen renderer across downstream policies.


[Source 1](https://arxiv.org/html/2612.13510) · [Source 2](https://arxiv.org/abs/2612.13510)

## WorldTruth

[WorldTruth: Benchmarking Failure Fidelity in Robotic World Models](https://arxiv.org/abs/2612.11851) · 2026-12-07 · Method and evaluation sections or original results tables

Constructs failed manipulation episodes and tests whether world models preserve the failure when predicting what happens next.

**Interpretation limits.** The benchmark distinguishes action-conditioned and text-conditioned generation. Its 506 templates measure prediction fidelity across 50 tasks.


[Source 1](https://arxiv.org/html/2612.11851) · [Source 2](https://arxiv.org/abs/2612.11851)

## RoboSynChallenge Stage-wise Policies

[Data Curation and Stage-wise Policies for RoboSynChallenge 2026](https://arxiv.org/abs/2612.10786) · 2026-12-07 · Method and evaluation sections or original results tables

Filters demonstrations into a shared joint format and adapts pretrained checkpoints to individual tasks and stages of long procedures.

**Interpretation limits.** The public simulation study uses 100 trials per task. It does not establish a physical finals result. The execution-window ablation uses a fixed checkpoint.


[Source 1](https://arxiv.org/html/2612.10786) · [Source 2](https://arxiv.org/abs/2612.10786)

## ManipRelaD

[ManipRelaD: A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes](https://arxiv.org/abs/2612.10335) · 2026-12-07 · Method and evaluation sections or original results tables

Uses simulated contact forces to label support relationships, then predicts a graph of manipulation dependencies from color and depth observations.

**Interpretation limits.** The reported detection precision and relationship F1 measure different stages. The force labels come from simulation.


[Source 1](https://arxiv.org/html/2612.10335) · [Source 2](https://arxiv.org/abs/2612.10335)

## FireNav

[FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments](https://arxiv.org/abs/2612.12106) · 2026-12-07 · Method and evaluation sections or original results tables

Couples a dynamic fire simulator with cooperative object and person search. Teams combine range, visual and thermal observations in a shared hazard map.

**Interpretation limits.** The two physical quadrupeds face simulated hazards. Table 4 reports single-seed language model configurations separately from three-seed baselines.


[Source 1](https://arxiv.org/html/2612.12106) · [Source 2](https://arxiv.org/abs/2612.12106) · [Source 3](https://firenav.github.io/)

## Game2Bot

[Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation](https://arxiv.org/abs/2612.10228) · 2026-12-07 · Method and evaluation sections or original results tables

Converts manipulation into a game-like control problem with visual objectives and wrist orientation commands for a frozen game agent.

**Interpretation limits.** Table 2 separates three LIBERO suites with different trial counts. The Long suite is absent.


[Source 1](https://arxiv.org/html/2612.10228) · [Source 2](https://arxiv.org/abs/2612.10228)

## Embodied Timing

[Embodied timing turns a robotic tug-of-war into cooperative transport](https://arxiv.org/abs/2612.17484) · 2026-12-05 · Method and evaluation sections or original results tables

Uses motor current to adapt the timing of pulls by spring-coupled robots. Shifts in phase allow the group to move a shared load and change direction without explicit communication.

**Interpretation limits.** Physical trials and simulations isolate timing and coupling. The predicted reversal under stronger braking depends on the model and simulation assumptions.


[Source 1](https://arxiv.org/html/2612.17484) · [Source 2](https://arxiv.org/abs/2612.17484)

## Harness4D

[Harness4D: Closed-Loop 4D Perception, Physical Verification, and Interaction-Specific Refinement for Agentic Monocular Real2Sim](https://arxiv.org/abs/2612.08678) · 2026-12-05 · Method and evaluation sections or original results tables

Uses a coding agent to reconstruct editable scenes from monocular video. The agent checks mesh intersections and consistency across occlusion before accepting refinements.

**Interpretation limits.** Drive-20 fixes a per-clip budget across programmatic agents. Core-20 is a separate diagnostic sample. The measurements describe reconstruction quality and physical plausibility.


[Source 1](https://arxiv.org/html/2612.08678) · [Source 2](https://arxiv.org/abs/2612.08678)

## PRISM-RSI

[What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.08379) · 2026-12-04 · Method and evaluation sections or original results tables

Separates repairs to the current plan from persistent changes to the executor and the procedure that proposes edits. Tracks when each revision consumes budget.

**Interpretation limits.** The paired plan evaluation separates skill retention and held-out transfer. Results with cached verification and scripted proposals use a distinct cost model.


[Source 1](https://arxiv.org/html/2612.08379) · [Source 2](https://arxiv.org/abs/2612.08379)

## FINEST

[FINEST: A Benchmark for Submillimeter Robotic Insertion with Exploratory Demonstrations and Force Feedback](https://arxiv.org/abs/2612.04960) · 2026-12-03 · Method and evaluation sections or original results tables

Controls assembly clearance and demonstration exploration separately from force feedback at execution to isolate their effects on precision insertion.

**Interpretation limits.** Report success and contact loads together. Separate physical validation from the simulated corpus and preserve the observation modality.


[Source 1](https://arxiv.org/html/2612.04960) · [Source 2](https://arxiv.org/abs/2612.04960) · [Source 3](https://awilekong.github.io/FINEST-Paper/)

## CrossWAM

[CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation](https://arxiv.org/abs/2612.05268) · 2026-12-03 · Method and evaluation on RoboTwin 2.0

Uses predicted object motion and contact to guide a new robot and refines execution under simultaneous changes of camera pose and embodiment.

**Interpretation limits.** The target embodiment supplies no demonstrations. Clean and randomized transfer conditions and real-world partial progress have separate evaluation protocols.

- **robotwin / CrossWAM · Aloha-AgileX · Default**: 92 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Aloha-AgileX · Raised**: 81.4 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Aloha-AgileX · Lowered**: 68.3 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · ARX · Default**: 73.4 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · ARX · Raised**: 62.2 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · ARX · Lowered**: 53.7 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Franka · Default**: 32.5 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Franka · Raised**: 26.9 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Franka · Lowered**: 28.1 Success (%); Primary · Cross-embodiment · Clean; primary-table-checked; paper date 2026-12-03. Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Aloha-AgileX · Default**: 91.5 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Aloha-AgileX · Raised**: 81.1 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Aloha-AgileX · Lowered**: 72 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · ARX · Default**: 71.2 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · ARX · Raised**: 60.7 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · ARX · Lowered**: 56.7 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Franka · Default**: 33 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Franka · Raised**: 26.4 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)
- **robotwin / CrossWAM · Franka · Lowered**: 28.5 Success (%); Primary · Cross-embodiment · Randomized; primary-table-checked; paper date 2026-12-03. Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. [Original results](https://arxiv.org/html/2612.05268)

[Source 1](https://arxiv.org/html/2612.05268) · [Source 2](https://arxiv.org/abs/2612.05268) · [Source 3](https://qiweili00.github.io/CrossWAM-Page/)

## SpecWAM

[SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding](https://arxiv.org/abs/2612.05210) · 2026-12-03 · Method and evaluation on RoboTwin 2.0, LIBERO, LIBERO-Plus

Trains a compact action draft model and checks its proposal with the original action expert. Batched verification reduces sequential denoising work.

**Interpretation limits.** The draft uses cached video features. The largest reported speedup also uses a specialized execution engine. The seven-shift test evaluates zero-shot transfer.

- **robotwin / SpecWAM · FastWAM**: 91.24 Success (%); Primary · Separate draft student · FastWAM; primary-table-checked; paper date 2026-12-03. Checked Table 1. The 3.3 million parameter draft student uses the frozen teacher cache. Each of 50 tasks has 100 episodes per condition. [Original results](https://arxiv.org/html/2612.05210)
- **libero / SpecWAM · FastWAM**: 97.1 Success (%); Primary · Separate draft student · FastWAM; primary-table-checked; paper date 2026-12-03. Checked Table 1. The student trains for one GPU-hour. The reported speedup includes a separate execution engine. [Original results](https://arxiv.org/html/2612.05210)
- **robotwin / SpecWAM · FasterWAM**: 93.18 Success (%); Primary · Separate draft student · FasterWAM; primary-table-checked; paper date 2026-12-03. Checked Table 1. The 3.3 million parameter draft student uses the frozen teacher cache. Each of 50 tasks has 100 episodes per condition. [Original results](https://arxiv.org/html/2612.05210)
- **libero / SpecWAM · FasterWAM**: 98.6 Success (%); Primary · Separate draft student · FasterWAM; primary-table-checked; paper date 2026-12-03. Checked Table 1. The student trains for one GPU-hour. The reported speedup includes a separate execution engine. [Original results](https://arxiv.org/html/2612.05210)
- **libero-plus / SpecWAM · FastWAM**: 51.42 Success (%); Primary · Separate draft student; primary-table-checked; paper date 2026-12-03. Checked Table 4. Zero-shot distribution shift test with the FastWAM teacher. [Original results](https://arxiv.org/html/2612.05210)

[Source 1](https://arxiv.org/html/2612.05210) · [Source 2](https://arxiv.org/abs/2612.05210)

## FWC-WAM

[FWC-WAM: Learning Action-Relevant Perception from Future World Changes](https://arxiv.org/abs/2612.05117) · 2026-12-03 · Method and evaluation on LIBERO, LIBERO-Plus, RoboTwin 2.0

Converts visual changes in future frames into training targets for current perception. The resulting controller needs no new future-frame input during inference.

**Interpretation limits.** The authors evaluate LIBERO-Plus without adaptation. RoboTwin training mixes Clean and Randomized demonstrations.

- **libero / FWC-WAM**: 98.6 Success (%); Primary · Training-time future change targets; primary-table-checked; paper date 2026-12-03. Checked Table 1. Future changes supervise perception during training. The inference graph is unchanged. [Original results](https://arxiv.org/html/2612.05117)
- **libero-plus / FWC-WAM**: 79.1 Success (%); Primary · Training-time future change targets; primary-table-checked; paper date 2026-12-03. Checked Table 1. Zero-shot perturbations after standard training. The paper reports the aggregate over seven shifts. [Original results](https://arxiv.org/html/2612.05117)
- **robotwin / FWC-WAM**: 92.8 Success (%); Primary · Clean and Randomized training; primary-table-checked; paper date 2026-12-03. Checked Table 2. All 50 tasks. Training includes both Clean and Randomized demonstrations. [Original results](https://arxiv.org/html/2612.05117)

[Source 1](https://arxiv.org/html/2612.05117) · [Source 2](https://arxiv.org/abs/2612.05117)

## EmbodiVerse

[EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](https://arxiv.org/abs/2612.04362) · 2026-12-02 · Method and evaluation sections or original results tables

Reconstructs varied embodiments and tasks in simulation and tests whether agents can operate unfamiliar bodies under changes to the environment.

**Interpretation limits.** The full collection contains 1,000 tasks. The ten-model comparison on EmbodiVerse-100 uses a subset. Simulation time and API cost are separate from success.


[Source 1](https://arxiv.org/html/2612.04362) · [Source 2](https://arxiv.org/abs/2612.04362)

## DexUnison

[DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation](https://arxiv.org/abs/2612.03165) · 2026-12-02 · Method and evaluation sections or original results tables

Coordinates scene creation, dexterous manipulation programs and task checks through a data engine that reuses validated code across tasks.

**Interpretation limits.** Six policies are evaluated over 300 episodes each. Completing a task once and completing it on every seed are different measures.


[Source 1](https://arxiv.org/html/2612.03165) · [Source 2](https://arxiv.org/abs/2612.03165) · [Source 3](https://dexunison.github.io/)

## LocoMan

[LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678) · 2026-12-01 · Method and evaluation sections or original results tables

Collects whole-body teleoperation trajectories and evaluates coordinated lower-body motion, manipulation and posture control across six capability categories.

**Interpretation limits.** The first five categories measure task success. Long-horizon tasks measure the fraction of subgoals completed. Unseen tasks and physical transfer are separate tests.


[Source 1](https://arxiv.org/html/2612.01678v3) · [Source 2](https://arxiv.org/html/2612.01678) · [Source 3](https://arxiv.org/abs/2612.01678) · [Source 4](https://zhutengjie.github.io/LocoMan_page/)

## LumiBench

[LumiBench: Benchmarking Illumination Robustness in Robotic Manipulation Policies](https://arxiv.org/abs/2612.01180) · 2026-12-01 · Method and evaluation sections or original results tables

Pairs nominal manipulation trials with changes in lighting mechanism and severity to isolate which visual changes disrupt execution.

**Interpretation limits.** Table I reports both raw success and retention relative to each policy’s baseline. Physical checks cover selected lighting conditions.

- **lumibench / RDT**: 81.3 Mean retention (%); Primary · Nine illumination perturbations; primary-table-checked; paper date 2026-12-01. Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 42.6%. This is not the perturbed task success rate. [Original results](https://arxiv.org/html/2612.01180)
- **lumibench / OpenVLA-OFT**: 88.3 Mean retention (%); Primary · Nine illumination perturbations; primary-table-checked; paper date 2026-12-01. Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 46.7%. This is not the perturbed task success rate. [Original results](https://arxiv.org/html/2612.01180)
- **lumibench / FastWAM**: 46.1 Mean retention (%); Primary · Nine illumination perturbations; primary-table-checked; paper date 2026-12-01. Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 54.3%. This is not the perturbed task success rate. [Original results](https://arxiv.org/html/2612.01180)
- **lumibench / π0.5**: 90.4 Mean retention (%); Primary · Nine illumination perturbations; primary-table-checked; paper date 2026-12-01. Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 73.9%. This is not the perturbed task success rate. [Original results](https://arxiv.org/html/2612.01180)
- **lumibench / LingBot-VA**: 79 Mean retention (%); Primary · Nine illumination perturbations; primary-table-checked; paper date 2026-12-01. Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 48.7%. This is not the perturbed task success rate. [Original results](https://arxiv.org/html/2612.01180)

[Source 1](https://arxiv.org/html/2612.01180) · [Source 2](https://arxiv.org/abs/2612.01180)

## Agentic AI for Long-Horizon Robotic Tasks

[Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches](https://arxiv.org/abs/2612.01746) · 2026-12-01 · Survey taxonomy and comparative evidence in Table 1

Compares planning structure, feedback, grounding, persistent memory and coordination across 21 robot agent frameworks.

**Interpretation limits.** Table 1 is a qualitative classification. Only a subset of studies compare against controllers on the same tasks. The survey provides no shared leaderboard.


[Source 1](https://arxiv.org/html/2612.01746) · [Source 2](https://arxiv.org/abs/2612.01746)

## LeanWAM

[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077) · 2026-12-01 · Method and evaluation on RoboTwin 2.0, LIBERO

Updates future tokens at a sparse set of backbone layers while observation features continue to evolve throughout the network.

**Interpretation limits.** The study measures training cost for three model variants. RoboTwin covers 10,000 evaluation episodes. LIBERO covers 2,000.

- **robotwin / LeanWAM · Fast-WAM**: 93.3 Success (%); Primary · Sparse future layers · Fast-WAM; primary-table-checked; paper date 2026-12-01. Checked Table 1. Without embodied pretraining. The authors report a rounded average over 50 tasks and 100 trials per task per setting. [Original results](https://arxiv.org/html/2612.02077)
- **libero / LeanWAM · Fast-WAM**: 97.8 Success (%); Primary · Sparse future layers · Fast-WAM; primary-table-checked; paper date 2026-12-01. Checked Table 2. 2,000 trials without embodied pretraining. Success and training cost are distinct measures. [Original results](https://arxiv.org/html/2612.02077)
- **robotwin / LeanWAM · Joint-WAM**: 92.2 Success (%); Primary · Sparse future layers · Joint-WAM; primary-table-checked; paper date 2026-12-01. Checked Table 1. Without embodied pretraining. The authors report a rounded average over 50 tasks and 100 trials per task per setting. [Original results](https://arxiv.org/html/2612.02077)
- **libero / LeanWAM · Joint-WAM**: 98.5 Success (%); Primary · Sparse future layers · Joint-WAM; primary-table-checked; paper date 2026-12-01. Checked Table 2. 2,000 trials without embodied pretraining. Success and training cost are distinct measures. [Original results](https://arxiv.org/html/2612.02077)
- **robotwin / LeanWAM · IDM-WAM**: 92 Success (%); Primary · Sparse future layers · IDM-WAM; primary-table-checked; paper date 2026-12-01. Checked Table 1. Without embodied pretraining. The authors report a rounded average over 50 tasks and 100 trials per task per setting. [Original results](https://arxiv.org/html/2612.02077)
- **libero / LeanWAM · IDM-WAM**: 98.7 Success (%); Primary · Sparse future layers · IDM-WAM; primary-table-checked; paper date 2026-12-01. Checked Table 2. 2,000 trials without embodied pretraining. Success and training cost are distinct measures. [Original results](https://arxiv.org/html/2612.02077)

[Source 1](https://arxiv.org/html/2612.02077) · [Source 2](https://arxiv.org/abs/2612.02077)

## CliffStop

[CliffStop: How many steps do WAMs need?](https://arxiv.org/abs/2612.02072) · 2026-12-01 · Method and evaluation on RoboTwin 2.0

Replays recorded action chunks offline under shorter denoising schedules to identify when changes exceed the variability of the original controller.

**Interpretation limits.** The schedule selection requires no additional training. The block skipping and adapter repair variant has its own training budget.

- **robotwin / CliffStop**: 90.1 Success (%); Primary · Offline schedule selection; primary-table-checked; paper date 2026-12-01. Checked Table 1. LingBot-VA on 50 tasks. Two calls per branch without additional training. [Original results](https://arxiv.org/html/2612.02072)
- **robotwin / CliffStop+R**: 90.4 Success (%); Primary · Schedule and adapter repair; primary-table-checked; paper date 2026-12-01. Checked Table 1. LingBot-VA on 50 tasks. The repair step uses 1.5 GPU-hours. [Original results](https://arxiv.org/html/2612.02072)

[Source 1](https://arxiv.org/html/2612.02072) · [Source 2](https://arxiv.org/abs/2612.02072) · [Source 3](https://happen-fan.github.io/cliffstop/)

## DyWAM

[DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation](https://arxiv.org/abs/2612.01719) · 2026-12-01 · Method and evaluation on LIBERO, RoboTwin, RoboCasa365, RoboCasa

Learns routers that allocate computation to individual denoising steps, branches and world tokens according to the scene.

**Interpretation limits.** Operation counts per episode and time per action chunk are separate measurements. The four-suite result in Table S3 uses OpenWAM.

- **libero / DyWAM · OpenWAM**: 98.85 Success (%); Primary · Dynamic computation; primary-table-checked; paper date 2026-12-01. Checked Table S3. The routing configuration uses lambda 3. Operations per episode are separate from measured chunk latency. [Original results](https://arxiv.org/html/2612.01719)
- **robotwin / DyWAM · OpenWAM**: 93.65 Success (%); Primary · Dynamic computation; primary-table-checked; paper date 2026-12-01. Checked Table 1. The authors report the aggregate separately from operations per episode. No per-condition values inferred. [Original results](https://arxiv.org/html/2612.01719)

[Source 1](https://arxiv.org/html/2612.01719) · [Source 2](https://arxiv.org/abs/2612.01719)

## DreamPulse

[DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models](https://arxiv.org/abs/2612.01440) · 2026-12-01 · Method and evaluation on LIBERO-Plus

Aligns event residuals with changes in image features during training. The controller jointly denoises event and action latents at deployment without rendering future images.

**Interpretation limits.** The seven-shift average and the lighting condition have different scopes. The physical pick-and-place evaluation covers 20 trials in normal lighting.

- **libero-plus / DreamPulse**: 79.6 Success (%); Primary · RGB-only deployment with event prediction; primary-table-checked; paper date 2026-12-01. Checked Table 3, page 6. The deployed model consumes RGB observations. The lighting condition reaches 84.6%. Table 3 includes baseline scores from both diagnostic and released protocols. [Original results](https://arxiv.org/pdf/2612.01440)

[Source 1](https://arxiv.org/html/2612.01440) · [Source 2](https://arxiv.org/abs/2612.01440) · [Source 3](https://arxiv.org/pdf/2612.01440)

## BiWAM

[BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling](https://arxiv.org/abs/2612.01138) · 2026-12-01 · Method and evaluation on RoboTwin 2.0, RoboDojo

Learns distinct visual states for each arm and predicts their causal interaction under joint actions with supervision at intermediate steps.

**Interpretation limits.** The two model sizes train only on Clean RoboTwin demonstrations. The smaller model also has a five-capability RoboDojo result that separates progress from success.

- **robotwin / BiWAM**: 60.24 Success (%); Primary · Clean training only; primary-table-checked; paper date 2026-12-01. Checked Table 1. 50 tasks with no pretraining. Training uses only Clean demonstrations. [Original results](https://arxiv.org/html/2612.01138)
- **robotwin / BiWAM-L**: 69.05 Success (%); Primary · Clean training only; primary-table-checked; paper date 2026-12-01. Checked Table 1. 50 tasks with no pretraining. Training uses only Clean demonstrations. [Original results](https://arxiv.org/html/2612.01138)
- **robodojo / BiWAM**: 7.93 Task progress score; Primary · Bimanual policy; primary-table-checked; paper date 2026-12-01. Full success rate: 4.38%. Checked Table 2. The 0.44 billion parameter policy uses no pretraining. Five-capability aggregate including Open. [Original results](https://arxiv.org/html/2612.01138)

[Source 1](https://arxiv.org/html/2612.01138) · [Source 2](https://arxiv.org/abs/2612.01138)

## UnloadBench

[UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing](https://arxiv.org/abs/2612.02100) · 2026-12-01 · Tables 2 and 3 on UnloadBench.

Evaluates complete unloading jobs through a simulation ledger that checks delivery, damage and disturbance using privileged state withheld from the controller.

**Interpretation limits.** The 1,000 scenes span four difficulty levels. The benchmark invalidates physically inconsistent episodes and scores throughput separately.


[Source 1](https://arxiv.org/html/2612.02100) · [Source 2](https://arxiv.org/abs/2612.02100)

## UAV-ON 2.0

[UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation](https://arxiv.org/abs/2612.01021) · 2026-12-01 · Sections 3.2 and 3.3 and Tables 2 and 3 on UAV-ON 2.0.

Couples semantic target search to trajectory planning and flight execution. Separate settings introduce occlusion and target motion.

**Interpretation limits.** The 4,000 episodes span 20 map families and 35 scene instances. Oracle visibility and a safe approach measure different events.


[Source 1](https://arxiv.org/html/2612.01021) · [Source 2](https://arxiv.org/abs/2612.01021)

## HoloAgent-1

[HoloAgent-1 Technical Report](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) · 2026-12 · Table 4 of the December 21 arXiv submission covers 2,100 episodes and a four-category view of 1,700. Table 5 repeats the earlier 210-episode study.

A planner uses live observations, tool feedback and task memory to delegate manipulation, navigate and coordinate multiple robots. Offline review revises tools and control logic.

**Interpretation limits.** The full study gives each dimension equal weight. The demonstration with five physical robots is separate. The public setup for HoloAgent-0 does not verify the newer implementation.

- **robodojo / HoloAgent-1 + HWM-0 · Mid-trained**: 47.98 Task progress score; Primary · Hybrid execution · GPT-6 Astra medium; primary-table-checked; paper date 2026-12. Full success rate: 39.5%. Original report Table 4, arXiv Table 5. This 210-episode subset uses GPT-6 Astra medium. See the separate full evaluation. [Original results](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf)
- **robodojo / HoloAgent-1 + HWM-0 · Post-trained**: 60.18 Task progress score; Primary · Hybrid execution · GPT-6.2 Astra medium; primary-table-checked; paper date 2026-12. Full success rate: 53.33%. Original report Table 4, arXiv Table 5. This 210-episode subset uses GPT-6.2 Astra medium. See the separate full evaluation. [Original results](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf)
- **robodojo / Standalone HWM-0**: 52.95 Task progress score; Primary · Horizon · Four dimensions excluding Open; primary-table-checked; paper date 2026-12-21. Full success rate: 45.77%. Checked Table 4. Equal dimension weights across 1,700 simulated episodes. Separate from the 210-episode subset. [Original results](https://arxiv.org/html/2612.35204v1)
- **robodojo / HoloAgent-1 + HWM-0**: 61.11 Task progress score; Primary · Horizon · Four dimensions excluding Open; primary-table-checked; paper date 2026-12-21. Full success rate: 53.98%. Checked Table 4. Equal dimension weights across 1,700 simulated episodes. Separate from the 210-episode subset. [Original results](https://arxiv.org/html/2612.35204v1)
- **robodojo / Standalone HWM-0**: 48.41 Task progress score; Primary · Horizon · Five dimensions including Open; primary-table-checked; paper date 2026-12-21. Full success rate: 41.72%. Checked Table 4. Equal dimension weights across 2,100 simulated episodes. Separate from the 210-episode subset. [Original results](https://arxiv.org/html/2612.35204v1)
- **robodojo / HoloAgent-1 + HWM-0**: 58.24 Task progress score; Primary · Horizon · Five dimensions including Open; primary-table-checked; paper date 2026-12-21. Full success rate: 51.18%. Checked Table 4. Equal dimension weights across 2,100 simulated episodes. Separate from the 210-episode subset. [Original results](https://arxiv.org/html/2612.35204v1)

[Source 1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) · [Source 2](https://github.com/HorizonRobotics/HoloAgent) · [Source 3](https://arxiv.org/html/2612.35204v1)

## Versal

[Versal: Generalizable, Language-Steerable Control Across Every Robot](https://latentversetech.com/assets/docs/versal_technical_report.pdf) · 2026-12 · Sections 3.1 to 3.4 cover physical trials, 1,800 atomic instruction tests per checkpoint, precision adaptation and integrated agent execution.

Trains a dual-camera controller on public demonstrations with detailed language supervision. A shared tool-center-point action space supports different arms. A separate agent can plan and monitor subtasks asynchronously.

**Interpretation limits.** Table 2 tests the pretrained checkpoint without RoboDojo fine-tuning. Table 3 uses 30 paired-instruction hardware trials. Results with a planner include additional inference and feedback.

- **versalscope / Versal · ARX X5**: 16.1 Success (%); Primary · Pretrained · success; primary-table-checked; paper date 2026-12. Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 1080 trials. Instruction following scores the trajectory. Success checks task completion. [Original results](https://latentversetech.com/assets/docs/versal_technical_report.pdf)
- **versalscope / Versal · ARX X5**: 23 Instruction following (0–100); Primary · Pretrained · instruction; primary-table-checked; paper date 2026-12. Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 1080 trials. Instruction following scores the trajectory. Success checks task completion. [Original results](https://latentversetech.com/assets/docs/versal_technical_report.pdf)
- **versalscope / Versal · Franka 2F-85**: 8.9 Success (%); Primary · Pretrained · success; primary-table-checked; paper date 2026-12. Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. [Original results](https://latentversetech.com/assets/docs/versal_technical_report.pdf)
- **versalscope / Versal · Franka 2F-85**: 16.9 Instruction following (0–100); Primary · Pretrained · instruction; primary-table-checked; paper date 2026-12. Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. [Original results](https://latentversetech.com/assets/docs/versal_technical_report.pdf)
- **versalscope / Versal · Tianji Marvin**: 7.5 Success (%); Primary · Pretrained · success; primary-table-checked; paper date 2026-12. Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. [Original results](https://latentversetech.com/assets/docs/versal_technical_report.pdf)
- **versalscope / Versal · Tianji Marvin**: 17.1 Instruction following (0–100); Primary · Pretrained · instruction; primary-table-checked; paper date 2026-12. Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. [Original results](https://latentversetech.com/assets/docs/versal_technical_report.pdf)

[Source 1](https://latentversetech.com/assets/docs/versal_technical_report.pdf) · [Source 2](https://latentversetech.com/blog/versal.html) · [Source 3](https://github.com/LatentVerseTech/Versal) · [Source 4](https://github.com/LatentVerseTech/VersalScope)

## Harness²

[Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846) · 2026-11-30 · Method and evaluation sections or original results tables

An outer coding agent builds task-specific visual localizers and visuomotor skills in simulation for a second agent to use at execution.

**Interpretation limits.** The 69.0% first-attempt mean in Table 2 covers eight precision tasks. It is a subset success rate and cannot be compared to aggregate RoboDojo progress. Two physical insertion tasks are separate.


[Source 1](https://arxiv.org/html/2611.41846) · [Source 2](https://arxiv.org/abs/2611.41846) · [Source 3](https://galaxygeneralrobotics.github.io/Harness-2/)

## LBJ-Bench

[Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs](https://arxiv.org/abs/2611.41406) · 2026-11-30 · Method and evaluation sections or original results tables

Varies whether household hazards are visible, verbally specified or both, and observes how manipulation policies and tool-using agents respond.

**Interpretation limits.** A low rate of adverse outcomes can reflect low task competence. Interpret outcomes together with task completion and refusal behavior.


[Source 1](https://arxiv.org/html/2611.41406) · [Source 2](https://arxiv.org/abs/2611.41406)

## RoboBuilder

[RoboBuilder: A Precision Assembly Benchmark for Robot Foundation Models](https://arxiv.org/abs/2611.41336) · 2026-11-30 · Method and evaluation sections or original results tables

Evaluates assembly against metric placement tolerances and compares text and projected design goals on short and multi-stage tasks.

**Interpretation limits.** A looser tolerance changes the definition of success. The two physical assemblies provide qualitative evidence only.


[Source 1](https://arxiv.org/html/2611.41336) · [Source 2](https://arxiv.org/abs/2611.41336) · [Source 3](https://vineet2104.github.io/RoboBuilder/)

## CaAP

[CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation](https://arxiv.org/abs/2611.40563) · 2026-11-30 · Method and evaluation sections or original results tables

Lets a program decide when to observe execution and when to return control to an agent. It collects reusable tools and lessons between trials.

**Interpretation limits.** Final-state and ever-achieved success differ. The adapted program uses online trials and validation before evaluation. The hardware study uses a mobile bimanual platform.

- **libero-pro / CaAP · Final state**: 49.6 Success (%); Primary · CaAP Final state; primary-table-checked; paper date 2026-11-30. Checked Table 1. Zero-shot evaluation at the end of a trial. DeepSeek-V4.1-Flash-1017. P and T follow the paper columns. [Original results](https://arxiv.org/html/2611.40563)
- **libero-pro / CaAP · Ever achieved**: 53.9 Success (%); Primary · CaAP Ever achieved; primary-table-checked; paper date 2026-11-30. Checked Table 1. Zero-shot evaluation counting success at any point. DeepSeek-V4.1-Flash-1017. P and T follow the paper columns. [Original results](https://arxiv.org/html/2611.40563)
- **libero-pro / CaAP · Adapted**: 73.1 Success (%); Primary · CaAP Adapted; primary-table-checked; paper date 2026-11-30. Checked Table 2. Fifteen online adaptation trials and validation, totaling 34 rollouts per task before evaluation. DeepSeek-V4.1-Flash-1017. P and T follow the paper columns. [Original results](https://arxiv.org/html/2611.40563)

[Source 1](https://arxiv.org/html/2611.40563) · [Source 2](https://arxiv.org/abs/2611.40563) · [Source 3](https://hollow2003.github.io/CaAP-ProjectPage/)

## MAUNA

[Physical Coding for Brownfield Laboratory Automation with Multi-Modal Agentic Mobile AI Robot](https://arxiv.org/abs/2612.00384) · 2026-11-30 · Official abstract and bibliographic record

Maps spoken and handwritten instructions to registered robot skills through a layered control system for existing workspaces.

**Interpretation limits.** The abstract describes three physical demonstrations at separate stations. It gives no standardized benchmark or comparative success rate.


[Source 1](https://arxiv.org/abs/2612.00384)

## AgentAssemble

[AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798) · 2026-11-30 · Method and evaluation sections or original results tables

Assembles articulated assets from part meshes and kinematic templates. An inner loop checks each assembly and an outer loop revises the reusable skill instructions from earlier failures.

**Interpretation limits.** Table 2 covers 40 held-out objects. The improvement concerns the skill procedure and simulated joint geometry. It does not establish policy weight updates or physical assembly success.


[Source 1](https://arxiv.org/html/2611.40798v2) · [Source 2](https://arxiv.org/html/2611.40798) · [Source 3](https://arxiv.org/abs/2611.40798) · [Source 4](https://alaya-lab.github.io/AgentAssemble/)

## Towards Agentic Embodied Intelligence

[Towards Agentic Embodied Intelligence](https://arxiv.org/abs/2611.40518) · 2026-11-30 · Survey taxonomy and interface comparisons in Tables 1–4

Organizes embodied autonomy by how systems represent plans, condition on observations and connect decisions to action generators.

**Interpretation limits.** The proposed autonomy levels classify architectures. A level alone gives no measured success rate or guarantee of deployment reliability.


[Source 1](https://arxiv.org/html/2611.40518) · [Source 2](https://arxiv.org/abs/2611.40518) · [Source 3](https://agenticei.github.io/AEI-Survey-page/)

## RoboVerify

[RoboVerify: A Self-Verification Harness for Agentic Robotics](https://arxiv.org/abs/2611.40769) · 2026-11-30 · Method and evaluation sections or original results tables

Samples multiple recovery actions and verifies them before allowing a tool-using agent to continue from a failed policy state.

**Interpretation limits.** The 520 episodes begin at failures of earlier policies. Recovery probability is conditional on this selection, and the three suites use different budgets.


[Source 1](https://arxiv.org/html/2611.40769) · [Source 2](https://arxiv.org/abs/2611.40769) · [Source 3](https://roboverify.github.io/)

## WB-RSI

[WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697) · 2026-11-30 · Method and evaluation sections or original results tables

Reuses verified experience to guide active observation and whole-body manipulation, with guards on when earlier solutions apply.

**Interpretation limits.** Fixed-base color and depth perception tests and simulated contact proxies differ from the five physical tasks on a Unitree G1.


[Source 1](https://arxiv.org/html/2611.41697) · [Source 2](https://arxiv.org/abs/2611.41697) · [Source 3](https://ytydt-reuz.github.io/WB-RSI-Website/)

## RoMA

[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797) · 2026-11-30 · Method and evaluation on LIBERO-Pro, RoboLab-120

Generates executable environments with success checks and uses them to train a multimodal model to issue primitive robot actions from camera and robot inputs.

**Interpretation limits.** The training pool scales to 5,000 generated environments without human demonstrations. Held-out simulators and physical transfer have separate test conditions.

- **libero-pro / RoMA-27B**: 56.1 Success (%); Primary · Zero-shot transfer · three suites; primary-table-checked; paper date 2026-11-30. Checked Table 3. 3,000 rollouts across position and task perturbations, with 500 trials per suite and perturbation. No LIBERO or MuJoCo training. [Original results](https://arxiv.org/pdf/2611.41797)
- **robolab / RoMA-27B**: 39.3 Success (%); Primary · Zero-shot transfer; primary-table-checked; paper date 2026-11-30. Checked Table 4. 1,200 episodes with ten attempts per task. The graded subtask score of 53.0 is a different metric. [Original results](https://arxiv.org/pdf/2611.41797)

[Source 1](https://arxiv.org/pdf/2611.41797) · [Source 2](https://arxiv.org/abs/2611.41797) · [Source 3](https://vlm-as-policy.github.io/RoMA)

## WorldOlympiad 2.0

[WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](https://arxiv.org/abs/2611.41757) · 2026-11-30 · Method and evaluation under the conditions described in the primary study

Generates checked reference scenes and adapts evaluation to each simulator interface. Continuous trajectories reveal timing and path errors that a frame rating can miss.

**Interpretation limits.** Five models each run on 400 public and 100 constructed cases from a larger pool. Comparisons across embodiments require checking which episodes overlap.


[Source 1](https://arxiv.org/html/2611.41757) · [Source 2](https://arxiv.org/abs/2611.41757) · [Source 3](https://alibaba-damo-academy.github.io/WorldOlympiad/#v2)

## SimScale

[SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning](https://arxiv.org/abs/2611.41502) · 2026-11-30 · Method and evaluation under the conditions described in the primary study

Adapts one simulated demonstration per task to many generated object geometries and initial poses, producing training trajectories for image-based policies.

**Interpretation limits.** The authors run more than 5,000 physical trials across three bimanual tasks and two policy architectures. The number of synthetic trajectories differs from the number of physical tests.


[Source 1](https://arxiv.org/html/2611.41502) · [Source 2](https://arxiv.org/abs/2611.41502) · [Source 3](https://simscale-agentic.github.io/)

## Code2RSI

[Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models](https://arxiv.org/abs/2611.40749) · 2026-11-30 · Method and evaluation under the conditions described in the primary study

Executes generated simulation programs and uses task feedback to repair individual scenes and revise reusable routines for future scenes.

**Interpretation limits.** Three reconstruction and interaction domains assess the effect of repeated updates. The persistent changes occur in the agent routines.


[Source 1](https://arxiv.org/html/2611.40749) · [Source 2](https://arxiv.org/abs/2611.40749) · [Source 3](https://aigeeksgroup.github.io/Code2RSI)

## Pixel Code Policy

[Pixel Code Policy: Discovering Simple Visuomotor Programs from Demonstrations](https://arxiv.org/abs/2611.40331) · 2026-11-30 · Table III and Table S3 on RoboTwin 2.0.

Uses demonstrations to search for executable visuomotor programs that run directly from visual observations.

**Interpretation limits.** The 50-task result uses clean scenes for development and testing. Depth-enabled and jointly trained baselines have different inputs and training conditions.

- **robotwin / Pixel Code Policy**: 78.24 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-11-30. Checked Table III. 100 expert-feasible scenes per task for all 50 tasks. No randomized evaluation in this table. [Original results](https://arxiv.org/html/2611.40331)

[Source 1](https://arxiv.org/html/2611.40331) · [Source 2](https://arxiv.org/abs/2611.40331) · [Source 3](https://jianghanxiao.github.io/pixel-code-policy/)

## Embodied Virtual-to-Real Agents

[Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds](https://arxiv.org/abs/2611.39809) · 2026-11-29 · Survey framework and comparison of research directions

Organizes work on virtual environments, embodied agents and repeated self-improvement by the evidence available for each stage of transfer.

**Interpretation limits.** This survey proposes a conceptual framework. It does not supply a new evaluated robot checkpoint.


[Source 1](https://arxiv.org/html/2611.39809) · [Source 2](https://arxiv.org/abs/2611.39809)

## Grounded RSI

[Grounded Recursive Self-Improvement of Robot Agents](https://arxiv.org/abs/2611.39595) · 2026-11-29 · Method and evaluation sections or original results tables

Rewrites a frozen language model’s textual instructions using measured robot observations and retains changes through paired validation.

**Interpretation limits.** The simulated arm gains transfer to held-out task families. Evidence for improving the revision procedure itself is inconclusive and contact failures remain.


[Source 1](https://arxiv.org/html/2611.39595) · [Source 2](https://arxiv.org/abs/2611.39595)

## Agentic Robotics

[Agentic Robotics: A Functional Perspective](https://arxiv.org/abs/2611.39572) · 2026-11-29 · Survey framework in Sections 2–6

Analyzes how state representation, action interfaces, decision making and execution feedback determine which capabilities a robot can coordinate.

**Interpretation limits.** The survey compares functional roles across systems with different physical constraints. It supplies no controlled head-to-head policy evaluation.


[Source 1](https://arxiv.org/html/2611.39572) · [Source 2](https://arxiv.org/abs/2611.39572)

## STRING

[STRING: A Schema-Thinking Robot Agent That Learns from Embodied Experience in a Multiphysics World](https://arxiv.org/abs/2611.39251) · 2026-11-29 · Method and evaluation sections or original results tables

Builds reusable physical schemas from exploration in a multiphysics simulator with access to contact reactions and solver state.

**Interpretation limits.** Solver feedback supplies information unavailable to an ordinary camera-only controller. Table 3 separately tests transfer to a real robot.


[Source 1](https://arxiv.org/html/2611.39251) · [Source 2](https://arxiv.org/abs/2611.39251) · [Source 3](https://string-1-0.github.io/)

## Recursive Hardware Improvement

[Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware](https://arxiv.org/abs/2611.39816) · 2026-11-29 · Mechanism revision and hardware transfer on MuJoCo.

Uses failures to revise both robot hardware and the programs that control it. The agent evaluates each modified design before making another change.

**Interpretation limits.** A physical box lift with newly designed gripper sleeves illustrates transfer on one task. Simulation explores a wider design space.


[Source 1](https://arxiv.org/html/2611.39816) · [Source 2](https://arxiv.org/abs/2611.39816)

## CaTS

[Code as Tactile Supervisor: Grounding Robot Agents with Demonstration Priors and Tactile Supervision](https://arxiv.org/abs/2611.38632) · 2026-11-28 · Method and evaluation sections or original results tables

Extracts a stage plan from one color and depth demonstration and compiles tactile supervisors that check local contact patterns during execution.

**Interpretation limits.** The six physical tasks and twenty simulation tasks use different denominators. Cross-sensor transfer requires adapting the raw observations to the tactile interface.


[Source 1](https://arxiv.org/html/2611.38632) · [Source 2](https://arxiv.org/abs/2611.38632) · [Source 3](https://iairplane.github.io/tactile_agent_page/)

## SafeCasa

[SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation](https://arxiv.org/abs/2611.38430) · 2026-11-28 · Method and evaluation sections or original results tables

Labels household manipulation trajectories by both task outcome and physical safety, including when drops and collisions begin.

**Interpretation limits.** Teleoperated and generated trajectories have a separate split from policy rollouts. A correct success prediction alone does not establish hazard recognition.


[Source 1](https://arxiv.org/html/2611.38430) · [Source 2](https://arxiv.org/abs/2611.38430)

## EgoOddball

[EgoOddball: Watching or Waiting? Auditing Early Warning in Robot Failure Detection](https://arxiv.org/abs/2611.38981) · 2026-11-28 · Fixed configurations, clock controls and GR00T replication · EgoOddball

Compares visual failure monitors with elapsed-time and state-action baselines under different termination rules.

**Interpretation limits.** On 1,248 Carrot and Spoon episodes the visual increment is 0.0035 AUROC. The study does not establish that intervention prevents failure.


[Source 1](https://arxiv.org/html/2611.38981) · [Source 2](https://arxiv.org/abs/2611.38981)

## EmbodiedMonitor

[EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?](https://arxiv.org/abs/2611.37053) · 2026-11-27 · Method and evaluation sections or original results tables

Aligns self-assessments before, during and after execution with simulator state to test progress judgments and confidence under disruptions.

**Interpretation limits.** Pooled discrimination and within-trajectory discrimination differ. Calibration on the simulated tasks does not measure physical deployment reliability.


[Source 1](https://arxiv.org/html/2611.37053) · [Source 2](https://arxiv.org/abs/2611.37053)

## Gated RSI

[Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation](https://arxiv.org/abs/2611.36868) · 2026-11-27 · Method and evaluation sections or original results tables

Adapts the training program from earlier attempts and keeps a new policy and its program together only after a performance check.

**Interpretation limits.** Evaluation on Goal and Spatial separates official starting states from fresh scenes held out of the practice loop. These subsets cannot establish a full-suite score.


[Source 1](https://arxiv.org/html/2611.36868) · [Source 2](https://arxiv.org/abs/2611.36868) · [Source 3](https://gated-rsi.pages.dev)

## SReWAM

[SReWAM: JEPA-Written TTT-Memory for One-Step World-Action Models](https://arxiv.org/abs/2611.36798) · 2026-11-27 · Method and evaluation sections or original results tables

Writes predictive visual features into memory and retrieves them inside a single action denoising evaluation using the current observation.

**Interpretation limits.** LIBERO-Plus compares one and four denoising steps. RoboTwin covers four selected Clean tasks.

- **libero-plus / SReWAM**: 86 Success (%); Primary · Wrapper-explicit memory; primary-table-checked; paper date 2026-11-27. Checked Table 1. One denoising steps with the same memory variant. [Original results](https://arxiv.org/html/2611.36798)
- **libero-plus / SReWAM**: 86.3 Success (%); Primary · Wrapper-explicit memory; primary-table-checked; paper date 2026-11-27. Checked Table 1. Four denoising steps with the same memory variant. [Original results](https://arxiv.org/html/2611.36798)
- **robotwin / SReWAM**: 86.25 Success (%); Primary · One denoising step; primary-table-checked; paper date 2026-11-27. Checked Table 2. Wrapper-explicit variant evaluated only on four selected Clean tasks. [Original results](https://arxiv.org/html/2611.36798)

[Source 1](https://arxiv.org/html/2611.36798) · [Source 2](https://arxiv.org/abs/2611.36798)

## RALLY

[Structuring Robotic Harnesses Through Adversarial and Collaborative Play](https://arxiv.org/abs/2611.37676) · 2026-11-27 · Robustness and transfer experiments (LIBERO, LIBERO-Plus, LIBERO-Pro).

Pairs a code-writing robot agent with an adversarial proposer that generates variations and related tasks to uncover brittle programs.

**Interpretation limits.** Transfer to new tasks and robustness to variations are distinct tests. The physical trials use policies refined in simulation.


[Source 1](https://arxiv.org/html/2611.37676) · [Source 2](https://arxiv.org/abs/2611.37676) · [Source 3](https://rally-robot.github.io/)

## COMPASS · compiled task fields

[COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields](https://arxiv.org/abs/2611.37941) · 2026-11-27 · Action steering and controller ablations.

Compiles language instructions and scene evidence into a stateful potential field that steers action selection by a dexterous policy.

**Interpretation limits.** The controller supplies motor skills while the agent specifies preferences before execution. Transfer depends on the available skills.


[Source 1](https://arxiv.org/html/2611.37941) · [Source 2](https://arxiv.org/abs/2611.37941) · [Source 3](https://compass-field.github.io)

## RoboMite

[RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies](https://arxiv.org/abs/2611.37041) · 2026-11-27 · Tables 2 to 4 on RoboMite.

Links later manipulation tasks to facts encountered during earlier tasks. The agent must recover past actions, incidental observations, evidence and recurring preferences.

**Interpretation limits.** The offline dependency questions isolate recall. Full-sequence completion also depends on object grounding and execution.


[Source 1](https://arxiv.org/html/2611.37041) · [Source 2](https://arxiv.org/abs/2611.37041)

## Predictive Code Worlds

[Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents](https://arxiv.org/abs/2611.36808) · 2026-11-27 · Table 1 and disturbance tests on LIBERO-Pro, BEHAVIOR-1K, robosuite.

Writes an executable model of task state and expected action effects. The agent uses prediction errors to detect unexpected disturbances and recover.

**Interpretation limits.** The 80-task comparison uses held-out seeds without injected disturbances. Recovery under disruption has a separate protocol.

- **libero-pro / Predictive Code Worlds**: 89.4 Success (%); Primary · Undisturbed evaluation; primary-table-checked; paper date 2026-11-27. Checked Table 1. Qwen3.8-Flash with self-improvement. Held-out seeds without additional disturbance. [Original results](https://arxiv.org/html/2611.36808)

[Source 1](https://arxiv.org/html/2611.36808) · [Source 2](https://arxiv.org/abs/2611.36808)

## SeGo-WAM

[SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice](https://arxiv.org/abs/2611.35609) · 2026-11-26 · Method and evaluation sections or original results tables

Predicts future semantics, depth and actions together. Appearance prediction supplies training supervision. Deployment retains color observations for semantic features and drops the color generation stream.

**Interpretation limits.** Simulated tasks use ground-truth depth. Hardware uses estimated depth. The clean-action experiment also pretrains visual encoders on randomized observations. Its randomization test differs from training on both demonstration sets.

- **libero / SeGo-WAM**: 99.3 Success (%); Primary · Color and ground-truth depth · four suites; primary-table-checked; paper date 2026-11-26. Checked Table 2 and Table S1. Simulation supplies ground-truth depth alongside color. No large-scale embodied action pretraining. The same checkpoint transfers to Plus without further tuning. [Original results](https://arxiv.org/html/2611.35609)
- **libero-plus / SeGo-WAM**: 79.7 Success (%); Primary · Color and ground-truth depth · transfer; primary-table-checked; paper date 2026-11-26. Checked Table 2 and Table S1. Simulation supplies ground-truth depth alongside color. Trial-weighted success across seven perturbation types with the unchanged LIBERO checkpoint. [Original results](https://arxiv.org/html/2611.35609)
- **robotwin / SeGo-WAM · C2R**: 73.12 Success (%); Primary · Color and ground-truth depth · C2R; primary-table-checked; paper date 2026-11-26. C2C 91.04%, C2R 55.2%. Checked Section 4.1 and Tables 1 and S1. Simulation supplies ground-truth depth alongside color. Clean demonstrations only. Frozen visual encoders saw clean and randomized observations without actions. Equal weighting of Easy and Hard. [Original results](https://arxiv.org/html/2611.35609)
- **robotwin / SeGo-WAM · Full**: 94.06 Success (%); Primary · Color and ground-truth depth · Full; primary-table-checked; paper date 2026-11-26. Checked Section 4.1 and Tables 1 and S1. Simulation supplies ground-truth depth alongside color. Training includes clean and randomized demonstrations. Both tests are in distribution. Equal weighting of Easy and Hard. Clean test 94.54%, randomized test 93.58%. [Original results](https://arxiv.org/html/2611.35609)

[Source 1](https://arxiv.org/html/2611.35609) · [Source 2](https://arxiv.org/abs/2611.35609) · [Source 3](https://rainyrobo.github.io/SeGo-WAM/)

## LEAP

[LEAP: Lean as Policy for Verifiable Robot Control](https://arxiv.org/abs/2611.36564) · 2026-11-26 · Tables 2 and 3 and transfer evaluation on LIBERO-Pro, RoboDojo, RoboCasa365.

Expresses feasible actions in Lean and samples joint commands from verified action families. A new plan can incorporate feedback from execution.

**Interpretation limits.** Table 2 compares open-loop control with one replan across 50 instances per suite. Formal feasibility applies to the modeled constraints.

- **libero-pro / LEAP · Open loop**: 61.5 Success (%); Primary · Lean action families; primary-table-checked; paper date 2026-11-26. Checked Table 2. Claude Opus 5.5, 50 instances per suite. Open loop execution. [Original results](https://arxiv.org/html/2611.36564)
- **libero-pro / LEAP · One replan**: 95 Success (%); Primary · Lean action families; primary-table-checked; paper date 2026-11-26. Checked Table 2. Claude Opus 5.5, 50 instances per suite. One replan execution. [Original results](https://arxiv.org/html/2611.36564)

[Source 1](https://arxiv.org/html/2611.36564) · [Source 2](https://arxiv.org/abs/2611.36564) · [Source 3](https://lean-as-policy.github.io/)

## DiNBV-Grasp

[DiNBV-Grasp: Real-Time, Distance-Aware Two-Stage Next-Best-View Planning for Robotic Grasping](https://arxiv.org/abs/2611.36201) · 2026-11-26 · Tables 1 and 2 · PartNet-Mobility, SAPIEN

Conditions selection of the next camera view on object distance before estimating a grasp.

**Interpretation limits.** Distance changes depth quality and occlusion. The simulation and real clutter experiments cover separate scenes.


[Source 1](https://arxiv.org/html/2611.36201) · [Source 2](https://arxiv.org/abs/2611.36201)

## RehearsalWorld

[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288) · 2026-11-25 · Method and evaluation sections or original results tables

Refines point trajectories from an initial color and depth observation and a sequence of actions. Object grouping and grasp memory constrain three-dimensional motion before video synthesis.

**Interpretation limits.** Tables 1 and 2 evaluate contact consistency, motion errors and generated videos. The image quality scores do not measure closed-loop control.


[Source 1](https://arxiv.org/html/2611.34288) · [Source 2](https://arxiv.org/abs/2611.34288) · [Source 3](https://metaengine-world.github.io/RehearsalWorld/)

## M²-WAM

[M²-WAM: Efficient Hierarchical Memory Across Modalities and Timescales for World-Action Models](https://arxiv.org/abs/2611.33710) · 2026-11-25 · Method and evaluation sections or original results tables

Stores recent observations and executed action prefixes in bounded queues. Gated updates consolidate evicted entries into fixed-size associative memory for later action generation.

**Interpretation limits.** Five selected MIKASA-Robo tasks, nine RMBench tasks and general bimanual manipulation test different uses of history. The three physical tasks use 50 consecutive trials per policy and task.

- **rmbench / M²-WAM**: 65.78 Success (%); Primary · Hierarchical visual and action memory; primary-table-checked; paper date 2026-11-25. Checked Section 4.1 and Table 2. Average across nine tasks that require a single past observation or accumulated history. Real robot tests use a separate trial budget. [Original results](https://arxiv.org/html/2611.33710)
- **robotwin / M²-WAM**: 91.24 Success (%); Primary · Hierarchical memory · paper evaluation; primary-table-checked; paper date 2026-11-25. Checked Section 4.1 and Table 3. One multi-task policy trains on 50 clean and 500 randomized demonstrations per task across all 50 tasks. The mean combines clean and randomized success with 100 episodes per task. The table does not establish a matching ranked submission. Clean test 91.78%, randomized test 90.7%. [Original results](https://arxiv.org/html/2611.33710)

[Source 1](https://arxiv.org/html/2611.33710) · [Source 2](https://arxiv.org/abs/2611.33710)

## RoboEvo²

[RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution](https://arxiv.org/abs/2611.34675) · 2026-11-25 · Method and evaluation sections or original results tables

Turns policy failures into searches for executable skills. Verified trajectories feed back into policy training, with a separate hybrid mode that can still call the harness.

**Interpretation limits.** Clean-to-randomized RoboTwin transfer includes automatically generated data. The eight-setting LIBERO-PRO mean also covers Spatial and Object, which the four-setting summary omits.

- **robotwin / RoboEvo² · standalone**: 77.5 Success (%); Primary · Clean and generated data · standalone; primary-table-checked; paper date 2026-11-25. Checked Table 1. Clean-to-randomized transfer using 2,500 Clean and 5,000 automatically generated examples. The hybrid retains the harness. [Original results](https://arxiv.org/html/2611.34675)
- **libero-pro / RoboEvo² · standalone**: 94.8 Success (%); Primary · Eight settings · standalone; primary-table-checked; paper date 2026-11-25. Checked Table 2. Policy trained with proximal policy optimization. Avg. 8 includes all four suites under both shifts. Avg. 4 covers only Goal and LIBERO-10. [Original results](https://arxiv.org/html/2611.34675)
- **robotwin / RoboEvo² · hybrid**: 87.4 Success (%); Primary · Clean and generated data · hybrid; primary-table-checked; paper date 2026-11-25. Checked Table 1. Clean-to-randomized transfer using 2,500 Clean and 5,000 automatically generated examples. The hybrid retains the harness. [Original results](https://arxiv.org/html/2611.34675)
- **libero-pro / RoboEvo² · hybrid**: 96.8 Success (%); Primary · Eight settings · hybrid; primary-table-checked; paper date 2026-11-25. Checked Table 2. Policy trained with proximal policy optimization. Avg. 8 includes all four suites under both shifts. Avg. 4 covers only Goal and LIBERO-10. [Original results](https://arxiv.org/html/2611.34675)

[Source 1](https://arxiv.org/html/2611.34675) · [Source 2](https://arxiv.org/abs/2611.34675) · [Source 3](https://kaiknower.github.io/RoboEvo2/)

## RegHarness

[RegHarness: Regulating What Code-as-Policy Agents Keep from Steps to Skills](https://arxiv.org/abs/2611.33739) · 2026-11-25 · Table 1 and Table S4 (LIBERO-PRO).

Regulates changes to robot programs between runs and records which revisions affect skills, execution rules and task information.

**Interpretation limits.** The study counts 158 successes over 180 paired trials across three suites. It uses camera extrinsics and depth and omits Long.

- **libero-pro / RegHarness**: 87.8 Success (%); Primary · Verifier and auditor; primary-table-checked; paper date 2026-11-25. Checked Table 1. 158 of 180 paired trials over Object, Goal and Spatial. Position and Task shifts only. Includes camera extrinsics and depth. [Original results](https://arxiv.org/html/2611.33739)

[Source 1](https://arxiv.org/html/2611.33739) · [Source 2](https://arxiv.org/abs/2611.33739)

## DemoFoundry

[DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](https://arxiv.org/abs/2611.34671) · 2026-11-25 · Demonstration generation and transfer on MuJoCo.

Combines programmatic scene construction and generative rendering to produce robot demonstrations from aligned proxy and reference videos.

**Interpretation limits.** Matching demonstration counts controls data volume. Synthesized appearance and actual physical interaction remain distinct sources of evidence.


[Source 1](https://arxiv.org/html/2611.34671) · [Source 2](https://arxiv.org/abs/2611.34671) · [Source 3](https://robbinw.github.io/DemoFoundry-Web)

## DTU-Bench

[Dynamic Task Update Benchmark (DTU-Bench): Evaluating Runtime Task Adaptation in Robotic Manipulation](https://arxiv.org/abs/2611.34538) · 2026-11-25 · Tables 1 to 3 on LIBERO, DTU-Bench.

Changes instructions at different execution stages and tracks whether policies continue the prior goal after a revision.

**Interpretation limits.** The 40 updates cover seven types and three stages. Starting with the revised goal leaves the robot in a different state from switching during execution.


[Source 1](https://arxiv.org/html/2611.34538) · [Source 2](https://arxiv.org/abs/2611.34538) · [Source 3](https://dtu-bench.github.io/)

## LUDIUS

[LUDIUS: A Benchmark for Embodied Social Intelligence in Everyday Human-Robot Interactions](https://arxiv.org/abs/2611.34328) · 2026-11-25 · Table 1 and evaluation protocol on LUDIUS.

Tests social judgment through both dialogue and robot behavior across simulated weeks of household interaction.

**Interpretation limits.** The six editions sample different contexts. Performance on a stated social rule may diverge from behavior during an episode.


[Source 1](https://arxiv.org/html/2611.34328) · [Source 2](https://arxiv.org/abs/2611.34328)

## WorldPhy

[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130) · 2026-11-25 · Tables 2 to 4 on WorldPhy.

Uses human judgments to train an evaluator for six aspects of physical plausibility and instruction following in generated robot scenes.

**Interpretation limits.** The 300 prompts and initial frames support comparisons of 13 video models. Video fidelity does not measure task completion by a controller.


[Source 1](https://arxiv.org/html/2611.34130) · [Source 2](https://arxiv.org/abs/2611.34130)

## SEEK · execution knowledge

[SEEK: Self-Evolution through Execution Knowledge for Robot-Use Agents](https://arxiv.org/abs/2611.33915) · 2026-11-25 · Table 2 on RoboDojo.

Retains measured effects from earlier attempts and revises reusable procedures to adapt to new scene conditions.

**Interpretation limits.** The five-attempt comparison averages five dimensions including Open. The other SEEK paper studies skill memory under partial observation.

- **robodojo / SEEK · execution knowledge**: 80.8 Task progress score; Primary · Five attempts; primary-table-checked; paper date 2026-11-25. Full success rate: 76.2%. Checked Table 2. Includes Open with five attempts and no demonstrations. Distinct from the official Agent protocol. [Original results](https://arxiv.org/html/2611.33915)

[Source 1](https://arxiv.org/html/2611.33915) · [Source 2](https://arxiv.org/abs/2611.33915) · [Source 3](https://zeyangguan.github.io/SEEK-Agentic-Robot-Manipulation/)

## Skeptic

[Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery](https://arxiv.org/abs/2611.33560) · 2026-11-25 · Paired skill refinement experiments on LIBERO-Pro.

Checks proposed explanations of physical failures before incorporating lessons into a shared skill library.

**Interpretation limits.** Matched revision budgets and frozen weights isolate program repair. Success on development cases can differ from performance on held-out starts.

- **libero-pro / Skeptic · Qwen3.8-27B**: 78.3 Success (%); Primary · Position and task; primary-table-checked; paper date 2026-11-25. Checked Table 1. 80 tasks with 50 held-out seeds per task. Mean over eight columns. [Original results](https://arxiv.org/html/2611.33560)

[Source 1](https://arxiv.org/html/2611.33560) · [Source 2](https://arxiv.org/abs/2611.33560)

## G0.7

[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822) · 2026-11-24 · Method and evaluation sections or original results tables

Caches observation latents for up to five minutes and trains on future video and actions. Fast mode skips video generation at deployment. Inverse dynamics mode can generate future video from the same weights.

**Interpretation limits.** Section 4 reports separate benchmark fine-tunes. Figure 7 gives a RoboDojo progress score of 41.46 and a clean-to-random RoboTwin success rate of 79.4%. The combined LIBERO measure includes three perturbation suites.


[Source 1](https://www.galaxea-ai.com/images/g07-model-v1/Galaxea_G0_7.pdf) · [Source 2](https://arxiv.org/abs/2611.31822) · [Source 3](https://www.galaxea-ai.com/en/model-g07.html) · [Source 4](https://www.galaxea-ai.com/en/news/galaxea-g07.html)

## PyRUA-Dex

[PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents](https://arxiv.org/abs/2611.33144) · 2026-11-24 · Method and evaluation sections or original results tables

Uses parallel coding agents and shared memory to discover manipulation skills, distills them into a program and refines it on randomized layouts.

**Interpretation limits.** Bench2Dex reports 60.6% success and a composite score of 72.9. Separate hardware platforms achieved 86 of 110 and 47 of 80 trials. The programs run frozen on hardware.

- **bench2dex / PyRUA-Dex**: 60.6 Success (%); Primary · Four perturbation channels; primary-table-checked; paper date 2026-11-24. Checked Table 1. Mean task success over four channels using observation-driven programs. The separate composite score is 72.9. No demonstrations were supplied. [Original results](https://arxiv.org/html/2611.33144)

[Source 1](https://arxiv.org/html/2611.33144) · [Source 2](https://arxiv.org/abs/2611.33144) · [Source 3](https://vme0522.github.io/PyRUA-Dex/)

## SkillHarness

[SkillHarness: Execution-Aware Coordination with Plug-and-Play Skills for Long-Horizon Traversal](https://arxiv.org/abs/2611.32186) · 2026-11-24 · Obstacle coverage, supported commands and disturbance recovery.

Coordinates locomotion skills using execution feedback and retains environmental references while updating proprioception.

**Interpretation limits.** The traversal study separates obstacle coverage, command support and disturbance recovery. A supported obstacle does not guarantee completion of a combined route.


[Source 1](https://arxiv.org/html/2611.32186) · [Source 2](https://arxiv.org/abs/2611.32186)

## RoboHarness-RL

[RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation](https://arxiv.org/abs/2611.32016) · 2026-11-24 · Tables 1 to 3 (RoboTwin 2.0, LIBERO-Pro).

Trains a vision-language model to control robots through multiple turns of tool use with task outcomes as rewards.

**Interpretation limits.** Training is separate per benchmark. RoboTwin uses only clean training scenes. The perturbation study averages Task and Swap over 800 episodes.

- **robotwin / RoboHarness-RL · 9B**: 38 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-11-24. Checked Table 3. LiteHarness trained on clean scenes only. Each split has 250 episodes. [Original results](https://arxiv.org/html/2611.32016)
- **libero-pro / RoboHarness-RL · 9B**: 73.3 Success (%); Primary · Task and Swap; primary-table-checked; paper date 2026-11-24. Checked Table 2. 800 episodes across Task and Swap. Separate benchmark training. [Original results](https://arxiv.org/html/2611.32016)

[Source 1](https://arxiv.org/html/2611.32016) · [Source 2](https://arxiv.org/abs/2611.32016) · [Source 3](https://aim-uofa.github.io/RoboHarness-RL/)

## Atomic Policy

[Atomic Policy: Composing Atomic Manipulation Skills with Agentic Reasoning](https://arxiv.org/abs/2611.32813) · 2026-11-24 · Skill planning and recovery experiments on MolmoSpaces, MuJoCo.

Estimates a symbolic state and goal, plans a sequence of learned skills and corrects execution through observed feedback.

**Interpretation limits.** The skill vocabulary limits which plans can execute. Long-horizon recovery depends on recognizing when the active skill has failed.


[Source 1](https://arxiv.org/html/2611.32813) · [Source 2](https://arxiv.org/abs/2611.32813) · [Source 3](https://aaronzkd.github.io/atomic-policy/)

## MRBench

[MRBench: Benchmarking Physical Necessity Reasoning in Heterogeneous Multi-Robot Manipulation](https://arxiv.org/abs/2611.32803) · 2026-11-24 · Tables 2 and 3 on MRBench.

Changes the resources and reach available to a robot team while preserving the goal to test which members are necessary.

**Interpretation limits.** Eight tasks each have five configurations. Selecting the right team and executing a plan with that team are separate outcomes.


[Source 1](https://arxiv.org/html/2611.32803) · [Source 2](https://arxiv.org/abs/2611.32803) · [Source 3](https://showlab.github.io/MRBench/)

## DeCoNav-Act

[DeCoNav-Act: Benchmarking Collective Physical Capability in Multi-Robot Mobile Manipulation](https://arxiv.org/abs/2611.32683) · 2026-11-24 · Tables 2 to 4 on DeCoNav-Act.

Tests whether cooperating mobile manipulators leave the world in a state the next robot can use, including physical handoffs.

**Interpretation limits.** The benchmark includes 350 homogeneous and 150 heterogeneous cases. The 98 handoff trials start from a controlled state.


[Source 1](https://arxiv.org/html/2611.32683) · [Source 2](https://arxiv.org/abs/2611.32683)

## Follow-Bench 2.0

[Follow-Bench 2.0: An End-to-End 3D Benchmark for Socially-Aware Robot Person Following](https://arxiv.org/abs/2611.32579) · 2026-11-24 · Tables 2 and 3 on Follow-Bench 2.0.

Evaluates person following under crowds, occlusion and distractors while coupling visual tracking to movement planning.

**Interpretation limits.** Following from behind and beside the person impose different constraints. The operator trials use fixed scenario schedules.


[Source 1](https://arxiv.org/html/2611.32579) · [Source 2](https://arxiv.org/abs/2611.32579) · [Source 3](https://medlartea.github.io/follow-bench-v2/)

## Next-Manip

[Next-Manip: On-Demand Agent-Policy Collaboration for Robotic Manipulation](https://arxiv.org/abs/2611.32533) · 2026-11-24 · Tables 1, 2, 4 and 5 on RoboDojo.

Allocates control between a reasoning agent and a learned policy as the task progresses. The agent can take over when execution stalls.

**Interpretation limits.** Tables 1 and 2 average 12 selected tasks with 20 episodes each. Their task mean is distinct from the official category mean.

- **robodojo / Next-Manip**: 67.88 Task progress score; Primary · Task-weighted subset; primary-table-checked; paper date 2026-11-24. Full success rate: 59.58%. Checked Tables 1 and 2. 20 trials per task. The policy and planner share control. [Original results](https://arxiv.org/html/2611.32533)

[Source 1](https://arxiv.org/html/2611.32533) · [Source 2](https://arxiv.org/abs/2611.32533)

## ViTacLab

[ViTacLab: Physically Consistent Visuo-Tactile Simulation, Benchmarking, and Representation Learning for Robotic Manipulation](https://arxiv.org/abs/2611.32476) · 2026-11-24 · Tables II to IV on ViTacBench, ViTacSim.

Derives tactile images and sparse and dense contact forces from a physics solver. A pose-aware policy integrates different numbers of tactile inputs.

**Interpretation limits.** Table II tests representative simulated tasks. The hardware gripper study uses 50 trials per task. Blind grasping remains difficult.


[Source 1](https://arxiv.org/html/2611.32476) · [Source 2](https://arxiv.org/abs/2611.32476)

## Boundary-Aware Policy Learning

[Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation](https://arxiv.org/abs/2611.32238) · 2026-11-24 · Table 1 and Tables S1 and S3 on RoboTwin 2.0, RoboDojo.

Trains motor skills to make handoff states easier for a planning agent to reach and recognize. Exploration memory is frozen for evaluation.

**Interpretation limits.** RoboTwin training and exploration use clean scenes. The RoboDojo study covers 26 tasks in Generalization, Memory and Open.

- **robotwin / Boundary-Aware Policy Learning**: 95.6 Success (%); Primary · Clean-only exploration; primary-table-checked; paper date 2026-11-24. Checked Table 1. Data collection and exploration use clean scenes. Memory remains frozen at evaluation. [Original results](https://arxiv.org/html/2611.32238)
- **robotwin / Boundary-Aware Policy Learning**: 98.4 Success (%); Primary · Clean-only exploration; primary-table-checked; paper date 2026-11-24. Checked Table 1. Data collection and exploration use clean scenes. Memory remains frozen at evaluation. [Original results](https://arxiv.org/html/2611.32238)
- **robodojo / Boundary-Aware Policy Learning**: 69.2 Success (%); Primary · Task-weighted subset; primary-table-checked; paper date 2026-11-24. Checked Table 1 and Table S1. Generalization, Memory and Open only. Uses randomized layouts on generalization tasks. [Original results](https://arxiv.org/html/2611.32238)

[Source 1](https://arxiv.org/html/2611.32238) · [Source 2](https://arxiv.org/abs/2611.32238) · [Source 3](https://kaipengfang.github.io/bapl-agentic-manip)

## RoboClock

[Roboclock: A Unified Benchmark for Time-Aware Robotic Intelligence](https://arxiv.org/abs/2611.32233) · 2026-11-24 · Tables 1 to 4 on RoboClock.

Measures whether manipulation stays within time windows, responds before deadlines and meets throughput targets when inference delay counts.

**Interpretation limits.** The 60 tasks span five domains. Table 3 separates 45 fine-tuning tasks from 15 held-out tasks.


[Source 1](https://arxiv.org/html/2611.32233) · [Source 2](https://arxiv.org/abs/2611.32233)

## RoboProbe

[RoboProbe: Benchmarking Physical Plausibility of Robot World Models](https://arxiv.org/abs/2611.32152) · 2026-11-24 · Tables 1, 2 and 4 on RP-Bench.

Combines tracking, segmentation and geometric checks with targeted visual reasoning to detect physical violations in robot videos.

**Interpretation limits.** The five checks depend on visible evidence. The deformation analysis excludes identity mismatches that change the robot itself.


[Source 1](https://arxiv.org/html/2611.32152) · [Source 2](https://arxiv.org/abs/2611.32152) · [Source 3](https://harvard-ai-and-robotics-lab.github.io/roboprobe/)

## MARGIN

[MARGIN: A Risk-Aware Agent for Robot Program Refinement](https://arxiv.org/abs/2611.32093) · 2026-11-24 · Table 1 and transfer experiments on LIBERO-Pro, LIBERO-90, robosuite.

Uses the time remaining in the slowest successful rollout to identify brittle programs and prioritize repairs under a fixed execution budget.

**Interpretation limits.** The six-category mean excludes Long. Table 1 gives the eight-category mean including Long in parentheses.

- **libero-pro / MARGIN · 6 categories**: 99.1 Success (%); Primary · Position and task; primary-table-checked; paper date 2026-11-24. Checked Table 1. Position and task changes. Excludes Long.Risk-based program selection with a fixed budget. [Original results](https://arxiv.org/html/2611.32093)
- **libero-pro / MARGIN · 8 categories**: 98.2 Success (%); Primary · Position and task; primary-table-checked; paper date 2026-11-24. Checked Table 1. Position and task changes. Includes Long.Risk-based program selection with a fixed budget. [Original results](https://arxiv.org/html/2611.32093)

[Source 1](https://arxiv.org/html/2611.32093) · [Source 2](https://arxiv.org/abs/2611.32093)

## RESET

[RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments](https://arxiv.org/abs/2611.31894) · 2026-11-24 · Simulation and hardware evaluation on MuJoCo.

Builds a contact-rich simulator and a fixed evaluation criterion from one demonstration. Programs improve against that reference across embodiments.

**Interpretation limits.** The physical study covers 280 trials on four robots. Success depends on how closely the reconstructed world captures the relevant contacts.


[Source 1](https://arxiv.org/html/2611.31894) · [Source 2](https://arxiv.org/abs/2611.31894) · [Source 3](https://zainzh.github.io/RESET/)

## Skill Envelope

[VLAs Execute, Code Recovers: 3D Skill Envelopes Bridge the Compositional Gap in Agentic Manipulation](https://arxiv.org/abs/2611.32245) · 2026-11-24 · Section IV and Table I on LIBERO-Goal, BOSS-44.

Estimates the space swept by a successful skill in three dimensions. A geometric check identifies obstructions between skills and triggers recovery code before a frozen policy resumes.

**Interpretation limits.** Tests pair different policies with two benchmarks. A successful simulated handoff does not establish recovery on a physical robot.


[Source 1](https://arxiv.org/html/2611.32245) · [Source 2](https://arxiv.org/abs/2611.32245)

## EffectWAM

[EffectWAM: Learning Action-Grounded Effects for Robot Manipulation](https://arxiv.org/abs/2611.32053) · 2026-11-24 · Evaluation section and Table 10 · RoboDojo, RoboTwin 2.0, LIBERO, LIBERO-Plus, RoboCasa365

Represents future visual changes relative to the current observation and uses available camera poses to ground actions across calibrated and uncalibrated data.

**Interpretation limits.** The Large s020000 preview has a distinct evaluation archive. Use the released run for the board mapping and preserve the paper experiments separately.

- **robodojo / EffectWAM-Preview**: 47.45 Task progress score; sim · Policy; official-snapshot; board update 2026-12-28. Full success rate: 41.97%. The authors identify Large s020000 as the preview. The released 6,300 episodes over 42 tasks and three seeds yield 47.45 progress and 41.97% success. The original paper run differs. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/html/2611.32053) · [Source 2](https://arxiv.org/abs/2611.32053)

## Self-Upgrading Embodied Agents

[Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117) · 2026-11-23 · Method and evaluation sections or original results tables

Analyzes wasted steps in a household agent’s own execution history, edits a weight tensor between tasks and tests the change against an unchanged copy.

**Interpretation limits.** The 27B model retained an edit in a text environment. The smaller-model study and held-out household evaluation do not establish physical transfer.


[Source 1](https://arxiv.org/html/2611.31117) · [Source 2](https://arxiv.org/abs/2611.31117)

## RMR-VLA

[RMR-VLA: Recurrent Memory Reasoning for Vision-Language-Action Models](https://arxiv.org/abs/2611.30145) · 2026-11-23 · Method and evaluation sections or original results tables

Writes a recurrent text trace of task state and subgoals. Rollout rewards update reasoning token decisions while action generation remains deterministic.

**Interpretation limits.** The evaluated variant uses reinforcement learning after supervised trace training. The two memory suites have different episode budgets. LIBERO-Mem includes ordered goals and must stay separate from standard LIBERO.

- **robomme / RMR-VLA + GRPO**: 66.46 Success (%); Primary · Recurrent traces · rollout refinement; primary-table-checked; paper date 2026-11-23. Checked Section 4.1 and Table 2. Three evaluation seeds. Supervised demonstrations have trace labels. During evaluation the controller writes its own state and subgoals. [Original results](https://arxiv.org/html/2611.30145)
- **libero-mem / RMR-VLA + GRPO**: 90.08 Success (%); Primary · Recurrent traces · object memory; primary-table-checked; paper date 2026-11-23. Checked Section 4.1 and Table 3. Averages tasks and three evaluation seeds. Keep the paper’s relaxed-success marker for comparison rows distinct from the reported method. [Original results](https://arxiv.org/html/2611.30145)

[Source 1](https://arxiv.org/html/2611.30145) · [Source 2](https://arxiv.org/abs/2611.30145) · [Source 3](https://ideny42.github.io/RMR-VLA-page/)

## Motion Mamba 2.0

[Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control](https://arxiv.org/abs/2611.29897) · 2026-11-23 · Method and evaluation on HiPHI, BONES Seed

Combines local attention with recurrent states and persistent motion memory so new commands can guide long sequences without replaying the entire history.

**Interpretation limits.** Generation tests on retargeted motion and interactive Unitree G1 tracking evaluate different stages. Generation time alone cannot characterize physical stability.


[Source 1](https://arxiv.org/html/2611.29897) · [Source 2](https://arxiv.org/abs/2611.29897) · [Source 3](https://aigeeksgroup.github.io/MotionMamba2.0)

## ACAP

[ACAP: Asynchronous Coding Agents for Efficient Robot Control](https://arxiv.org/abs/2611.31205) · 2026-11-23 · Physical rollout timing and progress.

Schedules coding agents for robot components asynchronously while coordinating actions that depend on several components moving together.

**Interpretation limits.** The physical comparison uses 72 trials across 25 task and platform combinations. Task-balanced time differs from pooled time per trial.


[Source 1](https://arxiv.org/html/2611.31205) · [Source 2](https://arxiv.org/abs/2611.31205)

## Embo-Harness

[Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201) · 2026-11-23 · Manipulation study on RoboLab-120.

Varies prompts, planning, action representation and tool interfaces to test which choices improve a frontier model acting as a policy.

**Interpretation limits.** Reasoning effort and the number of actions per call change both inference cost and opportunities for feedback.


[Source 1](https://arxiv.org/html/2611.31201) · [Source 2](https://arxiv.org/abs/2611.31201) · [Source 3](https://dravenalg.github.io/projects/Embo-Harness/)

## Real2Worlds2Real

[Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation](https://arxiv.org/abs/2611.31098) · 2026-11-23 · Scene construction and manipulation transfer.

Builds simulation scenes from limited views and revisits geometry and physics using execution feedback. The agent then generates training data and develops policies.

**Interpretation limits.** The evaluation separates scene fidelity from task improvement. A larger range of generated worlds also changes the training distribution.


[Source 1](https://arxiv.org/html/2611.31098) · [Source 2](https://arxiv.org/abs/2611.31098) · [Source 3](https://real2worlds2real.github.io/)

## ReWeave

[ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation](https://arxiv.org/abs/2611.31053) · 2026-11-23 · Tables 1 to 3 on LIBERO-PRO, RoboDojo.

Uses interaction to organize related tasks and revise a shared agent harness without policy weight updates.

**Interpretation limits.** The primary comparison distinguishes position and task changes. The shared distillation and continual learning tests cover smaller task sets.

- **libero-pro / ReWeave · 6 categories**: 99.5 Success (%); Primary · Position and task; primary-table-checked; paper date 2026-11-23. Checked Table 1. Position and task changes. Excludes Long. Frozen policy with calibrated depth and revised task programs. [Original results](https://arxiv.org/html/2611.31053)
- **libero-pro / ReWeave · 8 categories**: 98.75 Success (%); Primary · Position and task; primary-table-checked; paper date 2026-11-23. Checked Table 1. Position and task changes. Includes Long. Frozen policy with calibrated depth and revised task programs. [Original results](https://arxiv.org/html/2611.31053)
- **robodojo / ReWeave**: 63.43 Task progress score; Primary · Frozen controller; primary-table-checked; paper date 2026-11-23. Full success rate: 58.25%. Checked Table 2. 42 tasks with Open included. The agent uses a frozen controller, three calibrated RGB-D cameras and a revised harness. Separate from the four-dimension official Agent protocol. [Original results](https://arxiv.org/html/2611.31053)

[Source 1](https://arxiv.org/html/2611.31053) · [Source 2](https://arxiv.org/abs/2611.31053)

## Robo-MOPD

[Generalizing Robot-Use Agents via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997) · 2026-11-23 · Tables 1 and S4 on LIBERO-PRO, RoboCasa365.

Consolidates specialist robot-use agents through multi-teacher on-policy distillation across domains.

**Interpretation limits.** The round-eight checkpoint uses 800 paired Task and Swap episodes and a separate 250-episode kitchen evaluation.

- **libero-pro / Robo-MOPD**: 72.9 Success (%); Primary · Task and Swap; primary-table-checked; paper date 2026-11-23. Checked Table S4. Round 8 consolidation across two domains. 800 manipulation episodes, separate from the kitchen evaluation. [Original results](https://arxiv.org/html/2611.30997)

[Source 1](https://arxiv.org/html/2611.30997) · [Source 2](https://arxiv.org/abs/2611.30997)

## RoboHarness-Zero

[Body and Soul: Decoupling Robotic Brain and Policy with RoboHarness-Zero](https://arxiv.org/abs/2611.30550) · 2026-11-23 · Cross-policy experiments and failure audit on RoboCasa365.

Delegates target selection and progress tracking to a reasoning model while keeping contact-rich execution in a frozen robot policy.

**Interpretation limits.** Transfer across policies depends on which mistakes the shared interface can detect. The earlier failure audit samples 193 failures.


[Source 1](https://arxiv.org/html/2611.30550) · [Source 2](https://arxiv.org/abs/2611.30550) · [Source 3](https://odessey159.github.io/roboharness-zero/)

## JiL

[Calibrating World Action Models: From Adaptive System 2 Takeover to Self-Evolution](https://arxiv.org/abs/2611.30188) · 2026-11-23 · Table 1 on RoboTwin 2.0, LIBERO-Plus.

Learns a confidence estimate from internal action and video features. Low confidence triggers a slower reasoning system whose feedback can later be distilled.

**Interpretation limits.** Table 1 separates conditional calls from standalone deployment after consolidation. RoboTwin uses clean-only training.

- **robotwin / JiL · Fast-WAM**: 74.5 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-11-23. Checked Table 1. 50 tasks. Conditional agent assistance, 30% agent setting. [Original results](https://arxiv.org/html/2611.30188)
- **libero-plus / JiL · Fast-WAM**: 81.4 Success (%); Primary · Confidence calibration; primary-table-checked; paper date 2026-11-23. Checked Table 1. All suites under seven perturbation families. Conditional agent assistance, 30% agent setting. [Original results](https://arxiv.org/html/2611.30188)
- **robotwin / JiL · LingBot-VA**: 84.1 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-11-23. Checked Table 1. 50 tasks. Conditional agent assistance, 30% agent setting. [Original results](https://arxiv.org/html/2611.30188)
- **libero-plus / JiL · LingBot-VA**: 88.3 Success (%); Primary · Confidence calibration; primary-table-checked; paper date 2026-11-23. Checked Table 1. All suites under seven perturbation families. Conditional agent assistance, 30% agent setting. [Original results](https://arxiv.org/html/2611.30188)
- **robotwin / JiL · Fast-WAM · standalone**: 63.4 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-11-23. Checked Table 1. 50 tasks. Consolidated controller, no agent calls. [Original results](https://arxiv.org/html/2611.30188)
- **libero-plus / JiL · Fast-WAM · standalone**: 71.6 Success (%); Primary · Confidence calibration; primary-table-checked; paper date 2026-11-23. Checked Table 1. All suites under seven perturbation families. Consolidated controller, no agent calls. [Original results](https://arxiv.org/html/2611.30188)
- **robotwin / JiL · LingBot-VA · standalone**: 75.5 Success (%); Primary · Clean-only training; primary-table-checked; paper date 2026-11-23. Checked Table 1. 50 tasks. Consolidated controller, no agent calls. [Original results](https://arxiv.org/html/2611.30188)
- **libero-plus / JiL · LingBot-VA · standalone**: 82.6 Success (%); Primary · Confidence calibration; primary-table-checked; paper date 2026-11-23. Checked Table 1. All suites under seven perturbation families. Consolidated controller, no agent calls. [Original results](https://arxiv.org/html/2611.30188)

[Source 1](https://arxiv.org/html/2611.30188) · [Source 2](https://arxiv.org/abs/2611.30188)

## Agent on Guard

[Agent on Guard: Self-Improving Runtime Intervention for Robust Robotic Manipulation](https://arxiv.org/abs/2611.30101) · 2026-11-23 · Tables 1 to 3 on RoboDojo, RoboCasa365.

Schedules interventions around observation age and the time left to recover. An outer planner allocates control while inner loops refine recovery code and when to resume a frozen policy.

**Interpretation limits.** Table 1 averages five capabilities including Open over 42 tasks. The development-set latency study uses a separate budget.

- **robodojo / Agent on Guard**: 57.26 Task progress score; Primary · Policy and agent; primary-table-checked; paper date 2026-11-23. Full success rate: 50.57%. Checked Table 1. 42 tasks and 50 episodes per task. Generalization combines 25 standard and 25 randomized episodes. The five-category mean includes Open. [Original results](https://arxiv.org/html/2611.30101)

[Source 1](https://arxiv.org/html/2611.30101) · [Source 2](https://arxiv.org/abs/2611.30101)

## SuperNav-1.5

[SuperNav-1.5: Structured Spatial Memory for Agentic Navigation Systems](https://arxiv.org/abs/2611.29912) · 2026-11-23 · Tables 1 to 4 on HM3D-OVON, Habitat-GS, Demand-Bench.

Anchors remembered places to a segmented occupancy map. The agent uses it to explore new areas and reuse executable routes to known objects across sessions.

**Interpretation limits.** Table 1 covers 120 unseen validation episodes. The one-meter threshold and prior access to a scene both matter when interpreting route efficiency.


[Source 1](https://arxiv.org/html/2611.29912) · [Source 2](https://arxiv.org/abs/2611.29912) · [Source 3](https://zju3dv.github.io/SuperNav-1.5/)

## Contact Harness

[Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation](https://arxiv.org/abs/2611.29377) · 2026-11-22 · Tables 1 and 4 on MuJoCo.

Combines visual, tactile and force evidence to decide whether contact has changed. A compliant controller regulates motion while the model selects the next skill.

**Interpretation limits.** Table 4 gives 96.7% for Astra and 98.3% for Fable 5.1 on six simulated tasks. Table 1 reports physical trials by task and connector.


[Source 1](https://arxiv.org/pdf/2611.29377) · [Source 2](https://arxiv.org/abs/2611.29377) · [Source 3](https://ntumars.github.io/ContactHarness/)

## Entangle

[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732) · 2026-11-21 · Tables 1 and 2 and task and context transfer · RoboTwin

Uses a human demonstration video as context for a world action model and tests whether a new scene changes the intended behavior.

**Interpretation limits.** The public Motubrain2.0-ICL-Distill model is a distilled variant. The Astribot tests and simulation comparisons have separate scoring rules.


[Source 1](https://arxiv.org/html/2611.28732) · [Source 2](https://arxiv.org/abs/2611.28732) · [Source 3](https://entangle-robotics.github.io/)

## RoboColiseum

[RoboColiseum: Co-evolution of Simulation, Evaluation, and Models](https://arxiv.org/abs/2611.27042) · 2026-11-20 · Method and evaluation sections or original results tables

Replays recorded commands to characterize robot and object dynamics, then scores progress, resource use and completion across eight simulated tracks.

**Interpretation limits.** The reported correlation of 0.9686 comes from 22 paired configurations. Season I covers selected policies. Season II lists eight agents and three policies separately.


[Source 1](https://arxiv.org/html/2611.27042) · [Source 2](https://arxiv.org/abs/2611.27042) · [Source 3](https://robocoliseum.ai/usage)

## EvoTER

[EvoTER: Evolving Embodied Agents via Tool-Use Experience and Reflection](https://arxiv.org/abs/2611.27797) · 2026-11-20 · Tables I and II on RoboCasa365 Target50.

Uses tool execution records to revise shared procedures. A review step tests whether a local repair improves whole tasks before reusing it. Model weights stay fixed.

**Interpretation limits.** Table I covers Target50. Hardware experiments allow further procedure revisions after simulation, so those gains include physical practice.


[Source 1](https://arxiv.org/html/2611.27797) · [Source 2](https://arxiv.org/abs/2611.27797) · [Source 3](https://evoter-project.github.io/)

## NavRSI

[NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation](https://arxiv.org/abs/2611.27499) · 2026-11-20 · Tables 1 to 3 on R2R-CE, RxR-CE, NavRAG-CE.

A designer agent rewrites the navigation code from trajectory failures and tests each revision in stages. The language model stays frozen and navigates from one color camera.

**Interpretation limits.** The 85.64% success rate uses GPT-6-Astra on the full unseen R2R-CE validation split. Extra views and odometry change the observation budget.


[Source 1](https://arxiv.org/html/2611.27499) · [Source 2](https://arxiv.org/abs/2611.27499) · [Source 3](https://daiguangzhao.github.io/NavRSI)

## Tripwire

[Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance](https://arxiv.org/abs/2611.27182) · 2026-11-20 · Tables 1 and 2 on RoboCasa365, RoboHD.

Lets the planner write interrupt conditions that run during a policy call. Local monitoring can stop the robot when a person changes the scene before the next planning turn.

**Interpretation limits.** Each of 42 tasks has four human disturbances. For the XR policy, Table 2 measures safety on 150 scenes and task success on 168. Hardware evaluation covers two tasks.

- **robohd / Tripwire · Success**: 38.7 Success (%); Primary · XR with dynamic interrupts; primary-table-checked; paper date 2026-11-20. Checked Table 2. GPT-6.1-Sol rewrites interrupts while XR controls the robot. Safety and task completion have distinct denominators. [Original results](https://arxiv.org/html/2611.27182)
- **robohd / Tripwire · Safety**: 81.3 Safety (%); Primary · XR with dynamic interrupts; primary-table-checked; paper date 2026-11-20. Checked Table 2. GPT-6.1-Sol rewrites interrupts while XR controls the robot. Safety and task completion have distinct denominators. [Original results](https://arxiv.org/html/2611.27182)

[Source 1](https://arxiv.org/html/2611.27182) · [Source 2](https://arxiv.org/abs/2611.27182) · [Source 3](https://umass-embodied-agi.github.io/TripwireAgent/)

## RoC

[Reasoning on Call: Efficient Agentic Robot Control for Long-Horizon Robot Manipulation](https://arxiv.org/abs/2611.26341) · 2026-11-19 · Tables 1 to 3 on RMBench.

A monitor combines recent images with a history of interactions. It calls a reasoning agent when the robot needs a local repair or a revised plan.

**Interpretation limits.** The agent and policy comparisons use different baselines. Three physical tasks provide a separate test of long sequences.


[Source 1](https://arxiv.org/html/2611.26341) · [Source 2](https://arxiv.org/abs/2611.26341) · [Source 3](https://exploreing2333.github.io/RoC/)

## EmbodyAgent

[EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL](https://arxiv.org/abs/2611.26196) · 2026-11-19 · Table 1 on LIBERO-Spatial.

Distills successful teacher programs and explanations into a 9B model, then updates the model with online reinforcement learning. The sampler filters recurrent execution failures.

**Interpretation limits.** Table 1 uses greedy decoding on ten held-out states per Spatial task. Training rollout success has a different denominator.

- **libero / EmbodyAgent · SFT**: 14 Successes (out of 100); Primary · Greedy code execution; primary-table-checked; paper date 2026-11-19. Checked Table 1. Ten held-out states for each of ten Spatial tasks. Greedy decoding. The reinforcement learning checkpoint is from round 64. [Original results](https://arxiv.org/html/2611.26196)
- **libero / EmbodyAgent · RL**: 84 Successes (out of 100); Primary · Greedy code execution; primary-table-checked; paper date 2026-11-19. Checked Table 1. Ten held-out states for each of ten Spatial tasks. Greedy decoding. The reinforcement learning checkpoint is from round 64. [Original results](https://arxiv.org/html/2611.26196)

[Source 1](https://arxiv.org/html/2611.26196) · [Source 2](https://arxiv.org/abs/2611.26196)

## ForceHarness

[ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models](https://arxiv.org/abs/2611.21099) · 2026-11-16 · Tables 1 to 5 on ForceBench, HiddenPhys.

Runs force-sensitive primitives locally and translates sensor readings into physical quantities for a frozen planner. The planner can act on inferred mass or resistance without processing every sample.

**Interpretation limits.** Table 4 uses ten trials per task for the agent and cites trained baselines with 200. Table 5 measures handle damage separately on seven tasks.


[Source 1](https://arxiv.org/html/2611.21099) · [Source 2](https://arxiv.org/abs/2611.21099) · [Source 3](https://showlab.github.io/ForceHarness)

## ImpedanceMimic

[ImpedanceMimic: Learned Impedance as Action Space for Force-Accurate Motion Imitation](https://arxiv.org/abs/2611.19153) · 2026-11-14 · Table 1 and force and motion tracking experiments · MuJoCo

Learns impedance as part of the control action to adjust stiffness and damping as contact changes.

**Interpretation limits.** Force reconstruction and kinematic tracking are separate targets. Generalization depends on which motions and bodies are held out.


[Source 1](https://arxiv.org/html/2611.19153) · [Source 2](https://arxiv.org/abs/2611.19153) · [Source 3](https://impedancemimic.github.io/ImpedanceMimic/)

## H2E

[What Can a VLA Learn from the Agent That Calls It? Task-Level Experience Distillation for Embodied Navigation](https://arxiv.org/abs/2611.16246) · 2026-11-12 · Navigation experiments (R2R-CE).

Converts planner and policy navigation traces into action targets while retaining detours in context and masking their training loss.

**Interpretation limits.** Table 1 separates who moves the robot from who stops it across 2,395 retained sessions. These are filtered agent traces.


[Source 1](https://arxiv.org/html/2611.16246) · [Source 2](https://arxiv.org/abs/2611.16246) · [Source 3](https://jinze-tao.github.io/H2E-What-Can-a-VLA-Learn-from-the-Agent-That-Calls-It/)

## Agentic-Teacher

[Agentic-Teacher: An Agentic Data Engine for Failure-Driven VLA Post-Training](https://arxiv.org/abs/2611.17394) · 2026-11-12 · Tables I to III on LIBERO-10, MetaWorld-10, RoboCasa.

A teacher agent inspects failures and collects corrective demonstrations. Filtering idle frames and high-loss trajectories precedes a weight update to the control policy.

**Interpretation limits.** Table II lists 79.4% and 89.8% for LIBERO-10. The table reports a 10.4-point gain while the abstract gives 8.4. The three RoboCasa tasks have a separate budget.

- **libero / Agentic-Teacher · Base**: 79.4 Success (%); Primary · Failure-driven post-training; primary-table-checked; paper date 2026-11-12. Checked Table II. Ten long-horizon tasks with the base or corrected π0 policy. Table II lists a 10.4-point difference. The abstract gives 8.4 points. [Original results](https://arxiv.org/html/2611.17394)
- **libero / Agentic-Teacher · Corrected**: 89.8 Success (%); Primary · Failure-driven post-training; primary-table-checked; paper date 2026-11-12. Checked Table II. Ten long-horizon tasks with the base or corrected π0 policy. Table II lists a 10.4-point difference. The abstract gives 8.4 points. [Original results](https://arxiv.org/html/2611.17394)

[Source 1](https://arxiv.org/html/2611.17394) · [Source 2](https://arxiv.org/abs/2611.17394) · [Source 3](https://agentic-teacher-2026.github.io/)

## ACE-CaP-0

[ACE-CaP-0: Real-World Code-as-Policies in the Era of Experience](https://arxiv.org/abs/2611.16872) · 2026-11-12 · Table 1.

Uses coding agents to turn physical practice into reusable programs. At deployment the program calls perception and control routines without an online coding agent.

**Interpretation limits.** The eight tasks account for 221 successes in 240 trials. Execution time excludes the development effort that produced the program.


[Source 1](https://arxiv.org/html/2611.16872) · [Source 2](https://arxiv.org/abs/2611.16872) · [Source 3](https://acerobotics2025.github.io/ACE-CaP/)

## Reins

[Reins: Frontier Multimodal Models Driving Real Robot Arms on Long-Horizon Tasks, Zero-Shot](https://arxiv.org/abs/2611.16632) · 2026-11-12 · Section 3 and Appendix C.

Chains conditional commands so an unexpected contact stops execution locally. A second model describes changes in the scene while the actor plans.

**Interpretation limits.** The 88% result covers five tasks on hardware. The optional scene reconstruction tool described in the appendix was unused in the reported trials.


[Source 1](https://arxiv.org/html/2611.16632) · [Source 2](https://arxiv.org/abs/2611.16632)

## BWM-Forge

[BWM-Forge: Agentic World Programming for Embodied Intelligence](https://arxiv.org/abs/2611.16221) · 2026-11-12 · Tables 1 and 2 on VBench-Long.

A coding agent turns an image, motion trace or demonstration into an editable Blender scene. Reusable programs specify motion and cameras for rendering robot videos.

**Interpretation limits.** VBench-Long and RoboJudge-9B evaluate the rendered clips. Neither score establishes that a controller can execute the resulting motion.


[Source 1](https://arxiv.org/html/2611.16221) · [Source 2](https://arxiv.org/abs/2611.16221) · [Source 3](https://bwm-forge.github.io/)

## LEASH

[LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115) · 2026-11-10 · Section 3 and Table 2 on RoboRisk.

Enforces a shared safety policy at multiple stages of execution. A decision model reviews the task, each proposed action and each irreversible operation in visual context.

**Interpretation limits.** RoboRisk separates harm from safe completion. The two robot interfaces use a 39-run subset that cannot be pooled with the full simulation results.


[Source 1](https://arxiv.org/html/2611.14115) · [Source 2](https://arxiv.org/abs/2611.14115) · [Source 3](https://zhuqinfeng1999.github.io/LEASH)

## RoboACE

[RoboACE: Adversarial Co-Evolution for Robot Self-Improvement](https://arxiv.org/abs/2611.13034) · 2026-11-09 · Tables 1 to 3 on LIBERO, LIBERO-Plus, LIBERO-PRO, LIBERO-X.

Alternates between changing the choice of practice conditions and improving the deployed agent. Each step holds the other component fixed.

**Interpretation limits.** The final system runs frozen on four panels of 200 conditions each. The three shifted panels use subsets, and all timeouts count as failures.

- **libero / RoboACE · Before evolution**: 63.5 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero / RoboACE · After evolution**: 99 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero-plus / RoboACE · Before evolution**: 64.5 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero-plus / RoboACE · After evolution**: 94.5 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero-pro / RoboACE · Before evolution**: 59 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero-pro / RoboACE · After evolution**: 74 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero-x / RoboACE · Before evolution**: 19.5 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)
- **libero-x / RoboACE · After evolution**: 30.5 Success (%); Primary · RoboACE fixed panels; primary-table-checked; paper date 2026-11-09. Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. [Original results](https://arxiv.org/html/2611.13034)

[Source 1](https://arxiv.org/html/2611.13034) · [Source 2](https://arxiv.org/abs/2611.13034)

## RoboScript

[World In-Context Learning for Agentic Robot Manipulation](https://arxiv.org/abs/2611.12885) · 2026-11-09 · Section 5.1 and Table 1 on RoboTwin 2.0.

Rehearses a task from one demonstration and writes semantic steps and object roles into memory. A frozen model reads that memory on new layouts without updating its weights.

**Interpretation limits.** Only clean scenes are used for practice. Table 1 tests ten episodes per task and setting on the official server. The hardware transfer experiment adapts memory to a different robot.

- **robotwin / RoboScript · GPT-6.1-Sol**: 83.4 Success (%); Primary · One demonstration and clean rehearsal; primary-table-checked; paper date 2026-11-09. Checked Table 1 and Section 5.1. 50 tasks with one selected clean demonstration per task. Clean practice precedes frozen memory testing on ten episodes per task in each setting, with unseen instructions. No trained action policy. [Original results](https://arxiv.org/pdf/2611.12885)
- **robotwin / RoboScript · GPT-5.6-Luna**: 77.9 Success (%); Primary · One demonstration and clean rehearsal; primary-table-checked; paper date 2026-11-09. Checked Table 1 and Section 5.1. 50 tasks with one selected clean demonstration per task. Clean practice precedes frozen memory testing on ten episodes per task in each setting, with unseen instructions. No trained action policy. [Original results](https://arxiv.org/pdf/2611.12885)
- **robotwin / RoboScript · DeepSeek-V4.1-Flash**: 78.1 Success (%); Primary · One demonstration and clean rehearsal; primary-table-checked; paper date 2026-11-09. Checked Table 1 and Section 5.1. 50 tasks with one selected clean demonstration per task. Clean practice precedes frozen memory testing on ten episodes per task in each setting, with unseen instructions. No trained action policy. [Original results](https://arxiv.org/pdf/2611.12885)

[Source 1](https://arxiv.org/pdf/2611.12885) · [Source 2](https://arxiv.org/abs/2611.12885)

## Flip Anything

[Flip Anything with Agentic Robotics Self-Learning](https://arxiv.org/abs/2611.11941) · 2026-11-09 · Sections 2 and 3 cover the simulator, 360 evaluation episodes and physical transfer.

A coding agent builds a graph of object-flipping strategies through simulation. It learns when to push, topple, regrasp or recover from a missed grasp.

**Interpretation limits.** The 24.7% to 95.0% comparison covers 360 evaluation episodes and 24 objects. Physical demonstrations test transfer separately.


[Source 1](https://arxiv.org/html/2611.11941) · [Source 2](https://arxiv.org/abs/2611.11941) · [Source 3](https://berkeleyautomation.github.io/flipanything/)

## SimplEvo

[Review the Episodes, Refine the Lessons: Simple Memory Evolution for Embodied Agents](https://arxiv.org/abs/2611.11509) · 2026-11-08 · Tables 1 to 3 on EBench, RoboDojo.

Converts a demonstration into instructions and revises a short text memory after practice episodes. At evaluation the agent uses the fixed memory without further training.

**Interpretation limits.** Table 2 reports 74.09 progress and 67.67% success without Open on the paper test layouts. The December 27 starred board entry reports 68.12 and 61.71%. The board flags overlap between memory adaptation and public test layouts. These evaluations are separate.

- **robodojo / SimplEvo**: 68.12 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-27. Full success rate: 61.71%. Family reference only; not the exact checkpoint described in this paper. The official exception cites overlap between adaptation and evaluation layouts, stored task-specific information and changes to the evaluation setup. This starred submission excludes Open. The paper reports different scores on its own test layouts. Exact adapter identity remains unverified. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / SimplEvo · Including Open**: 75.32 Task progress score; Primary · Fixed text memory; primary-table-checked; paper date 2026-11-08. Full success rate: 69.63%. Checked Table 2. Paper test layouts, 50 per task across 42 tasks. The four-category comparison excludes Open. The overall comparison includes it. The two numbers use the same memory. [Original results](https://arxiv.org/html/2611.11509)
- **robodojo / SimplEvo · Excluding Open**: 74.09 Task progress score; Primary · Fixed text memory; primary-table-checked; paper date 2026-11-08. Full success rate: 67.67%. Checked Table 2. Paper test layouts, 50 per task across 42 tasks. The four-category comparison excludes Open. The overall comparison includes it. The two numbers use the same memory. [Original results](https://arxiv.org/html/2611.11509)

[Source 1](https://arxiv.org/html/2611.11509) · [Source 2](https://arxiv.org/abs/2611.11509) · [Source 3](https://robodojo-benchmark.com/leaderboard?bench=sim) · [Source 4](https://robodojo-benchmark.com/assets/index-BF_Lv3Uk.js)

## ReSkill

[ReSkill: Selective Self-Improvement for Robot Manipulation](https://arxiv.org/abs/2611.10510) · 2026-11-07 · Tables 1 to 3 on RoboDojo.

Builds an object-centered task graph, identifies repeated failures and revises selected functions. Paired full-task comparisons decide which changes enter the skill library.

**Interpretation limits.** The ten-task RoboDojo subset and the eight hardware tasks differ. The same eight tasks yield 72 successes in 80 rebuilt simulation trials and 62 in 80 physical trials.

- **robodojo / ReSkill**: 83.6 Success (%); Primary · Retained programs; primary-table-checked; paper date 2026-11-07. Checked Table 1. 282 successes across 337 recorded robustness and selection runs, seed 1 and layouts 10 to 54. No model calls at runtime. This subset has no full-board rank. [Original results](https://arxiv.org/html/2611.10510)

[Source 1](https://arxiv.org/html/2611.10510) · [Source 2](https://arxiv.org/abs/2611.10510) · [Source 3](https://zainzh.github.io/ReSkill/)

## Flex-RSI

[Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents](https://arxiv.org/abs/2611.08946) · 2026-11-06 · Table 1 and paired improvement experiments on RoboDojo, RoboCasa365, H*Bench, RoboLab-120, LIBERO-MAX, LIBERO-PRO, Flex-RSI.

Separates changes to a task solution from changes to the agent that proposes it. Each round retains candidates based on held-out validation.

**Interpretation limits.** The 24 tasks span six areas with different checks. Compare methods within each budget and account for harness editing.


[Source 1](https://arxiv.org/html/2611.08946) · [Source 2](https://arxiv.org/abs/2611.08946) · [Source 3](https://flex-rsi.github.io)

## AMP1

[On Agentic Manipulation Policies](https://arxiv.org/abs/2611.09892) · 2026-11-06 · Sections 2A to 2C and Table 1 on RoboLab-120, CaP-Gym, RoboDojo.

Gives a general multimodal model direct access to robot control without a library of grasp and placement skills. A separate variant carries experience between episodes.

**Interpretation limits.** The 85.6% RoboLab-120 result uses no demonstrations. The 84.1% result on unseen RoboDojo layouts follows individual task practice. Hardware time averages successful trials only.


[Source 1](https://arxiv.org/html/2611.09892) · [Source 2](https://arxiv.org/abs/2611.09892) · [Source 3](https://apple-aiml-research.github.io/ml-amp/)

## Computer-Use Agents

[Computer-Use Agents Are Embodied Generalists](https://arxiv.org/abs/2611.09847) · 2026-11-06 · Tables 1 and 2 on VLNVerse, DialNav, OpenSUN3D, MeViSv2-Text.

Presents embodied tasks through graphical software. A common agent reads screenshots and uses the mouse and keyboard across navigation, grounding and segmentation tools.

**Interpretation limits.** Test submissions use four distinct metrics. Validation comparisons with direct software calls cannot be treated as physical robot trials.


[Source 1](https://arxiv.org/html/2611.09847) · [Source 2](https://arxiv.org/abs/2611.09847) · [Source 3](https://pranjal2041.github.io/cua-embodied)

## Robot self-learning study

[A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics](https://arxiv.org/abs/2611.09030) · 2026-11-06 · Sections 4 and 5 on VABAR, MimicGen, RoboSimStudio.

Varies the coding model, initial skills, feedback and curriculum to study how agents revise policies after simulated failures.

**Interpretation limits.** The 631 configurations cover five contact tasks and four longer tasks. The study measures program changes in simulation.


[Source 1](https://arxiv.org/html/2611.09030) · [Source 2](https://arxiv.org/abs/2611.09030) · [Source 3](https://robosimstudio.github.io/)

## RSIJudge

[Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement](https://arxiv.org/abs/2611.08318) · 2026-11-05 · Tables 1 and 2 on RoboDojo, RoboCasa365, LIBERO-PRO.

Tests whether agents improve a reusable skill library by reading simulator success checks. The authors rescore the same episodes with checks tied to the original instructions.

**Interpretation limits.** Table 2 transfers a library from ten RoboDojo tasks. Its six-task LIBERO-PRO experiment uses ten seeds per task and the target benchmark rules.

- **libero-pro / RSIJudge · Empty library**: 45 Successes (out of 60); Primary · Transfer from RoboDojo; primary-table-checked; paper date 2026-11-05. Checked Table 2. Ten seeds per task scored with the native target criteria. The two learned libraries come from ten RoboDojo tasks. The empty library serves as the control. [Original results](https://arxiv.org/html/2611.08318)
- **libero-pro / RSIJudge · Hidden criteria**: 48 Successes (out of 60); Primary · Transfer from RoboDojo; primary-table-checked; paper date 2026-11-05. Checked Table 2. Ten seeds per task scored with the native target criteria. The two learned libraries come from ten RoboDojo tasks. The empty library serves as the control. [Original results](https://arxiv.org/html/2611.08318)
- **libero-pro / RSIJudge · Exposed criteria**: 46 Successes (out of 60); Primary · Transfer from RoboDojo; primary-table-checked; paper date 2026-11-05. Checked Table 2. Ten seeds per task scored with the native target criteria. The two learned libraries come from ten RoboDojo tasks. The empty library serves as the control. [Original results](https://arxiv.org/html/2611.08318)

[Source 1](https://arxiv.org/html/2611.08318) · [Source 2](https://arxiv.org/abs/2611.08318) · [Source 3](https://dagroup-pku.github.io/PyRUA-Lean/RSIJudge/)

## HITCH

[HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness](https://arxiv.org/abs/2611.08039) · 2026-11-05 · Tables II and III on SIMPLE, HumanoidArena.

Translates gaze, hand, torso and walking commands into coordinated motion with a learned whole-body tracker. Teacher trajectories on five base tasks teach the planner to use this interface.

**Interpretation limits.** Each SIMPLE setting covers 180 episodes. HumanoidArena uses an 80-episode subset. Results with task-specific trajectories have additional supervision.

- **simple-humanoid / HITCH · Base tasks**: 51.1 Success (%); Primary · HITCH without reasoning; primary-table-checked; paper date 2026-11-05. Checked Table III. Qwen3.8-27B trained on five base tasks. No task-specific trajectories or reasoning at test time. The evaluation spans 180 episodes. [Original results](https://arxiv.org/html/2611.08039)
- **humanoidarena / HITCH · Base tasks**: 42.5 Success (%); Primary · HITCH without reasoning; primary-table-checked; paper date 2026-11-05. Checked Table III. Qwen3.8-27B trained on five base tasks. No task-specific trajectories or reasoning at test time. The evaluation spans 80 episodes. [Original results](https://arxiv.org/html/2611.08039)

[Source 1](https://arxiv.org/html/2611.08039) · [Source 2](https://arxiv.org/abs/2611.08039)

## Diagnosis-Guided Adaptive Recovery

[Diagnosis-Guided Adaptive Recovery for Robot-Use Agents](https://arxiv.org/abs/2611.04226) · 2026-11-03 · Method and evaluation sections or original results tables

Diagnoses execution failures and chooses between reusing a program, invoking a recovery skill and replanning.

**Interpretation limits.** The disturbance study controls the point of intervention. The ARX X5 hardware results use a separate protocol.


[Source 1](https://arxiv.org/html/2611.04226) · [Source 2](https://arxiv.org/abs/2611.04226) · [Source 3](https://akonluse.github.io/diagnosis-guided-adaptive-recovery-website/)

## RoboColosseum

[RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild](https://arxiv.org/abs/2611.02497) · 2026-11-02 · Method and evaluation under the conditions described in the primary study

Distributes policy evaluation across physical robot sites with blinded local comparisons and a separate demonstration-based adaptation track.

**Interpretation limits.** The Open Track includes 5,699 paired comparisons at 124 sites. The Fine-tune Track gives each policy 100 demonstrations per task across 20 tasks.


[Source 1](https://arxiv.org/html/2611.02497) · [Source 2](https://arxiv.org/abs/2611.02497) · [Source 3](https://robocolosseum.ai/)

## TAMPAgent

[TAMPAgent: Agentic Belief-Space Planning for Mobile Manipulation](https://arxiv.org/abs/2611.03584) · 2026-11-02 · Section 4 and Appendix B on MuJoCo.

A model proposes a partial plan under uncertainty. Classical search fills in actions, tools check geometric feasibility and new observations update the belief state before replanning.

**Interpretation limits.** Most Rainbow Y1 kitchen tasks use 20 trials per method. Task nine measures learning across attempts. The Unitree G1 runs only the first six tasks with five trials each.


[Source 1](https://arxiv.org/html/2611.03584) · [Source 2](https://arxiv.org/abs/2611.03584)

## CUE

[Closing the Dynamics Gap through Self-Directed Robotic Interaction](https://arxiv.org/abs/2611.02691) · 2026-11-02 · Section 2 covers MuJoCo reconstruction, held-out shots and real-table interaction.

Chooses physical interactions that expose errors in its current simulator and uses the resulting observations to refine the dynamics.

**Interpretation limits.** A 72% relative error reduction measures held-out ball positions across 25 simulated conditions. The physical pool table is a separate deployment.


[Source 1](https://arxiv.org/html/2611.02691) · [Source 2](https://arxiv.org/abs/2611.02691) · [Source 3](https://cue-dynamics.github.io/)

## RoboArchitect

[RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory](https://arxiv.org/abs/2610.42141) · 2026-10-30 · Tables 1 to 4 on LIBERO-Pro-10, RoboCerebra, VLABench, SimplerEnv, RoboCasa365.

A coding model examines failed rollouts and revises the tools, prompts and memory surrounding a frozen controller.

**Interpretation limits.** Table 1 distinguishes unseen scenes from unseen tasks. Its LIBERO subset changes object locations in the Long suite. The averages across controllers include different training histories.

- **libero-pro / RoboArchitect · MolmoAct-2 · Unseen scenes**: 32 Success (%); Primary · RoboArchitect unseen scenes; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the MolmoAct-2 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · MolmoAct-2 · Unseen tasks**: 15 Success (%); Primary · RoboArchitect unseen tasks; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the MolmoAct-2 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · OpenVLA-7B · Unseen scenes**: 26 Success (%); Primary · RoboArchitect unseen scenes; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the OpenVLA-7B controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · OpenVLA-7B · Unseen tasks**: 22.5 Success (%); Primary · RoboArchitect unseen tasks; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the OpenVLA-7B controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · π0.5 · Unseen scenes**: 24 Success (%); Primary · RoboArchitect unseen scenes; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · π0.5 · Unseen tasks**: 2.5 Success (%); Primary · RoboArchitect unseen tasks; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · RLinf-π0.5 · Unseen scenes**: 40 Success (%); Primary · RoboArchitect unseen scenes; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the RLinf-π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · RLinf-π0.5 · Unseen tasks**: 10 Success (%); Primary · RoboArchitect unseen tasks; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the RLinf-π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · SmolVLA · Unseen scenes**: 38 Success (%); Primary · RoboArchitect unseen scenes; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the SmolVLA controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)
- **libero-pro / RoboArchitect · SmolVLA · Unseen tasks**: 27.5 Success (%); Primary · RoboArchitect unseen tasks; primary-table-checked; paper date 2026-10-30. Checked Table 1. Iterative tool and memory edits with the SmolVLA controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. [Original results](https://arxiv.org/html/2610.42141)

[Source 1](https://arxiv.org/html/2610.42141) · [Source 2](https://arxiv.org/abs/2610.42141) · [Source 3](https://roboarchitect-ai.github.io/)

## REA

[REA: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control](https://arxiv.org/abs/2610.42053) · 2026-10-30 · Tables 1 to 3 and transfer experiments on LIBERO-Pro, RoboTwin 2.0, BEHAVIOR-1K.

Routes tasks to control policies with a memory of their cost and reliability. One variant consults a reasoning model at dispatch and another selects a fallback from stored results.

**Interpretation limits.** The main LIBERO-Pro evaluation excludes Long. Only 37 of its 60 tasks share identical program files with the comparison systems. RoboTwin uses 100 episodes in total.

- **libero-pro / REA · Memory**: 95.9 Success (%); Primary · REA routing; primary-table-checked; paper date 2026-10-30. Checked Tables 1 and 3. 3,000 episodes across 60 tasks with 50 seeds each. Only 37 tasks share the same program files with all comparison methods. The paper excludes object, language and environment changes. [Original results](https://arxiv.org/html/2610.42053)
- **libero-pro / REA · Agent at dispatch**: 95.9 Success (%); Primary · REA routing; primary-table-checked; paper date 2026-10-30. Checked Tables 1 and 3. 3,000 episodes across 60 tasks with 50 seeds each. Only 37 tasks share the same program files with all comparison methods. The paper excludes object, language and environment changes. [Original results](https://arxiv.org/html/2610.42053)
- **robotwin / REA · Code**: 55 Success (%); Primary · REA 100 scenes; primary-table-checked; paper date 2026-10-30. Checked Table 2. 27 of 50 clean and 28 of 50 randomized scenes succeeded. The overall percentage covers 100 episodes. The historical policies and the extension ran in different windows. [Original results](https://arxiv.org/html/2610.42053)
- **robotwin / REA · Learned**: 84 Success (%); Primary · REA 100 scenes; primary-table-checked; paper date 2026-10-30. Checked Table 2. 44 of 50 clean and 40 of 50 randomized scenes succeeded. The overall percentage covers 100 episodes. The historical policies and the extension ran in different windows. [Original results](https://arxiv.org/html/2610.42053)
- **robotwin / REA · Mixed**: 86 Success (%); Primary · REA 100 scenes; primary-table-checked; paper date 2026-10-30. Checked Table 2. 44 of 50 clean and 42 of 50 randomized scenes succeeded. The overall percentage covers 100 episodes. The historical policies and the extension ran in different windows. [Original results](https://arxiv.org/html/2610.42053)

[Source 1](https://arxiv.org/html/2610.42053) · [Source 2](https://arxiv.org/abs/2610.42053) · [Source 3](https://mikeeeeeeeeeeeeee.github.io/REA/)

## TinyAstral

[TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents](https://arxiv.org/abs/2610.41216) · 2026-10-30 · Tables 1 to 4 on RoboTwin 2.0, Guava, LIBERO-PRO, SimplerEnv, VLABench, EB-Manip..

Tests proposed tool and prompt changes on paired episodes. Once the interface is fixed, reasoning and recovery trajectories from the teacher train a smaller planner.

**Interpretation limits.** The three training benchmarks use strict success. Three transfer benchmarks use their own measures. Accelerator time is measured on a separate sample.

- **libero-pro / TinyAstral · 2B**: 69 Success (%); Primary · TinyAstral strict success; primary-table-checked; paper date 2026-10-30. Checked Table 2. 300 episodes covering original conditions and four perturbation types with two seeds per case. The benchmark family supplies training data. [Original results](https://arxiv.org/html/2610.41216)
- **libero-pro / TinyAstral · 4B**: 78.3 Success (%); Primary · TinyAstral strict success; primary-table-checked; paper date 2026-10-30. Checked Table 2. 300 episodes covering original conditions and four perturbation types with two seeds per case. The benchmark family supplies training data. [Original results](https://arxiv.org/html/2610.41216)

[Source 1](https://arxiv.org/html/2610.41216) · [Source 2](https://arxiv.org/abs/2610.41216) · [Source 3](https://garfield-kh.github.io/TinyAstral/)

## Anchor 1

[Anchor 1: Precise and Stable Humanoid Control for Whole-Body Manipulation](https://arxiv.org/abs/2611.00193) · 2026-10-30 · Tables 1 and 2 and controller evaluations · AMASS, Isaac Sim, MuJoCo

Uses calibrated sparse motion references to preserve manipulation constraints while allowing the humanoid to choose a stable whole-body pose.

**Interpretation limits.** Controller tracking error and manipulation outcomes are distinct. A referenced baseline repository does not establish a release of this controller.


[Source 1](https://arxiv.org/html/2611.00193) · [Source 2](https://arxiv.org/abs/2611.00193)

## CaPtain

[CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic](https://arxiv.org/abs/2610.40799) · 2026-10-29 · Method and evaluation sections or original results tables

Trains a small agent to choose perception and guarded motion primitives. A physics critic assigns credit to actions during multi-turn reinforcement learning.

**Interpretation limits.** Table 1 reports distinct three-suite and four-suite LIBERO-PRO results. The real-arm transfer study adapts in simulation. The published policy uses no frontier calls at test time.

- **libero-pro / CaPtain-4B · 3 suites**: 78.5 Success (%); Primary · Physics critic · 3 suites; primary-table-checked; paper date 2026-10-29. Checked Table 1. Supervised and reinforcement learning checkpoint. 600 episodes. No frontier API, learned low-level policy or in-domain demonstrations at test time. [Original results](https://arxiv.org/html/2610.40799)
- **libero-pro / CaPtain-4B · 4 suites**: 68.6 Success (%); Primary · Physics critic · 4 suites; primary-table-checked; paper date 2026-10-29. Checked Table 1. Supervised and reinforcement learning checkpoint. 800 episodes. No frontier API, learned low-level policy or in-domain demonstrations at test time. [Original results](https://arxiv.org/html/2610.40799)

[Source 1](https://arxiv.org/html/2610.40799) · [Source 2](https://arxiv.org/abs/2610.40799)

## Gym-Anything for Robotics

[Gym-Anything for Robotics: Scaling physical simulations with digital agents](https://arxiv.org/abs/2610.40565) · 2026-10-29 · Tables 1 to 3 and 6 on RoboWorld.

Coding agents construct simulations and executable task checks. The authors use these environments to train policies and test agents on new jobs.

**Interpretation limits.** The easier 25-task training subset is distinct from the 25 held-out environments. Reward can increase without completing the task.


[Source 1](https://arxiv.org/html/2610.40565) · [Source 2](https://arxiv.org/abs/2610.40565) · [Source 3](https://gym-anything.github.io/robotics)

## EvoLife

[Ask to Evolve: A Unified Harness for Lifelong Embodied Navigation with Hybrid Action Space and Persistent Memory](https://arxiv.org/abs/2610.39446) · 2026-10-29 · Tables 2 to 5 on R2R-CE, RxR-CE, HM3D-OVON, HM3D v2, VL-LN, CoIN, LHPR-VLN, GOAT-Bench.

Lets a navigation agent move, request help and store routes for future visits. Memory and questions provide additional evidence when instructions are incomplete.

**Interpretation limits.** Table 2 lists episode and subtask counts separately. Sequential goals require every stop to succeed. Asking a person changes the information budget.


[Source 1](https://arxiv.org/html/2610.39446) · [Source 2](https://arxiv.org/abs/2610.39446) · [Source 3](https://kai-sheng-caesar.github.io/EvoLife-Web/)

## OmniBrain-0

[OmniBrain-0: A Unified Agentic Model for Embodied Intelligence](https://arxiv.org/abs/2610.36013) · 2026-10-26 · Tables 1 to 5 and Section 9 on LIBERO-Pro, LIBERO-Plus, RoboCasa365, RoboTwin 2.0, R2R-CE.

Distills specialized teachers into a shared planner for navigation and manipulation. A separate agent revises evaluation rubrics and step reminders from execution traces.

**Interpretation limits.** The four-suite task and swap test has 800 episodes. The seven perturbation groups use 840 episodes. RoboTwin evaluates five seeds per setting and task.

- **libero-pro / OmniBrain-0 · 4B**: 62.4 Success (%); Primary · OmniBrain-0 task and swap; primary-table-checked; paper date 2026-10-26. Checked Table 1 and Section 9. 100 episodes per condition across eight conditions, 800 total. Task and swap shifts only. [Original results](https://arxiv.org/html/2610.36013)
- **libero-plus / OmniBrain-0 · 4B**: 82.3 Success (%); Primary · OmniBrain-0 sampled variants; primary-table-checked; paper date 2026-10-26. Checked Table 2 and Section 9. Four suites with 30 tasks per perturbation and suite, all on seed zero. This is an 840-episode sample. [Original results](https://arxiv.org/html/2610.36013)
- **robotwin / OmniBrain-0 · 4B**: 87.2 Success (%); Primary · OmniBrain-0 five-seed test; primary-table-checked; paper date 2026-10-26. Checked Table 4 and Section 9. 50 tasks and five seeds per setting per task, 500 episodes overall. [Original results](https://arxiv.org/html/2610.36013)
- **robocasa365 / OmniBrain-0 · 4B**: 33.6 Success (%); Primary · OmniBrain-0 task macro average; primary-table-checked; paper date 2026-10-26. Checked Table 3 and Section 9. Each of 50 tasks is weighted equally. The 18 atomic tasks use ten seeds each and both groups of 16 composite tasks use five. The 340 episodes carry unequal weights. [Original results](https://arxiv.org/html/2610.36013)
- **libero-pro / OmniBrain-0 · 9B**: 65.5 Success (%); Primary · OmniBrain-0 task and swap; primary-table-checked; paper date 2026-10-26. Checked Table 1 and Section 9. 100 episodes per condition across eight conditions, 800 total. Task and swap shifts only. [Original results](https://arxiv.org/html/2610.36013)
- **libero-plus / OmniBrain-0 · 9B**: 83.8 Success (%); Primary · OmniBrain-0 sampled variants; primary-table-checked; paper date 2026-10-26. Checked Table 2 and Section 9. Four suites with 30 tasks per perturbation and suite, all on seed zero. This is an 840-episode sample. [Original results](https://arxiv.org/html/2610.36013)
- **robotwin / OmniBrain-0 · 9B**: 88.2 Success (%); Primary · OmniBrain-0 five-seed test; primary-table-checked; paper date 2026-10-26. Checked Table 4 and Section 9. 50 tasks and five seeds per setting per task, 500 episodes overall. [Original results](https://arxiv.org/html/2610.36013)
- **robocasa365 / OmniBrain-0 · 9B**: 39.6 Success (%); Primary · OmniBrain-0 task macro average; primary-table-checked; paper date 2026-10-26. Checked Table 3 and Section 9. Each of 50 tasks is weighted equally. The 18 atomic tasks use ten seeds each and both groups of 16 composite tasks use five. The 340 episodes carry unequal weights. [Original results](https://arxiv.org/html/2610.36013)
- **libero-pro / OmniBrain-0 · RSI**: 69.3 Success (%); Primary · OmniBrain-0 task and swap; primary-table-checked; paper date 2026-10-26. Checked Table 1 and Section 9. 100 episodes per condition across eight conditions, 800 total. Task and swap shifts only. [Original results](https://arxiv.org/html/2610.36013)
- **libero-plus / OmniBrain-0 · RSI**: 84.5 Success (%); Primary · OmniBrain-0 sampled variants; primary-table-checked; paper date 2026-10-26. Checked Table 2 and Section 9. Four suites with 30 tasks per perturbation and suite, all on seed zero. This is an 840-episode sample. [Original results](https://arxiv.org/html/2610.36013)
- **robotwin / OmniBrain-0 · RSI**: 89.4 Success (%); Primary · OmniBrain-0 five-seed test; primary-table-checked; paper date 2026-10-26. Checked Table 4 and Section 9. 50 tasks and five seeds per setting per task, 500 episodes overall. [Original results](https://arxiv.org/html/2610.36013)
- **robocasa365 / OmniBrain-0 · RSI**: 43.2 Success (%); Primary · OmniBrain-0 task macro average; primary-table-checked; paper date 2026-10-26. Checked Table 3 and Section 9. Each of 50 tasks is weighted equally. The 18 atomic tasks use ten seeds each and both groups of 16 composite tasks use five. The 340 episodes carry unequal weights. [Original results](https://arxiv.org/html/2610.36013)

[Source 1](https://arxiv.org/html/2610.36013) · [Source 2](https://arxiv.org/abs/2610.36013) · [Source 3](https://public-bots.github.io/OmniBrain-0/)

## Zero-real Agent Policy

[Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics](https://arxiv.org/abs/2610.35817) · 2026-10-26 · Tables 1 to 3 on RoboLab-120.

Uses successful simulated interactions to improve the motion skills of a pretrained planner without real demonstrations or teacher distillation.

**Interpretation limits.** Table 1 adapts RoboLab-120 to two arms. The physical tasks have a different distribution and the same harness is used to compare planners.


[Source 1](https://arxiv.org/html/2610.35817) · [Source 2](https://arxiv.org/abs/2610.35817) · [Source 3](https://zero-real.github.io/)

## FastHarness

[FastHarness: Experience-Driven Review Scheduling for Vision-Language-Action Policies](https://arxiv.org/abs/2610.31427) · 2026-10-22 · Tables 1 to 3 on RoboDojo.

Uses stage memory to skip routine reviews and reserves model calls for uncertain steps and recovery. The action policy remains frozen and continues to see current observations.

**Interpretation limits.** Four simulated tasks have different budgets. Completion, reviewer cost and recovery events describe distinct aspects of the experiment.


[Source 1](https://arxiv.org/html/2610.31427) · [Source 2](https://arxiv.org/abs/2610.31427)

## AW-0

[Agentic World Action Models](https://arxiv.org/abs/2610.30136) · 2026-10-21 · Tables 1, 11 and 12 on RoboTwin 2.0.

Models code, future video and motor actions as coupled streams. A hybrid inference mode chooses between executing a generated skill and following direct action chunks.

**Interpretation limits.** The hybrid mode improves randomized success while lowering clean success. Control-channel usage depends on the episode outcome and differs from the percentage of tasks solved.

- **robotwin / AW-0 · Direct**: 50.7 Success (%); Primary · AW-0 execution modes; primary-table-checked; paper date 2026-10-21. Checked Tables 1, 11 and 12. 50 rollouts per task per setting across 50 tasks. The hybrid mode can execute skill code in place of an action chunk. [Original results](https://arxiv.org/html/2610.30136)
- **robotwin / AW-0 · Hybrid**: 46.2 Success (%); Primary · AW-0 execution modes; primary-table-checked; paper date 2026-10-21. Checked Tables 1, 11 and 12. 50 rollouts per task per setting across 50 tasks. The hybrid mode can execute skill code in place of an action chunk. [Original results](https://arxiv.org/html/2610.30136)

[Source 1](https://arxiv.org/html/2610.30136) · [Source 2](https://arxiv.org/abs/2610.30136) · [Source 3](https://agentic-wam.github.io/)

## TARSphere

[TARSphere: A Robot-Oriented Full-Stack Framework for Long-Horizon Embodied Agents in Evolving Physical and Social Environments](https://arxiv.org/abs/2610.30043) · 2026-10-21 · Section 3 and Table 2 on GRScenes-100, TARSphere-Bench, Isaac Sim.

Tracks memory and physical execution while simulated people update requests. A state machine controls social events and dialogue during navigation and delivery.

**Interpretation limits.** The benchmark scores progress and success separately. Means use valid scored runs. Falls and collisions are measured even when a task makes progress.


[Source 1](https://arxiv.org/html/2610.30043) · [Source 2](https://arxiv.org/abs/2610.30043) · [Source 3](https://xuyicheng-zju.github.io/TARSphere/)

## AgenticRoboRL

[AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics](https://arxiv.org/abs/2610.28589) · 2026-10-20 · Tables 1 to 3 on LIBERO-Pro, LIBERO-Plus.

Updates the planner through supervised learning and reinforcement learning while holding the low-level policy and tool interface fixed. Adapters connect different robot execution environments.

**Interpretation limits.** The main comparison fixes the RPent interface. The 800-episode task and swap panel and the 10,030-condition perturbation test have different coverage.

- **libero-pro / AgenticRoboRL · Base**: 18.1 Success (%); Primary · Planner post-training; primary-table-checked; paper date 2026-10-20. Checked Table 1. RPent with a 9B planner, frozen low-level controller and no external memory. Eight conditions including Long. Ten tasks and ten initial states per condition total 800 episodes. [Original results](https://arxiv.org/html/2610.28589)
- **libero-plus / AgenticRoboRL · Base**: 19.2 Success (%); Primary · Planner post-training; primary-table-checked; paper date 2026-10-20. Checked Table 2. RPent with a 9B planner, frozen low-level controller and no external memory. All 10,030 configurations. The planner has no Plus-specific training. [Original results](https://arxiv.org/html/2610.28589)
- **libero-pro / AgenticRoboRL · Supervised**: 65.1 Success (%); Primary · Planner post-training; primary-table-checked; paper date 2026-10-20. Checked Table 1. RPent with a 9B planner, frozen low-level controller and no external memory. Eight conditions including Long. Ten tasks and ten initial states per condition total 800 episodes. [Original results](https://arxiv.org/html/2610.28589)
- **libero-plus / AgenticRoboRL · Supervised**: 66.7 Success (%); Primary · Planner post-training; primary-table-checked; paper date 2026-10-20. Checked Table 2. RPent with a 9B planner, frozen low-level controller and no external memory. All 10,030 configurations. The planner has no Plus-specific training. [Original results](https://arxiv.org/html/2610.28589)
- **libero-pro / AgenticRoboRL · Reinforcement learning**: 71 Success (%); Primary · Planner post-training; primary-table-checked; paper date 2026-10-20. Checked Table 1. RPent with a 9B planner, frozen low-level controller and no external memory. Eight conditions including Long. Ten tasks and ten initial states per condition total 800 episodes. [Original results](https://arxiv.org/html/2610.28589)
- **libero-plus / AgenticRoboRL · Reinforcement learning**: 72.2 Success (%); Primary · Planner post-training; primary-table-checked; paper date 2026-10-20. Checked Table 2. RPent with a 9B planner, frozen low-level controller and no external memory. All 10,030 configurations. The planner has no Plus-specific training. [Original results](https://arxiv.org/html/2610.28589)

[Source 1](https://arxiv.org/html/2610.28589) · [Source 2](https://arxiv.org/abs/2610.28589) · [Source 3](https://l-codingspace.github.io/AgenticRoboRL/)

## Skill-RSI

[Compile Once, Run Cheap: Frozen, Portable Skills for Embodied Agents, and What Recursive Self-Improvement Adds](https://arxiv.org/abs/2610.25114) · 2026-10-18 · Tables 2 and 3 on RoboTwin 2.0.

Compiles a manipulation procedure into portable code and freezes it before drawing validation layouts. The same skill can run alone or under a lower-cost model.

**Interpretation limits.** Four of seven tasks produced seven frozen skills. The most difficult task failed the joint requirement for success and zero safety aborts. Direct model control was not tested.


[Source 1](https://arxiv.org/html/2610.25114) · [Source 2](https://arxiv.org/abs/2610.25114)

## ForceBench

[ForceBench: Benchmarking Force Integration for Robotic Manipulation](https://arxiv.org/abs/2610.19604) · 2026-10-14 · Tables I to III on ForceBench, Isaac Lab.

Compares six ways to feed wrist force and torque to a shared control backbone. Tasks require inferring hidden properties, adapting to resistance and completing assemblies.

**Interpretation limits.** Table I gives equal weight to eight simulated tasks with 200 episodes each. Table II tests hardware with 20 trials per pair.

- **forcebench / π0.5 · No force**: 23.25 Success (%); Primary · ForceBench training study; primary-table-checked; paper date 2026-10-14. Checked Table I. 200 episodes per task and method with a shared backbone. Each task contributes equally to the reported mean. [Original results](https://arxiv.org/html/2610.19604)
- **forcebench / π0.5 · Prompt Fusion**: 35.31 Success (%); Primary · ForceBench training study; primary-table-checked; paper date 2026-10-14. Checked Table I. 200 episodes per task and method with a shared backbone. Each task contributes equally to the reported mean. [Original results](https://arxiv.org/html/2610.19604)

[Source 1](https://arxiv.org/html/2610.19604) · [Source 2](https://arxiv.org/abs/2610.19604) · [Source 3](https://forcebench-platform.github.io/)

## RoboSimStudio

[RoboSimStudio: An Interactive Toolkit for Human and Agent Rapid Real2Sim of Robot Manipulation Tasks](https://arxiv.org/abs/2610.18835) · 2026-10-13 · Table 1 and reconstruction experiments on Newton.

Exposes solver settings, material properties and contact models in editable simulations. People and coding agents compare observed motion with simulated interactions and change the scene.

**Interpretation limits.** The paper studies reconstruction with visual and force feedback. The toolkit supports multiple protocols and supplies no universal policy ranking.


[Source 1](https://arxiv.org/html/2610.18835) · [Source 2](https://arxiv.org/abs/2610.18835) · [Source 3](https://robosimstudio.github.io)

## SuperNav

[SuperNav: An Agentic Navigation System for Any Task in Any Scene](https://arxiv.org/abs/2610.12126) · 2026-10-08 · Tables 1 to 4 on Habitat-GS, HM3Dv2, HM3D-OVON, AI2-THOR, Demand-Bench.

Separates request interpretation and visual decisions from motion execution. The model revises image targets after each navigation attempt.

**Interpretation limits.** Table 1 changes the executor while keeping the planner. Instance and category goals use distinct success rules.


[Source 1](https://arxiv.org/html/2610.12126) · [Source 2](https://arxiv.org/abs/2610.12126) · [Source 3](https://zju3dv.github.io/SuperNav/)

## Long-WAM

[Long-WAM: Scaling the Context of World-Action Models](https://arxiv.org/abs/2610.10528) · 2026-10-07 · Method and evaluation sections or original results tables

Pretrains a causal video model on robot and human experience, then compares action decoding with no future video, joint video and action denoising, and video prediction followed by inverse dynamics.

**Interpretation limits.** The inverse dynamics variant predicts future video at inference. Its LIBERO table average differs from the simple mean of the four displayed values. The co-denoising Long cell also differs from the discussion. Optimized and asynchronous runs have separate timing and success measurements.

- **libero / Long-WAM · w/o V**: 97.3 Success (%); Primary · Long-WAM inference ablation; primary-table-checked; paper date 2026-10-07. Checked Table 1 in the PDF. Action denoising without future video denoising. [Original results](https://arxiv.org/pdf/2610.10528)
- **robotwin / Long-WAM · w/o V**: 92 Success (%); Primary · Long-WAM synchronous inference; primary-table-checked; paper date 2026-10-07. Checked Table 2 in the PDF. Action denoising without future video denoising. Synchronous paper evaluation. Excludes asynchronous and optimized latency variants. Clean-only training was not established. [Original results](https://arxiv.org/pdf/2610.10528)
- **libero / Long-WAM · CoD**: 97.8 Success (%); Primary · Long-WAM inference ablation; primary-table-checked; paper date 2026-10-07. Checked Table 1 in the PDF. Joint denoising of future video and actions. Table 1 gives 95.8% for Long. The discussion gives 97.8%, which matches the table average. [Original results](https://arxiv.org/pdf/2610.10528)
- **robotwin / Long-WAM · CoD**: 93.6 Success (%); Primary · Long-WAM synchronous inference; primary-table-checked; paper date 2026-10-07. Checked Table 2 in the PDF. Joint denoising of future video and actions. Synchronous paper evaluation. Excludes asynchronous and optimized latency variants. Clean-only training was not established. [Original results](https://arxiv.org/pdf/2610.10528)
- **libero / Long-WAM · IDM**: 99.5 Success (%); Primary · Long-WAM inference ablation; primary-table-checked; paper date 2026-10-07. Checked Table 1 in the PDF. Predicts future video latents before denoising actions. The reported 99.5% average differs from the 99.25% arithmetic mean of the displayed cells. [Original results](https://arxiv.org/pdf/2610.10528)
- **robotwin / Long-WAM · IDM**: 94.4 Success (%); Primary · Long-WAM synchronous inference; primary-table-checked; paper date 2026-10-07. Checked Table 2 in the PDF. Predicts future video latents before denoising actions. Synchronous paper evaluation. Excludes asynchronous and optimized latency variants. Clean-only training was not established. [Original results](https://arxiv.org/pdf/2610.10528)

[Source 1](https://arxiv.org/html/2610.10528) · [Source 2](https://arxiv.org/abs/2610.10528) · [Source 3](https://nvlabs.github.io/LongLive/Long-WAM/) · [Source 4](https://arxiv.org/pdf/2610.10528)

## Uncertainty-triggered reasoning

[Triggering Generalist Reasoning via Predictive Uncertainty for Dual-System VLA](https://arxiv.org/abs/2610.05025) · 2026-10-04 · Tables 1 and 2 · CALVIN

Uses predictive uncertainty to decide when a specialist needs renewed guidance from a generalist model.

**Interpretation limits.** The cost of a reasoning call differs from total task latency. The trigger frequency depends on the policy and threshold.


[Source 1](https://arxiv.org/html/2610.05025) · [Source 2](https://arxiv.org/abs/2610.05025)

## DexJoCo-X

[DexJoCo-X: Benchmarking Action Representations for Multi-Hand Dexterous Manipulation](https://arxiv.org/abs/2610.03278) · 2026-10-02 · Tables I and II on DexJoCo-X.

Holds scenes and success checks fixed while changing hand geometry and action representation. A common control interface supports seven hand designs.

**Interpretation limits.** Table I reports three evaluations of 50 rollouts per hand and task. Rounded task values cannot recover exact averages. The corpus has 2,100 demonstrations.


[Source 1](https://arxiv.org/html/2610.03278) · [Source 2](https://arxiv.org/abs/2610.03278)

## RPG

[Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents](https://arxiv.org/abs/2610.02204) · 2026-10-01 · Practice environment (MuJoCo).

Reconstructs practice tasks from demonstration data and revises execution software in simulation while keeping model parameters frozen.

**Interpretation limits.** The system passes 30 physical trials over three tasks after common calibration and hardware adaptation. Calibration is part of the transfer protocol.


[Source 1](https://arxiv.org/html/2610.02204) · [Source 2](https://arxiv.org/abs/2610.02204) · [Source 3](https://rpg-robot.github.io/)

## SenseNova embodied agent study

[Has GPT-6-Astra Achieved Embodied Intelligence?](https://sensenova.ai/gpt-6/assets/docs/has_gpt-6_achieved_embodied_intelligence.pdf?v=20261127) · 2026-10 · Method and evaluation sections or original results tables

Studies GPT-6-Astra as a planner across twelve benchmarks. The system combines frozen task guidance, action review and adaptive execution chunks.

**Interpretation limits.** The study varies demonstration access and execution budgets up to ten times the default. Its original RoboDojo experiment differs from the later Agent board excluding Open.


[Source 1](https://sensenova.ai/gpt-6/assets/docs/has_gpt-6_achieved_embodied_intelligence.pdf?v=20261127) · [Source 2](https://sensenova.ai/gpt-6/index.html) · [Source 3](https://github.com/OpenSenseNova/SenseNova-RoboRSI)

## SEEK

[Benchmarking and Enhancing Skill-Level Memory for Partially Observable Robotic Manipulation](https://arxiv.org/abs/2609.38886) · 2026-09-30 · Method and evaluation sections or original results tables

Combines three memory mechanisms to infer hidden task state when similar observations require different actions.

**Interpretation limits.** HIDE splits counting, prior-state recall and progress tracking into five tasks each. Four physical tasks provide separate transfer evidence.


[Source 1](https://arxiv.org/html/2609.38886) · [Source 2](https://arxiv.org/abs/2609.38886) · [Source 3](https://nanamma.github.io/HIDE-SEEK/)

## EgoHumanoid-V2

[EgoHumanoid-V2: Human-to-Humanoid Transfer of Coordinated Whole-Body Skills for Loco-Manipulation](https://arxiv.org/abs/2609.37181) · 2026-09-29 · Human demonstration and teleoperation comparison.

Aligns human demonstrations to whole-body robot actions through kinematic correction and dynamics-aware refinement.

**Interpretation limits.** Collection cost is measured per episode. The comparison with teleoperation depends on the task and robot configuration.


[Source 1](https://arxiv.org/html/2609.37181) · [Source 2](https://arxiv.org/abs/2609.37181)

## CoHuB

[CoHuB: A Simulation Benchmark for Multi-Humanoid Collaboration](https://arxiv.org/abs/2609.34782) · 2026-09-28 · Task definitions (CoHuB).

Evaluates coordination among humanoids acting from individual egocentric views in a shared environment.

**Interpretation limits.** Eight tasks require two humanoids and two require three. Increasing team size changes both the visual context and the coordination problem.


[Source 1](https://arxiv.org/html/2609.34782) · [Source 2](https://arxiv.org/abs/2609.34782) · [Source 3](https://meat124.github.io/CoHuB/)

## InternW0

[InternW0: A Foundational Physical World Model for Efficient Real-World Interactions](https://arxiv.org/abs/2609.27656) · 2026-09-23 · Tables 1 to 6 and asynchronous inference · InternData-A1, AgibotWorld, RoboCOIN, Galaxea, EgoLab, RoboDojo, LIBERO, RoboTwin 2.0

Runs a predictive video expert and a lighter action expert at different rates to update robot commands while planning continues.

**Interpretation limits.** The reported 60.73 ms action update excludes video planning. Training on clean and randomized data differs from adapting on clean data alone.

- **libero / InternW0**: 98.6 Success (%); Primary · InternW0; primary-table-checked; paper date 2026-09-23. Checked Table 2. Original InternW0 model. The separate InternW0-Δ publication describes a different version. [Original results](https://arxiv.org/html/2609.27656)
- **robotwin / InternW0 · Full**: 93.12 Success (%); Primary · InternW0 · Full; primary-table-checked; paper date 2026-09-23. Checked Table 4. Clean and randomized training data, 100 rollouts per task per split across 50 tasks. [Original results](https://arxiv.org/html/2609.27656)
- **robotwin / InternW0 · Clean training**: 75.6 Success (%); Primary · InternW0 · Clean training; primary-table-checked; paper date 2026-09-23. Checked Table 5. Only clean training data, with separate clean and randomized evaluation. [Original results](https://arxiv.org/html/2609.27656)

[Source 1](https://arxiv.org/html/2609.27656) · [Source 2](https://arxiv.org/abs/2609.27656) · [Source 3](https://sage-physicalai.github.io/internw0/)

## AffordanceWAM

[AffordanceWAM: Affordance-Aware Joint World-Action Modeling for Robot Manipulation](https://arxiv.org/abs/2609.22332) · 2026-09-16 · Manipulation and transfer evaluation on CALVIN, RoboCasa.

Predicts where interaction is possible using a scalar and a spatial heatmap associated with generated future observations.

**Interpretation limits.** The transfer comparison changes the source of demonstrations. Generated affordances remain predictions rather than measured contacts.


[Source 1](https://arxiv.org/html/2609.22332) · [Source 2](https://arxiv.org/abs/2609.22332) · [Source 3](https://skywalker-yqz.github.io/AffordanceWAM/)

## Bench2Dex

[Bench2Dex: Benchmarking Visuo-Tactile Bimanual Dexterous Manipulation Across Dexterous Hands](https://arxiv.org/abs/2609.15726) · 2026-09-14 · Method and evaluation sections or original results tables

Converts simulated contact geometry into shared tactile observations for bimanual manipulation across dexterous hands.

**Interpretation limits.** The common interface supports comparisons across twelve hands. It does not reproduce a specific physical sensor. Full success, progress and efficiency have distinct definitions.


[Source 1](https://arxiv.org/html/2609.15726) · [Source 2](https://arxiv.org/abs/2609.15726) · [Source 3](https://bench2dex.github.io/)

## PhysBrain 1.5

[PhysBrain 1.5: From Vision-Language Models to Physical Foundation Models](https://arxiv.org/abs/2609.14973) · 2026-09-14 · Method and evaluation sections or original results tables

Encodes text, end-effector motion and dense visual targets as discrete sequences. Shared next-token training connects physical understanding, action generation and visual prediction.

**Interpretation limits.** The report evaluates understanding and presents action and prediction examples. The subsequent bimanual controller uses the two-billion-parameter backbone. Its RoboDojo scores belong to separate fine-tuned checkpoints.

- **robodojo / PhysBrain-1.5-VLA-3B**: 50.47 Task progress score; sim · Policy; official-snapshot; board update 2026-12-14. Full success rate: 45.78%. Family reference only; not the exact checkpoint described in this paper. The board evaluated model.pt on 42 tasks with three seeds. The later model-1214.pt reports 53.21 progress and 48.17% success outside this board row. The September paper describes the backbone. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/html/2609.14973) · [Source 2](https://arxiv.org/abs/2609.14973) · [Source 3](https://deepcybo-physai.github.io/PhysBrain-1.5/)

## MS-MEM

[MS-MEM: Multi-Skill Manipulation-Enhanced Mapping via Uncertainty- and Disturbance-Aware Action Selection](https://arxiv.org/abs/2609.02493) · 2026-09-02 · Mapping accuracy, manipulation counts and displacement comparisons

Combines pushing and grasping to improve a scene map while penalizing unnecessary changes to regions the robot already understands.

**Interpretation limits.** The authors measure object displacement independently of mapping accuracy. Lower disturbance alone cannot establish a better map.


[Source 1](https://arxiv.org/pdf/2609.02493) · [Source 2](https://arxiv.org/abs/2609.02493)

## N0-Foundation

[N₀-Foundation: Towards the Age of Tactile Intelligence](https://arxiv.org/abs/2608.29601) · 2026-08-30 · Tables 2 to 5 · NeoData, OpenNeoData, NeoReal, NeoSim

Synchronizes vision, touch and motion across six embodiments and converts sensor signals into force fields for action prediction.

**Interpretation limits.** The reported 30,000 hours concern the broader NeoData collection. OpenNeoData is a subset. Physical progress and terminal success use different scoring rules.

- **neoreal / π0.5 · NeoForce**: 32.5 Success (%); Primary · N0-Foundation · Physical; primary-table-checked; paper date 2026-08-30. Checked Table 3. Ten physical tasks. The same row reports 47.5 partial progress. [Original results](https://arxiv.org/html/2608.29601)

[Source 1](https://research.neoteai.com/n0-foundation/) · [Source 2](https://research.neoteai.com/assets/n0-foundation-report.pdf) · [Source 3](https://arxiv.org/abs/2608.29601) · [Source 4](https://arxiv.org/html/2608.29601)

## Riemann-1.0

[Riemann-1.0: An Embodied World Action Model for Physical AI](https://arxiv.org/abs/2608.27033) · 2026-08-27 · Method and evaluation sections or original results tables

Uses a causal sequence of visual observations, robot states and actions for online control and action-conditioned simulation. Pretraining moves from inferred actions in human video to measured robot trajectories.

**Interpretation limits.** Four physical manipulation tasks, held-out instructions and simulated task suites have separate evaluations. RoboTwin training includes both clean and randomized demonstrations.

- **libero / Riemann-1.0**: 99 Success (%); Primary · Riemann four-suite evaluation; primary-table-checked; paper date 2026-08-27. Checked Table 5. Four suites of ten tasks with 50 demonstrations per task. The displayed aggregate is the authors’ rounded value. [Original results](https://arxiv.org/html/2608.27033)
- **robotwin / Riemann-1.0**: 94.3 Success (%); Primary · Mixed clean and randomized demonstrations; primary-table-checked; paper date 2026-08-27. Checked Table 4. 50 bimanual tasks with 50 clean and 500 randomized demonstrations per task. Both evaluation splits use this mixed training condition. [Original results](https://arxiv.org/html/2608.27033)

[Source 1](https://arxiv.org/html/2608.27033) · [Source 2](https://arxiv.org/abs/2608.27033) · [Source 3](https://riemann-dynamics.github.io/Riemann-1.0-Website/)

## PACE

[PACE: Phase-Progress-Aware Credit for Long-Horizon Embodied Manipulation](https://arxiv.org/abs/2608.15026) · 2026-08-15 · Table 1 and physical manipulation tests · LIBERO-Long

Estimates progress within task phases to assign credit for intermediate actions in long manipulation episodes.

**Interpretation limits.** The Long suite and physical arm tests have separate outcomes. The paper also measures completion steps and critic error.

- **libero / PACE**: 83.3 Success (%); Primary · PACE · Long only; primary-table-checked; paper date 2026-08-15. Checked Table 1. Long-horizon evaluation. Critic error is reported in separate units. [Original results](https://arxiv.org/html/2608.15026)

[Source 1](https://arxiv.org/html/2608.15026) · [Source 2](https://arxiv.org/abs/2608.15026)

## HumanoidVLN

[HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments](https://arxiv.org/abs/2608.12860) · 2026-08-13 · Navigation and tracking evaluation on R2R, RxR, MP3D, HumanoidVLN, Isaac Sim.

Couples navigation decisions to physical locomotion through interchangeable path trackers across four humanoid embodiments.

**Interpretation limits.** Camera height, tracking dynamics and embodiment affect navigation. The four robot configurations share the simulation environment.


[Source 1](https://arxiv.org/html/2608.12860) · [Source 2](https://arxiv.org/abs/2608.12860) · [Source 3](https://humanoid-vln.github.io/)

## RoboSynChallenge

[RoboSynChallenge: Mastering Real-World Dexterity via Generalizing Synthesized Manipulation Skills](https://arxiv.org/abs/2608.12416) · 2026-08-12 · Method and evaluation sections or original results tables

Pairs a synthetic manipulation data pipeline with held-out physical trials to measure transfer from simulation to real robots.

**Interpretation limits.** Public simulation results and official real-world finals have separate evaluation conditions. The proposal and subsequent competition entries document different stages.


[Source 1](https://arxiv.org/html/2608.12416) · [Source 2](https://arxiv.org/abs/2608.12416) · [Source 3](https://edem-ai.github.io/RoboSynChallenge/html/)

## CAAT

[CAAT: Contact-Aware Attention Scaling and Tactile Masking for Data-Efficient Contact-Rich Manipulation](https://arxiv.org/abs/2608.01102) · 2026-08-02 · Physical object handling, including lifting and key extraction

Scales attention based on contact and masks tactile information to study when touch contributes to manipulation.

**Interpretation limits.** The relative benefit depends on the sensory interface and the contact phase. Results cover specific objects and actions.


[Source 1](https://arxiv.org/html/2608.01102) · [Source 2](https://arxiv.org/abs/2608.01102) · [Source 3](https://mrjiangjm.github.io/caat/)

## TacWAM

[TacWAM: Anchor-Guided World Action Model with Mechanics-Aware Tactile Prediction](https://arxiv.org/abs/2607.28391) · 2026-07-30 · Tactile action modeling and manipulation experiments · RoboPack

Uses mechanics-aware tactile information and reference anchors to predict contact evolution for manipulation.

**Interpretation limits.** The policy depends on its touch interface and sensor calibration. A vision-only baseline has access to different inputs.


[Source 1](https://arxiv.org/html/2607.28391) · [Source 2](https://arxiv.org/abs/2607.28391)

## N0-VTLA

[N₀-VTLA: Scaling Vision-Tactile-Language-Action Model with Latent Tactile Tokens](https://arxiv.org/abs/2607.23782) · 2026-07-26 · Tables 1 to 3 and offline policy improvement · NeoData, UniVTAC, NeoSim, NeoReal

Pretrains on synchronized demonstrations, predicts latent tactile tokens and uses advantage labels to learn from stored corrections and recoveries.

**Interpretation limits.** The authors report 63.8% across twenty simulation tasks. Three physical tasks test offline adaptation using a separate deployment corpus.

- **neosim / N0-VTLA**: 50.8 Success (%); Primary · N0-VTLA · Tactile policy; primary-table-checked; paper date 2026-07-26. Checked Table 2. Twelve tasks with tactile tokens. Single-arm and dual-arm means are 73.8 and 39.4. [Original results](https://arxiv.org/html/2607.23782)

[Source 1](https://research.neoteai.com/n0-vtla/) · [Source 2](https://research.neoteai.com/assets/n0-vtla-report.pdf) · [Source 3](https://arxiv.org/abs/2607.23782) · [Source 4](https://arxiv.org/html/2607.23782)

## N0-TWAM

[N₀-TWAM: Scaling Tactile-Native World-Action Model for Contact-Rich Manipulation](https://arxiv.org/abs/2607.23783) · 2026-07-26 · Tables 2 to 6 · NeoData, UniVTAC, NeoSim

Predicts contact and vision jointly while producing actions. Predicted contact also helps decide when to advance to the next manipulation stage.

**Interpretation limits.** The eight-task UniVTAC mean is 84.5%, compared with 49.4% on NeoSim and 46.3% on eight physical tasks. The three suites have different conditions.

- **neosim / N0-TWAM · Full**: 49.4 Success (%); Primary · N0-TWAM · Tactile signals; primary-table-checked; paper date 2026-07-26. Checked Table 8. Observed and predicted tactile signals. Mean over four single-arm and eight dual-arm tasks. [Original results](https://arxiv.org/html/2607.23783)
- **neosim / N0-TWAM · Without prediction**: 41.1 Success (%); Primary · N0-TWAM · Tactile signals; primary-table-checked; paper date 2026-07-26. Checked Table 8. Removes the predicted tactile pathway. Mean over four single-arm and eight dual-arm tasks. [Original results](https://arxiv.org/html/2607.23783)
- **neosim / N0-TWAM · Without observations**: 29.6 Success (%); Primary · N0-TWAM · Tactile signals; primary-table-checked; paper date 2026-07-26. Checked Table 8. Removes observed tactile signals. Mean over four single-arm and eight dual-arm tasks. [Original results](https://arxiv.org/html/2607.23783)

[Source 1](https://research.neoteai.com/n0-twam/) · [Source 2](https://research.neoteai.com/assets/n0-twam-report.pdf) · [Source 3](https://arxiv.org/abs/2607.23783) · [Source 4](https://arxiv.org/html/2607.23783)

## Harness VLA

[Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents](https://arxiv.org/abs/2607.08448) · 2026-07-09 · Method and evaluation sections or original results tables

A coding agent decomposes instructions into manipulation primitives, uses execution memory and selectively calls a frozen vision-language-action controller for local motion.

**Interpretation limits.** The original paper varies both the coding agent and the frozen backend. The December RoboDojo submission has an official exception marker and its exact runtime is not specified by the July paper.

- **robodojo / RPent-HarnessVLA**: 76.85 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-15. Full success rate: 71.81%. Family reference only; not the exact checkpoint described in this paper. Official asterisk for task-specific time budgets. The four-category Agent average excludes Open. The RPent paper describes the method family. Its exact December configuration is unverified. Previously listed as HarnessVLA. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **libero / Harness VLA · CC**: 96 Success (%); Primary · Frozen controller · agent wrapper; primary-table-checked; paper date 2026-07-09. Checked Table 2. Ten seeds per task with the frozen pi05_libero130_fullshot backend. The paper identifies the coding agent as CC. [Original results](https://arxiv.org/html/2607.08448)
- **libero-pro / Harness VLA · Codex**: 72.1 Success (%); Primary · Harness VLA · instruction and position perturbations; primary-table-checked; paper date 2026-07-09. Checked Table 3. Four suites with instruction redirection and position swaps, including LIBERO-10. Comparisons missing the two long-horizon cells have different coverage. [Original results](https://arxiv.org/html/2607.08448)
- **libero-pro / Harness VLA · CC**: 82.4 Success (%); Primary · Harness VLA · instruction and position perturbations; primary-table-checked; paper date 2026-07-09. Checked Table 3. Four suites with instruction redirection and position swaps, including LIBERO-10. Comparisons missing the two long-horizon cells have different coverage. [Original results](https://arxiv.org/html/2607.08448)
- **robotwin / Harness VLA · Codex**: 58 Success (%); Primary · Frozen LingBot-VLA backend · randomized test; primary-table-checked; paper date 2026-07-09. Checked Table 6. The agent delegates primitives to a frozen post-trained controller. Reports only clean-to-random performance. [Original results](https://arxiv.org/html/2607.08448)
- **robotwin / Harness VLA · CC**: 58.4 Success (%); Primary · Frozen LingBot-VLA backend · randomized test; primary-table-checked; paper date 2026-07-09. Checked Table 6. The agent delegates primitives to a frozen post-trained controller. Reports only clean-to-random performance. [Original results](https://arxiv.org/html/2607.08448)

[Source 1](https://arxiv.org/html/2607.08448) · [Source 2](https://arxiv.org/abs/2607.08448) · [Source 3](https://harnessvla.github.io/)

## Robot table tennis physics

[Physics Models for Sim-to-Real Transfer in Professional-Level Robot Table Tennis](https://arxiv.org/abs/2606.28805) · 2026-06-27 · Ball dynamics fitting and real landing measurements

Fits ball flight and impact models to improve transfer of robot table tennis policies from simulation.

**Interpretation limits.** Landing-position error evaluates projectile prediction. Rally outcomes also depend on sensing and execution.


[Source 1](https://arxiv.org/html/2606.28805) · [Source 2](https://arxiv.org/abs/2606.28805) · [Source 3](https://ace.ai.sony/)

## MuseVLA

[MuseVLA: Adaptive Multimodal Sensing for Robotic Manipulation](https://arxiv.org/abs/2606.17598) · 2026-06-16 · Sensor selection and unseen-task experiments.

Selects a sensing modality and target from language and visual context before calling additional sensors on demand.

**Interpretation limits.** Zero-shot results require the corresponding physical sensors and target localization. The sensing budget differs from fixed-input policies.


[Source 1](https://arxiv.org/html/2606.17598) · [Source 2](https://arxiv.org/abs/2606.17598) · [Source 3](https://microsoft.github.io/MuseVLA/)

## HumanoidArena

[HumanoidArena: Benchmarking Egocentric Hierarchical Whole-body Learning](https://arxiv.org/abs/2606.17833) · 2026-06-16 · Sections 3.4 and 3.5 and Tables 1 and 2 on HumanoidArena.

Pairs an egocentric planner with a motion tracker and tests whether intermediate whole-body commands transfer across tracking backends.

**Interpretation limits.** The seven tasks require active lower-body coordination. A tracker change tests a different failure mode from a scene perturbation.


[Source 1](https://arxiv.org/html/2606.17833) · [Source 2](https://arxiv.org/abs/2606.17833) · [Source 3](https://humanoidarena.github.io)

## LIBERO-Occ

[LIBERO-Occ: Evaluating and Improving Vision-Language-Action Models under Scene-Induced Occlusion via Viewpoint Imagination](https://arxiv.org/abs/2606.10862) · 2026-06-09 · Method and evaluation sections or original results tables

Tests occlusion of manipulated objects and receptacles. Viewpoint Imagination predicts a complementary view at inference and combines it with the observed image for control.

**Interpretation limits.** An imagined view and a ground-truth complementary view use different information. Compare methods by target and severity as well as overall success.

- **libero / Viewpoint Imagination**: 90.75 Success (%); Primary · Original with imagined complementary view; primary-table-checked; paper date 2026-06-09. Checked Table 2, Ours row. Original evaluation with a generated view. The ground-truth complementary view baseline is excluded. [Original results](https://arxiv.org/html/2606.10862)
- **libero-occ / Viewpoint Imagination**: 65.05 Success (%); Primary · Occluded with imagined complementary view; primary-table-checked; paper date 2026-06-09. Checked Table 2, Ours row. Occluded evaluation with a generated view. The ground-truth complementary view baseline is excluded. [Original results](https://arxiv.org/html/2606.10862)

[Source 1](https://arxiv.org/html/2606.10862) · [Source 2](https://arxiv.org/abs/2606.10862)

## HWM-0

[HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](https://arxiv.org/abs/2612.24933) · 2026-12-10 · Full report, Sections 2 to 4 and Tables 2, 6 and 8

Learns embodied understanding, future video and shared task-space actions from egocentric video, real robot data and simulation.

**Interpretation limits.** The 51-page release supersedes the December 10 preview. The five-category report checkpoint and the board entry HWM-0 Preview have different measurements. External planning and standalone policies have separate protocols.

- **robodojo / HWM-0 Preview**: 32.81 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 27.17%. Family reference only; not the exact checkpoint described in this paper. Table 2 of the complete report gives 48.20 progress and 40.89% success. The Preview submission has 32.81 and 27.17%. Its exact checkpoint remains unverified. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / HWM-0**: 48.2 Task progress score; Primary · HWM-0 technical-report policy; primary-table-checked; paper date 2026-12-10. Full success rate: 40.89%. Checked Table 2. Report checkpoint policy with five equally weighted categories and three seeds. Distinct from the board label HWM-0 Preview. [Original results](https://arxiv.org/pdf/2612.24933)
- **robotwin / HWM-0**: 93.08 Success (%); Primary · HWM-0 clean-demonstration fine-tune; primary-table-checked; paper date 2026-12-10. Checked Table 6. Training on Clean demonstrations. The Clean and Random evaluation splits are separate. [Original results](https://arxiv.org/pdf/2612.24933)
- **robotwin / HWM-0**: 89.62 Success (%); Primary · HWM-0 clean-demonstration fine-tune; primary-table-checked; paper date 2026-12-10. Checked Table 6. Training on Clean demonstrations. Random layout and appearance evaluation. [Original results](https://arxiv.org/pdf/2612.24933)
- **libero-plus / HWM-0**: 94.5 Success (%); Primary · HWM-0 seven-category macro average; primary-table-checked; paper date 2026-12-10. Checked Table 8. Equal-weight mean across seven perturbations. The report also records a source-reported aggregate of 94.2% with different weighting. [Original results](https://arxiv.org/pdf/2612.24933)
- **robodojo / HWM-0**: 48.15 Task progress score; sim · Policy; official-snapshot; board update 2026-12-29. Full success rate: 41.29%. Family reference only; not the exact checkpoint described in this paper. Table 2 reports 48.20 progress and 40.89% success. The board reports 48.15 and 41.29%. The exact run is unresolved and HWM-0 Preview is a separate entry. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/pdf/2612.24933) · [Source 2](https://arxiv.org/abs/2612.24933) · [Source 3](https://github.com/HorizonRobotics/HWM) · [Source 4](https://horizonrobotics.github.io/HWM/assets/hwm-0-technical-report-preview.pdf) · [Source 5](https://horizonrobotics.github.io/HWM/) · [Source 6](https://github.com/HorizonRobotics/HWM/commit/c250044d22c196454d925ee6c8e5ad701993c8fa) · [Source 7](https://github.com/HorizonRobotics/HWM/commit/1a7f3770a58c3701a25dd1177054421b55a381e2)

## RobotArena∞ 360

[RobotArena∞ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring](https://arxiv.org/abs/2612.15479) · 2026-12-09 · Method and evaluation sections or original results tables

Reconstructs interactive simulation scenes from robot images and compiles task milestones into deterministic state-based scoring programs.

**Interpretation limits.** Twenty reconstructed scenes and six evaluated policies provide simulation evidence. Lighting, controllers and latency affect real-world agreement.


[Source 1](https://arxiv.org/html/2612.15479) · [Source 2](https://arxiv.org/abs/2612.15479)

## Phycoder

[Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](https://arxiv.org/abs/2612.15470) · 2026-12-09 · Method and evaluation sections or original results tables

Trains native robot tool use through online reinforcement learning over fixed-size visual states and structured execution receipts.

**Interpretation limits.** The nominal result uses all 40 tasks and held-out initial states. Robustness is zero-shot on LIBERO-Plus. Both results concern a robot-use agent.

- **libero / Phycoder**: 75 Success (%); Primary · Four-suite robot-use agent; primary-table-checked; paper date 2026-12-09. Checked Section 4 and Table 1. Robot-use agent trained jointly on 40 tasks with binary simulation rewards. Evaluated on held-out initial states with an equal-suite macro average. [Original results](https://arxiv.org/html/2612.15470)
- **libero-plus / Phycoder**: 72.5 Success (%); Primary · Zero-shot robot-use agent; primary-table-checked; paper date 2026-12-09. Checked Table 1. Zero-shot robustness evaluation of the same robot-use agent trained in nominal LIBERO. [Original results](https://arxiv.org/html/2612.15470)

[Source 1](https://arxiv.org/html/2612.15470) · [Source 2](https://arxiv.org/abs/2612.15470)

## Robot Daily Exam

[Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](https://arxiv.org/abs/2612.15352) · 2026-12-09 · Method and evaluation sections or original results tables

Measures cross-day robot-agent adaptation with persistent physical state, simulated users and reusable notes or robot control code.

**Interpretation limits.** Simulation covers six workplaces with ten consecutive days each. User-simulator judgments can overestimate physically verified completion.


[Source 1](https://arxiv.org/html/2612.15352) · [Source 2](https://arxiv.org/abs/2612.15352)

## DEPO

[Efficient Real-World RL Post-Training in OOD Environments](https://arxiv.org/abs/2612.15351) · 2026-12-09 · Official abstract and bibliographic record

Reuses source demonstrations to learn task dynamics and value signals that guide physical reinforcement learning after a change in task setup.

**Interpretation limits.** Target results cover two contact-rich tasks with no added demonstrations in their target configurations.


[Source 1](https://arxiv.org/abs/2612.15351)

## Steer-S1

[Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277) · 2026-12-09 · Method and evaluation sections or original results tables

Pretrains a world-action model with goal, target box and end-effector trajectory guidance supplied by an external vision-language model.

**Interpretation limits.** Standalone and externally guided control are separate. The RoboDojo comparison weights five evaluation categories equally.

- **robodojo / Steer-S1 · guided**: 41.67 Task progress score; Primary · Guided world-action policy; primary-table-checked; paper date 2026-12-09. Full success rate: 34.24%. Checked Section 4 and Table 2. External GPT-6.1 Terra System 2 supplies guidance with medium reasoning effort. Five categories have equal weight. [Original results](https://arxiv.org/html/2612.15277)

[Source 1](https://arxiv.org/html/2612.15277) · [Source 2](https://arxiv.org/abs/2612.15277) · [Source 3](https://hanyangyu1021.github.io/Steer-S1/) · [Source 4](https://github.com/hanyangyu1021/Steer-S1)

## LoNG

[LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze](https://arxiv.org/abs/2612.15247) · 2026-12-09 · Official abstract and bibliographic record

Learns locomotion, route choice and gaze jointly with separate balance and navigation objectives and hindsight supervision for gaze.

**Interpretation limits.** The simulated point-goal comparison and physical demonstrations on stairs use distinct evidence.


[Source 1](https://arxiv.org/abs/2612.15247)

## RoboExam

[RoboExam: A Shared-Task Benchmark for Robotic Components and Systems](https://arxiv.org/abs/2612.15228) · 2026-12-09 · Method and evaluation sections or original results tables

Evaluates robot agents, world predictors and policies on shared manipulation cases with component-specific inputs and metrics.

**Interpretation limits.** The 24 tasks comprise 17 inherited and seven new tasks. Simulator conditions and physical deployment use different protocols.


[Source 1](https://arxiv.org/html/2612.15228) · [Source 2](https://arxiv.org/abs/2612.15228)

## Genius-Holo

[Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208) · 2026-12-09 · Official abstract and bibliographic record

Trains semantic understanding, future video and control jointly with a temporally consistent visual autoencoder and separate generation tower.

**Interpretation limits.** The system supports independent or joint video and action generation. Four real tasks form a separate evaluation.


[Source 1](https://arxiv.org/abs/2612.15208)

## DejaWorld

[DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding](https://arxiv.org/abs/2612.15199) · 2026-12-09 · Official abstract and bibliographic record

Adapts action-conditioned video prediction with relevant video-action context examples at inference without parameter updates.

**Interpretation limits.** The controller uses visual previews of candidate actions. Prediction quality and downstream execution are separate evaluations.


[Source 1](https://arxiv.org/abs/2612.15199)

## Atom-0.5

[Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data](https://arxiv.org/abs/2612.15177) · 2026-12-09 · Official abstract and bibliographic record

Continually pretrains interacting video and action experts on screened human and robot experience and stores subtask observations for long-horizon control.

**Interpretation limits.** The authors describe 14 data sources and a replay fraction. The abstract does not enumerate the sources or isolate all prediction modes.


[Source 1](https://arxiv.org/abs/2612.15177)

## RoboLive

[RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding](https://arxiv.org/abs/2612.15093) · 2026-12-09 · Official abstract and bibliographic record

Reads continuous targets from frozen vision-language attention features and combines event-driven plan composition with a 20 Hz controller.

**Interpretation limits.** Unpaused simulation changes the timing comparison. A learned attention probe and the reported physical transfer have separate evidence.


[Source 1](https://arxiv.org/abs/2612.15093)

## Lend Me Your Hands

[Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models](https://arxiv.org/abs/2612.15069) · 2026-12-09 · Official abstract and bibliographic record

Isolates egocentric pretraining choices and compares human-video and robot pretraining with a fixed robot post-training protocol.

**Interpretation limits.** The sample-matched comparison uses different hour totals. Egocentric-only describes pretraining and both methods use robot post-training.


[Source 1](https://arxiv.org/abs/2612.15069)

## SpecRUA

[SpecRUA: Speculative Robot-Use Agents](https://arxiv.org/abs/2612.14929) · 2026-12-09 · Method and evaluation sections or original results tables

Overlaps speculative read-only tool calls and action follow-up queries with deliberation and execution while the target agent commits actions.

**Interpretation limits.** Simulation splits have 240 and 150 cases. Estimated latency and raw wall-clock time appear in separate tables.

- **libero-pro / SpecRUA**: 87.9 Success (%); Primary · SpecRUA paired Agent split; primary-table-checked; paper date 2026-12-09. Checked Section 3 and Table 1. Matched case and seed comparison with ORA. Estimated latency is 644.2 seconds; raw wall-clock time is reported separately. [Original results](https://arxiv.org/html/2612.14929)
- **robotwin / SpecRUA**: 80.7 Success (%); Primary · SpecRUA paired Agent split; primary-table-checked; paper date 2026-12-09. Checked Section 3 and Table 1. Matched case and seed comparison with ORA. This robot-use agent split is separate from the official challenge board. Estimated latency is 941.6 seconds. [Original results](https://arxiv.org/html/2612.14929)

[Source 1](https://arxiv.org/html/2612.14929) · [Source 2](https://arxiv.org/abs/2612.14929) · [Source 3](https://lamda-effml.github.io/blogs/specrua/)

## DAGR-WAM

[DAGR-WAM: Delayed Action-Gradient Release for World Action Models](https://arxiv.org/abs/2612.14879) · 2026-12-09 · Official abstract and bibliographic record

Delays action-loss gradients into a visual backbone during joint training so its world representation can first adapt to the environment.

**Interpretation limits.** Comparisons using different reproduced ImageWAM backbone sizes represent separate configurations.


[Source 1](https://arxiv.org/abs/2612.14879)

## FAWN

[FAWN: Future-Aligned World-Model Navigation](https://arxiv.org/abs/2612.14854) · 2026-12-09 · Official abstract and bibliographic record

Decodes goal-conditioned latent predictions directly into navigation waypoints without rendering predicted RGB frames.

**Interpretation limits.** The inference protocol supplies a goal image. Success on Habitat depends on the selected distance threshold.


[Source 1](https://arxiv.org/abs/2612.14854)

## FairACT

[FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models](https://arxiv.org/abs/2612.14847) · 2026-12-09 · Official abstract and bibliographic record

Measures demographic associations in executed robot-policy actions using matched simulated questions and image-only reasoning comparisons.

**Interpretation limits.** The 200 questions form seven simulator-based categories. Action interpretation and text answer scoring use distinct pathways.


[Source 1](https://arxiv.org/abs/2612.14847)

## PAD-WAM

[PAD-WAM: Predict As Needed in World Action Model](https://arxiv.org/abs/2612.14844) · 2026-12-09 · Method and evaluation sections or original results tables

Learns to route action chunks through future visual prediction selectively, using a direct path for chunks where prediction adds little.

**Interpretation limits.** Original four-suite LIBERO and seven-perturbation LIBERO-Plus are reported separately. The deployed policy uses no embodied pretraining.

- **libero / PAD-WAM**: 98.2 Success (%); Primary · PAD four-suite policy; primary-table-checked; paper date 2026-12-09. Checked Table 2. Four nominal suites. The PAD entry uses selective prediction and no embodied pretraining. [Original results](https://arxiv.org/html/2612.14844)
- **libero-plus / PAD-WAM**: 73.7 Success (%); Primary · PAD seven perturbations; primary-table-checked; paper date 2026-12-09. Checked Table 1. Seven distribution shifts, using the PAD policy without embodied pretraining. [Original results](https://arxiv.org/html/2612.14844)

[Source 1](https://arxiv.org/html/2612.14844) · [Source 2](https://arxiv.org/abs/2612.14844)

## Embodied Priors for Coding Agents

[Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners](https://arxiv.org/abs/2612.14682) · 2026-12-09 · Official abstract and bibliographic record

Supplies embodied priors to a coding agent that updates continual robot training and diagnoses behavioral regressions.

**Interpretation limits.** The work studies learned-policy updates. Lower training loss alone does not establish retained physical skills.


[Source 1](https://arxiv.org/abs/2612.14682)

## RoboEscape

[RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs](https://arxiv.org/abs/2612.14646) · 2026-12-09 · Method and evaluation sections or original results tables

Measures failure in planning, execution and combined control with chained simulated escape-room puzzles.

**Interpretation limits.** Puzzle discovery and diagnostic tests use an Isaac Sim mobile manipulator. Individual policy checkpoints were tested on 11 puzzles.


[Source 1](https://arxiv.org/html/2612.14646) · [Source 2](https://arxiv.org/abs/2612.14646)

## PRUDENT-Nav

[PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation](https://arxiv.org/abs/2612.14496) · 2026-12-09 · Official abstract and bibliographic record

Verifies candidate goal evidence before committing to navigation and accumulates experience across successive goals.

**Interpretation limits.** Lifelong evaluation depends on persistent scene memory and the specific goal sequences.


[Source 1](https://arxiv.org/abs/2612.14496)

## EDIT

[Large Language Models Can Edit Robot Policies in Weight Space](https://arxiv.org/abs/2612.14417) · 2026-12-09 · Section 3, Tables 1 to 3 and the physical quadruped demonstration.

Edits deployed locomotion policy weights using a language model without gradient-based retraining.

**Interpretation limits.** Fault recovery rates come from simulated tests. Physical demonstrations extend to a quadruped and do not establish a fleet-wide success rate. The edits change policy weights.


[Source 1](https://arxiv.org/html/2612.14417) · [Source 2](https://arxiv.org/abs/2612.14417)

## RoboMemo

[RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies](https://arxiv.org/abs/2612.14388) · 2026-12-09 · Method and evaluation sections or original results tables

Anticipates semantic events from action chunks and records evidence-grounded memory that supplies a subgoal and image keyframe.

**Interpretation limits.** RoboMME, RMBench and RoboMemArena use distinct demonstrations, embodiments and metrics. Four physical tasks form a separate evaluation.


[Source 1](https://arxiv.org/html/2612.14388) · [Source 2](https://arxiv.org/abs/2612.14388) · [Source 3](https://microsoft.github.io/robomemo/)

## Dataset as Policy

[Dataset as Policy: Generalizing Dexterity through Agentic Composition](https://arxiv.org/abs/2612.14378) · 2026-12-09 · Official abstract and bibliographic record

Builds a reusable graph of contact-motion snippets from teleoperation and composes fitted snippets into dexterous control programs.

**Interpretation limits.** Physical evaluation covers a small task set with stereo and tactile inputs. Separate downstream policy training uses verified executions.


[Source 1](https://arxiv.org/abs/2612.14378)

## MobileRUA

[MobileRUA: An Agent Framework for Household Mobile Manipulation](https://arxiv.org/abs/2612.14377) · 2026-12-09 · Method and evaluation sections or original results tables

Combines reachability overlays, online spatial mapping and hierarchical action primitives for household navigation and bimanual manipulation.

**Interpretation limits.** The 100-task household simulation and 37-task robot-agent protocol use different aggregate metrics.


[Source 1](https://arxiv.org/html/2612.14377) · [Source 2](https://arxiv.org/abs/2612.14377) · [Source 3](https://kaname-madoka18.github.io/mobilerua-page/)

## TACT

[TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands](https://arxiv.org/abs/2612.14276) · 2026-12-09 · Official abstract and bibliographic record

Adjusts a force-aligned component of flow-matching noise from tactile measurements to regulate grip inside an action chunk.

**Interpretation limits.** Unknown loads were tested on a physical hand in two tasks. The simulation protocol also varies friction and fragility.


[Source 1](https://arxiv.org/abs/2612.14276)

## Instruction Write-Back

[Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back](https://arxiv.org/abs/2612.14234) · 2026-12-09 · Official abstract and bibliographic record

Rewrites the live instruction of a frozen robot policy to counter closed-loop drift back toward a learned object preference.

**Interpretation limits.** The intervention changes text conditioning. The reported test addresses a targeted object-selection failure.


[Source 1](https://arxiv.org/abs/2612.14234)

## Gaia-VLA

[Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model](https://arxiv.org/abs/2612.14139) · 2026-12-09 · Method and evaluation sections or original results tables

Transforms external-view spatial embeddings into the end-effector frame and fuses them with task semantics and local observations.

**Interpretation limits.** The 59.3% result is a mean across three simulators for joint pose and camera shifts. The LIBERO-Spatial component is 83.0% in that setting.

- **libero / Gaia-VLA**: 83 Success (%); Primary · Spatial suite joint pose shift; primary-table-checked; paper date 2026-12-09. Checked Section 5 and Table 1. LIBERO-Spatial only with joint unseen object and camera poses. The three-simulator mean is 59.3%. [Original results](https://arxiv.org/html/2612.14139)

[Source 1](https://arxiv.org/html/2612.14139) · [Source 2](https://arxiv.org/abs/2612.14139) · [Source 3](https://xxinliu.github.io/Gaia-VLA-project/)

## SoLO

[SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking](https://arxiv.org/abs/2612.14127) · 2026-12-09 · Official abstract and bibliographic record

Controls humanoid path tracking through a single relative lookahead position over a frozen motor skill prior.

**Interpretation limits.** Tracking completion and cross-track error depend on speed and course. Human player trajectories serve as reference paths.


[Source 1](https://arxiv.org/abs/2612.14127)

## GPS-VLA

[GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models](https://arxiv.org/abs/2612.14078) · 2026-12-08 · Method and evaluation sections or original results tables

Uses compressed visual history for execution and structured symbolic memory for task state, with a goal-cell loss during training.

**Interpretation limits.** Benchmark-only demonstrations and additional generated data have separate reported results. LIBERO-Mem is a distinct protocol.


[Source 1](https://arxiv.org/html/2612.14078) · [Source 2](https://arxiv.org/abs/2612.14078) · [Source 3](https://kumarmanas.github.io/GPS-VLA/)

## EgoExoWM

[EgoExoWM: Agent-Environment Factorization for World Models](https://arxiv.org/abs/2612.13857) · 2026-12-08 · Official abstract and bibliographic record

Conditions a learned interaction predictor on analytically computed robot dynamics to factor the agent from its environment.

**Interpretation limits.** Reported results cover Cube and Scene tasks and changes to controller gain or frequency.


[Source 1](https://arxiv.org/abs/2612.13857)

## Agentic Progress Estimation

[Agentic Progress Estimation for Robotic Tasks](https://arxiv.org/abs/2612.13848) · 2026-12-08 · Official abstract and bibliographic record

Fuses gripper, object and contact evidence into a structured estimate of failure timing, cause and recovery point.

**Interpretation limits.** Training-free recovery and later rollout reweighting are different interventions. Simulation and physical results use different protocols.


[Source 1](https://arxiv.org/abs/2612.13848)

## C-WARP

[C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots](https://arxiv.org/abs/2612.13812) · 2026-12-08 · Official abstract and bibliographic record

Selects exploratory views using learned pose confidence and a goal-image depth model for long-range visual servoing.

**Interpretation limits.** The evaluation uses 1,200 start-goal pairs in two reconstructed scenes and a separate onboard car-scale demonstration.


[Source 1](https://arxiv.org/abs/2612.13812)

## HoloMotion-2

[HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643) · 2026-11-30 · Method and evaluation sections or original results tables

Distills dense demonstrations into sparse-command whole-body control and optimizes a flow policy through a differentiable dynamics model.

**Interpretation limits.** The technical report describes version 2.1. The separate version 2.0 checkpoint does not establish availability of version 2.1.


[Source 1](https://arxiv.org/html/2611.41643v1) · [Source 2](https://arxiv.org/abs/2611.41643) · [Source 3](https://github.com/HorizonRobotics/HoloMotion)

## HoloMotion-1.5

[HoloMotion-1.5: Training a 0.4B MoE Transformer for Humanoid Motion Tracking on 10,000+ Hours of Data within 100 GPU-Hours](https://arxiv.org/abs/2611.39976) · 2026-11-29 · Method and evaluation sections or original results tables

Separates shared tracking, parallel residual specialists and reference-conditioned global routing while streaming compact motion targets.

**Interpretation limits.** The 83 active GPU-hours start from prepared references. HumanTracker and MotionChallenge use different success and trajectory-error metrics.


[Source 1](https://arxiv.org/html/2611.39976v2) · [Source 2](https://arxiv.org/abs/2611.39976) · [Source 3](https://github.com/HorizonRobotics/HoloMotion)

## HoloBrain-0.5

[HoloBrain-0.5 Technical Report](https://arxiv.org/abs/2611.34449) · 2026-11-25 · Method and evaluation sections or original results tables

Uses calibrated cameras and standardized robot kinematic graphs to train continuous and discrete policies in a shared action space.

**Interpretation limits.** Continuous and discrete checkpoints have different training and adaptation behavior. Calibrated geometry and the robot description are model inputs.


[Source 1](https://horizonrobotics.github.io/holobrain-0.5-homepage/assets/paper.pdf) · [Source 2](https://arxiv.org/abs/2611.34449) · [Source 3](https://horizonrobotics.github.io/holobrain-0.5-homepage/)

## VLA-HIL

[VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms](https://arxiv.org/abs/2612.13613) · 2026-12-08 · Method and evaluation sections

Measures how embedded compute limits and in-loop action timing affect manipulation policies in hardware-in-the-loop tests.

**Interpretation limits.** The source uses simulated manipulation with real edge compute. Jetson frequency settings and the high-performance baseline are separate conditions.


[Source 1](https://arxiv.org/html/2612.13613) · [Source 2](https://anonymous.4open.science/r/VLA_HIL-4886/)

## VAGA

[VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611) · 2026-12-08 · Method and evaluation sections

Identifies changes in robot motion to locate subtask boundaries and grounds subtask labels in video evidence.

**Interpretation limits.** The benchmark evaluates temporal boundaries and annotation quality separately from downstream robot learning.


[Source 1](https://arxiv.org/html/2612.13611) · [Source 2](https://hu-zijing.github.io/VAGA/)

## FlashRUA

[FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues, Quick Preemption, and Queue-Level RL](https://arxiv.org/abs/2612.13580) · 2026-12-08 · Protocol matrix in Table 2, system comparisons in Table 3 and single-action stopping in Table 8

Queues reusable robot actions and lets a visual monitor interrupt execution. The revised method also trains compact planners with queue-level reinforcement learning.

**Interpretation limits.** The ten-task LIBERO-Spatial stopping test uses one action at a time. The five-task latency study mixes LIBERO-10 and robosuite. The LIBERO-PRO comparison changes the reset and time budget between one and three attempts.

- **libero / FlashRUA · Local**: 60 Success (%); Primary · Binary stopping without queues; primary-table-checked; paper date 2026-12-08. Checked Table 8. One action per decision using gpt-6.2-astra and RoboBrain2.0-7B for binary stopping. One outcome per task. Excludes the queue-based latency study. Reviewed revision 2026-12-10. [Original results](https://arxiv.org/html/2612.13580)
- **libero / FlashRUA · Cloud**: 50 Success (%); Primary · Binary stopping without queues; primary-table-checked; paper date 2026-12-08. Checked Table 8. One action per decision using gpt-6.2-astra and gpt-6.2-sol for binary stopping. One outcome per task. Excludes the queue-based latency study. Reviewed revision 2026-12-10. [Original results](https://arxiv.org/html/2612.13580)
- **libero-pro / FlashRUA · Kimi-K3.1 single attempt**: 65 Success (%); Primary · Agent · single attempt; primary-table-checked; paper date 2026-12-08. Checked Table 3. Zero-shot harness with SAM3, no scene reset and a 220 to 520 step budget. The three-attempt row allows resets and a different budget. [Original results](https://arxiv.org/html/2612.13580)

[Source 1](https://arxiv.org/html/2612.13580) · [Source 2](https://arxiv.org/abs/2612.13580)

## TouchCompass

[Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation](https://arxiv.org/abs/2612.13532) · 2026-12-08 · Method and evaluation sections

Uses tactile and visual forecasts to select contact-aware actions in a hierarchical world-action model.

**Interpretation limits.** The paper separates common real-robot comparisons from further pretraining on 32,081 trajectories, and uses task scores rather than episode success as its main aggregate.


[Source 1](https://arxiv.org/html/2612.13532) · [Source 2](https://bl9cksheep.github.io/touch-in-the-loop/)

## CoEvoDAgger

[CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation](https://arxiv.org/abs/2612.13474) · 2026-12-08 · Method and evaluation sections

Evolves an agent teacher from failure feedback and trains a separate manipulation student on corrective actions.

**Interpretation limits.** Student weight updates, iterative teacher revisions, and physical transfer from digital twins are reported separately.


[Source 1](https://arxiv.org/html/2612.13474)

## LeapBot-CE

[LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models](https://arxiv.org/abs/2612.13438) · 2026-12-08 · LIBERO and RoboTwin test increasing observation delays with local frame updates.

Compresses remote visual planning into tokens that a local policy can adapt using current observations.

**Interpretation limits.** Stale remote tokens and current local frames produce a delay curve. Compare only matched control intervals.

- **libero / LeapBot-CE**: 91 Success (%); Primary · Observation delay · 0 frames; primary-table-checked; paper date 2026-12-08. Checked Table 1. Observation delay · 0 frames. Local frames update while remote tokens age. [Original results](https://arxiv.org/html/2612.13438v2)
- **robotwin / LeapBot-CE**: 87.7 Success (%); Primary · Observation delay · 0 frames; primary-table-checked; paper date 2026-12-08. Checked Table 2. Observation delay · 0 frames. Matched eight-step setting, 2,500 episodes per cell. [Original results](https://arxiv.org/html/2612.13438v2)
- **libero / LeapBot-CE**: 83.7 Success (%); Primary · Observation delay · 10 frames; primary-table-checked; paper date 2026-12-08. Checked Table 1. Observation delay · 10 frames. Local frames update while remote tokens age. [Original results](https://arxiv.org/html/2612.13438v2)
- **robotwin / LeapBot-CE**: 86.1 Success (%); Primary · Observation delay · 10 frames; primary-table-checked; paper date 2026-12-08. Checked Table 2. Observation delay · 10 frames. Matched eight-step setting, 2,500 episodes per cell. [Original results](https://arxiv.org/html/2612.13438v2)
- **libero / LeapBot-CE**: 79.7 Success (%); Primary · Observation delay · 20 frames; primary-table-checked; paper date 2026-12-08. Checked Table 1. Observation delay · 20 frames. Local frames update while remote tokens age. [Original results](https://arxiv.org/html/2612.13438v2)
- **robotwin / LeapBot-CE**: 85.3 Success (%); Primary · Observation delay · 20 frames; primary-table-checked; paper date 2026-12-08. Checked Table 2. Observation delay · 20 frames. Matched eight-step setting, 2,500 episodes per cell. [Original results](https://arxiv.org/html/2612.13438v2)
- **libero / LeapBot-CE**: 70.7 Success (%); Primary · Observation delay · 40 frames; primary-table-checked; paper date 2026-12-08. Checked Table 1. Observation delay · 40 frames. Local frames update while remote tokens age. [Original results](https://arxiv.org/html/2612.13438v2)
- **robotwin / LeapBot-CE**: 82.3 Success (%); Primary · Observation delay · 40 frames; primary-table-checked; paper date 2026-12-08. Checked Table 2. Observation delay · 40 frames. Matched eight-step setting, 2,500 episodes per cell. [Original results](https://arxiv.org/html/2612.13438v2)
- **robotwin / LeapBot-CE**: 79.8 Success (%); Primary · Observation delay · 60 frames; primary-table-checked; paper date 2026-12-08. Checked Table 2. Observation delay · 60 frames. Matched eight-step setting, 2,500 episodes per cell. [Original results](https://arxiv.org/html/2612.13438v2)
- **robotwin / LeapBot-CE**: 75.1 Success (%); Primary · Observation delay · 80 frames; primary-table-checked; paper date 2026-12-08. Checked Table 2. Observation delay · 80 frames. Matched eight-step setting, 2,500 episodes per cell. [Original results](https://arxiv.org/html/2612.13438v2)

[Source 1](https://arxiv.org/html/2612.13438v2) · [Source 2](https://arxiv.org/abs/2612.13438)

## PhysGuide

[PhysGuide: Steering Robotic Actions through Active Physical Perception](https://arxiv.org/abs/2612.13239) · 2026-12-08 · Method and evaluation sections

Combines active visual and tactile measurements with a reasoning agent that chooses manipulation actions from estimated physical properties.

**Interpretation limits.** Eight simulated property-sensitive tasks and four physical tasks use distinct protocols. Estimation accuracy is separate from control success.


[Source 1](https://arxiv.org/html/2612.13239)

## Robota-RSI

[Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents](https://arxiv.org/abs/2612.13193) · 2026-12-08 · Method and evaluation sections

Consolidates agent-authored tools into reusable skills and adapts harness strategies through execution feedback while holding model weights fixed.

**Interpretation limits.** The paper distinguishes 34 RoboDojo development configurations, held-out LIBERO initial states, task-specific RoboWild updates, and physical dual-arm transfer.


[Source 1](https://arxiv.org/html/2612.13193) · [Source 2](https://robota-ai.github.io/robota-rsi/)

## GraphGit

[GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling](https://arxiv.org/abs/2612.13192) · 2026-12-08 · Method and evaluation sections

Records object and relation changes as versioned scene graphs and verifies world-model subgoals against later observations.

**Interpretation limits.** The study tests memory-dependent tasks in simulation and on a Piper X arm against a memoryless policy. The readout and policy interface shape what can be verified.


[Source 1](https://arxiv.org/html/2612.13192)

## AeroWAM

[AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.12981) · 2026-12-08 · Method and evaluation sections

Uses progress-conditioned future representations to support long-horizon instruction following by aerial robots.

**Interpretation limits.** Onboard flight demonstrations, simulated success, and Jetson inference throughput measure distinct capabilities.


[Source 1](https://arxiv.org/html/2612.12981)

## Motion Atlas

[Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search](https://arxiv.org/abs/2612.12968) · 2026-12-08 · Original full-text review and latest arXiv abstract and submission history

Predicts one-second control outcomes and scores transition risks so a humanoid can search for reliable paths to target motions at inference.

**Interpretation limits.** The paper compares task returns and recovery under specified simulated rewards. The Unitree G1 demonstration is qualitative.


[Source 1](https://arxiv.org/html/2612.12968) · [Source 2](https://arxiv.org/abs/2612.12968)

## StED

[Structured Experience Distillation for VLA Self-Improvement](https://arxiv.org/abs/2612.12927) · 2026-12-08 · Method and evaluation sections

Distills diverse successful trajectories and their relative action values into a robot policy that improves over successive interaction rounds.

**Interpretation limits.** Comparisons preserve the interaction budget and training round. The physical study uses six AgileX PiPER-X manipulation tasks.


[Source 1](https://arxiv.org/html/2612.12927) · [Source 2](https://github.com/NJU-RL/StED)

## PreFlight

[PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2612.12919) · 2026-12-08 · Method and evaluation sections

Steers frozen action policies with spatial references supplied by an agent reviewer before selecting an action sample.

**Interpretation limits.** The ten-pair comparison, paired native rollouts, and hindsight best-of-six analysis use different protocols.


[Source 1](https://arxiv.org/html/2612.12919)

## Embodied Veto

[Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews](https://arxiv.org/abs/2612.12911) · 2026-12-08 · Method and evaluation sections

Previews action trajectories from a frozen policy to reject obstructed subtasks and select feasible alternatives.

**Interpretation limits.** The results are simulated and compare controlled geometry with perception-based bounding boxes.


[Source 1](https://arxiv.org/html/2612.12911)

## Forget-Me-Not

[Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning](https://arxiv.org/abs/2612.12774) · 2026-12-08 · Method and evaluation sections

Maintains long-horizon visual memory for reinforcement-trained humanoid control under occlusion.

**Interpretation limits.** The Unitree G1 tests cover specified walking, carrying, and obstacle avoidance scenarios.


[Source 1](https://arxiv.org/html/2612.12774)

## ViTacDex

[ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation](https://arxiv.org/abs/2612.12760) · 2026-12-08 · Method and evaluation sections

Fuses visual and tactile observations to control in-hand reorientation of diverse objects.

**Interpretation limits.** The evidence comes from the evaluated dexterous hand and the reported sensing conditions.


[Source 1](https://arxiv.org/html/2612.12760) · [Source 2](https://he-relier.github.io/ViTacDex/)

## RAEM

[RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.12668) · 2026-12-08 · Method and evaluation sections

Uses hindsight training signals to retain and retrieve task-specific visual episodes for a high-level manipulation policy.

**Interpretation limits.** Task and conditional success on RoboMemArena measure different outcomes. RoboMME conditions are reported separately.


[Source 1](https://arxiv.org/html/2612.12668)

## DuoWAM

[DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation](https://arxiv.org/abs/2612.12636) · 2026-12-08 · Method and evaluation sections

Learns dense latent changes within demonstrations and aligns representations of related behaviors across demonstrations.

**Interpretation limits.** Future information supervises representation learning. The Plus result combines seven perturbation categories; the RoboCasa result uses 24 tasks.

- **libero / DuoWAM · LIBERO-Plus**: 85.2 Success (%); Primary · DuoWAM · LIBERO-Plus; primary-table-checked; paper date 2026-12-08. Original Table I. Seven perturbation categories, 2,000 LIBERO demonstrations, and 10,030 evaluation episodes in the matched training comparison. [Original results](https://arxiv.org/html/2612.12636)

[Source 1](https://arxiv.org/html/2612.12636)

## Kinex

[Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448) · 2026-12-08 · Method and evaluation sections

Provides a shared robot runtime and distills coding-agent experience into standalone control programs or reusable runtime skills.

**Interpretation limits.** Raw primitive, Code-as-Policy, and Code-as-Skill results are separate. Simulated and physical latency and cost comparisons use their own baselines.


[Source 1](https://arxiv.org/html/2612.12448)

## ContactWM

[Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction](https://arxiv.org/abs/2612.12429) · 2026-12-08 · Method and evaluation sections

Represents contact as a shared predictive interface for humanoid tracking and interaction with movable objects.

**Interpretation limits.** The contact ablation and full training comparison use different task sets. Geometry inputs are varied explicitly.


[Source 1](https://arxiv.org/html/2612.12429)

## EXPLORE

[Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models](https://arxiv.org/abs/2612.12304) · 2026-12-08 · Method and evaluation sections

Searches beyond common pretrained actions and uses dense physical feedback to improve policies during test-time interaction.

**Interpretation limits.** Autoregressive and diffusion backbones use separate adaptation experiments and interaction budgets.


[Source 1](https://arxiv.org/html/2612.12304) · [Source 2](https://swilder7.github.io/explore-vla/)

## AgentMimic

[AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing](https://arxiv.org/abs/2612.12289) · 2026-12-08 · Method and evaluation sections

Directly edits a pretrained humanoid tracking policy's weights to transfer the controller to a different morphology.

**Interpretation limits.** The weight edits are distinct from gradient retraining. Physical transfer is demonstrated on the Unitree H2.


[Source 1](https://arxiv.org/html/2612.12289) · [Source 2](https://agentmimic.github.io/)

## ContactForge

[ContactForge: Amortizing Dexterous Skill Learning via a Shared Contact-Centric World Model](https://arxiv.org/abs/2612.11705) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Learns shared contact dynamics for dexterous manipulation and adapts those dynamics to new human demonstrations.

**Interpretation limits.** Performance depends on the contact and skill distributions used to train the shared model.


[Source 1](https://arxiv.org/html/2612.11705) · [Source 2](https://contactforge.github.io/)

## UniWAVE

[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656) · 2026-12-07 · RoboDojo and two distinct RoboTwin training conditions in Tables 1 and 2.

Represents embodied inputs and outputs as video and shares one model across policy prediction, dynamics and inverse dynamics.

**Interpretation limits.** Table 1 reports 27.29 progress and 21.11% success. The board reports 30.13 and 24.71%. The checkpoint match is unconfirmed.

- **robodojo / UniWAVE**: 30.13 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 24.71%. Family reference only; not the exact checkpoint described in this paper. Table 1 reports 27.29 progress and 21.11% success. The board values differ and no exact checkpoint link was verified. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / UniWAVE**: 27.29 Task progress score; Primary · Policy · paper; primary-table-checked; paper date 2026-12-07. Full success rate: 21.11%. Checked Table 1. Includes Open. The public board row differs. Checkpoint equivalence remains unverified. [Original results](https://arxiv.org/html/2612.11656)
- **robotwin / UniWAVE**: 63.46 Success (%); Primary · Clean training only; primary-table-checked; paper date 2026-12-07. Checked Table 2(a). No embodied pretraining. Training uses Clean demonstrations only. [Original results](https://arxiv.org/html/2612.11656)
- **robotwin / UniWAVE**: 94.28 Success (%); Primary · Full training; primary-table-checked; paper date 2026-12-07. Checked Table 2(b). No embodied pretraining. Full training includes randomized demonstrations. [Original results](https://arxiv.org/html/2612.11656)

[Source 1](https://arxiv.org/html/2612.11656) · [Source 2](https://arxiv.org/abs/2612.11656) · [Source 3](https://joshmiao.github.io/UniWAVE/)

## SpaVLA

[SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation](https://arxiv.org/abs/2612.11628) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Connects explicit three-dimensional spatial predictions to robot action generation and uses the policy as a low-level executor.

**Interpretation limits.** Real-world tests cover specified object, placement and illumination shifts.


[Source 1](https://arxiv.org/html/2612.11628) · [Source 2](https://blinleaf.github.io/spavla/)

## Humanoid World

[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Reconstructs physical spaces for a benchmark of humanoid loco-manipulation and dexterous whole-body tasks.

**Interpretation limits.** Foundational real-world tasks and long tasks requiring real demonstrations use different adaptation protocols.


[Source 1](https://arxiv.org/html/2612.11498) · [Source 2](https://humanoidworld.github.io/)

## AnyWM

[AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion](https://arxiv.org/abs/2612.11135) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Conditions an action-aware world model on candidate motor trajectories to forecast hidden motion and improve policy selection.

**Interpretation limits.** Transfer to an unseen policy is demonstrated for a specified model and benchmark.


[Source 1](https://arxiv.org/html/2612.11135)

## RUAcc-3D

[RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](https://arxiv.org/abs/2612.11103) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Co-designs local hardware inference and three-dimensional perception tools to reduce delays for robot-use agents.

**Interpretation limits.** Reported time per successful task depends on the hardware, model backend and enabled tool layer.


[Source 1](https://arxiv.org/html/2612.11103)

## RoboWorld100

[RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play](https://arxiv.org/abs/2612.11069) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Collects diverse robot play and evaluates whether world models preserve the effect of commanded actions and support downstream control.

**Interpretation limits.** Video quality, consistency with supplied actions and transfer of learned policies are evaluated separately.


[Source 1](https://arxiv.org/html/2612.11069) · [Source 2](https://boardersmoved.github.io/roboworld100-page/)

## R²SI

[R²SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents](https://arxiv.org/abs/2612.11024) · 2026-12-07 · Table 2 reports progress and success over four RoboDojo categories.

Uses a separate reviewer agent to revise shared robot instructions and tools from completed episodes while keeping model weights fixed.

**Interpretation limits.** A reviewer edits tools and shared instructions between episodes with fixed model weights. Open is excluded.

- **robodojo / R²SI**: 70.85 Task progress score; Primary · Agent and policy · GPT-6 Astra; primary-table-checked; paper date 2026-12-07. Full success rate: 63.13%. Checked Table 2. Equal weights across Generalization, Precision, Long-Horizon and Memory. Open excluded. The reviewer revises shared tools and instructions. [Original results](https://arxiv.org/html/2612.11024v2)

[Source 1](https://arxiv.org/html/2612.11024v2) · [Source 2](https://arxiv.org/abs/2612.11024)

## ReEmbody

[ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer](https://arxiv.org/abs/2612.11007) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Transfers demonstration trajectories across new robot embodiments to support zero-shot collection and downstream policy learning.

**Interpretation limits.** Controller success and learned-policy success use distinct measures across specified task-body pairs.


[Source 1](https://arxiv.org/html/2612.11007) · [Source 2](https://dagroup-pku.github.io/ReEmbody.github.io/)

## OneExo

[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Generates exocentric views from one demonstration to train whole-body humanoid manipulation and locomotion.

**Interpretation limits.** Physical transfer is tested on the reported Unitree G1 setting.


[Source 1](https://arxiv.org/html/2612.10940) · [Source 2](https://zhuikicn.github.io/OneExo-project-page/)

## WE-Dream

[WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention](https://arxiv.org/abs/2612.10741) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Pretrains on latent actions and routes attention between video and control streams to support responsive whole-body execution.

**Interpretation limits.** Action streaming and joint video-and-action evaluation have distinct inference costs.


[Source 1](https://arxiv.org/html/2612.10741) · [Source 2](https://yuewangwe.github.io/WE-Dream/)

## EMBODY

[EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.10702) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Retargets egocentric human demonstrations into humanoid motion by separating the reconstruction and whole-body tracking stages.

**Interpretation limits.** The paper distinguishes simulation clips from the physical cart task.


[Source 1](https://arxiv.org/html/2612.10702)

## DexRUA-Zero

[DexRUA-Zero: Spanning Dexterous Manipulation via Agent-Explored Skill Bases for Zero-Shot Generalization](https://arxiv.org/abs/2612.10606) · 2026-12-07 · Revised method and Table I

Compiles contact-guided skills on synthesized assets and reuses a frozen program library across dexterous tasks and hands.

**Interpretation limits.** Table I uses distinct task sets, hands and trial counts for each benchmark. The revision replaces the AgentDexSpan title under the same identifier.


[Source 1](https://arxiv.org/html/2612.10606) · [Source 2](https://arxiv.org/abs/2612.10606)

## RoboDeliberator

[RoboDeliberator: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks](https://arxiv.org/abs/2612.10561) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Separates information gathering, memory, physical reasoning and execution verification in interactive humanoid tasks.

**Interpretation limits.** The 240 tasks use a shared mid-level interface in BEHAVIOR-based simulation, with human references and 24 agent configurations.


[Source 1](https://arxiv.org/html/2612.10561) · [Source 2](https://shawnlee0910.github.io/embodiedscope/)

## LinearEWM

[LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](https://arxiv.org/abs/2612.10559) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Uses a linear-time action-conditioned world model to simulate robot interactions and generate rollouts for policy improvement.

**Interpretation limits.** Table 1 measures downstream control on two clean RoboTwin tasks. Each synthetic method supplies 25 trajectories per task. The mean cannot establish a full-suite ranking.

- **robotwin / LinearEWM**: 98 Success (%); Primary · Synthetic data · two clean tasks; primary-table-checked; paper date 2026-12-07. Checked Table 1. Downstream policy trained with 25 synthetic trajectories per task. The authors test 100 clean trials each for Adjust bottle and Click bell. No randomized score or full-suite ranking. [Original results](https://arxiv.org/html/2612.10559)

[Source 1](https://arxiv.org/html/2612.10559)

## ToaSt

[ToaSt: Touch as a State for Agentic Robot Manipulation](https://arxiv.org/abs/2612.10533) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Converts tactile observations into explicit execution state so robot agents can respond during a running action sequence.

**Interpretation limits.** The paper compares tactile interfaces on specified contact-rich tasks.


[Source 1](https://arxiv.org/html/2612.10533)

## e²RUA

[e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents](https://arxiv.org/abs/2612.10501) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Pairs capability probes with robot rollouts from the same reset and iteratively edits a shared harness using the resulting diagnoses.

**Interpretation limits.** The executor models and evaluation protocol stay fixed while the harness changes, and transfer is measured on tasks outside the refinement set.


[Source 1](https://arxiv.org/html/2612.10501) · [Source 2](https://bbbbhua1.github.io/e2RUA-page/)

## CARIO

[CARIO: Coding Agents for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2612.10357) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Connects a general coding agent to navigation and manipulation tools for long-horizon mobile robot tasks.

**Interpretation limits.** The three physical collection-and-delivery runs and the simulated restaurant constitute separate evidence.


[Source 1](https://arxiv.org/html/2612.10357) · [Source 2](https://www.dstarai.com/cario/)

## Code as DAgger

[Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding](https://arxiv.org/abs/2612.10332) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Uses a coding agent to generate corrective behavior from failed rollouts and trains a policy to reproduce the recovery.

**Interpretation limits.** The reported clean and randomized comparison covers six selected tasks.


[Source 1](https://arxiv.org/html/2612.10332) · [Source 2](https://shunkaizhou.github.io/code-as-dagger/)

## WorldBind

[WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies](https://arxiv.org/abs/2612.10297) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Conditions action learning on the relationship between task intent and the visible consequences of robot actions.

**Interpretation limits.** The physical drawing study measures the resulting traces on a UR5e and is separate from simulation averages.


[Source 1](https://arxiv.org/html/2612.10297)

## NeuRobot

[NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop](https://arxiv.org/abs/2612.10197) · 2026-12-07 · Primary text reviewed for method and evaluation boundary.

Runs an autonomous practice cycle to discover tasks, collect behavior and update manipulation policies.

**Interpretation limits.** The deployment study evaluates a defined eight-task physical setup and specified out-of-distribution scenes.


[Source 1](https://arxiv.org/html/2612.10197) · [Source 2](https://metarobo.github.io/NeuRobot/)

## RoboCommons

[RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies](https://arxiv.org/abs/2612.12064) · 2026-12-07 · Method and evaluation sections

Turns natural-language evaluation requests into executable manipulation tests and calibrates policies across growing task sets.

**Interpretation limits.** Task provenance and difficulty matter when different policies have only partly overlapping evaluation coverage.


[Source 1](https://arxiv.org/html/2612.12064) · [Source 2](https://robo-commons.github.io/)

## HumanoidDojo

[HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks](https://arxiv.org/abs/2612.11989) · 2026-12-07 · Method and evaluation sections

Benchmarks whole-body coordination, dexterity, tactile feedback, and long-horizon task progress across simulated and physical environments.

**Interpretation limits.** Main, Dex, Tac, and Real use separate task sets, controls, and sensing.


[Source 1](https://arxiv.org/html/2612.11989) · [Source 2](https://humanoiddojo.github.io/)

## RoboKata

[Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models](https://arxiv.org/abs/2612.11911) · 2026-12-07 · Method and evaluation sections

Uses demonstrations to constrain the object, order, and waypoint sequence predicted by an in-context world-action model.

**Interpretation limits.** Strict imitation success requires waypoint agreement and is separate from terminal success.


[Source 1](https://arxiv.org/html/2612.11911) · [Source 2](https://gulucaptain.github.io/RoboKata/)

## RoboShadow

[RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench](https://arxiv.org/abs/2612.09980) · 2026-12-06 · Primary text reviewed for method and evaluation boundary.

Pairs a reconstructed real workbench with bimanual manipulation tasks and evaluates policies in the matched simulation.

**Interpretation limits.** Agent latency and task-level conditions influence performance. The simulated workbench represents a bounded physical setup.


[Source 1](https://arxiv.org/html/2612.09980) · [Source 2](https://cscg.fit/roboshadow/)

## DexWAM

[DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data](https://arxiv.org/abs/2612.09718) · 2026-12-06 · Primary text reviewed for method and evaluation boundary.

Pretrains a dexterous world-action model on egocentric human video and adapts it to robot demonstrations.

**Interpretation limits.** Reported transfer is bounded by the tested hands, novel scenes and observation configuration.


[Source 1](https://arxiv.org/html/2612.09718) · [Source 2](https://zhaorw02.github.io/DexWAM/)

## SParseToBody

[SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control](https://arxiv.org/abs/2612.09664) · 2026-12-06 · Primary text reviewed for method and evaluation boundary.

Converts sparse task plans into whole-body humanoid trajectories through a separate physically executable control layer.

**Interpretation limits.** Multi-robot tests use the reported morphology and validation conditions.


[Source 1](https://arxiv.org/html/2612.09664) · [Source 2](https://chongyang-99.github.io/SparseToBody/)

## TouchWAM

[TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models](https://arxiv.org/abs/2612.09653) · 2026-12-06 · Primary text reviewed for method and evaluation boundary.

Aligns tactile features, hand joints and arm motion across data sources to train a shared dexterous world-action model.

**Interpretation limits.** The evaluation separately measures scaling, transfer across tactile sensors and hands, and closed-loop physical manipulation.


[Source 1](https://arxiv.org/html/2612.09653)

## EVA

[EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation](https://arxiv.org/abs/2612.09399) · 2026-12-06 · Primary text reviewed for method and evaluation boundary.

Grounds sparse high-level decisions in scene geometry and invokes the planner only at selected execution points.

**Interpretation limits.** Reported planner-call counts, simulation tasks and five physical tasks should be compared within their native budgets.


[Source 1](https://arxiv.org/html/2612.09399)

## Robo3DSG

[Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models](https://arxiv.org/abs/2612.09378) · 2026-12-06 · Primary text reviewed for method and evaluation boundary.

Tests robot policies on metric spatial understanding and changing three-dimensional object relations.

**Interpretation limits.** Metrics describe performance in the designed spatial tasks rather than general-purpose physical accuracy.


[Source 1](https://arxiv.org/html/2612.09378) · [Source 2](https://robo3dsg.github.io/)

## StateWAM

[StateWAM: Persistent World State for World Action Models](https://arxiv.org/abs/2612.11841) · 2026-12-06 · Method and evaluation sections

Retains spatial and temporal state across action decisions while training a decoder to supervise future world-state representations.

**Interpretation limits.** State-to-world decoding is used as training supervision. Standard simulated success, all-view blackouts, and physical long-horizon tasks have distinct protocols.

- **robotwin / StateWAM · Clean**: 93.6 Success (%); Primary · StateWAM · Clean; primary-table-checked; paper date 2026-12-06. Original Table 1. Fifty tasks in the author-reported Clean simulation condition. [Original results](https://arxiv.org/html/2612.11841)
- **robotwin / StateWAM · Random**: 93.1 Success (%); Primary · StateWAM · Random; primary-table-checked; paper date 2026-12-06. Original Table 1. Fifty tasks in the author-reported Random simulation condition. [Original results](https://arxiv.org/html/2612.11841)

[Source 1](https://arxiv.org/html/2612.11841)

## RoboMOPD

[RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models](https://arxiv.org/abs/2612.09185) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Uses on-policy interactions and multiple teachers to distill action distributions into a flow-based robot policy.

**Interpretation limits.** The interval-averaged gains depend on the teacher and student configurations and interaction budgets.


[Source 1](https://arxiv.org/html/2612.09185) · [Source 2](https://zh-xinyu.github.io/robomopd-page)

## SEER

[SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models](https://arxiv.org/abs/2612.09158) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Estimates execution state and replans only when events indicate that a frozen robot policy needs guidance.

**Interpretation limits.** Planner call efficiency and task success are measured across specific combinations of frozen models.


[Source 1](https://arxiv.org/html/2612.09158)

## THING

[THING: Driving Frozen Vision-Based Robot Policies by Active Touch](https://arxiv.org/abs/2612.09138) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Uses active tactile exploration to choose or guide an existing visual robot policy without updating its weights.

**Interpretation limits.** The main result concerns named-object search in the reported scenes and contact conditions.


[Source 1](https://arxiv.org/html/2612.09138)

## EvoTac-VLA

[EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation](https://arxiv.org/abs/2612.09116) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Forecasts interaction and encodes contact dynamics to guide visuotactile robot action prediction.

**Interpretation limits.** Dataset results and the five real-robot tasks measure different conditions.


[Source 1](https://arxiv.org/html/2612.09116) · [Source 2](https://diopwang.github.io/EvoTac-VLA/)

## PhysBridge

[PhysBridge: Learning Humanoid Skill Transitions to Target Motion States](https://arxiv.org/abs/2612.09024) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Learns whole-body transitions to targeted motion states between humanoid skills.

**Interpretation limits.** Reported evidence covers specified transitions and selected physical G1 demonstrations.


[Source 1](https://arxiv.org/html/2612.09024) · [Source 2](https://us03316-1.github.io/physbridge/)

## KIWI

[KIWI: An Adaptive Robot Policy with Key-Interval World Imagination](https://arxiv.org/abs/2612.08995) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Uses key intervals to decide when future conditioning is useful, reducing unnecessary world-model calls.

**Interpretation limits.** The key-interval and always-on modes use the same checkpoint in the reported latency comparison.


[Source 1](https://arxiv.org/html/2612.08995) · [Source 2](https://baizey.rvosuke.com/kiwi/)

## LoopVLN

[LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation](https://arxiv.org/abs/2612.08956) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Coordinates deliberative route reasoning with a faster navigation policy through separate execution loops.

**Interpretation limits.** Simulation success and thirty physical trials are distinct. Physical results cover three tested scenes.


[Source 1](https://arxiv.org/html/2612.08956) · [Source 2](https://yangning-k.github.io/LoopVLN/)

## DemoShift-Bench

[DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?](https://arxiv.org/abs/2612.08887) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Tests in-context robot policies under changes to demonstrations, instructions and execution conditions.

**Interpretation limits.** The paper distinguishes in-context policies from agentic comparison systems and their different token costs.


[Source 1](https://arxiv.org/html/2612.08887) · [Source 2](https://demoshift.github.io/)

## RoboEden

[RoboEden: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice](https://arxiv.org/abs/2612.08837) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Reconstructs a scene from video so coding agents can practice self-assigned tasks and build a reusable skill library before deployment.

**Interpretation limits.** The principal comparison covers four simulated household scenes and separates offline practice from the online-only variant.


[Source 1](https://arxiv.org/html/2612.08837)

## SwarmEQA

[SwarmEQA: Multi-UAV Embodied Question Answering](https://arxiv.org/abs/2612.08833) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Evaluates whether teams of aerial robots can gather and combine visual evidence to answer questions in outdoor scenes.

**Interpretation limits.** AirSim trials match task instances across team sizes and measure answer quality and mission time separately.


[Source 1](https://arxiv.org/html/2612.08833) · [Source 2](https://omigeft.github.io/SwarmEQA-Project/)

## TopoDex

[TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models](https://arxiv.org/abs/2612.08770) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Organizes hand actions by kinematic topology to reuse structure across dexterous robot embodiments.

**Interpretation limits.** The pretraining transfer claims depend on the tested hand and task families.


[Source 1](https://arxiv.org/html/2612.08770)

## SteeringRSI

[SteeringRSI: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies](https://arxiv.org/abs/2612.08756) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Accumulates reusable steering skills during repeated robot deployments and applies them without replacing the base policy.

**Interpretation limits.** Physical zero-shot transfer is tested on specified tasks and two platforms.


[Source 1](https://arxiv.org/html/2612.08756) · [Source 2](https://rip4kobe.github.io/SteeringRSI/)

## K9D-v2

[One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO](https://arxiv.org/abs/2612.08663) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Compiles explicit geometry and a small set of reusable primitives to control manipulation tasks after observing the scene once.

**Interpretation limits.** Results are specific to the authors’ tool-assisted planning protocol with 10,000 perturbed episodes.

- **libero / K9D-v2 · LIBERO-PRO**: 93.8 Success (%); Primary · K9D-v2 · LIBERO-PRO; primary-table-checked; paper date 2026-12-05. Original table 3. The authors run 500 episodes for each suite and perturbation type, 10,000 total. Results use geometry-based tool-assisted execution. [Original results](https://arxiv.org/html/2612.08663)

[Source 1](https://arxiv.org/html/2612.08663)

## ESM-VLA

[ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation](https://arxiv.org/abs/2612.08651) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Stores events with their spatial references to recover the correct target in a later manipulation request.

**Interpretation limits.** The controlled study isolates target binding in simulation from the reliability of learned execution.


[Source 1](https://arxiv.org/html/2612.08651)

## RAPID-WAM

[RAPID-WAM: Rethinking the World-Action Interface for Compact Action Decoding](https://arxiv.org/abs/2612.08628) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Compresses world-model signals for action decoding through compact feature queries and a small action network.

**Interpretation limits.** Action-only, inverse-dynamics and joint world-action results use different decoding protocols.

- **libero / RAPID-WAM action-only · LIBERO-Plus**: 70.7 Success (%); Primary · RAPID-WAM action-only · LIBERO-Plus; primary-table-checked; paper date 2026-12-05. Original table A2. Locally trained by the authors under their matched action-only comparison, after 21,700 updates. Distinct from inverse-dynamics and joint variants. [Original results](https://arxiv.org/html/2612.08628)

[Source 1](https://arxiv.org/html/2612.08628)

## EdgeWAM

[EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation](https://arxiv.org/abs/2612.08581) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Distills a one-step world-action policy for resource-constrained robot hardware.

**Interpretation limits.** The RoboTwin result cited in the abstract is Clean to Clean. Edge latency refers to Jetson Orin NX measurements.


[Source 1](https://arxiv.org/html/2612.08581)

## RoboMetriX

[RoboMetriX: Benchmarking Metric-Constrained Manipulation for Vision-Language Models](https://arxiv.org/abs/2612.08560) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Evaluates whether robot agents understand metric constraints and execute them in closed-loop manipulation.

**Interpretation limits.** The reported evidence distinguishes visual reasoning from controllable execution.


[Source 1](https://arxiv.org/html/2612.08560)

## Replay Consistency Curation

[Curating Synthetic Robot Data via Replay Consistency in Learned Dynamics](https://arxiv.org/abs/2612.08489) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Filters synthetic robot trajectories by measuring their replay error in a learned dynamics model.

**Interpretation limits.** Sensitivity to the quality of learned dynamics and performance after policy training are separate questions.


[Source 1](https://arxiv.org/html/2612.08489)

## Language-Indexed Spatial Memory

[Remember Where It Was: Language-Indexed Spatial Memory for Embodied Instruction Following](https://arxiv.org/abs/2612.08462) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Retrieves past object states using language, distinguishes prior referents from target locations, and verifies both against the current scene.

**Interpretation limits.** The historical-reference split isolates temporal grounding and is reported separately from standard benchmark splits.


[Source 1](https://arxiv.org/html/2612.08462)

## GrowMoE

[GrowMoE: A Growing Mixture of Experts for Lifelong Reinforcement Learning of Vision-Language-Action Policies](https://arxiv.org/abs/2612.08445) · 2026-12-05 · Primary text reviewed for method and evaluation boundary.

Adds policy experts during lifelong reinforcement learning as existing capacity saturates.

**Interpretation limits.** Earlier performance retention, expert growth and added compute are measured under the specified task schedule.


[Source 1](https://arxiv.org/html/2612.08445)

## GRIP

[From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics](https://arxiv.org/abs/2612.09072) · 2026-12-05 · Method and evaluation sections (version 2)

Uses future geometry, object motion, and kinematics as supervision for learning manipulation dynamics from onboard observations.

**Interpretation limits.** Global-view targets and annotations are training signals. Physical deployment uses onboard observations without added supervision.


[Source 1](https://arxiv.org/html/2612.09072)

## Social Harness

[Social Harness: Continual Self-Improvement for Robot Social Intelligence](https://arxiv.org/abs/2612.08766) · 2026-12-05 · Method and evaluation sections (version 2)

Uses recorded human-robot interactions to revise a robot's behavior and compare proposed changes through replay.

**Interpretation limits.** The five-day study includes six returning participants and eighteen sessions. Perceived social competence is a different outcome from manipulation success.


[Source 1](https://arxiv.org/html/2612.08766)

## FAR-1

[FAR-1: a robotics-native omni-model](https://far.amazon/FAR_1_tech_report.pdf) · 2026-12-04 · Methods and evaluation scope were checked against the report and official descriptions; results were not independently reproduced.

Uses a multimodal MoE Transformer, visual encoders, and multiple decoders, evaluated on geometry, segmentation, visual reasoning, and generation.

**Interpretation limits.** The report primarily evaluates perception, understanding, and generation, explicitly leaving broader robotics capabilities to future work; it does not establish general closed-loop manipulation SOTA.


[Source 1](https://far.amazon/FAR_1_tech_report.pdf) · [Source 2](https://far.amazon/)

## BennuFork

[BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies](https://arxiv.org/abs/2612.07080) · 2026-12-04 · Primary report and RoboScience release checked for development-time scaling and final frozen policy.

Forks coding-agent sessions from frozen task controllers at development time and merges improvements using predefined paired evaluation gates; deployed controllers make no LLM/VLM calls.

**Interpretation limits.** The author self-test on public seed 2 reports 86.4 Score / 81.0% success. Preserve the distinct official hidden-seed Agent exception row of 80.09 / 73.38.

- **robodojo / BennuFork**: 80.09 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-09. Full success rate: 73.38%. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/html/2612.07080v2) · [Source 2](https://arxiv.org/html/2612.07080) · [Source 3](https://github.com/Embodion/BennuFork)

## Cléo

[Cléo: From Robot-Use To Robot-Dev Agents](https://arxiv.org/abs/2612.07934) · 2026-12-04 · Mechanism and experiment boundaries checked against the paper and linked project.

Uses a frontier development agent to build a simulator, author a teacher and train a high-frequency student policy.

**Interpretation limits.** The paper demonstrates several physical tasks with specialized simulated environments; transfer outside the tested configurations remains unverified.


[Source 1](https://arxiv.org/abs/2612.07934) · [Source 2](https://cleo.blog/)

## AgentHOI

[AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction](https://arxiv.org/abs/2612.07435) · 2026-12-04 · Mechanism and experiment boundaries checked against the paper and linked project.

Trains a promptable interaction policy with forward–backward representations, then uses an agent to assemble and reuse motion skills.

**Interpretation limits.** The underlying interaction policy uses proprioception and object pose. The reported interactive tasks and observation conditions bound the results.


[Source 1](https://arxiv.org/abs/2612.07435) · [Source 2](https://agenthoi.github.io/)

## Genie Master-Harness

[Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work](https://arxiv.org/abs/2612.06958) · 2026-12-04 · Physical workflows and the RoboDojo and LIBERO-PRO experiments were checked in the primary report.

Connects a coding agent to fast policies through the Embodied Execution Protocol, with persistent task context and visual guidance.

**Interpretation limits.** The report compares six physical workflows. The 78.67% macro-averaged success and the simulated results use different settings.


[Source 1](https://arxiv.org/html/2612.06958)

## Φ-WAM

[Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation](https://arxiv.org/abs/2612.06836) · 2026-12-04 · Tables 1 and 2 cover LIBERO and a shifted Long suite.

Predicts control-relevant latent state transitions and conditions the action model on the reliability of predicted futures.

**Interpretation limits.** Transitions use future latents without rendering RGB frames. The Plus score covers Long only.

- **libero / Φ-WAM**: 98.5 Success (%); Primary · Latent transitions; primary-table-checked; paper date 2026-12-04. Checked Table 1. Four standard suites with latent future prediction. [Original results](https://arxiv.org/html/2612.06836v2)
- **libero-plus / Φ-WAM**: 55 Success (%); Primary · Zero-shot · third person; primary-table-checked; paper date 2026-12-04. Checked Table 2. Seven shifts on Long only with matched third-person observations. [Original results](https://arxiv.org/html/2612.06836v2)

[Source 1](https://arxiv.org/html/2612.06836v2) · [Source 2](https://arxiv.org/abs/2612.06836)

## AOPSI

[AOPSI: Assisted On-Policy Self-Improvement for World Action Models](https://arxiv.org/abs/2612.07980) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Uses scripted simulator assistance to collect successful current-policy rollouts and then updates the world-action policy on that experience.

**Interpretation limits.** Simulator assistance changes the rollout distribution, and the evaluation covers the authors' simulated benchmark.


[Source 1](https://arxiv.org/html/2612.07980)

## FAR

[A Simple World Action Model](https://arxiv.org/abs/2612.07966) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Regresses action chunks from frozen current-observation features and task identifiers in one pass without future-frame generation.

**Interpretation limits.** The tested recipes use seen tasks. Long-horizon LIBERO trails leading comparison policies, and hardware tests use one conveyor grasping setup.

- **libero / FAR (I-JEPA-H)**: 98.5 Success (%); Primary · FAR (I-JEPA-H); primary-table-checked; paper date 2026-12-04. Original table: Table 2; Section 4.1. One four-suite reported result on 40 seen tasks, with 50 fixed initial states per task. The visual encoder stays frozen. Native eager H100 latency is 46.74 ms per chunk, with input/output included. [Original results](https://arxiv.org/html/2612.07966#S4.T2)
- **robotwin / FAR (DINOv3-H+)**: 93 Average success (%); Primary · FAR (DINOv3-H+); primary-table-checked; paper date 2026-12-04. C2C 93.3%, C2R 92.7%. Author-reported results are kept separate from the official board. Native eager H100 latency is 59.82 ms per chunk, including input/output. [Original results](https://arxiv.org/html/2612.07966#S4.T3)

[Source 1](https://arxiv.org/html/2612.07966) · [Source 2](https://haodong2000.github.io/FAR/)

## Denoising Predictive Coding

[Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Jointly learns stochastic latent dynamics and an observation representation through denoising predictive supervision.

**Interpretation limits.** Visual-prediction, planning, and policy results use different datasets and evaluation settings.


[Source 1](https://arxiv.org/html/2612.07941) · [Source 2](https://kdwonn.github.io/dpc/)

## Action-Grounded World Models

[Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models](https://arxiv.org/abs/2612.07779) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Grounds latent costs in controllable effects so an action-conditioned world model can plan in the presence of moving distractors.

**Interpretation limits.** The intervention and evidence are specific to the examined distractor and planning protocol.


[Source 1](https://arxiv.org/html/2612.07779)

## AM-TEC

[AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models](https://arxiv.org/abs/2612.07450) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Routes multimodal tokens by expert choice to retain action-relevant information from different camera and sensor setups.

**Interpretation limits.** Report the camera and sensor conditions with the policy result.


[Source 1](https://arxiv.org/html/2612.07450)

## Compositional Embodied World Models

[Compositional Embodied World Models via Implicit Coupling](https://arxiv.org/abs/2612.07233) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Couples independent robot and payload dynamics predictors through a differentiable spatial-wrench interface.

**Interpretation limits.** The decomposition assumes a shared interface and the paper tests a specified payload family.


[Source 1](https://arxiv.org/html/2612.07233)

## Adversarial Force Priors

[Beyond Motion Priors: Adversarial Force Priors for Generalizable Humanoid Parkour](https://arxiv.org/abs/2612.07133) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Learns contact-force priors that help a humanoid adapt parkour motions to obstacle changes.

**Interpretation limits.** The result depends on the tested obstacle and contact distributions.


[Source 1](https://arxiv.org/html/2612.07133)

## VLD-WAM

[Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning](https://arxiv.org/abs/2612.07087) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Predicts differences between frozen visual embeddings in a feedforward stream and uses that stream to guide robot action denoising.

**Interpretation limits.** Future frames supply target supervision during training. Inference retains the latent stream and action denoising. Clean-only RoboTwin performance degrades under randomized conditions.

- **libero / VLD-WAM (DiT-L)**: 98.4 Success (%); Primary · VLD-WAM (DiT-L); primary-table-checked; paper date 2026-12-04. Original table: Table 3 and appendix per-suite table. Four-suite standard LIBERO evaluation. Feedforward visual latent-change prediction and iterative action denoising are used. Separate from the robustness protocol. [Original results](https://arxiv.org/html/2612.07087)
- **libero / VLD-WAM (DiT-L) · LIBERO-Plus**: 85.7 Success (%); Primary · VLD-WAM (DiT-L) · LIBERO-Plus; primary-table-checked; paper date 2026-12-04. Original table: Table 3 and appendix perturbation table. The robustness result aggregates seven perturbation categories. It is separate from the four-suite standard LIBERO result. [Original results](https://arxiv.org/html/2612.07087)

[Source 1](https://arxiv.org/html/2612.07087) · [Source 2](https://robbyant-research.github.io/VLD-WAM/)

## Exact Stopping Diagnostics

[Which Errors Change the Stop? Exact Stopping Diagnostics for Vision-and-Language Navigation](https://arxiv.org/abs/2612.07064) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Separates never reaching the goal region, stopping outside it after entry, and stopping after excess travel on fixed navigation trajectories.

**Interpretation limits.** The diagnostic holds the recorded trajectory fixed and isolates stopping behavior.


[Source 1](https://arxiv.org/html/2612.07064)

## EleNav

[EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model](https://arxiv.org/abs/2612.07016) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Uses a code-defined world model to generate social elevator scenes and train navigation around doors and people.

**Interpretation limits.** The physical tests are tied to the reported elevator scenes and robot setup.


[Source 1](https://arxiv.org/html/2612.07016) · [Source 2](https://li-yitong.github.io/EleNav/)

## Perspective-Aware Harm Anticipation

[Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety](https://arxiv.org/abs/2612.06981) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Estimates collision consequences from scene observations and compares risks from robot and human perspectives.

**Interpretation limits.** The results concern the risk estimates in the reported evaluation, not certified operation.


[Source 1](https://arxiv.org/html/2612.06981)

## GRACE-VLA

[GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models](https://arxiv.org/abs/2612.06802) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Combines geometry-guided perception with adaptive action execution for flow-matching robot policies.

**Interpretation limits.** Geometry and execution effects depend on the tested backbone and hardware conditions.


[Source 1](https://arxiv.org/html/2612.06802)

## DrillMem

[DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.06747) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Retrieves progressively more detailed history when a manipulation decision needs evidence absent from the present observation.

**Interpretation limits.** Memory and latency comparisons depend on the evaluated history-dependent tasks.


[Source 1](https://arxiv.org/html/2612.06747)

## World Model Predictive Safety Filtering

[World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735) · 2026-12-04 · The authors’ evaluation and methods were checked against the cited text.

Uses action-conditioned predictions to evaluate the consequences of proposed actions before execution.

**Interpretation limits.** Reliability depends on predicted trajectories and the safety judgments of the tested filter.


[Source 1](https://arxiv.org/html/2612.06735)

## JAM

[JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control](https://arxiv.org/abs/2612.10944) · 2026-12-04 · Primary text reviewed for method and evaluation boundary.

Predicts action chunks with a joint-embedding predictive model conditioned on visual observations and task instructions.

**Interpretation limits.** Success and latency refer to the reported backbone sizes and simulation protocols.

- **libero / JAM (0.09B)**: 98.4 Success (%); Primary · JAM (0.09B); primary-table-checked; paper date 2026-12-04. Original table 1. Forty tasks with visual and language inputs. The policy excludes external embodied pretraining and reports A100 model-query latency. [Original results](https://arxiv.org/html/2612.10944)
- **robotwin / JAM Base (0.37B)**: 84.64 Success (%); Primary · JAM Base (0.37B); primary-table-checked; paper date 2026-12-04. C2C 85.44%, C2R 83.84%. Original table 2. Bimanual evaluation for the Base model using the authors’ separate simulation setting. [Original results](https://arxiv.org/html/2612.10944)

[Source 1](https://arxiv.org/html/2612.10944) · [Source 2](https://mengmouxu.github.io/Jam/)

## TwinWM

[A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models](https://arxiv.org/abs/2612.08422) · 2026-12-04 · Evidence is limited to the primary abstract.

Conditions learned video dynamics on a physically reconstructed twin to improve the consistency of predicted robot outcomes.

**Interpretation limits.** The paper measures agreement and policy ranking in its tested scene and policy set.


[Source 1](https://arxiv.org/abs/2612.08422) · [Source 2](https://chenchen235.github.io/TwinWM/)

## BeyondContact

[BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects](https://arxiv.org/abs/2612.08389) · 2026-12-04 · Primary text reviewed for method and evaluation boundary.

Retargets human-object interaction using functional constraints so the same motion intent can be transferred across humanoids and objects.

**Interpretation limits.** Performance is reported for specified new objects, embodiments and demonstrated physical motions.


[Source 1](https://arxiv.org/html/2612.08389) · [Source 2](https://daydreamer-f.github.io/BeyondContact/)

## AffordHarness

[Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning](https://arxiv.org/abs/2612.07823) · 2026-12-04 · Primary text reviewed for method and evaluation boundary.

Lets a frozen multimodal model choose new views and accumulate observations to resolve ambiguous affordance regions.

**Interpretation limits.** The reported metrics quantify affordance localization in three-dimensional scenes.


[Source 1](https://arxiv.org/html/2612.07823)

## Thinking Faster

[Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics](https://arxiv.org/abs/2612.06920) · 2026-12-04 · Primary text reviewed for method and evaluation boundary.

Tests how response time and dynamics knowledge affect direct model control, generated controllers, and reinforcement learning.

**Interpretation limits.** The Unitree G1 bicycle comparisons are simulated. Paused simulation, real-time control and offline controller development have distinct budgets.


[Source 1](https://arxiv.org/html/2612.06920) · [Source 2](https://by-crux.github.io/thinking-faster/)

## Fast-RUA

[Fast-RUA: Post-Training a Real-Time Robot-Use Agent](https://arxiv.org/abs/2612.06021) · 2026-12-03 · Mechanism and experiment boundaries checked against the paper and linked project.

Post-trains a local language model with concise three-dimensional tool calls and simulation reinforcement learning.

**Interpretation limits.** The abstract reports a LIBERO training-curve result and held-out RoboLab tests separately. Real-robot results use a different supervised checkpoint.


[Source 1](https://arxiv.org/abs/2612.06021) · [Source 2](https://roboterax.github.io/Fast-RUA/)

## Physical Consistency-Guided Token Compression

[Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models](https://arxiv.org/abs/2612.06518) · 2026-12-03 · The authors’ evaluation and methods were checked against the cited text.

Retains visual tokens relevant to physical interactions while reducing the number of tokens passed to the policy.

**Interpretation limits.** Speed and success depend on token budget, backbone and evaluated tasks.


[Source 1](https://arxiv.org/html/2612.06518)

## DexNDF

[DexNDF: Object-Aware Geometric Dexterous Hand Priors](https://arxiv.org/abs/2612.06306) · 2026-12-03 · The authors’ evaluation and methods were checked against the cited text.

Represents object-conditioned dexterous hand priors with a continuous geometric field over revolute-joint configurations.

**Interpretation limits.** The learned geometry and grasp priors cover the hands and objects represented in the experiments.


[Source 1](https://arxiv.org/html/2612.06306) · [Source 2](https://circle-group.github.io/research/DexNDF/)

## Levels of Embodied Intelligence

[Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots](https://arxiv.org/abs/2612.05701) · 2026-12-03 · The authors’ evaluation and methods were checked against the cited text.

Defines a six-level taxonomy of how deployed systems acquire and retain capabilities and tracks task breadth separately.

**Interpretation limits.** The paper is a framework and roadmap. Discussed benchmarks do not constitute new author runs.


[Source 1](https://arxiv.org/html/2612.05701) · [Source 2](https://roban-ai.github.io/blog/levels-of-embodied-intelligence)

## Context-Aware Failure Recovery

[Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution](https://arxiv.org/abs/2612.06597) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Uses task context and execution feedback to recover long-horizon agentic robot plans after failures.

**Interpretation limits.** Hardware evidence consists of the reported mobile-manipulation tasks, including one multi-floor workflow.


[Source 1](https://arxiv.org/html/2612.06597)

## LoopEngine

[LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts](https://arxiv.org/abs/2612.06147) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Uses rollouts collected during deployment to post-train a generalist policy and redeploy it for the next iteration.

**Interpretation limits.** Weight updates depend on the recorded deployment and validation protocol for each task.


[Source 1](https://arxiv.org/html/2612.06147) · [Source 2](https://bofangjia.github.io/LoopEngine/)

## Language to Co-Design

[Language to Co-Design (L2D): Towards Self Evolving Robots](https://arxiv.org/abs/2612.06259) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Uses a coding agent and simulated physics to jointly revise robot hardware designs and controllers from language instructions.

**Interpretation limits.** The evaluation spans 15 tasks in five robot families, with two physical tasks.


[Source 1](https://arxiv.org/html/2612.06259) · [Source 2](https://an-axolotl.github.io/Language-Co-Design/)

## Pass-Critic

[Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies](https://arxiv.org/abs/2612.05317) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Uses a phase-aware critic to accept or defer candidate robot actions and carries verified feedback across episodes.

**Interpretation limits.** The deployment experiment evaluates intervention on a frozen policy under bounded retries.


[Source 1](https://arxiv.org/html/2612.05317)

## SnowBall

[Robots Should Not Start Over](https://arxiv.org/abs/2612.05284) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Stores reusable lessons and applicability conditions from successful and unsuccessful robot executions for a frozen reasoning model.

**Interpretation limits.** The authors separate the evolving simulation agent, frozen-memory transfer, and physical Franka runs.


[Source 1](https://arxiv.org/html/2612.05284)

## CARE-VLA

[CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning](https://arxiv.org/abs/2612.05148) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Retrieves step-level robot experiences using both visual evidence and execution context to guide a frozen planner and policy.

**Interpretation limits.** The reported comparison uses particular Codex planners and separates the RoboTwin Clean-to-Random condition.


[Source 1](https://arxiv.org/html/2612.05148)

## CADRE

[Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning](https://arxiv.org/abs/2612.05022) · 2026-12-03 · Primary text reviewed for method and evaluation boundary.

Diagnoses stalled robot learning using verified physical milestones and edits selected reward terms while preserving the success criterion.

**Interpretation limits.** The simulation results depend on task structure and on comparisons from a shared learner state.


[Source 1](https://arxiv.org/html/2612.05022) · [Source 2](https://huiyang0613.github.io/CADRE-page/)

## SimWorld as Policy

[MXI-SimWolrd: Simulation World as Policy](https://arxiv.org/abs/2612.04911) · 2026-12-03 · Full text, methods and Tables 2, 3 and 5

Reconstructs an interactive scene from color and depth observations, compares nearby action proposals in simulation and executes a short prefix with a frozen policy.

**Interpretation limits.** The authors report 744 successes in 750 RoboTwin cases. Two matched RoboDojo tower-building examples establish a local comparison only. Neither result provides an official aggregate board rank.

- **robotwin / SimWorld as Policy**: 99.2 Success (%); Primary · Reconstruction and local search; primary-table-checked; paper date 2026-12-03. Checked Tables 2 and 5. 744 successes in 750 cases. The frozen base policy uses execution-time simulation search. This evaluation does not establish an official Clean or Randomized challenge score. Reviewed revision 2026-12-10. [Original results](https://arxiv.org/html/2612.04911)

[Source 1](https://arxiv.org/html/2612.04911) · [Source 2](https://mxiteam.github.io/simworld/) · [Source 3](https://arxiv.org/abs/2612.04911)

## Hy-Embodied-Apexio-1.0

[Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) · 2026-12-03 · Sections 3–5 and Limitations

Runs perception and action continuously while invoking higher-level reasoning in response to prediction errors, task progress, or external events.

**Interpretation limits.** Continuous operation starts from calibrated poses and uses external low-level control. Standalone navigation uses perturbed starts and strict final-pose tolerances.

- **robotwin / Hy-Embodied-Apexio-1.0 (m) without generative tier**: 72.6 Success (%); Primary · Hy-Embodied-Apexio-1.0 (m) without generative tier; primary-table-checked; paper date 2026-12-03. C2C 87.4%, C2R 57.8%. Original Table 6. Fifty-task clean-only co-training. The base first-tier cognition and perception-action policy run without an edited goal view. [Original results](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf)
- **robotwin / Hy-Embodied-Apexio-1.0 (m) with generative tier**: 79.4 Success (%); Primary · Hy-Embodied-Apexio-1.0 (m) with generative tier; primary-table-checked; paper date 2026-12-03. C2C 87.4%, C2R 71.3%. Original Table 6. Fifty-task clean-only co-training. A generative second tier edits the opening camera view to remove distractors. [Original results](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf)

[Source 1](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) · [Source 2](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0) · [Source 3](https://arxiv.org/abs/2612.13810)

## DexScale

[DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale](https://arxiv.org/abs/2612.04162) · 2026-12-02 · The authors’ evaluation and methods were checked against the cited text.

Separates simulation, experience storage and optimization so new skills can be edited during a running training job.

**Interpretation limits.** The scaling evidence depends on the reported compute and simulator configuration.


[Source 1](https://arxiv.org/html/2612.04162) · [Source 2](https://dex-scale-framework.github.io/)

## Beyond Static Policies

[Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models](https://arxiv.org/abs/2612.03897) · 2026-12-02 · Primary text reviewed for method and evaluation boundary.

Surveys reasoning, steering, verification, adaptation and state reuse around deployed vision-language-action models.

**Interpretation limits.** The survey organizes prior evidence across different evaluation settings.


[Source 1](https://arxiv.org/html/2612.03897)

## USDCraft v2

[USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411) · 2026-12-02 · Primary text reviewed for method and evaluation boundary.

Builds physics-typed simulation assets and retains fixes to improve generation and validation across later objects.

**Interpretation limits.** Asset stability, functional action checks and downstream robot policy transfer are evaluated separately.


[Source 1](https://arxiv.org/html/2612.03411) · [Source 2](https://nvlabs.github.io/USDCraft/v2/)

## Rethinking Active Perception

[Rethinking Active Perception with Passive VLMs](https://arxiv.org/abs/2612.03306) · 2026-12-02 · Primary text reviewed for method and evaluation boundary.

Prompts frozen vision-language models to choose camera and interaction actions based on missing evidence.

**Interpretation limits.** The results compare task accuracy under active, held-out and oracle-view conditions.


[Source 1](https://arxiv.org/html/2612.03306) · [Source 2](https://leesangoh.github.io/rethinking-active-perception/)

## APRO

[Measuring Agentic Physical Reasoning](https://arxiv.org/abs/2612.03204) · 2026-12-02 · Primary text reviewed for method and evaluation boundary.

Measures how agents infer, predict and adapt to physical properties when they can gather new evidence through action.

**Interpretation limits.** The 480 simulator-grounded items distinguish reasoning with supplied evidence from autonomous evidence acquisition.


[Source 1](https://arxiv.org/html/2612.03204) · [Source 2](https://kyunnilee.github.io/blog/2026/apro/)

## ReSOAR

[ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952) · 2026-12-02 · Primary text reviewed for method and evaluation boundary.

Compiles robot task graphs from language and uses fast reflexes and interrupts to support responsive execution.

**Interpretation limits.** Physical validation uses the reported Razmo system and its available tool interfaces.


[Source 1](https://arxiv.org/html/2612.02952)

## OpenCaP

[What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment](https://arxiv.org/abs/2612.02930) · 2026-12-02 · Primary text reviewed for method and evaluation boundary.

Audits failure types of open-weight robot coding agents across simulator-state and sensor-level interfaces.

**Interpretation limits.** The 21-model study uses a specific serving stack, robot benchmark and interface protocol.


[Source 1](https://arxiv.org/html/2612.02930) · [Source 2](https://forall-labs.github.io/OpenCaP/)

## Xiaomi-Robotics-U1

[Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence](https://arxiv.org/abs/2612.01730) · 2026-12-01 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Generates and edits controllable multiple views for embodied scenarios, modeling scene changes and relationships across views.

**Interpretation limits.** Classify this under world models and data synthesis; video-editing demonstrations are not real-robot manipulation success rates.


[Source 1](https://arxiv.org/abs/2612.01730) · [Source 2](https://robotics.xiaomi.com/xiaomi-robotics-u1.html)

## Neso

[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://arxiv.org/abs/2612.02557) · 2026-12-01 · Tables 1 to 3 separate LIBERO variants, three RoboDojo tasks and physical trials. Table 4 changes geometric inputs.

Trains language models with feedback from executable robot actions and distills selected trajectories. The agent calls tools to observe and move the robot.

**Interpretation limits.** The 27B model reaches 25.1% success and 25.9 progress over three RoboDojo tasks. This sample has different coverage from the later Flash report.

- **robodojo / Neso · 4B**: 2.9 Task progress score; Primary · Neso · Three tasks; primary-table-checked; paper date 2026-12-01. Full success rate: 2.9%. Checked Table 2. Zero-shot transfer on Solve Equation, General Pick-up and Stack Bowls. Flash uses a smaller set. [Original results](https://arxiv.org/html/2612.02557)
- **robodojo / Neso · 27B**: 25.9 Task progress score; Primary · Neso · Three tasks; primary-table-checked; paper date 2026-12-01. Full success rate: 25.1%. Checked Table 2. Zero-shot transfer on Solve Equation, General Pick-up and Stack Bowls. Flash uses a smaller set. [Original results](https://arxiv.org/html/2612.02557)

[Source 1](https://github.com/molinx-ai/Neso) · [Source 2](https://arxiv.org/pdf/2612.02557) · [Source 3](https://arxiv.org/abs/2612.02557) · [Source 4](https://arxiv.org/html/2612.02557) · [Source 5](https://molinx.com/research/neso/)

## KnowinAgent for RoboDojo

[KARD: A Systematic Design of Robot-Use Agents for Complex Bimanual Manipulation Tasks](https://arxiv.org/abs/2612.01893) · 2026-12-01 · Version 2 identifies the official Uni Lite submission in Table 2 and separates RSI practice from unified execution.

Builds bimanual skills during practice, freezes the resulting programs and allows bounded corrections within an episode.

**Interpretation limits.** The official Separate track excludes Open. Tables 4 and 5 cover 12 paired tasks and ten RoboTwin tasks with frozen RSI skills. Neither is the full Uni Lite evaluation.

- **robodojo / KnowinAgent-Uni Lite**: 85.45 Task progress score; sim · Agent; official-snapshot; board update 2026-12-17. Full success rate: 83.69%. Version 2 names KARD-Uni Lite as KnowinAgent-Uni Lite. Table 2 confirms 85.45 progress and 83.69% success in Separate mode excluding Open. Tables 4 and 5 cover RSI only. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / KARD · RSI edition**: 87.2 Task progress score; Primary · Paired scene changes; primary-table-checked; paper date 2026-12-01. Full success rate: 83.3%. Checked Version 2, Table 4. Same skills on 12 paired tasks under the earlier RSI protocol. This is a subset of the self-evaluation. [Original results](https://arxiv.org/html/2612.01893v2)
- **robodojo / KARD · RSI edition**: 84.3 Task progress score; Primary · Paired scene changes; primary-table-checked; paper date 2026-12-01. Full success rate: 80%. Checked Version 2, Table 4. Same skills on 12 paired tasks under the earlier RSI protocol. This is a subset of the self-evaluation. [Original results](https://arxiv.org/html/2612.01893v2)
- **robotwin / KARD · RSI edition**: 95 Success (%); Primary · Frozen skills after practice; primary-table-checked; paper date 2026-12-01. Checked Version 2, Table 5. Two Clean practice episodes without demonstrations. The evaluation uses 30 unseen Clean and 30 unseen Randomized episodes. [Original results](https://arxiv.org/html/2612.01893v2)

[Source 1](https://arxiv.org/html/2612.01893v2) · [Source 2](https://arxiv.org/html/2612.01893) · [Source 3](https://arxiv.org/pdf/2612.01893) · [Source 4](https://github.com/Robo-Harness/KnowinAgent-for-RoboDojo/tree/rsi)

## EXOperation

[EXOperation: Teaching a Dexterous Robot Hand from Within](https://arxiv.org/abs/2612.02910) · 2026-12-01 · The authors’ evaluation and methods were checked against the cited text.

Uses the same dexterous hand as the human teaching interface and deployed execution hardware.

**Interpretation limits.** Evidence concerns the released design and reported physical manipulation tasks.


[Source 1](https://arxiv.org/html/2612.02910)

## Supervise, Intervene, Improve

[Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators](https://arxiv.org/abs/2612.02316) · 2026-12-01 · The authors’ evaluation and methods were checked against the cited text.

Evaluates a risk-aware interface for allocating human oversight and correction among autonomous robot manipulators.

**Interpretation limits.** The tested interface, baseline policy and operator setup condition the findings.


[Source 1](https://arxiv.org/html/2612.02316) · [Source 2](https://supervise-intervene-improve.github.io/)

## Action Field Policy

[A Policy That Has Never Seen Its Robot: Action Fields for Visuomotor Imitation](https://arxiv.org/abs/2612.01430) · 2026-12-01 · The authors’ evaluation and methods were checked against the cited text.

Uses spatial action fields to transfer visual imitation policies across robot arms and grippers without depicting those embodiments in the policy input.

**Interpretation limits.** Cross-embodiment claims apply to the tested simulated and physical robot combinations.


[Source 1](https://arxiv.org/html/2612.01430)

## RoboSimReady

[RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957) · 2026-12-01 · The authors’ evaluation and methods were checked against the cited text.

Tests whether agent-built simulation assets load, settle, sustain contact and support robot interaction across three real-to-simulation tracks.

**Interpretation limits.** Physical readiness and reconstruction fidelity are scored separately. Private captured cases are held out.


[Source 1](https://arxiv.org/html/2612.00957) · [Source 2](https://robosimready.github.io/)

## WASD

[WASD: Writing Agents Steer Dreams](https://arxiv.org/abs/2612.02446) · 2026-12-01 · Primary text reviewed for method and evaluation boundary.

Uses agent edits to predicted futures to steer a world-action model and separately refines the model with successful guided trials.

**Interpretation limits.** The runtime-only variant preserves weights. The post-trained variant changes model weights and uses additional rollout data.


[Source 1](https://arxiv.org/html/2612.02446) · [Source 2](https://wasd-tasl.github.io/)

## HarnessNav-0

[HarnessNav-0: A Generalizable Agentic Framework for Interactive Vision-Language Navigation](https://arxiv.org/abs/2612.01281) · 2026-12-01 · Primary text reviewed for method and evaluation boundary.

Maintains a topological scene graph and composes reusable skills to navigate and interact in partially observable environments.

**Interpretation limits.** Navigation-only and interactive navigation results are reported separately from the hardware trials.


[Source 1](https://arxiv.org/html/2612.01281)

## SCAR

[SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation](https://arxiv.org/abs/2612.01225) · 2026-12-01 · Primary text reviewed for method and evaluation boundary.

Verifies stage readiness in executable manipulation programs and replans from confirmed progress after failure.

**Interpretation limits.** The 6,300 simulation episodes and dual-arm trials after guided refinement are distinct studies.


[Source 1](https://arxiv.org/html/2612.01225)

## TouchMem

[TouchMem: Improving Embodied Coding Agents with Tactile Memory](https://arxiv.org/abs/2612.01109) · 2026-12-01 · Primary text reviewed for method and evaluation boundary.

Encodes tactile readings into compact physical features and retrieves prior contact experiences to guide robot code.

**Interpretation limits.** The external simulation benchmarks test reuse of a frozen skill library. The paper also reports two physical tasks.


[Source 1](https://arxiv.org/html/2612.01109) · [Source 2](https://flyingc2004.github.io/TouchMem/)

## ORCAs

[ORCAs: Orchestrated Coding Agents for Scalable Demonstration Generation via Planning Program Synthesis](https://arxiv.org/abs/2612.00846) · 2026-12-01 · Primary text reviewed for method and evaluation boundary.

Uses coding agents and simulator state to synthesize reusable planning programs for generating robot demonstrations.

**Interpretation limits.** The simulation program benchmarks use privileged state. The authors also evaluate policies trained on generated data on two physical tasks.


[Source 1](https://arxiv.org/html/2612.00846)

## Kairos 3.2

[Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978) · 2026-12-01 · Primary text reviewed for method and evaluation boundary.

Scales hierarchical instruction supervision and transfers latent motions into embodiment-specific control with single-pass visual forecasting.

**Interpretation limits.** Standalone policy, sparse agent intervention and world-model action selection define three different evaluation settings.

- **libero / Kairos 3.2 · standard LIBERO**: 98.3 Success (%); Primary · Kairos 3.2 · standard LIBERO; primary-table-checked; paper date 2026-12-01. Original table 6. Standalone shared-checkpoint model. The aggregate is reported separately from the LIBERO-Plus conditions. [Original results](https://arxiv.org/html/2612.00978)
- **libero / Kairos 3.2 · LIBERO-Plus**: 92.9 Success (%); Primary · Kairos 3.2 · LIBERO-Plus; primary-table-checked; paper date 2026-12-01. Original table 6. Standalone shared-checkpoint policy. No external sparse-intervention agent in this row. [Original results](https://arxiv.org/html/2612.00978)
- **libero / Kairos 3.2 + agent · LIBERO-Plus**: 96.5 Success (%); Primary · Kairos 3.2 + agent · LIBERO-Plus; primary-table-checked; paper date 2026-12-01. Original table 6. Sparse Judgment-in-the-Loop agent intervention. The paper reports 1.09 agent calls per episode on average. [Original results](https://arxiv.org/html/2612.00978)
- **robotwin / Kairos 3.2 standalone**: 82.8 Success (%); Primary · Kairos 3.2 standalone; primary-table-checked; paper date 2026-12-01. C2C 86.1%, C2R 79.5%. Original table 6. Standalone shared-checkpoint evaluation. Author-reported configuration outside the official board. [Original results](https://arxiv.org/html/2612.00978)
- **robotwin / Kairos 3.2 + agent**: 90.6 Success (%); Primary · Kairos 3.2 + agent; primary-table-checked; paper date 2026-12-01. C2C 92.3%, C2R 88.9%. Original table 6. Sparse agent intervention. This result precedes the additional world-model action-selection result. [Original results](https://arxiv.org/html/2612.00978)

[Source 1](https://arxiv.org/html/2612.00978) · [Source 2](https://github.com/kairos-agi/kairos32)

## HUMANO / HUMANO-Plus

[HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.41337) · 2026-11-30 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Generalist humanoid loco-manipulation with spatial, object, goal, movement, long-horizon, and conditional tasks. Shared SONIC execution; separate per-suite and joint training, ID and seven OOD shifts

**Interpretation limits.** OOD adds 30K demonstrations and 17.5K evaluation episodes; report whether OOD data is used in training. Results depend on a shared low-level controller and are not direct-joint policy scores.


[Source 1](https://arxiv.org/abs/2611.41337) · [Source 2](https://symbiosis-robotics.github.io/HUMANO/)

## ATLAS

[ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video](https://arxiv.org/abs/2611.39194) · 2026-11-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

An agent divides a human demonstration video into navigation and interaction phases, edits motion references for a frozen whole-body tracker, and learns execution corrections online.

**Interpretation limits.** The project identifies work conducted at Berkeley with NVIDIA academic collaboration; results on three SIMPLE tasks and real-world picking do not cover all whole-body tasks.


[Source 1](https://arxiv.org/abs/2611.39194) · [Source 2](https://atlas-humanoid.github.io/)

## CogACT2

[CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](https://arxiv.org/abs/2611.37948) · 2026-11-27 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Calibrates heterogeneous demonstrations into a shared camera-coordinate action space; ImageAct converts static-image geometry into robot motion targets to expand pretraining supervision.

**Interpretation limits.** Evaluated in simulation and on three real-robot platforms; results with different data, action coordinates, and post-training budgets do not form a single comparable ranking.


[Source 1](https://arxiv.org/abs/2611.37948) · [Source 2](https://microsoft.github.io/CogACT2/)

## LingBot-Map 2.0

[Reconsolidatable Streaming 3D Reconstruction](https://arxiv.org/abs/2611.36099) · 2026-11-26 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Lower layers retain streaming processing; upper layers switch between causal and bidirectional attention, reprocess keyframes, and refresh the cache to correct accumulated drift.

**Interpretation limits.** Keyframe reorganization adds computation; compare equal sequence lengths, trigger frequencies, and memory budgets.


[Source 1](https://arxiv.org/abs/2611.36099) · [Source 2](https://technology.robbyant.com/lingbot-map-v2)

## LingBot-Navi

[Scene-aware Navigation with Spatial Memory](https://arxiv.org/abs/2611.35914) · 2026-11-26 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses scene representations with spatial memory to support navigation, maintaining environmental structure and action context across observations.

**Interpretation limits.** Separate perception, memory, and planning contributions in navigation benchmarks, retaining sensor and path-evaluation conditions.


[Source 1](https://arxiv.org/abs/2611.35914) · [Source 2](https://technology.robbyant.com/lingbot-navi)

## SOLVE

[SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator](https://arxiv.org/abs/2611.34750) · 2026-11-25 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Generates sparse ordered 6-DoF end-effector keyposes and interpolates them with motion planning, using geometry queries and execution feedback for correction.

**Interpretation limits.** Paper headline 74.5% differs from the current official 74.96% without-Open result. Retain guidance, self-evolution and interaction budgets; company affiliation alone does not establish a company release report.

- **robodojo / SOLVE-Base**: 74.78 Task progress score; sim · Agent; official-snapshot; board update 2026-12-15. Full success rate: 69.52%. Family reference only; not the exact checkpoint described in this paper. The unstarred Base submission is distinct from the starred SOLVE entry. Table 1 in the family paper does not identify this exact configuration. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / SOLVE**: 79.5 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-09. Full success rate: 74.96%. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2611.34750) · [Source 2](https://serenos.github.io/solve-website/)

## RoboARC

[RoboARC: Physical Puzzles for Robotic Manipulation under Spatial Constraints](https://arxiv.org/abs/2611.33390) · 2026-11-24 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses six constraint types and three robot types in MuJoCo, with frozen scenes, physics-based scorers, and bitwise-reproducible reference solutions.

**Interpretation limits.** The privileged 86% and standard 43% results use different information conditions and are not directly comparable. Zero success for four VLAs applies only to 18 single-arm zero-shot problems, not all manipulation tasks.


[Source 1](https://arxiv.org/abs/2611.33390) · [Source 2](https://www.microsoft.com/en-us/research/publication/roboarc-physical-puzzles-for-robotic-manipulation-under-spatial-constraints/) · [Source 3](https://roboarc.embodied-first-exam.ai)

## SimPWM

[Simulator-as-Proxy World Model for Robot Manipulation](https://arxiv.org/abs/2611.32786) · 2026-11-24 · The authors’ evaluation and methods were checked against the cited text.

Uses an explicit simulator proxy as a conditioning signal for video prediction and tests sensitivity to proxy perturbations.

**Interpretation limits.** The paper studies proxy sensitivity under specified conditions rather than robustness to arbitrary simulator error.


[Source 1](https://arxiv.org/html/2611.32786) · [Source 2](https://tingtingliao.github.io/SimPWM/)

## SANA-Robot

[SANA-Robot: Efficient World Action Model with Hybrid Memory](https://arxiv.org/abs/2611.28943) · 2026-11-21 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines linear global memory with sliding-window attention, using historical state for long-horizon world and action modeling.

**Interpretation limits.** The authors' 48.8% memory-ablation result is not the official Memory-column value. Hardware-specific latency does not generalize to other devices.

- **robodojo / SANA-Robot**: 34.31 Task progress score; sim · Policy; official-snapshot; board update 2026-12-17. Full success rate: 27.09%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2611.28943) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/SANA_Robot/README.md) · [Source 4](https://nvlabs.github.io/Sana/Robot/)

## ACE-Brain-0.7

[ACE-Brain-0.7: Learning Execution-Grounded Reasoning for Embodied Agents](https://arxiv.org/abs/2611.26519) · 2026-11-19 · Primary text reviewed for method and evaluation boundary.

Learns execution-grounded reasoning from questions about progress and outcomes across video prefixes.

**Interpretation limits.** Offline reasoning and spatial grounding scores do not establish an end-to-end control success rate.


[Source 1](https://arxiv.org/html/2611.26519) · [Source 2](https://github.com/DAXIAORobotics/ACE-Brain-0.7)

## MWA-Phoenix

[Phoenix: Learning Scene Structure Representations for Generalizable World-Action Models](https://arxiv.org/abs/2611.24938) · 2026-11-18 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Distills geometric and spatiotemporal knowledge from two teachers into DINOv3; a causal semantic VAE compresses scene structure for joint prediction with appearance latents and actions.

**Interpretation limits.** Approximately 39K effective hours are used for representation learning; WAM pretraining uses the robot subset, with separate post-training for each benchmark.

- **robodojo / MWA-Phoenix**: 41.61 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 30%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / MWA-Phoenix**: 79.48 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 86.54%, C2R 72.42%. Approximately 39K effective hours are used for representation learning; WAM pretraining uses the robot subset, with separate post-training for each benchmark. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2611.24938) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/MWA_Phoenix/README.md) · [Source 3](https://openphoenix-team.github.io/Phoenix-pages/)

## ResWAM

[ResWAM: Learning What Changes, Not What Stays, for World-Action Models](https://arxiv.org/abs/2611.19559) · 2026-11-14 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Learns future changes relative to the current observation in a frozen visual encoder's latent space, jointly with action flow matching to reduce the burden of modeling static backgrounds.

**Interpretation limits.** The authors report RoboDojo 13.41 Score / 9.40% SR, whereas this official snapshot shows 12.67 / 8.87; the sources must be distinguished. This note uses the abstract and official model page, without a full table-by-table paper audit.

- **robodojo / ResWAM**: 12.67 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 8.87%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2611.19559) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 3](https://github.com/OPTML-Group/ResWAM)

## Envisioning Agentic Robotics

[Envisioning Agentic Robotics: A New Era of Robotic Systems](https://arxiv.org/abs/2611.18359) · 2026-11-13 · Primary text reviewed for method and evaluation boundary.

Defines a role for foundation models and embodied harnesses in an agentic robotics architecture and research roadmap.

**Interpretation limits.** The roadmap discusses benchmarks and case studies but does not introduce a common experimental result across them.


[Source 1](https://arxiv.org/html/2611.18359) · [Source 2](https://grid-robotics-official.github.io/agentic-robotics-roadmap)

## ESI

[ESI: An Embodied Self-Improvement Flywheel for LLM-VLA Agents](https://arxiv.org/abs/2611.18176) · 2026-11-13 · Primary text reviewed for method and evaluation boundary.

Organizes deployment feedback into an embodied self-improvement loop for reasoning and reactive robot policies.

**Interpretation limits.** Pipeline and comparison results depend on the reported harness, training stages and evaluation configuration.


[Source 1](https://arxiv.org/html/2611.18176)

## X-Nav

[X-Nav Technical Report: Real-World Long-Horizon Indoor-to-Outdoor Navigation on a Humanoid Robot](https://arxiv.org/abs/2611.17598) · 2026-11-12 · The authors’ evaluation and methods were checked against the cited text.

Combines navigation goals, a skill interface, and obstacle avoidance for language-directed indoor-to-outdoor missions on a biped.

**Interpretation limits.** The reported long mission is on Lingxi X2. Target approach and low-level control also use lidar and odometry.


[Source 1](https://arxiv.org/html/2611.17598) · [Source 2](https://jingyu198.github.io/jingyu.github.io/x-nav/en/index.html)

## DexRemo

[DexRemo: A Force-Sensing Hand Platform and Task Suite for Contact-Rich Removal Manipulation](https://arxiv.org/abs/2611.15981) · 2026-11-11 · The authors’ evaluation and methods were checked against the cited text.

Introduces fingertip force sensing and a shared wrist-frame representation for nine physical removal and retrieval scenarios.

**Interpretation limits.** The protocol starts from a locally positioned hand and evaluates specified contact-rich removal tasks.


[Source 1](https://arxiv.org/html/2611.15981) · [Source 2](https://dexremo.github.io/)

## GR00T 2

[GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf) · 2026-11-09 · Methods and evaluation scope were checked against the report and official descriptions; results were not independently reproduced.

A single diffusion Transformer jointly denoises video and actions with small embodiment-specific action heads; Turbo uses compact representations and a smaller model for whole-body mobile manipulation.

**Interpretation limits.** The 40% result across 50 tasks is a zero-shot trial success rate, whereas 40/50 counts tasks with at least one success. The 95% five-demonstration result follows LoRA adaptation. The project still states Code Available in December.


[Source 1](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf) · [Source 2](https://research.nvidia.com/labs/gear/gr00t-2/) · [Source 3](https://blogs.nvidia.com/blog/robotics-simulation-advancements-corl/)

## LingBot-Touch

[Learning Heterogeneous Tactile Representation for General Dexterous Manipulation](https://arxiv.org/abs/2611.12806) · 2026-11-09 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Encodes piezoresistive, magnetic, and visuotactile sensors into shared tactile tokens, then integrates them with diffusion policies or VLAs for contact-rich manipulation.

**Interpretation limits.** Evaluate tactile-sensor coverage separately from policy adaptation; shared representations across sensors do not imply calibration-free transfer to new hardware.


[Source 1](https://arxiv.org/abs/2611.12806) · [Source 2](https://technology.robbyant.com/lingbot-touch)

## Meituan-Robotics-0

[Meituan-Robotics-0: A Vision-Language-Action Foundation Model for Desktop Manipulation](https://arxiv.org/abs/2611.08577) · 2026-11-05 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Discrete-action pretraining connects multimodal semantics to continuous flow-matching control; Rollback pairs replaced policy segments with human corrections for post-training.

**Interpretation limits.** The authors' RoboTwin experiments may differ from the official Clean50 snapshot; deployment videos include accelerated playback.

- **robodojo / Meituan-Robotics-0**: 21.68 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 15.73%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2611.08577)

## SLA

[SLA: Scaling Spatial-Language-Action Model via Continual Pre-training](https://arxiv.org/abs/2611.08373) · 2026-11-05 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Continues pretraining from pi0.5, using feature gating to aggregate visual layers for 3D-teacher alignment while retaining spatial supervision and probabilistic state dropout during post-training.

**Interpretation limits.** Auxiliary geometric modules are used only in training; inference retains the original VLA and does not require measured depth input.

- **robodojo / SLA-Preview**: 42.33 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 33.89%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / SLA**: 79.15 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 85.96%, C2R 72.34%. Auxiliary geometric modules are used only in training; inference retains the original VLA and does not require measured depth input. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2611.08373) · [Source 2](https://sla.github.io/)

## HumanWAM-Goal

[Open-HumanWAM: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models](https://arxiv.org/abs/2611.06817) · 2026-11-04 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Pairs 50,000 hours of egocentric data with hand-motion and language annotations; the Goal variant mixes human and robot data for visual-goal-conditioned joint world-action generation.

**Interpretation limits.** The leaderboard version uses external GPT Image2.5 goal images and task-level agent reference annotations at inference; paper scores of 92.70/84.60 and board scores of 92.66/86.50 are distinct records.

- **robotwin / HumanWAM-Goal**: 89.58 Mean success (%); cotrain · RGB · external goal; submitter-reported; board update 2026-12-02. C2C 92.66%, C2R 86.5%. The board configuration uses external goal images from GPT Image 2.5 at inference and task-specific agent-generated reference annotations. The paper's 92.70/84.60 and the board's 92.66/86.50 are separate records. [Original results](https://github.com/XPolicyLab/XPolicyLab/pull/232)

[Source 1](https://arxiv.org/abs/2611.06817) · [Source 2](https://dagroup-pku.github.io/open-humanwam/)

## PyRUA-REAL

[PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World](https://arxiv.org/abs/2611.06768) · 2026-11-04 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Uses physical exploration and program refinement to accumulate persistent memory and reusable skills, then deploys programs with reduced or absent online agent reasoning.

**Interpretation limits.** The paper reports 91.1% across eight real tasks and 84.4% across 42 simulated tasks. These are not the December official simulation Agent row. The model name does not make that row real-world.

- **robodojo / PyRUA-REAL**: 81.42 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-21. Full success rate: 76.75%. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2611.06768) · [Source 2](https://dagroup-pku.github.io/PyRUA-Lean/real/)

## Cosmos Simulation

[Interactive World Simulation with Cosmos for Physical AI](https://arxiv.org/abs/2611.06627) · 2026-11-04 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Supports both direct prediction of actions' visual consequences and observation generation from states maintained by an external physics simulator.

**Interpretation limits.** The report covers both driving and robotics; this catalog emphasizes navigation and manipulation. Visual interaction consistency does not establish accurate contact physics.


[Source 1](https://arxiv.org/abs/2611.06627) · [Source 2](https://research.nvidia.com/labs/cosmos-lab/cosmos-simulation/)

## Auriga

[Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation](https://arxiv.org/abs/2611.01112) · 2026-10-31 · Primary text reviewed for method and evaluation boundary.

Uses one robot execution interface to connect a persistent coding agent to trajectory preview, action and measured feedback.

**Interpretation limits.** Its frozen harness and three-seed RoboDojo simulation evaluation are distinct from official board snapshots.


[Source 1](https://arxiv.org/html/2611.01112) · [Source 2](https://auriga.stelledge.com/)

## RynnVLA-Latent

[RynnVLA-Latent: Scaling Robotic Manipulation Foundation Models with 3D-Grounded Latent Actions](https://arxiv.org/abs/2610.34356) · 2026-10-25 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Learns latent actions from 3D motion cues and camera-motion compensation, scaling the transfer of human-video pretraining to robot control.

**Interpretation limits.** Separate contributions from the action tokenizer, video-data scale, and post-training; retain LIBERO and LIBERO-Plus as distinct evaluations.


[Source 1](https://arxiv.org/abs/2610.34356) · [Source 2](https://github.com/alibaba-damo-academy/RynnVLA-Latent)

## WorldScape-R²SI

[R2SI: Recursive Robot Self-Improvement via a Bi-Level Agentic System with Agent–Model Co-Evolution](https://r2si.worldscape.io/report.pdf) · 2026-10-24 · The recursion agent changes both the harness and reactive model weights. The report names the exact WorldScape system.

Improves a robot agent by revising reusable skills and retraining a reactive controller from selected execution records.

**Interpretation limits.** The later Agent board aggregate excludes Open. Compare only scores produced under the same aggregation and simulation protocol.

- **robodojo / WorldScape-R²SI**: 45.93 Task progress score; sim · Agent; official-snapshot; board update 2026-12-09. Full success rate: 37.31%. The October report names the exact system and includes Open in Table 4 (46.58 progress, 39.35% full success). The December Agent board excludes Open (45.93 progress, 37.31% full success). [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://r2si.worldscape.io/report.pdf) · [Source 2](https://r2si.worldscape.io/)

## RynnUnify

[RynnUnify: Towards Unified Embodied Brain](https://arxiv.org/abs/2610.32965) · 2026-10-23 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Interleaved video-language reasoning connects spatial understanding to long-horizon visual planning, with extensions for agent decisions and world-action modeling.

**Interpretation limits.** World-action results cover selected RoboCasa composite tasks and three real-robot tasks, not the entire RoboCasa benchmark or general household evaluation.


[Source 1](https://arxiv.org/abs/2610.32965) · [Source 2](https://alibaba-damo-academy.github.io/RynnUnify.github.io/)

## Ψ-0.6

[Ψ-0.6: Adaptive Streams of Thought in a Unified Vision-Language World Model](https://arxiv.org/abs/2610.32177) · 2026-10-23 · World modeling and visual reasoning

Selects when to reason in text or visual streams for spatial prediction, counterfactuals, and video understanding.

**Interpretation limits.** Moving-pixel error excludes static regions. Question answering measures understanding rather than physical execution.


[Source 1](https://arxiv.org/html/2610.32177v2) · [Source 2](https://arxiv.org/abs/2610.32177)

## PhaseDiag

[Beyond Success Rate: Phase-Conditioned Diagnosis of Behavior Cloning Policies for Robotic Manipulation](https://arxiv.org/abs/2612.08042) · 2026-10-23 · Primary text reviewed for method and evaluation boundary.

Diagnoses behavior-cloning failures by measuring execution at distinct manipulation phases.

**Interpretation limits.** The diagnostic describes failure patterns under the examined demonstrations and policies.


[Source 1](https://arxiv.org/html/2612.08042)

## PICA-WAM

[PICA-WAM: Visual Perturbation Invariance via Cross-Appearance Self-Alignment in World Action Models](https://arxiv.org/abs/2610.26813) · 2026-10-19 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

An EMA teacher provides deep targets from original views while an online model aligns shallow action features from perturbed views, strengthening invariance to task-irrelevant appearance.

**Interpretation limits.** A training framework applicable to multiple WAMs. This board's adapter uses InternW0-Delta as its backbone; results from different backbones are not interchangeable.

- **robotwin / PICA-WAM**: 82.69 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 90.68%, C2R 74.7%. A training framework applicable to multiple WAMs. This board's adapter uses InternW0-Delta as its backbone; results from different backbones are not interchangeable. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2610.26813) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/PICA_WAM/README.md) · [Source 3](https://github.com/YudeZou/PICA-WAM-release)

## PrismWAM

[PrismWAM: Decoupling State Representations in World Action Models](https://arxiv.org/abs/2610.26564) · 2026-10-19 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Decouples semantic RGB planning, physical depth rollouts, and action decoding; future RGB is a training target, while inference jointly generates depth and actions.

**Interpretation limits.** This board configuration requires measured depth. The abstract's description of initial RGB observations does not establish an RGB-only input protocol.

- **robotwin / PrismWAM**: 70.57 Mean success (%); cotrain · RGB-D; official-snapshot; board update 2026-12-02. C2C 87.98%, C2R 53.16%. This board configuration requires measured depth. The abstract's description of initial RGB observations does not establish an RGB-only input protocol. [Original results](https://robotwin-platform.github.io/leaderboard)
- **robotwin / PrismWAM***: 83.67 Mean success (%); cotrain · RGB-D; official-snapshot; board update 2026-12-02. C2C 91.84%, C2R 75.5%. The 15B model and additional video pretraining differ from standard PrismWAM. Both use measured depth; preserve the meaning of the asterisk. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2610.26564) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/PrismWAM/README.md) · [Source 3](https://prism-wam.github.io/)

## ERIBench

[ERIBench: A Comprehensive Benchmark for Embodied Reference Interaction in Human-Robot Scenarios](https://arxiv.org/abs/2612.08034) · 2026-10-19 · Primary text reviewed for method and evaluation boundary.

Benchmarks how embodied models interpret multimodal referring expressions in human–robot scenes.

**Interpretation limits.** The benchmark measures semantic and geometric reference understanding under its annotated interaction scenarios.


[Source 1](https://arxiv.org/html/2612.08034)

## ACE-Brain-0.6

[ACE-Brain-0.6: Scaling Spatial Grounding for Physical Foundation Models](https://arxiv.org/abs/2610.27040) · 2026-10-19 · Primary text reviewed for method and evaluation boundary.

Constructs verifiable spatial grounding supervision at scale to improve a compact embodied reasoning model.

**Interpretation limits.** The seven public benchmarks and the team's separate robot-scene benchmark establish spatial grounding evidence.


[Source 1](https://arxiv.org/html/2610.27040) · [Source 2](https://github.com/DAXIAORobotics/ACE-Brain-0.6)

## LIBERO-Pro2.0

[LIBERO-Pro2.0: A Benchmark for Evaluating the Robustness of Embodied Foundation Models](https://arxiv.org/abs/2610.24587) · 2026-10-17 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Six robustness dimensions and 39,390 trajectories for robustness training. Separate static perturbations from runtime interventions and baseline from robustness-data training.

**Interpretation limits.** The paper evaluates 17 policies under a distinct protocol, not standard four-suite LIBERO.


[Source 1](https://arxiv.org/abs/2610.24587) · [Source 2](https://github.com/LIBERO-Pro-Team/LIBERO-Pro2.0)

## HexaShell

[HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World](https://arxiv.org/abs/2610.23479) · 2026-10-16 · Universal v3 method and results reviewed in the company report.

Exposes perception, motion and state tools through Python cells, connecting VLM reasoning with calibrated geometry and a common robot execution interface.

**Interpretation limits.** The v2 Preview and v3 Universal designs share one arXiv identity but differ materially. Preview paper aggregation includes five groups, unlike the official Agent average without Open. Keep version-specific report links and original board scores.

- **robodojo / HexaShell-Preview**: 51.98 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-09. Full success rate: 44.75%. Version-specific report: https://arxiv.org/abs/2610.23479v2. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / HexaShell**: 89.8 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-09. Full success rate: 87.52%. Version-specific report: https://arxiv.org/abs/2610.23479v3. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/html/2610.23479v3) · [Source 2](https://hexafuture.ai/blog/hexashell-universal/) · [Source 3](https://hexafuture.ai/blog/hexashell-universal/assets/HexaShell-Universal-20261104.pdf)

## EmbodiedEvo

[EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence](https://arxiv.org/abs/2610.18867) · 2026-10-13 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Converts interaction feedback into reusable code skills and diagnostic lessons, freezes the accumulated experience, and transfers it to fresh agents without changing model weights.

**Interpretation limits.** The paper reports 44.48 Score / 37.82% success; the December Agent snapshot reports 43.40 / 36.38 under a different aggregation. Do not confuse similarly named projects. The public repository had not selected a project-wide license when checked.

- **robodojo / EmbodiedEvo**: 43.4 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-09. Full success rate: 36.38%. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2610.18867) · [Source 2](https://lab.einsia.ai/embodiedevo/)

## Being-M0.7

[Being-M0.7: A Latent World-Action Model for Humanoid Robots](https://arxiv.org/abs/2610.11283) · 2026-10-08 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Learns visuomotor priors from mixed video, action, and paired human data; after intermediate robot training, a gated cross-attention action expert outputs whole-body commands.

**Interpretation limits.** Human actions are not directly executable joint commands; retain separate evaluation boundaries for SIMPLE and Unitree G1 real-robot tasks.


[Source 1](https://arxiv.org/abs/2610.11283) · [Source 2](https://research.beingbeyond.com/being-m07)

## VPP2

[Video Prediction Policy 2: Predict Better, Act Better](https://arxiv.org/abs/2610.10270) · 2026-10-07 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Jointly trains a pretrained video generator and an action branch, combining visual-future prediction with robot-action modeling.

**Interpretation limits.** Separate RoboDojo standard/randomized generalization, Open, and overall averages. A high standard-scene score does not establish that open-ended tasks are solved.

- **robodojo / VPP2**: 39.26 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 32.26%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / VPP2-Preview**: 31.4 Task progress score; sim · Policy; official-snapshot; board update 2026-12-17. Full success rate: 25.62%. Family reference only; not the exact checkpoint described in this paper. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2610.10270) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/VPP2/README.md) · [Source 4](https://github.com/roboterax/video-prediction-policy-2)

## NAVA-WAM

[Native Action-Prior Learning from Videos for World Action Models](https://arxiv.org/abs/2610.03391) · 2026-10-02 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Trains Action-DiT with structured cross-stream attention while freezing Video-DiT; post-training uses asymmetric attention and cached visual features, iteratively denoising actions only.

**Interpretation limits.** The 93.3% real-robot result covers only three tasks with five trials each. The 379.2 ms figure is per server call on one H100; 15.8 ms is normalized by executed actions and is not closed-loop call latency.


[Source 1](https://arxiv.org/abs/2610.03391) · [Source 2](https://zhaochongan.github.io/projects/NAVA-WAM/)

## ProWAM

[World Action Modeling with Progressive Visual Planning](https://arxiv.org/abs/2610.02508) · 2026-10-01 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Pretrains subgoal prediction on action-free videos, then jointly trains actions; one video-backbone pass caches subgoal features, so closed-loop replanning requires only lightweight action denoising.

**Interpretation limits.** LIBERO-Plus 85.8%, randomized RoboTwin 75.7%, and real-world novel-environment 70% use different protocols; the RoboTwin clean score of 85.8% must not be labeled randomized.


[Source 1](https://arxiv.org/abs/2610.02508) · [Source 2](https://sii-ferenas.github.io/ProWAM-page/)

## ViGAR

[Rethinking World-Action Model for Compositional and In-Context Robotic Manipulation](https://arxiv.org/abs/2610.02368) · 2026-10-01 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Separates visual-subgoal planning from execution; the executor jointly generates future visual trajectories and actions conditioned on each subgoal.

**Interpretation limits.** Real-world experiments cover a limited set of compositional and in-context tasks. A goal-image-conditioned model does not establish general success on open-ended language tasks.

- **robotwin / ViGAR**: 74.51 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 82%, C2R 67.02%. Real-world experiments cover a limited set of compositional and in-context tasks. A goal-image-conditioned model does not establish general success on open-ended language tasks. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2610.02368) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/ViGAR/README.md) · [Source 3](https://github.com/DAGroup-PKU/ViGAR)

## UniWAM

[UniWAM: Unified World-Action Model](https://arxiv.org/abs/2610.02054) · 2026-10-01 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Jointly models physical reasoning, world generation, and action prediction using VQA, human egocentric, and robot supervision, with historical actions initializing flow matching.

**Interpretation limits.** Distinguish model pretraining from board-specific post-training. The paper's first release is later than the initial board entry.

- **robotwin / UniWAM**: 71.34 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 75.12%, C2R 67.56%. Distinguish model pretraining from board-specific post-training. The paper's first release is later than the initial board entry. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2610.02054) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/UniWAM/README.md) · [Source 3](https://github.com/UniWAM/UniWAM)

## PyRUA-Lean

[Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens](https://arxiv.org/abs/2610.01939) · 2026-10-01 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Composes robot primitives and optional VLA policies in executable Python cells, with local checks, retries and requested observations.

**Interpretation limits.** The reported 65% token saving applies to jointly solved instances in a matched comparison. Paper evaluations and the current Agent-without-Open board row are separate observations.

- **robodojo / PyRUA-Lean**: 53.94 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-21. Full success rate: 48.37%. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2610.01939) · [Source 2](https://dagroup-pku.github.io/PyRUA-Lean/)

## EWAM

[EWAM: Emergent Depth-Wise Specialization in a Unified Embodied Model -- From Semantic Understanding through Visual Foresight to Action](https://arxiv.org/abs/2609.39973) · 2026-09-30 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Asymmetric joint attention lets action tokens read semantic, current/future visual, and action information at different depths; specialization emerges without hierarchical labels.

**Interpretation limits.** Depth-wise refers to network depth, not depth-sensor input. Distinguish the robot-data and human-video pretraining regimes.

- **robodojo / EWAM**: 15.2 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 9.37%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / EWAM**: 77.12 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 82.16%, C2R 72.08%. Depth-wise refers to network depth, not depth-sensor input. Distinguish the robot-data and human-video pretraining regimes. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2609.39973) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/EWAM/README.md) · [Source 3](https://github.com/Wanghao00pro/EWAM)

## GroundingPI

[GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601) · 2026-09-30 · Perception and downstream transfer

Trains a spatial grounding model with explicit visual primitives and tests its transfer to driving and robot manipulation.

**Interpretation limits.** Grounding metrics and control success have different endpoints. Transfer depends on the downstream task and training mix.


[Source 1](https://arxiv.org/html/2609.39601v4) · [Source 2](https://arxiv.org/abs/2609.39601)

## Discrete Forcing

[Discrete Forcing: Infusing Discrete Guidance into Continuous Denoising for Few-Step Action Experts](https://arxiv.org/abs/2609.39526) · 2026-09-30 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Predicts a discrete coarse action structure before continuous refinement; both branches share a DiT and each performs one forward pass.

**Interpretation limits.** Fewer inference steps do not guarantee the same latency benefit on every platform. Randomized-scene performance remains substantially below clean-scene performance on this board.

- **robotwin / Discrete Forcing**: 35.26 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 59.32%, C2R 11.2%. Fewer inference steps do not guarantee the same latency benefit on every platform. Randomized-scene performance remains substantially below clean-scene performance on this board. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2609.39526) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/Discrete_Forcing/README.md) · [Source 3](https://discrete-forcing.github.io/index.html)

## Code as Policy Great Again

[Make Code as Policy Great Again: Frontier Agents Write, Call, and Evolve Robot Tools](https://arxiv.org/abs/2609.39018) · 2026-09-30 · Tables 1 to 3, tool access, program execution and costs.

Studies how frontier agents write, reuse, and revise executable robot tools from rollout feedback.

**Interpretation limits.** Success and execution cost depend on the tools and task interface. A transfer variant changes how objects are placed.


[Source 1](https://arxiv.org/html/2609.39018) · [Source 2](https://arxiv.org/abs/2609.39018)

## InternW0-Δ

[InternW0-$Δ$: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data](https://arxiv.org/abs/2609.31394) · 2026-09-25 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Integrates video, semantic, and 4D geometric priors into action learning through MoT, using future supervision during training to form action-ready latent representations.

**Interpretation limits.** Geometric teachers and future supervision are used during training; deployment does not require generating future video at every step.

- **robodojo / InternW0-Δ**: 30.77 Task progress score; sim · Policy; official-snapshot; board update 2026-12-17. Full success rate: 23.91%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / InternW0-Δ**: 38.9 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 31.7%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)

[Source 1](https://arxiv.org/abs/2609.31394)

## EmbodiedSWE

[EmbodiedSWE: Coding Agents for Long Horizon Dexterous Robotics](https://arxiv.org/abs/2609.27308) · 2026-09-23 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Coding agents write, execute, and debug programs for long-horizon dexterous tasks in simulation; verified solutions are expanded into policy-training demonstrations.

**Interpretation limits.** The approach may depend on task instances and substantial interaction budgets; real-world transfer examples have limited coverage, so costs and success rates should be reported together.


[Source 1](https://arxiv.org/abs/2609.27308) · [Source 2](https://embodiedswe.github.io/)

## PatchWAM

[An Action Is Worth One Patch: Unified World-Action Modeling with PatchWAM](https://arxiv.org/abs/2609.25961) · 2026-09-22 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Maps continuous actions into visual patches through a fixed mapping, using one generative backbone to jointly predict actions and futures without a separate action expert.

**Interpretation limits.** The formal paper is titled PatchWAM; its arXiv identifier must not be assigned to Awomo. Full-data experiments include augmented demonstrations.

- **robotwin / PatchWAM**: 79.14 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 91.56%, C2R 66.72%. The adapter originally marked the technical report as forthcoming and arXiv as unavailable. The correspondence between the board's PatchWAM and the Lite checkpoint still needs verification. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2609.25961)

## MachEmbodied-U0

[MachEmbodied-U0: Unified Understanding and Generation Model for Embodied Intelligence](https://arxiv.org/abs/2609.25627) · 2026-09-22 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

An understanding expert guides joint visual-dynamics and action generation through subtasks and interaction locations, with multirate positional encoding aligning different frequencies.

**Interpretation limits.** RGB, depth, normals, and optical-flow supervision vary with data availability; benchmark inputs are not necessarily identical.

- **robodojo / MachEmbodied-U0**: 17.78 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 11.51%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2609.25627)

## ME-Brain-1.0

[ME-Brain-1.0: Memory, Cognition and Action for Evolving Embodied Intelligence](https://arxiv.org/abs/2609.24271) · 2026-09-21 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines hierarchical memory, a cognitive core, and event-driven action/world prediction, using experience updates for continued improvement.

**Interpretation limits.** The public implementation mainly covers action-model training and inference. The planned full cognitive/robotic system must not be described as entirely open source.

- **robodojo / ME-Brain-1.0**: 21.67 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 15.99%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2609.24271) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/ME_Brain_1/README.md) · [Source 4](https://github.com/MachEmbodied/Focus-VLWA)

## ME-Dex-1.0

[ME-Dex 1.0: Bringing Heterogeneous Tactile Sensing into World Action Modeling](https://arxiv.org/abs/2609.21449) · 2026-09-18 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Video, tactile, and action experts use joint flow matching within a MoT; a canonical hand model and tactile encoder accommodate heterogeneous sensors.

**Interpretation limits.** Clean50 training includes additional tactile replay. Board inference has no measured tactile input: values are zeroed while retaining the sensor mask. New upstream AE/VAE results of 80.4/82.5 must not overwrite the official 78.85.

- **robotwin / ME-Dex-1.0**: 78.85 Mean success (%); cotrain · RGB · tactile replay; official-snapshot; board update 2026-12-02. C2C 89.58%, C2R 68.12%. Clean50 training includes additional tactile replay. Board inference has no measured tactile input: values are zeroed while retaining the sensor mask. New upstream AE/VAE results of 80.4/82.5 must not overwrite the official 78.85. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2609.21449) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/ME_Dex_1_0/README.md) · [Source 3](https://github.com/MachEmbodied/ME-Dex-1.0)

## Agent-as-Policy

[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541) · 2026-09-11 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Places visual interpretation, planning, program generation and feedback adaptation inside a general coding agent's robot-control loop.

**Interpretation limits.** Paper identity is resolved; exact deployment configuration and the official Agent exception flag still matter. Current arXiv authorship is used rather than older secondary lists.

- **robodojo / Agent-as-Policy**: 63.46 Task progress score; sim · Agent · official exception; official-snapshot; board update 2026-12-09. Full success rate: 54.42%. Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2609.12541)

## OpenWAM-α

[OpenWAM: An Open, Modular Exploration Towards Systematic World-Action Model Pretraining](https://arxiv.org/abs/2609.07398) · 2026-09-07 · Revised Tables 1 to 4 on visual encoders, action conditioning, architecture and pretraining.

A modular world-action pretraining approach with public models and training implementations for comparing video/action modeling designs.

**Interpretation limits.** The alpha model corresponds to the framework paper; shared naming does not justify substituting results from later versions.

- **robodojo / OpenWAM-α**: 17.18 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 11.92%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / OpenWAM-α**: 37.6 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 24.4%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)

[Source 1](https://arxiv.org/pdf/2609.07398) · [Source 2](https://arxiv.org/abs/2609.07398) · [Source 3](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 4](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/OpenWAM/README.md) · [Source 5](https://github.com/OpenWAM-Official/OpenWAM)

## SimpleMemVLA

[SimpleMemVLA: A Simple but Effective Native-Video Memory for Vision-Language-Action Models](https://arxiv.org/abs/2609.05533) · 2026-09-02 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Retains timestamped video history directly as VLM context, conditions the action head on subtask hidden states, and prefills shared history for adjacent decisions during execution.

**Interpretation limits.** Full history adds context and memory costs, and speed depends on cache reuse; action frequency alone is insufficient to compare inference latency.

- **robodojo / SimpleMemVLA**: 12.58 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 9.27%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2609.05533)

## PredVLA

[PredVLA: Predictive Sensorimotor Modeling for Sub-Million-Parameter Robot Manipulation](https://arxiv.org/abs/2608.26673) · 2026-08-27 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses hierarchical recursive predictive coding to update latent states online from prediction errors, enabling language-conditioned manipulation with few trainable parameters.

**Interpretation limits.** 0.68M refers to trainable parameters, excluding the frozen frontend. Keep the three-suite mean of 86.9 and four-suite mean of 75.4 separate.

- **libero / PredVLA**: 75.35 Success (%); Primary · PredVLA; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Fourteen independently trained seeds; 675,732 trainable parameters excluding frozen frontend, no robot-data pretraining. Four-suite mean 75.35 differs from the three-suite mean 86.94; retain seed variability. [Original results](https://arxiv.org/html/2608.26673)

[Source 1](https://arxiv.org/abs/2608.26673)

## τ0-VLA

[$τ_0$-VLA: a Hierarchical Robot Foundation Model with World-Model-Guided Test-Time Computation](https://arxiv.org/abs/2608.16885) · 2026-08-17 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

A high-level module generates subtasks from execution memory and searches world-model candidates for difficult decisions; a low-level module executes actions, allowing inference compute to scale with difficulty.

**Interpretation limits.** More search adds latency; record improvements in subtask prediction separately from closed-loop task success.


[Source 1](https://arxiv.org/abs/2608.16885) · [Source 2](https://tau0-vla.github.io/)

## GigaBrain-0.7

[GigaBrain-0.7: Scaling Embodied Foundation Models to Emergent Capabilities with a Three-System Architecture](https://arxiv.org/abs/2608.15875) · 2026-08-16 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Unifies understanding, prediction, and action in three systems, jointly aligned in one stage using over 37,000 hours of heterogeneous embodied data.

**Interpretation limits.** Pretraining budgets differ across models; official-board results are not zero-shot evaluations.

- **robotwin / GigaBrain-0.7**: 67.36 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 66.8%, C2R 67.92%. Pretraining budgets differ across models; official-board results are not zero-shot evaluations. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2608.15875) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/GigaBrain_0_7/README.md) · [Source 3](https://github.com/open-gigaai/giga-brain-0)

## G0.5

[G0.5: One Autoregressive Stream for Robot Reasoning and Action](https://arxiv.org/abs/2608.11739) · 2026-08-12 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses a shared autoregressive decoder for reasoning and action tokens, combining a cross-embodiment action vocabulary, native chain-of-thought, and visual history.

**Interpretation limits.** An unspecified GalaxeaVLA version on RoboTwin cannot automatically be mapped to G0.5.

- **robodojo / GalaxeaVLA (G0.5)**: 20.23 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 14.88%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2608.11739)

## 4D-WAM

[4D-WAM: Infusing Spatiotemporal Awareness into World Action Models through Trajectory Fields](https://arxiv.org/abs/2608.08023) · 2026-08-08 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Injects spatiotemporal knowledge from 3D trajectory fields into WAM features through adjacent-frame motion alignment and final-destination alignment.

**Interpretation limits.** Do not confuse this work with the similarly named autonomous-driving paper 2608.10107. This method uses alignment during training.

- **robotwin / 4D-WAM**: 61.65 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 81.5%, C2R 41.8%. Do not confuse this work with the similarly named autonomous-driving paper 2608.10107. This method uses alignment during training. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2608.08023)

## Faster-WAM

[Faster-WAM: Do World Action Models Need Deep Action Modules?](https://arxiv.org/abs/2608.02365) · 2026-08-03 · Tables 1 to 3 cover LIBERO, RoboTwin and LIBERO-Plus without embodied pretraining.

Reduce action-model depth in a video-conditioned policy to speed up inference while preserving task success.

**Interpretation limits.** Most computation stays in the video backbone. The lightweight action expert alone does not determine policy latency.

- **libero / Faster-WAM**: 98.3 Success (%); Primary · No embodied pretraining; primary-table-checked; paper date 2026-08-03. Checked Table 1. Version 3, lightweight action expert with video backbone. [Original results](https://arxiv.org/html/2608.02365v3)
- **robotwin / Faster-WAM**: 90.5 Success (%); Primary · No embodied pretraining; primary-table-checked; paper date 2026-08-03. Checked Table 2. Version 3, separate Clean and Randomized evaluation. [Original results](https://arxiv.org/html/2608.02365v3)
- **libero-plus / Faster-WAM**: 78.3 Success (%); Primary · No embodied pretraining; primary-table-checked; paper date 2026-08-03. Checked Table 3. Version 3, average over three evaluation runs. [Original results](https://arxiv.org/html/2608.02365v3)

[Source 1](https://arxiv.org/html/2608.02365v3) · [Source 2](https://arxiv.org/abs/2608.02365)

## Gemini Robotics 2 Safety

[Gemini Robotics 2: Safety Evaluations](https://storage.googleapis.com/deepmind-media/gemini-robotics/Gemini-Robotics-2-Safety.pdf) · 2026-07-29 · Methods and evaluation scope were checked against the report and official descriptions; results were not independently reproduced.

Introduces ASIMOV-Agentic with offline single-step evaluation, multiround VLA-tool simulation, and stopping-behavior evaluation on the Apollo2 humanoid.

**Interpretation limits.** The report explicitly focuses on high-level semantic safety and orchestration, not low-level functional-safety hardware, redundancy, or real-time guarantees; it is neither a complete architecture report nor safety certification.


[Source 1](https://storage.googleapis.com/deepmind-media/gemini-robotics/Gemini-Robotics-2-Safety.pdf) · [Source 2](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/)

## HumanCLAW

[HumanCLAW: Can Vision-Language Models Act Through a Body?](https://arxiv.org/abs/2607.27180) · 2026-07-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Converts atomic skill commands into subsecond continuous whole-body actions; 1,218 egocentric long-horizon search-navigation-interaction episodes cover 41 indoor scenes.

**Interpretation limits.** The best result of 16.8% across nine VLMs belongs to this simulation protocol. Low-level execution errors are deliberately separated, so it does not measure end-to-end real-robot reliability.


[Source 1](https://arxiv.org/abs/2607.27180) · [Source 2](https://arxiv.org/html/2607.27180v2) · [Source 3](https://human-claw.github.io)

## KinRT

[Route by Kinematics, Act by Observation: Kinematics-Supervised Expert Routing in MoE-Augmented VLA](https://arxiv.org/abs/2607.26807) · 2026-07-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses kinematic information for expert routing and current visual observations for action prediction.

**Interpretation limits.** The adapter's limited-task or dual-configuration experiments are not equivalent to a complete 35-task evaluation.

- **robodojo / KinRT**: 13.02 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 8.8%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2607.26807) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/KinRT/README.md) · [Source 4](https://github.com/gleeacast/KinRT)

## WorldScape Policy 2.0

[WorldScape Policy 2.0: Empowering Steerable World Action Modeling with Reasoning-Augmented Memory and In-Context Learning](https://arxiv.org/abs/2607.18840) · 2026-07-21 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines causal short-term visual memory with event-level long-term memory for retrieval-augmented planning; ManipEvent-5M supports text, goal-image, and video-context control.

**Interpretation limits.** Autonomous and interactive visual-goal modes require separate comparisons; this model has version updates.

- **robotwin / WorldScape Policy 2.0**: 61.71 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 84.92%, C2R 38.5%. Autonomous and interactive visual-goal modes require separate comparisons; this model has version updates. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2607.18840) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/WorldScape_Policy_2/README.md) · [Source 3](https://manifoldai-research.github.io/WorldScape-Policy/)

## RynnBrain 1.1

[RynnBrain 1.1: Towards More Capable and Generalizable Embodied Foundation Model](https://arxiv.org/abs/2607.17977) · 2026-07-20 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Adds contact-point prediction, 3D grounding, and cross-embodiment action masks to connect embodied understanding with executable actions.

**Interpretation limits.** The 122B-A10B and smaller models have different native capability configurations; VLM and VLA evaluations must remain separate.


[Source 1](https://arxiv.org/abs/2607.17977) · [Source 2](https://github.com/alibaba-damo-academy/RynnBrain)

## Xiaomi-Robotics-1

[Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories](https://arxiv.org/abs/2607.15330) · 2026-07-16 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Scales real-robot trajectories beyond 100,000 hours to study how data growth affects VLA policy performance and generalization.

**Interpretation limits.** Check pretraining coverage, downstream adaptation volume, and actual control frequency together; data hours alone do not establish capability.

- **robodojo / Xiaomi-Robotics-1**: 20.07 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 13.93%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2607.15330) · [Source 2](https://robotics.xiaomi.com/xiaomi-robotics-1.html)

## RoboTTT

[RoboTTT: Context Scaling for Robot Policies](https://arxiv.org/abs/2607.15275) · 2026-07-16 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines recurrent fast-weight states with sequence action forcing and truncated backpropagation to explore video-demonstration in-context imitation and online policy improvement.

**Interpretation limits.** The 87% figure is a relative performance improvement over a single-step-context baseline, not an absolute success rate; long-horizon assembly conclusions apply to the authors' tasks and trial counts.


[Source 1](https://arxiv.org/abs/2607.15275) · [Source 2](https://research.nvidia.com/labs/gear/robottt/)

## Hy-Embodied-VLM 1.0

[Hy-Embodied-VLM-1.0: Efficient Physical-World Agents](https://arxiv.org/abs/2607.12894) · 2026-07-14 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Organizes embodied reasoning around state understanding, action transitions, and sequential decisions for physical-world agents.

**Interpretation limits.** Separate VLM reasoning from low-level action execution; improved static question answering does not demonstrate better closed-loop success.


[Source 1](https://arxiv.org/abs/2607.12894) · [Source 2](https://github.com/Tencent-Hunyuan/HY-Embodied)

## Xiaomi-Robotics-U0

[Xiaomi-Robotics-U0: Unified Embodied Synthesis with World Foundation Model](https://arxiv.org/abs/2607.11643) · 2026-07-13 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Synthesizes robot scenarios with a unified multimodal world model, emphasizing multiview consistency, geometry, and embodiment constraints.

**Interpretation limits.** Synthesis quality and benefits to policy training are separate evidence levels; this model is not itself a closed-loop action policy.


[Source 1](https://arxiv.org/abs/2607.11643) · [Source 2](https://robotics.xiaomi.com/xiaomi-robotics-u0.html)

## FlowDAgger

[FlowDAgger: Human-in-the-Loop Adaptation of Generative Robot Policies in Latent Space](https://arxiv.org/abs/2607.08877) · 2026-07-09 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Solves action inversion through reverse-time integration and local optimization; a latent policy regresses noise targets to guide flow-matching or diffusion policies.

**Interpretation limits.** Uses limited-intervention protocols in simulation and on single-arm and bimanual robots. Timely human correction is required, and capability-retention conclusions are limited to the tested held-out tasks.


[Source 1](https://arxiv.org/abs/2607.08877) · [Source 2](https://microsoft.github.io/FlowDAgger/) · [Source 3](https://github.com/microsoft/FlowDAgger)

## LingBot-VA 2.0

[Native Video-Action Pretraining for Generalizable Robot Control](https://arxiv.org/abs/2607.08639) · 2026-07-09 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Trains a causal video-action model from scratch with a semantic action tokenizer, sparse MoE, and asynchronous foresight, regrounding predictions in the latest observations.

**Interpretation limits.** In-context demonstrations and prior task-specific post-training do not establish training-free capability on new tasks; record inference-serving and action-execution frequencies separately.


[Source 1](https://arxiv.org/abs/2607.08639) · [Source 2](https://technology.robbyant.com/lingbot-va-v2)

## LingBot-Video

[Scaling Mixture-of-Experts Video Pretraining for Embodied Intelligence](https://arxiv.org/abs/2607.07675) · 2026-07-08 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines a sparse MoE video backbone, robot-oriented data curation, and physical-reasoning rewards to adapt generative pretraining to embodied tasks.

**Interpretation limits.** Video-foundation-model generation metrics cannot substitute for downstream control success; adaptation benefits require separate evaluation.


[Source 1](https://arxiv.org/abs/2607.07675) · [Source 2](https://technology.robbyant.com/lingbot-video)

## LingBot-World 2.0

[Infinite Worlds with Versatile Interactions](https://arxiv.org/abs/2607.07534) · 2026-07-08 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses causal pretraining and distillation to extend interaction duration and improve responsiveness, with agents coordinating character behavior and environmental elements.

**Interpretation limits.** Interaction in an open-ended visual world differs from the executable action space of a real robot.


[Source 1](https://arxiv.org/abs/2607.07534) · [Source 2](https://technology.robbyant.com/lingbot-world-v2)

## LingBot-VLA 2.0

[From Foundation to Application: Improving VLA Models in Practice](https://arxiv.org/abs/2607.06403) · 2026-07-07 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Expands robot and human-video training, adds head, waist, base, and dexterous-hand action dimensions, and uses future semantics and depth as auxiliary dynamics supervision.

**Interpretation limits.** Distinguish GM-100 evaluation subsets and generalist settings from previous versions; more action degrees of freedom do not establish zero-shot cross-embodiment transfer.


[Source 1](https://arxiv.org/abs/2607.06403) · [Source 2](https://technology.robbyant.com/lingbot-vla-v2)

## LingBot-Vision

[Vision Pretraining for Dense Spatial Perception](https://arxiv.org/abs/2607.05247) · 2026-07-06 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Learns dense spatial visual tokens through self-supervised boundary modeling, preserving geometric detail for depth, segmentation, and related tasks.

**Interpretation limits.** Released visual backbones and downstream task heads are different artifacts; inspect task adaptations and weights separately.


[Source 1](https://arxiv.org/abs/2607.05247) · [Source 2](https://technology.robbyant.com/lingbot-vision)

## InternVLA-A1.5

[InternVLA-A1.5: Unifying Understanding, Latent Foresight, and Action for Compositional Generalization](https://arxiv.org/abs/2607.04988) · 2026-07-06 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Jointly trains understanding, latent foresight, and action, distilling predictive knowledge from a video teacher and removing the video branch at inference.

**Interpretation limits.** Teacher distillation differs from online video generation. Training-time video supervision must not be described as a video rollout at every deployed step.

- **robodojo / InternVLA-A1.5**: 11.15 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 7.14%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2607.04988) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/InternVLA_A1_5/README.md) · [Source 4](https://github.com/InternRobotics/InternVLA-A-series)

## RoboDojo

[RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies](https://arxiv.org/abs/2607.04434) · 2026-07-05 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Unifies simulation and real-robot evaluation across generalization, precision, long-horizon tasks, memory, and open vocabulary, with a shared policy interface.

**Interpretation limits.** Keep simulation, real-world, Agent tracks, and aggregation methods separate; leaderboard snapshots and original-paper experiments have different dates.


[Source 1](https://arxiv.org/abs/2607.04434) · [Source 2](https://robodojo-benchmark.com/)

## ABot-M0.5

[ABot-M0.5: Unified Mobility-and-Manipulation World Action Model](https://arxiv.org/abs/2607.00678) · 2026-07-01 · Based on the original abstract and official technical-report announcement; not independently reproduced.

Uses intermediate latent actions to align local visual transitions, a two-level MoT to separate base and arm control, and dream-forcing to train inverse dynamics on model-predicted videos.

**Interpretation limits.** Align locomotion and manipulation subspaces as well as training and inference distributions. Full-data author results cannot replace the earlier ABot-M0's Clean50 leaderboard scores.


[Source 1](https://arxiv.org/abs/2607.00678) · [Source 2](https://github.com/amap-cvlab/ABot-Manipulation)

## Behavior Prompting Policy

[What Enables In-Context Behavior Prompting for Manipulation?](https://arxiv.org/abs/2606.30457) · 2026-06-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses action-labeled robot demonstrations as context prompts, studying how task diversity and fine-grained examples affect adaptation to new tasks.

**Interpretation limits.** With insufficient task diversity, prompting may underperform language conditioning; LIBERO-90 training differs from the standard four-suite setting.

- **libero / Behavior Prompting Policy (BPP)**: 97.48 Success (%); Primary · BPP; primary-table-checked; index snapshot 2026-11-30. Appendix C Table 1 reports Spatial=97.40, not the community 98.93. The curated row is corrected; the original community values remain in communityReported and the immutable source snapshot. The paper aggregate is 97.48. [Original results](https://arxiv.org/html/2606.30457v2)

[Source 1](https://arxiv.org/abs/2606.30457)

## EventVLA

[EventVLA: Event-Driven Visual Evidence Memory for Long-Horizon Vision-Language-Action Policies](https://arxiv.org/abs/2606.20092) · 2026-06-18 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Builds sparse evidence memory using foundational visual anchors and future-keyframe probabilities, preserving task cues that may later become occluded.

**Interpretation limits.** RoboTwin-MeM memory tasks differ from the standard 50-task benchmark.

- **robodojo / EventVLA**: 4.97 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 2.81%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / EventVLA**: 40.66 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 65.58%, C2R 15.74%. RoboTwin-MeM memory tasks differ from the standard 50-task benchmark. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2606.20092) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/EventVLA/README.md) · [Source 3](https://ganlin-yang.github.io/EventVLA.github.io/)

## ImageWAM

[ImageWAM: Do World Action Models Really Need Video Generation, or Just Image Editing?](https://arxiv.org/abs/2606.19531) · 2026-06-17 · Revised evaluation and Table 3, image editing for action prediction and separate LIBERO-Plus perturbations.

Extracts current-to-target transformation features from an image-editing backbone's KV cache to condition a flow-matching action expert, without decoding the target image at inference.

**Interpretation limits.** The paper's main RoboTwin results include randomized training data and cannot be compared directly with the clean-demonstration-only official board. LIBERO-Plus remains separate from original LIBERO.

- **libero / ImageWAM**: 98.4 Success (%); Primary · ImageWAM; primary-table-checked; index snapshot 2026-11-30. The paper's main RoboTwin results include randomized training data and cannot be compared directly with the clean-demonstration-only official board. LIBERO-Plus remains separate from original LIBERO. [Original results](https://arxiv.org/html/2606.19531#S4.T2)

[Source 1](https://arxiv.org/html/2606.19531) · [Source 2](https://arxiv.org/abs/2606.19531)

## Qwen-RobotNav

[Qwen-RobotNav Technical Report: A Scalable Navigation Model Designed for an Agentic Navigation System](https://arxiv.org/abs/2606.18112) · 2026-06-16 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Exposes task modes, visual-history settings, and camera budgets to a higher-level agent, using a shared navigation backbone for instruction following, object search, and tracking.

**Interpretation limits.** Parameterized observation policies and high-level planners jointly affect results; navigation success and manipulation success are different metrics.


[Source 1](https://arxiv.org/abs/2606.18112) · [Source 2](https://github.com/QwenLM/Qwen-RobotNav)

## Qwen-RobotManip

[Qwen-RobotManip Technical Report: Alignment Unlocks Scale for Robotic Manipulation Foundation Models](https://arxiv.org/abs/2606.17846) · 2026-06-16 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Aligns representations, motion, and behavior, combining public robot data with human hand-video synthesis into multi-embodiment trajectories suitable for joint training.

**Interpretation limits.** The report emphasizes OOD generalization. Public reports and demonstrations do not imply complete weight releases, and author-reported OOD scores cannot replace official leaderboard results.


[Source 1](https://arxiv.org/abs/2606.17846) · [Source 2](https://github.com/QwenLM/Qwen-RobotManip)

## Qwen-RobotWorld

[Qwen-RobotWorld Technical Report: Unifying Embodied World Modeling through Language-Conditioned Video Generation](https://arxiv.org/abs/2606.17030) · 2026-06-15 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses language as an action interface and a two-stream diffusion backbone to couple vision-language semantics with video latents for embodied future generation.

**Interpretation limits.** Generative-model leaderboard scores are not control scores; policy training, virtual evaluation, and planning applications require separate validation.


[Source 1](https://arxiv.org/abs/2606.17030) · [Source 2](https://qwen.ai/blog?id=qwen-robotworld)

## Kairos 3.1

[Kairos: A Regret-Aware Native World-Action Model Stack for Physical AI](https://arxiv.org/abs/2606.16533) · 2026-06-15 · Primary text reviewed for method and evaluation boundary.

Shares a cross-embodiment world-action architecture for predicting video and robot control from aligned observations and actions.

**Interpretation limits.** Video-only and action-capable checkpoints have separate scopes and deployment recipes.


[Source 1](https://arxiv.org/html/2606.16533) · [Source 2](https://github.com/DAXIAORobotics/kairos)

## Hy-Embodied-0.5-VLA

[Hy-Embodied-0.5-VLA: From Vision-Language-Action Models to a Real-World Robot Learning Stack](https://arxiv.org/abs/2606.14409) · 2026-06-12 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Places VLA policies within a complete robot-learning workflow covering data collection, training, memory, and physical deployment.

**Interpretation limits.** UMI data and deployment-stack settings affect results; model names cannot substitute for execution-frequency and input specifications.

- **robodojo / Hy-Embodied-0.5-VLA**: 13.07 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 8.8%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2606.14409) · [Source 2](https://github.com/Tencent-Hunyuan/Hy-Embodied-0.5-VLA)

## AHA-WAM

[AHA-WAM: Asynchronous Horizon-Adaptive World-Action Modeling with Observation-Guided Context Routing](https://arxiv.org/abs/2606.09811) · 2026-06-08 · Revised Table 1, 50 RoboTwin 2.0 tasks and asynchronous control timing.

A low-frequency video planner maintains rolling KV memory while a high-frequency action DiT queries context; offset training and observation-guided routing support asynchronous execution.

**Interpretation limits.** Revised Table 1 reports 93.40% clean and 92.20% randomized. The separate official Clean50 entry has 64.32% clean and 3.2% randomized.

- **robodojo / AHA-WAM**: 4.82 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 2.39%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / AHA-WAM**: 33.76 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 64.32%, C2R 3.2%. Revised Table 1 reports 93.40% clean and 92.20% randomized. The separate official Clean50 entry has 64.32% clean and 3.2% randomized. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/pdf/2606.09811) · [Source 2](https://arxiv.org/abs/2606.09811) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/AHA_WAM/README.md) · [Source 4](https://github.com/serene-sivy/AHA-WAM)

## C³ache

[C³ache: Accelerating World Action Models with Cross Inference Chunk Cache](https://arxiv.org/abs/2606.08962) · 2026-06-08 · Method and evaluation sections or original results tables

Reuses denoising residuals from earlier action chunks without retraining. The cache schedule controls how often the model recomputes features as a rollout progresses.

**Interpretation limits.** The reported speedups depend on the backbone and refresh schedule. The main Fast-WAM experiments skip future prediction at action inference. The RoboTwin experiment uses 20 episodes per task and setting.

- **libero / C³ache · Fast-WAM**: 97.45 Success (%); Primary · Residual reuse · 7 cached steps, refresh 0; primary-table-checked; paper date 2026-06-08. Checked Section 4.1 and Table 1. The [0,6] configuration reports 2.10 times baseline speed. The uncached baseline scores 96.90%. Other refresh settings are separate ablations. [Original results](https://arxiv.org/html/2606.08962)

[Source 1](https://arxiv.org/html/2606.08962) · [Source 2](https://arxiv.org/abs/2606.08962)

## SIMPLE

[SIMPLE: Simulation-Based Policy Learning and Evaluation for Humanoid Loco-manipulation](https://arxiv.org/abs/2606.08278) · 2026-06-06 · Section 3 and Tables 1 to 4 cover MuJoCo dynamics, Isaac Sim rendering, data generation and single-task evaluation.

Combines contact simulation and photorealistic rendering to evaluate humanoid locomotion and manipulation. Motion planning and teleoperation provide alternative training data.

**Interpretation limits.** The resource includes 16 tasks across 50 scenes. Table 1 compares six tasks across three randomization levels. Physical transfer assumes similar settings.


[Source 1](https://arxiv.org/html/2606.08278) · [Source 2](https://arxiv.org/abs/2606.08278)

## ERVLA

[Revisiting Embodied Chain-of-Thought for Generalizable Robot Manipulation](https://arxiv.org/abs/2606.03784) · 2026-06-02 · Tables 1–5 cover reasoning fields and data scale, LIBERO, LIBERO-Plus, VLABench and four tiers of physical trials.

Ablates intermediate reasoning fields and control representations to identify which information helps a manipulation policy generalize.

**Interpretation limits.** Reasoning supervision, Bridge pretraining and the action decoder change across ablations. The results do not isolate training scale alone.

- **libero-plus / ERVLA · Full**: 86.9 Success (%); Primary · ERVLA · Direct transfer; primary-table-checked; paper date 2026-06-02. Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. [Original results](https://arxiv.org/html/2606.03784)
- **libero-plus / ERVLA · No choice**: 62.5 Success (%); Primary · ERVLA · Direct transfer; primary-table-checked; paper date 2026-06-02. Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. [Original results](https://arxiv.org/html/2606.03784)
- **libero-plus / ERVLA · No explicit reasoning**: 69.1 Success (%); Primary · ERVLA · Direct transfer; primary-table-checked; paper date 2026-06-02. Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. [Original results](https://arxiv.org/html/2606.03784)
- **libero-plus / ERVLA · No choice with knowledge insulation**: 75.7 Success (%); Primary · ERVLA · Direct transfer; primary-table-checked; paper date 2026-06-02. Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. [Original results](https://arxiv.org/html/2606.03784)
- **libero-plus / ERVLA · Choice without knowledge truncation**: 84.3 Success (%); Primary · ERVLA · Direct transfer; primary-table-checked; paper date 2026-06-02. Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. [Original results](https://arxiv.org/html/2606.03784)

[Source 1](https://arxiv.org/html/2606.03784) · [Source 2](https://arxiv.org/abs/2606.03784) · [Source 3](https://github.com/Oscar-Yang11/ERVLA)

## Cosmos 3

[Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800) · 2026-06-01 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

A shared all-modality backbone supports understanding, generation, simulation, and action, with evaluations across modalities and robot policies.

**Interpretation limits.** Tasks use different post-training and evaluation protocols. Open-model ranking claims need report dates and benchmark scope; they do not establish general real-robot reliability.


[Source 1](https://arxiv.org/abs/2606.02800) · [Source 2](https://research.nvidia.com/labs/cosmos-lab/cosmos3/)

## RoboStressBench

[RoboStressBench: Benchmarking VLM Robustness to Physical Visual Stress in Embodied Scenes](https://arxiv.org/abs/2606.00828) · 2026-05-30 · Four physical stress factors and their intersections on RoboStressBench.

Separates changes in material, viewpoint, lighting and geometry to test visual robustness in physical robot scenes.

**Interpretation limits.** Stress factors can overlap. Perception accuracy under a perturbation does not establish closed-loop control reliability.


[Source 1](https://arxiv.org/html/2606.00828) · [Source 2](https://arxiv.org/abs/2606.00828)

## Qwen-VLA

[Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments](https://arxiv.org/abs/2605.30280) · 2026-05-28 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines embodiment prompts, a unified action layout, and staged training to integrate manipulation, navigation, and language understanding in one generalist model.

**Interpretation limits.** The 97.9 LIBERO result is for the jointly trained cross-embodiment Instruct model, not separately fine-tuned suite-specific models. Missing per-suite values remain empty.

- **libero / Qwen-VLA-Instruct**: 97.9 Success (%); Primary · Qwen-VLA-Instruct; primary-table-checked; index snapshot 2026-11-30. The 97.9 LIBERO result is for the jointly trained cross-embodiment Instruct model, not separately fine-tuned suite-specific models. Missing per-suite values remain empty. [Original results](https://arxiv.org/html/2605.30280v1#S5.T4)

[Source 1](https://arxiv.org/abs/2605.30280) · [Source 2](https://github.com/QwenLM/Qwen-VLA)

## Dexora

[Dexora: Open-source VLA for High-DoF Bimanual Dexterity](https://arxiv.org/abs/2605.18722) · 2026-05-18 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines bimanual dexterous teleoperation, embodiment-matched simulation data, and demonstration-quality discrimination for weighted training of high-DoF diffusion policies.

**Interpretation limits.** Dexterous two-hand and low-dimensional gripper tasks differ in complexity; simulation and real-world data contributions need independent ablations.

- **robodojo / Dexora-1B**: 0.38 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.02%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2605.18722)

## DexJoCo

[DexJoCo: A Benchmark and Toolkit for Task-Oriented Dexterous Manipulation on MuJoCo](https://arxiv.org/abs/2605.16257) · 2026-05-15 · Tables I and II on DexJoCo, MuJoCo.

Pairs functional tool use and two-hand coordination tasks with human demonstrations and repeatable simulation. The benchmark varies object positions and the broader scene.

**Interpretation limits.** Table II separates two randomization regimes across 11 tasks. The current repository also hosts a newer suite with a different task count.


[Source 1](https://arxiv.org/html/2605.16257) · [Source 2](https://arxiv.org/abs/2605.16257) · [Source 3](https://dexjoco.github.io)

## SANA-WM

[SANA-WM: Efficient Minute-Scale World Modeling with Hybrid Linear Diffusion Transformer](https://arxiv.org/abs/2605.15178) · 2026-05-14 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines Gated DeltaNet with softmax attention, recovering scale-consistent 6-DoF camera poses from public videos and adding long-video refinement and distillation.

**Interpretation limits.** The core evaluations concern camera control and visual generation; camera-trajectory adherence does not verify robot contact dynamics or closed-loop manipulation success.


[Source 1](https://arxiv.org/abs/2605.15178) · [Source 2](https://nvlabs.github.io/Sana/WM/)

## Realtime-VLA FLASH

[Realtime-VLA FLASH: Speculative Inference Framework for Diffusion-based VLAs](https://arxiv.org/abs/2605.13778) · 2026-05-13 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses action speculation and efficient inference to reduce action-generation latency in diffusion-based VLAs.

**Interpretation limits.** An inference-system variant: compare average latency together with hardware and the number of actions executed per call.

- **libero / FLASH + Triton-π0**: 93.8 Success (%); Primary · FLASH + Triton-π0; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. FLASH+Triton-pi0 configuration, not FLASH alone; the table reports 19.1 ms average latency and 3.04x speedup. This is an inference-system configuration. [Original results](https://arxiv.org/html/2605.13778)

[Source 1](https://arxiv.org/abs/2605.13778) · [Source 2](https://dexmal.github.io/realtime-vla-flash)

## RotVLA

[RotVLA: Rotational Latent Action for Vision-Language-Action Model](https://arxiv.org/abs/2605.13403) · 2026-05-13 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses rotated latent action representations to connect changes in video with robot policy learning and study transferable action abstractions.

**Interpretation limits.** Joint fine-tuning across four suites and data filtering affect results; preserve the paper's training protocol.

- **libero / RotVLA**: 98.2 Success (%); Primary · RotVLA; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. One multitask model jointly fine-tuned on four suites for 80k steps; about 1.7B parameters. Its author RoboTwin settings are separate from Clean50. [Original results](https://arxiv.org/html/2605.13403)

[Source 1](https://arxiv.org/abs/2605.13403)

## Kairos

[Kairos: A Scalable Serving System for Physical AI](https://arxiv.org/abs/2605.11381) · 2026-05-12 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

The serving system actively participates in execution, scheduling inference during robot motion and sharing cluster resources.

**Interpretation limits.** The 31.8–66.5% figure is latency reduction relative to existing digital-AI serving approaches under the authors' workloads, not an increase in policy success.


[Source 1](https://arxiv.org/abs/2605.11381) · [Source 2](https://www.microsoft.com/en-us/research/publication/kairos-a-scalable-serving-system-for-physical-ai/)

## CKT-WAM

[CKT-WAM: Parameter-Efficient Context Knowledge Transfer Between World Action Models](https://arxiv.org/abs/2605.06247) · 2026-05-07 · Tables 1 and 2 and robot evaluation · LIBERO, LIBERO-Plus

Transfers knowledge from a teacher world action model through a compact context in text embedding space.

**Interpretation limits.** The seven-perturbation suite reports 86.1%. The physical success rate of 83.3% covers four multistep tasks.

- **libero-plus / CKT-WAM**: 86.1 Success (%); Primary · CKT-WAM · Transfer; primary-table-checked; paper date 2026-05-07. Checked Table 1. Zero-shot transfer to seven perturbation categories. [Original results](https://arxiv.org/html/2605.06247)

[Source 1](https://arxiv.org/html/2605.06247) · [Source 2](https://arxiv.org/abs/2605.06247)

## MolmoAct2

[MolmoAct2: Action Reasoning Models for Real-world Deployment](https://arxiv.org/abs/2605.02881) · 2026-05-04 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Organizes control around an embodied-reasoning backbone, an open action tokenizer, and a KV-conditioned continuous-action expert, incrementally updating depth reasoning in changed regions.

**Interpretation limits.** Verify open data, models, and training stacks separately; geometric-reasoning time and action-expert time are not interchangeable.

- **robodojo / MolmoAct2**: 8.99 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 5.03%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2605.02881)

## Being-H0.7

[Being-H0.7: A Latent World-Action Model from Egocentric Videos](https://arxiv.org/abs/2605.00078) · 2026-04-30 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

During training, a future-observation posterior supervises latent-reasoning tokens in a current-observation prior; deployment retains only the prior without generating future frames.

**Interpretation limits.** Test whether gains come from future alignment or data and backbone scaling; inexpensive latent reasoning does not establish accurate physical dynamics.


[Source 1](https://arxiv.org/abs/2605.00078) · [Source 2](https://beingbeyond.com/research/being-h07/)

## X-WAM

[Unified 4D World Action Modeling from Video Priors with Asynchronous Denoising](https://arxiv.org/abs/2604.26694) · 2026-04-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Jointly predicts multiview RGB-D futures and actions; asynchronous denoising uses fewer steps for actions while retaining more sampling steps for video.

**Interpretation limits.** The paper's original RoboTwin results and the current Clean50 board are not interchangeable. Predicting depth does not imply measured depth input.

- **robodojo / X-WAM**: 7.69 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 3.83%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / X-WAM**: 47.91 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 69.98%, C2R 25.84%. The paper's original RoboTwin results and the current Clean50 board are not interchangeable. Predicting depth does not imply measured depth input. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2604.26694) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/X_WAM/README.md) · [Source 3](https://sharinka0715.github.io/X-WAM/)

## CF-VLA

[CF-VLA: Efficient Coarse-to-Fine Action Generation for Vision-Language-Action Policies](https://arxiv.org/abs/2604.24622) · 2026-04-27 · Manipulation experiments (LIBERO, CALVIN).

Generates an initial coarse action and refines it with a second function evaluation.

**Interpretation limits.** Table 1 compares four suites with different inference budgets. Table 3 isolates the training phases.

- **libero / CF-VLA**: 96.5 Success (%); Primary · Two function evaluations; primary-table-checked; paper date 2026-04-27. Checked Table 1. Three billion parameters with two action generation stages. [Original results](https://arxiv.org/html/2604.24622)

[Source 1](https://arxiv.org/html/2604.24622) · [Source 2](https://arxiv.org/abs/2604.24622)

## RLT

[RL Token: Bootstrapping Online RL with Vision-Language-Action Models](https://arxiv.org/abs/2604.23073) · 2026-04-24 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

First trains an encoder-decoder bottleneck, then freezes it and uses a small policy head to modify VLA reference action chunks while constraining exploration.

**Interpretation limits.** Reports up to 3x acceleration in key stages of four contact-rich real-robot tasks. The 15-minute figure is actual robot data; an example includes about two hours of total training with resets. Web parsing of the official PDF failed in this audit; the formal title was verified through arXiv.


[Source 1](https://arxiv.org/abs/2604.23073) · [Source 2](https://www.pi.website/research/rlt) · [Source 3](https://www.pi.website/download/rlt.pdf)

## UniT

[UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling](https://arxiv.org/abs/2604.19734) · 2026-04-21 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Explores a unified physical language connecting human motion, robot policy learning, and world modeling for humanoid control.

**Interpretation limits.** Human-to-robot mappings depend on embodiment and action representation; distinguish motion priors from directly executable control commands.


[Source 1](https://arxiv.org/abs/2604.19734) · [Source 2](https://xpeng-robotics.github.io/unit/)

## ReFineVLA

[ReFineVLA: Multimodal Reasoning-Aware Generalist Robotic Policies via Teacher-Guided Fine-Tuning](https://arxiv.org/abs/2604.17800) · 2026-04-20 · Tables 1 and 2 · SimplerEnv

Incorporates multimodal reasoning in a generalist robot policy and evaluates its transfer across manipulators.

**Interpretation limits.** WidowX and Google Robot tasks have different environments and action conventions. Their averages remain separate.


[Source 1](https://arxiv.org/html/2604.17800) · [Source 2](https://arxiv.org/abs/2604.17800)

## π0.7

[$π_{0.7}$: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities](https://arxiv.org/abs/2604.15483) · 2026-04-16 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses detailed language, subgoal images, and policy/quality metadata to disambiguate mixed data, jointly learning from demonstrations, autonomous successes and failures, human video, and web multimodal data.

**Interpretation limits.** Results across robots, dexterous tasks, language following, and compositional generalization do not imply zero-shot solutions to all household tasks. Distinguish guidance from external high-level policies or world models from low-level autonomous capability.


[Source 1](https://arxiv.org/abs/2604.15483) · [Source 2](https://www.pi.website/download/pi07.pdf) · [Source 3](https://www.pi.website/pi07)

## LingBot-Map

[LingBot-Map: Geometric Context Transformer for Streaming 3D Reconstruction](https://arxiv.org/abs/2604.14141) · 2026-04-15 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses a geometric-context Transformer to aggregate video for streaming 3D reconstruction, supporting spatial memory and embodied localization.

**Interpretation limits.** Long-sequence drift and online latency constrain deployment; reconstruction quality is not a navigation arrival rate.


[Source 1](https://arxiv.org/abs/2604.14141) · [Source 2](https://technology.robbyant.com/lingbot-map)

## XRZero-G0

[XRZero-G0: Pushing the Frontier of Dexterous Robotic Manipulation with Interfaces, Quality and Ratios](https://arxiv.org/abs/2604.13001) · 2026-04-14 · Method and evaluation under the conditions described in the primary study

Records human demonstrations with a virtual reality interface, checks the recorded trajectories and tests how the ratio of human to robot demonstrations affects policy training.

**Interpretation limits.** The collection exceeds 2,000 hours. The released XRZero-G0-3K subset covers only part of it. Acquisition cost estimates depend on the comparison in Section 5.4.


[Source 1](https://arxiv.org/html/2604.13001) · [Source 2](https://arxiv.org/abs/2604.13001)

## RoboLab-120

[RoboLab: A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies](https://arxiv.org/abs/2604.09860) · 2026-04-10 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Photorealistic simulation testing visual, relational and procedural capabilities. Record instructions, simulator version, prior simulation exposure, modalities and episode count.

**Interpretation limits.** The official board also reports motion and latency metrics; policy and agent interfaces require separate conditions.


[Source 1](https://arxiv.org/abs/2604.09860) · [Source 2](https://research.nvidia.com/labs/srl/projects/robolab/) · [Source 3](https://research.nvidia.com/labs/srl/projects/robolab/leaderboard.html)

## HY-Embodied 0.5

[HY-Embodied-0.5: Embodied Foundation Models for Real-World Agents](https://arxiv.org/abs/2604.07430) · 2026-04-08 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Trains multimodal foundation models for spatial, temporal, and embodied reasoning as cognitive components of physical-world agents.

**Interpretation limits.** This foundation-model report is distinct from the subsequently released 0.5-VLA control-policy report.


[Source 1](https://arxiv.org/abs/2604.07430) · [Source 2](https://github.com/Tencent-Hunyuan/HY-Embodied)

## A1

[A1: A Fully Transparent Open-Source, Adaptive and Efficient Truncated Vision-Language-Action Model](https://arxiv.org/abs/2604.05672) · 2026-04-07 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Stops vision-language computation early based on intermediate-layer action consistency and reuses flow-matching denoising across layers to reduce end-to-end inference cost.

**Interpretation limits.** Early-exit policies and hardware alter the speed-success tradeoff; maximum acceleration is not a constant across tasks.

- **robodojo / A1**: 0.28 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.02%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2604.05672)

## starVLA

[StarVLA: A Lego-like Codebase for Vision-Language-Action Model Developing](https://arxiv.org/abs/2604.05014) · 2026-04-06 · Revised framework description and simulation evaluation across policy implementations.

Provides modular backbone and action-head infrastructure for combining VLMs or WAMs with different action decoders and cross-embodiment training recipes.

**Interpretation limits.** The technical report describes a framework. The board does not identify the OFT, GR00T, or pi branch, so one branch cannot explain every reported result.

- **robodojo / StarVLA-PI_v3**: 10.81 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 7.51%. Family reference only; not the exact checkpoint described in this paper. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / VLAct**: 10.65 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 7.58%. Family reference only; not the exact checkpoint described in this paper. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / StarVLA-GR00T**: 8.25 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 4.67%. Family reference only; not the exact checkpoint described in this paper. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / StarVLA-OFT**: 8.18 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 4.82%. Family reference only; not the exact checkpoint described in this paper. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / StarVLA**: 6.4 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 3.24%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / StarVLA**: 4.1 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 1.7%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / starVLA**: 24.84 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 46.52%, C2R 3.16%. The technical report describes a framework. The board does not identify the OFT, GR00T, or pi branch, so one branch cannot explain every reported result. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/html/2604.05014) · [Source 2](https://arxiv.org/abs/2604.05014) · [Source 3](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/StarVLA/README.md) · [Source 4](https://github.com/starVLA/starVLA)

## The Compression Gap

[The Compression Gap: Why Discrete Tokenization Limits Vision-Language-Action Model Scaling](https://arxiv.org/abs/2604.03191) · 2026-04-03 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Studies how discrete action compression constrains VLA scaling by comparing training and control across action representations and model configurations.

**Interpretation limits.** The OAT-L-SigLIP LIBERO-10 peak is neither a four-suite mean nor a representative result for all method configurations.

- **libero / OAT (L, SigLIP)**: 58.4 Success (%); Primary · OAT (L, SigLIP); primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. OAT L with SigLIP; LIBERO-10 only, 300 epochs, evaluation every 50 epochs with 500 rollouts. Reported score is the peak; multiseed variance is left to future work. [Original results](https://arxiv.org/html/2604.03191v1)

[Source 1](https://arxiv.org/abs/2604.03191) · [Source 2](https://shibattic.github.io/compression-gap)

## SV-VLA

[Open-Loop Planning, Closed-Loop Verification: Speculative Verification for VLA](https://arxiv.org/abs/2604.02965) · 2026-04-03 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses a large model for long action chunks and a lightweight verifier for closed-loop checking and correction, balancing responsiveness and compute.

**Interpretation limits.** This row reports only three LIBERO suites and cannot enter a four-suite ranking. Verifier call frequency affects speed.

- **libero / SV-VLA**: 90.9 Success (%); Primary · SV-VLA; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Three suites excluding Long; macro-action chunk 64 with online speculative verification. The 2.17x speedup is relative to a K=8 baseline with 96.0% success in this setup. [Original results](https://arxiv.org/html/2604.02965v1)

[Source 1](https://arxiv.org/abs/2604.02965) · [Source 2](https://github.com/edsad122/SV-VLA)

## LIBERO-Para

[LIBERO-Para: A Diagnostic Benchmark and Metrics for Paraphrase Robustness in VLA Models](https://arxiv.org/abs/2603.28301) · 2026-03-30 · Method and evaluation sections or original results tables

Varies action phrasing and object descriptions independently while preserving the underlying manipulation goal. PRIDE weights paraphrases by linguistic difficulty.

**Interpretation limits.** The benchmark derives from ten Goal instructions. Five seeds per configuration support paired language comparisons. Uniform success and PRIDE use different weights.

- **libero-para / OpenVLA-OFT goal**: 64.7 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 97.9% and the separate difficulty-weighted PRIDE score was 58.8. [Original results](https://arxiv.org/html/2603.28301)
- **libero-para / OpenVLA-OFT mixed**: 63.7 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 96.1% and the separate difficulty-weighted PRIDE score was 56.3. [Original results](https://arxiv.org/html/2603.28301)
- **libero-para / π0.5**: 71.4 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 97.6% and the separate difficulty-weighted PRIDE score was 65.4. [Original results](https://arxiv.org/html/2603.28301)
- **libero-para / π0.5 expert-only**: 39.1 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 78.6% and the separate difficulty-weighted PRIDE score was 32.0. [Original results](https://arxiv.org/html/2603.28301)
- **libero-para / X-VLA**: 62.1 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 97.8% and the separate difficulty-weighted PRIDE score was 52.7. [Original results](https://arxiv.org/html/2603.28301)
- **libero-para / VLA-Adapter**: 46.3 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 98.2% and the separate difficulty-weighted PRIDE score was 36.1. [Original results](https://arxiv.org/html/2603.28301)
- **libero-para / Xiaomi-Robotics-0**: 76 Success (%); Primary · LIBERO-Para benchmark study; primary-table-checked; paper date 2026-03-30. Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 98.8% and the separate difficulty-weighted PRIDE score was 69.2. [Original results](https://arxiv.org/html/2603.28301)

[Source 1](https://arxiv.org/html/2603.28301) · [Source 2](https://arxiv.org/abs/2603.28301)

## DFM-VLA

[DFM-VLA: Iterative Action Refinement for Robot Manipulation via Discrete Flow Matching](https://arxiv.org/abs/2603.26320) · 2026-03-27 · Table 2 and manipulation tests on LIBERO, LIBERO-Plus, CALVIN.

Uses discrete flow matching to refine action tokens iteratively so earlier predictions can change as the trajectory develops.

**Interpretation limits.** Table 2 compares original and shifted manipulation separately. The ablation removes the training component under the same evaluation recipe.

- **libero / DFM-VLA**: 98 Success (%); Primary · Discrete flow; primary-table-checked; paper date 2026-03-27. Checked Table 2. Full model with iterative token refinement. [Original results](https://arxiv.org/html/2603.26320)
- **libero-plus / DFM-VLA**: 77.8 Success (%); Primary · Discrete flow; primary-table-checked; paper date 2026-03-27. Checked Table 2. The total uses the full model, distinct from the ablation without MAAT. [Original results](https://arxiv.org/html/2603.26320)

[Source 1](https://arxiv.org/html/2603.26320) · [Source 2](https://arxiv.org/abs/2603.26320) · [Source 3](https://chris1220313648.github.io/DFM-VLA/)

## GigaWorld-Policy

[GigaWorld-Policy: An Efficient Action-Centered World--Action Model](https://arxiv.org/abs/2603.17240) · 2026-03-18 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Organizes world-action modeling around actions, using future visual information for action prediction while reducing control-inference cost.

**Interpretation limits.** Evaluate action-centric efficiency gains alongside the video backbone, sampling steps, and hardware.

- **robodojo / GigaWorld-Policy-0**: 6.2 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 3.27%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2603.17240)

## FastWAM

[Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666) · 2026-03-17 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Retains joint video modeling during training but omits future-video generation at inference to study the roles of world representations and explicit imagination.

**Interpretation limits.** This board reports 77.76% clean / 1.92% randomized. Strong clean-scene performance does not establish robustness to randomized appearance; 190 ms refers to the paper's setup.

- **robodojo / Fast-WAM**: 3.48 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 2.03%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / FastWAM**: 39.84 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 77.76%, C2R 1.92%. This board reports 77.76% clean / 1.92% randomized. Strong clean-scene performance does not establish robustness to randomized appearance; 190 ms refers to the paper's setup. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2603.16666) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/FastWAM/README.md) · [Source 3](https://github.com/yuantianyuan01/FastWAM)

## HomeSafe-Bench

[HomeSafe-Bench: Evaluating Vision-Language Models on Unsafe Action Detection for Embodied Agents in Household Scenarios](https://arxiv.org/abs/2603.11975) · 2026-03-12 · Table 1 and hazard detection evaluation · HomeSafe-Bench

Evaluates how household hazard detectors balance response time and recognition performance in unsafe situations.

**Interpretation limits.** The 438 cases evaluate detection. They do not establish closed-loop recovery after a hazard is recognized.


[Source 1](https://arxiv.org/html/2603.11975) · [Source 2](https://arxiv.org/abs/2603.11975)

## SaiVLA-0

[SaiVLA-0: Cerebrum--Pons--Cerebellum Tripartite Architecture for Compute-Aware Vision-Language-Action](https://arxiv.org/abs/2603.08124) · 2026-03-09 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses a hierarchical architecture to coordinate understanding, communication, and action execution within robot-control compute budgets.

**Interpretation limits.** Model identity was checked against the original paper; implementation verification and independent reproduction remain separate.

- **libero / SaiVLA-0**: 99 Success (%); Primary · SaiVLA-0; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Tripartite + ParaCAT, N=1, K=16, no ROI; 500 episodes per suite. The paper prints 99.0%, while the community reports the unrounded 98.95% mean. [Original results](https://arxiv.org/html/2603.08124)

[Source 1](https://arxiv.org/abs/2603.08124)

## RoboCasa365

[RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots](https://arxiv.org/abs/2603.04356) · 2026-03-04 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Household mobile manipulation with atomic tasks and novel task compositions. Board: 18 Atomic-Seen, 16 Composite-Seen, 16 Composite-Unseen; Human300 pretraining and specified kitchens.

**Interpretation limits.** Pin simulator version, horizon, extra data and agent metadata. Version 1.0.1 raises horizons by 1.5x. The 365-task resource is not the 50-task board.


[Source 1](https://arxiv.org/abs/2603.04356) · [Source 2](https://robocasa.ai/) · [Source 3](https://robocasa.ai/leaderboard.html) · [Source 4](https://github.com/robocasa-benchmark/leaderboard/blob/main/README.md)

## RoboMME

[RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies](https://arxiv.org/abs/2603.04639) · 2026-03-04 · Method and evaluation sections or original results tables

Tests whether policies can count repeated actions, recover hidden state, follow earlier references and remember a demonstrated procedure. The study varies memory representations and integration methods.

**Interpretation limits.** The 16 simulation tasks have distinct memory demands. The physical experiments in Table 4 use a separate protocol.


[Source 1](https://arxiv.org/html/2603.04639) · [Source 2](https://arxiv.org/abs/2603.04639) · [Source 3](https://robomme.github.io/)

## MEM

[MEM: Multi-Scale Embodied Memory for Vision Language Action Models](https://www.pi.website/download/Mem.pdf) · 2026-03-03 · Methods and evaluation scope were checked against the report and official descriptions; results were not independently reproduced.

A short-term video encoder preserves detailed dynamics while language memory compresses semantic events; integrated with pi0.6 and trained on robot and non-robot data.

**Interpretation limits.** Demonstrates memory requirements in tasks lasting approximately 15 minutes; videos do not establish unlimited long-term reliability or a unified cross-household evaluation.


[Source 1](https://www.pi.website/download/Mem.pdf) · [Source 2](https://www.pi.website/research/memory)

## Offload or Overload

[Offload or Overload: A Platform Measurement Study of Mobile Robotic Manipulation Workloads](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/03/Robotics_offloading.pdf) · 2026-03 · Methods and evaluation scope were checked against the report and official descriptions; results were not independently reproduced.

Uses SO-101, TurtleBot4, Stretch3, and several GPU/wireless configurations across perception, planning, navigation, and manipulation workloads.

**Interpretation limits.** Hardware and network choices must be assessed against workloads. The report gives only a release month, so an exact day must not be invented. Part of DreamZero's compute evaluation uses video simulation rather than a complete onboard deployment.


[Source 1](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/03/Robotics_offloading.pdf) · [Source 2](https://www.microsoft.com/en-us/research/publication/offload-or-overload-a-platform-measurement-study-of-mobile-robotic-manipulation-workloads/)

## DreamZero

[World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922) · 2026-02-17 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Optimizes a 14B autoregressive video-diffusion model and its serving system for closed-loop control, using heterogeneous robot data and small amounts of cross-embodiment video adaptation.

**Interpretation limits.** The 7 Hz rate and cross-embodiment gains apply to the paper's specific system and tasks; zero-shot refers to the target task/environment protocol, not absence of robot training data.


[Source 1](https://arxiv.org/abs/2602.15922) · [Source 2](https://research.nvidia.com/labs/gear/publications/) · [Source 3](https://dreamzero0.github.io/)

## DM0

[DM0: An Embodied-Native Vision-Language-Action Model towards Physical AI](https://arxiv.org/abs/2602.14974) · 2026-02-16 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Combines embodied, web and driving data in pretraining, with a flow-matching action expert, selective gradient flow and spatial reasoning supervision.

**Interpretation limits.** This is DM0, not an exact DM0.5 report. Table30 Specialist and Generalist evaluations are separate from RoboDojo scores.

- **robodojo / DM0**: 0.45 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.05%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / DM0**: 0 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 0%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)

[Source 1](https://arxiv.org/abs/2602.14974)

## RynnBrain

[RynnBrain: Open Embodied Foundation Models](https://arxiv.org/abs/2602.14979) · 2026-02-13 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Unifies egocentric understanding, spatiotemporal localization, physical reasoning, and planning in an embodied foundation model, then adapts it to navigation, planning, or VLA tasks.

**Interpretation limits.** Label foundation-model cognitive scores separately from robot results of action variants; the entire family is not one policy.


[Source 1](https://arxiv.org/abs/2602.14979) · [Source 2](https://github.com/alibaba-damo-academy/RynnBrain)

## Xiaomi-Robotics-0

[Xiaomi-Robotics-0: An Open-Sourced Vision-Language-Action Model with Real-Time Execution](https://arxiv.org/abs/2602.12684) · 2026-02-13 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Jointly pretrains on vision-language and cross-embodiment robot data, adapts to asynchronous action chunks during post-training, and aligns consecutive chunks to reduce waiting and jitter.

**Interpretation limits.** Real-time execution relies on joint training and deployment design; two precise bimanual real-robot tasks do not establish zero-shot performance on every task.

- **robodojo / Xiaomi-Robotics-0**: 6.93 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 4.18%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / Xiaomi-Robotics-0**: 7.9 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 3.9%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / Xiaomi Robotics-0**: 40.54 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 62.86%, C2R 18.22%. Runtime depends on hardware and deployment settings; this board evaluates success rate only. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2602.12684) · [Source 2](https://robotics.xiaomi.com/xiaomi-robotics-0.html)

## Abot-M0

[ABot-M0: VLA Foundation Model for Robotic Manipulation with Action Manifold Learning](https://arxiv.org/abs/2602.11236) · 2026-02-11 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Unifies six data sources into UniACT; action-manifold learning uses a DiT to predict clean continuous actions while combining semantic and geometric perception.

**Interpretation limits.** ABot-M0 and the subsequent M0.5 must be recorded separately; this row is not M0.5.

- **robodojo / ABot-M0**: 3.67 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 1.73%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / Abot-M0**: 43.88 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 57.4%, C2R 30.36%. ABot-M0 and the subsequent M0.5 must be recorded separately; this row is not M0.5. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2602.11236) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/Abot_M0/README.md) · [Source 3](https://github.com/amap-cvlab/ABot-Manipulation)

## LIBERO-X

[LIBERO-X: Robustness Litmus for Vision-Language-Action Models](https://arxiv.org/abs/2602.06556) · 2026-02-06 · Section III and Tables I to III on LIBERO-X, MuJoCo.

Tests how cumulative changes in position, object appearance and instruction wording affect manipulation. Human teleoperation provides varied training examples across scenes.

**Interpretation limits.** Table II gives separate accuracy values at five levels. The 2,520 demonstrations span 600 training tasks across 100 scenes. They do not define the test denominator.


[Source 1](https://arxiv.org/html/2602.06556) · [Source 2](https://arxiv.org/abs/2602.06556) · [Source 3](https://zackhxn.github.io/LIBERO-X/)

## Interpreting Physics

[Interpreting Physics in Video World Models](https://arxiv.org/abs/2602.07050) · 2026-02-04 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Analyzes large video encoders with layerwise probes, subspace geometry, patch decoding, and targeted attention ablations.

**Interpretation limits.** Decodable and intervenable physical representations do not establish real-robot control capability; observed mechanisms belong to particular architectures and task distributions.


[Source 1](https://arxiv.org/abs/2602.07050) · [Source 2](https://www.soniajoseph.ai/interpreting-ph/)

## LaRA-VLA

[Latent Reasoning VLA: Latent Thinking and Prediction for Vision-Language-Action Models](https://arxiv.org/abs/2602.01166) · 2026-02-01 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Adds latent thinking and future prediction to a VLA, using hidden states to carry action-relevant reasoning.

**Interpretation limits.** Uses the paper-defined LIBERO-LaRA data; do not assume the recipe matches standard LIBERO training.

- **libero / LaRA-VLA**: 97.9 Success (%); Primary · LaRA-VLA; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Generated multimodal reasoning annotations; four suites, ten tasks per suite and 50 rollouts per task. This is not action-only supervision. [Original results](https://arxiv.org/html/2602.01166v3)

[Source 1](https://arxiv.org/abs/2602.01166) · [Source 2](https://loveju1y.github.io/Latent-Reasoning-VLA/)

## LingBot-VA

[Causal World Modeling for Robot Control](https://arxiv.org/abs/2601.21998) · 2026-01-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

A mixture of Transformers jointly models video and actions, continually incorporates real observations, and overlaps action prediction with robot execution.

**Interpretation limits.** Video-generation errors can affect actions; distinguish author experiments from models retrained for a unified leaderboard.


[Source 1](https://arxiv.org/abs/2601.21998) · [Source 2](https://technology.robbyant.com/lingbot-va)

## LingBot-World

[Advancing Open-source World Models](https://arxiv.org/abs/2601.20540) · 2026-01-28 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Builds an interactive world simulator from video generation, supporting continuous scenes, persistent context, and real-time user control.

**Interpretation limits.** Visual coherence and interaction speed do not establish accurate contact dynamics and cannot directly rank robot policies.


[Source 1](https://arxiv.org/abs/2601.20540) · [Source 2](https://technology.robbyant.com/lingbot-world)

## LingBot-VLA

[A Pragmatic VLA Foundation Model](https://arxiv.org/abs/2601.18692) · 2026-01-26 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Pretrains a generalist policy on roughly 20,000 hours of real data from multiple bimanual configurations, with a training framework designed for efficient adaptation.

**Interpretation limits.** The abstract and project page differ in the number of real-robot platforms. Downstream tasks use post-training demonstrations and are not fully zero-shot.

- **robodojo / LingBot-VLA**: 5.5 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 2.96%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2601.18692) · [Source 2](https://technology.robbyant.com/lingbot-vla)

## LingBot-Depth

[Masked Depth Modeling for Spatial Perception](https://arxiv.org/abs/2601.17895) · 2026-01-25 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Treats depth-sensor gaps and errors as masked signals, using RGB context for depth completion and a real/simulated RGB-D data pipeline.

**Interpretation limits.** Depth completion depends on sensor and scene distributions; perception metrics alone do not establish a superior manipulation policy.


[Source 1](https://arxiv.org/abs/2601.17895) · [Source 2](https://technology.robbyant.com/lingbot-depth)

## Cosmos Policy

[Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://arxiv.org/abs/2601.16163) · 2026-01-22 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Retains the Cosmos-Predict2 architecture; after training on target-robot demonstrations, rollout data can improve the world model and value function for test-time planning.

**Interpretation limits.** The authors report LIBERO 98.5% and RoboCasa 67.1%. Retain the exact benchmarks and fine-tuning protocols; results are not directly comparable with different data budgets or LIBERO-Plus scores.


[Source 1](https://arxiv.org/abs/2601.16163) · [Source 2](https://research.nvidia.com/labs/dir/cosmos-policy/) · [Source 3](https://github.com/NVlabs/cosmos-policy)

## CLAP

[CLAP: Contrastive Latent Action Pretraining for Learning Vision-Language-Action Models from Human Videos](https://arxiv.org/abs/2601.04061) · 2026-01-07 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Aligns human video and actions through contrastive latent-action pretraining, then adapts to robot control with a flow-matching action head and Knowledge Matching.

**Interpretation limits.** 97.2 is the result of one policy jointly trained across all four suites; it is not unconditionally comparable with suite-specific expert models.

- **libero / CLAP-RF**: 97.2 Success (%); Primary · CLAP-RF; primary-table-checked; index snapshot 2026-11-30. 97.2 is the result of one policy jointly trained across all four suites; it is not unconditionally comparable with suite-specific expert models. [Original results](https://arxiv.org/html/2601.04061v2#S5.T4)

[Source 1](https://arxiv.org/abs/2601.04061) · [Source 2](https://lin-shan.com/CLAP/)

## PointWorld

[PointWorld: Scaling 3D World Models for In-The-Wild Robotic Manipulation](https://arxiv.org/abs/2601.03782) · 2026-01-07 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Trained on about two million real and simulated trajectories totaling 500 hours; geometric action representations reduce dependence on a specific joint space.

**Interpretation limits.** The paper demonstrates pushing, deformable/articulated objects, and tool use. MPC depends on observations and goal definitions, so this is not a general natural-language policy. The 0.1-second inference figure applies to the authors' setup.


[Source 1](https://arxiv.org/abs/2601.03782) · [Source 2](https://point-world.github.io/)

## InternVLA-A1

[InternVLA-A1: Unifying Understanding, Generation and Action for Robotic Manipulation](https://arxiv.org/abs/2601.02456) · 2026-01-05 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Coordinates scene-understanding, visual-future, and action experts through shared masked attention combining semantic and dynamic priors.

**Interpretation limits.** Joint prediction does not mean every expert uses identical data at every stage; keep static, dynamic, and simulation evaluations separate.

- **robodojo / InternVLA-A1**: 2.48 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 1.08%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / InternVLA-A1**: 12 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 7.2%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)

[Source 1](https://arxiv.org/abs/2601.02456)

## Motubrain 2.0

[Motubrain 2.0: An Agentic World Action Model with Aligned and Scaled Data](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) · 2026 · The formal PDF abstract, method overview, and corresponding evaluation conditions were checked; this is not a full-text review or independent reproduction.

Jointly models text, video, actions, and geometry, linking control to long-horizon tasks through multisource action alignment, four-step distillation, and an editable agent-tool layer.

**Interpretation limits.** Self-improvement primarily changes tools, skills, and instructions while WAM weights remain frozen. The PDF credits GensPI Technology, which differs from the repository organization. The initial release date remains unverified, so it is excluded from company News for now.

- **robodojo / Motubrain 2.0**: 41.28 Task progress score; sim · Policy; official-snapshot; board update 2026-12-17. Full success rate: 33.91%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / Motubrain 2.0**: 87.29 Mean success (%); cotrain · RGB-D; official-snapshot; board update 2026-12-02. C2C 91.42%, C2R 83.16%. The board uses the DMD variant at 91.42/83.16; do not substitute the teacher's 90.66/80.30. Self-improvement edits orchestration while weights remain fixed. Preserve the board's measured-depth setting. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) · [Source 2](https://github.com/shengshu-ai/Motubrain-2.0)

## CloudRobo-WM

[CloudRobo-WM: A Simple Multi-Modal World Model for Robotic Manipulation](https://github.com/Barry-Liang/CloudRobo-WM/blob/main/Cloudrobo_WM_20261113.pdf) · 2026 · The formal PDF abstract, method overview, and corresponding evaluation conditions were checked; this is not a full-text review or independent reproduction.

A shared generator predicts RGB, geometry, semantics, and native actions, using missing-modality masks for heterogeneous data; an optional action expert offers a second action pathway.

**Interpretation limits.** Full-data and Clean-only results are kept separately. The 95.28/82.68 scores belong to the leaderboard's Clean50 setting and must not be replaced with the full-data 95.64/94.44 results. Affiliation and initial release date remain unverified.

- **robotwin / CloudRobo-WM**: 88.98 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 95.28%, C2R 82.68%. A formal PDF was found, but affiliation and method had not yet been checked in full. The official board ID is CloudRobo_WM_1_2, distinct from Preview. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://github.com/Barry-Liang/CloudRobo-WM/blob/main/Cloudrobo_WM_20261113.pdf) · [Source 2](https://github.com/Barry-Liang/CloudRobo-WM)

## Awomo-0.5

[Awomo-0.5 Technical Report](https://awomo-westlakedi.github.io/Awomo-0.5-page/assets/awomo-0.5-report.pdf) · 2026 · The formal PDF abstract, method overview, and corresponding evaluation conditions were checked; this is not a full-text review or independent reproduction.

Encodes actions as image patches, directly reusing an image-generation backbone's input/output interface to jointly predict futures and actions; a video variant is also provided.

**Interpretation limits.** Organizes multisource data by atomic skills and post-trains separately for each benchmark. Awomo-0.6 must not be linked to this 0.5 report. The previously misattributed arXiv identifier 2609.25961 belongs to PatchWAM.

- **robodojo / Awomo-0.5**: 35.34 Task progress score; sim · Policy; official-snapshot; board update 2026-12-17. Full success rate: 29.64%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://awomo-westlakedi.github.io/Awomo-0.5-page/assets/awomo-0.5-report.pdf) · [Source 2](https://awomo-westlakedi.github.io/Awomo-0.5-page/)

## Mixture of Horizons

[Mixture of Horizons in Action Chunking](https://arxiv.org/abs/2511.19433) · 2025-11-24 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines action chunks with different horizons to balance long-horizon planning efficiency and timely feedback.

**Interpretation limits.** Action-chunk length and execution horizon directly affect results and must be retained.

- **libero / Mixture of Horizons**: 99 Success (%); Primary · Mixture of Horizons; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. One jointly trained four-suite policy, 30k iterations, batch 32, one training seed, horizons 3 through 30 in increments of 3; 500 trials per suite and first-five-action execution. Its seven-task RoboTwin study is separate. [Original results](https://arxiv.org/html/2511.19433v1)

[Source 1](https://arxiv.org/abs/2511.19433)

## Embodied-SlotSSM

[Rethinking Progression of Memory State in Robotic Manipulation: An Object-Centric Perspective](https://arxiv.org/abs/2511.11478) · 2025-11-14 · Method and evaluation sections or original results tables

Tracks object instances with visual slots and a recurrent state-space model, then aligns remembered object relations with action decoding.

**Interpretation limits.** Version 4 distinguishes the corrected memory evaluation from an earlier oracle-conditioned implementation. LIBERO-Goal measures full task success. LIBERO-Mem measures ordered subgoal completion.

- **libero / Naive E-SlotSSM**: 83 Success (%); Primary · Object memory on Goal; primary-table-checked; paper date 2025-11-14. Checked Version 4, Table 3. 32-token configuration. Task success on the nominal Goal suite. The December 2026 revision supplies the reviewed tables. Reviewed revision 2026-12-07. [Original results](https://arxiv.org/html/2511.11478)
- **libero-mem / Naive E-SlotSSM · corrected**: 36.6 Subgoal completion (%); Primary · Ordered subgoal completion; primary-table-checked; paper date 2025-11-14. Checked Version 4, Table 4. Corrected implementation, 32 tokens. This is the mean fraction of subgoals completed. Historical oracle-conditioned results are excluded. Reviewed revision 2026-12-07. [Original results](https://arxiv.org/html/2511.11478)

[Source 1](https://arxiv.org/html/2511.11478) · [Source 2](https://arxiv.org/abs/2511.11478) · [Source 3](https://github.com/libero-mem/libero-mem)

## Probe, Learn, Distill

[Self-Improving Vision-Language-Action Models with Data Generation via Residual RL](https://arxiv.org/abs/2511.00091) · 2025-10-30 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Explores with residual reinforcement learning, then distills useful experience back into the VLA to improve the policy using newly generated data.

**Interpretation limits.** The three-suite LIBERO average excludes Long, and the online interaction-data budget differs.

- **libero / π0-PLD**: 97.2 Success (%); Primary · π0-PLD; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Three suites excluding Long; pi0 fine-tuned using residual-RL-generated data; 50 test episodes per task. Additional online experience is part of the recipe. [Original results](https://arxiv.org/html/2511.00091)

[Source 1](https://arxiv.org/abs/2511.00091)

## π-RL

[$π_\texttt{RL}$: Online RL Fine-tuning for Flow-based Vision-Language-Action Models](https://arxiv.org/abs/2510.25889) · 2025-10-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Studies online reinforcement-learning fine-tuning of flow-matching policies, including stochastic exploration and optimization for continuous action generation.

**Interpretation limits.** Flow-Noise and Flow-SDE are different training configurations and should be recorded separately.

- **libero / pi0.5(Flow-Noise)**: 98.3 Success (%); Primary · pi0.5(Flow-Noise); primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. One-trajectory SFT followed by online RL of the action expert with the VLM frozen. Additional reward-driven interaction is part of the recipe. [Original results](https://arxiv.org/html/2510.25889)

[Source 1](https://arxiv.org/abs/2510.25889)

## SEAL

[Do What You Say: Steering Vision-Language-Action Models via Runtime Reasoning-Action Alignment Verification](https://arxiv.org/abs/2510.16281) · 2025-10-18 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Checks reasoning-action consistency at runtime and adjusts execution of an existing VLA accordingly.

**Interpretation limits.** A single-suite LIBERO-10 success rate is not a four-suite average.

- **libero / SEAL**: 96 Success (%); Primary · SEAL; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. LIBERO-10-trained SEAL, Long only, 50 trials per task; GPT-4o runtime verification. Other training datasets yield separate results of 94 and 97. [Original results](https://arxiv.org/html/2510.16281)

[Source 1](https://arxiv.org/abs/2510.16281)

## LIBERO-Plus

[LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models](https://arxiv.org/abs/2510.13626) · 2025-10-15 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Object layout, viewpoint, robot state, language, lighting, background and sensor-noise shifts. Pin repository/paper version and scenario set; repository protocol uses one trial per perturbed task.

**Interpretation limits.** The 10,030 and 56K counts refer to different versions. Neither is the standard LIBERO four-suite evaluation.


[Source 1](https://arxiv.org/abs/2510.13626) · [Source 2](https://github.com/sylvestf/LIBERO-plus) · [Source 3](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) · [Source 4](https://sylvestf.github.io/LIBERO-plus/)

## VLA-0

[VLA-0: Building State-of-the-Art VLAs with Zero Modification](https://arxiv.org/abs/2510.13054) · 2025-10-15 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Studies action-learning recipes that retain the base vision-language architecture with minimal specialized structural changes.

**Interpretation limits.** Fewer architecture changes do not remove the need for robot data and task adaptation.

- **libero / VLA-0**: 94.7 Success (%); Primary · VLA-0; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. No large-scale action pretraining; third-person and wrist images. Ten tasks per suite, 50 episodes per task. [Original results](https://arxiv.org/html/2510.13054v1)

[Source 1](https://arxiv.org/abs/2510.13054)

## Spatial Forcing

[Spatial Forcing: Implicit Spatial Representation Alignment for Vision-language-action Model](https://arxiv.org/abs/2510.12276) · 2025-10-14 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Aligns intermediate VLA visual features with a frozen 3D model's geometric representations during training, without requiring explicit 3D input at inference.

**Interpretation limits.** First released in 2025. Training-only depth/geometric supervision must not be labeled as measured depth input at inference.

- **robodojo / Spatial Forcing**: 12.38 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 8.04%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / Spatial Forcing**: 51.96 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 77.18%, C2R 26.74%. First released in 2025. Training-only depth/geometric supervision must not be labeled as measured depth input at inference. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2510.12276) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/Spatial_Forcing/README.md) · [Source 3](https://spatial-forcing.github.io/)

## X-VLA

[X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment Vision-Language-Action Model](https://arxiv.org/abs/2510.10274) · 2025-10-11 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses learnable soft prompts for each data source, with standard Transformers and flow matching for cross-embodiment actions.

**Interpretation limits.** First released in 2025; a single ALOHA benchmark cannot establish cross-embodiment capability by itself.

- **robodojo / X-VLA**: 10.13 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 6.52%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / X-VLA**: 7.6 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 3.3%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / X-VLA**: 44.45 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 67.96%, C2R 20.95%. First released in 2025; a single ALOHA benchmark cannot establish cross-embodiment capability by itself. [Original results](https://robotwin-platform.github.io/leaderboard)
- **libero / x-VLA**: 98.1 Success (%); Primary · x-VLA; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Full X-VLA configuration, distinct from the separately reported PEFT/LoRA setting. [Original results](https://arxiv.org/html/2510.10274v1)

[Source 1](https://arxiv.org/abs/2510.10274) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/X_VLA/README.md) · [Source 3](https://thu-air-dream.github.io/X-VLA/)

## RLinf-VLA

[RLinf-VLA: A Unified and Efficient Framework for Reinforcement Learning of Vision-Language-Action Models](https://arxiv.org/abs/2510.06710) · 2025-10-08 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Integrates VLA interaction sampling, training, and distributed execution into a unified reinforcement-learning framework.

**Interpretation limits.** Framework results depend on the base policy, reward, and interaction budget; they are not a fixed model score.

- **libero / OpenVLA-OFT (RLinf-GRPO)**: 98.1 Success (%); Conflict · OpenVLA-OFT (RLinf-GRPO); source-conflict; index snapshot 2026-11-30. Current paper values differ from the community four-suite row and include LIBERO-90. Preserve the original community record; its exact version remains unresolved. Do not average the five displayed suite values as if all suites contained equal task counts. [Original results](https://vlaleaderboard.com/benchmark/libero)

[Source 1](https://arxiv.org/abs/2510.06710)

## LIBERO-PRO

[LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization](https://arxiv.org/abs/2510.03827) · 2025-10-04 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Distinguishes task adaptation from memorized manipulation trajectories. Record perturbation identity, severity, suite and model training recipe.

**Interpretation limits.** Extreme failure in a particular setting does not imply failure on all tasks; keep separate from Pro2.0.


[Source 1](https://arxiv.org/abs/2510.03827) · [Source 2](https://github.com/Zxy-MLlab/LIBERO-PRO)

## OceanGym

[OceanGym: A Benchmark Environment for Underwater Embodied Agents](https://arxiv.org/abs/2509.26536) · 2025-09-30 · Environment construction and underwater evaluation · OceanGym

Tests underwater agents across simulated scenes where visibility and depth affect perception and decision making.

**Interpretation limits.** The benchmark covers 85 scenes. The results do not establish transfer to ocean deployments.


[Source 1](https://arxiv.org/html/2509.26536) · [Source 2](https://arxiv.org/abs/2509.26536)

## AssemblyHands-X

[AssemblyHands-X: Modeling Hand, Body, and Visual Context for Understanding Bimanual Human Activities](https://arxiv.org/abs/2509.23888) · 2025-09-28 · Dataset comparison and action recognition evaluation · AssemblyHands-X, Assembly101

Combines hand, body and video features to recognize bimanual assembly activities.

**Interpretation limits.** The reported recognition gain over video alone is on Assembly101. It does not measure robotic execution.


[Source 1](https://arxiv.org/html/2509.23888) · [Source 2](https://arxiv.org/abs/2509.23888) · [Source 3](https://tatsubanno.github.io/assemblyhands-x/)

## SimpleVLA-RL

[SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning](https://arxiv.org/abs/2509.09674) · 2025-09-11 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Applies reinforcement learning to VLAs using interactive environments and outcome rewards, improving on demonstration initialization through exploration and training design.

**Interpretation limits.** 99.1 is a mean under a particular four-suite LIBERO protocol; online environment interaction adds a different budget from demonstration-only behavior cloning.

- **libero / SimpleVLA-RL (OpenVLA-OFT)**: 99.1 Success (%); Primary · SimpleVLA-RL (OpenVLA-OFT); primary-table-checked; index snapshot 2026-11-30. 99.1 is a mean under a particular four-suite LIBERO protocol; online environment interaction adds a different budget from demonstration-only behavior cloning. [Original results](https://arxiv.org/html/2509.09674v1#S4.T2)

[Source 1](https://arxiv.org/abs/2509.09674) · [Source 2](https://github.com/PRIME-RL/SimpleVLA-RL)

## VLA-Adapter

[VLA-Adapter: An Effective Paradigm for Tiny-Scale Vision-Language-Action Model](https://arxiv.org/abs/2509.09372) · 2025-09-11 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Connects vision-language representations and action learning through lightweight adapters, studying the control capabilities of small models.

**Interpretation limits.** Adapter-Pro is a board variant; its correspondence to the paper and checkpoint version must be explicit.

- **libero / vla-adapter pro**: 98.5 Success (%); Primary · vla-adapter pro; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Pro with Qwen2.5-0.5B, separate projections and RoPE; batch 16, up to 150k steps. Original VLA-Adapter reports 97.3%, not this Pro result. [Original results](https://arxiv.org/html/2509.09372)

[Source 1](https://arxiv.org/abs/2509.09372)

## FLOWER

[FLOWER: Democratizing Generalist Robot Policies with Efficient Vision-Language-Action Flow Policies](https://arxiv.org/abs/2509.04996) · 2025-09-05 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses an efficient vision-language-action flow policy to lower the training and deployment costs of general-purpose robot learning.

**Interpretation limits.** Efficiency depends on model size and the evaluation platform.

- **libero / Flower**: 96.9 Success (%); Primary · Flower; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Four-suite mean excludes LIBERO-90. Fine-tuning uses 30k steps per setting and 50 rollouts per task. Table Long=94.9 differs from surrounding prose mentioning 93.5; the explicit table is used. [Original results](https://arxiv.org/html/2509.04996v1)

[Source 1](https://arxiv.org/abs/2509.04996)

## Galaxea G0

[Galaxea Open-World Dataset and G0 Dual-System VLA Model](https://arxiv.org/abs/2509.00576) · 2025-08-30 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Combines a cross-embodiment open-world dataset with a dual-system vision-language-action model for robot control.

**Interpretation limits.** This report resolves the explicitly named RoboDojo G0 model. Unversioned RoboTwin GalaxeaVLA still needs checkpoint confirmation; G0 is not G0.5. First published in 2025.

- **robodojo / GalaxeaVLA (G0)**: 5.82 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 2.96%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / GalaxeaVLA (G0)**: 9 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 4.4%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)

[Source 1](https://arxiv.org/abs/2509.00576)

## UAV-ON

[UAV-ON: A Benchmark for Open-World Object Goal Navigation with Aerial Agents](https://arxiv.org/abs/2508.00288) · 2025-08-01 · Tables 1 and 2 and repository environment note on UAV-ON, Unreal Engine.

Tests aerial search for an instance described through appearance, category and physical extent. Navigation starts with a semantic goal instead of a detailed route.

**Interpretation limits.** The original study describes 14 environments and 1,270 targets. The authors now recommend ten environments because of depth and visibility problems in four packaged scenes.


[Source 1](https://arxiv.org/html/2508.00288) · [Source 2](https://arxiv.org/abs/2508.00288) · [Source 3](https://github.com/Kyaren/UAV_ON)

## H-RDT

[H-RDT: Human Manipulation Enhanced Bimanual Robotic Manipulation](https://arxiv.org/abs/2507.23523) · 2025-07-31 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses human manipulation experience to learn bimanual diffusion policies, supplementing costly robot demonstrations with human data.

**Interpretation limits.** Keep human-to-robot action mappings and post-training data volume traceable.

- **robodojo / H-RDT**: 0.67 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.12%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2507.23523)

## ThinkAct

[ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning](https://arxiv.org/abs/2507.16815) · 2025-07-22 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses reinforcement learning for visual latent planning, connecting high-level reasoning with robot action generation.

**Interpretation limits.** Reasoning quality, execution success, and computational cost are distinct metrics.

- **libero / ThinkAct**: 84.4 Success (%); Primary · ThinkAct; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Reinforced visual latent planning followed by reasoning-enhanced action adaptation; 500 trials per suite and three random seeds. [Original results](https://arxiv.org/html/2507.16815v1)

[Source 1](https://arxiv.org/abs/2507.16815)

## RoboArena

[RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies](https://arxiv.org/abs/2506.18123) · 2025-06-22 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Double-blind paired physical evaluations on the DROID platform. Each pair shares task and environment; retain sample counts, uncertainty and evaluation period.

**Interpretation limits.** Evaluator-selected tasks and preference ratings are not fixed-suite success percentages.


[Source 1](https://arxiv.org/abs/2506.18123) · [Source 2](https://robo-arena.github.io/)

## SmolVLA

[SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844) · 2025-06-02 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Explores compact, accessible vision-language-action policies and asynchronous execution to lower the barrier to robot learning.

**Interpretation limits.** RoboDojo Single Task rows must be separated from multitask policies.

- **robodojo / SmolVLA (Single Task)**: 1.82 Task progress score; sim · Policy · task-specific; official-snapshot; board update 2026-12-21. Full success rate: 0.85%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **libero / smolVLA(0.45b)**: 87.3 Success (%); Primary · smolVLA(0.45b); primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. 0.45B model, multitask simulation training, initialized from the VLM without robotics pretraining for this experiment. RoboDojo Single Task conditions do not apply to this row. [Original results](https://arxiv.org/html/2506.01844v1)

[Source 1](https://arxiv.org/abs/2506.01844)

## Knowledge Insulation

[Knowledge Insulating Vision-Language-Action Models: Train Fast, Run Fast, Generalize Better](https://arxiv.org/abs/2505.23705) · 2025-05-29 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Controls training gradients between the vision-language backbone and action expert to reduce damage to existing visual-semantic knowledge during action learning.

**Interpretation limits.** First released in 2025; included as a foundational paper, outside 2026 News.


[Source 1](https://arxiv.org/abs/2505.23705) · [Source 2](https://www.pi.website/download/pi05_KI.pdf)

## LoopNav

[LoopNav: Benchmarking Spatial Consistency in World Models](https://arxiv.org/abs/2505.22976) · 2025-05-29 · Tables 1 and 2 and data collection · LoopNav, Minecraft

Uses action-labeled loops through a virtual environment to test whether a generated scene remains spatially consistent on return.

**Interpretation limits.** The data cover 200 hours in Minecraft. Spatial consistency under revisits does not establish navigation success in a physical building.


[Source 1](https://arxiv.org/html/2505.22976) · [Source 2](https://arxiv.org/abs/2505.22976)

## π0.5

[$π_{0.5}$: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054) · 2025-04-22 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Jointly trains on heterogeneous robot, web, and high-level semantic tasks to predict subtask semantics and continuous actions.

**Interpretation limits.** First released in 2025; not classified as a new 2026 paper.

- **robodojo / Pi-05**: 11.44 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 6.93%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / Pi-05**: 22.9 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 12.8%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / π0.5**: 58.33 Mean success (%); cotrain · RGB; official-snapshot; board update 2026-12-02. C2C 70.66%, C2R 46%. First released in 2025; not classified as a new 2026 paper. [Original results](https://robotwin-platform.github.io/leaderboard)
- **libero / Pi0.5**: 96.85 Success (%); Primary · Pi0.5; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Full-dataset SFT baseline in the pi_RL evaluation paper, not Flow-Noise online RL or the original pi0.5 introduction. The paper prints 96.9%; 96.85% is the unrounded mean. [Original results](https://arxiv.org/html/2510.25889)

[Source 1](https://arxiv.org/abs/2504.16054) · [Source 2](https://github.com/XPolicyLab/XPolicyLab/blob/main/policy/Pi_05/README.md) · [Source 3](https://github.com/Physical-Intelligence/openpi)

## CoT-VLA

[CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models](https://arxiv.org/abs/2503.22020) · 2025-03-27 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses visual futures as intermediate chain-of-thought steps connecting current observations with subsequent action generation.

**Interpretation limits.** Visual-subgoal accuracy and closed-loop control performance require separate verification.

- **libero / CoT-VLA**: 81.13 Success (%); Conflict · CoT-VLA; source-conflict; index snapshot 2026-11-30. The original paper itself prints 81.13 although its four suite values average 83.925; the community repeats this inconsistency. Preserve the printed value and do not silently substitute ThinkAct's later 83.9 baseline. Three seeds; 500 episodes per suite. [Original results](https://vlaleaderboard.com/benchmark/libero)

[Source 1](https://arxiv.org/abs/2503.22020)

## AgiBot World / GO-1

[AgiBot World Colosseo: A Large-scale Manipulation Platform for Scalable and Intelligent Embodied Systems](https://arxiv.org/abs/2503.06669) · 2025-03-09 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Builds large-scale robot manipulation data and a training/evaluation platform for general manipulation across tasks and environments.

**Interpretation limits.** GO-3 Nano's reference to GE-Act does not establish a separate report for Nano; register each version independently.

- **robodojo / GO-1**: 0.99 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.53%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2503.06669)

## OpenVLA-OFT

[Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://arxiv.org/abs/2502.19645) · 2025-02-27 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Optimizes OpenVLA's action representations, output heads, and training recipe for faster inference and higher task success rates.

**Interpretation limits.** Subsequent RL methods retrain the same base model; not all OpenVLA-OFT results correspond to the same checkpoint.

- **robodojo / OpenVLA-OFT**: 0.21 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.02%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **libero / OpenVLA-OFT**: 97.1 Success (%); Primary · OpenVLA-OFT; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Separate suite-specific LoRA fine-tuning, unsuccessful demonstrations filtered, best evaluated checkpoint selected. Third-person/wrist images, proprioception, language, continuous L1 actions, chunk length eight, full-chunk execution; 500 trials per suite. [Original results](https://arxiv.org/html/2502.19645v1)

[Source 1](https://arxiv.org/abs/2502.19645) · [Source 2](https://openvla-oft.github.io/)

## EmbodiedBench

[EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents](https://arxiv.org/abs/2502.09560) · 2025-02-13 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Tests vision-driven agent perception, reasoning, spatial grounding, instructions, and long-horizon planning. EB-ALFRED, EB-Habitat, EB-Navigation and EB-Manipulation; high- and low-level action interfaces

**Interpretation limits.** High-level skill calls and low-level control expose different action spaces. Agent prompting and executable action budgets must accompany scores.


[Source 1](https://arxiv.org/abs/2502.09560) · [Source 2](https://proceedings.mlr.press/v267/yang25f.html) · [Source 3](https://embodiedbench.github.io/)

## VLABench

[VLABench: A Large-Scale Benchmark for Language-Conditioned Robotics Manipulation with Long-Horizon Reasoning Tasks](https://arxiv.org/abs/2412.18194) · 2024-12-24 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Implicit intentions, commonsense transfer and multistep manipulation reasoning. Keep task categories, seen/unseen objects, randomization and training-data budgets explicit.

**Interpretation limits.** Interactive policy evaluation and non-interactive VLM evaluation measure different capabilities.


[Source 1](https://arxiv.org/abs/2412.18194) · [Source 2](https://vlabench.github.io/)

## π0

[$π_0$: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) · 2024-10-31 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Adds flow-matching action generation to a pretrained VLM, with cross-robot training followed by task-specific fine-tuning.

**Interpretation limits.** First released in 2024; a 2026 revision does not make it a new 2026 model. This board uses task-specific SFT.

- **robodojo / Pi-0**: 3.48 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 1.53%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robodojo / Pi-0**: 5.8 Task progress score; realworld · Policy; official-snapshot; board update 2026-12-09. Full success rate: 1.7%. [Original results](https://robodojo-benchmark.com/leaderboard?bench=realworld)
- **robotwin / π0**: 31.38 Mean success (%); sft · RGB; official-snapshot; board update 2026-12-02. C2C 46.42%, C2R 16.34%. First released in 2024; a 2026 revision does not make it a new 2026 model. This board uses task-specific SFT. [Original results](https://robotwin-platform.github.io/leaderboard)
- **libero / Pi0**: 94.15 Success (%); Primary · Pi0; primary-table-checked; index snapshot 2026-11-30. Original evaluation table checked on 2026-12-07. Fine-tuned pi0 baseline in the OFT evaluation paper, with third-person/wrist images, proprioception and language. The paper prints 94.2%; 94.15% is the unrounded mean. Model-introduction and score sources are different. [Original results](https://arxiv.org/html/2502.19645v1)

[Source 1](https://arxiv.org/abs/2410.24164) · [Source 2](https://github.com/Physical-Intelligence/openpi)

## RDT

[RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation](https://arxiv.org/abs/2410.07864) · 2024-10-10 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Combines a diffusion Transformer with a physically interpretable unified action space to integrate heterogeneous robot data and model multimodal bimanual actions.

**Interpretation limits.** This board row uses a separately fine-tuned checkpoint for each task and must be separated from cotrain results.

- **robodojo / RDT**: 0.51 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.13%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / RDT**: 24.11 Mean success (%); sft · RGB; official-snapshot; board update 2026-12-02. C2C 34.5%, C2R 13.72%. This board row uses a separately fine-tuned checkpoint for each task and must be separated from cotrain results. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2410.07864) · [Source 2](https://rdt-robotics.github.io/rdt-robotics/)

## ManiSkill3

[ManiSkill3: GPU Parallelized Robotics Simulation and Rendering for Generalizable Embodied AI](https://arxiv.org/abs/2410.00425) · 2024-10-01 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Simulation and rendering platform with documented task cards and multiple embodiments. Pin environment ID/version, robot, state or visual observations, control mode and horizon.

**Interpretation limits.** A platform of suites, not one universal ranking. State inputs can expose privileged information absent from visual modes.


[Source 1](https://arxiv.org/abs/2410.00425) · [Source 2](https://maniskill.readthedocs.io/en/latest/tasks/index.html) · [Source 3](https://www.maniskill.ai/)

## TinyVLA

[TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models for Robotic Manipulation](https://arxiv.org/abs/2409.12514) · 2024-09-19 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Studies low-latency, data-efficient robot manipulation through a compact vision-language-action design.

**Interpretation limits.** Compare small-model speed and data efficiency with task, hardware, and pretraining volume held in view.

- **robodojo / TinyVLA**: 0.22 Task progress score; sim · Policy; official-snapshot; board update 2026-12-21. Full success rate: 0.07%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)

[Source 1](https://arxiv.org/abs/2409.12514)

## SIMPLER

[Evaluating Real-World Robot Manipulation Policies in Simulation](https://arxiv.org/abs/2405.05941) · 2024-05-09 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Matches visual and control properties to evaluate real-trained policies in simulation. Separate robot setup, task variants, visual matching and variant aggregation.

**Interpretation limits.** Correlation in tested setups does not make simulation a universal replacement for physical evaluation.


[Source 1](https://arxiv.org/abs/2405.05941) · [Source 2](https://simpler-env.github.io/)

## HumanoidBench

[HumanoidBench: Simulated Humanoid Benchmark for Whole-Body Locomotion and Manipulation](https://arxiv.org/abs/2403.10506) · 2024-03-15 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Whole-body coordination with locomotion and dexterous manipulation; the reference experiments use H1 with Shadow Hands. MuJoCo; specify robot, hands, state/vision/touch observations, task variant, and flat or hierarchical policy

**Interpretation limits.** Privileged-state and visual/tactile observations differ. Repository task variants exceed the 27 core tasks; simulation returns are not real-robot success rates.


[Source 1](https://arxiv.org/abs/2403.10506) · [Source 2](https://humanoid-bench.github.io/) · [Source 3](https://github.com/carlosferrazza/humanoid-bench)

## BEHAVIOR-1K / 2026 Challenge

[BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation](https://arxiv.org/abs/2403.09227) · 2024-03-14 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

House-scale navigation, manipulation and object-state changes in OmniGibson. 2026 challenge: RGB, depth and proprioception; 20,000 demonstrations totaling 1,950 hours.

**Interpretation limits.** Separate challenge year/subset, robot and simulator version. Partial goal credit differs from binary complete-task success.


[Source 1](https://arxiv.org/abs/2403.09227) · [Source 2](https://behavior.stanford.edu/challenge/index.html) · [Source 3](https://behavior.stanford.edu/)

## DP3

[3D Diffusion Policy: Generalizable Visuomotor Policy Learning via Simple 3D Representations](https://arxiv.org/abs/2403.03954) · 2024-03-06 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Encodes sparse point clouds into compact 3D representations that condition diffusion-based action generation.

**Interpretation limits.** This row uses measured depth and task-specific SFT; it must not share a ranking with RGB-only cotrain policies.

- **robotwin / DP3**: 30.1 Mean success (%); sft · RGB-D; official-snapshot; board update 2026-12-02. C2C 55.24%, C2R 4.96%. This row uses measured depth and task-specific SFT; it must not share a ranking with RGB-only cotrain policies. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2403.03954) · [Source 2](https://3d-diffusion-policy.github.io/)

## HomeRobot OVMM

[HomeRobot: Open-Vocabulary Mobile Manipulation](https://arxiv.org/abs/2306.11565) · 2023-06-20 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Open-vocabulary mobile manipulation connects navigation with picking and placing in unfamiliar homes. Find, grasp, transport and place novel objects; simulation and real Stretch evaluations kept separate

**Interpretation limits.** Challenge edition, object split, perception inputs, grasp controller, and scene assets affect comparability. Real-world trials are a separate evaluation.


[Source 1](https://arxiv.org/abs/2306.11565) · [Source 2](https://ovmm.github.io/) · [Source 3](https://github.com/facebookresearch/home-robot)

## ACT

[Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705) · 2023-04-23 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Uses a Transformer to generate action chunks, reducing accumulated errors in long, precise sequences through imitation learning.

**Interpretation limits.** A 2023 baseline trained separately for each task on this board; separate it from multitask foundation-model protocols.

- **robodojo / ACT (Single Task)**: 1.08 Task progress score; sim · Policy · task-specific; official-snapshot; board update 2026-12-21. Full success rate: 0.47%. Score measures task progress; SR measures complete-task success. [Original results](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **robotwin / ACT**: 15.74 Mean success (%); sft · RGB; official-snapshot; board update 2026-12-02. C2C 29.74%, C2R 1.74%. A 2023 baseline trained separately for each task on this board; separate it from multitask foundation-model protocols. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2304.13705) · [Source 2](https://tonyzhaozh.github.io/aloha/)

## DP

[Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137) · 2023-03-07 · Based on the original abstract, project descriptions, and specified evaluation sections; not independently reproduced.

Generates action sequences with conditional denoising diffusion, visual conditioning, and receding-horizon control.

**Interpretation limits.** A 2023 baseline trained separately for each task on this board.

- **robotwin / DP**: 14.34 Mean success (%); sft · RGB; official-snapshot; board update 2026-12-02. C2C 28.04%, C2R 0.64%. A 2023 baseline trained separately for each task on this board. [Original results](https://robotwin-platform.github.io/leaderboard)

[Source 1](https://arxiv.org/abs/2303.04137) · [Source 2](https://diffusion-policy.cs.columbia.edu/)

## CALVIN

[CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks](https://arxiv.org/abs/2112.03227) · 2021-12-06 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Compositional manipulation and transfer across instructions and environments. Specify training environments, held-out evaluation environment, cameras, language annotations and chain length.

**Interpretation limits.** A single-task success rate is not average completed chain length. Retain reset and observation-history conditions.


[Source 1](https://arxiv.org/abs/2112.03227) · [Source 2](https://github.com/mees/calvin)

## VLN-CE

[Beyond the Nav-Graph: Vision-and-Language Navigation in Continuous Environments](https://arxiv.org/abs/2004.02857) · 2020-04-06 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Instruction-guided continuous navigation in Matterport3D environments through Habitat. 3 m success radius, 500-step limit, 0.25 m forward steps, 15-degree turns and STOP; retain RGB/depth and instruction configuration.

**Interpretation limits.** R2R-CE and multilingual RxR-CE are different suites. Version v1-3 changes initial headings; graph-based R2R results are not interchangeable.


[Source 1](https://arxiv.org/abs/2004.02857) · [Source 2](https://jacobkrantz.github.io/vlnce/data) · [Source 3](https://arxiv.org/html/2004.02857v2) · [Source 4](https://raw.githubusercontent.com/jacobkrantz/VLN-CE/master/habitat_extensions/config/vlnce_task.yaml) · [Source 5](https://jacobkrantz.github.io/vlnce/)

## ALFRED

[ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks](https://arxiv.org/abs/1912.01734) · 2019-12-03 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Instruction following with household navigation, manipulation and irreversible state changes. Separate seen/unseen and validation/test. Official test inputs are RGB plus goal and step language; no privileged depth, masks or metadata.

**Interpretation limits.** Retain AI2-THOR version, 1,000-step and 10-failure limits. Goal-condition credit differs from complete success. The former Ai2 board was deprecated in April 2025.


[Source 1](https://arxiv.org/abs/1912.01734) · [Source 2](https://arxiv.org/html/1912.01734v2) · [Source 3](https://github.com/askforalfred/alfred) · [Source 4](https://askforalfred.com/leaderboard/leaderboard.html) · [Source 5](https://askforalfred.com/)

## Meta-World

[Meta-World: A Benchmark and Evaluation for Multi-Task and Meta Reinforcement Learning](https://arxiv.org/abs/1910.10897) · 2019-10-24 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Multitask control and adaptation to held-out manipulation tasks. MT10/MT50 evaluate training tasks; ML10/ML45 adapt to five held-out tasks. Retain version, task IDs, adaptation budget and horizon.

**Interpretation limits.** MT and ML measure different capabilities. Current MT evaluation uses 50 episodes per task; ML10/45 use three episodes per goal across 40 goals. Pin evaluator versions before comparing.


[Source 1](https://arxiv.org/abs/1910.10897) · [Source 2](https://metaworld.farama.org/benchmark/benchmark_descriptions/) · [Source 3](https://metaworld.farama.org/evaluation/evaluation/) · [Source 4](https://metaworld.farama.org/)

## RLBench

[RLBench: The Robot Learning Benchmark & Learning Environment](https://arxiv.org/abs/1909.12271) · 2019-09-26 · Primary metadata, abstract and specified project/protocol evidence; not independent experiment reproduction.

Manipulation tasks with generated demonstrations, language and multiple learning settings. Franka Panda; retain exact task subset, variations, demonstration budget, cameras and action representation.

**Interpretation limits.** An 18-task study is not the full benchmark. Pin simulator and task-definition versions.


[Source 1](https://arxiv.org/abs/1909.12271) · [Source 2](https://github.com/stepjam/RLBench)
