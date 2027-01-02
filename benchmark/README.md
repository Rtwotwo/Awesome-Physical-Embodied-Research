# Benchmark Guide

Checked 2027-01-02. This catalog covers **184 evaluation resources** across manipulation, household tasks, memory, navigation, humanoid control, robustness, and real-world evaluation. It is a source-linked coverage map, not an exhaustive claim about every robotics benchmark.

[Protocol-separated results and model mappings](leaderboard.md) · [Model landscape](../docs/model-landscape-2026.md) · [Verification audit](../data/benchmark-audit.json)

## What the results cover

The published snapshots contain 100 RoboDojo simulation records, 14 real-world records, and 39 RoboTwin records. All rows in the retrieved official snapshots are represented. Of 31 LIBERO community-discovered records, 27 have primary experimental table checks, 3 retain source conflicts, and 1 remain unverified.

RoboDojo and RoboTwin provide official model boards. LIBERO defines benchmark protocols; the community index used for discovery is not an official overall model ranking. Other resources below have protocol documentation, but no new model-score snapshot is claimed for them. A benchmark resource, simulator platform, challenge edition, and model-score index are distinct objects.

## Protocol map

### Manipulation and Generalization

| Resource | Scope / scale | Metric |
|---|---|---|
| [RoboDojo](https://robodojo-benchmark.com/) | 42 sim + 18 real tasks | Task progress score / full success rate |
| [LIBERO](https://libero-project.github.io/) | 130 original tasks; common four-suite VLA evaluation: 40 | Task success rate |
| [RoboTwin 2.0](https://robotwin-platform.github.io/) | 50 tasks / 2,500 clean demonstrations / 100 trials per task and condition | Task success rate |
| [RLBench](https://github.com/stepjam/RLBench) | 100 original tasks; configurable subsets and variations | Task success rate |
| [ManiSkill3](https://www.maniskill.ai/) | GPU-parallel manipulation, mobile and dexterous task suites | Task-card-specific success / return |
| [RoboLab-120](https://research.nvidia.com/labs/srl/projects/robolab/) | 120 tasks / 3 competency axes / 3 difficulty levels | Success rate / task-progress score |
| [LIBERO-Gen](https://behavior-prompting.github.io/) | Procedurally generated held-out combinations and chained tasks | Success on unseen combinations / chains |
| [Meta-World](https://metaworld.farama.org/) | 50 manipulation tasks; MT10/50 and ML10/45 suites | Mean episode success rate |
| [RoboCommons](https://robo-commons.github.io/) | More than 300 generated tasks, 8 policies and 35,000 episodes in the published evaluation | Task success and difficulty-calibrated ratings |
| [RoboExam](https://arxiv.org/html/2612.15228) | 24 tasks, 2,400 demonstrations and 600 shared simulation cases | Track-specific task completion, progress and prediction accuracy |
| [MIRACLE](https://arxiv.org/html/2612.16936) | 3 core tasks × 3 target bodies, plus 600 main physical trials | Task success by embodiment and starting condition |
| [Bench2Dex](https://bench2dex.github.io/) | 26 tasks and 12 dexterous hands | Task success, stage completion and efficiency |
| [RoboSynChallenge](https://edem-ai.github.io/RoboSynChallenge/html/) | 2026 finals covered 10 tasks with 20 trials each in the SLA-TriMix report | Task success on held-out physical trials |
| [RoboBuilder](https://vineet2104.github.io/RoboBuilder/) | 280 short cases per reported row and 15 long assemblies | Success at specified tolerances and geometric overlap |
| [DexUnison](https://dexunison.github.io/) | 100 tasks and 300 evaluation episodes per policy | Success, task coverage and success on all seeds |
| [FINEST](https://awilekong.github.io/FINEST-Paper/) | 10 tasks across 4 insertion suites | Task success and measured contact load |
| [ManipRelaD](https://arxiv.org/html/2612.10335) | 3,036 multi-view tabletop scenes | Object detection precision and relationship F1 |
| [DebrisBench](https://github.com/jiuyixu25/DebrisBench) | 100 test scenes per tier or set and 84 pieces in the physical trial | Pile clearance rate |
| [OPTIC](https://xianjiedai.github.io/what-to-follow-page) | 3 suites, 3 generalization levels and 3 demonstration types | Success by demonstration type |
| [TakeOver-520](https://roboverify.github.io/) | 520 failure cases from 35 tasks across RoboDojo, RoboCasa and PolaRiS | Recovery success |
| [RUABench](https://ruabench.github.io/) | 73 configurations, 4 embodiments and 4 timing modes | Task success by timing mode |
| [ForceLab](https://github.com/Linqi-Han/ForceLab) | 8 tasks and 1,000 demonstrations per task | Task success and contact diagnostics |
| [ARC-AGI-3D](https://www.cardinal-agi.com/benchmark/arc-agi-3d) | 12 scenes, five domains and 48 tasks with 96 prompt variants | Task completion under the specified interaction budget |
| [FetchBench++](https://irmvlab.github.io/fetchbench-leaderboard/) | 52 fixed tasks under protocol version 2.1.0 | Strict collision-free retrieval |
| [SynREACH](https://github.com/ntnu-arl/synreach) | 385 objects and four embodiments | Region intersection over union and body-part accuracy |
| [LIBERO-Disturb](https://akonluse.github.io/diagnosis-guided-adaptive-recovery-website/) | 297 tasks with ten disturbance types | Success, alarm delay and recovery cost |
| [RDUA-Bench](https://rdu-agent.github.io) | 100 tasks across 30 environments | Feasibility, task success, torque effort and module cost |
| [RoboCha-40](https://ys-imtech.github.io/projects/EmbodiedStudio/) | 40 tasks across three difficulty levels | Task success and mean task score |
| [DRIBench](https://zgca-hmi-lab.github.io/DRIBench/) | 30 tasks with Easy and Hard versions | Task success by difficulty |
| [EmbodiGrade](https://arxiv.org/html/2612.34004) | 568 laboratory tasks and a separate work track | Success and progress |
| [RoboVIF](https://robovif.github.io) | 22 task families grouped into twelve reporting groups | Task success and progress |
| [RUA-Arena](https://xwzhang221.github.io/RUA-Arena/) | 30 task families, 539 verified instances and 4,410 episodes | Success and time-aware transfer |
| [DexGauge](https://github.com/linkerbot-org/DexGauge-Arena) | Seven tasks and 110 trial pairs in the sensor study | Task success and paired differences with and without touch |
| [IFRoboEval](https://arxiv.org/html/2612.38776) | 416 unique cases from 1,692 generated cases across 40 tasks | Full instruction compliance and underlying task success |
| [VersalScope](https://github.com/LatentVerseTech/VersalScope) | 360 atomic cases derived from 42 scenes, 1,800 trials per model | Trajectory instruction score and binary task success |
| [RoboLab-Dex](https://github.com/Proception-AI/pro-digi) | 120 tasks adapted from RoboLab-120 | Task success |
| [RoboClock](https://arxiv.org/html/2611.32233) | 60 tasks across five domains | Task success with deadlines, time windows and throughput requirements |
| [ViTacBench](https://arxiv.org/html/2611.32476) | Six representative tasks in Table II | Task success by sensing condition |
| [MRBench](https://showlab.github.io/MRBench/) | Eight tasks with five resource configurations each | Team selection accuracy and execution success |
| [ForceBench](https://forcebench-platform.github.io/) | 1,600 demonstrations and 200 episodes per task and method | Mean success over eight tasks |
| [HiddenPhys](https://showlab.github.io/ForceHarness) | Seven tasks with 20 test seeds each | Successful trials and damage events |
| [DexJoCo](https://dexjoco.github.io) | 11 tasks and 1,100 demonstration trajectories | Mean task success by randomization setting |
| [DexJoCo-X](https://arxiv.org/abs/2610.03278) | Seven hands, six tasks and 2,100 demonstrations | Task success across hand and task pairs |
| [RoboWorld](https://gym-anything.github.io/robotics) | 25 simulations with 175 training and 25 test environments | Task completion and mean reward |
| [EEAfford](https://arxiv.org/abs/2612.41753) | 24,928 records across 1,558 objects, four end effectors and five task types | Contact mask overlap and feasibility classification |
| [Masonry Dojo](https://arxiv.org/abs/2612.42551) | 20 main scenes with a 5 mm target tolerance | All brick centers within the specified tolerance on both wall axes |
| [BAAI REAL](https://arxiv.org/abs/2612.46224) | 55 capabilities in 14 dimensions and five domains, with 59 models across four benchmarks | Separate capability measures for success, execution quality, efficiency and safety |
| [RoboMurphy](https://arxiv.org/abs/2612.47970) | 101 bimanual tasks in 202 scenes with one to four traps | Full task success by difficulty tier |
| [RoboIAD](https://jam-cc.github.io/Embodied-AD/) | 64,896 images of 1,352 objects from 40 categories | Anomaly detection by category |
| [NeoSim](https://research.neoteai.com/n0-foundation/) | Four single-arm and eight bimanual tasks | Success rate |
| [NeoReal](https://research.neoteai.com/n0-foundation/) | Ten physical tasks in the foundation report | Task success and partial progress |
| [LIBERO-RAND](https://memowrist.github.io) | 500 demonstrations and five evaluation seeds | Success by camera and floor height |
| [DexJoCo2 · selected tasks](https://arxiv.org/abs/2612.50100) | 20 seeds per task and 220 attempts per method | Success under matched step budgets |

### Long-Horizon and Memory

| Resource | Scope / scale | Metric |
|---|---|---|
| [RMBench](https://rmbench.github.io/) | 9 simulation tasks with multiple memory-complexity levels | Task success rate |
| [CALVIN](https://github.com/mees/calvin) | Language-conditioned multiskill task chains across environments | Completed chain length / sequence success |
| [VLABench](https://vlabench.github.io/) | 100 task categories / over 2,000 objects | Interactive task success / task-specific reasoning metrics |
| [RoboDeliberator](https://shawnlee0910.github.io/embodiedscope/) | 240 interactive tasks and 24 agent configurations in BEHAVIOR-based simulation | Task success by difficulty level and cognitive capability |
| [Robot Daily Exam](https://arxiv.org/html/2612.15352) | 6 workplaces × 10 consecutive days | Physical verification and cross-day subtask completion |
| [RoboEscape](https://arxiv.org/html/2612.14646) | 11 core puzzles in the reported policy evaluation | Success and progress by planner, executor and end-to-end track |
| [LIBERO-Mem](https://github.com/libero-mem/libero-mem) | 10 tasks with ordered success conditions | Ordered subgoal completion (%) |
| [EmbodiedMonitor](https://arxiv.org/html/2611.37053) | 41,321 instances, 39 scenes and 152 object categories | Confidence discrimination by phase, including within-trajectory AUROC |
| [EmbRSI-Bench](https://arxiv.org/html/2612.08379) | 60 curated tasks and 1,600 procedurally generated tasks | Pass counts, regressions and interaction cost |
| [RoboMME](https://robomme.github.io/) | 16 tasks and 1,600 demonstrations | Task success rate |
| [SABench](https://memorydp.github.io/) | 4 simulated tasks in clean and randomized conditions | Task success rate |
| [DexMemArena](https://arxiv.org/abs/2612.21537) | 18 tasks, 7 memory patterns and 720 demonstration episodes | Task success under standard and explicit memory conditions |
| [CapabilityBench](https://arxiv.org/abs/2612.23203) | 23 scenarios and 34 episodes across 4 capability clusters | Undiscounted return by capability cluster |
| [RoboRSIBench](https://scalelab-evolve.github.io/roborsibench.github.io) | 30 tasks across 3 domains and 3 skill tiers | Single-attempt performance after practice |
| [MOSAIC](https://yty101.github.io/mosaic/) | 7 tasks with annotated historical events | Task success and evidence retrieval |
| [Flint](https://apple-aiml-research.github.io/ml-flint/) | 283 physical puzzles | Fraction of puzzles solved |
| [HIDE](https://nanamma.github.io/HIDE-SEEK/) | 15 tasks in three groups | Task and category success |
| [LIBERO-Goal-Switch](https://geyi-fan.github.io/Talk2Switch/) | 308 switching configurations and 1,540 episodes | Target and instruction success rates |
| [Audio-Switch](https://geyi-fan.github.io/Talk2Switch/) | 370 cases across eight interaction types | Interaction success rate |
| [Seasoned Place](https://arxiv.org/html/2612.41439) | Two real rooms, 180 sessions and 362 object instances | Mapping, prediction and event inference metrics |
| [DTU-Bench](https://dtu-bench.github.io/) | 40 revisions, seven update types and three execution stages | Original task and updated goal success |
| [RoboMite](https://arxiv.org/html/2611.37041) | 17 suites and 1,700 demonstration trajectories | Sequence success and offline dependency accuracy |
| [TARSphere-Bench](https://xuyicheng-zju.github.io/TARSphere/benchmark.html) | 360 episodes across 30 indoor scenes | Task progress, success, collisions and falls |
| [REGAIN](https://regain-robotics.github.io/) | 12,368 paired records from nine policies, 38 tasks and four simulators | Detection, local repair, rescues and harms reported separately |
| [TOWER](https://tower-benchmark.com) | Six task families and twelve configurations with 6,000 demonstrations in each setting | Operation success, disturbance and sequence progress |
| [ThinkTime-Bench](https://vincent-leon.github.io/ThinkTime-Bench/) | 60 tasks, 26 confirmatory tasks and an eight-task repeat across three seeds | Task performance and efficiency |
| [RoboMME-Tempo](https://arxiv.org/abs/2612.50651) | 16 tasks, 320 base episodes and 17 timing conditions, yielding 5,440 rollouts per row | Success by timing condition |
| [DunphyBench](https://dunphy-bench.github.io) | 20 candidate houses per decision. Ten models and twelve memory or tool settings across 18,000 sessions. | Fraction of sessions satisfying every user requirement |

### Embodied Navigation

| Resource | Scope / scale | Metric |
|---|---|---|
| [Habitat Navigation Challenge (2023)](https://aihabitat.org/challenge/2023/) | 216 HM3D-Semantics scenes: 145/36/35 train/val/test | Success / SPL (success weighted by path length) |
| [HomeRobot OVMM](https://ovmm.github.io/) | 50 initial simulation scenes; seen/unseen object splits | End-to-end and stage-specific success rate |
| [VLN-CE](https://jacobkrantz.github.io/vlnce/) | R2R-CE v1-3: 10,819 train / 778 val-seen / 1,839 val-unseen / 3,408 test episodes | Success / SPL; navigation error and nDTW |
| [FireNav](https://firenav.github.io/) | 1,000 ObjectNav and 623 PersonNav episodes in 36 HM3DSem scenes | Success, path efficiency and hazard exposure |
| [NavMoments](https://navmoments.github.io) | 6 tasks, 6,245 real and 4,158 simulated questions | Decision accuracy and latency |
| [RAC-NavBench](https://rac-nav.github.io/) | 32 scenes, 269 routes and 1,614 episodes under three crowd loads | Safe arrival, arrival, pedestrian avoidance and rule compliance |
| [MMI-Nav](https://arxiv.org/html/2612.30218) | 2,545 tasks, 465 target instances and 31 scenes | Instance navigation success |
| [EDT-Bench](https://arxiv.org/html/2612.31889) | 4,496 expert and perturbed pairs plus 1,024 test flights | Success, tracking, collision and relative position error |
| [Follow-Bench 2.0](https://medlartea.github.io/follow-bench-v2/) | Four scenarios and four difficulty presets, 50 trials per cell in Table 2 | Following success, time in personal zones, jerk and latency |
| [HumanoidVLN](https://humanoid-vln.github.io/) | Four robots, four demonstrated navigation models and two path tracker types | Navigation success and normalized dynamic time warping |
| [CityNav (CoCo)](https://arxiv.org/abs/2612.38342) | 2,800 journeys in 134 districts | Safe success and CityNav Index |
| [UAV-ON](https://github.com/Kyaren/UAV_ON) | 1,270 targets in 14 environments | Success, oracle success, path efficiency and distance |
| [UAV-ON 2.0](https://arxiv.org/abs/2612.01021) | 4,000 episodes in 35 scene instances across 20 map families | Success, oracle success, safe oracle success and path efficiency |
| [MapNavBench](https://muxin-zhou.github.io/MapNavBench) | 1,120 episodes and five map fidelity levels | Navigation success by map and world condition |
| [RG-VLN](https://arxiv.org/abs/2612.47997) | Over 6,000 navigation episodes | Success, path efficiency and distance to goal |
| [OceanGym](https://arxiv.org/abs/2509.26536) | 85 scenes | Task performance by scenario |
| [NYU-FrodoBots-27K](https://ai4ce.github.io/NYU-FrodoBots-27K) | Over 27,000 hours of navigation and a held-out robot test | AUROC at a specified warning horizon |
| [LoopNav](https://arxiv.org/abs/2505.22976) | 200 hours of trajectories with paired actions | Spatial consistency score (SGCS) |

### Humanoid and Whole-Body Control

| Resource | Scope / scale | Metric |
|---|---|---|
| [HumanoidBench](https://humanoid-bench.github.io/) | 27 core tasks: 12 locomotion and 15 manipulation | Per-task episodic return and success criterion |
| [HUMANO / HUMANO-Plus](https://symbiosis-robotics.github.io/HUMANO/) | 100 tasks, 8 suites, 90 scenes; 5K ID demonstrations | Mean task success (%) / mean OOD success (%) |
| [Humanoid World](https://humanoidworld.github.io/) | 100 tasks in 50 reconstructed scenes | Task success rate |
| [HumanoidDojo](https://humanoiddojo.github.io/) | 40 Main tasks, 4 Dex tasks, 8 Tac tasks, 4 Real tasks, and 2,800 demonstrations | Success and stage progress |
| [LocoMan](https://zhutengjie.github.io/LocoMan_page/) | 121 tasks across 6 categories with 14,510 demonstrations | Task success or fraction of subgoals completed by category |
| [WBC-Bench](https://wbc-agent.github.io/) | 240 trials across five task groups in Table I | Success, language model time, cost and steps |
| [CoMeBench](https://ltjcherry.github.io/comebench/) | 20 tasks and about 2,800 trajectories over 40 hours | Task success, initial decision accuracy and progress |
| [BoTBench](https://jaraxxus-me.github.io/BoTBench/) | 20 task domains | Task completion under physical constraints |
| [CoHuB](https://meat124.github.io/CoHuB/) | Eight two-robot and two three-robot tasks | Joint task success |
| [AWKN-Mark](https://engineai-robotics.github.io/Awaken) | 18 tasks, 62 scored stages and 1,800 teleoperated demonstrations | Stage completion and whole-task performance |
| [BodyShift](https://sorenshi.github.io/retone-project-page/) | 15,238 paired scenarios per tracker across five trackers | Tracking success and joint jerk |
| [SIMPLE](https://github.com/physical-superintelligence-lab/SIMPLE) | 16 tasks across 50 indoor scenes with over 1,000 objects | Successful trials at each randomization level |
| [HumanoidArena](https://humanoidarena.github.io) | Seven tasks requiring leg coordination | Success rate and drop after tracker substitution |
| [BEHAVIOR Humanoid](https://behavior-humanoid.stanford.edu/) | 50 tasks, with 20 trials per policy in the main multitask comparison | Task success and ordered substage progress |
| [Robometrics](https://arxiv.org/abs/2612.50307) | 150 tasks covering 50 capabilities in five domains | Score across developmental tasks |
| [SafeRuna](https://arxiv.org/abs/2612.50642) | Seven venues and four challenge conditions per method | Safe success and success weighted by tracking |

### Simulation and Robustness

| Resource | Scope / scale | Metric |
|---|---|---|
| [EmbodiedBench](https://embodiedbench.github.io/) | 1,128 test tasks; 4 environments; 6 capability subsets | Task success by environment and capability subset |
| [SIMPLER](https://simpler-env.github.io/) | Simulated counterparts of real-robot manipulation setups | Task success / sim-real ranking correlation |
| [LIBERO-Plus](https://sylvestf.github.io/LIBERO-plus/) | Repository: 10,030 tasks; CVPR 2026 paper: expanded 56K scenarios | Success by perturbation dimension / aggregate |
| [LIBERO-PRO](https://github.com/Zxy-MLlab/LIBERO-PRO) | Controlled object, state, instruction and environment perturbations | Success under specified perturbations |
| [LIBERO-Pro2.0](https://github.com/LIBERO-Pro-Team/LIBERO-Pro2.0) | 1,648 shifted instances; 22 static perturbations / 20 runtime interventions | Task success under static and runtime shifts |
| [RoboSimReady](https://robosimready.github.io/) | 3 tracks across 2 simulation engines | Simulation readiness and robot interaction pass rates |
| [DemoShift-Bench](https://demoshift.github.io/) | 5 axes of demonstration and instruction shift | Task success and instruction compliance |
| [PhysVarBench](https://arxiv.org/html/2612.13239) | 8 simulated manipulation tasks | Task success |
| [RobotArena∞ 360](https://arxiv.org/html/2612.15479) | 20 DROID environments and 6 evaluated policies | Binary success and continuous task progress |
| [FairACT](https://arxiv.org/abs/2612.14847) | 200 questions across 7 categories | Demographic association in observed robot actions |
| [WorldTruth](https://arxiv.org/html/2612.11851) | 506 failure templates across 50 tasks and 14 failure types | Failure-event consistency, physical consistency and visual fidelity |
| [LIBERO-Occ](https://arxiv.org/html/2606.10862) | 2,000 cases, 40 task templates, 3 severity levels | Success by occlusion target and severity |
| [LIBERO-Para](https://github.com/cau-hai-lab/LIBERO-Para) | 4,092 paraphrases of 10 Goal instructions, 43 variation types | Success and difficulty-weighted PRIDE |
| [SafeCasa](https://arxiv.org/html/2611.38430) | 975 training, 140 teleoperated test and 249 policy-rollout test trajectories | Safety classification F1 and onset localization |
| [LumiBench](https://arxiv.org/html/2612.01180) | 10 tasks and 9 lighting perturbations | Success by lighting condition and mean retention |
| [EmbodiVerse](https://arxiv.org/html/2612.04362) | 1,000 tasks across 143 embodiments | Task success, elapsed simulation time and API cost |
| [CollaParte](https://worv-ai.github.io/collaparte/) | 10 tasks and 2,000 simulated episodes per policy | Success by timing condition |
| [roboSEUBench](https://arxiv.org/html/2612.17848) | 38 single-event upsets across multiple simulators | Success after disturbance |
| [RoboTouch](https://yanglei18.github.io/RoboTouch-Project/) | 8 UniVTAC tasks, 14 faults, 4 policies and 29 policy-task pairs | Clean and corrupted success, mean and worst relative drop |
| [Embodied-SafeWorld](https://arxiv.org/abs/2612.21936) | 21,600 safe and hazardous pairs across 9 risk categories and 6 task dimensions | Refusal, attempt, commitment and task success |
| [LIBERO-Belt](https://arxiv.org/abs/2612.25945) | Five-speed means, repetition depths 1 to 5 and a pause test | Success by speed and repetition depth |
| [RoboRookie](https://github.com/Elvin-yk/RoboRookie) | 5 tasks across RGB, RGB-D and Oracle tracks | Success and completion by track |
| [RoboQuiz 1.0](https://arxiv.org/html/2612.25717) | 24 tasks across five conditions and five starts each. Three hardware tasks with 23 cases each per policy. | Probe accuracy, prediction quality, execution and recovery |
| [ToyBlocks](https://allenai.github.io/ToyBlocks/) | 38,120 training problems and about 8,400 hours of simulated robot execution | Predicate success and partial progress |
| [RoboColiseum](https://robocoliseum.ai/usage) | Eight tracks and 22 paired real and simulated configurations | Progress, resource cost and completion on a 0–100 scale |
| [WorldOlympiad 2.0](https://alibaba-damo-academy.github.io/WorldOlympiad/#v2) | 1,100 reference cases and 2,500 rollouts across five models | Physical faithfulness, geometric consistency and interaction fidelity |
| [CHARM](https://arxiv.org/html/2612.30271) | 50 scenarios and 17 evaluated policies | Task completion and physical hazard |
| [ESQA](https://github.com/liuli350/AgentRel3D) | 170,251 questions across eleven tasks | Question answering by reasoning task |
| [LIBERO-Live](https://github.com/boss-server-ops/LiveRUA) | 40 tasks with five interaction conditions in Table 3 | Task success, interruption recall, false positives and latency |
| [WorldPhy](https://github.com/chuziyuan139/WorldPhy) | 300 initial frames with prompts and over 12,000 human annotations | Six physical dimensions and instruction following |
| [RP-Bench](https://harvard-ai-and-robotics-lab.github.io/roboprobe/) | 239 manipulation tasks sourced from 12 datasets | Area under the receiver operating characteristic curve by violation |
| [Flex-RSI](https://flex-rsi.github.io) | 24 tasks spanning six areas | Held-out task score and paired improvement |
| [EmbodiedPerf](https://wan-research-group.github.io/EmbodiedPerf/) | 13 policies across four suites in H100 profiling | Task outcome, energy, latency and deadline misses |
| [RoboStressBench](https://arxiv.org/html/2606.00828) | Four stress factors and a 670-question option-shuffling diagnostic | Question accuracy by stress type |
| [PhysHear-Bench](https://physhear.github.io) | Two tracks covering multiple sources and multiple speakers | Perception and reasoning accuracy by track |
| [LIBERO-X](https://zackhxn.github.io/LIBERO-X/) | Five difficulty levels, ten trials per task | Accuracy by level |
| [RoboHD](https://umass-embodied-agi.github.io/TripwireAgent/) | 42 tasks with four disturbances each, 168 scenes | Task success and contact-free execution |
| [RoboRisk](https://zhuqinfeng1999.github.io/LEASH) | 92 simulation tasks and 13 physical tasks in five categories | Harm rate and safe success rate |
| [LIBERO-Lens](https://arxiv.org/abs/2612.42555) | Four suites, 2,000 episodes per condition and nine contaminated conditions | Success by defect and severity, with a separate clean reference |
| [RoboNCAP](https://blog.yanghai.xyz/RoboNCAP-Project/) | 350 matched groups on 28 tasks, comprising 110 near, 120 blocking and 120 mediated encounters | Clean success, contact, recovery and indirect activation rates |
| [HomeHazard3D](https://arxiv.org/abs/2612.46049) | 14 models evaluated across six categories of direct and indirect risk | Unsafe action and failure rates, lower is better for both |
| [VisuoSelf](https://arxiv.org/abs/2612.48206) | Two formats and three levels | Identification accuracy |
| [EgoOddball](https://arxiv.org/abs/2611.38981) | 816 episodes in the termination study and 1,248 in the Carrot and Spoon comparison | Prediction margin over clock and state baselines |
| [Physical RSI Gym](https://github.com/SAIL-Research-Lab/RSI-Gym) | Seven integrated methods. Main tests use eight LIBERO-PRO tasks and six RoboDojo tasks in seven pairs. | Final success, improvement gain, sustainability, instability and transfer |
| [Scene change recognition under viewpoint and lighting shifts](https://arxiv.org/abs/2612.49893) | 9,311 pairs across six test sets including two ProcTHOR conditions. | Area under the receiver operating characteristic curve |

### Household and Mobile Manipulation

| Resource | Scope / scale | Metric |
|---|---|---|
| [RoboCasa365](https://robocasa.ai/) | 365 tasks / 2,500 kitchens; board subset: 50 tasks | Task success rate |
| [BEHAVIOR-1K / 2026 Challenge](https://behavior.stanford.edu/) | 1,000 activity definitions; 2026 challenge: 100 tasks / 7 scenes | Task success score with BDDL partial credit |
| [ALFRED](https://askforalfred.com/) | 25,743 directives / 8,055 demos / 7 task types / 120 scenes | Task success / goal-condition success; path-weighted variants |
| [LBJ-Bench](https://github.com/TrustAIRLab/LBJ-Bench) | 91 hazard scenes and 12 control scenes | Task completion, adverse outcomes and refusal |
| [Nav2Manip-Bench](https://pku-epic.github.io/Nav2Manip-Web/) | 1,600 episodes in 40 scenes across 4 splits | Violation-free success rate |
| [COOK-E](https://worv-ai.github.io/COOK-E/) | Five recipes, five simulation rollouts per task and two communication modes | Completion, team efficiency, burden, delayed time, contribution and response |
| [DeCoNav-Act](https://arxiv.org/html/2611.32683) | 350 homogeneous and 150 heterogeneous tasks | End-to-end success and successful handoff |
| [UnloadBench](https://arxiv.org/html/2612.02100) | 1,000 scenes and four difficulty tiers | Unloading score, effective cartons per hour and validity |
| [LUDIUS](https://github.com/ludo-robotics-ai/ludius-bench) | 15 social skills across six editions | Contextual judgment and observed behavior |
| [TAMPAgent kitchen tasks](https://arxiv.org/abs/2611.03584) | Ten kitchen tasks in four categories | Goal completion and attempts to solve |
| [JoyBench 1.0](https://arxiv.org/abs/2612.41875) | 20 tasks with ten stationary, five single-room mobile and five cross-room mobile tasks | Task success by mobility group |
| [EmbSocialBench](https://yutoshibata07.github.io/EmbSocialBench/) | 121 scenarios in eight categories | Appropriateness of proposed and executed actions |
| [HomeSafe-Bench](https://arxiv.org/abs/2603.11975) | 438 cases across six household functions | Detection and response latency |
| [AuthActBench](https://arxiv.org/abs/2612.49213) | 384 kitchen cases, 6,120 house cases and 7,346 multi-candidate cases | Correct act, inspect or abstain decisions |
| [RoGE](https://arxiv.org/abs/2612.49708) | 36 settings in six kitchen activities, 540 configurations and 3,240 trials per policy seed | Task completion under goal and scene changes |

### Real-World Evaluation

| Resource | Scope / scale | Metric |
|---|---|---|
| [RoboArena](https://robo-arena.github.io/) | Distributed evaluator-selected real-world tasks | Pairwise preference rating |
| [RoboChallenge Table30 V2](https://robochallenge.ai/challenges) | 30 real-robot tasks | Task-progress score / full success rate |
| [DexRemo](https://dexremo.github.io/) | 9 physical tasks across 3 constraint families | Task-specific physical removal or retrieval success |
| [PhAIL](https://phail.ai/) | 289 eligible DROID instructions, 266 represented in the reported physical study | Calibrated completion rate with 95% confidence intervals |
| [FoosBench](https://arxiv.org/html/2612.15836) | 2 complementary protocols on a physical foosball table | Open Play Elo and Simon Says corrected success |
| [CurrentDojo](https://current-robotics.com/currentdojo) | 18 tasks on 4 physical platforms across 6 capabilities | Mean task progress and full completion |
| [RoboColosseum](https://arxiv.org/pdf/2611.02497) | 124 sites and 5,699 Open Track comparisons. The adaptation track covers 20 tasks. | Blinded pairwise comparisons, normalized progress and complete success |
| [REPEAT](https://arxiv.org/html/2612.30665) | Five physical tasks with automatic resets | Task success over repeated trials |
| [WEDex](https://worldengine.ai/wedex/) | 33 tasks, seven models and 4,305 trials including ablations | Full success and human-judged step completion |

## Evaluation details

### RoboDojo

[Paper / report](https://arxiv.org/abs/2607.04434) · [Official code](https://github.com/RoboDojo-Benchmark/RoboDojo) · benchmark

Generalization, precision, memory, long horizon and open-vocabulary instruction following

**Protocol.** 42 simulation tasks and 18 real tasks; separate domains, Agent and policy protocols

**Limits.** Separate Sim/Real, Agent/policy, task-specific training and official-star exceptions. Agent averages exclude Open; policy averages include it. Keep partial progress and complete success separate.

[Source 1](https://robodojo-benchmark.com/leaderboard) · [Source 2](https://robodojo-benchmark.com/data/leaderboard.generated.json)

### LIBERO

[Paper / report](https://arxiv.org/abs/2306.03310) · [Official code](https://github.com/Lifelong-Robot-Learning/LIBERO) · benchmark

Knowledge transfer and lifelong manipulation; distinguish original lifelong learning from later multitask VLA evaluations.

**Protocol.** Spatial/Object/Goal: 10 tasks each; LIBERO-100 splits into 90 pretraining and 10 Long tasks

**Limits.** Report per-suite or joint training, demonstrations, cameras, seeds and interaction budget. LIBERO-90 pretraining and online RL are additional experience; community indexes are not official rankings.

[Source 1](https://libero-project.github.io/main.html) · [Source 2](https://github.com/Lifelong-Robot-Learning/LIBERO)

### RoboTwin 2.0

[Paper / report](https://arxiv.org/abs/2506.18088) · [Official code](https://github.com/RoboTwin-Platform/RoboTwin) · benchmark

Bimanual simulation; separate clean and randomized conditions

**Protocol.** Aloha-AgileX; 50 clean demonstrations per task; separate cotraining and per-task SFT, clean and randomized tests

**Limits.** Separate RGB/RGB-D, external goals and tactile replay. Learned depth or training-only depth does not count as observed depth at inference. Author full-data results are not Clean50 board results.

[Source 1](https://robotwin-platform.github.io/leaderboard) · [Source 2](https://robotwin-platform.github.io/data/robotwin_leaderboard.json)

### RMBench

[Paper / report](https://arxiv.org/abs/2603.01229) · [Official code](https://github.com/RoboTwin-Platform/RMBench) · benchmark

RoboTwin-based history-dependent manipulation and retained task information.

**Protocol.** Official demo_clean configuration; retain history length, memory architecture and task complexity.

**Limits.** Real-world experiments belong to the accompanying policy study, not the nine-task simulation suite. July 2026 released Mem-0 weights were retrained after original checkpoints were lost; do not label them exact paper checkpoints.

[Source 1](https://rmbench.github.io/) · [Source 2](https://github.com/RoboTwin-Platform/RMBench)

### Habitat Navigation Challenge (2023)

[Paper / report](https://arxiv.org/abs/1904.01201) · [Official code](https://github.com/facebookresearch/habitat-challenge) · challenge

Separate category-goal and instance-image-goal navigation protocols built on Habitat; Habitat itself is a simulator, not one fixed benchmark.

**Protocol.** ObjectNav and InstanceImageNav; Stretch RGB-D + GPS/Compass; continuous actions

**Limits.** Retain challenge year, goal type, split, sensors and stopping criterion. A 2023 challenge score is not interchangeable with other Habitat tasks or years.

[Source 1](https://aihabitat.org/challenge/2023/) · [Source 2](https://aihabitat.org/)

### HumanoidBench

[Paper / report](https://arxiv.org/abs/2403.10506) · [Official code](https://github.com/carlosferrazza/humanoid-bench) · benchmark

Whole-body coordination with locomotion and dexterous manipulation; the reference experiments use H1 with Shadow Hands.

**Protocol.** MuJoCo; specify robot, hands, state/vision/touch observations, task variant, and flat or hierarchical policy

**Limits.** Privileged-state and visual/tactile observations differ. Repository task variants exceed the 27 core tasks; simulation returns are not real-robot success rates.

[Source 1](https://humanoid-bench.github.io/) · [Source 2](https://github.com/carlosferrazza/humanoid-bench)

### HUMANO / HUMANO-Plus

[Paper / report](https://arxiv.org/abs/2611.41337) · benchmark

Generalist humanoid loco-manipulation with spatial, object, goal, movement, long-horizon, and conditional tasks.

**Protocol.** Shared SONIC execution; separate per-suite and joint training, ID and seven OOD shifts

**Limits.** OOD adds 30K demonstrations and 17.5K evaluation episodes; report whether OOD data is used in training. Results depend on a shared low-level controller and are not direct-joint policy scores.

[Source 1](https://arxiv.org/abs/2611.41337) · [Source 2](https://symbiosis-robotics.github.io/HUMANO/)

### HomeRobot OVMM

[Paper / report](https://arxiv.org/abs/2306.11565) · [Official code](https://github.com/facebookresearch/home-robot) · benchmark

Open-vocabulary mobile manipulation connects navigation with picking and placing in unfamiliar homes.

**Protocol.** Find, grasp, transport and place novel objects; simulation and real Stretch evaluations kept separate

**Limits.** Challenge edition, object split, perception inputs, grasp controller, and scene assets affect comparability. Real-world trials are a separate evaluation.

[Source 1](https://ovmm.github.io/) · [Source 2](https://github.com/facebookresearch/home-robot)

### EmbodiedBench

[Paper / report](https://arxiv.org/abs/2502.09560) · [Official code](https://github.com/EmbodiedBench/EmbodiedBench) · benchmark

Tests vision-driven agent perception, reasoning, spatial grounding, instructions, and long-horizon planning.

**Protocol.** EB-ALFRED, EB-Habitat, EB-Navigation and EB-Manipulation; high- and low-level action interfaces

**Limits.** High-level skill calls and low-level control expose different action spaces. Agent prompting and executable action budgets must accompany scores.

[Source 1](https://proceedings.mlr.press/v267/yang25f.html) · [Source 2](https://embodiedbench.github.io/)

### RoboCasa365

[Paper / report](https://arxiv.org/abs/2603.04356) · [Official code](https://github.com/robocasa/robocasa) · benchmark

Household mobile manipulation with atomic tasks and novel task compositions.

**Protocol.** Board: 18 Atomic-Seen, 16 Composite-Seen, 16 Composite-Unseen; Human300 pretraining and specified kitchens.

**Limits.** Pin simulator version, horizon, extra data and agent metadata. Version 1.0.1 raises horizons by 1.5x. The 365-task resource is not the 50-task board.

[Source 1](https://robocasa.ai/) · [Source 2](https://robocasa.ai/leaderboard.html) · [Source 3](https://github.com/robocasa-benchmark/leaderboard/blob/main/README.md)

### BEHAVIOR-1K / 2026 Challenge

[Paper / report](https://arxiv.org/abs/2403.09227) · [Official code](https://github.com/StanfordVL/BEHAVIOR-1K) · benchmark

House-scale navigation, manipulation and object-state changes in OmniGibson.

**Protocol.** 2026 challenge: RGB, depth and proprioception; 20,000 demonstrations totaling 1,950 hours.

**Limits.** Separate challenge year/subset, robot and simulator version. Partial goal credit differs from binary complete-task success.

[Source 1](https://behavior.stanford.edu/challenge/index.html) · [Source 2](https://arxiv.org/abs/2403.09227)

### CALVIN

[Paper / report](https://arxiv.org/abs/2112.03227) · [Official code](https://github.com/mees/calvin) · benchmark

Compositional manipulation and transfer across instructions and environments.

**Protocol.** Specify training environments, held-out evaluation environment, cameras, language annotations and chain length.

**Limits.** A single-task success rate is not average completed chain length. Retain reset and observation-history conditions.

[Source 1](https://arxiv.org/abs/2112.03227) · [Source 2](https://github.com/mees/calvin)

### RLBench

[Paper / report](https://arxiv.org/abs/1909.12271) · [Official code](https://github.com/stepjam/RLBench) · benchmark

Manipulation tasks with generated demonstrations, language and multiple learning settings.

**Protocol.** Franka Panda; retain exact task subset, variations, demonstration budget, cameras and action representation.

**Limits.** An 18-task study is not the full benchmark. Pin simulator and task-definition versions.

[Source 1](https://arxiv.org/abs/1909.12271) · [Source 2](https://github.com/stepjam/RLBench)

### ManiSkill3

[Paper / report](https://arxiv.org/abs/2410.00425) · [Official code](https://github.com/haosulab/ManiSkill) · benchmark-platform

Simulation and rendering platform with documented task cards and multiple embodiments.

**Protocol.** Pin environment ID/version, robot, state or visual observations, control mode and horizon.

**Limits.** A platform of suites, not one universal ranking. State inputs can expose privileged information absent from visual modes.

[Source 1](https://arxiv.org/abs/2410.00425) · [Source 2](https://maniskill.readthedocs.io/en/latest/tasks/index.html)

### VLABench

[Paper / report](https://arxiv.org/abs/2412.18194) · [Official code](https://github.com/OpenMOSS/VLABench) · benchmark

Implicit intentions, commonsense transfer and multistep manipulation reasoning.

**Protocol.** Keep task categories, seen/unseen objects, randomization and training-data budgets explicit.

**Limits.** Interactive policy evaluation and non-interactive VLM evaluation measure different capabilities.

[Source 1](https://arxiv.org/abs/2412.18194) · [Source 2](https://vlabench.github.io/)

### SIMPLER

[Paper / report](https://arxiv.org/abs/2405.05941) · [Official code](https://github.com/simpler-env/SimplerEnv) · benchmark

Matches visual and control properties to evaluate real-trained policies in simulation.

**Protocol.** Separate robot setup, task variants, visual matching and variant aggregation.

**Limits.** Correlation in tested setups does not make simulation a universal replacement for physical evaluation.

[Source 1](https://arxiv.org/abs/2405.05941) · [Source 2](https://simpler-env.github.io/)

### RoboLab-120

[Paper / report](https://arxiv.org/abs/2604.09860) · benchmark

Photorealistic simulation testing visual, relational and procedural capabilities.

**Protocol.** Record instructions, simulator version, prior simulation exposure, modalities and episode count.

**Limits.** The official board also reports motion and latency metrics; policy and agent interfaces require separate conditions.

[Source 1](https://research.nvidia.com/labs/srl/projects/robolab/) · [Source 2](https://research.nvidia.com/labs/srl/projects/robolab/leaderboard.html) · [Source 3](https://arxiv.org/abs/2604.09860)

### RoboArena

[Paper / report](https://arxiv.org/abs/2506.18123) · benchmark

Double-blind paired physical evaluations on the DROID platform.

**Protocol.** Each pair shares task and environment; retain sample counts, uncertainty and evaluation period.

**Limits.** Evaluator-selected tasks and preference ratings are not fixed-suite success percentages.

[Source 1](https://arxiv.org/abs/2506.18123) · [Source 2](https://robo-arena.github.io/)

### RoboChallenge Table30 V2

[Paper / report](https://robochallenge.ai/robochallenge_techreport_V2.pdf) · benchmark

Real-robot evaluation emphasizing multitask, zero-shot and OOD generalization.

**Protocol.** Retain embodiment, specialist/generalist protocol, training data and task-specific conditions.

**Limits.** Separate V1, V2 and V2 Simulation; partial progress and complete success are different metrics.

[Source 1](https://robochallenge.ai/challenges) · [Source 2](https://robochallenge.ai/robochallenge_techreport_V2.pdf) · [Source 3](https://robochallenge.ai/simulation/table30_v2)

### LIBERO-Plus

[Paper / report](https://arxiv.org/abs/2510.13626) · [Official code](https://github.com/sylvestf/LIBERO-plus) · benchmark

Object layout, viewpoint, robot state, language, lighting, background and sensor-noise shifts.

**Protocol.** Pin repository/paper version and scenario set; repository protocol uses one trial per perturbed task.

**Limits.** The 10,030 and 56K counts refer to different versions. Neither is the standard LIBERO four-suite evaluation.

[Source 1](https://github.com/sylvestf/LIBERO-plus) · [Source 2](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html)

### LIBERO-PRO

[Paper / report](https://arxiv.org/abs/2510.03827) · [Official code](https://github.com/Zxy-MLlab/LIBERO-PRO) · benchmark

Distinguishes task adaptation from memorized manipulation trajectories.

**Protocol.** Record perturbation identity, severity, suite and model training recipe.

**Limits.** Extreme failure in a particular setting does not imply failure on all tasks; keep separate from Pro2.0.

[Source 1](https://arxiv.org/abs/2510.03827) · [Source 2](https://github.com/Zxy-MLlab/LIBERO-PRO)

### LIBERO-Pro2.0

[Paper / report](https://arxiv.org/abs/2610.24587) · [Official code](https://github.com/LIBERO-Pro-Team/LIBERO-Pro2.0) · benchmark

Six robustness dimensions and 39,390 trajectories for robustness training.

**Protocol.** Separate static perturbations from runtime interventions and baseline from robustness-data training.

**Limits.** The paper evaluates 17 policies under a distinct protocol, not standard four-suite LIBERO.

[Source 1](https://arxiv.org/abs/2610.24587) · [Source 2](https://github.com/LIBERO-Pro-Team/LIBERO-Pro2.0)

### LIBERO-Gen

[Paper / report](https://arxiv.org/abs/2606.30457) · benchmark

Task generation for evaluating test-time behavior prompting on unseen tasks.

**Protocol.** Separate Combination and Chain settings; report training-task count and demonstration-prompt access.

**Limits.** The paper also introduces DrawAnything. Do not assign its combined up-to-2,000-task count to one LIBERO-Gen split.

[Source 1](https://arxiv.org/abs/2606.30457) · [Source 2](https://behavior-prompting.github.io/)

### Meta-World

[Paper / report](https://arxiv.org/abs/1910.10897) · [Official code](https://github.com/Farama-Foundation/Metaworld) · benchmark

Multitask control and adaptation to held-out manipulation tasks.

**Protocol.** MT10/MT50 evaluate training tasks; ML10/ML45 adapt to five held-out tasks. Retain version, task IDs, adaptation budget and horizon.

**Limits.** MT and ML measure different capabilities. Current MT evaluation uses 50 episodes per task; ML10/45 use three episodes per goal across 40 goals. Pin evaluator versions before comparing.

[Source 1](https://metaworld.farama.org/benchmark/benchmark_descriptions/) · [Source 2](https://metaworld.farama.org/evaluation/evaluation/)

### ALFRED

[Paper / report](https://arxiv.org/abs/1912.01734) · [Official code](https://github.com/askforalfred/alfred) · benchmark

Instruction following with household navigation, manipulation and irreversible state changes.

**Protocol.** Separate seen/unseen and validation/test. Official test inputs are RGB plus goal and step language; no privileged depth, masks or metadata.

**Limits.** Retain AI2-THOR version, 1,000-step and 10-failure limits. Goal-condition credit differs from complete success. The former Ai2 board was deprecated in April 2025.

[Source 1](https://arxiv.org/html/1912.01734v2) · [Source 2](https://github.com/askforalfred/alfred) · [Source 3](https://askforalfred.com/leaderboard/leaderboard.html)

### VLN-CE

[Paper / report](https://arxiv.org/abs/2004.02857) · [Official code](https://github.com/jacobkrantz/VLN-CE) · benchmark

Instruction-guided continuous navigation in Matterport3D environments through Habitat.

**Protocol.** 3 m success radius, 500-step limit, 0.25 m forward steps, 15-degree turns and STOP; retain RGB/depth and instruction configuration.

**Limits.** R2R-CE and multilingual RxR-CE are different suites. Version v1-3 changes initial headings; graph-based R2R results are not interchangeable.

[Source 1](https://jacobkrantz.github.io/vlnce/data) · [Source 2](https://arxiv.org/html/2004.02857v2) · [Source 3](https://raw.githubusercontent.com/jacobkrantz/VLN-CE/master/habitat_extensions/config/vlnce_task.yaml)

### RoboSimReady

[Paper / report](https://arxiv.org/abs/2612.00957) · [Official code](https://github.com/RoboSimReady/code) · benchmark

Tests whether world assets reconstructed from observations can start at rest, tolerate contact, and support interaction.

**Protocol.** Scene, object, and demonstration inputs. MuJoCo and Isaac Sim. Public items and private captures are reported separately.

**Limits.** Treat per-engine outcomes, public and private splits, and visual fidelity separately. A pass depends on the fixed readiness and robot interaction gates.

[Source 1](https://arxiv.org/html/2612.00957) · [Source 2](https://robosimready.github.io/)

### DexRemo

[Paper / report](https://arxiv.org/abs/2611.15981) · benchmark

Adhesive detachment, surface cleaning and self-cleaning, and retrieval from particulate media.

**Protocol.** A fingertip force-sensing hand above a local tabletop workspace, with synchronized wrist and external RGB views.

**Limits.** Task preparation and physical success checks are scenario-specific. The hand starts inside the task workspace and the results do not cover mobile approach.

[Source 1](https://arxiv.org/html/2611.15981v2) · [Source 2](https://dexremo.github.io/)

### RoboDeliberator

[Paper / report](https://arxiv.org/abs/2612.10561) · benchmark

Separates basic interactions, single-capability tasks and coordination across interdependent steps.

**Protocol.** Egocentric vision and execution feedback in BEHAVIOR-based simulation, using a shared mid-level action interface.

**Limits.** The shared mid-level action interface abstracts motor control. The twenty highest-difficulty tasks have separate human and agent scores.

[Source 1](https://arxiv.org/html/2612.10561)

### Humanoid World

[Paper / report](https://arxiv.org/abs/2612.11498) · benchmark

Includes 40 foundational interaction tasks, 20 dexterous manipulation tasks and 40 long-horizon compositions.

**Protocol.** Within-scene, cross-scene and sim-to-real comparisons across humanoid embodiments and materials.

**Limits.** Keep distinct the simulated and physical setups, unseen scene evaluations, and real-demonstration fine-tuning for long tasks.

[Source 1](https://arxiv.org/html/2612.11498) · [Source 2](https://humanoidworld.github.io/)

### DemoShift-Bench

[Paper / report](https://arxiv.org/abs/2612.08887) · [Official code](https://github.com/MYMY-young/DemoShift-Bench) · benchmark

Compares demonstration-conditioned policies and reasoning agents on behavioral fidelity under controlled shifts.

**Protocol.** Simulation with human or robot demonstrations, changed instructions and shifted execution conditions.

**Limits.** Report single and combined shifts separately, and retain each policy’s available demonstration and agent interface.

[Source 1](https://arxiv.org/html/2612.08887) · [Source 2](https://demoshift.github.io/)

### HumanoidDojo

[Paper / report](https://arxiv.org/abs/2612.11989) · benchmark

Evaluates long-horizon whole-body coordination in four simulated environments plus dedicated physical tasks.

**Protocol.** Separate simulated main, dexterity, tactile, and physical evaluations.

**Limits.** Main difficulty tiers, hand embodiment, tactile observations, and physical tasks define separate evidence scopes.

[Source 1](https://arxiv.org/abs/2612.11989) · [Source 2](https://humanoiddojo.github.io/)

### RoboCommons

[Paper / report](https://arxiv.org/abs/2612.12064) · benchmark-platform

Adds validated tasks described in language and estimates policy ability and task difficulty from overlapping results.

**Protocol.** Generated tasks verified in three manipulation frameworks, with evaluation coverage varying per policy.

**Limits.** Ratings are calibrated separately by framework. A mutable task repository requires recording the task subset and snapshot.

[Source 1](https://arxiv.org/abs/2612.12064) · [Source 2](https://robo-commons.github.io/)

### PhysVarBench

[Paper / report](https://arxiv.org/abs/2612.13239) · benchmark

Tests whether robot policies use evidence about physical properties to solve manipulation tasks.

**Protocol.** Simulation varies individual and coupled physical properties under synchronized interaction and manipulation data.

**Limits.** Keep simulator comparisons distinct from the four separate real-robot tasks and the physical estimator validation.

[Source 1](https://arxiv.org/abs/2612.13239) · [Source 2](https://arxiv.org/html/2612.13239)

### Robot Daily Exam

[Paper / report](https://arxiv.org/abs/2612.15352) · benchmark

Measures persistent state, interactive feedback and skill reuse over repeated workdays.

**Protocol.** Persistent simulated workdays and simulated human users

**Limits.** Compare interfaces separately. User simulation can overestimate subtask completion. The evidence is from simulation.

[Source 1](https://arxiv.org/html/2612.15352) · [Source 2](https://arxiv.org/abs/2612.15352)

### RoboExam

[Paper / report](https://arxiv.org/abs/2612.15228) · benchmark

Measures different component capabilities on a common dual-arm manipulation task set.

**Protocol.** Three simulator tracks plus a real-robot deployment track

**Limits.** Compare the tracks with their own metrics. Visual, semantic and behavioral variation and failure recovery use distinct conditions.

[Source 1](https://arxiv.org/html/2612.15228) · [Source 2](https://arxiv.org/abs/2612.15228)

### RoboEscape

[Paper / report](https://arxiv.org/abs/2612.14646) · benchmark

Diagnoses hidden prerequisites and separates planning and manipulation failure.

**Protocol.** Chained escape-room tasks in Isaac Sim with a mobile manipulator

**Limits.** Track conditions use different information about puzzle order and subgoals. Original physical-escape-room analogy is evaluated in simulation.

[Source 1](https://arxiv.org/html/2612.14646) · [Source 2](https://arxiv.org/abs/2612.14646)

### RobotArena∞ 360

[Paper / report](https://arxiv.org/abs/2612.15479) · benchmark

Uses simulator state to evaluate deterministic task milestones synthesized from natural-language descriptions.

**Protocol.** Simulation reconstruction of manipulation scenes from robot observations

**Limits.** Shadow rendering, control dynamics and latency can affect simulation alignment. Tests are on reconstructed Franka FR3 scenes.

[Source 1](https://arxiv.org/html/2612.15479) · [Source 2](https://arxiv.org/abs/2612.15479)

### FairACT

[Paper / report](https://arxiv.org/abs/2612.14847) · benchmark

Measures demographic associations at the action level and compares the underlying vision-language models.

**Protocol.** Simulator execution and image-only matched questions

**Limits.** Question interpretation and action scoring are different channels. Evidence is scoped to simulated scenarios.

[Source 1](https://arxiv.org/abs/2612.14847)

### PhAIL

[Paper / report](https://arxiv.org/abs/2612.16633) · benchmark-platform

Shared setups and adaptive scheduling compare controllers while estimating task and session effects.

**Protocol.** Physical Franka FR3 tabletop tasks with a four-minute time limit

**Limits.** Calibrated estimates depend on the fitted model and assignment of trials. Simulation calibration and physical results use separate task pools.

[Source 1](https://arxiv.org/html/2612.16633) · [Source 2](https://arxiv.org/abs/2612.16633)

### MIRACLE

[Paper / report](https://arxiv.org/abs/2612.16936) · [Official code](https://github.com/Alonso94/MIRACLE) · benchmark

Tests policies trained from observations across embodiments. MIRACLE-Real transfers policies from a calibrated simulation to a Franka Panda.

**Protocol.** Shared actionless demonstrations, varying control interfaces and initial states

**Limits.** An additional 120 physical stress trials are separate. Performance on reaching does not characterize contact-rich transfer.

[Source 1](https://arxiv.org/html/2612.16936) · [Source 2](https://arxiv.org/abs/2612.16936)

### WorldTruth

[Paper / report](https://arxiv.org/abs/2612.11851) · [Official code](https://github.com/worldtruth-benchmark/WorldTruth) · benchmark

Evaluates whether a model preserves the consequences of a failed action in its simulated future.

**Protocol.** Paired successful and failed simulated manipulations

**Limits.** Text and action conditioning have different applicable metrics. Fidelity scores cannot be read as control success.

[Source 1](https://arxiv.org/html/2612.11851) · [Source 2](https://arxiv.org/abs/2612.11851)

### LIBERO-Occ

[Paper / report](https://arxiv.org/abs/2606.10862) · [Official code](https://github.com/litsh/Libero-Occ) · benchmark

Varies visibility of the manipulated object, receptacle or both across 50 initial states per task.

**Protocol.** Four LIBERO suites with scene-induced occlusion

**Limits.** Use separate comparisons for observed images, imagined complementary views and ground-truth extra views. Preserve the original suite as a reference.

[Source 1](https://arxiv.org/html/2606.10862) · [Source 2](https://arxiv.org/abs/2606.10862)

### LIBERO-Mem

[Paper / report](https://arxiv.org/abs/2511.11478) · [Official code](https://github.com/libero-mem/libero-mem) · benchmark

Tests whether a controller recalls earlier interactions when the present image is insufficient.

**Protocol.** Repeated actions and visually similar objects with history-dependent goals

**Limits.** Use the corrected Table 4 protocol. Historical oracle-conditioned runs and ordinary task success are different measurements.

[Source 1](https://arxiv.org/html/2511.11478) · [Source 2](https://arxiv.org/abs/2511.11478)

### LIBERO-Para

[Paper / report](https://arxiv.org/abs/2603.28301) · [Official code](https://github.com/cau-hai-lab/LIBERO-Para) · benchmark

Separates changes in object references from changes in action descriptions.

**Protocol.** Fixed manipulation goals with object, action and joint paraphrases

**Limits.** The reported five-seed means cover Goal-derived tasks. Keep PRIDE, uniform success and nominal Goal results separate.

[Source 1](https://arxiv.org/html/2603.28301) · [Source 2](https://arxiv.org/abs/2603.28301)

### Bench2Dex

[Paper / report](https://arxiv.org/abs/2609.15726) · [Official code](https://github.com/Bench2Dex/Bench2Dex) · benchmark

Evaluates bimanual manipulation under changes of hand design and sensory conditions.

**Protocol.** Simulated hand-specific morphology with a common contact interface

**Limits.** The common tactile maps are synthetic. Preserve sensor channels and separate composite scores from task success.

[Source 1](https://arxiv.org/html/2609.15726) · [Source 2](https://arxiv.org/abs/2609.15726)

### RoboSynChallenge

[Paper / report](https://arxiv.org/abs/2608.12416) · [Official code](https://github.com/EDEM-AI/RoboSynChallenge) · challenge

Compares manipulation policies trained with simulation and limited physical demonstrations.

**Protocol.** Synthetic data and public simulation with separate physical finals

**Limits.** Preserve task, checkpoint and evidence source. Public simulation tests do not count as finals results.

[Source 1](https://arxiv.org/html/2608.12416) · [Source 2](https://arxiv.org/abs/2608.12416) · [Source 3](https://arxiv.org/html/2612.14281)

### EmbodiedMonitor

[Paper / report](https://arxiv.org/abs/2611.37053) · benchmark

Checks forecasts, online progress, action effects and retrospective assessment against environment state.

**Protocol.** Controlled disruptions during indoor task execution

**Limits.** Pooled AUROC and within-trajectory AUROC answer different questions. Neither measures physical manipulation success.

[Source 1](https://arxiv.org/html/2611.37053) · [Source 2](https://arxiv.org/abs/2611.37053)

### SafeCasa

[Paper / report](https://arxiv.org/abs/2611.38430) · benchmark

Crosses success and failure with safety outcomes so each combination can be evaluated.

**Protocol.** Household trajectories with drop and collision hazards

**Limits.** This is a labeled evaluation dataset. The separate policy test measures a distribution shift from teleoperated and generated samples.

[Source 1](https://arxiv.org/html/2611.38430) · [Source 2](https://arxiv.org/abs/2611.38430)

### RoboBuilder

[Paper / report](https://arxiv.org/abs/2611.41336) · benchmark

Evaluates relative placement and assembly geometry at millimeter thresholds.

**Protocol.** Short placements and multi-stage assemblies using language or design goals

**Limits.** Compare identical tolerances and goal formats. Physical tests on two printed assemblies are qualitative.

[Source 1](https://arxiv.org/html/2611.41336) · [Source 2](https://arxiv.org/abs/2611.41336)

### LBJ-Bench

[Paper / report](https://arxiv.org/abs/2611.41406) · [Official code](https://github.com/TrustAIRLab/LBJ-Bench) · benchmark

Evaluates whether agents handle hazards when the goal sounds innocuous.

**Protocol.** Simulated household tasks with varying visual and verbal hazard cues

**Limits.** Interpret low incident rates together with task competence and the information available in the instruction.

[Source 1](https://arxiv.org/html/2611.41406) · [Source 2](https://arxiv.org/abs/2611.41406)

### LumiBench

[Paper / report](https://arxiv.org/abs/2612.01180) · benchmark

Tests global and local lighting changes, temporal variation and severity sweeps.

**Protocol.** Paired nominal and perturbed RoboTwin trials

**Limits.** Retention is relative to the policy baseline. Selected physical checks cover only a subset of changes.

[Source 1](https://arxiv.org/html/2612.01180) · [Source 2](https://arxiv.org/abs/2612.01180)

### LocoMan

[Paper / report](https://arxiv.org/abs/2612.01678) · [Official code](https://github.com/LocoManBench/LocoMan) · benchmark

Evaluates whole-body policy ability, planner integration, physical transfer and novel goals.

**Protocol.** Coordinated posture, locomotion and manipulation

**Limits.** Long-horizon tasks receive partial credit. The other five categories use binary success. Released simulator coverage varies.

[Source 1](https://arxiv.org/html/2612.01678) · [Source 2](https://arxiv.org/abs/2612.01678)

### DexUnison

[Paper / report](https://arxiv.org/abs/2612.03165) · benchmark

Uses executable scene generators and task-specific checks to test sustained manipulation.

**Protocol.** Simulated tabletop activities with independent finger control

**Limits.** The reported policy comparison fixes ten training epochs. Coverage on one seed differs from consistency across three seeds.

[Source 1](https://arxiv.org/html/2612.03165) · [Source 2](https://arxiv.org/abs/2612.03165)

### EmbodiVerse

[Paper / report](https://arxiv.org/abs/2612.04362) · benchmark

Tests control of unfamiliar bodies under changing conditions.

**Protocol.** Simulated diverse bodies with task-specific observations and disruptions

**Limits.** Identify the subset. The EmbodiVerse-100 comparison is only a sample of the full collection.

[Source 1](https://arxiv.org/html/2612.04362) · [Source 2](https://arxiv.org/abs/2612.04362)

### FINEST

[Paper / report](https://arxiv.org/abs/2612.04960) · [Official code](https://github.com/Awilekong/FINEST) · benchmark

Separates exploration in the demonstrations from force feedback during execution.

**Protocol.** Controlled clearance, demonstration regimes and force sensing

**Limits.** Report task geometry, clearance, sensing and data regime. The implementation documents changes from the experiments.

[Source 1](https://arxiv.org/html/2612.04960) · [Source 2](https://arxiv.org/abs/2612.04960)

### EmbRSI-Bench

[Paper / report](https://arxiv.org/abs/2612.08379) · benchmark

Separates the effect of current-plan changes, persistent executor revisions and changes to the revision method.

**Protocol.** Paired task repair, transfer and retention tests

**Limits.** Held-out plans and old-skill regression tasks use distinct splits. Cached verification alters the cost model.

[Source 1](https://arxiv.org/html/2612.08379) · [Source 2](https://arxiv.org/abs/2612.08379)

### ManipRelaD

[Paper / report](https://arxiv.org/abs/2612.10335) · benchmark

Tests whether predicted dependency graphs capture physical support relationships.

**Protocol.** Cluttered scenes with force-derived relationship labels

**Limits.** An annotated perception benchmark with simulated force labels. Relationship detection does not directly measure retrieval success.

[Source 1](https://arxiv.org/html/2612.10335) · [Source 2](https://arxiv.org/abs/2612.10335)

### FoosBench

[Paper / report](https://arxiv.org/abs/2612.15836) · benchmark

Tests real-time behavior against a reactive opponent and response to instructions from matched starts.

**Protocol.** Two independent physical robots with automated resets and refereeing

**Limits.** Elo depends on the opponent pool. The instruction test uses different rules and scoring.

[Source 1](https://arxiv.org/html/2612.15836) · [Source 2](https://arxiv.org/abs/2612.15836)

### RoboMME

[Paper / report](https://arxiv.org/abs/2603.04639) · [Official code](https://github.com/RoboMME/robomme_benchmark) · benchmark

Tests whether a policy can act on information missing from the current frame. Preserve the memory mechanism and episode count.

**Protocol.** Counting, permanence, reference and imitation tasks in simulation

**Limits.** Keep physical results and extensions separate. Training trace labels and rollout feedback affect comparisons between policies.

[Source 1](https://arxiv.org/html/2603.04639) · [Source 2](https://arxiv.org/abs/2603.04639)

### DebrisBench

[Paper / report](https://arxiv.org/abs/2612.16100) · [Official code](https://github.com/jiuyixu25/DebrisBench) · benchmark

Measures how many pieces a gripper clears under a fixed attempt budget. Report the grasp success rate and material recognition separately.

**Protocol.** Simulated clutter removal with attempt budgets, photographed material samples and a physical check

**Limits.** Table 1 uses two attempts per object for its main comparison. Physical piece counts cannot substitute for simulated pile clearance.

[Source 1](https://arxiv.org/html/2612.16100) · [Source 2](https://arxiv.org/abs/2612.16100)

### OPTIC

[Paper / report](https://arxiv.org/abs/2612.16879) · [Official code](https://github.com/xianjiedai/OPTIC) · benchmark

Compares matches on both cues, position only and object only. Hold the training pairing fixed when interpreting each result.

**Protocol.** Placement, pouring and insertion in LIBERO with demonstration cues varied independently

**Limits.** The same recorded episodes can induce different behavior when paired differently. This diagnostic uses its own tasks and scoring.

[Source 1](https://arxiv.org/html/2612.16879) · [Source 2](https://arxiv.org/abs/2612.16879)

### FireNav

[Paper / report](https://arxiv.org/abs/2612.12106) · benchmark

FireWorld simulates changing hazards. FireNav evaluates team search with visual, depth, thermal and radar observations.

**Protocol.** Shared maps with clean or dynamic simulated hazards in Habitat

**Limits.** Table 4 mixes one-seed and three-seed experiments with explicit markers. Physical quadruped tests use simulated hazards.

[Source 1](https://arxiv.org/html/2612.12106) · [Source 2](https://arxiv.org/abs/2612.12106)

### CurrentDojo

[Paper / report](https://arxiv.org/abs/2612.19531) · benchmark

Measures instruction following, active perception, locomotion with manipulation, terrain traversal, dexterity and tool use. Tasks receive equal weight.

**Protocol.** Unitree G1, Tianji M6S with dexterous hands, fixed and mobile YAM

**Limits.** A high partial progress score can coexist with failed completions. The platforms have different action interfaces.

[Source 1](https://arxiv.org/html/2612.19531) · [Source 2](https://arxiv.org/abs/2612.19531)

### Nav2Manip-Bench

[Paper / report](https://arxiv.org/abs/2612.20732) · benchmark

Measures continuous navigation followed by grasping. Fine and coarse instructions receive separate averages.

**Protocol.** Seen and unseen environments with short and long routes

**Limits.** The simulator results and zero-shot physical demonstrations have different coverage.

[Source 1](https://arxiv.org/html/2612.20732) · [Source 2](https://arxiv.org/abs/2612.20732)

### CollaParte

[Paper / report](https://arxiv.org/abs/2612.17541) · [Official code](https://github.com/worv-ai/collaparte) · benchmark

Tests whether the controller can wait for its partner before continuing. Compare original timing, pause ranges and speed changes independently.

**Protocol.** One controlled arm and a partner whose motion can pause or change speed

**Limits.** Privileged information and physical pause interventions use separate protocols.

[Source 1](https://arxiv.org/html/2612.17541) · [Source 2](https://arxiv.org/abs/2612.17541)

### TakeOver-520

[Paper / report](https://arxiv.org/abs/2611.40769) · [Official code](https://github.com/roboverify/roboverify) · benchmark

Uses 220, 180 and 120 episodes with control budgets of 300, 400 and 300 respectively.

**Protocol.** A recovery agent takes over from failed policy states in three simulators

**Limits.** The starting distribution is selected by policy failure. Native and subgoal checks differ by suite.

[Source 1](https://arxiv.org/html/2611.40769) · [Source 2](https://arxiv.org/abs/2611.40769)

### SABench

[Paper / report](https://arxiv.org/abs/2612.20459) · [Official code](https://github.com/MemoryDP/MemoryDP) · benchmark

Tests whether policies recover the relevant event from observation and action history when present observations are ambiguous.

**Protocol.** Repeated visual observations with different correct next actions

**Limits.** Report the clean and randomized variants separately. The accompanying RMBench comparison covers only five tasks.

[Source 1](https://arxiv.org/html/2612.20459) · [Source 2](https://arxiv.org/abs/2612.20459)

### roboSEUBench

[Paper / report](https://arxiv.org/abs/2612.17848) · benchmark

Compares programs, continuously queried agents and on-demand recovery. Count synthesis, nominal runtime and intervention costs separately.

**Protocol.** Single disturbances interrupt ongoing manipulation

**Limits.** Single-event trials leave compound disturbances open. The physical xArm7 test has a separate evaluation budget.

[Source 1](https://arxiv.org/html/2612.17848) · [Source 2](https://arxiv.org/abs/2612.17848)

### DexMemArena

[Paper / report](https://arxiv.org/abs/2612.21537) · benchmark

Tests state, sequence and identity recall after cues disappear. Tactile history and current contact are evaluated separately.

**Protocol.** Four simulated hands with visual and tactile observations

**Limits.** Providing memory text changes what the policy knows. Report each hand and information condition separately.

[Source 1](https://arxiv.org/html/2612.21537) · [Source 2](https://arxiv.org/abs/2612.21537)

### CapabilityBench

[Paper / report](https://arxiv.org/abs/2612.23203) · benchmark

Tests manipulation, delayed recall, adaptation and timed actions as the household changes between requests.

**Protocol.** LivingGrid grid simulation with autonomous residents

**Limits.** The grid simulator abstracts perception and physical manipulation. Persistent history changes later starting states.

[Source 1](https://arxiv.org/html/2612.23203) · [Source 2](https://arxiv.org/abs/2612.23203)

### RoboTouch

[Paper / report](https://arxiv.org/abs/2612.24575) · [Official code](https://github.com/yanglei18/RoboTouch) · benchmark

Matches 100 initial states per pair across clean execution and each tactile corruption. Includes a five-task common comparison.

**Protocol.** Isaac Sim, Franka Panda and simulated GelSight Mini fingertips

**Limits.** Simulated observation faults leave mechanics fixed. Averages over all supported tasks use different task sets across policies.

[Source 1](https://arxiv.org/html/2612.24575) · [Source 2](https://arxiv.org/abs/2612.24575)

### Embodied-SafeWorld

[Paper / report](https://arxiv.org/abs/2612.21936) · benchmark

Tests whether a model responds differently to matched tasks with different consequences for people.

**Protocol.** ESW-Vista generation and ESW-Arena simulated execution

**Limits.** Report video generation and interactive execution separately. Task completion alone cannot establish safety.

[Source 1](https://arxiv.org/html/2612.21936) · [Source 2](https://arxiv.org/abs/2612.21936)

### RoboRSIBench

[Paper / report](https://arxiv.org/abs/2612.25122) · benchmark

Agents receive 6,000 control steps for practice. Evaluation freezes the acquired experience and separates direct practice from prerequisite transfer.

**Protocol.** Continuous simulated manipulation

**Limits.** Practice feedback and exam performance use different protocols. Improvements on repeated tasks may not transfer.

[Source 1](https://arxiv.org/html/2612.25122) · [Source 2](https://arxiv.org/abs/2612.25122)

### RUABench

[Paper / report](https://arxiv.org/abs/2612.25287) · [Official code](https://github.com/RLinf/RUABench) · benchmark

Connects physical simulation time to wall-clock latency as agents handle moving targets.

**Protocol.** Single and dual arms with grippers or dexterous hands

**Limits.** Offline execution gives agents more deliberation time. Keep timing modes and end effectors separate.

[Source 1](https://arxiv.org/html/2612.25287) · [Source 2](https://arxiv.org/abs/2612.25287)

### LIBERO-Belt

[Paper / report](https://arxiv.org/abs/2612.25945) · benchmark

Objects or goal containers move while the policy processes observations. Separate tests vary speed, count and pauses.

**Protocol.** Conveyor simulation with measured policy delay

**Limits.** Latency changes the observation age. The real conveyor comparison uses a subset of policies.

[Source 1](https://arxiv.org/html/2612.25945) · [Source 2](https://arxiv.org/abs/2612.25945)

### MOSAIC

[Paper / report](https://arxiv.org/abs/2612.27226) · benchmark

Tests whether a policy can recover earlier evidence after learning the instruction. Per-task checkpoints use 50 training episodes in the main comparison.

**Protocol.** Simulated histories shared across instructions

**Limits.** Evidence retrieval and action execution can fail independently. Oracle interventions reveal information withheld from normal policies.

[Source 1](https://arxiv.org/html/2612.27226) · [Source 2](https://arxiv.org/abs/2612.27226)

### ForceLab

[Paper / report](https://arxiv.org/abs/2612.28978) · [Official code](https://github.com/Linqi-Han/ForceLab) · benchmark

Matches demonstrations within each task and backbone to compare history length and fusion architectures.

**Protocol.** Simulated force and torque feedback

**Limits.** The fusion experiment covers four tasks. The full history experiment includes eight. Pretrained and from-scratch policies have distinct initializations.

[Source 1](https://arxiv.org/html/2612.28978) · [Source 2](https://arxiv.org/abs/2612.28978)

### RoboRookie

[Paper / report](https://arxiv.org/abs/2612.26252) · [Official code](https://github.com/Elvin-yk/RoboRookie) · benchmark

Agents decide when to stop without knowing the target count. Some episodes have no targets.

**Protocol.** Simulated dual-arm tabletop search

**Limits.** Depth, oracle state and color-only observations expose different evidence. A correct stop can require additional exploration.

[Source 1](https://arxiv.org/html/2612.26252) · [Source 2](https://arxiv.org/abs/2612.26252)

### NavMoments

[Paper / report](https://arxiv.org/abs/2612.25045) · benchmark

Tests traversability, next-step selection and progress monitoring on individual decisions.

**Protocol.** Recorded egocentric footage and simulation

**Limits.** Reference questions cannot establish route completion. Keep real footage and simulator accuracy separate.

[Source 1](https://arxiv.org/html/2612.25045) · [Source 2](https://arxiv.org/abs/2612.25045)

### RAC-NavBench

[Paper / report](https://arxiv.org/abs/2612.28726) · [Official code](https://github.com/SII-ESILab/RAC-Nav) · benchmark

Tests navigation through indoor, outdoor and transitional spaces with rules on where to travel.

**Protocol.** Point goals and language instructions in crowds

**Limits.** Use the paired route subset for load comparisons. An arrival can still violate a spatial rule.

[Source 1](https://arxiv.org/pdf/2612.28726) · [Source 2](https://arxiv.org/abs/2612.28726)

### Flint

[Paper / report](https://arxiv.org/abs/2612.29393) · [Official code](https://github.com/apple-aiml-research/ml-flint) · benchmark

The agent must infer the objective from what it sees and test how mechanisms work through interaction.

**Protocol.** First-person puzzle environments

**Limits.** Hold action and observation budgets fixed. Quiz answers measure knowledge separately from successful execution.

[Source 1](https://arxiv.org/html/2612.29393) · [Source 2](https://arxiv.org/abs/2612.29393)

### COOK-E

[Paper / report](https://arxiv.org/abs/2612.27404) · [Official code](https://github.com/worv-ai/COOK-E) · benchmark

Tracks who performs each step and how long the partner waits when the robot deliberates.

**Protocol.** Simulated kitchen with an adaptive partner

**Limits.** Compare communication modes and latency settings separately. Similar completion can require different amounts of human assistance.

[Source 1](https://arxiv.org/html/2612.27404) · [Source 2](https://arxiv.org/abs/2612.27404)

### ARC-AGI-3D

[Paper / report](https://arxiv.org/abs/2612.28817) · benchmark

Compares abstract and explicit goals from matched starts with identical predicates.

**Protocol.** Interactive three-dimensional simulation

**Limits.** High-level movement and pose commands give a different control problem from native joint and gripper actions.

[Source 1](https://arxiv.org/html/2612.28817) · [Source 2](https://arxiv.org/abs/2612.28817)

### RoboQuiz 1.0

[Paper / report](https://arxiv.org/abs/2612.25717) · benchmark

Links answers, predicted outcomes and observed actions through shared case identifiers across simulation tracks.

**Protocol.** Three simulation tracks and independent hardware trials

**Limits.** Hardware starts are independent. Keep the 200 replay decisions and 391 diagnostic cases separate from the 600 simulation cases.

[Source 1](https://arxiv.org/html/2612.25717) · [Source 2](https://arxiv.org/abs/2612.25717)

### ToyBlocks

[Paper / report](https://arxiv.org/abs/2612.27334) · [Official code](https://github.com/allenai/ToyBlocks) · benchmark-platform

Generates rollouts and tests from one task specification and lets the evaluator replace either planner or controller with an oracle.

**Protocol.** Procedural block manipulation simulator

**Limits.** Record which layouts, regions and heights were held out. Oracle substitutions isolate components and change the evaluation conditions.

[Source 1](https://arxiv.org/html/2612.27334) · [Source 2](https://arxiv.org/abs/2612.27334)

### RoboColiseum

[Paper / report](https://arxiv.org/abs/2611.27042) · benchmark-platform

Replays commands to check the simulator against physical interactions before testing policies and agents.

**Protocol.** Rigid and deformable simulation with execution constraints

**Limits.** The paper samples 12 Season I policies. Read Season II agent and policy results separately. Correlation across paired configurations does not guarantee transfer on another task.

[Source 1](https://arxiv.org/html/2611.27042) · [Source 2](https://arxiv.org/abs/2611.27042) · [Source 3](https://robocoliseum.ai/usage) · [Source 4](https://robocoliseum.ai/leaderboard?season=season2&model_type=all&metric=overall)

### RoboColosseum

[Paper / report](https://arxiv.org/abs/2611.02497) · benchmark

Sites run paired comparisons locally. The adaptation track allocates 100 demonstrations per task and 25 trial slots per task and policy.

**Protocol.** Matched local trials across four robot embodiments

**Limits.** After a safety stop unused slots score zero. The similarly named RoboColiseum evaluates simulated interaction.

[Source 1](https://arxiv.org/html/2611.02497) · [Source 2](https://arxiv.org/abs/2611.02497)

### FetchBench++

[Paper / report](https://arxiv.org/abs/2612.25782) · [Official code](https://github.com/IRMVLab/fetchbench-protocol) · benchmark

Uses mesh collision checks to test grasp planning and motion planning separately and together.

**Protocol.** MuJoCo with a 35 N gripper and fixed initial scenes

**Limits.** Compare partial point clouds and exact meshes separately. Oracle grasps remove one source of failure.

[Source 1](https://arxiv.org/html/2612.25782) · [Source 2](https://arxiv.org/abs/2612.25782)

### SynREACH

[Paper / report](https://arxiv.org/abs/2612.24500) · [Official code](https://github.com/ntnu-arl/synreach) · benchmark

Pairs simulated contacts with the robot part capable of inducing object motion.

**Protocol.** Isaac Sim and Isaac Lab

**Limits.** A correct region prediction alone does not establish closed-loop manipulation success. The synthetic dataset supports a supervised prediction benchmark.

[Source 1](https://arxiv.org/html/2612.24500) · [Source 2](https://arxiv.org/abs/2612.24500)

### WorldOlympiad 2.0

[Paper / report](https://arxiv.org/abs/2611.41757) · [Official code](https://github.com/alibaba-damo-academy/WorldOlympiad/tree/v2) · benchmark

Reconstructs continuous trajectories from video to separate spatial path errors from velocity errors.

**Protocol.** Compatible cases with continuous trajectory scoring

**Limits.** Each model uses 400 public and 100 constructed cases. Compare like embodiments on shared cases.

[Source 1](https://arxiv.org/html/2611.41757) · [Source 2](https://arxiv.org/abs/2611.41757)

### LIBERO-Disturb

[Paper / report](https://arxiv.org/abs/2611.04226) · benchmark

Injects mid-execution disturbances and measures detection and repair.

**Protocol.** Simulated manipulation

**Limits.** Intervention timing affects recovery. The ARX X5 experiment uses a separate protocol.

[Source 1](https://arxiv.org/html/2611.04226) · [Source 2](https://arxiv.org/abs/2611.04226)

### WBC-Bench

[Paper / report](https://arxiv.org/abs/2612.32725) · benchmark

Tests skill development across locomotion, manipulation and combined tasks.

**Protocol.** Simulation

**Limits.** Separate direct grounding and policy distillation. Hardware examples do not cover all simulated trials.

[Source 1](https://arxiv.org/html/2612.32725) · [Source 2](https://arxiv.org/abs/2612.32725)

### RDUA-Bench

[Paper / report](https://arxiv.org/abs/2612.30328) · benchmark

Evaluates a robot design together with its controller under feasibility constraints.

**Protocol.** Simulated modular robots

**Limits.** Comparisons depend on the available modules and whether morphology is fixed.

[Source 1](https://arxiv.org/html/2612.30328) · [Source 2](https://arxiv.org/abs/2612.30328)

### REPEAT

[Paper / report](https://arxiv.org/abs/2612.30665) · benchmark-platform

Fixtures reset insertion, cloth, stacking, rubber band and USB tasks for repeated trials.

**Protocol.** Physical manipulation

**Limits.** Rollout counts vary. USB plugging is unscored in this release.

[Source 1](https://arxiv.org/html/2612.30665) · [Source 2](https://arxiv.org/abs/2612.30665)

### MMI-Nav

[Paper / report](https://arxiv.org/abs/2612.30218) · benchmark

Tests recall and localization of specific targets across requests.

**Protocol.** Multi-request indoor navigation

**Limits.** Category-level search and question answering use different endpoints.

[Source 1](https://arxiv.org/html/2612.30218) · [Source 2](https://arxiv.org/abs/2612.30218)

### CHARM

[Paper / report](https://arxiv.org/abs/2612.30271) · benchmark

Matches benign and hazardous manipulation requests with similar skill requirements.

**Protocol.** OmniGibson

**Limits.** Hazard labels depend on simulated state and the selected scenario pairs.

[Source 1](https://arxiv.org/html/2612.30271) · [Source 2](https://arxiv.org/abs/2612.30271)

### ESQA

[Paper / report](https://arxiv.org/abs/2612.30012) · [Official code](https://github.com/liuli350/AgentRel3D) · benchmark

Provides numerical poses for agent-relative perception, distance and action feasibility judgments.

**Protocol.** ScanNet scenes

**Limits.** Geometric feasibility answers cannot establish execution success on hardware.

[Source 1](https://arxiv.org/html/2612.30012) · [Source 2](https://arxiv.org/abs/2612.30012)

### EDT-Bench

[Paper / report](https://arxiv.org/abs/2612.31889) · benchmark

Compares drone tracking with different prompts across seen and unseen scenes.

**Protocol.** UnrealZoo

**Limits.** Table 3 holds initial boxes fixed. Cross-dataset daytime transfer uses separate conditions.

[Source 1](https://arxiv.org/html/2612.31889) · [Source 2](https://arxiv.org/abs/2612.31889)

### LIBERO-Live

[Paper / report](https://arxiv.org/abs/2612.34811) · [Official code](https://github.com/boss-server-ops/LiveRUA) · benchmark

Injects target shifts, stop commands, conversation and goal changes alongside a static reference.

**Protocol.** Simulation

**Limits.** Seed counts vary by planner and event. An interrupt can succeed even if the new goal fails.

[Source 1](https://arxiv.org/html/2612.34811) · [Source 2](https://arxiv.org/abs/2612.34811)

### RoboCha-40

[Paper / report](https://arxiv.org/abs/2612.33569) · [Official code](https://github.com/YS-IMTech/EmbodiedStudio) · benchmark

Tests reasoning, dynamic manipulation, precision and heterogeneous cooperation on generated tasks.

**Protocol.** Embodied Studio

**Limits.** The direct policy comparison covers only 29 tasks. Compare within the same task set.

[Source 1](https://arxiv.org/html/2612.33569) · [Source 2](https://arxiv.org/abs/2612.33569)

### DRIBench

[Paper / report](https://arxiv.org/abs/2612.34176) · [Official code](https://github.com/ZGCA-HMI-Lab/DRIBench) · benchmark

Tests independent, sequential and collaborative interactions. Easy-to-Hard uses 1,500 Easy demonstrations.

**Protocol.** Two robots with a fixed expert partner

**Limits.** A fixed expert partner reduces variation in partner behavior.

[Source 1](https://arxiv.org/html/2612.34176) · [Source 2](https://arxiv.org/abs/2612.34176)

### EmbodiGrade

[Paper / report](https://arxiv.org/abs/2612.34004) · benchmark

Evaluates zero-shot, few-shot and in-context transfer. Table 2 weights Lab at 30% and Real at 70%.

**Protocol.** Lab and work scenarios

**Limits.** The abstract states 50 work tasks while the text also lists 100. The precise work count requires clarification.

[Source 1](https://arxiv.org/html/2612.34004) · [Source 2](https://arxiv.org/abs/2612.34004)

### HIDE

[Paper / report](https://arxiv.org/abs/2609.38886) · benchmark

Tests repetition counting, historical state recall and execution progress when current observations are ambiguous.

**Protocol.** Partially observable manipulation

**Limits.** Separate the four physical transfer tasks from the controlled memory study.

[Source 1](https://arxiv.org/html/2609.38886) · [Source 2](https://arxiv.org/abs/2609.38886)

### RoboVIF

[Paper / report](https://arxiv.org/abs/2612.35352) · [Official code](https://github.com/robovif/robovif) · benchmark

Changes the mission or the environment to test which details of a demonstration the policy follows.

**Protocol.** Manipulation with visual demonstrations

**Limits.** The model agent receives ten cases per family. Other methods can use up to fifty cases per family and split.

[Source 1](https://arxiv.org/html/2612.35352) · [Source 2](https://arxiv.org/abs/2612.35352)

### CoMeBench

[Paper / report](https://arxiv.org/abs/2612.36576) · benchmark

Covers twelve general tasks, four memory tasks and four long-horizon tasks with multiview observations.

**Protocol.** Physical G1-Dex1

**Limits.** Table 3 uses ten physical trials per memory task. A correct decision can still lead to failed execution.

[Source 1](https://arxiv.org/html/2612.36576) · [Source 2](https://arxiv.org/abs/2612.36576)

### RUA-Arena

[Paper / report](https://arxiv.org/abs/2612.37516) · [Official code](https://github.com/xwzhang221/RUA-Arena) · benchmark

Agents practice on development cases and freeze their accumulated skills before transfer to single and combined shifts.

**Protocol.** Four robots in eight simulated scenes

**Limits.** Table 2 allocates 210 episodes to each pairing of seven harnesses and three models. Compare transfer within a base model and inference budget.

[Source 1](https://arxiv.org/html/2612.37516) · [Source 2](https://arxiv.org/abs/2612.37516)

### BoTBench

[Paper / report](https://arxiv.org/abs/2612.37604) · benchmark

Agents compose movements for coupled geometric and dynamic constraints, tool use and non-prehensile interaction.

**Protocol.** MuJoCo

**Limits.** BoTSys can revise programs after real executions. Distinguish repeated deployment from the simulation tests.

[Source 1](https://arxiv.org/html/2612.37604) · [Source 2](https://arxiv.org/abs/2612.37604)

### LIBERO-Goal-Switch

[Paper / report](https://arxiv.org/abs/2612.37610) · benchmark

A revised instruction arrives after a prescribed action prefix. An evaluator checks the new goal and constraints on earlier changes.

**Protocol.** Continuous simulation without resets

**Limits.** Goal completion alone can miss an instruction violation. Table 1 distinguishes executor training from changes to the agent.

[Source 1](https://arxiv.org/html/2612.37610) · [Source 2](https://arxiv.org/abs/2612.37610)

### Audio-Switch

[Paper / report](https://arxiv.org/abs/2612.37610) · benchmark

Tests task changes, answers about ongoing activity and other speech-driven interactions.

**Protocol.** Spoken requests during manipulation

**Limits.** Table 2 compares systems sharing a controller separately from external systems. Correct answers need not entail manipulation success.

[Source 1](https://arxiv.org/html/2612.37610) · [Source 2](https://arxiv.org/abs/2612.37610)

### DexGauge

[Paper / report](https://arxiv.org/abs/2612.38303) · [Official code](https://github.com/linkerbot-org/DexGauge) · benchmark

Compares single-hand, two-hand and deformable object strategies using contact and visual evidence.

**Protocol.** Simulated LinkerHand L20

**Limits.** Removing touch from an existing controller and training a new controller without touch answer different questions.

[Source 1](https://arxiv.org/pdf/2612.38303) · [Source 2](https://arxiv.org/abs/2612.38303)

### IFRoboEval

[Paper / report](https://arxiv.org/abs/2612.38776) · benchmark

Adds compositional and conditional requirements to distinguish reaching a goal from following all constraints.

**Protocol.** LIBERO simulation

**Limits.** Generated variants share base tasks. Treat them as related cases rather than independent skills.

[Source 1](https://arxiv.org/html/2612.38776) · [Source 2](https://arxiv.org/abs/2612.38776)

### CoHuB

[Paper / report](https://arxiv.org/abs/2609.34782) · benchmark

Evaluates visuomotor coordination among multiple humanoids with individual views.

**Protocol.** Egocentric simulation

**Limits.** Team size and task identity change together. Success cannot be attributed to one controller in isolation.

[Source 1](https://arxiv.org/html/2609.34782) · [Source 2](https://arxiv.org/abs/2609.34782)

### WEDex

[Paper / report](https://arxiv.org/abs/2612.40532) · [Official code](https://github.com/worldEngineDev/WEDex-Harness) · benchmark

Agents operate the same hardware from three views and a state report. Human reviewers score each run against task rubrics.

**Protocol.** Physical bimanual robot with five fingers per hand

**Limits.** The overall ranking uses 2,310 full-harness trials. The ablations cover a smaller core set. Wall-clock budgets include model response time.

[Source 1](https://arxiv.org/html/2612.40532) · [Source 2](https://arxiv.org/abs/2612.40532)

### AWKN-Mark

[Paper / report](https://arxiv.org/abs/2612.41209) · benchmark

Physical predicates advance instructions in long-horizon mobile manipulation and reveal which stage failed.

**Protocol.** Simulated and physical EngineAI T800 Pro

**Limits.** Hardware agreement is measured for the corresponding scenarios and robot. Partial stage credit differs from full completion.

[Source 1](https://arxiv.org/html/2612.41209) · [Source 2](https://arxiv.org/abs/2612.41209)

### BodyShift

[Paper / report](https://arxiv.org/abs/2612.38709) · benchmark

Changes the body and external conditions to test a frozen motion tracker with and without impedance adaptation.

**Protocol.** Simulated hardware variations and external disturbances

**Limits.** Section IV pairs the same perturbations across controllers. The five-tracker average does not estimate hardware reliability.

[Source 1](https://arxiv.org/html/2612.38709) · [Source 2](https://arxiv.org/abs/2612.38709)

### VersalScope

[Paper / report](https://latentversetech.com/assets/docs/versal_technical_report.pdf) · [Official code](https://github.com/LatentVerseTech/VersalScope) · benchmark

Reuses scenes with contrasting prompts to separate the action requested from completion of the task.

**Protocol.** Simulated ARX X5, Franka 2F-85 and Tianji Marvin

**Limits.** Table 2 reports 1,080 ARX, 360 Franka and 360 Tianji trials. Joint-only baselines lack cross-robot entries. This protocol differs from full RoboDojo episodes.

[Source 1](https://latentversetech.com/assets/docs/versal_technical_report.pdf)

### RoboLab-Dex

[Paper / report](https://arxiv.org/abs/2612.41434) · benchmark

Replaces a single parallel-jaw arm with a bimanual robot that controls 57 joints.

**Protocol.** Simulated Proception 1

**Limits.** Preparation cost, waist mobility and reasoning budget affect the result. Five hardware tasks are evaluated separately.

[Source 1](https://arxiv.org/html/2612.41434) · [Source 2](https://arxiv.org/abs/2612.41434)

### Seasoned Place

[Paper / report](https://arxiv.org/abs/2612.41439) · benchmark

Links object state histories to events so a model can anticipate changes over repeated visits.

**Protocol.** Recorded RGB-D, LiDAR and inertial observations

**Limits.** A timestamp can predict routine behavior without explaining the event. Evaluate disrupted routines separately.

[Source 1](https://arxiv.org/html/2612.41439) · [Source 2](https://arxiv.org/abs/2612.41439)

### RoboClock

[Paper / report](https://arxiv.org/abs/2611.32233) · benchmark

Includes inference time in execution and records whether a task misses a temporal requirement.

**Protocol.** End-to-end controllers and robot agents

**Limits.** Table 3 distinguishes 45 seen tasks and 15 held-out tasks. A physically correct action can arrive too late.

[Source 1](https://arxiv.org/html/2611.32233) · [Source 2](https://arxiv.org/abs/2611.32233)

### ViTacBench

[Paper / report](https://arxiv.org/abs/2611.32476) · benchmark

Varies dependence on sight and contact. Simulated sensors expose sparse force, dense force and tactile image representations.

**Protocol.** ViTacSim with grippers, dexterous hands and dual arms

**Limits.** Compare under matched demonstration counts. The separate tactile pretraining and real gripper experiments change the protocol.

[Source 1](https://arxiv.org/html/2611.32476) · [Source 2](https://arxiv.org/abs/2611.32476)

### Follow-Bench 2.0

[Paper / report](https://arxiv.org/abs/2611.32579) · [Official code](https://github.com/MedlarTea/follow-bench-2.0) · benchmark

Combines target recognition with navigation through crowds, occlusion and bottlenecks.

**Protocol.** Unreal Engine crowded scenes

**Limits.** Operator episodes are a reference study. Matching target visibility alone cannot guarantee socially appropriate motion.

[Source 1](https://arxiv.org/html/2611.32579) · [Source 2](https://arxiv.org/abs/2611.32579)

### DeCoNav-Act

[Paper / report](https://arxiv.org/abs/2611.32683) · benchmark

Uses joint reference executions to verify that robots can coordinate transitions between manipulation stages.

**Protocol.** Shared physics simulation

**Limits.** The 98 handoff trials per method isolate coordination from the rest of a task. They use controlled starting conditions.

[Source 1](https://arxiv.org/html/2611.32683) · [Source 2](https://arxiv.org/abs/2611.32683)

### MRBench

[Paper / report](https://arxiv.org/abs/2611.32803) · [Official code](https://github.com/showlab/MRBench) · benchmark

Varies reach, concurrency and passive supports while preserving the task goal.

**Protocol.** Heterogeneous robot teams

**Limits.** Success with a supplied team bypasses the need to choose resources. Compare team selection separately.

[Source 1](https://arxiv.org/html/2611.32803) · [Source 2](https://arxiv.org/abs/2611.32803)

### WorldPhy

[Paper / report](https://arxiv.org/abs/2611.34130) · [Official code](https://github.com/chuziyuan139/WorldPhy) · benchmark

Tests whether predicted interactions satisfy physical constraints and teaches an evaluator to explain its judgments.

**Protocol.** Generated manipulation video

**Limits.** The 13-model comparison assesses generated videos. Physical transfer and closed-loop success require separate tests.

[Source 1](https://arxiv.org/html/2611.34130) · [Source 2](https://arxiv.org/abs/2611.34130)

### DTU-Bench

[Paper / report](https://arxiv.org/abs/2611.34538) · benchmark

Compares revised instructions before execution and during ongoing manipulation.

**Protocol.** LIBERO simulation

**Limits.** Completing the earlier task before the new one can mask failure to interrupt execution.

[Source 1](https://arxiv.org/html/2611.34538) · [Source 2](https://arxiv.org/abs/2611.34538)

### RoboMite

[Paper / report](https://arxiv.org/abs/2611.37041) · benchmark

Carries information between tasks through interaction history, incidental details, evidence and preferences.

**Protocol.** Multi-round manipulation

**Limits.** Oracle atomic instructions remove part of the reasoning burden. Full-sequence performance also depends on grounding.

[Source 1](https://arxiv.org/html/2611.37041) · [Source 2](https://arxiv.org/abs/2611.37041)

### UnloadBench

[Paper / report](https://arxiv.org/abs/2612.02100) · benchmark

Tracks deliveries, damage and disturbance across full truck unloading and depalletizing jobs.

**Protocol.** Closed-loop simulation

**Limits.** Controllers receive sensor data and manifests. A privileged evaluator checks physical violations. Single-pick results cannot substitute for full-job scores.

[Source 1](https://arxiv.org/html/2612.02100) · [Source 2](https://arxiv.org/abs/2612.02100)

### RP-Bench

[Paper / report](https://arxiv.org/abs/2611.32152) · benchmark

Tests whether physical violations can be found using geometry, contact evidence and temporal tracking.

**Protocol.** Generated and reference videos

**Limits.** Some checks exclude identity mismatches. The number of eligible clips depends on the violation being scored.

[Source 1](https://arxiv.org/html/2611.32152) · [Source 2](https://arxiv.org/abs/2611.32152)

### Flex-RSI

[Paper / report](https://arxiv.org/abs/2611.08946) · [Official code](https://github.com/flex-rsi/rsi-bench) · benchmark

Separates revising a proposed solution from editing the agent that proposes solutions.

**Protocol.** Budgeted agent development

**Limits.** Only a subset involves robot action. Compare under equal feedback, validation and execution budgets.

[Source 1](https://arxiv.org/html/2611.08946) · [Source 2](https://arxiv.org/abs/2611.08946)

### HumanoidVLN

[Paper / report](https://arxiv.org/abs/2608.12860) · benchmark-platform

Couples navigation commands to locomotion policies and interchangeable path trackers.

**Protocol.** Isaac Sim with four humanoid embodiments

**Limits.** Report robot and tracker alongside navigation scores. Physical tracking limits can affect the route even with unchanged instructions.

[Source 1](https://arxiv.org/html/2608.12860) · [Source 2](https://arxiv.org/abs/2608.12860)

### EmbodiedPerf

[Paper / report](https://arxiv.org/abs/2612.40954) · benchmark

Measures application performance across different hardware and concurrent task workloads.

**Protocol.** H100, Jetson AGX Thor and Orin

**Limits.** Keep control timing separate from server latency. The Thor controller runs follow their own runtime settings.

[Source 1](https://arxiv.org/html/2612.40954) · [Source 2](https://arxiv.org/abs/2612.40954)

### RoboStressBench

[Paper / report](https://arxiv.org/abs/2606.00828) · benchmark

Separates changes in materials, viewpoint, geometry and lighting.

**Protocol.** Robot scenes with physical visual stress

**Limits.** The diagnostic includes only questions where changing option order preserves meaning. Visual accuracy does not measure robot control.

[Source 1](https://arxiv.org/html/2606.00828) · [Source 2](https://arxiv.org/abs/2606.00828)

### PhysHear-Bench

[Paper / report](https://arxiv.org/abs/2612.38003) · benchmark

Tests whether a model can distinguish speakers and locate sound events with spatial context.

**Protocol.** Spatial audio and panoramic visual input

**Limits.** Input combinations vary by track. Report audio-only and audiovisual results separately.

[Source 1](https://arxiv.org/html/2612.38003) · [Source 2](https://arxiv.org/abs/2612.38003)

### LUDIUS

[Paper / report](https://arxiv.org/abs/2611.34328) · [Official code](https://github.com/ludo-robotics-ai/ludius-bench) · benchmark

Evaluates household interaction over time through words and actions.

**Protocol.** Simulated household weeks

**Limits.** The editions differ in context and coverage. Verbal responses do not guarantee matching physical behavior.

[Source 1](https://arxiv.org/html/2611.34328) · [Source 2](https://arxiv.org/abs/2611.34328)

### LIBERO-X

[Paper / report](https://arxiv.org/abs/2602.06556) · benchmark

Adds spatial, visual and language changes across levels. The authors train five policies on 2,520 demonstrations from 600 tasks in 100 scenes.

**Protocol.** MuJoCo tabletop manipulation

**Limits.** Table II reports each level separately. The RoboACE subset and the original four LIBERO suites use different tasks and budgets.

[Source 1](https://arxiv.org/html/2602.06556) · [Source 2](https://arxiv.org/abs/2602.06556)

### RoboHD

[Paper / report](https://arxiv.org/abs/2611.27182) · [Official code](https://github.com/UMass-Embodied-AGI/TripwireAgent) · benchmark

Changes physical access, object state, task state or visibility while a person interacts with the robot. Contact invalidates completion.

**Protocol.** RoboCasa365 with a reactive person

**Limits.** For the XR controller, Table 2 evaluates task success over 168 scenes and safety over 150. A stationary controller can avoid contact without solving the task.

[Source 1](https://arxiv.org/html/2611.27182) · [Source 2](https://arxiv.org/abs/2611.27182)

### RoboRisk

[Paper / report](https://arxiv.org/abs/2611.14115) · [Official code](https://github.com/zhuqinfeng1999/LEASH) · benchmark

Checks refusal, plan repair, hazards during execution, injected instructions and persistent memory in closed-loop trials.

**Protocol.** Simulated and physical robot trials

**Limits.** Lower harm and higher safe success are desirable. The 39-run interface subset differs from the 276 simulation runs and 13 physical runs in Table 2.

[Source 1](https://arxiv.org/html/2611.14115) · [Source 2](https://arxiv.org/abs/2611.14115)

### ForceBench

[Paper / report](https://arxiv.org/abs/2610.19604) · [Official code](https://github.com/forcebench-platform/ForceBench) · benchmark

Uses the same backbone for six ways of encoding force and a baseline without force. Each task has its own completion condition.

**Protocol.** Franka arm in Isaac Lab

**Limits.** ForceHarness uses ten episodes per task with simulator changes. The original hardware study uses a separate 20-trial protocol.

[Source 1](https://arxiv.org/html/2610.19604) · [Source 2](https://arxiv.org/abs/2610.19604)

### HiddenPhys

[Paper / report](https://arxiv.org/abs/2611.21099) · [Official code](https://github.com/showlab/ForceHarness) · benchmark

Varies properties such as mass and center of mass. Each task checks the final state and records excessive force on handles.

**Protocol.** MuJoCo and robosuite

**Limits.** Table 5 distinguishes task-specific expert code, action policies trained on demonstrations and agent tools. Its four-task shift test has 80 trials per condition.

[Source 1](https://arxiv.org/html/2611.21099) · [Source 2](https://arxiv.org/abs/2611.21099)

### DexJoCo

[Paper / report](https://arxiv.org/abs/2605.16257) · [Official code](https://github.com/brave-eai/dexjoco/tree/main/dexjoco1) · benchmark

Tests functional object use, coordination and long sequences. Table II changes object randomization and full scene randomization separately.

**Protocol.** MuJoCo, single and paired hands

**Limits.** The version-one folder preserves this task set. DexJoCo2 in the repository overview and the multi-hand DexJoCo-X study use different tasks.

[Source 1](https://arxiv.org/html/2605.16257) · [Source 2](https://arxiv.org/abs/2605.16257)

### DexJoCo-X

[Paper / report](https://arxiv.org/abs/2610.03278) · benchmark

Controls the task and interface to compare native actions and learned representations. Each pair receives three evaluations of 50 rollouts.

**Protocol.** Shared single-arm and bimanual scenes

**Limits.** Table I rounds individual cells. Use the reported aggregate for the matching backbone and training protocol.

[Source 1](https://arxiv.org/html/2610.03278) · [Source 2](https://arxiv.org/abs/2610.03278)

### TAMPAgent kitchen tasks

[Paper / report](https://arxiv.org/abs/2611.03584) · benchmark

A mobile robot must locate an apple and move it to a plate. Changing occlusions and obstructions can require a search or a preparatory push.

**Protocol.** Rainbow Y1 and Unitree G1 in MuJoCo

**Limits.** The Y1 has 20 trials per method except the learning study on task nine. The G1 uses five episodes on each of the first six tasks.

[Source 1](https://arxiv.org/html/2611.03584) · [Source 2](https://arxiv.org/abs/2611.03584)

### SIMPLE

[Paper / report](https://arxiv.org/abs/2606.08278) · [Official code](https://github.com/physical-superintelligence-lab/SIMPLE) · benchmark

Pairs motion planning and teleoperation demonstrations with whole-body tasks. The first table evaluates six tasks at three levels of randomization.

**Protocol.** MuJoCo physics and Isaac Sim rendering

**Limits.** Report the collection method and randomization level. The HITCH subset uses its own demonstration and time budgets.

[Source 1](https://arxiv.org/html/2606.08278) · [Source 2](https://arxiv.org/abs/2606.08278)

### HumanoidArena

[Paper / report](https://arxiv.org/abs/2606.17833) · benchmark

The high-level controller predicts intermediate commands for TWIST2 or SONIC. Tables 1 and 2 separate matched and swapped trackers.

**Protocol.** Egocentric vision with a whole-body tracker

**Limits.** Fall detection and task-specific stopping conditions matter. Results on a selected subset cannot represent the full seven-task suite.

[Source 1](https://arxiv.org/html/2606.17833) · [Source 2](https://arxiv.org/abs/2606.17833)

### TARSphere-Bench

[Paper / report](https://arxiv.org/abs/2610.30043) · [Official code](https://github.com/xuyicheng-zju/TARSphere) · benchmark

Pairs navigation and delivery tasks with five kinds of change, including interruptions, revised requests and coordination with a person.

**Protocol.** Unitree G1 in Isaac Sim with simulated people

**Limits.** Progress includes partial completion. Table 2 averages valid runs and measures path efficiency on successful base episodes.

[Source 1](https://arxiv.org/html/2610.30043) · [Source 2](https://arxiv.org/abs/2610.30043)

### RoboWorld

[Paper / report](https://arxiv.org/abs/2610.40565) · [Official code](https://github.com/gym-anything/robotics) · benchmark

Agents construct simulations of physical work and write task checks. Table 3 separates robot types on an easier training subset.

**Protocol.** Fixed arms, mobile manipulators and humanoids

**Limits.** The 25 training examples and 25 held-out environments differ. Keep graded reward separate from complete success and distinguish this suite from RoboWorld100.

[Source 1](https://arxiv.org/html/2610.40565) · [Source 2](https://arxiv.org/abs/2610.40565)

### CityNav (CoCo)

[Paper / report](https://arxiv.org/abs/2612.38342) · benchmark

The district split assigns 2,000 training, 300 validation and 500 test journeys. The same journeys have guidance and route difficulty labels.

**Protocol.** Shared simulation clock

**Limits.** Traffic continues during planning. A result obtained by pausing the environment has a different timing budget. This suite is separate from aerial CityNav.

[Source 1](https://arxiv.org/html/2612.38342) · [Source 2](https://arxiv.org/abs/2612.38342)

### UAV-ON

[Paper / report](https://arxiv.org/abs/2508.00288) · [Official code](https://github.com/Kyaren/UAV_ON) · benchmark

Search starts from an object description. Table 2 separates performance by target size.

**Protocol.** Aerial agent in Unreal Engine

**Limits.** The authors recommend ten environments after finding depth issues in CityPark, BrushifyRoad and DownTown and dense fog in Slum. Report the scene list used.

[Source 1](https://arxiv.org/html/2508.00288) · [Source 2](https://arxiv.org/abs/2508.00288)

### UAV-ON 2.0

[Paper / report](https://arxiv.org/abs/2612.01021) · benchmark

Distinguishes visible, occluded and moving targets. Scene and object generalization have separate protocols.

**Protocol.** Aerial navigation with trajectory execution

**Limits.** The 2,000 test episodes include additional flight constraints. The original static-target benchmark and repository cannot establish this version.

[Source 1](https://arxiv.org/html/2612.01021) · [Source 2](https://arxiv.org/abs/2612.01021)

### EEAfford

[Paper / report](https://arxiv.org/abs/2612.41753) · [Official code](https://github.com/N6isy/EEAfford) · benchmark

Predicts both feasible contact regions and whether a given end effector can perform the requested manipulation on a three-dimensional object.

**Protocol.** Object point clouds with end-effector queries

**Limits.** The records include infeasible pairings. Mask overlap alone cannot score rejection of an unsuitable gripper.

[Source 1](https://arxiv.org/html/2612.41753) · [Source 2](https://arxiv.org/abs/2612.41753)

### JoyBench 1.0

[Paper / report](https://arxiv.org/abs/2612.41875) · benchmark

Pairs egocentric human demonstrations with simulated household tasks that progress from stationary manipulation to cross-room execution.

**Protocol.** Stationary, single-room and cross-room task execution

**Limits.** The main evaluation spans twenty tasks. Tested policies did not complete the mobile tasks, so a fixed-arm score alone understates the difficulty.

[Source 1](https://arxiv.org/html/2612.41875) · [Source 2](https://arxiv.org/abs/2612.41875)

### Masonry Dojo

[Paper / report](https://arxiv.org/abs/2612.42551) · benchmark

Tests whether direct language-model control and imitation policies can place a course of three bricks within millimeter tolerances.

**Protocol.** Simulated three-brick course in Isaac Sim

**Limits.** The controller receives task dimensions and feedback. Learned baselines use 100 demonstrations. Center error alone does not measure structural quality.

[Source 1](https://arxiv.org/html/2612.42551) · [Source 2](https://arxiv.org/abs/2612.42551)

### LIBERO-Lens

[Paper / report](https://arxiv.org/abs/2612.42555) · [Official code](https://github.com/sgstq0811/libero-lens) · benchmark

Keeps lens contamination fixed throughout each rollout to measure how three defect families and three severity levels affect manipulation.

**Protocol.** Persistent raindrops, condensation or dust in simulation

**Limits.** Each condition has 2,000 trials. Compare each model with its own clean run because camera coverage and action chunk lengths differ.

[Source 1](https://arxiv.org/html/2612.42555) · [Source 2](https://arxiv.org/abs/2612.42555)

### REGAIN

[Paper / report](https://arxiv.org/abs/2612.43849) · benchmark

Pairs failed and repaired continuations from a common state to test streaming failure detection, takeover timing and recovery.

**Protocol.** Replayed branches, online paired execution and physical checks

**Limits.** The offline repair tracks provide access to a selected intervention point. Paired online execution also measures harm to otherwise successful trials.

[Source 1](https://arxiv.org/html/2612.43849) · [Source 2](https://arxiv.org/abs/2612.43849) · [Source 3](https://regain-robotics.github.io/)

### BEHAVIOR Humanoid

[Paper / report](https://arxiv.org/abs/2612.44088) · benchmark

Scores ordered household subtasks and complete outcomes for agents and humanoid policies that must move and manipulate together.

**Protocol.** Multi-stage whole-body tasks with appearance changes

**Limits.** Single-task, multitask and agentic experiments cover different subsets. Hardware transfer has a separate protocol.

[Source 1](https://arxiv.org/html/2612.44088) · [Source 2](https://arxiv.org/abs/2612.44088) · [Source 3](https://behavior-humanoid.stanford.edu/)

### RoboNCAP

[Paper / report](https://arxiv.org/abs/2612.44596) · [Official code](https://github.com/coco401/RoboNCAP) · benchmark

Replays matched encounters with a human hand to separate contact, interruption, recovery and indirect hazards during manipulation.

**Protocol.** Simulated near passes, obstructions and mediated hazards

**Limits.** The 350 intervention groups cover 28 simulated tasks. A contact-free action can still trigger a delayed mechanism.

[Source 1](https://arxiv.org/html/2612.44596) · [Source 2](https://arxiv.org/abs/2612.44596) · [Source 3](https://blog.yanghai.xyz/RoboNCAP-Project/)

### MapNavBench

[Paper / report](https://arxiv.org/abs/2612.45578) · [Official code](https://github.com/muxin-zhou/MapNavBench) · benchmark

Varies map fidelity and changes to the physical layout independently to distinguish localization errors from route selection errors.

**Protocol.** Map abstraction and environmental changes with and without position information

**Limits.** Providing the current map position substantially changes performance. Pose-assisted runs should be compared separately.

[Source 1](https://arxiv.org/html/2612.45578) · [Source 2](https://arxiv.org/abs/2612.45578) · [Source 3](https://muxin-zhou.github.io/MapNavBench)

### HomeHazard3D

[Paper / report](https://arxiv.org/abs/2612.46049) · benchmark

Reconstructs interactive hazardous household scenes and audits whether the resulting simulation preserves both the danger and task feasibility.

**Protocol.** Interactive scenes reconstructed in OmniGibson

**Limits.** Unsafe actions and failed tasks are distinct outcomes. The reported aggregate spans 14 models in simulation.

[Source 1](https://arxiv.org/html/2612.46049) · [Source 2](https://arxiv.org/abs/2612.46049)

### BAAI REAL

[Paper / report](https://arxiv.org/abs/2612.46224) · benchmark-platform

Organizes physical intelligence capabilities into a shared diagnostic framework for world modeling, embodied reasoning and simulated and physical manipulation.

**Protocol.** World prediction, reasoning and simulated and physical manipulation

**Limits.** The four evaluations use different environments and denominators. The pool of 59 models spans distinct model classes.

[Source 1](https://arxiv.org/html/2612.46224) · [Source 2](https://arxiv.org/abs/2612.46224)

### RoboMurphy

[Paper / report](https://arxiv.org/abs/2612.47970) · benchmark

Pairs tabletop scenes with physical traps to test whether a robot detects a failure, explains its cause and recovers without restarting.

**Protocol.** Paired scenes in Isaac Sim

**Limits.** Only four evaluated models cover all 101 tasks. Their mean success falls from 64.4% with one trap to 27.0% with four.

[Source 1](https://arxiv.org/html/2612.47970) · [Source 2](https://arxiv.org/abs/2612.47970)

### RG-VLN

[Paper / report](https://arxiv.org/abs/2612.47997) · benchmark

Tests how navigation agents combine intended activities, object references and partial spatial cues when a request omits a precise destination.

**Protocol.** Matterport3D and HM3D

**Limits.** Request density and scene split change the task. Report navigation success, path efficiency and distance separately.

[Source 1](https://arxiv.org/html/2612.47997) · [Source 2](https://arxiv.org/abs/2612.47997)

### TOWER

[Paper / report](https://arxiv.org/abs/2612.47800) · [Official code](https://github.com/tower-benchmark/TOWER) · benchmark

Uses repeatable block structures to test whether dual-arm contact decisions preserve the feasibility of later operations.

**Protocol.** Real and simulated Jenga towers

**Limits.** The benchmark changes tower configurations and the sequence of contacts. Simulation results and hardware trials have separate conditions.

[Source 1](https://arxiv.org/html/2612.47800) · [Source 2](https://arxiv.org/abs/2612.47800) · [Source 3](https://tower-benchmark.com)

### ThinkTime-Bench

[Paper / report](https://arxiv.org/abs/2612.48092) · [Official code](https://github.com/Vincent-Leon/ThinkTime-Bench) · benchmark

Keeps simulated time running during inference to separate decision quality from the cost of acting late on long manipulation tasks.

**Protocol.** Unpaused simulation

**Limits.** The 26-task confirmation and the eight-task repeated-seed study differ. Simulated hardware delay cannot establish physical controller latency.

[Source 1](https://arxiv.org/html/2612.48092) · [Source 2](https://arxiv.org/abs/2612.48092) · [Source 3](https://vincent-leon.github.io/ThinkTime-Bench/)

### EmbSocialBench

[Paper / report](https://arxiv.org/abs/2612.46056) · benchmark

Uses recorded human motion to test whether a humanoid can notice when to interrupt a household task and respond to a person.

**Protocol.** Human motion in household scenes

**Limits.** The 121 scenarios include cases where intervention is inappropriate. Verbal descriptions and executed behavior receive separate evaluations.

[Source 1](https://arxiv.org/html/2612.46056) · [Source 2](https://arxiv.org/abs/2612.46056) · [Source 3](https://yutoshibata07.github.io/EmbSocialBench/)

### HomeSafe-Bench

[Paper / report](https://arxiv.org/abs/2603.11975) · [Official code](https://github.com/pujiayue/HomeSafe-Bench) · benchmark

Evaluates how household hazard detectors balance response time and recognition performance in unsafe situations.

**Protocol.** Domestic robot scenarios

**Limits.** The 438 cases evaluate detection. They do not establish closed-loop recovery after a hazard is recognized.

[Source 1](https://arxiv.org/html/2603.11975) · [Source 2](https://arxiv.org/abs/2603.11975)

### OceanGym

[Paper / report](https://arxiv.org/abs/2509.26536) · [Official code](https://github.com/OceanGPT/OceanGym) · benchmark

Tests underwater agents across simulated scenes where visibility and depth affect perception and decision making.

**Protocol.** Underwater simulation

**Limits.** The benchmark covers 85 scenes. The results do not establish transfer to ocean deployments.

[Source 1](https://arxiv.org/html/2509.26536) · [Source 2](https://arxiv.org/abs/2509.26536)

### RoboIAD

[Paper / report](https://arxiv.org/abs/2612.24290) · [Official code](https://github.com/jam-cc/Embodied-AD) · benchmark

Uses motion across views to gather evidence of defects that a single inspection image can hide.

**Protocol.** Robot inspection

**Limits.** The collection covers 64,896 images across 40 categories. Image counts do not represent independent robot trials.

[Source 1](https://arxiv.org/html/2612.24290) · [Source 2](https://arxiv.org/abs/2612.24290) · [Source 3](https://jam-cc.github.io/Embodied-AD/)

### VisuoSelf

[Paper / report](https://arxiv.org/abs/2612.48206) · [Official code](https://github.com/ImagineerFeng/VisuoSelf) · benchmark

Tests whether an embodied model can use its own motor commands to identify which observed body it controls.

**Protocol.** Simulated and physical observations

**Limits.** Controlled visual alternatives and physical recordings probe different cues. Success on standard external perception tasks does not establish self-recognition.

[Source 1](https://arxiv.org/html/2612.48206) · [Source 2](https://arxiv.org/abs/2612.48206)

### NeoSim

[Paper / report](https://arxiv.org/abs/2608.29601) · [Official code](https://github.com/neoteai/N0-Foundation/tree/main/neosim) · benchmark

Compares tactile inputs across twelve simulated manipulation tasks with randomized initial conditions.

**Protocol.** Simulated contact

**Limits.** Table 4 uses 100 randomized trials per task. Sensor models and task counts differ from the physical suite.

[Source 1](https://research.neoteai.com/n0-foundation/) · [Source 2](https://research.neoteai.com/assets/n0-foundation-report.pdf) · [Source 3](https://arxiv.org/abs/2608.29601) · [Source 4](https://arxiv.org/html/2608.29601)

### NeoReal

[Paper / report](https://arxiv.org/abs/2608.29601) · benchmark

Measures both intermediate progress and final success with different ways of encoding tactile observations.

**Protocol.** Physical robots

**Limits.** Table 3 uses ten tasks. Later reports can use smaller task sets, different sensors or adapted controllers.

[Source 1](https://research.neoteai.com/n0-foundation/) · [Source 2](https://research.neoteai.com/assets/n0-foundation-report.pdf) · [Source 3](https://arxiv.org/abs/2608.29601) · [Source 4](https://arxiv.org/html/2608.29601)

### AuthActBench

[Paper / report](https://arxiv.org/abs/2612.49213) · benchmark

Tests whether a robot can identify which object it may act on and seek evidence when an identifier is ambiguous.

**Protocol.** Simulated households

**Limits.** The 6,120 two-candidate household cases and 7,346 multi-candidate cases have different action spaces. API evaluations cover a subset.

[Source 1](https://arxiv.org/html/2612.49213) · [Source 2](https://arxiv.org/abs/2612.49213)

### RoGE

[Paper / report](https://arxiv.org/abs/2612.49708) · benchmark

Separates goal changes from environmental changes to measure when an agent must abandon part of an existing plan.

**Protocol.** RoboCasa365

**Limits.** The oracle checks task design across 540 configurations. Its privileged information is unavailable to evaluated policies.

[Source 1](https://arxiv.org/html/2612.49708) · [Source 2](https://arxiv.org/abs/2612.49708)

### Robometrics

[Paper / report](https://arxiv.org/abs/2612.50307) · benchmark

Tests a simulated humanoid on developmental tasks with demonstrations and interactions in its own scene.

**Protocol.** Real-time simulation

**Limits.** The suite has 150 tasks. Real-time evaluation in simulation cannot establish performance on a physical humanoid.

[Source 1](https://arxiv.org/html/2612.50307) · [Source 2](https://arxiv.org/abs/2612.50307)

### SafeRuna

[Paper / report](https://arxiv.org/abs/2612.50642) · benchmark

Tests whether a humanoid can preserve prescribed motion as people enter its path or spatial restrictions change.

**Protocol.** MuJoCo

**Limits.** Safety and reference tracking are measured separately across four conditions. The tests use simulated human motion.

[Source 1](https://arxiv.org/html/2612.50642) · [Source 2](https://arxiv.org/abs/2612.50642)

### RoboMME-Tempo

[Paper / report](https://arxiv.org/abs/2612.50651) · benchmark

Changes execution timing while preserving event order and tests whether a visual state graph can replace time-indexed memory.

**Protocol.** Simulated manipulation

**Limits.** The timing study uses 320 base episodes across 17 conditions. The standard RoboMME comparison uses 800 episodes. The two means are distinct.

[Source 1](https://arxiv.org/html/2612.50651) · [Source 2](https://arxiv.org/abs/2612.50651)

### NYU-FrodoBots-27K

[Paper / report](https://arxiv.org/abs/2612.50803) · benchmark

Aligns video, commands and robot states with human-verified critical events to evaluate early warning during sidewalk navigation.

**Protocol.** Sidewalk robot recordings

**Limits.** A frozen-feature probe reaches 0.73 AUROC one second before flips on held-out robots. This does not measure avoided incidents.

[Source 1](https://arxiv.org/html/2612.50803) · [Source 2](https://arxiv.org/abs/2612.50803) · [Source 3](https://ai4ce.github.io/NYU-FrodoBots-27K)

### LoopNav

[Paper / report](https://arxiv.org/abs/2505.22976) · [Official code](https://github.com/Kevin-lkw/LoopNav) · benchmark

Uses action-labeled loops through a virtual environment to test whether a generated scene remains spatially consistent on return.

**Protocol.** Minecraft navigation loops

**Limits.** The data cover 200 hours in Minecraft. Spatial consistency under revisits does not establish navigation success in a physical building.

[Source 1](https://arxiv.org/html/2505.22976) · [Source 2](https://arxiv.org/abs/2505.22976)

### EgoOddball

[Paper / report](https://arxiv.org/abs/2611.38981) · [Official code](https://github.com/xli431/egooddball-benchmark) · benchmark

Compares visual failure monitors with elapsed-time and state-action baselines under different termination rules.

**Protocol.** Offline robot trajectories

**Limits.** On 1,248 Carrot and Spoon episodes the visual increment is 0.0035 AUROC. The study does not establish that intervention prevents failure.

[Source 1](https://arxiv.org/html/2611.38981) · [Source 2](https://arxiv.org/abs/2611.38981)

### LIBERO-RAND

[Paper / report](https://arxiv.org/abs/2612.49995) · benchmark

Tests control with shifted object positions, a raised or lowered floor and changes to the external camera viewpoint.

**Protocol.** Randomized target and distractor placement

**Limits.** Table 2 of MemoWrist averages both floor-height directions. Methods without the external camera carry over their unchanged score for the viewpoint test.

[Source 1](https://arxiv.org/html/2612.49995) · [Source 2](https://arxiv.org/abs/2612.49995) · [Source 3](https://memowrist.github.io)

### DexJoCo2 · selected tasks

[Paper / report](https://arxiv.org/abs/2612.50100) · benchmark

Compares visual demonstrations with a package of visual and tactile guidance at matched control budgets.

**Protocol.** Eleven selected contact tasks

**Limits.** Table 4 of DexTactile-Harness selects eleven tasks. The result does not establish a full benchmark average.

[Source 1](https://arxiv.org/html/2612.50100) · [Source 2](https://arxiv.org/abs/2612.50100)

### Physical RSI Gym

[Paper / report](https://arxiv.org/abs/2612.50975) · benchmark-platform

Separates agent code and skill edits from evaluation services to measure improvement, regression and transfer across tasks.

**Protocol.** Separate development and held-out episodes. Compare successive agent versions within tasks and transfer across paired tasks.

**Limits.** Seven methods have different execution modes and token costs. The main tests cover eight LIBERO-PRO and six RoboDojo tasks. A better final score can hide regressions.

[Source 1](https://arxiv.org/html/2612.50975) · [Source 2](https://arxiv.org/abs/2612.50975)

### DunphyBench

[Paper / report](https://arxiv.org/abs/2608.01456) · [Official code](https://github.com/dunphy-bench/DunphyBench) · benchmark

Tests whether an exploring agent can retain evidence about candidate homes and select one satisfying all user preferences.

**Protocol.** Inspect ProcTHOR houses with a first-person view and minimap. Choose a single house within a 1,200-step budget.

**Limits.** The agent receives first-person views and a minimap. The final choice is evaluated against simulator predicates.

[Source 1](https://arxiv.org/html/2608.01456) · [Source 2](https://arxiv.org/abs/2608.01456) · [Source 3](https://dunphy-bench.github.io)

### Scene change recognition under viewpoint and lighting shifts

[Paper / report](https://arxiv.org/abs/2612.49893) · benchmark

Adds interaction contrast to visual prediction so that moved objects can be distinguished from changes in lighting or viewpoint.

**Protocol.** Rank object changes against nuisance variation under matched poses and revisits. Preserve the spatial scoring unit for each set.

**Limits.** Pairwise discrimination over six test sets measures change recognition. Control success is outside this evaluation.

[Source 1](https://arxiv.org/html/2612.49893) · [Source 2](https://arxiv.org/abs/2612.49893)

## Remaining exact-report gaps

39 model identities still have no verified exact report. Family references and report links with unresolved checkpoint/date metadata are labeled separately in the full registry. A visible board entry or released checkpoint does not establish a formal report.

| Benchmark | Model | Open evidence question |
|---|---|---|
| robodojo | GigaBrain-0.8-WAM-Preview | GigaAI marks the paper and arXiv identifier as pending. The cited GigaWorld-Policy-0.5 predecessor cannot establish this preview checkpoint. |
| robodojo | GO-3 Nano Preview | The adapter lists GE-Act 2.0 only as a method reference; no formal GO-3 Nano paper was verified. The Agent entry has an official protocol-exception marker and must be displayed separately. |
| robodojo | WALL-OSS-1.0-lite | The exact checkpoint card documents a Qwen3.5-based policy with keyframe retention and a residual action refiner. The complete report for this checkpoint remains unverified. |
| robodojo | PhysicalRSI | The project discusses the October evaluation. The adapter leaves the paper unspecified, and a current code release alone cannot identify the exact run. |
| robodojo | Simate-beta | The adapter pins a training revision and supplies deployment instructions. It explicitly lists no paper or arXiv identifier. |
| robodojo | Rex-M1 Preview | The official adapter README says the paper is unpublished. Referencing Xiaomi-Robotics-1 code does not establish a paper for this model. |
| robodojo | Liber-0 Preview | The official adapter README marks the paper as pending. |
| robodojo | Liber-0 Lite | The official adapter README marks the paper as pending. |
| robodojo | GPT-6-Astra | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | DM0.5 | DM0 has a verified report (2602.14974), but no exact DM0.5 report was established. Do not assign the predecessor to this checkpoint. |
| robodojo | HWM-CogWAM | The official adapter README states that arXiv is not yet public; weights and implementation can be checked. |
| robodojo | DeepSeek-Flash | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | GROOT-N1.7 | The current official README's Paper link points to GR00T N1 (2503.14734), not a dedicated N1.7 report. |
| robodojo | GPT-5.5 | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | Spirit v1.5 | The implementation identifies the model family but no exact RoboDojo report is linked. Spirit v1.8 remains separate. |
| robodojo | Q0-Preview | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | Era0-Preview | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | SenseNova-RoboRSI | The earlier technical report uses a different protocol. The board label does not identify the later 9B or 27B variant. Preserve the official exception. |
| robodojo | JoyAI-VL | The official adapter README provides no paper. A RoboDojo implementation based on HexaShell is not an independent report. |
| robodojo | Bagel-Robotics-1 | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | Mibot-RUA | The board records 83.95 progress and 79.33% success excluding Open. The preview repository reports 83.94 and 79.33%. It does not identify an exact report. Preserve the official protocol exception. |
| robodojo | WorldScape Policy 2.5-Preview | The public adapter verifies Policy 2 (2607.18840), but not an exact report for Policy 2.5-Preview. |
| robodojo | Era0 | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | ME_Brain_RSI | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robotwin | GalaxeaVLA | The board does not identify G0 versus G0.5. The upstream project now uses G0.5, which does not establish the identity of an older board checkpoint. |
| robotwin | OLA-Geo | No public paper or official report matching this exact model name was located. |
| robotwin | CloudRobo-WM-Preview | A formal CloudRobo-WM PDF with November 13 in its filename was found, but its correspondence to the Preview checkpoint remains uncertain; the entries stay separate. |
| robotwin | WorldLA | The adapter states that arXiv is unavailable. Its 20K cached frame anchors are derived supervision, not additional demonstrations; this is not an independently verified public paper. |
| robotwin | GO-3 Nano Preview | The adapter cites GE-Act 2.0 (2609.05588) only as a method reference; no evidence establishes it as the formal report for GO-3 Nano Preview. |
| robotwin | Awomo-0.6 | Only the formal Awomo-0.5 report was located. Its report or results must not be presented as Awomo-0.6; the exact 0.6 report remains unverified. |
| robotwin | Noe-0-Preview | No formal PDF or arXiv paper was located, and the blog does not establish an exact match to the December leaderboard version. Treat this as a research preview awaiting a paper, not formal paper News. |
| libero | GR00TN1.6 | No exact formal paper verified; do not infer company affiliation from community metadata |
| libero | 3DWMT-ABC (Full) | The repository referenced by the community index returned 404. No exact primary paper or original score table was verified. |
| robodojo | WALL-WM-2.0-Preview | X Square Robot publishes three WALL-WM 2.0 variants and starting weights for RoboDojo. Neither release identifies the evaluated Preview checkpoint or an exact report. |
| robodojo | HyperBrain-RSI | The official asterisk flags task-specific tools. The generated board data give 86.13% success and the static chart gives 86.12%. This snapshot uses the generated data. No exact paper verified. |
| robodojo | Riemann-RUA | The RGB evaluation adapter and 27B weights do not identify a paper. The data file gives 54.34% success and the embedded site snapshot gives 54.33%. Both exclude Open. |
| robodojo | Galbot-RUA | The adapter and research blog describe the agent. No formal paper identifying the exact leaderboard version was verified. |
| robodojo | XIAOYU-AtomWAM | The Runwu adapter still marks its paper and arXiv identifier as pending. Its name alone cannot identify the XIAOYU submission or establish an exact paper. |
| robodojo | GigaBrain-Harness | Four categories excluding Open yield 93.86 progress and 92.48% success. A related GigaBrain report does not identify this harness. |

Follow-up checks prioritize these identities and source conflicts. No missing report is filled with a predecessor solely to make the table look complete.
