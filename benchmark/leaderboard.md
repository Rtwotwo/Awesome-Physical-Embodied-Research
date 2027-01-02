# Public Benchmark Results and Paper Registry

Checked: 2027-01-02. RoboDojo: 100 simulation / 14 real-world records; RoboTwin: 39; LIBERO community index: 31 records. LIBERO-family results checked against primary paper tables: 454.

**Evidence levels.** RoboDojo and RoboTwin records are official data snapshots, not results reproduced by this repository. The LIBERO community model index used here is not an official LIBERO leaderboard. Primary-table checks, unverified community values, and source conflicts are labeled separately.

**Comparability.** Separate simulation/real-world, Agent/policy, single-task/cotraining, RGB/RGB-D, external goal images, and tactile replay. Preserve RoboDojo Score and SR separately; Agent averages exclude Open. Four-suite, three-suite, Long-only LIBERO, LIBERO-Plus and LIBERO-Occ results remain distinct. No aggregate ranking across incompatible protocols is constructed.

## RoboDojo

### sim · Agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Galbot-RUA | [96.73 Score / 95.65% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official Agent result excluding Open. The adapter and research blog describe the agent. No formal paper identifying the exact leaderboard version was verified. |
| Riemann-RUA | [62.16 Score / 54.34% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; The RGB evaluation adapter and 27B weights do not identify a paper. The data file gives 54.34% success and the embedded site snapshot gives 54.33%. Both exclude Open. |
| KnowinAgent-Uni Lite | [85.45 Score / 83.69% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [KnowinAgent for RoboDojo](https://arxiv.org/abs/2612.01893) | official-snapshot; Version 2 names KARD-Uni Lite as KnowinAgent-Uni Lite. Table 2 confirms 85.45 progress and 83.69% success in Separate mode excluding Open. Tables 4 and 5 cover RSI only. |
| ActBridge v1.0 | [43.48 Score / 29.21% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [ActBridge Agent](https://arxiv.org/abs/2612.44558) | official-snapshot; The submission README ties the official 43.48 progress and 29.21% success to internal v1.3 on seed 3. The earlier internal v1.0 scored 63.29 outside the rules. Open is excluded. |
| SOLVE-Base | [74.78 Score / 69.52% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [SOLVE](https://arxiv.org/abs/2611.34750) (family reference) | official-snapshot; The unstarred Base submission is distinct from the starred SOLVE entry. Table 1 in the family paper does not identify this exact configuration. |
| HERON-WorldRUA | [85.87 Score / 82.81% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [HERON-WorldRUA-Preview](https://arxiv.org/abs/2612.29099) (family reference) | official-snapshot; The paper evaluates five dimensions with and without hints. The board excludes Open. The paper does not identify the exact four-category submission. |
| GPT-6-Astra | [27.63 Score / 20.36% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Agent averages exclude Open, whereas standard policy averages include Open. |
| DeepSeek-Flash | [2.12 Score / 0.84% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Agent averages exclude Open, whereas standard policy averages include Open. |
| GPT-5.5 | [0.7 Score / 0.42% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Agent averages exclude Open, whereas standard policy averages include Open. |
| WorldScape-R²SI | [45.93 Score / 37.31% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [WorldScape-R²SI](https://r2si.worldscape.io/report.pdf) | official-snapshot; The October report names the exact system and includes Open in Table 4 (46.58 progress, 39.35% full success). The December Agent board excludes Open (45.93 progress, 37.31% full success). |
| GigaBrain-Harness | [93.86 Score / 92.48% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Four categories excluding Open yield 93.86 progress and 92.48% success. A related GigaBrain report does not identify this harness. |

### sim · Agent · official exception

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SimplEvo | [68.12 Score / 61.71% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [SimplEvo](https://arxiv.org/abs/2611.11509) (family reference) | official-snapshot; The official exception cites overlap between adaptation and evaluation layouts, stored task-specific information and changes to the evaluation setup. This starred submission excludes Open. The paper reports different scores on its own test layouts. Exact adapter identity remains unverified. |
| Ghost Bot | [72.12 Score / 64.58% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [The Harness](https://arxiv.org/abs/2612.39739) (family reference) | official-snapshot; Table 5 matches all four progress and success pairs for The Harness Max, seed 3. The authors link Ghost Bot to the framework but do not specify this exact submitted adapter. Keep the official exception for scripted dispatch and budget access. Open is excluded. |
| HyperBrain-RSI | [89.7 Score / 86.13% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; The official asterisk flags task-specific tools. The generated board data give 86.13% success and the static chart gives 86.12%. This snapshot uses the generated data. No exact paper verified. |
| RPent-HarnessVLA | [76.85 Score / 71.81% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Harness VLA](https://arxiv.org/abs/2607.08448) (family reference) | official-snapshot; Official asterisk for task-specific time budgets. The four-category Agent average excludes Open. The RPent paper describes the method family. Its exact December configuration is unverified. Previously listed as HarnessVLA. |
| GO-3 Nano Preview | [61.95 Score / 56.71% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| EmbodiedEvo | [43.4 Score / 36.38% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [EmbodiedEvo](https://arxiv.org/abs/2610.18867) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| PhysicalRSI | [38.12 Score / 33% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official asterisk indicates protocol exceptions. Agent averages exclude Open. The project discusses the October evaluation. The adapter leaves the paper unspecified, and a current code release alone cannot identify the exact run. |
| HexaShell-Preview | [51.98 Score / 44.75% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [HexaShell](https://arxiv.org/abs/2610.23479v2) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| PyRUA-Lean | [53.94 Score / 48.37% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [PyRUA-Lean](https://arxiv.org/abs/2610.01939) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| Q0-Preview | [73.2 Score / 67.34% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| SOLVE | [79.5 Score / 74.96% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [SOLVE](https://arxiv.org/abs/2611.34750) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| Agent-as-Policy | [63.46 Score / 54.42% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Agent-as-Policy](https://arxiv.org/abs/2609.12541) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| SenseNova-RoboRSI | [57.1 Score / 49.17% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| JoyAI-VL | [48.67 Score / 41.21% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| Mibot-RUA | [83.95 Score / 79.33% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; The board records 83.95 progress and 79.33% success excluding Open. The preview repository reports 83.94 and 79.33%. It does not identify an exact report. Preserve the official protocol exception. |
| HexaShell | [89.8 Score / 87.52% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [HexaShell](https://arxiv.org/abs/2610.23479v3) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| BennuFork | [80.09 Score / 73.38% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [BennuFork](https://arxiv.org/abs/2612.07080) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| ME_Brain_RSI | [76.89 Score / 68.33% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |
| PyRUA-REAL | [81.42 Score / 76.75% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [PyRUA-REAL](https://arxiv.org/abs/2611.06768) | official-snapshot; Official asterisk: additional programs, information, or task experience create protocol exceptions; see the source audit. Agent averages exclude Open, whereas standard policy averages include Open. |

### sim · Policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| UniWAVE | [30.13 Score / 24.71% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [UniWAVE](https://arxiv.org/abs/2612.11656) (family reference) | official-snapshot; Table 1 reports 27.29 progress and 21.11% success. The board values differ and no exact checkpoint link was verified. |
| PhysBrain-1.5-VLA-3B | [50.47 Score / 45.78% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [PhysBrain 1.5](https://arxiv.org/abs/2609.14973) (family reference) | official-snapshot; The board evaluated model.pt on 42 tasks with three seeds. The later model-1214.pt reports 53.21 progress and 48.17% success outside this board row. The September paper describes the backbone. |
| GigaBrain-0.8-WAM-Preview | [45.38 Score / 39.43% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; The Policy track includes Open. Task progress and full-task success are separate metrics. No full report for this exact preview was verified. |
| WALL-OSS-1.0-lite | [52.15 Score / 45.57% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Updated December 29 to 52.15 progress and 45.57% success. The exact technical report remains unverified. |
| VPP2 | [39.26 Score / 32.26% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [VPP2](https://arxiv.org/abs/2610.10270) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Awomo-0.5 | [35.34 Score / 29.64% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Awomo-0.5](https://awomo-westlakedi.github.io/Awomo-0.5-page/assets/awomo-0.5-report.pdf) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Simate-beta | [33.95 Score / 27.96% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; The adapter pins a training revision and supplies deployment instructions. It explicitly lists no paper or arXiv identifier. |
| Rex-M1 Preview | [33.79 Score / 27.44% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| VPP2-Preview | [31.4 Score / 25.62% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [VPP2](https://arxiv.org/abs/2610.10270) (family reference) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| InternW0-Δ | [30.77 Score / 23.91% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [InternW0-Δ](https://arxiv.org/abs/2609.31394) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Liber-0 Preview | [30.74 Score / 25.52% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Liber-0 Lite | [29.24 Score / 24.23% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| DM0.5 | [24.9 Score / 19.34% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| ME-Brain-1.0 | [21.67 Score / 15.99% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [ME-Brain-1.0](https://arxiv.org/abs/2609.24271) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| GalaxeaVLA (G0.5) | [20.23 Score / 14.88% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [G0.5](https://arxiv.org/abs/2608.11739) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Xiaomi-Robotics-1 | [20.07 Score / 13.93% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Xiaomi-Robotics-1](https://arxiv.org/abs/2607.15330) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| MachEmbodied-U0 | [17.78 Score / 11.51% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [MachEmbodied-U0](https://arxiv.org/abs/2609.25627) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| OpenWAM-α | [17.18 Score / 11.92% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [OpenWAM-α](https://arxiv.org/abs/2609.07398) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Meituan-Robotics-0 | [21.68 Score / 15.73% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Meituan-Robotics-0](https://arxiv.org/abs/2611.08577) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| HWM-CogWAM | [14.34 Score / 10.34% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Hy-Embodied-0.5-VLA | [13.07 Score / 8.8% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Hy-Embodied-0.5-VLA](https://arxiv.org/abs/2606.14409) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| KinRT | [13.02 Score / 8.8% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [KinRT](https://arxiv.org/abs/2607.26807) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| SimpleMemVLA | [12.58 Score / 9.27% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [SimpleMemVLA](https://arxiv.org/abs/2609.05533) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Spatial Forcing | [12.38 Score / 8.04% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Spatial Forcing](https://arxiv.org/abs/2510.12276) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Pi-05 | [11.44 Score / 6.93% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [π0.5](https://arxiv.org/abs/2504.16054) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| InternVLA-A1.5 | [11.15 Score / 7.14% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [InternVLA-A1.5](https://arxiv.org/abs/2607.04988) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| StarVLA-PI_v3 | [10.81 Score / 7.51% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [starVLA](https://arxiv.org/abs/2604.05014) (family reference) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| VLAct | [10.65 Score / 7.58% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [starVLA](https://arxiv.org/abs/2604.05014) (family reference) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| X-VLA | [10.13 Score / 6.52% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [X-VLA](https://arxiv.org/abs/2510.10274) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| MolmoAct2 | [8.99 Score / 5.03% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [MolmoAct2](https://arxiv.org/abs/2605.02881) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| StarVLA-GR00T | [8.25 Score / 4.67% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [starVLA](https://arxiv.org/abs/2604.05014) (family reference) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| StarVLA-OFT | [8.18 Score / 4.82% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [starVLA](https://arxiv.org/abs/2604.05014) (family reference) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| X-WAM | [7.69 Score / 3.83% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [X-WAM](https://arxiv.org/abs/2604.26694) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Xiaomi-Robotics-0 | [6.93 Score / 4.18% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Xiaomi-Robotics-0](https://arxiv.org/abs/2602.12684) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| StarVLA | [6.4 Score / 3.24% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [starVLA](https://arxiv.org/abs/2604.05014) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| GigaWorld-Policy-0 | [6.2 Score / 3.27% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [GigaWorld-Policy](https://arxiv.org/abs/2603.17240) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| GalaxeaVLA (G0) | [5.82 Score / 2.96% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Galaxea G0](https://arxiv.org/abs/2509.00576) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| LingBot-VLA | [5.5 Score / 2.96% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [LingBot-VLA](https://arxiv.org/abs/2601.18692) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| EventVLA | [4.97 Score / 2.81% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [EventVLA](https://arxiv.org/abs/2606.20092) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| AHA-WAM | [4.82 Score / 2.39% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [AHA-WAM](https://arxiv.org/abs/2606.09811) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| ABot-M0 | [3.67 Score / 1.73% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Abot-M0](https://arxiv.org/abs/2602.11236) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Fast-WAM | [3.48 Score / 2.03% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [FastWAM](https://arxiv.org/abs/2603.16666) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Pi-0 | [3.48 Score / 1.53% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [π0](https://arxiv.org/abs/2410.24164) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| GROOT-N1.7 | [2.85 Score / 1.31% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| InternVLA-A1 | [2.48 Score / 1.08% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [InternVLA-A1](https://arxiv.org/abs/2601.02456) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| LDA-1B | [1.66 Score / 0.54% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [LDA-1B](https://arxiv.org/abs/2602.12215) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| GO-1 | [0.99 Score / 0.53% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [AgiBot World / GO-1](https://arxiv.org/abs/2503.06669) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| H-RDT | [0.67 Score / 0.12% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [H-RDT](https://arxiv.org/abs/2507.23523) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| RDT | [0.51 Score / 0.13% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [RDT](https://arxiv.org/abs/2410.07864) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| DM0 | [0.45 Score / 0.05% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [DM0](https://arxiv.org/abs/2602.14974) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Dexora-1B | [0.38 Score / 0.02% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Dexora](https://arxiv.org/abs/2605.18722) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| A1 | [0.28 Score / 0.02% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [A1](https://arxiv.org/abs/2604.05672) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Spirit v1.5 | [0.23 Score / 0.14% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| TinyVLA | [0.22 Score / 0.07% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [TinyVLA](https://arxiv.org/abs/2409.12514) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| OpenVLA-OFT | [0.21 Score / 0.02% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [OpenVLA-OFT](https://arxiv.org/abs/2502.19645) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| EWAM | [15.2 Score / 9.37% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [EWAM](https://arxiv.org/abs/2609.39973) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| HWM-0 Preview | [32.81 Score / 27.17% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [HWM-0](https://arxiv.org/abs/2612.24933) (family reference) | official-snapshot; Table 2 of the complete report gives 48.20 progress and 40.89% success. The Preview submission has 32.81 and 27.17%. Its exact checkpoint remains unverified. |
| Era0-Preview | [38.63 Score / 33.52% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Bagel-Robotics-1 | [38.65 Score / 31.91% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| SANA-Robot | [34.31 Score / 27.09% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [SANA-Robot](https://arxiv.org/abs/2611.28943) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Motubrain 2.0 | [41.28 Score / 33.91% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [Motubrain 2.0](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| WorldScape Policy 2.5-Preview | [42.45 Score / 36.05% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| Era0 | [43.8 Score / 38.58% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| ResWAM | [12.67 Score / 8.87% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [ResWAM](https://arxiv.org/abs/2611.19559) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| WALL-WM-2.0-Preview | [44.8 Score / 38.51% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; Score measures task progress; SR measures complete-task success. |
| EffectWAM-Preview | [47.45 Score / 41.97% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [EffectWAM](https://arxiv.org/abs/2611.32053) | official-snapshot; The authors identify Large s020000 as the preview. The released 6,300 episodes over 42 tasks and three seeds yield 47.45 progress and 41.97% success. The original paper run differs. |
| HWM-0 | [48.15 Score / 41.29% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [HWM-0](https://arxiv.org/abs/2612.24933) (family reference) | official-snapshot; Table 2 reports 48.20 progress and 40.89% success. The board reports 48.15 and 41.29%. The exact run is unresolved and HWM-0 Preview is a separate entry. |
| XIAOYU-AtomWAM | [50.28 Score / 43.62% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | Exact paper unverified / see mapping below | official-snapshot; The Runwu adapter still marks its paper and arXiv identifier as pending. Its name alone cannot identify the XIAOYU submission or establish an exact paper. |

### realworld · Policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| InternW0-Δ | [38.9 Score / 31.7% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [InternW0-Δ](https://arxiv.org/abs/2609.31394) | official-snapshot;  |
| OpenWAM-α | [37.6 Score / 24.4% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [OpenWAM-α](https://arxiv.org/abs/2609.07398) | official-snapshot;  |
| Pi-05 | [22.9 Score / 12.8% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [π0.5](https://arxiv.org/abs/2504.16054) | official-snapshot;  |
| X-VLA | [7.6 Score / 3.3% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [X-VLA](https://arxiv.org/abs/2510.10274) | official-snapshot;  |
| Xiaomi-Robotics-0 | [7.9 Score / 3.9% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [Xiaomi-Robotics-0](https://arxiv.org/abs/2602.12684) | official-snapshot;  |
| StarVLA | [4.1 Score / 1.7% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [starVLA](https://arxiv.org/abs/2604.05014) | official-snapshot;  |
| GalaxeaVLA (G0) | [9 Score / 4.4% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [Galaxea G0](https://arxiv.org/abs/2509.00576) | official-snapshot;  |
| Pi-0 | [5.8 Score / 1.7% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [π0](https://arxiv.org/abs/2410.24164) | official-snapshot;  |
| GROOT-N1.7 | [5.9 Score / 1.7% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | Exact paper unverified / see mapping below | official-snapshot;  |
| InternVLA-A1 | [12 Score / 7.2% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [InternVLA-A1](https://arxiv.org/abs/2601.02456) | official-snapshot;  |
| DM0 | [0 Score / 0% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [DM0](https://arxiv.org/abs/2602.14974) | official-snapshot;  |
| Spirit v1.5 | [1.6 Score / 0.6% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | Exact paper unverified / see mapping below | official-snapshot;  |
| SLA-Preview | [42.33 Score / 33.89% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [SLA](https://arxiv.org/abs/2611.08373) | official-snapshot;  |
| MWA-Phoenix | [41.61 Score / 30% SR](https://robodojo-benchmark.com/leaderboard?bench=realworld) | [MWA-Phoenix](https://arxiv.org/abs/2611.24938) | official-snapshot;  |

### sim · Policy · task-specific

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SmolVLA (Single Task) | [1.82 Score / 0.85% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [SmolVLA](https://arxiv.org/abs/2506.01844) | official-snapshot; Score measures task progress; SR measures complete-task success. |
| ACT (Single Task) | [1.08 Score / 0.47% SR](https://robodojo-benchmark.com/leaderboard?bench=sim) | [ACT](https://arxiv.org/abs/2304.13705) | official-snapshot; Score measures task progress; SR measures complete-task success. |

### Primary · Guided world-action policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Steer-S1 · guided | [41.67 Score / 34.24% SR](https://arxiv.org/html/2612.15277) | [Steer-S1](https://arxiv.org/abs/2612.15277) | primary-table-checked; Checked Section 4 and Table 2. External GPT-6.1 Terra System 2 supplies guidance with medium reasoning effort. Five categories have equal weight. |

### Primary · HWM-0 technical-report policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HWM-0 | [48.2 Score / 40.89% SR](https://arxiv.org/pdf/2612.24933) | [HWM-0](https://arxiv.org/abs/2612.24933) | primary-table-checked; Checked Table 2. Report checkpoint policy with five equally weighted categories and three seeds. Distinct from the board label HWM-0 Preview. |

### Primary · Paper-only simulation policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| STARFlow Policy | [11.31 Score / 6.79% SR](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Table 17. The authors evaluated their own policy in simulation and cited November 22 reference rows. No board rank assigned. |

### Primary · LoopROS five-category simulation study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LoopROS | [83.88 Score / 80.33% SR](https://arxiv.org/html/2612.16642) | [LoopROS](https://arxiv.org/abs/2612.16642) | primary-table-checked; Checked Table 1 and Tables S1–S3. Ten scored episodes per task with equal weighting across five categories. Includes Open. The official Agent comparison omits Open. No official rank assigned. |

### Primary · Self-generated context · all tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Self-Shot | [53.82 progress · 42 tasks including Open](https://arxiv.org/html/2612.20074) | [Self-Shot](https://arxiv.org/abs/2612.20074) | primary-table-checked; Checked Table 2. GPT-6.2 Astra at medium reasoning effort. Starts with empty context, then reuses experience. The 34-task expert-data comparison is a different subset. |

### Primary · Forecast review · ten tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Thinker-RSI · base | [45% · 10 tasks × 10 trials](https://arxiv.org/html/2612.18668) | [Thinker-RSI](https://arxiv.org/abs/2612.18668) | primary-table-checked; Checked Table 1. Color and depth forecasts for trajectory review. Reports 45 successes in 100 trials. This is a study subset. |

### Primary · Memory and policy improvement · two tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Thinker-RSI · both updates | [90% · 2 tasks × 10 trials](https://arxiv.org/html/2612.18668) | [Thinker-RSI](https://arxiv.org/abs/2612.18668) | primary-table-checked; Checked Table 2. 18 successes in 20 trials on stacking bowls and pouring balls into a vase. The color and depth baseline reaches 60% and harness updates alone reach 80% on these same two tasks. |

### Primary · Native policy · all tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GPT-6 Astra · starRoboEval | [20% · 42 tasks × 5 layouts](https://arxiv.org/html/2612.17522) | [starRoboEval](https://arxiv.org/abs/2612.17522) | primary-table-checked; Checked Table 1. 42 successes in 210 trials including Open. Different harness and aggregation from the official Agent board. |

### Primary · Agent · G1/P1

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Emerge-ICL · RUA-ICL | [69.9 Score / 60% SR](https://arxiv.org/html/2612.22199) | [Emerge-ICL](https://arxiv.org/abs/2612.22199) | primary-table-checked; Checked Tables 1 and 4. Five fixed initial states per task. 30 of 50 episodes reached full completion. The average gives equal weight to each task. |

### Primary · Agent · RGB wrist mapping · v2

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Uni-MapX · GPT-6.3 Astra · v2 | [91.02 progress · Five layouts per task](https://arxiv.org/html/2612.22483v2) | [Uni-MapX](https://arxiv.org/abs/2612.22483) | primary-table-checked; Checked Table 1. Four non-Open categories. No depth sensor. Each episode starts with an empty map. The two planners have different sample sizes. |
| Uni-MapX · Gemini 4 Neon · v2 | [77.17 progress · 1,700 episodes](https://arxiv.org/html/2612.22483v2) | [Uni-MapX](https://arxiv.org/abs/2612.22483) | primary-table-checked; Checked Table 1. Four non-Open categories. No depth sensor. Each episode starts with an empty map. The two planners have different sample sizes. |

### Primary · Agent · RGB

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PRIORA-RGB | [85.42% · Four non-Open categories](https://arxiv.org/html/2612.22936) | [PRIORA](https://arxiv.org/abs/2612.22936) | primary-table-checked; Checked Table 3. Excludes simulator depth and fingertip forces. GPT-6.3 Astra and WALL-OSS 1.0 Lite have fixed weights. This is binary success averaged across dimensions. |

### Primary · Agent · Full

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PRIORA-Full | [89.31% · Four non-Open categories](https://arxiv.org/html/2612.22936) | [PRIORA](https://arxiv.org/abs/2612.22936) | primary-table-checked; Checked Table 3. Uses RGB-D and fingertip forces. The authors flag a rule difference. GPT-6.3 Astra and WALL-OSS 1.0 Lite have fixed weights. This is binary success averaged across dimensions. |

### Primary · Agent · wrist RGB · v3

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Uni-MapX · GPT-6.3 Astra · v3 | [98.58 Score / 98.7% SR](https://arxiv.org/html/2612.22483v3) | [Uni-MapX](https://arxiv.org/abs/2612.22483) | primary-table-checked; Checked Tables 1 and 5. Four-category graded score and 230-episode pooled success. The planners share 229 identical layouts. The earlier version has different samples. |
| Uni-MapX · Gemini 4 Neon · v3 | [92.36 Score / 86.1% SR](https://arxiv.org/html/2612.22483v3) | [Uni-MapX](https://arxiv.org/abs/2612.22483) | primary-table-checked; Checked Tables 1 and 5. Four-category graded score and 230-episode pooled success. The planners share 229 identical layouts. The earlier version has different samples. |

### Primary · Agent · preview · with hints

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WorldRUA · with hints | [79.56 Score / 74.44% SR](https://arxiv.org/html/2612.29099) | [HERON-WorldRUA-Preview](https://arxiv.org/abs/2612.29099) | primary-table-checked; Checked Table 1. The authors report 2,100 episodes and seeds 0, 1 and 2. Uses calibrated RGB views and proprioception without depth. Open changes the denominator relative to the Agent board. |

### Primary · Agent · preview · without hints

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WorldRUA · without hints | [77.34 Score / 71.74% SR](https://arxiv.org/html/2612.29099) | [HERON-WorldRUA-Preview](https://arxiv.org/abs/2612.29099) | primary-table-checked; Checked Table 1. The authors report 2,100 episodes and seeds 0, 1 and 2. Uses calibrated RGB views and proprioception without depth. Open changes the denominator relative to the Agent board. |

### Primary · Multi-task policy · memory distillation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GoWAM | [10.64 Score / 7.25% SR](https://arxiv.org/html/2612.28160) | [GoWAM](https://arxiv.org/abs/2612.28160) | primary-table-checked; Checked Table 2. Policy trained without prior embodied robot-data pretraining. The mean includes Open. |

### Primary · Paired scene changes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| KARD · RSI edition | [87.2 Score / 83.3% SR](https://arxiv.org/html/2612.01893v2) | [KnowinAgent for RoboDojo](https://arxiv.org/abs/2612.01893) | primary-table-checked; Checked Version 2, Table 4. Same skills on 12 paired tasks under the earlier RSI protocol. This is a subset of the self-evaluation. |
| KARD · RSI edition | [84.3 Score / 80% SR](https://arxiv.org/html/2612.01893v2) | [KnowinAgent for RoboDojo](https://arxiv.org/abs/2612.01893) | primary-table-checked; Checked Version 2, Table 4. Same skills on 12 paired tasks under the earlier RSI protocol. This is a subset of the self-evaluation. |

### Primary · 32k context · four categories

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Native-RUA-9B | [61.7 Score / 52.9% SR](https://arxiv.org/html/2612.28879) | [Native-RUA](https://arxiv.org/abs/2612.28879) | primary-table-checked; Checked Table 2. The full experiment uses 42 tasks, three seeds and 50 episodes per task per seed. The two aggregates differ in their treatment of Open. |

### Primary · 32k context · five categories

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Native-RUA-9B | [59.8 Score / 51.3% SR](https://arxiv.org/html/2612.28879) | [Native-RUA](https://arxiv.org/abs/2612.28879) | primary-table-checked; Checked Table 2. The full experiment uses 42 tasks, three seeds and 50 episodes per task per seed. The two aggregates differ in their treatment of Open. |

### Primary · Action rehearsal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ARISE · InternW0-Δ | [58.1% · 42 tasks across five dimensions](https://arxiv.org/html/2612.24235) | [ARISE (Action Rehearsal)](https://arxiv.org/abs/2612.24235) | primary-table-checked; Checked Table I(b) and Section V-B. The frozen controller receives stage-specific rehearsal checks. This is a success rate. |

### Primary · Lessons in context

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Lessons, Not Gradients | [57.82% · Five categories](https://arxiv.org/html/2612.27860) | [Lessons, Not Gradients](https://arxiv.org/abs/2612.27860) | primary-table-checked; Checked Table 1. Success averaged over all five dimensions including Open. The frozen model reads lessons from practice. |

### Primary · Scoped code patches · 42 simulated tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SCALPEL · HarnessPAI | [58.8% · 42 simulated tasks](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of HarnessPAI. Average time per iteration is reported separately. |
| SCALPEL · ASPIRE | [41.8% · 42 simulated tasks](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of ASPIRE. Average time per iteration is reported separately. |
| SCALPEL · COAP | [66.7% · 42 simulated tasks](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of COAP. Average time per iteration is reported separately. |

### Primary · Bimanual policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| BiWAM | [7.93 Score / 4.38% SR](https://arxiv.org/html/2612.01138) | [BiWAM](https://arxiv.org/abs/2612.01138) | primary-table-checked; Checked Table 2. The 0.44 billion parameter policy uses no pretraining. Five-capability aggregate including Open. |

### Primary · Hybrid execution · GPT-6 Astra medium

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HoloAgent-1 + HWM-0 · Mid-trained | [47.98 Score / 39.5% SR](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | primary-table-checked; Original report Table 4, arXiv Table 5. This 210-episode subset uses GPT-6 Astra medium. See the separate full evaluation. |

### Primary · Hybrid execution · GPT-6.2 Astra medium

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HoloAgent-1 + HWM-0 · Post-trained | [60.18 Score / 53.33% SR](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | primary-table-checked; Original report Table 4, arXiv Table 5. This 210-episode subset uses GPT-6.2 Astra medium. See the separate full evaluation. |

### Primary · Policy · paper

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| UniWAVE | [27.29 Score / 21.11% SR](https://arxiv.org/html/2612.11656) | [UniWAVE](https://arxiv.org/abs/2612.11656) | primary-table-checked; Checked Table 1. Includes Open. The public board row differs. Checkpoint equivalence remains unverified. |

### Primary · Agent and policy · GPT-6 Astra

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| R²SI | [70.85 Score / 63.13% SR](https://arxiv.org/html/2612.11024v2) | [R²SI](https://arxiv.org/abs/2612.11024) | primary-table-checked; Checked Table 2. Equal weights across Generalization, Precision, Long-Horizon and Memory. Open excluded. The reviewer revises shared tools and instructions. |

### Primary · Visual demonstration

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MXI-RoboICL | [75.93 progress · Four categories](https://arxiv.org/html/2612.31854) | [MXI-RoboICL](https://arxiv.org/abs/2612.31854) | primary-table-checked; Checked Table 1. One visual demonstration on the main tasks. 34 tasks with 597 scored layouts. Open excluded. |
| MXI-RoboICL | [75.37 progress · Five categories](https://arxiv.org/html/2612.31854) | [MXI-RoboICL](https://arxiv.org/abs/2612.31854) | primary-table-checked; Checked Table 2. One visual demonstration on the main tasks. Adds eight zero-shot Open tasks. |

### Primary · Bimanual auxiliary supervision

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| EventVLA (Action Events) | [31.73 Score / 23.47% SR](https://arxiv.org/html/2612.29910) | [EventVLA (Action Events)](https://arxiv.org/abs/2612.29910) | primary-table-checked; Checked Table I. Macro average over nine categories at 60,000 steps with 1,350 rollouts. Separate from official board scoring. |

### Primary · Horizon · Four dimensions excluding Open

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Standalone HWM-0 | [52.95 Score / 45.77% SR](https://arxiv.org/html/2612.35204v1) | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | primary-table-checked; Checked Table 4. Equal dimension weights across 1,700 simulated episodes. Separate from the 210-episode subset. |
| HoloAgent-1 + HWM-0 | [61.11 Score / 53.98% SR](https://arxiv.org/html/2612.35204v1) | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | primary-table-checked; Checked Table 4. Equal dimension weights across 1,700 simulated episodes. Separate from the 210-episode subset. |

### Primary · Horizon · Five dimensions including Open

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Standalone HWM-0 | [48.41 Score / 41.72% SR](https://arxiv.org/html/2612.35204v1) | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | primary-table-checked; Checked Table 4. Equal dimension weights across 2,100 simulated episodes. Separate from the 210-episode subset. |
| HoloAgent-1 + HWM-0 | [58.24 Score / 51.18% SR](https://arxiv.org/html/2612.35204v1) | [HoloAgent-1](https://media.githubusercontent.com/media/HorizonRobotics/HoloAgent/main/docs/holoagent-1/HoloAgent-1-Technical-Report.pdf) | primary-table-checked; Checked Table 4. Equal dimension weights across 2,100 simulated episodes. Separate from the 210-episode subset. |

### Primary · Local Agent evaluation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LongRua-Mech · Astra high | [90.43 Score / 88.27% SR](https://arxiv.org/html/2612.36158) | [LongRua-Mech](https://arxiv.org/abs/2612.36158) | primary-table-checked; Checked Table 2. Single seed, 1,700 episodes, 46 ledgers. Equal dimension weights excluding Open. Pending official verification. Default guards off for the submitted configuration. |
| LongRua-Mech · Sol high | [74.44 Score / 69.1% SR](https://arxiv.org/html/2612.36158) | [LongRua-Mech](https://arxiv.org/abs/2612.36158) | primary-table-checked; Checked Table 2. Single seed, 1,700 episodes, 46 ledgers. Equal dimension weights excluding Open. Pending official verification. Default guards off for the submitted configuration. |
| LongRua-Mech · Sol xhigh | [76.17 Score / 71.33% SR](https://arxiv.org/html/2612.36158) | [LongRua-Mech](https://arxiv.org/abs/2612.36158) | primary-table-checked; Checked Table 2. Single seed, 1,700 episodes, 46 ledgers. Equal dimension weights excluding Open. Pending official verification. Default guards off for the submitted configuration. |

### Primary · Generation budget · 64k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [66.2% · Two training tasks in 328 layouts](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. Two training tasks in 328 layouts. Generation budget of 64k tokens. Success rate only. |

### Primary · Generation budget · 128k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [69.5% · Two training tasks in 328 layouts](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. Two training tasks in 328 layouts. Generation budget of 128k tokens. Success rate only. |

### Primary · Zero-shot programming with RGB-D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PRIME | [11.7% · Extended budget and detailed instructions](https://arxiv.org/html/2612.33800) | [PRIME](https://arxiv.org/abs/2612.33800) | primary-table-checked; Checked Table 2. Extended budget and detailed instructions. No training on this benchmark. Original tool set. |
| PRIME + tools | [17.4% · Extended budget and detailed instructions](https://arxiv.org/html/2612.33800) | [PRIME](https://arxiv.org/abs/2612.33800) | primary-table-checked; Checked Table 2. Extended budget and detailed instructions. No training on this benchmark. Additional tools supplied at test time. |

### Primary · Contact prediction

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PreAct | [42.2 Score / 14% SR](https://arxiv.org/html/2612.34891) | [PreAct](https://arxiv.org/abs/2612.34891) | primary-table-checked; Revised Table 1 retains 42.2 progress and 14% success over five tasks. Earlier manuscript label FoCo-WAM. The historical row ID is unchanged. |

### Primary · Five dimensions with Open

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ORIGIN-0 | [27.07 Score / 21.75% SR](https://arxiv.org/html/2612.40796) | [ORIGIN-0](https://arxiv.org/abs/2612.40796) | primary-table-checked; Checked Table 10. Five dimensions including Open. Table 10 places success before progress. No official submission inferred. |

### Primary · Five dimensions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RUA-R1 · Stage 2 | [16 Score / 13.7% SR](https://arxiv.org/html/2612.41437v2) | [RUA-R1](https://arxiv.org/abs/2612.41437) | primary-table-checked; Version 2, Table 14. 270 episodes with seed 0 and held-out layouts 20 to 24. Macro average includes Open. Uses calibrated depth. |

### Primary · Task-weighted subset

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Boundary-Aware Policy Learning | [69.2% · 26 tasks](https://arxiv.org/html/2611.32238) | [Boundary-Aware Policy Learning](https://arxiv.org/abs/2611.32238) | primary-table-checked; Checked Table 1 and Table S1. Generalization, Memory and Open only. Uses randomized layouts on generalization tasks. |
| Next-Manip | [67.88 Score / 59.58% SR](https://arxiv.org/html/2611.32533) | [Next-Manip](https://arxiv.org/abs/2611.32533) | primary-table-checked; Checked Tables 1 and 2. 20 trials per task. The policy and planner share control. |

### Primary · Five attempts

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SEEK · execution knowledge | [80.8 Score / 76.2% SR](https://arxiv.org/html/2611.33915) | [SEEK · execution knowledge](https://arxiv.org/abs/2611.33915) | primary-table-checked; Checked Table 2. Includes Open with five attempts and no demonstrations. Distinct from the official Agent protocol. |

### Primary · Non-Open tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| The Harness · Fast | [45.35 Score / 37.95% SR](https://arxiv.org/html/2612.39739) | [The Harness](https://arxiv.org/abs/2612.39739) | primary-table-checked; Checked Table 5. Four dimensions excluding Open. Lower-cost configuration evaluated on the same task set. |
| The Harness · Max | [72.12 Score / 64.58% SR](https://arxiv.org/html/2612.39739) | [The Harness](https://arxiv.org/abs/2612.39739) | primary-table-checked; Checked Table 5. Four dimensions excluding Open. Compiled skill programs with SAM 3 and joint control, seed 3. |

### Primary · Frozen controller

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ReWeave | [63.43 Score / 58.25% SR](https://arxiv.org/html/2611.31053) | [ReWeave](https://arxiv.org/abs/2611.31053) | primary-table-checked; Checked Table 2. 42 tasks with Open included. The agent uses a frozen controller, three calibrated RGB-D cameras and a revised harness. Separate from the four-dimension official Agent protocol. |

### Primary · Zero-shot ARX X5

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LightManip-0 | [31.9 Score / 28.5% SR](https://www.lightorigins.com/en/blog/lightmanip-0) | [LightManip-0](https://www.lightorigins.com/en/blog/lightmanip-0) | primary-table-checked; Checked Figure 11. Eight Open tasks with explicit reasoning and planning. Success over the seven tasks excluding general pickup is 22.0%. No full-board rank. |

### Primary · Policy and agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Agent on Guard | [57.26 Score / 50.57% SR](https://arxiv.org/html/2611.30101) | [Agent on Guard](https://arxiv.org/abs/2611.30101) | primary-table-checked; Checked Table 1. 42 tasks and 50 episodes per task. Generalization combines 25 standard and 25 randomized episodes. The five-category mean includes Open. |

### Primary · Fixed text memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SimplEvo · Including Open | [75.32 Score / 69.63% SR](https://arxiv.org/html/2611.11509) | [SimplEvo](https://arxiv.org/abs/2611.11509) | primary-table-checked; Checked Table 2. Paper test layouts, 50 per task across 42 tasks. The four-category comparison excludes Open. The overall comparison includes it. The two numbers use the same memory. |
| SimplEvo · Excluding Open | [74.09 Score / 67.67% SR](https://arxiv.org/html/2611.11509) | [SimplEvo](https://arxiv.org/abs/2611.11509) | primary-table-checked; Checked Table 2. Paper test layouts, 50 per task across 42 tasks. The four-category comparison excludes Open. The overall comparison includes it. The two numbers use the same memory. |

### Primary · Retained programs

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ReSkill | [83.6% · Ten tasks](https://arxiv.org/html/2611.10510) | [ReSkill](https://arxiv.org/abs/2611.10510) | primary-table-checked; Checked Table 1. 282 successes across 337 recorded robustness and selection runs, seed 1 and layouts 10 to 54. No model calls at runtime. This subset has no full-board rank. |

### Primary · Reflex-RUA · 34 tasks excluding Open

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Reflex-RUA-Turbo | [85.3 Score / 81.8% SR](https://arxiv.org/html/2612.47935) | [Reflex-RUA](https://arxiv.org/abs/2612.47935) | primary-table-checked; Checked Table 1. Agent and world action model. 34 tasks excluding Open. Progress and terminal success are reported separately. |
| Reflex-RUA-Flash | [79 Score / 72.5% SR](https://arxiv.org/html/2612.47935) | [Reflex-RUA](https://arxiv.org/abs/2612.47935) | primary-table-checked; Checked Table 1. Agent and world action model. 34 tasks excluding Open. Progress and terminal success are reported separately. |

### Primary · Reflex-RUA · 42 tasks including Open

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Reflex-RUA-Turbo | [83.5 Score / 80.1% SR](https://arxiv.org/html/2612.47935) | [Reflex-RUA](https://arxiv.org/abs/2612.47935) | primary-table-checked; Checked Table 1. Agent and world action model. 42 tasks including Open. Progress and terminal success are reported separately. |
| Reflex-RUA-Flash | [77.6 Score / 71.5% SR](https://arxiv.org/html/2612.47935) | [Reflex-RUA](https://arxiv.org/abs/2612.47935) | primary-table-checked; Checked Table 1. Agent and world action model. 42 tasks including Open. Progress and terminal success are reported separately. |

### Primary · AirDive · Five abilities

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [62.29% · Five abilities](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. RGB-D task-specific controllers on five abilities. |

### Primary · VLMotion · RGB-D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VLMotion · GPT-6.3-Astra high | [30% · 42 tasks](https://arxiv.org/html/2612.44968) | [VLMotion](https://arxiv.org/abs/2612.44968) | primary-table-checked; Checked Table 2. RoboDawn harness and RGB-D observations, 210 episodes across 42 tasks. |
| VLMotion · 6.1-sol max | [17.6% · 42 tasks](https://arxiv.org/html/2612.44968) | [VLMotion](https://arxiv.org/abs/2612.44968) | primary-table-checked; Checked Table 2. RoboDawn harness and RGB-D observations, 210 episodes across 42 tasks. |

### Primary · Neso-Flash · General Pick-up

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · General Pick-up | [75 Score / 75% SR](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Single-task zero-shot transfer. Score denotes process reward and success denotes task completion. |

### Primary · Neso-Flash · Stack Bowls

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Stack Bowls | [2.3 Score / 0% SR](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Single-task zero-shot transfer. Score denotes process reward and success denotes task completion. |

### Primary · Neso · Three tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso · 4B | [2.9 Score / 2.9% SR](https://arxiv.org/html/2612.02557) | [Neso](https://arxiv.org/abs/2612.02557) | primary-table-checked; Checked Table 2. Zero-shot transfer on Solve Equation, General Pick-up and Stack Bowls. Flash uses a smaller set. |
| Neso · 27B | [25.9 Score / 25.1% SR](https://arxiv.org/html/2612.02557) | [Neso](https://arxiv.org/abs/2612.02557) | primary-table-checked; Checked Table 2. Zero-shot transfer on Solve Equation, General Pick-up and Stack Bowls. Flash uses a smaller set. |

### Primary · Physical RSI Gym · Held-out success

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HarnessPAI · GPT-6.2 Astra | [92.6% · Six tasks](https://arxiv.org/html/2612.50975) | [Physical RSI Gym](https://arxiv.org/abs/2612.50975) | primary-table-checked; Checked Table 4. Final success of the adapted agent on six tasks. The official board uses a different protocol. |
| HarnessPAI · DeepSeek-V4.1-Flash | [61.4% · Six tasks](https://arxiv.org/html/2612.50975) | [Physical RSI Gym](https://arxiv.org/abs/2612.50975) | primary-table-checked; Checked Table 4. Final success of the adapted agent on six tasks. The official board uses a different protocol. |

## RoboTwin 2.0

### cotrain · RGB

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GigaBrain-0.7 | [67.36% avg; 66.8% C2C / 67.92% C2R](https://robotwin-platform.github.io/leaderboard) | [GigaBrain-0.7](https://arxiv.org/abs/2608.15875) | official-snapshot; Pretraining budgets differ across models; official-board results are not zero-shot evaluations. |
| π0.5 | [58.33% avg; 70.66% C2C / 46% C2R](https://robotwin-platform.github.io/leaderboard) | [π0.5](https://arxiv.org/abs/2504.16054) | official-snapshot; First released in 2025; not classified as a new 2026 paper. |
| X-WAM | [47.91% avg; 69.98% C2C / 25.84% C2R](https://robotwin-platform.github.io/leaderboard) | [X-WAM](https://arxiv.org/abs/2604.26694) | official-snapshot; The paper's original RoboTwin results and the current Clean50 board are not interchangeable. Predicting depth does not imply measured depth input. |
| X-VLA | [44.45% avg; 67.96% C2C / 20.95% C2R](https://robotwin-platform.github.io/leaderboard) | [X-VLA](https://arxiv.org/abs/2510.10274) | official-snapshot; First released in 2025; a single ALOHA benchmark cannot establish cross-embodiment capability by itself. |
| Xiaomi Robotics-0 | [40.54% avg; 62.86% C2C / 18.22% C2R](https://robotwin-platform.github.io/leaderboard) | [Xiaomi-Robotics-0](https://arxiv.org/abs/2602.12684) | official-snapshot; Runtime depends on hardware and deployment settings; this board evaluates success rate only. |
| EventVLA | [40.66% avg; 65.58% C2C / 15.74% C2R](https://robotwin-platform.github.io/leaderboard) | [EventVLA](https://arxiv.org/abs/2606.20092) | official-snapshot; RoboTwin-MeM memory tasks differ from the standard 50-task benchmark. |
| AHA-WAM | [33.76% avg; 64.32% C2C / 3.2% C2R](https://robotwin-platform.github.io/leaderboard) | [AHA-WAM](https://arxiv.org/abs/2606.09811) | official-snapshot; Revised Table 1 reports 93.40% clean and 92.20% randomized. The separate official Clean50 entry has 64.32% clean and 3.2% randomized. |
| FastWAM | [39.84% avg; 77.76% C2C / 1.92% C2R](https://robotwin-platform.github.io/leaderboard) | [FastWAM](https://arxiv.org/abs/2603.16666) | official-snapshot; This board reports 77.76% clean / 1.92% randomized. Strong clean-scene performance does not establish robustness to randomized appearance; 190 ms refers to the paper's setup. |
| Spatial Forcing | [51.96% avg; 77.18% C2C / 26.74% C2R](https://robotwin-platform.github.io/leaderboard) | [Spatial Forcing](https://arxiv.org/abs/2510.12276) | official-snapshot; First released in 2025. Training-only depth/geometric supervision must not be labeled as measured depth input at inference. |
| starVLA | [24.84% avg; 46.52% C2C / 3.16% C2R](https://robotwin-platform.github.io/leaderboard) | [starVLA](https://arxiv.org/abs/2604.05014) | official-snapshot; The technical report describes a framework. The board does not identify the OFT, GR00T, or pi branch, so one branch cannot explain every reported result. |
| Abot-M0 | [43.88% avg; 57.4% C2C / 30.36% C2R](https://robotwin-platform.github.io/leaderboard) | [Abot-M0](https://arxiv.org/abs/2602.11236) | official-snapshot; ABot-M0 and the subsequent M0.5 must be recorded separately; this row is not M0.5. |
| GalaxeaVLA | [37.72% avg; 62.72% C2C / 12.72% C2R](https://robotwin-platform.github.io/leaderboard) | Exact paper unverified / see mapping below | official-snapshot; The board does not identify G0 versus G0.5. The upstream project now uses G0.5, which does not establish the identity of an older board checkpoint. |
| 4D-WAM | [61.65% avg; 81.5% C2C / 41.8% C2R](https://robotwin-platform.github.io/leaderboard) | [4D-WAM](https://arxiv.org/abs/2608.08023) | official-snapshot; Do not confuse this work with the similarly named autonomous-driving paper 2608.10107. This method uses alignment during training. |
| OLA-Geo | [58.3% avg; 82.96% C2C / 33.64% C2R](https://robotwin-platform.github.io/leaderboard) | Exact paper unverified / see mapping below | official-snapshot; No public paper or official report matching this exact model name was located. |
| UniWAM | [71.34% avg; 75.12% C2C / 67.56% C2R](https://robotwin-platform.github.io/leaderboard) | [UniWAM](https://arxiv.org/abs/2610.02054) | official-snapshot; Distinguish model pretraining from board-specific post-training. The paper's first release is later than the initial board entry. |
| WorldScape Policy 2.0 | [61.71% avg; 84.92% C2C / 38.5% C2R](https://robotwin-platform.github.io/leaderboard) | [WorldScape Policy 2.0](https://arxiv.org/abs/2607.18840) | official-snapshot; Autonomous and interactive visual-goal modes require separate comparisons; this model has version updates. |
| PatchWAM | [79.14% avg; 91.56% C2C / 66.72% C2R](https://robotwin-platform.github.io/leaderboard) | [PatchWAM](https://arxiv.org/abs/2609.25961) | official-snapshot; The adapter originally marked the technical report as forthcoming and arXiv as unavailable. The correspondence between the board's PatchWAM and the Lite checkpoint still needs verification. |
| Discrete Forcing | [35.26% avg; 59.32% C2C / 11.2% C2R](https://robotwin-platform.github.io/leaderboard) | [Discrete Forcing](https://arxiv.org/abs/2609.39526) | official-snapshot; Fewer inference steps do not guarantee the same latency benefit on every platform. Randomized-scene performance remains substantially below clean-scene performance on this board. |
| ViGAR | [74.51% avg; 82% C2C / 67.02% C2R](https://robotwin-platform.github.io/leaderboard) | [ViGAR](https://arxiv.org/abs/2610.02368) | official-snapshot; Real-world experiments cover a limited set of compositional and in-context tasks. A goal-image-conditioned model does not establish general success on open-ended language tasks. |
| CloudRobo-WM-Preview | [81.95% avg; 88.9% C2C / 75% C2R](https://robotwin-platform.github.io/leaderboard) | Exact paper unverified / see mapping below | official-snapshot; A formal CloudRobo-WM PDF with November 13 in its filename was found, but its correspondence to the Preview checkpoint remains uncertain; the entries stay separate. |
| MWA-Phoenix | [79.48% avg; 86.54% C2C / 72.42% C2R](https://robotwin-platform.github.io/leaderboard) | [MWA-Phoenix](https://arxiv.org/abs/2611.24938) | official-snapshot; Approximately 39K effective hours are used for representation learning; WAM pretraining uses the robot subset, with separate post-training for each benchmark. |
| WorldLA | [64.46% avg; 82.18% C2C / 46.74% C2R](https://robotwin-platform.github.io/leaderboard) | Exact paper unverified / see mapping below | official-snapshot; The adapter states that arXiv is unavailable. Its 20K cached frame anchors are derived supervision, not additional demonstrations; this is not an independently verified public paper. |
| GO-3 Nano Preview | [85.01% avg; 88.54% C2C / 81.48% C2R](https://robotwin-platform.github.io/leaderboard) | Exact paper unverified / see mapping below | official-snapshot; The adapter cites GE-Act 2.0 (2609.05588) only as a method reference; no evidence establishes it as the formal report for GO-3 Nano Preview. |
| EWAM | [77.12% avg; 82.16% C2C / 72.08% C2R](https://robotwin-platform.github.io/leaderboard) | [EWAM](https://arxiv.org/abs/2609.39973) | official-snapshot; Depth-wise refers to network depth, not depth-sensor input. Distinguish the robot-data and human-video pretraining regimes. |
| PICA-WAM | [82.69% avg; 90.68% C2C / 74.7% C2R](https://robotwin-platform.github.io/leaderboard) | [PICA-WAM](https://arxiv.org/abs/2610.26813) | official-snapshot; A training framework applicable to multiple WAMs. This board's adapter uses InternW0-Delta as its backbone; results from different backbones are not interchangeable. |
| SLA | [79.15% avg; 85.96% C2C / 72.34% C2R](https://robotwin-platform.github.io/leaderboard) | [SLA](https://arxiv.org/abs/2611.08373) | official-snapshot; Auxiliary geometric modules are used only in training; inference retains the original VLA and does not require measured depth input. |
| Awomo-0.6 | [86.47% avg; 88.16% C2C / 84.78% C2R](https://robotwin-platform.github.io/leaderboard) | Exact paper unverified / see mapping below | official-snapshot; Only the formal Awomo-0.5 report was located. Its report or results must not be presented as Awomo-0.6; the exact 0.6 report remains unverified. |
| CloudRobo-WM | [88.98% avg; 95.28% C2C / 82.68% C2R](https://robotwin-platform.github.io/leaderboard) | [CloudRobo-WM](https://github.com/Barry-Liang/CloudRobo-WM/blob/main/Cloudrobo_WM_20261113.pdf) | official-snapshot; A formal PDF was found, but affiliation and method had not yet been checked in full. The official board ID is CloudRobo_WM_1_2, distinct from Preview. |
| Noe-0-Preview | [90.87% avg; 94.3% C2C / 87.44% C2R](https://github.com/XPolicyLab/XPolicyLab/pull/271) | Exact paper unverified / see mapping below | submitter-reported; Of 2,500 generated clean demonstrations, 31 were excluded during preparation, 50 were held out for validation, and 2,419 were used for posttraining. Submitter-reported results on RoboTwin 6e75b8b using the released cuRobo reproducibility patch and the first 100 valid episodes per task and condition in seed order. The exact checkpoint has no verified formal paper. |

### cotrain · RGB · tactile replay

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ME-Dex-1.0 | [78.85% avg; 89.58% C2C / 68.12% C2R](https://robotwin-platform.github.io/leaderboard) | [ME-Dex-1.0](https://arxiv.org/abs/2609.21449) | official-snapshot; Clean50 training includes additional tactile replay. Board inference has no measured tactile input: values are zeroed while retaining the sensor mask. New upstream AE/VAE results of 80.4/82.5 must not overwrite the official 78.85. |

### sft · RGB

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RDT | [24.11% avg; 34.5% C2C / 13.72% C2R](https://robotwin-platform.github.io/leaderboard) | [RDT](https://arxiv.org/abs/2410.07864) | official-snapshot; This board row uses a separately fine-tuned checkpoint for each task and must be separated from cotrain results. |
| π0 | [31.38% avg; 46.42% C2C / 16.34% C2R](https://robotwin-platform.github.io/leaderboard) | [π0](https://arxiv.org/abs/2410.24164) | official-snapshot; First released in 2024; a 2026 revision does not make it a new 2026 model. This board uses task-specific SFT. |
| ACT | [15.74% avg; 29.74% C2C / 1.74% C2R](https://robotwin-platform.github.io/leaderboard) | [ACT](https://arxiv.org/abs/2304.13705) | official-snapshot; A 2023 baseline trained separately for each task on this board; separate it from multitask foundation-model protocols. |
| DP | [14.34% avg; 28.04% C2C / 0.64% C2R](https://robotwin-platform.github.io/leaderboard) | [DP](https://arxiv.org/abs/2303.04137) | official-snapshot; A 2023 baseline trained separately for each task on this board. |

### sft · RGB-D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DP3 | [30.1% avg; 55.24% C2C / 4.96% C2R](https://robotwin-platform.github.io/leaderboard) | [DP3](https://arxiv.org/abs/2403.03954) | official-snapshot; This row uses measured depth and task-specific SFT; it must not share a ranking with RGB-only cotrain policies. |

### cotrain · RGB-D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PrismWAM | [70.57% avg; 87.98% C2C / 53.16% C2R](https://robotwin-platform.github.io/leaderboard) | [PrismWAM](https://arxiv.org/abs/2610.26564) | official-snapshot; This board configuration requires measured depth. The abstract's description of initial RGB observations does not establish an RGB-only input protocol. |
| PrismWAM* | [83.67% avg; 91.84% C2C / 75.5% C2R](https://robotwin-platform.github.io/leaderboard) | [PrismWAM](https://arxiv.org/abs/2610.26564) | official-snapshot; The 15B model and additional video pretraining differ from standard PrismWAM. Both use measured depth; preserve the meaning of the asterisk. |
| Motubrain 2.0 | [87.29% avg; 91.42% C2C / 83.16% C2R](https://robotwin-platform.github.io/leaderboard) | [Motubrain 2.0](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) | official-snapshot; The board uses the DMD variant at 91.42/83.16; do not substitute the teacher's 90.66/80.30. Self-improvement edits orchestration while weights remain fixed. Preserve the board's measured-depth setting. |

### cotrain · RGB · external goal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HumanWAM-Goal | [89.58% avg; 92.66% C2C / 86.5% C2R](https://github.com/XPolicyLab/XPolicyLab/pull/232) | [HumanWAM-Goal](https://arxiv.org/abs/2611.06817) | submitter-reported; The board configuration uses external goal images from GPT Image 2.5 at inference and task-specific agent-generated reference annotations. The paper's 92.70/84.60 and the board's 92.66/86.50 are separate records. |

### Primary · FAR (DINOv3-H+)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FAR (DINOv3-H+) | [93% avg; 93.3% C2C / 92.7% C2R](https://arxiv.org/html/2612.07966#S4.T3) | [FAR](https://arxiv.org/abs/2612.07966) | primary-table-checked; Author-reported results are kept separate from the official board. Native eager H100 latency is 59.82 ms per chunk, including input/output. |

### Primary · Kairos 3.2 standalone

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Kairos 3.2 standalone | [82.8% avg; 86.1% C2C / 79.5% C2R](https://arxiv.org/html/2612.00978) | [Kairos 3.2](https://arxiv.org/abs/2612.00978) | primary-table-checked; Original table 6. Standalone shared-checkpoint evaluation. Author-reported configuration outside the official board. |

### Primary · Kairos 3.2 + agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Kairos 3.2 + agent | [90.6% avg; 92.3% C2C / 88.9% C2R](https://arxiv.org/html/2612.00978) | [Kairos 3.2](https://arxiv.org/abs/2612.00978) | primary-table-checked; Original table 6. Sparse agent intervention. This result precedes the additional world-model action-selection result. |

### Primary · JAM Base (0.37B)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| JAM Base (0.37B) | [84.64% avg; 85.44% C2C / 83.84% C2R](https://arxiv.org/html/2612.10944) | [JAM](https://arxiv.org/abs/2612.10944) | primary-table-checked; Original table 2. Bimanual evaluation for the Base model using the authors’ separate simulation setting. |

### Primary · Hy-Embodied-Apexio-1.0 (m) without generative tier

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Hy-Embodied-Apexio-1.0 (m) without generative tier | [72.6% avg; 87.4% C2C / 57.8% C2R](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) | [Hy-Embodied-Apexio-1.0](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) | primary-table-checked; Original Table 6. Fifty-task clean-only co-training. The base first-tier cognition and perception-action policy run without an edited goal view. |

### Primary · Hy-Embodied-Apexio-1.0 (m) with generative tier

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Hy-Embodied-Apexio-1.0 (m) with generative tier | [79.4% avg; 87.4% C2C / 71.3% C2R](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) | [Hy-Embodied-Apexio-1.0](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) | primary-table-checked; Original Table 6. Fifty-task clean-only co-training. A generative second tier edits the opening camera view to remove distractors. |

### Primary · StateWAM · Clean

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| StateWAM · Clean | [93.6% · Clean](https://arxiv.org/html/2612.11841) | [StateWAM](https://arxiv.org/abs/2612.11841) | primary-table-checked; Original Table 1. Fifty tasks in the author-reported Clean simulation condition. |

### Primary · StateWAM · Random

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| StateWAM · Random | [93.1% · Random](https://arxiv.org/html/2612.11841) | [StateWAM](https://arxiv.org/abs/2612.11841) | primary-table-checked; Original Table 1. Fifty tasks in the author-reported Random simulation condition. |

### Primary · SpecRUA paired Agent split

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecRUA | [80.7% · 150 paired RoboTwin cases](https://arxiv.org/html/2612.14929) | [SpecRUA](https://arxiv.org/abs/2612.14929) | primary-table-checked; Checked Section 3 and Table 1. Matched case and seed comparison with ORA. This robot-use agent split is separate from the official challenge board. Estimated latency is 941.6 seconds. |

### Primary · HWM-0 clean-demonstration fine-tune

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HWM-0 | [93.08% · Clean](https://arxiv.org/pdf/2612.24933) | [HWM-0](https://arxiv.org/abs/2612.24933) | primary-table-checked; Checked Table 6. Training on Clean demonstrations. The Clean and Random evaluation splits are separate. |
| HWM-0 | [89.62% · Random](https://arxiv.org/pdf/2612.24933) | [HWM-0](https://arxiv.org/abs/2612.24933) | primary-table-checked; Checked Table 6. Training on Clean demonstrations. Random layout and appearance evaluation. |

### Primary · STARFlow Clean training, actions only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| STARFlow Policy · clean | [67.2% · Easy](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Tables 1 and 3. Clean training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. |
| STARFlow Policy · clean | [8.8% · Hard](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Tables 1 and 3. Clean training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. |

### Primary · STARFlow Clean training, generated plans

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| STARFlow Policy · plans | [72% · Easy](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Table 3. Clean training, generated plans. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. |
| STARFlow Policy · plans | [10.8% · Hard](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Table 3. Clean training, generated plans. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. The plan ablation uses ten test episodes per task per split. |

### Primary · STARFlow Clean and randomized training, actions only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| STARFlow Policy · augmented | [91.8% · Easy](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Table 1. Clean and randomized training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. Training adds 500 randomized demonstrations per task. |
| STARFlow Policy · augmented | [88.6% · Hard](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Table 1. Clean and randomized training, actions only. The authors train jointly on 50 ALOHA-AgileX tasks with 50 clean demonstrations per task. Training adds 500 randomized demonstrations per task. |

### Primary · Zero-shot robot-use agent on an unseen robot

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PyRUA-Coder 1.0 | [57.1% · Randomized · 50 tasks](https://arxiv.org/html/2612.17172) | [PyRUA-Coder 1.0](https://arxiv.org/abs/2612.17172) | primary-table-checked; Checked Tables 3 and 5. No RoboTwin adaptation. Five seeds per Aloha-AgileX task yielded 245 valid episodes after five expert-feasibility exclusions. Baseline policies from other work used different budgets. |

### Primary · Paired step correction, main task set

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LingBot-VA · re-noise-and-label | [91.1% · Randomized · 20 tasks](https://arxiv.org/html/2612.17052) | [Re-noise-and-label](https://arxiv.org/abs/2612.17052) | primary-table-checked; Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 999 matched pairs in the main set. Released and uncorrected settings are reference values. |
| LingBot-VA · re-noise-and-label | [92.9% · Clean · 20 tasks](https://arxiv.org/html/2612.17052) | [Re-noise-and-label](https://arxiv.org/abs/2612.17052) | primary-table-checked; Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 1,000 matched pairs in the main set. Released and uncorrected settings are reference values. |

### Primary · Paired step correction, further task set

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LingBot-VA · re-noise-and-label | [86.8% · Randomized · 28 tasks](https://arxiv.org/html/2612.17052) | [Re-noise-and-label](https://arxiv.org/abs/2612.17052) | primary-table-checked; Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 1,400 matched pairs in the further set. Released and uncorrected settings are reference values. |
| LingBot-VA · re-noise-and-label | [96.4% · Clean · 18 tasks](https://arxiv.org/html/2612.17052) | [Re-noise-and-label](https://arxiv.org/abs/2612.17052) | primary-table-checked; Checked Table 2(a). One unguided video step and two action steps with a corrected noise level and label. 900 matched pairs in the further set. Released and uncorrected settings are reference values. |

### Primary · Reconstruction and local search

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SimWorld as Policy | [99.2% · 50 tasks × 15 cases](https://arxiv.org/html/2612.04911) | [SimWorld as Policy](https://arxiv.org/abs/2612.04911) | primary-table-checked; Checked Tables 2 and 5. 744 successes in 750 cases. The frozen base policy uses execution-time simulation search. This evaluation does not establish an official Clean or Randomized challenge score. Reviewed revision 2026-12-10. |

### Primary · Mixed clean and randomized demonstrations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Riemann-1.0 | [94.3% · Clean 94.6% / Randomized 94.0%](https://arxiv.org/html/2608.27033) | [Riemann-1.0](https://arxiv.org/abs/2608.27033) | primary-table-checked; Checked Table 4. 50 bimanual tasks with 50 clean and 500 randomized demonstrations per task. Both evaluation splits use this mixed training condition. |

### Primary · Long-WAM synchronous inference

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Long-WAM · w/o V | [92% · Clean 92.4% / Randomized 91.6%](https://arxiv.org/pdf/2610.10528) | [Long-WAM](https://arxiv.org/abs/2610.10528) | primary-table-checked; Checked Table 2 in the PDF. Action denoising without future video denoising. Synchronous paper evaluation. Excludes asynchronous and optimized latency variants. Clean-only training was not established. |
| Long-WAM · CoD | [93.6% · Clean 94.0% / Randomized 93.1%](https://arxiv.org/pdf/2610.10528) | [Long-WAM](https://arxiv.org/abs/2610.10528) | primary-table-checked; Checked Table 2 in the PDF. Joint denoising of future video and actions. Synchronous paper evaluation. Excludes asynchronous and optimized latency variants. Clean-only training was not established. |
| Long-WAM · IDM | [94.4% · Clean 94.7% / Randomized 94.2%](https://arxiv.org/pdf/2610.10528) | [Long-WAM](https://arxiv.org/abs/2610.10528) | primary-table-checked; Checked Table 2 in the PDF. Predicts future video latents before denoising actions. Synchronous paper evaluation. Excludes asynchronous and optimized latency variants. Clean-only training was not established. |

### Primary · Five randomized tasks · unseen instructions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RAS-WAM | [86.6% · 5 tasks × 100 randomized episodes](https://arxiv.org/html/2612.18449) | [RAS-WAM](https://arxiv.org/abs/2612.18449) | primary-table-checked; Checked Table 2. Each task uses 500 randomized training demonstrations. The five task rates are 65, 88, 95, 96 and 89 percent in paper order. Fast-WAM averages 82.20% on this subset. No full-suite comparison. |

### Primary · Color and ground-truth depth · C2R

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SeGo-WAM · C2R | [73.12% avg; 91.04% C2C / 55.2% C2R](https://arxiv.org/html/2611.35609) | [SeGo-WAM](https://arxiv.org/abs/2611.35609) | primary-table-checked; Checked Section 4.1 and Tables 1 and S1. Simulation supplies ground-truth depth alongside color. Clean demonstrations only. Frozen visual encoders saw clean and randomized observations without actions. Equal weighting of Easy and Hard. |

### Primary · Color and ground-truth depth · Full

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SeGo-WAM · Full | [94.06% · 50 tasks × 100 trials per condition](https://arxiv.org/html/2611.35609) | [SeGo-WAM](https://arxiv.org/abs/2611.35609) | primary-table-checked; Checked Section 4.1 and Tables 1 and S1. Simulation supplies ground-truth depth alongside color. Training includes clean and randomized demonstrations. Both tests are in distribution. Equal weighting of Easy and Hard. Clean test 94.54%, randomized test 93.58%. |

### Primary · Hierarchical memory · paper evaluation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| M²-WAM | [91.24% · Clean and randomized tests](https://arxiv.org/html/2611.33710) | [M²-WAM](https://arxiv.org/abs/2611.33710) | primary-table-checked; Checked Section 4.1 and Table 3. One multi-task policy trains on 50 clean and 500 randomized demonstrations per task across all 50 tasks. The mean combines clean and randomized success with 100 episodes per task. The table does not establish a matching ranked submission. Clean test 91.78%, randomized test 90.7%. |

### Primary · Native policy · short evaluation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GPT-6 Astra · starRoboEval | [17.2% · 50 tasks × 5 trials](https://arxiv.org/html/2612.17522) | [starRoboEval](https://arxiv.org/abs/2612.17522) | primary-table-checked; Checked Table 1. 43 successes in 250 trials. The paper does not report an official Clean50 rank for this experiment. |

### Primary · Frozen LingBot-VLA backend · randomized test

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Harness VLA · Codex | [58% · 50 tasks × 5 randomized seeds](https://arxiv.org/html/2607.08448) | [Harness VLA](https://arxiv.org/abs/2607.08448) | primary-table-checked; Checked Table 6. The agent delegates primitives to a frozen post-trained controller. Reports only clean-to-random performance. |
| Harness VLA · CC | [58.4% · 50 tasks × 5 randomized seeds](https://arxiv.org/html/2607.08448) | [Harness VLA](https://arxiv.org/abs/2607.08448) | primary-table-checked; Checked Table 6. The agent delegates primitives to a frozen post-trained controller. Reports only clean-to-random performance. |

### Primary · Minimal interface · three seeds

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Lento 1.0 | [64% · Seen · held-out episodes](https://arxiv.org/html/2612.18627) | [Lento 1.0](https://arxiv.org/abs/2612.18627) | primary-table-checked; Checked Table 1 and Table 9. Agent trained on executable cells. The training mixture includes LIBERO-130 and RoboTwin. The table reports aggregate success without a four-suite breakdown or an official rank. |

### Primary · Edge and cloud routing · search before testing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| APXInf-RACE | [57% · 50 tasks × 2 seeds × 2 repeats](https://arxiv.org/html/2612.20788) | [APXInf-RACE](https://arxiv.org/abs/2612.20788) | primary-table-checked; Checked Tables I and II. The first seed is reserved for search and the next two for evaluation. The reported 0.68 cloud calls per episode refer to this workload. |

### Primary · Clean-only training · visual planning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Visual Thought Action | [85.08% avg; 86.36% C2C / 83.8% C2R](https://arxiv.org/html/2612.19032) | [Visual Thought Action](https://arxiv.org/abs/2612.19032) | primary-table-checked; Checked Table II. Clean demonstrations only. The clean and randomized success rates differ by 2.56 percentage points. |

### Primary · Synthetic data · two clean tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LinearEWM | [98% · Two clean tasks](https://arxiv.org/html/2612.10559) | [LinearEWM](https://arxiv.org/abs/2612.10559) | primary-table-checked; Checked Table 1. Downstream policy trained with 25 synthetic trajectories per task. The authors test 100 clean trials each for Adjust bottle and Click bell. No randomized score or full-suite ranking. |

### Primary · Agent · randomized scenes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AtomHarness | [62.6% · Randomized only](https://arxiv.org/html/2612.22959) | [AtomHarness](https://arxiv.org/abs/2612.22959) | primary-table-checked; Checked Table 2. Ten scenes per task, 500 in total. Scanning and scripted motions consume the task step budget. No clean evaluation in this row. |

### Primary · Main training · auxiliary geometry

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AuxGeoWAM · main | [93.17% · Clean and Random](https://arxiv.org/html/2612.21728) | [AuxGeoWAM](https://arxiv.org/abs/2612.21728) | primary-table-checked; Checked Table 2. Benchmark demonstrations with simulator depth for training targets. The evaluation split names alone do not establish the training mixture. |

### Primary · Clean-only training · auxiliary geometry

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AuxGeoWAM · clean only | [50.64% · Clean and Random](https://arxiv.org/html/2612.21728) | [AuxGeoWAM](https://arxiv.org/abs/2612.21728) | primary-table-checked; Checked Table 4. Training uses 50 clean demonstrations per task across 50 tasks. Evaluation uses 100 trials per task in each condition without adaptation. |

### Primary · Joint training · ten tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DAWN | [71.3% · Clean only](https://arxiv.org/html/2612.23828) | [DAWN](https://arxiv.org/abs/2612.23828) | primary-table-checked; Checked Table III. One policy jointly trained across ten tasks. Clean test only. The always-on world model is a separate ablation. |

### Primary · Clean and randomized demonstrations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GAF-WAM | [92.37% · Clean and randomized](https://arxiv.org/html/2612.28387) | [GAF-WAM](https://arxiv.org/abs/2612.28387) | primary-table-checked; Checked Table 1. All 50 tasks. Both clean and randomized demonstrations from Fast-WAM are included during training. |

### Primary · Clean to randomized transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WAIM | [81.5% · Clean and randomized](https://arxiv.org/html/2612.26898) | [WAIM](https://arxiv.org/abs/2612.26898) | primary-table-checked; Checked Table 2. Clean-only training with evaluations under both conditions. |

### Primary · History-conditioned policy · clean training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PHASE-X-VLA · Clean | [82.8% · Clean](https://arxiv.org/html/2612.24579) | [PHASE](https://arxiv.org/abs/2612.24579) | primary-table-checked; Checked Table 2. 50 tasks with clean training demonstrations only. Test splits are separate. |
| PHASE-X-VLA · Randomized | [23.9% · Randomized](https://arxiv.org/html/2612.24579) | [PHASE](https://arxiv.org/abs/2612.24579) | primary-table-checked; Checked Table 2. 50 tasks with clean training demonstrations only. Test splits are separate. |

### Primary · Frozen skills after practice

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| KARD · RSI edition | [95% · Ten tasks](https://arxiv.org/html/2612.01893v2) | [KnowinAgent for RoboDojo](https://arxiv.org/abs/2612.01893) | primary-table-checked; Checked Version 2, Table 5. Two Clean practice episodes without demonstrations. The evaluation uses 30 unseen Clean and 30 unseen Randomized episodes. |

### Primary · RGB · Clean training only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Native-RUA-9B | [63.2% · 50 tasks](https://arxiv.org/html/2612.28879) | [Native-RUA](https://arxiv.org/abs/2612.28879) | primary-table-checked; Checked Table 3. RGB agent without external modules. Only Clean examples used in RoboTwin training. |

### Primary · Clean and generated data · standalone

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboEvo² · standalone | [77.5% · Randomized](https://arxiv.org/html/2611.34675) | [RoboEvo²](https://arxiv.org/abs/2611.34675) | primary-table-checked; Checked Table 1. Clean-to-randomized transfer using 2,500 Clean and 5,000 automatically generated examples. The hybrid retains the harness. |

### Primary · Clean and generated data · hybrid

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboEvo² · hybrid | [87.4% · Randomized](https://arxiv.org/html/2611.34675) | [RoboEvo²](https://arxiv.org/abs/2611.34675) | primary-table-checked; Checked Table 1. Clean-to-randomized transfer using 2,500 Clean and 5,000 automatically generated examples. The hybrid retains the harness. |

### Primary · Action rehearsal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ARISE · π0.5 | [94.2% · Hard](https://arxiv.org/html/2612.24235) | [ARISE (Action Rehearsal)](https://arxiv.org/abs/2612.24235) | primary-table-checked; Checked Table I(a) and Section V-B. 50 tasks, 500 episodes with a frozen policy and rehearsal before execution. |

### Primary · Teacher demonstrations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PCAT · round 2 | [29.7% · Three randomized tasks](https://arxiv.org/html/2612.21809) | [PCAT](https://arxiv.org/abs/2612.21809) | primary-table-checked; Checked Table 1. Student alone after two rounds, each adding 15 teacher trajectories. Held-out seeds on move_can_pot, stamp_seal and rotate_qrcode. |

### Primary · Clean training only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| BiWAM | [60.24% · Clean and Randomized](https://arxiv.org/html/2612.01138) | [BiWAM](https://arxiv.org/abs/2612.01138) | primary-table-checked; Checked Table 1. 50 tasks with no pretraining. Training uses only Clean demonstrations. |
| BiWAM-L | [69.05% · Clean and Randomized](https://arxiv.org/html/2612.01138) | [BiWAM](https://arxiv.org/abs/2612.01138) | primary-table-checked; Checked Table 1. 50 tasks with no pretraining. Training uses only Clean demonstrations. |
| UniWAVE | [63.46% · Clean and Randomized](https://arxiv.org/html/2612.11656) | [UniWAVE](https://arxiv.org/abs/2612.11656) | primary-table-checked; Checked Table 2(a). No embodied pretraining. Training uses Clean demonstrations only. |
| World Representation Policy | [93.5% · Clean](https://arxiv.org/html/2612.36783) | [World Representation Policy](https://arxiv.org/abs/2612.36783) | primary-table-checked; Checked Table 2. Clean training only. The table reports separate test settings. |
| World Representation Policy | [74.8% · Randomized](https://arxiv.org/html/2612.36783) | [World Representation Policy](https://arxiv.org/abs/2612.36783) | primary-table-checked; Checked Table 2. Clean training only. The table reports separate test settings. |

### Primary · Single denoising step · FastWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L1FT · FastWAM | [91.3% · Clean and Randomized](https://arxiv.org/html/2612.27170) | [L1FT](https://arxiv.org/abs/2612.27170) | primary-table-checked; Checked Table 2. 50 tasks and 100 fixed cases per task in each condition. The table reports median latency separately. |

### Primary · Single denoising step · ImageWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L1FT · ImageWAM | [93.54% · Clean and Randomized](https://arxiv.org/html/2612.27170) | [L1FT](https://arxiv.org/abs/2612.27170) | primary-table-checked; Checked Table 2. 50 tasks and 100 fixed cases per task in each condition. The table reports median latency separately. |

### Primary · Single denoising step · FasterWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L1FT · FasterWAM | [92.5% · Clean and Randomized](https://arxiv.org/html/2612.27170) | [L1FT](https://arxiv.org/abs/2612.27170) | primary-table-checked; Checked Table 2. 50 tasks and 100 fixed cases per task in each condition. The table reports median latency separately. |

### Primary · Sparse future layers · Fast-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeanWAM · Fast-WAM | [93.3% · Clean and Randomized](https://arxiv.org/html/2612.02077) | [LeanWAM](https://arxiv.org/abs/2612.02077) | primary-table-checked; Checked Table 1. Without embodied pretraining. The authors report a rounded average over 50 tasks and 100 trials per task per setting. |

### Primary · Sparse future layers · Joint-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeanWAM · Joint-WAM | [92.2% · Clean and Randomized](https://arxiv.org/html/2612.02077) | [LeanWAM](https://arxiv.org/abs/2612.02077) | primary-table-checked; Checked Table 1. Without embodied pretraining. The authors report a rounded average over 50 tasks and 100 trials per task per setting. |

### Primary · Sparse future layers · IDM-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeanWAM · IDM-WAM | [92% · Clean and Randomized](https://arxiv.org/html/2612.02077) | [LeanWAM](https://arxiv.org/abs/2612.02077) | primary-table-checked; Checked Table 1. Without embodied pretraining. The authors report a rounded average over 50 tasks and 100 trials per task per setting. |

### Primary · Self-verification · LingBot-VA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Spec-WAM · LingBot-VA | [90.56% · Clean and Randomized](https://arxiv.org/html/2612.29141) | [Spec-WAM](https://arxiv.org/abs/2612.29141) | primary-table-checked; Checked Table 2. The pretrained model drafts and checks video and action states. The comparison uses matched seeds over 50 tasks. Mean latency is 176.14 ms. |

### Primary · Self-verification · Next Forcing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Spec-WAM · Next Forcing | [93.23% · Clean and Randomized](https://arxiv.org/html/2612.29141) | [Spec-WAM](https://arxiv.org/abs/2612.29141) | primary-table-checked; Checked Table 2. The pretrained model drafts and checks video and action states. The comparison uses matched seeds over 50 tasks. Mean latency is 146.68 ms. |

### Primary · Self-verification · OpenWAM-α

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Spec-WAM · OpenWAM-α | [94.01% · Clean and Randomized](https://arxiv.org/html/2612.29141) | [Spec-WAM](https://arxiv.org/abs/2612.29141) | primary-table-checked; Checked Table 2. The pretrained model drafts and checks video and action states. The comparison uses matched seeds over 50 tasks. Mean latency is 224 ms. |

### Primary · Separate draft student · FastWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecWAM · FastWAM | [91.24% · Clean and Randomized](https://arxiv.org/html/2612.05210) | [SpecWAM](https://arxiv.org/abs/2612.05210) | primary-table-checked; Checked Table 1. The 3.3 million parameter draft student uses the frozen teacher cache. Each of 50 tasks has 100 episodes per condition. |

### Primary · Separate draft student · FasterWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecWAM · FasterWAM | [93.18% · Clean and Randomized](https://arxiv.org/html/2612.05210) | [SpecWAM](https://arxiv.org/abs/2612.05210) | primary-table-checked; Checked Table 1. The 3.3 million parameter draft student uses the frozen teacher cache. Each of 50 tasks has 100 episodes per condition. |

### Primary · Clean and Randomized training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FWC-WAM | [92.8% · Clean and Randomized](https://arxiv.org/html/2612.05117) | [FWC-WAM](https://arxiv.org/abs/2612.05117) | primary-table-checked; Checked Table 2. All 50 tasks. Training includes both Clean and Randomized demonstrations. |
| DirectAct · Fast-WAM | [91.03% · Clean and Randomized](https://arxiv.org/html/2612.29037) | [DirectAct](https://arxiv.org/abs/2612.29037) | primary-table-checked; Checked Table 1. One action expert call per chunk. Training uses 2,477 Clean and 24,748 Randomized trajectories after validation holdout. |

### Primary · Dynamic computation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DyWAM · OpenWAM | [93.65% · Reported aggregate](https://arxiv.org/html/2612.01719) | [DyWAM](https://arxiv.org/abs/2612.01719) | primary-table-checked; Checked Table 1. The authors report the aggregate separately from operations per episode. No per-condition values inferred. |

### Primary · Adaptive observation timing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WMH · Motus | [89.22% · 15 tasks](https://arxiv.org/html/2612.24268) | [WMH](https://arxiv.org/abs/2612.24268) | primary-table-checked; Checked Table 1. Frozen policy with a 16-action horizon. The authors report a sample standard deviation of 0.69. |

### Primary · Clean only · All 50 tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Cardea | [81.5% · All 50 tasks](https://arxiv.org/html/2612.27229) | [Cardea](https://arxiv.org/abs/2612.27229) | primary-table-checked; Checked Table 2. Clean-to-clean evaluation on 100 held-out scenes per task with separate gate policies. Checkpoints use smoothed validation success. |

### Primary · Clean only · Seven hard tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Cardea | [63.8% · Seven hard tasks](https://arxiv.org/html/2612.27229) | [Cardea](https://arxiv.org/abs/2612.27229) | primary-table-checked; Checked Table 2. Clean-to-clean evaluation on 100 held-out scenes per task with separate gate policies. Checkpoints use smoothed validation success. |

### Primary · Offline schedule selection

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CliffStop | [90.1% · Clean and Randomized](https://arxiv.org/html/2612.02072) | [CliffStop](https://arxiv.org/abs/2612.02072) | primary-table-checked; Checked Table 1. LingBot-VA on 50 tasks. Two calls per branch without additional training. |

### Primary · Schedule and adapter repair

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CliffStop+R | [90.4% · Clean and Randomized](https://arxiv.org/html/2612.02072) | [CliffStop](https://arxiv.org/abs/2612.02072) | primary-table-checked; Checked Table 1. LingBot-VA on 50 tasks. The repair step uses 1.5 GPU-hours. |

### Primary · From scratch · Clean

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · Clean | [47.94% · Clean and Randomized](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 1. 50 tasks and 100 episodes per task for each setting. 50 Clean examples per task. |
| SwiftWAM-Async · Clean | [48.52% · Clean and Randomized](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 1. 50 tasks and 100 episodes per task for each setting. 50 Clean examples per task. |

### Primary · From scratch · 2D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · 2D | [60.95% · Clean and Randomized](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories with pixel augmentation. |
| SwiftWAM-Async · 2D | [59.89% · Clean and Randomized](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories with pixel augmentation. |

### Primary · From scratch · 3D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · 3D | [78.73% · Clean and Randomized](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories rerendered in three dimensions. Excludes the separate parameter alignment experiment. |
| SwiftWAM-Async · 3D | [78.4% · Clean and Randomized](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 1. 50 tasks and 100 episodes per task for each setting. Clean trajectories rerendered in three dimensions. Excludes the separate parameter alignment experiment. |

### Primary · Cross-embodiment · Clean

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CrossWAM · Aloha-AgileX · Default | [92% · Clean · Default view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Aloha-AgileX · Raised | [81.4% · Clean · Raised view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Aloha-AgileX · Lowered | [68.3% · Clean · Lowered view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · ARX · Default | [73.4% · Clean · Default view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · ARX · Raised | [62.2% · Clean · Raised view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · ARX · Lowered | [53.7% · Clean · Lowered view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Franka · Default | [32.5% · Clean · Default view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Franka · Raised | [26.9% · Clean · Raised view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Franka · Lowered | [28.1% · Clean · Lowered view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 4. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |

### Primary · Cross-embodiment · Randomized

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CrossWAM · Aloha-AgileX · Default | [91.5% · Randomized · Default view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Aloha-AgileX · Raised | [81.1% · Randomized · Raised view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Aloha-AgileX · Lowered | [72% · Randomized · Lowered view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · ARX · Default | [71.2% · Randomized · Default view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · ARX · Raised | [60.7% · Randomized · Raised view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · ARX · Lowered | [56.7% · Randomized · Lowered view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Franka · Default | [33% · Randomized · Default view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Franka · Raised | [26.4% · Randomized · Raised view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |
| CrossWAM · Franka · Lowered | [28.5% · Randomized · Lowered view](https://arxiv.org/html/2612.05268) | [CrossWAM](https://arxiv.org/abs/2612.05268) | primary-table-checked; Checked Table 1. Trained on Aloha-AgileX with the default camera. ARX and Franka are unseen. The reported rate applies to this camera and arm only. Each robot and view combination covers 50 tasks with 100 episodes per task. |

### Primary · Full training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| UniWAVE | [94.28% · Clean and Randomized](https://arxiv.org/html/2612.11656) | [UniWAVE](https://arxiv.org/abs/2612.11656) | primary-table-checked; Checked Table 2(b). No embodied pretraining. Full training includes randomized demonstrations. |

### Primary · No embodied pretraining

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Faster-WAM | [90.5% · Clean and Randomized](https://arxiv.org/html/2608.02365v3) | [Faster-WAM](https://arxiv.org/abs/2608.02365) | primary-table-checked; Checked Table 2. Version 3, separate Clean and Randomized evaluation. |
| GC-WAM | [45.1% · Clean and Randomized](https://arxiv.org/html/2612.29886) | [GeoFirst](https://arxiv.org/abs/2612.29886) | primary-table-checked; Checked Table 2. No embodied pretraining. Clean demonstrations only during task training. |

### Primary · Observation delay · 0 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [87.7% · 50 tasks](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 2. Observation delay · 0 frames. Matched eight-step setting, 2,500 episodes per cell. |

### Primary · Observation delay · 10 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [86.1% · 50 tasks](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 2. Observation delay · 10 frames. Matched eight-step setting, 2,500 episodes per cell. |

### Primary · Observation delay · 20 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [85.3% · 50 tasks](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 2. Observation delay · 20 frames. Matched eight-step setting, 2,500 episodes per cell. |

### Primary · Observation delay · 40 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [82.3% · 50 tasks](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 2. Observation delay · 40 frames. Matched eight-step setting, 2,500 episodes per cell. |

### Primary · Observation delay · 60 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [79.8% · 50 tasks](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 2. Observation delay · 60 frames. Matched eight-step setting, 2,500 episodes per cell. |

### Primary · Observation delay · 80 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [75.1% · 50 tasks](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 2. Observation delay · 80 frames. Matched eight-step setting, 2,500 episodes per cell. |

### Primary · One step

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Drift-WAM | [92.6% · Clean and Randomized](https://arxiv.org/html/2612.29867) | [Drift-WAM](https://arxiv.org/abs/2612.29867) | primary-table-checked; Checked Table 1. No embodied pretraining. Reported latency is 45.5 ms per action chunk. |

### Primary · Embodied pretraining

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GC-WAM | [58% · Clean and Randomized](https://arxiv.org/html/2612.29886) | [GeoFirst](https://arxiv.org/abs/2612.29886) | primary-table-checked; Checked Table 2. Embodied pretraining. Clean demonstrations only during task training. |

### Primary · Streaming at 9.1 Hz

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Solis | [88.94% · Clean](https://arxiv.org/html/2612.30630) | [Solis](https://arxiv.org/abs/2612.30630) | primary-table-checked; Checked Table 2. 50 tasks and 100 episodes per task per condition. The authors report each split separately. |
| Solis | [87.6% · Randomized](https://arxiv.org/html/2612.30630) | [Solis](https://arxiv.org/abs/2612.30630) | primary-table-checked; Checked Table 2. 50 tasks and 100 episodes per task per condition. The authors report each split separately. |

### Primary · Semantic post-training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Democritus | [97.8% · Full training](https://arxiv.org/html/2612.33364) | [Democritus](https://arxiv.org/abs/2612.33364) | primary-table-checked; Checked Tables 1 and 3. 50 Clean demonstrations per task. Adds 500 randomized demonstrations per task and tests both conditions. |
| Democritus | [93.5% · Clean to Clean](https://arxiv.org/html/2612.33364) | [Democritus](https://arxiv.org/abs/2612.33364) | primary-table-checked; Checked Tables 1 and 3. 50 Clean demonstrations per task. No randomized training examples. One hundred trials per task per condition. |
| Democritus | [71% · Clean to Randomized](https://arxiv.org/html/2612.33364) | [Democritus](https://arxiv.org/abs/2612.33364) | primary-table-checked; Checked Tables 1 and 3. 50 Clean demonstrations per task. No randomized training examples. One hundred trials per task per condition. |

### Primary · Pretraining supervision

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PLATO | [89.72% · Clean](https://arxiv.org/html/2612.34276) | [PLATO](https://arxiv.org/abs/2612.34276) | primary-table-checked; Checked Table 1. Actions with world-state supervision. The authors report each evaluation split separately. |
| PLATO | [89.18% · Randomized](https://arxiv.org/html/2612.34276) | [PLATO](https://arxiv.org/abs/2612.34276) | primary-table-checked; Checked Table 1. Actions with world-state supervision. The authors report each evaluation split separately. |

### Primary · One denoising step

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SReWAM | [86.25% · Four Clean tasks](https://arxiv.org/html/2611.36798) | [SReWAM](https://arxiv.org/abs/2611.36798) | primary-table-checked; Checked Table 2. Wrapper-explicit variant evaluated only on four selected Clean tasks. |

### Primary · Sampling budget 1 / 1

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoRe-WAM | [83.39% · Clean and Randomized](https://arxiv.org/html/2612.36925) | [CoRe-WAM](https://arxiv.org/abs/2612.36925) | primary-table-checked; Checked Table 1. One video evaluation and 1 action evaluations per chunk. |

### Primary · Sampling budget 1 / 2

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoRe-WAM | [85.98% · Clean and Randomized](https://arxiv.org/html/2612.36925) | [CoRe-WAM](https://arxiv.org/abs/2612.36925) | primary-table-checked; Checked Table 1. One video evaluation and 2 action evaluations per chunk. |

### Primary · Online world model

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WorldRUA · DeepSeek | [77% · Clean and Randomized](https://arxiv.org/html/2612.38306) | [WorldRUA](https://arxiv.org/abs/2612.38306) | primary-table-checked; Checked Table 2. Zero-shot program rehearsal with active views. Mean episode time 9.5 minutes. |
| WorldRUA · Opus 5.5 | [90.6% · Clean and Randomized](https://arxiv.org/html/2612.38306) | [WorldRUA](https://arxiv.org/abs/2612.38306) | primary-table-checked; Checked Table 2. Zero-shot program rehearsal with active views. Mean episode time 8.0 minutes. |

### Primary · Pipelined cache

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PipeKV · Fast-WAM | [91.06% · Clean and Randomized](https://arxiv.org/html/2612.37657) | [PipeKV](https://arxiv.org/abs/2612.37657) | primary-table-checked; Checked Table 2. Fast-WAM training protocol with pipelined cache inference. |

### Primary · Waypoint selection

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MARPLE · 9B | [52.05% · Clean and Randomized](https://arxiv.org/html/2612.39169) | [MARPLE](https://arxiv.org/abs/2612.39169) | primary-table-checked; Checked Table 3. Qwen3.5-9B trained on RoboTwin alone for three epochs at matched waypoint counts. |

### Primary · Next waypoint prediction

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MARPLE · 27B | [78.8% · Clean only](https://arxiv.org/html/2612.39169) | [MARPLE](https://arxiv.org/abs/2612.39169) | primary-table-checked; Checked Table 2. Three million examples and 1,083 updates. Randomized scenes are absent from this cost comparison. |

### Primary · Cooperative observation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PER +obs | [57.38% · Clean · eight tasks](https://arxiv.org/html/2612.37531) | [PER](https://arxiv.org/abs/2612.37531) | primary-table-checked; Checked Table I. Equal weight per selected task. The second gripper assists observation. |
| PER +obs | [31.63% · Randomized · eight tasks](https://arxiv.org/html/2612.37531) | [PER](https://arxiv.org/abs/2612.37531) | primary-table-checked; Checked Table I. Equal weight per selected task. The second gripper assists observation. |

### Primary · Clean-only training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ORIGIN-0 | [73.69% · Clean and Randomized](https://arxiv.org/html/2612.40796) | [ORIGIN-0](https://arxiv.org/abs/2612.40796) | primary-table-checked; Checked Table 9. 1.3B policy trained jointly on clean demonstrations across 50 tasks. |
| RoboHarness-RL · 9B | [38% · Randomized only](https://arxiv.org/html/2611.32016) | [RoboHarness-RL](https://arxiv.org/abs/2611.32016) | primary-table-checked; Checked Table 3. LiteHarness trained on clean scenes only. Each split has 250 episodes. |
| Pixel Code Policy | [78.24% · Clean only](https://arxiv.org/html/2611.40331) | [Pixel Code Policy](https://arxiv.org/abs/2611.40331) | primary-table-checked; Checked Table III. 100 expert-feasible scenes per task for all 50 tasks. No randomized evaluation in this table. |
| JiL · Fast-WAM | [74.5% · Clean and Randomized](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. 50 tasks. Conditional agent assistance, 30% agent setting. |
| JiL · LingBot-VA | [84.1% · Clean and Randomized](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. 50 tasks. Conditional agent assistance, 30% agent setting. |
| JiL · Fast-WAM · standalone | [63.4% · Clean and Randomized](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. 50 tasks. Consolidated controller, no agent calls. |
| JiL · LingBot-VA · standalone | [75.5% · Clean and Randomized](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. 50 tasks. Consolidated controller, no agent calls. |

### Primary · Calibrated views

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VoxWAM · RGB | [92.8% · Clean](https://arxiv.org/html/2612.40194) | [VoxWAM](https://arxiv.org/abs/2612.40194) | primary-table-checked; Checked Table 1. Color observations with inferred geometry. The authors give separate test rates without a combined mean. |
| VoxWAM · RGB | [92.3% · Randomized](https://arxiv.org/html/2612.40194) | [VoxWAM](https://arxiv.org/abs/2612.40194) | primary-table-checked; Checked Table 1. Color observations with inferred geometry. The authors give separate test rates without a combined mean. |

### Primary · Multi-task distillation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MF-OPD | [80.3% · Four tasks](https://arxiv.org/html/2612.41128) | [MF-OPD](https://arxiv.org/abs/2612.41128) | primary-table-checked; Checked Table 1. One shared policy on the four listed tasks. The specialists are evaluated separately. |

### Primary · Clean-to-random transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AT-RoPE · π0.5 | [59.5% · Clean and Randomized](https://arxiv.org/html/2612.37738) | [AT-RoPE](https://arxiv.org/abs/2612.37738) | primary-table-checked; Checked Table 3. Clean training with randomized transfer. Keep separate from mixed training. |
| AT-RoPE · Fast-WAM | [41.7% · Clean and Randomized](https://arxiv.org/html/2612.37738) | [AT-RoPE](https://arxiv.org/abs/2612.37738) | primary-table-checked; Checked Table 3. Clean training with randomized transfer. Keep separate from mixed training. |
| AT-RoPE · OpenWAM-α | [69.9% · Clean and Randomized](https://arxiv.org/html/2612.37738) | [AT-RoPE](https://arxiv.org/abs/2612.37738) | primary-table-checked; Checked Table 3. Clean training with randomized transfer. Keep separate from mixed training. |

### Primary · Cross-simulator agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RUA-R1 · Stage 2 | [60.2% · Randomized only](https://arxiv.org/html/2612.41437v2) | [RUA-R1](https://arxiv.org/abs/2612.41437) | primary-table-checked; Version 2, Tables 2 and 10. 50 tasks, 249 valid episodes out of 250. One simulator timeout excluded. Horizon of 100 turns. |

### Primary · Matched backbones study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| W-WAM | [91.91% · Clean and Randomized](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 2. Matched demonstrations, training schedule and action expert design. Future supervision at training only. 50 tasks with 100 episodes per task under each condition. Joint training on 50 clean and 500 randomized demonstrations per task. |
| Q-VLA | [89.06% · Clean and Randomized](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 2. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. 50 tasks with 100 episodes per task under each condition. Joint training on 50 clean and 500 randomized demonstrations per task. |

### Primary · Clean-only exploration

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Boundary-Aware Policy Learning | [95.6% · Clean](https://arxiv.org/html/2611.32238) | [Boundary-Aware Policy Learning](https://arxiv.org/abs/2611.32238) | primary-table-checked; Checked Table 1. Data collection and exploration use clean scenes. Memory remains frozen at evaluation. |
| Boundary-Aware Policy Learning | [98.4% · Randomized](https://arxiv.org/html/2611.32238) | [Boundary-Aware Policy Learning](https://arxiv.org/abs/2611.32238) | primary-table-checked; Checked Table 1. Data collection and exploration use clean scenes. Memory remains frozen at evaluation. |

### Primary · One demonstration and clean rehearsal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboScript · GPT-6.1-Sol | [83.4% · Clean and Randomized](https://arxiv.org/pdf/2611.12885) | [RoboScript](https://arxiv.org/abs/2611.12885) | primary-table-checked; Checked Table 1 and Section 5.1. 50 tasks with one selected clean demonstration per task. Clean practice precedes frozen memory testing on ten episodes per task in each setting, with unseen instructions. No trained action policy. |
| RoboScript · GPT-5.6-Luna | [77.9% · Clean and Randomized](https://arxiv.org/pdf/2611.12885) | [RoboScript](https://arxiv.org/abs/2611.12885) | primary-table-checked; Checked Table 1 and Section 5.1. 50 tasks with one selected clean demonstration per task. Clean practice precedes frozen memory testing on ten episodes per task in each setting, with unseen instructions. No trained action policy. |
| RoboScript · DeepSeek-V4.1-Flash | [78.1% · Clean and Randomized](https://arxiv.org/pdf/2611.12885) | [RoboScript](https://arxiv.org/abs/2611.12885) | primary-table-checked; Checked Table 1 and Section 5.1. 50 tasks with one selected clean demonstration per task. Clean practice precedes frozen memory testing on ten episodes per task in each setting, with unseen instructions. No trained action policy. |

### Primary · Plan conditioning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LightManip-0 · Short prompts | [57.4% · Seven tasks](https://www.lightorigins.com/en/blog/lightmanip-0) | [LightManip-0](https://www.lightorigins.com/en/blog/lightmanip-0) | primary-table-checked; Checked Figure 12. The same checkpoint runs with two instruction formats. The report specifies 100 episodes per task. No complete 50-task Clean or Randomized result is inferred. |
| LightManip-0 · Grounded plans | [75.1% · Seven tasks](https://www.lightorigins.com/en/blog/lightmanip-0) | [LightManip-0](https://www.lightorigins.com/en/blog/lightmanip-0) | primary-table-checked; Checked Figure 12. The same checkpoint runs with two instruction formats. The report specifies 100 episodes per task. No complete 50-task Clean or Randomized result is inferred. |

### Primary · OmniBrain-0 five-seed test

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OmniBrain-0 · 4B | [87.2% · Clean and Randomized](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 4 and Section 9. 50 tasks and five seeds per setting per task, 500 episodes overall. |
| OmniBrain-0 · 9B | [88.2% · Clean and Randomized](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 4 and Section 9. 50 tasks and five seeds per setting per task, 500 episodes overall. |
| OmniBrain-0 · RSI | [89.4% · Clean and Randomized](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 4 and Section 9. 50 tasks and five seeds per setting per task, 500 episodes overall. |

### Primary · AW-0 execution modes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AW-0 · Direct | [50.7% · Clean and Randomized](https://arxiv.org/html/2610.30136) | [AW-0](https://arxiv.org/abs/2610.30136) | primary-table-checked; Checked Tables 1, 11 and 12. 50 rollouts per task per setting across 50 tasks. The hybrid mode can execute skill code in place of an action chunk. |
| AW-0 · Hybrid | [46.2% · Clean and Randomized](https://arxiv.org/html/2610.30136) | [AW-0](https://arxiv.org/abs/2610.30136) | primary-table-checked; Checked Tables 1, 11 and 12. 50 rollouts per task per setting across 50 tasks. The hybrid mode can execute skill code in place of an action chunk. |

### Primary · REA 100 scenes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| REA · Code | [55% · 50 clean and 50 randomized episodes](https://arxiv.org/html/2610.42053) | [REA](https://arxiv.org/abs/2610.42053) | primary-table-checked; Checked Table 2. 27 of 50 clean and 28 of 50 randomized scenes succeeded. The overall percentage covers 100 episodes. The historical policies and the extension ran in different windows. |
| REA · Learned | [84% · 50 clean and 50 randomized episodes](https://arxiv.org/html/2610.42053) | [REA](https://arxiv.org/abs/2610.42053) | primary-table-checked; Checked Table 2. 44 of 50 clean and 40 of 50 randomized scenes succeeded. The overall percentage covers 100 episodes. The historical policies and the extension ran in different windows. |
| REA · Mixed | [86% · 50 clean and 50 randomized episodes](https://arxiv.org/html/2610.42053) | [REA](https://arxiv.org/abs/2610.42053) | primary-table-checked; Checked Table 2. 44 of 50 clean and 42 of 50 randomized scenes succeeded. The overall percentage covers 100 episodes. The historical policies and the extension ran in different windows. |

### Primary · AirDive · Randomized only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [75.2% · Randomized only](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. All randomized starts informed development. |

### Primary · ReCAST-WAM · Clean training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ReCAST-WAM · Fast-WAM | [67.56% · Clean and randomized](https://arxiv.org/html/2612.46953) | [ReCAST-WAM](https://arxiv.org/abs/2612.46953) | primary-table-checked; Checked Table 1. RGB, 50 clean demonstrations per task across 50 tasks. Initialization from Fast-WAM. |
| ReCAST-WAM · OpenWAM-α | [78.99% · Clean and randomized](https://arxiv.org/html/2612.46953) | [ReCAST-WAM](https://arxiv.org/abs/2612.46953) | primary-table-checked; Checked Table 1. RGB, 50 clean demonstrations per task across 50 tasks. Initialization from OpenWAM-α. |
| ReCAST-WAM · InternW0-Δ | [86.51% · Clean and randomized](https://arxiv.org/html/2612.46953) | [ReCAST-WAM](https://arxiv.org/abs/2612.46953) | primary-table-checked; Checked Table 1. RGB, 50 clean demonstrations per task across 50 tasks. Initialization from InternW0-Δ. |

### Primary · ED-WAM · Matched training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ED-WAM | [91.4% · Clean and randomized](https://arxiv.org/html/2612.46225) | [ED-WAM](https://arxiv.org/abs/2612.46225) | primary-table-checked; Checked Table 2. Matched training. The same mean masks small opposing changes in the two test conditions. |
| Fast-WAM · Matched | [91.4% · Clean and randomized](https://arxiv.org/html/2612.46225) | [ED-WAM](https://arxiv.org/abs/2612.46225) | primary-table-checked; Checked Table 2. Matched training. The same mean masks small opposing changes in the two test conditions. |

### Primary · TideWAM · Clean only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TideWAM | [83.12% · Clean only](https://arxiv.org/html/2612.47704) | [TideWAM](https://arxiv.org/abs/2612.47704) | primary-table-checked; Checked Table II. Joint training across tasks. Only the clean test under clean training is reported here. |

### Primary · VLMotion · Hard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VLMotion · GPT-6.3-Astra high | [80.8% · Hard only](https://arxiv.org/html/2612.44968) | [VLMotion](https://arxiv.org/abs/2612.44968) | primary-table-checked; Checked Table 1. RoboDawn with frozen agents, no demonstrations. 50 tasks and 250 episodes. |
| VLMotion · 6.1-sol max | [46.4% · Hard only](https://arxiv.org/html/2612.44968) | [VLMotion](https://arxiv.org/abs/2612.44968) | primary-table-checked; Checked Table 1. RoboDawn with frozen agents, no demonstrations. 50 tasks and 250 episodes. |

### Primary · InternW0 · Full

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| InternW0 · Full | [93.12% · Clean and randomized](https://arxiv.org/html/2609.27656) | [InternW0](https://arxiv.org/abs/2609.27656) | primary-table-checked; Checked Table 4. Clean and randomized training data, 100 rollouts per task per split across 50 tasks. |

### Primary · InternW0 · Clean training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| InternW0 · Clean training | [75.6% · Clean and randomized](https://arxiv.org/html/2609.27656) | [InternW0](https://arxiv.org/abs/2609.27656) | primary-table-checked; Checked Table 5. Only clean training data, with separate clean and randomized evaluation. |

### Primary · KineBridge-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| KineBridge-WAM | [92.73% · Clean and randomized](https://arxiv.org/html/2612.49933) | [KineBridge-WAM](https://arxiv.org/abs/2612.49933) | primary-table-checked; Checked Table 2. Action-only inference. The visual-depth pathway supports training. |

### Primary · WoI-RUA · Expert pruning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WoI-RUA · DeepSeek · 384 experts | [57.6% · 50 tasks · 500 episodes](https://arxiv.org/pdf/2612.51082) | [WoI-RUA](https://arxiv.org/abs/2612.51082) | primary-table-checked; Checked Table 1. DeepSeek V4.1 Flash 1214 with the same harness. First three seeds overlap expert selection. |
| WoI-RUA · DeepSeek · 128 experts | [56% · 50 tasks · 500 episodes](https://arxiv.org/pdf/2612.51082) | [WoI-RUA](https://arxiv.org/abs/2612.51082) | primary-table-checked; Checked Table 1. DeepSeek V4.1 Flash 1214 with the same harness. First three seeds overlap expert selection. |

### Primary · RoboITT · Failure replay

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboITT · Base | [57.21% · Clean and randomized](https://arxiv.org/html/2612.51119) | [RoboITT](https://arxiv.org/abs/2612.51119) | primary-table-checked; Checked Tables 1 and 6. π₀.₅ on 50 tasks. A 60,000-step base and 20,000 steps per correction round. Each split uses 100 trials per task. |
| RoboITT · Hyb-R1 | [66.62% · Clean and randomized](https://arxiv.org/html/2612.51119) | [RoboITT](https://arxiv.org/abs/2612.51119) | primary-table-checked; Checked Tables 1 and 6. π₀.₅ on 50 tasks. A 60,000-step base and 20,000 steps per correction round. Each split uses 100 trials per task. |
| RoboITT · Hyb-R2 | [70.21% · Clean and randomized](https://arxiv.org/html/2612.51119) | [RoboITT](https://arxiv.org/abs/2612.51119) | primary-table-checked; Checked Tables 1 and 6. π₀.₅ on 50 tasks. A 60,000-step base and 20,000 steps per correction round. Each split uses 100 trials per task. |

### Primary · CFG-DAgger · Correction budgets

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CFG-DAgger · 0% corrections | [71.21% · Seven tasks · 200 scenes each](https://arxiv.org/pdf/2612.51021) | [CFG-DAgger](https://arxiv.org/abs/2612.51021) | primary-table-checked; Checked Table 1. π₀.₅ with guidance scale 2.0. The teleoperated correction fraction varies and failure segments are retained. |
| CFG-DAgger · 25% corrections | [78.14% · Seven tasks · 200 scenes each](https://arxiv.org/pdf/2612.51021) | [CFG-DAgger](https://arxiv.org/abs/2612.51021) | primary-table-checked; Checked Table 1. π₀.₅ with guidance scale 2.0. The teleoperated correction fraction varies and failure segments are retained. |
| CFG-DAgger · 100% corrections | [87.86% · Seven tasks · 200 scenes each](https://arxiv.org/pdf/2612.51021) | [CFG-DAgger](https://arxiv.org/abs/2612.51021) | primary-table-checked; Checked Table 1. π₀.₅ with guidance scale 2.0. The teleoperated correction fraction varies and failure segments are retained. |

### Primary · PhySpark · Fixed scenes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PhySpark · Pretrained | [81.6% · Seven tasks · 100 scenes each](https://arxiv.org/html/2612.08573) | [PhySpark](https://arxiv.org/abs/2612.08573) | primary-table-checked; Checked Tables 2 and G2. Cosmos 3 Nano policy at update 7,500. The two policies see the same fixed scenes. |
| PhySpark · Physics post-training | [89.9% · Seven tasks · 100 scenes each](https://arxiv.org/html/2612.08573) | [PhySpark](https://arxiv.org/abs/2612.08573) | primary-table-checked; Checked Tables 2 and G2. Cosmos 3 Nano policy at update 7,500. The two policies see the same fixed scenes. |

## LIBERO

### Primary · LaRA-VLA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LaRA-VLA | [97.9% · spatial / goal / object / long](https://arxiv.org/html/2602.01166v3) | [LaRA-VLA](https://arxiv.org/abs/2602.01166) | primary-table-checked; Original evaluation table checked on 2026-12-07. Generated multimodal reasoning annotations; four suites, ten tasks per suite and 50 rollouts per task. This is not action-only supervision. |

### Primary · FLASH + Triton-π0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FLASH + Triton-π0 | [93.8% · spatial / object / goal / long](https://arxiv.org/html/2605.13778) | [Realtime-VLA FLASH](https://arxiv.org/abs/2605.13778) | primary-table-checked; Original evaluation table checked on 2026-12-07. FLASH+Triton-pi0 configuration, not FLASH alone; the table reports 19.1 ms average latency and 3.04x speedup. This is an inference-system configuration. |

### Primary · Mixture of Horizons

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Mixture of Horizons | [99% · goal / long / object / spatial](https://arxiv.org/html/2511.19433v1) | [Mixture of Horizons](https://arxiv.org/abs/2511.19433) | primary-table-checked; Original evaluation table checked on 2026-12-07. One jointly trained four-suite policy, 30k iterations, batch 32, one training seed, horizons 3 through 30 in increments of 3; 500 trials per suite and first-five-action execution. Its seven-task RoboTwin study is separate. |

### Primary · SaiVLA-0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SaiVLA-0 | [99% · goal / long / object / spatial](https://arxiv.org/html/2603.08124) | [SaiVLA-0](https://arxiv.org/abs/2603.08124) | primary-table-checked; Original evaluation table checked on 2026-12-07. Tripartite + ParaCAT, N=1, K=16, no ROI; 500 episodes per suite. The paper prints 99.0%, while the community reports the unrounded 98.95% mean. |

### Primary · Qwen-VLA-Instruct

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Qwen-VLA-Instruct | [97.9% · Four-suite aggregate; per-suite values not reported](https://arxiv.org/html/2605.30280v1#S5.T4) | [Qwen-VLA](https://arxiv.org/abs/2605.30280) | primary-table-checked; The 97.9 LIBERO result is for the jointly trained cross-embodiment Instruct model, not separately fine-tuned suite-specific models. Missing per-suite values remain empty. |

### Primary · BPP

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Behavior Prompting Policy (BPP) | [97.48% · goal / long / object / spatial](https://arxiv.org/html/2606.30457v2) | [Behavior Prompting Policy](https://arxiv.org/abs/2606.30457) | primary-table-checked; Appendix C Table 1 reports Spatial=97.40, not the community 98.93. The curated row is corrected; the original community values remain in communityReported and the immutable source snapshot. The paper aggregate is 97.48. |

### Primary · vla-adapter pro

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| vla-adapter pro | [98.5% · goal / long / object / spatial](https://arxiv.org/html/2509.09372) | [VLA-Adapter](https://arxiv.org/abs/2509.09372) | primary-table-checked; Original evaluation table checked on 2026-12-07. Pro with Qwen2.5-0.5B, separate projections and RoPE; batch 16, up to 150k steps. Original VLA-Adapter reports 97.3%, not this Pro result. |

### Primary · pi0.5(Flow-Noise)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| pi0.5(Flow-Noise) | [98.3% · goal / long / object / spatial](https://arxiv.org/html/2510.25889) | [π-RL](https://arxiv.org/abs/2510.25889) | primary-table-checked; Original evaluation table checked on 2026-12-07. One-trajectory SFT followed by online RL of the action expert with the VLM frozen. Additional reward-driven interaction is part of the recipe. |

### Conflict · OpenVLA-OFT (RLinf-GRPO)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenVLA-OFT (RLinf-GRPO) | [98.1% · goal / long / object / spatial](https://vlaleaderboard.com/benchmark/libero) | [RLinf-VLA](https://arxiv.org/abs/2510.06710) | source-conflict; Current paper values differ from the community four-suite row and include LIBERO-90. Preserve the original community record; its exact version remains unresolved. Do not average the five displayed suite values as if all suites contained equal task counts. |

### Primary · x-VLA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| x-VLA | [98.1% · goal / long / object / spatial](https://arxiv.org/html/2510.10274v1) | [X-VLA](https://arxiv.org/abs/2510.10274) | primary-table-checked; Original evaluation table checked on 2026-12-07. Full X-VLA configuration, distinct from the separately reported PEFT/LoRA setting. |

### Primary · Flower

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Flower | [96.9% · goal / long / object / spatial](https://arxiv.org/html/2509.04996v1) | [FLOWER](https://arxiv.org/abs/2509.04996) | primary-table-checked; Original evaluation table checked on 2026-12-07. Four-suite mean excludes LIBERO-90. Fine-tuning uses 30k steps per setting and 50 rollouts per task. Table Long=94.9 differs from surrounding prose mentioning 93.5; the explicit table is used. |

### Primary · Pi0.5

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Pi0.5 | [96.85% · goal / long / object / spatial](https://arxiv.org/html/2510.25889) | [π0.5](https://arxiv.org/abs/2504.16054) | primary-table-checked; Original evaluation table checked on 2026-12-07. Full-dataset SFT baseline in the pi_RL evaluation paper, not Flow-Noise online RL or the original pi0.5 introduction. The paper prints 96.9%; 96.85% is the unrounded mean. |

### Primary · Pi0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Pi0 | [94.15% · goal / long / object / spatial](https://arxiv.org/html/2502.19645v1) | [π0](https://arxiv.org/abs/2410.24164) | primary-table-checked; Original evaluation table checked on 2026-12-07. Fine-tuned pi0 baseline in the OFT evaluation paper, with third-person/wrist images, proprioception and language. The paper prints 94.2%; 94.15% is the unrounded mean. Model-introduction and score sources are different. |

### Primary · smolVLA(0.45b)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| smolVLA(0.45b) | [87.3% · goal / long / object / spatial](https://arxiv.org/html/2506.01844v1) | [SmolVLA](https://arxiv.org/abs/2506.01844) | primary-table-checked; Original evaluation table checked on 2026-12-07. 0.45B model, multitask simulation training, initialized from the VLM without robotics pretraining for this experiment. RoboDojo Single Task conditions do not apply to this row. |

### Primary · pi0fast

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| pi0fast | [85.5% · goal / long / object / spatial](https://arxiv.org/html/2502.19645v1) | [FAST](https://arxiv.org/abs/2501.09747) | primary-table-checked; Original evaluation table checked on 2026-12-07. Fine-tuned pi0+FAST comparison in the OFT evaluation paper. Model-introduction and score sources differ; this is not the weaker VLM-initialized FAST setting. |

### Primary · Octo

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Octo | [75.1% · goal / long / object / spatial](https://arxiv.org/html/2406.09246v3) | [Octo](https://arxiv.org/abs/2405.12213) | primary-table-checked; Primary result is OpenVLA v3 Appendix E, Table 12, not the Octo introduction. v1 lacks these LIBERO experiments. Failed demos removed: 68/500 Spatial, 46/500 Object, 72/500 Goal and 121/500 Long. |

### Primary · VLA-0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VLA-0 | [94.7% · goal / long / object / spatial](https://arxiv.org/html/2510.13054v1) | [VLA-0](https://arxiv.org/abs/2510.13054) | primary-table-checked; Original evaluation table checked on 2026-12-07. No large-scale action pretraining; third-person and wrist images. Ten tasks per suite, 50 episodes per task. |

### Conflict · GR00TN1.6

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GR00TN1.6 | [96.99% · goal / long / object / spatial](https://vlaleaderboard.com/benchmark/libero) | Exact paper unverified / see mapping below | source-conflict; The official N1.6 branch percentages match the community row after rounding, but its Spatial 195/200, Object 197/200 and Long 189/200 counts disagree with those percentages. No aggregate or formal paper is supplied. Keep the version-specific official source and expose the inconsistency. |

### Primary · ThinkAct

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ThinkAct | [84.4% · goal / long / object / spatial](https://arxiv.org/html/2507.16815v1) | [ThinkAct](https://arxiv.org/abs/2507.16815) | primary-table-checked; Original evaluation table checked on 2026-12-07. Reinforced visual latent planning followed by reasoning-enhanced action adaptation; 500 trials per suite and three random seeds. |

### Primary · OpenVLA-OFT

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenVLA-OFT | [97.1% · goal / long / object / spatial](https://arxiv.org/html/2502.19645v1) | [OpenVLA-OFT](https://arxiv.org/abs/2502.19645) | primary-table-checked; Original evaluation table checked on 2026-12-07. Separate suite-specific LoRA fine-tuning, unsuccessful demonstrations filtered, best evaluated checkpoint selected. Third-person/wrist images, proprioception, language, continuous L1 actions, chunk length eight, full-chunk execution; 500 trials per suite. |

### Conflict · CoT-VLA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoT-VLA | [81.13% · goal / long / object / spatial](https://vlaleaderboard.com/benchmark/libero) | [CoT-VLA](https://arxiv.org/abs/2503.22020) | source-conflict; The original paper itself prints 81.13 although its four suite values average 83.925; the community repeats this inconsistency. Preserve the printed value and do not silently substitute ThinkAct's later 83.9 baseline. Three seeds; 500 episodes per suite. |

### Community · 4 suites · verification pending

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| 3DWMT-ABC (Full) | [87.8% · spatial / goal / object / long](https://vlaleaderboard.com/benchmark/libero) | Exact paper unverified / see mapping below | community-unverified; The original table, model version, and training conditions still require individual verification. |

### Primary · RotVLA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RotVLA | [98.2% · spatial / object / goal / long](https://arxiv.org/html/2605.13403) | [RotVLA](https://arxiv.org/abs/2605.13403) | primary-table-checked; Original evaluation table checked on 2026-12-07. One multitask model jointly fine-tuned on four suites for 80k steps; about 1.7B parameters. Its author RoboTwin settings are separate from Clean50. |

### Primary · PredVLA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PredVLA | [75.35% · spatial / goal / object / long](https://arxiv.org/html/2608.26673) | [PredVLA](https://arxiv.org/abs/2608.26673) | primary-table-checked; Original evaluation table checked on 2026-12-07. Fourteen independently trained seeds; 675,732 trainable parameters excluding frozen frontend, no robot-data pretraining. Four-suite mean 75.35 differs from the three-suite mean 86.94; retain seed variability. |

### Primary · ImageWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ImageWAM | [98.4% · spatial / object / goal / long](https://arxiv.org/html/2606.19531#S4.T2) | [ImageWAM](https://arxiv.org/abs/2606.19531) | primary-table-checked; The paper's main RoboTwin results include randomized training data and cannot be compared directly with the clean-demonstration-only official board. LIBERO-Plus remains separate from original LIBERO. |

### Primary · SEAL

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SEAL | [96% · long](https://arxiv.org/html/2510.16281) | [SEAL](https://arxiv.org/abs/2510.16281) | primary-table-checked; Original evaluation table checked on 2026-12-07. LIBERO-10-trained SEAL, Long only, 50 trials per task; GPT-4o runtime verification. Other training datasets yield separate results of 94 and 97. |

### Primary · OAT (L, SigLIP)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OAT (L, SigLIP) | [58.4% · long](https://arxiv.org/html/2604.03191v1) | [The Compression Gap](https://arxiv.org/abs/2604.03191) | primary-table-checked; Original evaluation table checked on 2026-12-07. OAT L with SigLIP; LIBERO-10 only, 300 epochs, evaluation every 50 epochs with 500 rollouts. Reported score is the peak; multiseed variance is left to future work. |

### Primary · CLAP-RF

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CLAP-RF | [97.2% · spatial / object / goal / long](https://arxiv.org/html/2601.04061v2#S5.T4) | [CLAP](https://arxiv.org/abs/2601.04061) | primary-table-checked; 97.2 is the result of one policy jointly trained across all four suites; it is not unconditionally comparable with suite-specific expert models. |

### Primary · SimpleVLA-RL (OpenVLA-OFT)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SimpleVLA-RL (OpenVLA-OFT) | [99.1% · spatial / object / goal / long](https://arxiv.org/html/2509.09674v1#S4.T2) | [SimpleVLA-RL](https://arxiv.org/abs/2509.09674) | primary-table-checked; 99.1 is a mean under a particular four-suite LIBERO protocol; online environment interaction adds a different budget from demonstration-only behavior cloning. |

### Primary · π0-PLD

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π0-PLD | [97.2% · spatial / object / goal](https://arxiv.org/html/2511.00091) | [Probe, Learn, Distill](https://arxiv.org/abs/2511.00091) | primary-table-checked; Original evaluation table checked on 2026-12-07. Three suites excluding Long; pi0 fine-tuned using residual-RL-generated data; 50 test episodes per task. Additional online experience is part of the recipe. |

### Primary · SV-VLA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SV-VLA | [90.9% · goal / object / spatial](https://arxiv.org/html/2604.02965v1) | [SV-VLA](https://arxiv.org/abs/2604.02965) | primary-table-checked; Original evaluation table checked on 2026-12-07. Three suites excluding Long; macro-action chunk 64 with online speculative verification. The 2.17x speedup is relative to a K=8 baseline with 96.0% success in this setup. |

### Primary · FAR (I-JEPA-H)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FAR (I-JEPA-H) | [98.5% · spatial / object / goal / long](https://arxiv.org/html/2612.07966#S4.T2) | [FAR](https://arxiv.org/abs/2612.07966) | primary-table-checked; Original table: Table 2; Section 4.1. One four-suite reported result on 40 seen tasks, with 50 fixed initial states per task. The visual encoder stays frozen. Native eager H100 latency is 46.74 ms per chunk, with input/output included. |

### Primary · VLD-WAM (DiT-L)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VLD-WAM (DiT-L) | [98.4% · spatial / object / goal / long](https://arxiv.org/html/2612.07087) | [VLD-WAM](https://arxiv.org/abs/2612.07087) | primary-table-checked; Original table: Table 3 and appendix per-suite table. Four-suite standard LIBERO evaluation. Feedforward visual latent-change prediction and iterative action denoising are used. Separate from the robustness protocol. |

### Primary · VLD-WAM (DiT-L) · LIBERO-Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VLD-WAM (DiT-L) · LIBERO-Plus | [85.7% · LIBERO-Plus · seven perturbation categories](https://arxiv.org/html/2612.07087) | [VLD-WAM](https://arxiv.org/abs/2612.07087) | primary-table-checked; Original table: Table 3 and appendix perturbation table. The robustness result aggregates seven perturbation categories. It is separate from the four-suite standard LIBERO result. |

### Primary · Kairos 3.2 · standard LIBERO

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Kairos 3.2 · standard LIBERO | [98.3% · standard LIBERO](https://arxiv.org/html/2612.00978) | [Kairos 3.2](https://arxiv.org/abs/2612.00978) | primary-table-checked; Original table 6. Standalone shared-checkpoint model. The aggregate is reported separately from the LIBERO-Plus conditions. |

### Primary · Kairos 3.2 · LIBERO-Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Kairos 3.2 · LIBERO-Plus | [92.9% · LIBERO-Plus](https://arxiv.org/html/2612.00978) | [Kairos 3.2](https://arxiv.org/abs/2612.00978) | primary-table-checked; Original table 6. Standalone shared-checkpoint policy. No external sparse-intervention agent in this row. |

### Primary · Kairos 3.2 + agent · LIBERO-Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Kairos 3.2 + agent · LIBERO-Plus | [96.5% · LIBERO-Plus](https://arxiv.org/html/2612.00978) | [Kairos 3.2](https://arxiv.org/abs/2612.00978) | primary-table-checked; Original table 6. Sparse Judgment-in-the-Loop agent intervention. The paper reports 1.09 agent calls per episode on average. |

### Primary · JAM (0.09B)

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| JAM (0.09B) | [98.4% · spatial / object / goal / long](https://arxiv.org/html/2612.10944) | [JAM](https://arxiv.org/abs/2612.10944) | primary-table-checked; Original table 1. Forty tasks with visual and language inputs. The policy excludes external embodied pretraining and reports A100 model-query latency. |

### Primary · K9D-v2 · LIBERO-PRO

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| K9D-v2 · LIBERO-PRO | [93.8% · LIBERO-PRO · 4 suites and 5 perturbation types](https://arxiv.org/html/2612.08663) | [K9D-v2](https://arxiv.org/abs/2612.08663) | primary-table-checked; Original table 3. The authors run 500 episodes for each suite and perturbation type, 10,000 total. Results use geometry-based tool-assisted execution. |

### Primary · RAPID-WAM action-only · LIBERO-Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RAPID-WAM action-only · LIBERO-Plus | [70.7% · LIBERO-Plus](https://arxiv.org/html/2612.08628) | [RAPID-WAM](https://arxiv.org/abs/2612.08628) | primary-table-checked; Original table A2. Locally trained by the authors under their matched action-only comparison, after 21,700 updates. Distinct from inverse-dynamics and joint variants. |

### Primary · DuoWAM · LIBERO-Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DuoWAM · LIBERO-Plus | [85.2% · LIBERO-Plus](https://arxiv.org/html/2612.12636) | [DuoWAM](https://arxiv.org/abs/2612.12636) | primary-table-checked; Original Table I. Seven perturbation categories, 2,000 LIBERO demonstrations, and 10,030 evaluation episodes in the matched training comparison. |

### Primary · PAD four-suite policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PAD-WAM | [98.2% · Spatial / Object / Goal / Long](https://arxiv.org/html/2612.14844) | [PAD-WAM](https://arxiv.org/abs/2612.14844) | primary-table-checked; Checked Table 2. Four nominal suites. The PAD entry uses selective prediction and no embodied pretraining. |

### Primary · Four-suite robot-use agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Phycoder | [75% · Spatial / Object / Goal / Long](https://arxiv.org/html/2612.15470) | [Phycoder](https://arxiv.org/abs/2612.15470) | primary-table-checked; Checked Section 4 and Table 1. Robot-use agent trained jointly on 40 tasks with binary simulation rewards. Evaluated on held-out initial states with an equal-suite macro average. |

### Primary · Spatial suite joint pose shift

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Gaia-VLA | [83% · LIBERO-Spatial · unseen objects and cameras](https://arxiv.org/html/2612.14139) | [Gaia-VLA](https://arxiv.org/abs/2612.14139) | primary-table-checked; Checked Section 5 and Table 1. LIBERO-Spatial only with joint unseen object and camera poses. The three-simulator mean is 59.3%. |

### Primary · Four suites with pointmap inputs

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GeoAlign-WAM | [97.4% · Spatial / Object / Goal / Long](https://arxiv.org/html/2612.16256) | [GeoAlign-WAM](https://arxiv.org/abs/2612.16256) | primary-table-checked; Checked Tables 2–3. The 6.3B model receives images and pointmaps. The aggregate follows Table 2 and suite values follow Table 3. |

### Primary · Original with imagined complementary view

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Viewpoint Imagination | [90.75% · Spatial / Goal / Object / LIBERO-10](https://arxiv.org/html/2606.10862) | [LIBERO-Occ](https://arxiv.org/abs/2606.10862) | primary-table-checked; Checked Table 2, Ours row. Original evaluation with a generated view. The ground-truth complementary view baseline is excluded. |

### Primary · Single checkpoint across nominal and Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| STARFlow Policy | [98.35% · Spatial / Object / Goal / Long](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Tables 1 and 6. Table 1 reports 1,967 of 2,000 episodes as 98.35%. Table 6 rounds the same result to 98.4%. |

### Primary · Four-suite color-only robot-use agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Unified-RUA-4B | [95.4% · Spatial / Object / Goal / LIBERO-10](https://arxiv.org/html/2612.16356) | [Unified-RUA](https://arxiv.org/abs/2612.16356) | primary-table-checked; Checked Section 4 and Table 1. 2,000 episodes with an offline supervised agent using color images, no external 3D tools and direct continuous action chunks. |

### Primary · Binary stopping without queues

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRUA · Local | [60% · Spatial only · 10 tasks](https://arxiv.org/html/2612.13580) | [FlashRUA](https://arxiv.org/abs/2612.13580) | primary-table-checked; Checked Table 8. One action per decision using gpt-6.2-astra and RoboBrain2.0-7B for binary stopping. One outcome per task. Excludes the queue-based latency study. Reviewed revision 2026-12-10. |
| FlashRUA · Cloud | [50% · Spatial only · 10 tasks](https://arxiv.org/html/2612.13580) | [FlashRUA](https://arxiv.org/abs/2612.13580) | primary-table-checked; Checked Table 8. One action per decision using gpt-6.2-astra and gpt-6.2-sol for binary stopping. One outcome per task. Excludes the queue-based latency study. Reviewed revision 2026-12-10. |

### Primary · Object memory on Goal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Naive E-SlotSSM | [83% · Goal only · 10 tasks](https://arxiv.org/html/2511.11478) | [Embodied-SlotSSM](https://arxiv.org/abs/2511.11478) | primary-table-checked; Checked Version 4, Table 3. 32-token configuration. Task success on the nominal Goal suite. The December 2026 revision supplies the reviewed tables. Reviewed revision 2026-12-07. |

### Primary · Riemann four-suite evaluation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Riemann-1.0 | [99% · Spatial / Object / Goal / Long](https://arxiv.org/html/2608.27033) | [Riemann-1.0](https://arxiv.org/abs/2608.27033) | primary-table-checked; Checked Table 5. Four suites of ten tasks with 50 demonstrations per task. The displayed aggregate is the authors’ rounded value. |

### Primary · Long-WAM inference ablation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Long-WAM · w/o V | [97.3% · Spatial / Object / Goal / Long](https://arxiv.org/pdf/2610.10528) | [Long-WAM](https://arxiv.org/abs/2610.10528) | primary-table-checked; Checked Table 1 in the PDF. Action denoising without future video denoising. |
| Long-WAM · CoD | [97.8% · Spatial / Object / Goal / Long](https://arxiv.org/pdf/2610.10528) | [Long-WAM](https://arxiv.org/abs/2610.10528) | primary-table-checked; Checked Table 1 in the PDF. Joint denoising of future video and actions. Table 1 gives 95.8% for Long. The discussion gives 97.8%, which matches the table average. |
| Long-WAM · IDM | [99.5% · Spatial / Object / Goal / Long](https://arxiv.org/pdf/2610.10528) | [Long-WAM](https://arxiv.org/abs/2610.10528) | primary-table-checked; Checked Table 1 in the PDF. Predicts future video latents before denoising actions. The reported 99.5% average differs from the 99.25% arithmetic mean of the displayed cells. |

### Primary · Color and ground-truth depth · four suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SeGo-WAM | [99.3% · 40 tasks × 50 trials](https://arxiv.org/html/2611.35609) | [SeGo-WAM](https://arxiv.org/abs/2611.35609) | primary-table-checked; Checked Table 2 and Table S1. Simulation supplies ground-truth depth alongside color. No large-scale embodied action pretraining. The same checkpoint transfers to Plus without further tuning. |

### Primary · Residual reuse · 7 cached steps, refresh 0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| C³ache · Fast-WAM | [97.45% · Four suites · 2,000 episodes](https://arxiv.org/html/2606.08962) | [C³ache](https://arxiv.org/abs/2606.08962) | primary-table-checked; Checked Section 4.1 and Table 1. The [0,6] configuration reports 2.10 times baseline speed. The uncached baseline scores 96.90%. Other refresh settings are separate ablations. |

### Primary · Native policy · four suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GPT-6 Astra · starRoboEval | [34.5% · 40 tasks × 5 initial states](https://arxiv.org/html/2612.17522) | [starRoboEval](https://arxiv.org/abs/2612.17522) | primary-table-checked; Checked Tables 1 and 4. 69 successes in 200 cases. Each suite uses 50 initial states. |

### Primary · Frozen controller · agent wrapper

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Harness VLA · CC | [96% · Four suites × 100 trials](https://arxiv.org/html/2607.08448) | [Harness VLA](https://arxiv.org/abs/2607.08448) | primary-table-checked; Checked Table 2. Ten seeds per task with the frozen pi05_libero130_fullshot backend. The paper identifies the coding agent as CC. |

### Primary · Minimal interface · three seeds

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Lento 1.0 | [84.87% · Seen · held-out episodes](https://arxiv.org/html/2612.18627) | [Lento 1.0](https://arxiv.org/abs/2612.18627) | primary-table-checked; Checked Table 1 and Table 9. Agent trained on executable cells. The training mixture includes LIBERO-130 and RoboTwin. The table reports aggregate success without a four-suite breakdown or an official rank. |

### Primary · Joint four-suite fine-tuning · unequal episode counts

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GLA | [99.2% · Spatial, Object, Goal and Long](https://arxiv.org/html/2612.18079) | [GLA](https://arxiv.org/abs/2612.18079) | primary-table-checked; Checked Table 2 and simulation setup. One policy trained jointly for 30,000 steps. The authors specify 20 episodes per task on the first three suites and 50 on Long. Keep their reported cells and average. |

### Primary · Native control · Fast

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SPAR-9B · Fast | [99.55% · Four suites, 2,000 episodes](https://arxiv.org/html/2612.22941) | [SPAR](https://arxiv.org/abs/2612.22941) | primary-table-checked; Checked Table 3. Final 9B policy with zero reasoning tokens. Separate from the RoboDojo transfer checkpoints in Table 7. |

### Primary · Native control · Think

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SPAR-9B · Think | [99.15% · Four suites, 2,000 episodes](https://arxiv.org/html/2612.22941) | [SPAR](https://arxiv.org/abs/2612.22941) | primary-table-checked; Checked Table 3. Final 9B policy with explicit reasoning. Separate from the RoboDojo transfer checkpoints in Table 7. |

### Primary · Agent · proposal review

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Emerge-ICL · RUA-ICL | [98.3% · Four suites, 2,000 episodes](https://arxiv.org/html/2612.22199) | [Emerge-ICL](https://arxiv.org/abs/2612.22199) | primary-table-checked; Checked Table 2. Frozen agent and policy with interaction history and trajectory previews. The paper lists Goal before Spatial. |

### Primary · Tool-free 4B agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TurboRUA · RL | [74.7% · Four suites](https://arxiv.org/html/2612.21840) | [TurboRUA](https://arxiv.org/abs/2612.21840) | primary-table-checked; Checked Table 1. Final reinforcement learning checkpoint. Privileged feedback is used during training. Evaluation uses direct action generation. |

### Primary · Auxiliary geometry during training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AuxGeoWAM | [99.25% · Four suites](https://arxiv.org/html/2612.21728) | [AuxGeoWAM](https://arxiv.org/abs/2612.21728) | primary-table-checked; Checked Table 2. No robot policy pretraining. The table lists Object and Goal before Spatial. The policy cannot read the auxiliary geometry tokens. |

### Primary · GAF-WAM · standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GAF-WAM | [99.15% · Four suites](https://arxiv.org/html/2612.28387) | [GAF-WAM](https://arxiv.org/abs/2612.28387) | primary-table-checked; Checked Table 1. Matched training data and video initialization. Current and predicted geometry directly condition the action expert. |

### Primary · DAWN · standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DAWN | [97.2% · Four suites](https://arxiv.org/html/2612.23828) | [DAWN](https://arxiv.org/abs/2612.23828) | primary-table-checked; Checked Table I. Distilled policy without the world model at inference. Standard evaluation uses 50 episodes per task. |

### Primary · WAIM · standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WAIM | [99.2% · Four suites](https://arxiv.org/html/2612.26898) | [WAIM](https://arxiv.org/abs/2612.26898) | primary-table-checked; Checked Table 1. Shared visual planner with robot-specific action decoding. Plus scores use separate perturbations. |

### Primary · CoLa-WAM-B · standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoLa-WAM-B | [98.8% · Four suites](https://arxiv.org/html/2612.26488) | [CoLa-WAM](https://arxiv.org/abs/2612.26488) | primary-table-checked; Checked Table 1. The 0.5B variant uses compressed task-conditioned features. Keep the small variant separate. |

### Primary · StreamRUA · standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| StreamRUA | [62.5% · Four suites](https://arxiv.org/html/2612.26902) | [StreamRUA](https://arxiv.org/abs/2612.26902) | primary-table-checked; Checked Table 5. The authors use state=0 for 40 tasks, ten per suite. Reference rows with state=1 have different initial conditions. |

### Primary · Action-conditioned feature changes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| EffectVLA | [97.8% · Four suites](https://arxiv.org/html/2612.25986) | [EffectVLA](https://arxiv.org/abs/2612.25986) | primary-table-checked; Checked Table 1. The auxiliary effect predictor supervises the action representation with changes in visual features. |

### Primary · Standard LIBERO training · 32k context

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Native-RUA-9B | [95.8% · Four suites](https://arxiv.org/html/2612.28879) | [Native-RUA](https://arxiv.org/abs/2612.28879) | primary-table-checked; Checked Table 4. 2,000 episodes after standard LIBERO training. The reported four-suite mean excludes both shifts. |

### Primary · Atomic training and limited reasoning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PEAR-Go | [76.5% · Four suites](https://arxiv.org/html/2612.29072) | [PEAR-Go](https://arxiv.org/abs/2612.29072) | primary-table-checked; Checked Table 2. 2,000 episodes. Generated tokens per episode and context per turn measure different costs. |

### Primary · One demonstration per task · mask

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Spotlight-WAM · mask | [88% · Four suites](https://arxiv.org/html/2612.22905) | [Spotlight-WAM](https://arxiv.org/abs/2612.22905) | primary-table-checked; Checked Table 1. Robot pretraining, 40 demonstrations and ten rollouts per task with point maps and simulator masks. |

### Primary · One demonstration per task · estimated

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Spotlight-WAM · estimated | [85.2% · Four suites](https://arxiv.org/html/2612.22905) | [Spotlight-WAM](https://arxiv.org/abs/2612.22905) | primary-table-checked; Checked Table 1. Robot pretraining, 40 demonstrations and ten rollouts per task with estimated grounding. |

### Primary · Scoped code patches · Spatial, Object and Goal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SCALPEL · HarnessPAI | [98.8% · Spatial, Object and Goal](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of HarnessPAI. Average time per iteration is reported separately. |
| SCALPEL · ASPIRE | [98.6% · Spatial, Object and Goal](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of ASPIRE. Average time per iteration is reported separately. |
| SCALPEL · COAP | [99.4% · Spatial, Object and Goal](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of COAP. Average time per iteration is reported separately. |

### Primary · Single denoising step · FastWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L1FT · FastWAM | [97.3% · Four suites](https://arxiv.org/html/2612.27170) | [L1FT](https://arxiv.org/abs/2612.27170) | primary-table-checked; Checked Table 3. 40 tasks and 50 fixed starts per task. The authors fine-tune the pretrained action denoiser. |

### Primary · Single denoising step · ImageWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L1FT · ImageWAM | [98.5% · Four suites](https://arxiv.org/html/2612.27170) | [L1FT](https://arxiv.org/abs/2612.27170) | primary-table-checked; Checked Table 3. 40 tasks and 50 fixed starts per task. The authors fine-tune the pretrained action denoiser. |

### Primary · Single denoising step · FasterWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L1FT · FasterWAM | [98.9% · Four suites](https://arxiv.org/html/2612.27170) | [L1FT](https://arxiv.org/abs/2612.27170) | primary-table-checked; Checked Table 3. 40 tasks and 50 fixed starts per task. The authors fine-tune the pretrained action denoiser. |

### Primary · Sparse future layers · Fast-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeanWAM · Fast-WAM | [97.8% · Four suites](https://arxiv.org/html/2612.02077) | [LeanWAM](https://arxiv.org/abs/2612.02077) | primary-table-checked; Checked Table 2. 2,000 trials without embodied pretraining. Success and training cost are distinct measures. |

### Primary · Sparse future layers · Joint-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeanWAM · Joint-WAM | [98.5% · Four suites](https://arxiv.org/html/2612.02077) | [LeanWAM](https://arxiv.org/abs/2612.02077) | primary-table-checked; Checked Table 2. 2,000 trials without embodied pretraining. Success and training cost are distinct measures. |

### Primary · Sparse future layers · IDM-WAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeanWAM · IDM-WAM | [98.7% · Four suites](https://arxiv.org/html/2612.02077) | [LeanWAM](https://arxiv.org/abs/2612.02077) | primary-table-checked; Checked Table 2. 2,000 trials without embodied pretraining. Success and training cost are distinct measures. |

### Primary · Separate draft student · FastWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecWAM · FastWAM | [97.1% · Four suites](https://arxiv.org/html/2612.05210) | [SpecWAM](https://arxiv.org/abs/2612.05210) | primary-table-checked; Checked Table 1. The student trains for one GPU-hour. The reported speedup includes a separate execution engine. |

### Primary · Separate draft student · FasterWAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecWAM · FasterWAM | [98.6% · Four suites](https://arxiv.org/html/2612.05210) | [SpecWAM](https://arxiv.org/abs/2612.05210) | primary-table-checked; Checked Table 1. The student trains for one GPU-hour. The reported speedup includes a separate execution engine. |

### Primary · Training-time future change targets

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FWC-WAM | [98.6% · Four suites](https://arxiv.org/html/2612.05117) | [FWC-WAM](https://arxiv.org/abs/2612.05117) | primary-table-checked; Checked Table 1. Future changes supervise perception during training. The inference graph is unchanged. |

### Primary · Direct action supervision

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DirectAct · π-style | [94.15% · Four suites](https://arxiv.org/html/2612.29037) | [DirectAct](https://arxiv.org/abs/2612.29037) | primary-table-checked; Checked Table 2. One action expert call per chunk. The RoboTwin experiment uses a different backbone. |

### Primary · Dynamic computation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DyWAM · OpenWAM | [98.85% · Four suites](https://arxiv.org/html/2612.01719) | [DyWAM](https://arxiv.org/abs/2612.01719) | primary-table-checked; Checked Table S3. The routing configuration uses lambda 3. Operations per episode are separate from measured chunk latency. |

### Primary · From scratch · Std

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · Std | [94.6% · Four suites](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Standard training on 2,000 demonstrations. |

### Primary · From scratch · 2D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · 2D | [96.5% · Four suites](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Standard demonstrations with pixel augmentation. |

### Primary · From scratch · Synth

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · Synth | [96.2% · Four suites](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. |
| SwiftWAM-Async · Synth | [95.5% · Four suites](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. |

### Primary · Latent transitions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Φ-WAM | [98.5% · Four suites](https://arxiv.org/html/2612.06836v2) | [Φ-WAM](https://arxiv.org/abs/2612.06836) | primary-table-checked; Checked Table 1. Four standard suites with latent future prediction. |

### Primary · No embodied pretraining

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Faster-WAM | [98.3% · Four suites](https://arxiv.org/html/2608.02365v3) | [Faster-WAM](https://arxiv.org/abs/2608.02365) | primary-table-checked; Checked Table 1. Version 3, lightweight action expert with video backbone. |
| GC-WAM | [98.5% · Four suites](https://arxiv.org/html/2612.29886) | [GeoFirst](https://arxiv.org/abs/2612.29886) | primary-table-checked; Checked Table 1. No embodied pretraining. Depth supervision is applied during training. |

### Primary · Observation delay · 0 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [91% · Four suites](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 1. Observation delay · 0 frames. Local frames update while remote tokens age. |

### Primary · Observation delay · 10 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [83.7% · Four suites](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 1. Observation delay · 10 frames. Local frames update while remote tokens age. |

### Primary · Observation delay · 20 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [79.7% · Four suites](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 1. Observation delay · 20 frames. Local frames update while remote tokens age. |

### Primary · Observation delay · 40 frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeapBot-CE | [70.7% · Four suites](https://arxiv.org/html/2612.13438v2) | [LeapBot-CE](https://arxiv.org/abs/2612.13438) | primary-table-checked; Checked Table 1. Observation delay · 40 frames. Local frames update while remote tokens age. |

### Primary · Policy editing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ManiCycle R3 | [84.68% · 17 tasks](https://arxiv.org/html/2612.30834) | [ManiCycle](https://arxiv.org/abs/2612.30834) | primary-table-checked; Checked Table II. Held-out starts across 17 selected LIBERO-90 and Spatial tasks. |

### Primary · Time-limited execution

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Free-RUA | [56.7% · Spatial, Object and Long](https://arxiv.org/html/2612.32974) | [Free-RUA](https://arxiv.org/abs/2612.32974) | primary-table-checked; Checked Table I. 34 successes in 60 episodes with a 300-second limit. Goal excluded. |

### Primary · Continual session

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| InfiniRUA | [70% · First 80 instances](https://arxiv.org/html/2612.32891) | [InfiniRUA](https://arxiv.org/abs/2612.32891) | primary-table-checked; Checked Table 1. 56 of 80 matched instances. The full ten-hour session has 74 successes in 106 attempts with unmatched coverage. |

### Primary · One step

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Drift-WAM | [98.9% · Four suites](https://arxiv.org/html/2612.29867) | [Drift-WAM](https://arxiv.org/abs/2612.29867) | primary-table-checked; Checked Table 2. No embodied pretraining, one-step prediction. |

### Primary · Embodied pretraining

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GC-WAM | [98.4% · Four suites](https://arxiv.org/html/2612.29886) | [GeoFirst](https://arxiv.org/abs/2612.29886) | primary-table-checked; Checked Table 1. Embodied pretraining. Depth supervision is applied during training. |

### Primary · Streaming · passes per update = 10

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Solis | [98.4% · Four suites](https://arxiv.org/html/2612.30630) | [Solis](https://arxiv.org/abs/2612.30630) | primary-table-checked; Checked Table 1. Streaming policy evaluated with 10 forward passes per update. |

### Primary · Streaming · passes per update = 1

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Solis | [98.3% · Four suites](https://arxiv.org/html/2612.30630) | [Solis](https://arxiv.org/abs/2612.30630) | primary-table-checked; Checked Table 1. Streaming policy evaluated with 1 forward pass per update. |

### Primary · Sparse conditioning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FastWAM + PSF | [97.3% · Four suites](https://arxiv.org/html/2612.30683) | [Progressive Sparse Forcing](https://arxiv.org/abs/2612.30683) | primary-table-checked; Checked Table 1. Mean over three training runs. |

### Primary · 0.5B

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Flow-GRO | [99.2% · Four suites](https://arxiv.org/html/2612.30686) | [Flow-GRO](https://arxiv.org/abs/2612.30686) | primary-table-checked; Checked Table 3. Conditioned-source flow head with the 0.5B model. |

### Primary · Generation budget · 64k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [73.1% · 40 training tasks across four suites](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. 40 training tasks across four suites. Generation budget of 64k tokens. Success rate only. |

### Primary · Generation budget · 128k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [74.3% · 40 training tasks across four suites](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. 40 training tasks across four suites. Generation budget of 128k tokens. Success rate only. |

### Primary · Zero-shot programming with RGB-D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PRIME | [56.5% · Extended control budget](https://arxiv.org/html/2612.33800) | [PRIME](https://arxiv.org/abs/2612.33800) | primary-table-checked; Checked Table 2. Extended control budget. No training on this benchmark. Original tool set. |
| PRIME + tools | [61.5% · Extended control budget](https://arxiv.org/html/2612.33800) | [PRIME](https://arxiv.org/abs/2612.33800) | primary-table-checked; Checked Table 2. Extended control budget. No training on this benchmark. Additional tools supplied at test time. |

### Primary · Scripted demonstrations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Datum-4B · SFT | [74.3% · Four suites](https://arxiv.org/html/2612.35146) | [Datum-4B](https://arxiv.org/abs/2612.35146) | primary-table-checked; Checked Tables 2 and 10. Ten tasks per suite and fifty initial states per task. Supervised training only. |
| Datum-4B · SFT+RL | [80.6% · Four suites](https://arxiv.org/html/2612.35146) | [Datum-4B](https://arxiv.org/abs/2612.35146) | primary-table-checked; Checked Tables 2 and 10. Ten tasks per suite and fifty initial states per task. Forty more reinforcement learning updates. |

### Primary · Semantic post-training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Democritus | [99.6% · Four suites](https://arxiv.org/html/2612.33364) | [Democritus](https://arxiv.org/abs/2612.33364) | primary-table-checked; Checked Tables 1 and 3. 40 tasks with 50 trials each. Same demonstrations as OpenWAM. |

### Primary · Closed

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DR-JEPA | [85.6% · Four suites](https://arxiv.org/html/2612.35193) | [DR-JEPA](https://arxiv.org/abs/2612.35193) | primary-table-checked; Checked Table 1. Single camera. One image per chunk. |

### Primary · Every 25 steps

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DR-JEPA | [80.8% · Four suites](https://arxiv.org/html/2612.35193) | [DR-JEPA](https://arxiv.org/abs/2612.35193) | primary-table-checked; Checked Table 1. Single camera. Images sampled at fixed step intervals between latent updates. |

### Primary · Every 50 steps

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DR-JEPA | [75.7% · Four suites](https://arxiv.org/html/2612.35193) | [DR-JEPA](https://arxiv.org/abs/2612.35193) | primary-table-checked; Checked Table 1. Single camera. Images sampled at fixed step intervals between latent updates. |

### Primary · Pacing coefficient 1

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WeavePace | [97.7% · Four suites](https://arxiv.org/html/2612.33332) | [WeavePace](https://arxiv.org/abs/2612.33332) | primary-table-checked; Checked Table II. Adaptive pacing with coefficient 1. |

### Primary · Pacing coefficient 2.5

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WeavePace | [98.2% · Four suites](https://arxiv.org/html/2612.33332) | [WeavePace](https://arxiv.org/abs/2612.33332) | primary-table-checked; Checked Table II. Adaptive pacing with coefficient 2.5. |

### Primary · Eight frames

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| JEPA (8 frames) | [97.65% · Four suites](https://arxiv.org/html/2612.33834) | [JEPA (8 frames)](https://arxiv.org/abs/2612.33834) | primary-table-checked; Checked Table 4. 50 episodes per task, mean of four suites. |

### Primary · Residual prediction

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AcrossWAM2.0 | [85.7% · Long only](https://arxiv.org/html/2612.31402) | [AcrossWAM2.0](https://arxiv.org/abs/2612.31402) | primary-table-checked; Checked Table 1. Three training seeds with 100 matched LIBERO-10 episodes per seed. |

### Primary · Sampling budget 1 / 1

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoRe-WAM | [97.75% · Four suites](https://arxiv.org/html/2612.36925) | [CoRe-WAM](https://arxiv.org/abs/2612.36925) | primary-table-checked; Checked Table 2. One video evaluation and one action evaluation. |

### Primary · Geometry-derived contact

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| flex-π + 4DTac | [98.7% · Four suites](https://arxiv.org/html/2612.36281) | [4DTac](https://arxiv.org/abs/2612.36281) | primary-table-checked; Checked Table 1. Contact inferred from visual geometry. |

### Primary · Pipelined cache

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PipeKV · π0.5 | [96.45% · Four suites](https://arxiv.org/html/2612.37657) | [PipeKV](https://arxiv.org/abs/2612.37657) | primary-table-checked; Checked Table 1. Action generation with pipelined cache preparation. |

### Primary · 75% pruning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| InfoGainVLA · OpenVLA-OFT | [97% · Four suites](https://arxiv.org/html/2612.37219) | [InfoGainVLA](https://arxiv.org/abs/2612.37219) | primary-table-checked; Checked Table I. 128 visual tokens retained from 512. |

### Primary · High-delay correction

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| NUDGE+ | [82.5% · Four suites](https://arxiv.org/html/2612.38437) | [NUDGE](https://arxiv.org/abs/2612.38437) | primary-table-checked; Checked Table I. Pooled high-delay setting at 12 and 16 steps. 800 total episodes. |

### Primary · Two function evaluations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CF-VLA | [96.5% · Four suites](https://arxiv.org/html/2604.24622) | [CF-VLA](https://arxiv.org/abs/2604.24622) | primary-table-checked; Checked Table 1. Three billion parameters with two action generation stages. |

### Primary · Calibrated views

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VoxWAM · RGB | [98.65% · Four suites](https://arxiv.org/html/2612.40194) | [VoxWAM](https://arxiv.org/abs/2612.40194) | primary-table-checked; Checked Table 1. Aggregate from calibrated color inputs with estimated geometry. |

### Primary · OpenETA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ETA0 | [88.5% · All evaluated tasks](https://arxiv.org/html/2612.40976) | [ETA0](https://arxiv.org/abs/2612.40976) | primary-table-checked; Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. |
| ETA0 | [69% · Long only](https://arxiv.org/html/2612.40976) | [ETA0](https://arxiv.org/abs/2612.40976) | primary-table-checked; Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. |

### Primary · Ordered action transport

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AT-RoPE · π0.5 | [97.4% · Four suites](https://arxiv.org/html/2612.37738) | [AT-RoPE](https://arxiv.org/abs/2612.37738) | primary-table-checked; Checked Table 1. Backbone-specific ordered action composition. |
| AT-RoPE · Fast-WAM | [98.6% · Four suites](https://arxiv.org/html/2612.37738) | [AT-RoPE](https://arxiv.org/abs/2612.37738) | primary-table-checked; Checked Table 1. Backbone-specific ordered action composition. |
| AT-RoPE · OpenWAM-α | [99.4% · Four suites](https://arxiv.org/html/2612.37738) | [AT-RoPE](https://arxiv.org/abs/2612.37738) | primary-table-checked; Checked Table 1. Backbone-specific ordered action composition. |

### Primary · Joint training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MARPLE · 9B Joint | [91% · Four suites](https://arxiv.org/html/2612.39169) | [MARPLE](https://arxiv.org/abs/2612.39169) | primary-table-checked; Checked Table 1. One policy across embodiments. Original suites only. |
| MARPLE · 9B Joint + More Data | [92.5% · Four suites](https://arxiv.org/html/2612.39169) | [MARPLE](https://arxiv.org/abs/2612.39169) | primary-table-checked; Checked Table 1. One policy across embodiments. Original suites only. |

### Primary · Seven simulators

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RUA-R1 · Stage 2 | [89% · Four suites](https://arxiv.org/html/2612.41437v2) | [RUA-R1](https://arxiv.org/abs/2612.41437) | primary-table-checked; Version 2, Table 13. 200 episodes across four suites. Five starts per task at indices 40 to 44. Calibrated RGB-D with segmentation. |

### Primary · Matched backbones study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| W-WAM | [97.3% · Four suites](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 1. Matched demonstrations, training schedule and action expert design. Future supervision at training only. |
| Q-VLA | [96.25% · Four suites](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 1. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. |

### Primary · Current-state initialization

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CPAR | [98.1% · Four suites](https://arxiv.org/html/2612.35237) | [CPAR](https://arxiv.org/abs/2612.35237) | primary-table-checked; Checked Table 1. The paper reports a four-suite average with no large-scale embodied pretraining. |

### Primary · Discrete flow

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DFM-VLA | [98% · Four suites](https://arxiv.org/html/2603.26320) | [DFM-VLA](https://arxiv.org/abs/2603.26320) | primary-table-checked; Checked Table 2. Full model with iterative token refinement. |

### Primary · SPAR scheduling

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AsyncRUA · Synchronous | [99.45% · Four suites](https://arxiv.org/html/2612.35234) | [AsyncRUA](https://arxiv.org/abs/2612.35234) | primary-table-checked; Checked Tables 1 and 6. Synchronous SPAR schedule. 1,989 successes in 2,000 trials. Mean episode time of 11.47 seconds includes failures. Table 6 separates joint successes. |
| AsyncRUA · Asynchronous | [99.3% · Four suites](https://arxiv.org/html/2612.35234) | [AsyncRUA](https://arxiv.org/abs/2612.35234) | primary-table-checked; Checked Tables 1 and 6. Asynchronous SPAR schedule. 1,986 successes in 2,000 trials. Mean episode time of 7.92 seconds includes failures. Table 6 separates joint successes. |

### Primary · RoboACE fixed panels

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboACE · Before evolution | [63.5% · 40 tasks with five reserved initializations each](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |
| RoboACE · After evolution | [99% · 40 tasks with five reserved initializations each](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |

### Primary · Greedy code execution

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| EmbodyAgent · SFT | [14 Successes (out of 100) · Spatial only](https://arxiv.org/html/2611.26196) | [EmbodyAgent](https://arxiv.org/abs/2611.26196) | primary-table-checked; Checked Table 1. Ten held-out states for each of ten Spatial tasks. Greedy decoding. The reinforcement learning checkpoint is from round 64. |
| EmbodyAgent · RL | [84 Successes (out of 100) · Spatial only](https://arxiv.org/html/2611.26196) | [EmbodyAgent](https://arxiv.org/abs/2611.26196) | primary-table-checked; Checked Table 1. Ten held-out states for each of ten Spatial tasks. Greedy decoding. The reinforcement learning checkpoint is from round 64. |

### Primary · Failure-driven post-training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Agentic-Teacher · Base | [79.4% · LIBERO-10 only](https://arxiv.org/html/2611.17394) | [Agentic-Teacher](https://arxiv.org/abs/2611.17394) | primary-table-checked; Checked Table II. Ten long-horizon tasks with the base or corrected π0 policy. Table II lists a 10.4-point difference. The abstract gives 8.4 points. |
| Agentic-Teacher · Corrected | [89.8% · LIBERO-10 only](https://arxiv.org/html/2611.17394) | [Agentic-Teacher](https://arxiv.org/abs/2611.17394) | primary-table-checked; Checked Table II. Ten long-horizon tasks with the base or corrected π0 policy. Table II lists a 10.4-point difference. The abstract gives 8.4 points. |

### Primary · LeWM reader ablations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LeWM · Base | [86.82% · Four suites](https://arxiv.org/html/2612.39328) | [LeWM policy adaptation](https://arxiv.org/abs/2612.39328) | primary-table-checked; Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. |
| LeWM · History | [88.86% · Four suites](https://arxiv.org/html/2612.39328) | [LeWM policy adaptation](https://arxiv.org/abs/2612.39328) | primary-table-checked; Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. |
| LeWM · Gripper | [89.33% · Four suites](https://arxiv.org/html/2612.39328) | [LeWM policy adaptation](https://arxiv.org/abs/2612.39328) | primary-table-checked; Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. |
| LeWM · Both | [91.54% · Four suites](https://arxiv.org/html/2612.39328) | [LeWM policy adaptation](https://arxiv.org/abs/2612.39328) | primary-table-checked; Checked Table III. 1,693 demonstrations across 40 tasks. Each additional reader trains for five epochs on top of the 30-epoch base. The separate full-data protocol uses 2,000 demonstrations. |

### Primary · Motion distillation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DyFlow | [98% · Four suites](https://arxiv.org/html/2612.35065) | [DyFlow](https://arxiv.org/abs/2612.35065) | primary-table-checked; Checked Table 2. Official demonstrations with 50 test episodes per task across four suites. The motion teacher sees adjacent observations during training. |

### Primary · Action selection

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PIVOT · Base policy | [71.2% · Four suites](https://arxiv.org/html/2612.36440) | [PIVOT](https://arxiv.org/abs/2612.36440) | primary-table-checked; Checked Table 4. Ten tasks and 300 episodes per suite. Equal suite weighting. This comparison changes preview selection and excludes offline cloning. |
| PIVOT | [74.3% · Four suites](https://arxiv.org/html/2612.36440) | [PIVOT](https://arxiv.org/abs/2612.36440) | primary-table-checked; Checked Table 4. Ten tasks and 300 episodes per suite. Equal suite weighting. This comparison changes preview selection and excludes offline cloning. |

### Primary · Selective replanning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Fast-RUA · Paired starts | [89.75% · Four suites](https://arxiv.org/html/2612.42814) | [LazyRUA](https://arxiv.org/abs/2612.42814) | primary-table-checked; Checked Table 1. 400 common starts, 100 per suite. The mean of 8.99 planner calls includes failures. |
| Static controller · Paired starts | [86.75% · Four suites](https://arxiv.org/html/2612.42814) | [LazyRUA](https://arxiv.org/abs/2612.42814) | primary-table-checked; Checked Table 1. 400 common starts, 100 per suite. The mean of 6.76 planner calls includes failures. |
| LazyRUA · Paired starts | [88.75% · Four suites](https://arxiv.org/html/2612.42814) | [LazyRUA](https://arxiv.org/abs/2612.42814) | primary-table-checked; Checked Table 1. 400 common starts, 100 per suite. The mean of 6.62 planner calls includes failures. |

### Primary · Trajectory hierarchy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TrajScale-VLA | [98.4% · Four suites](https://arxiv.org/html/2612.42222) | [TrajScale-VLA](https://arxiv.org/abs/2612.42222) | primary-table-checked; Checked Table 1. Four suites with coarse-to-fine action tokens. No additional pretraining indicated in this comparison. |

### Primary · Key event timing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Fast-WAM · Anchor study | [97.2% · Four suites](https://arxiv.org/html/2612.42918) | [AnchorWAM](https://arxiv.org/abs/2612.42918) | primary-table-checked; Checked Table 1. The authors evaluate both methods. Long alone yields 95.2%. The aggregate is the paper value. |
| AnchorWAM · Anchor study | [97.8% · Four suites](https://arxiv.org/html/2612.42918) | [AnchorWAM](https://arxiv.org/abs/2612.42918) | primary-table-checked; Checked Table 1. The authors evaluate both methods. Long alone yields 96.6%. The aggregate is the paper value. |

### Primary · Frozen v304

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Verifiable Experience · v304 | [100% · Four suites](https://arxiv.org/html/2612.41881) | [Verifiable Experience](https://arxiv.org/abs/2612.41881) | primary-table-checked; Checked Table 6, panel A. Frozen full evaluation with 2,000 of 2,000 successes. Excludes development runs and the 56-episode blind subset. |

### Primary · AlphaBrain 2.0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AlphaBrain 2.0 | [98.3% · Four suites](https://arxiv.org/html/2612.45040) | [AlphaBrain 2.0](https://arxiv.org/abs/2612.45040) | primary-table-checked; Checked Table 13. Standard suite average. Long refers to LIBERO-10. |

### Primary · Matched policy initialization

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Fast-RUA · Step 200 | [92% · Four suites](https://arxiv.org/html/2612.44628) | [GoodRUA](https://arxiv.org/abs/2612.44628) | primary-table-checked; Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. |
| GoodRUA · Step 200 | [98.5% · Four suites](https://arxiv.org/html/2612.44628) | [GoodRUA](https://arxiv.org/abs/2612.44628) | primary-table-checked; Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. |

### Primary · Verifiable simulator rewards

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| η₀-RL | [87% · Four suites](https://arxiv.org/html/2612.45317) | [η₀-RL](https://arxiv.org/abs/2612.45317) | primary-table-checked; Checked Table 1. Standard 40 tasks. The comparison uses each agent’s native harness. See Appendix E for the token budget. |

### Primary · Program reuse

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Instant-RUA | [95% · Four suites](https://arxiv.org/html/2612.46283) | [Instant-RUA](https://arxiv.org/abs/2612.46283) | primary-table-checked; Checked Table 3. 76 of 80 starts, 20 per suite. The timing columns use 43 shared successes. Suite entries are counts in the paper. |

### Primary · Privileged distillation, three suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Robota-PD-Lite · Three suites | [72.7% · Three suites](https://arxiv.org/html/2612.46308) | [Robota-PD](https://arxiv.org/abs/2612.46308) | primary-table-checked; Checked Table 1. Stage 2 student, 500 episodes per suite. Long excluded. The student uses visual observations. |

### Primary · Privileged distillation, four suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Robota-PD-Lite · Unseen Long | [62.9% · Four suites](https://arxiv.org/html/2612.46308) | [Robota-PD](https://arxiv.org/abs/2612.46308) | primary-table-checked; Checked Table 2. Three-suite training, 2,000 test episodes including unseen Long. |
| Robota-PD-Lite · Four suites | [71.3% · Four suites](https://arxiv.org/html/2612.46308) | [Robota-PD](https://arxiv.org/abs/2612.46308) | primary-table-checked; Checked Table 2. All four suites in training. 500 test episodes per suite. |

### Primary · WoRV-0 · Four suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WoRV-0 | [89.8% · Four suites](https://arxiv.org/html/2612.47164) | [WoRV-0](https://arxiv.org/abs/2612.47164) | primary-table-checked; Checked Table 10. Standard four-suite evaluation. Perturbations are measured separately. |

### Primary · BasisMerge · Given source

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| BasisMerge · Given source | [92.25% · Four suites](https://arxiv.org/html/2612.47872) | [BasisMerge](https://arxiv.org/abs/2612.47872) | primary-table-checked; Checked Table 1. The source identity is provided. The merged policy uses 400 starts across the four suites. |

### Primary · BasisMerge · Prototype router

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| BasisMerge · Prototype router | [91.25% · Four suites](https://arxiv.org/html/2612.47872) | [BasisMerge](https://arxiv.org/abs/2612.47872) | primary-table-checked; Checked Table 1. The router infers the source identity. The merged policy uses 400 starts across the four suites. |

### Primary · PreMo · 80 episodes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PreMo · Direct | [57.5% · Four suites](https://arxiv.org/html/2612.47921) | [PreMo](https://arxiv.org/abs/2612.47921) | primary-table-checked; Checked Table 1. Frozen Qwen3.8-Flash-Next with 20 episodes per suite. The residual variant corrects the spline trajectory. |
| PreMo · Residual | [68.8% · Four suites](https://arxiv.org/html/2612.47921) | [PreMo](https://arxiv.org/abs/2612.47921) | primary-table-checked; Checked Table 1. Frozen Qwen3.8-Flash-Next with 20 episodes per suite. The residual variant corrects the spline trajectory. |

### Primary · LongcheerVLA-1 · Four suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LongcheerVLA-1 | [98.3% · Four suites](https://arxiv.org/html/2612.45830) | [LongcheerVLA-1](https://arxiv.org/abs/2612.45830) | primary-table-checked; Checked Table II. Four-suite manipulation success under the reported deployment protocol. |

### Primary · ED-WAM · Matched training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ED-WAM | [97.1% · Four suites](https://arxiv.org/html/2612.46225) | [ED-WAM](https://arxiv.org/abs/2612.46225) | primary-table-checked; Checked Table 1. No extra pretraining in this matched comparison. |
| Fast-WAM · Matched | [97% · Four suites](https://arxiv.org/html/2612.46225) | [ED-WAM](https://arxiv.org/abs/2612.46225) | primary-table-checked; Checked Table 1. No extra pretraining in this matched comparison. |

### Primary · Second Nature · Held-out scenes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Second Nature · D0 | [83.7% · Held-out scenes](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 600 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |
| Second Nature · OPD-R-avg | [84.7% · Held-out scenes](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 600 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |

### Primary · Second Nature · Long only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Second Nature · D0 | [51% · Long only](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 100 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |
| Second Nature · OPD-R-avg | [10.3% · Long only](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 100 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |

### Primary · Second Nature · Counterfactual goals

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Second Nature · D0 | [48% · Counterfactual goals](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 200 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |
| Second Nature · OPD-R-avg | [33.5% · Counterfactual goals](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 200 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |

### Primary · AirDive · Base

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [95.25% · Base](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. Base split. |

### Primary · AirDive · LIBERO-90

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [92.22% · LIBERO-90](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. Only one start per task. |

### Primary · CR-VLA · Long · Clean

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CR-VLA | [87.6% · Long only](https://arxiv.org/html/2612.48262) | [CR-VLA](https://arxiv.org/abs/2612.48262) | primary-table-checked; Checked Table 1. Clean input on LIBERO-Long. The robustness average covers other conditions. |
| CR-VLA baseline | [95% · Long only](https://arxiv.org/html/2612.48262) | [CR-VLA](https://arxiv.org/abs/2612.48262) | primary-table-checked; Checked Table 1. Clean input on LIBERO-Long. The robustness average covers other conditions. |

### Primary · CR-VLA · Long · Lowest bandwidth

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CR-VLA | [87.6% · Long only](https://arxiv.org/html/2612.48262) | [CR-VLA](https://arxiv.org/abs/2612.48262) | primary-table-checked; Checked Table 1. Lowest bandwidth input on LIBERO-Long. The robustness average covers other conditions. |
| CR-VLA baseline | [42.8% · Long only](https://arxiv.org/html/2612.48262) | [CR-VLA](https://arxiv.org/abs/2612.48262) | primary-table-checked; Checked Table 1. Lowest bandwidth input on LIBERO-Long. The robustness average covers other conditions. |

### Primary · OpenWAM + OpenLAM

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenWAM + OpenLAM | [99.4% · Four suites](https://arxiv.org/pdf/2612.49308) | [OpenLAM](https://arxiv.org/abs/2612.49308) | primary-table-checked; Checked Table 11. The downstream controller uses latent action supervision. Long denotes LIBERO-10. |

### Primary · InternW0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| InternW0 | [98.6% · Four suites](https://arxiv.org/html/2609.27656) | [InternW0](https://arxiv.org/abs/2609.27656) | primary-table-checked; Checked Table 2. Original InternW0 model. The separate InternW0-Δ publication describes a different version. |

### Primary · L²WAM · Four loops

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| L²WAM · Four loops | [96% · Four suites](https://arxiv.org/html/2612.50474) | [L²WAM](https://arxiv.org/abs/2612.50474) | primary-table-checked; Checked Table 1. Two blocks, four loops, warm start 0.75 and noise 0.2. One checkpoint and 500 rollouts per suite. |

### Primary · FlowTether · Student size

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlowTether · 0.24B | [94.6% · Four suites](https://arxiv.org/html/2612.50536) | [FlowTether](https://arxiv.org/abs/2612.50536) | primary-table-checked; Checked Table 1. SmolVLA student with 37M trainable parameters. No teacher intervention during evaluation. |
| FlowTether · 0.45B | [97.3% · Four suites](https://arxiv.org/html/2612.50536) | [FlowTether](https://arxiv.org/abs/2612.50536) | primary-table-checked; Checked Table 1. SmolVLA student with 100M trainable parameters. No teacher intervention during evaluation. |

### Primary · PACE · Long only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PACE | [83.3% · Long only](https://arxiv.org/html/2608.15026) | [PACE](https://arxiv.org/abs/2608.15026) | primary-table-checked; Checked Table 1. Long-horizon evaluation. Critic error is reported in separate units. |

### Primary · IRL4IDM · Task subset

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| IRL4IDM | [84% · Four tasks](https://arxiv.org/html/2612.47745) | [IRL4IDM](https://arxiv.org/abs/2612.47745) | primary-table-checked; Checked Table II. The test covers four individual manipulation tasks. Their mean does not represent all four suites. |

### Primary · S²Ctrl · Standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Direct · RLinf | [88.55% · Four suites](https://arxiv.org/html/2612.45130) | [S²Ctrl](https://arxiv.org/abs/2612.45130) | primary-table-checked; Checked Table 1c. Standard LIBERO. The two methods share 2,000 matched initial states. |
| S²Ctrl | [88.3% · Four suites](https://arxiv.org/html/2612.45130) | [S²Ctrl](https://arxiv.org/abs/2612.45130) | primary-table-checked; Checked Table 1c. Standard LIBERO. The two methods share 2,000 matched initial states. |

### Primary · Neso-Flash · Spatial

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Spatial | [67.8% · Spatial only](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. |

### Primary · Neso-Flash · Goal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Goal | [37.8% · Goal only](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. |

### Primary · B70 · 0 ms

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π0.5 · B70 · Fine-tuned | [96.1% · Four suites](https://arxiv.org/html/2612.50598) | [π0.5 on Arc Pro B70](https://arxiv.org/abs/2612.50598) | primary-table-checked; Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 0 ms setting. The published LeRobot row uses a sibling checkpoint. |
| π0.5 · B70 · FoldQuant W4A4 | [97.2% · Four suites](https://arxiv.org/html/2612.50598) | [π0.5 on Arc Pro B70](https://arxiv.org/abs/2612.50598) | primary-table-checked; Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 0 ms setting. The published LeRobot row uses a sibling checkpoint. |
| π0.5 · B70 · W4A4 + W2A8 | [98.1% · Four suites](https://arxiv.org/html/2612.50598) | [π0.5 on Arc Pro B70](https://arxiv.org/abs/2612.50598) | primary-table-checked; Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 0 ms setting. The published LeRobot row uses a sibling checkpoint. |

### Primary · B70 · 100 ms

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π0.5 · B70 · Fine-tuned | [97% · Four suites](https://arxiv.org/html/2612.50598) | [π0.5 on Arc Pro B70](https://arxiv.org/abs/2612.50598) | primary-table-checked; Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 100 ms setting. The published LeRobot row uses a sibling checkpoint. |
| π0.5 · B70 · FoldQuant W4A4 | [98.2% · Four suites](https://arxiv.org/html/2612.50598) | [π0.5 on Arc Pro B70](https://arxiv.org/abs/2612.50598) | primary-table-checked; Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 100 ms setting. The published LeRobot row uses a sibling checkpoint. |
| π0.5 · B70 · W4A4 + W2A8 | [97.3% · Four suites](https://arxiv.org/html/2612.50598) | [π0.5 on Arc Pro B70](https://arxiv.org/abs/2612.50598) | primary-table-checked; Checked Table III. Intel Arc Pro B70 with 500 episodes per suite at the 100 ms setting. The published LeRobot row uses a sibling checkpoint. |

### Primary · DreamOne · Familiar tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DreamOne · Cosmos3-Nano | [94.7% · Four suites](https://arxiv.org/html/2612.51192) | [DreamOne](https://arxiv.org/abs/2612.51192) | primary-table-checked; Checked Table 1. Cosmos3-Nano with 40 familiar tasks and 50 evaluation trials per task. Iterations update weights using selected generated videos. |
| DreamOne · Iteration 1 | [95.6% · Four suites](https://arxiv.org/html/2612.51192) | [DreamOne](https://arxiv.org/abs/2612.51192) | primary-table-checked; Checked Table 1. Cosmos3-Nano with 40 familiar tasks and 50 evaluation trials per task. Iterations update weights using selected generated videos. |
| DreamOne · Iteration 2 | [94.5% · Four suites](https://arxiv.org/html/2612.51192) | [DreamOne](https://arxiv.org/abs/2612.51192) | primary-table-checked; Checked Table 1. Cosmos3-Nano with 40 familiar tasks and 50 evaluation trials per task. Iterations update weights using selected generated videos. |

### Primary · DreamOne · Unseen compositions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DreamOne · Cosmos3-Nano · OOD | [5% · LIBERO-OOD · Three suites](https://arxiv.org/html/2612.51192) | [DreamOne](https://arxiv.org/abs/2612.51192) | primary-table-checked; Checked Table 1. Cosmos3-Nano on 30 tasks with 50 trials each. The three held-out suites omit Long. Expert video supervision is a separate experiment. |
| DreamOne · Iteration 1 · OOD | [25.1% · LIBERO-OOD · Three suites](https://arxiv.org/html/2612.51192) | [DreamOne](https://arxiv.org/abs/2612.51192) | primary-table-checked; Checked Table 1. Cosmos3-Nano on 30 tasks with 50 trials each. The three held-out suites omit Long. Expert video supervision is a separate experiment. |
| DreamOne · Iteration 2 · OOD | [38.3% · LIBERO-OOD · Three suites](https://arxiv.org/html/2612.51192) | [DreamOne](https://arxiv.org/abs/2612.51192) | primary-table-checked; Checked Table 1. Cosmos3-Nano on 30 tasks with 50 trials each. The three held-out suites omit Long. Expert video supervision is a separate experiment. |

### Primary · DLAM · Latent actions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π₀ + DLAM | [99% · Four suites](https://arxiv.org/html/2607.27138) | [DLAM](https://arxiv.org/abs/2607.27138) | primary-table-checked; Checked Table 2. Four equally weighted suites with ten tasks each. The paper rounds the reported average after aggregation. |

### Primary · CAL-LBLP · Best of 16

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π₀.₅ + CAL-LBLP | [90.1% · Four suites](https://arxiv.org/html/2611.39337) | [CAL-LBLP](https://arxiv.org/abs/2611.39337) | primary-table-checked; Checked Appendix J, Table 16. Fence selection over sixteen action chunks. Ten tasks and 500 episodes per suite. |

## LIBERO-Pro

### Primary · SpecRUA paired Agent split

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecRUA | [87.9% · 240 paired LIBERO-Pro cases](https://arxiv.org/html/2612.14929) | [SpecRUA](https://arxiv.org/abs/2612.14929) | primary-table-checked; Checked Section 3 and Table 1. Matched case and seed comparison with ORA. Estimated latency is 644.2 seconds; raw wall-clock time is reported separately. |

### Primary · CaAP Final state

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CaAP · Final state | [49.6% · Object, Goal and Spatial · six splits](https://arxiv.org/html/2611.40563) | [CaAP](https://arxiv.org/abs/2611.40563) | primary-table-checked; Checked Table 1. Zero-shot evaluation at the end of a trial. DeepSeek-V4.1-Flash-1017. P and T follow the paper columns. |

### Primary · CaAP Ever achieved

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CaAP · Ever achieved | [53.9% · Object, Goal and Spatial · six splits](https://arxiv.org/html/2611.40563) | [CaAP](https://arxiv.org/abs/2611.40563) | primary-table-checked; Checked Table 1. Zero-shot evaluation counting success at any point. DeepSeek-V4.1-Flash-1017. P and T follow the paper columns. |

### Primary · CaAP Adapted

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CaAP · Adapted | [73.1% · Object, Goal and Spatial · six splits](https://arxiv.org/html/2611.40563) | [CaAP](https://arxiv.org/abs/2611.40563) | primary-table-checked; Checked Table 2. Fifteen online adaptation trials and validation, totaling 34 rollouts per task before evaluation. DeepSeek-V4.1-Flash-1017. P and T follow the paper columns. |

### Primary · Harness VLA · instruction and position perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Harness VLA · Codex | [72.1% · 8 cells × 100 trials](https://arxiv.org/html/2607.08448) | [Harness VLA](https://arxiv.org/abs/2607.08448) | primary-table-checked; Checked Table 3. Four suites with instruction redirection and position swaps, including LIBERO-10. Comparisons missing the two long-horizon cells have different coverage. |
| Harness VLA · CC | [82.4% · 8 cells × 100 trials](https://arxiv.org/html/2607.08448) | [Harness VLA](https://arxiv.org/abs/2607.08448) | primary-table-checked; Checked Table 3. Four suites with instruction redirection and position swaps, including LIBERO-10. Comparisons missing the two long-horizon cells have different coverage. |

### Primary · Minimal interface · three seeds

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Lento 1.0 | [76.67% · Unseen · zero-shot transfer](https://arxiv.org/html/2612.18627) | [Lento 1.0](https://arxiv.org/abs/2612.18627) | primary-table-checked; Checked Table 1 and Table 9. Agent trained on executable cells. The training mixture includes LIBERO-130 and RoboTwin. The table reports aggregate success without a four-suite breakdown or an official rank. |

### Primary · Edge and cloud routing · search before testing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| APXInf-RACE | [86.8% · 80 tasks × 3 repeats](https://arxiv.org/html/2612.20788) | [APXInf-RACE](https://arxiv.org/abs/2612.20788) | primary-table-checked; Checked Tables I and II. Search uses seed 0. Evaluation uses seed 1 with three repeats. Table II reports 3.73 cloud calls and 416 seconds per episode. |

### Primary · Native control · Fast

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SPAR-9B · Fast | [80.25% · Out-of-distribution test](https://arxiv.org/html/2612.22941) | [SPAR](https://arxiv.org/abs/2612.22941) | primary-table-checked; Checked Table 3. Final 9B policy with zero reasoning tokens. Separate from the RoboDojo transfer checkpoints in Table 7. |

### Primary · Native control · Think

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SPAR-9B · Think | [78.11% · Out-of-distribution test](https://arxiv.org/html/2612.22941) | [SPAR](https://arxiv.org/abs/2612.22941) | primary-table-checked; Checked Table 3. Final 9B policy with explicit reasoning. Separate from the RoboDojo transfer checkpoints in Table 7. |

### Primary · Agent · eight perturbation columns

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AtomHarness | [92% · 800 episodes](https://arxiv.org/html/2612.22959) | [AtomHarness](https://arxiv.org/abs/2612.22959) | primary-table-checked; Checked Table 1. Ten episodes per task. The harness allows eight planner calls and 9,000 environment steps. Provider errors trigger reruns. |

### Primary · Agent · single attempt

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRUA · Kimi-K3.1 single attempt | [65% · 80 perturbed tasks](https://arxiv.org/html/2612.13580) | [FlashRUA](https://arxiv.org/abs/2612.13580) | primary-table-checked; Checked Table 3. Zero-shot harness with SAM3, no scene reset and a 220 to 520 step budget. The three-attempt row allows resets and a different budget. |

### Primary · Streaming agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| StreamRUA | [63.8% · 80 perturbed tasks](https://arxiv.org/html/2612.26902) | [StreamRUA](https://arxiv.org/abs/2612.26902) | primary-table-checked; Checked Table 4. 51 successes in 80 tasks. The streamed policy checks current tracks before committing each command. |

### Primary · Physics critic · 3 suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CaPtain-4B · 3 suites | [78.5% · Spatial, Object, Goal](https://arxiv.org/html/2610.40799) | [CaPtain](https://arxiv.org/abs/2610.40799) | primary-table-checked; Checked Table 1. Supervised and reinforcement learning checkpoint. 600 episodes. No frontier API, learned low-level policy or in-domain demonstrations at test time. |

### Primary · Physics critic · 4 suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CaPtain-4B · 4 suites | [68.6% · Spatial, Object, Goal and Long](https://arxiv.org/html/2610.40799) | [CaPtain](https://arxiv.org/abs/2610.40799) | primary-table-checked; Checked Table 1. Supervised and reinforcement learning checkpoint. 800 episodes. No frontier API, learned low-level policy or in-domain demonstrations at test time. |

### Primary · Standard LIBERO training · 32k context

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Native-RUA-9B | [74.2% · Held-out PRO](https://arxiv.org/html/2612.28879) | [Native-RUA](https://arxiv.org/abs/2612.28879) | primary-table-checked; Checked Table 4. 7,900 episodes after standard LIBERO training. Equal weight across four axes with 40, 40, 39 and 39 nonempty variants. |

### Primary · Atomic training and limited reasoning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PEAR-Go | [63.3% · PRO](https://arxiv.org/html/2612.29072) | [PEAR-Go](https://arxiv.org/abs/2612.29072) | primary-table-checked; Checked Table 2. 8,000 episodes. Generated tokens per episode and context per turn measure different costs. |

### Primary · Eight settings · standalone

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboEvo² · standalone | [94.8% · Task and Swap](https://arxiv.org/html/2611.34675) | [RoboEvo²](https://arxiv.org/abs/2611.34675) | primary-table-checked; Checked Table 2. Policy trained with proximal policy optimization. Avg. 8 includes all four suites under both shifts. Avg. 4 covers only Goal and LIBERO-10. |

### Primary · Eight settings · hybrid

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboEvo² · hybrid | [96.8% · Task and Swap](https://arxiv.org/html/2611.34675) | [RoboEvo²](https://arxiv.org/abs/2611.34675) | primary-table-checked; Checked Table 2. Policy trained with proximal policy optimization. Avg. 8 includes all four suites under both shifts. Avg. 4 covers only Goal and LIBERO-10. |

### Primary · Scoped code patches · Object, Goal and Spatial under Swap and Task

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SCALPEL · HarnessPAI | [97.9% · Object, Goal and Spatial under Swap and Task](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of HarnessPAI. Average time per iteration is reported separately. |
| SCALPEL · ASPIRE | [98.7% · Object, Goal and Spatial under Swap and Task](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of ASPIRE. Average time per iteration is reported separately. |
| SCALPEL · COAP | [98.9% · Object, Goal and Spatial under Swap and Task](https://arxiv.org/html/2612.23648) | [SCALPEL](https://arxiv.org/abs/2612.23648) | primary-table-checked; Checked Table 1. Complete-task success after scoped refinement of COAP. Average time per iteration is reported separately. |

### Primary · Zero-shot transfer · three suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoMA-27B | [56.1% · Object, Goal and Spatial](https://arxiv.org/pdf/2611.41797) | [RoMA](https://arxiv.org/abs/2611.41797) | primary-table-checked; Checked Table 3. 3,000 rollouts across position and task perturbations, with 500 trials per suite and perturbation. No LIBERO or MuJoCo training. |

### Primary · No evaluation task experience

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AuroRUA-27B | [80.9% · Four suites · eight settings](https://arxiv.org/html/2612.31345) | [AuroRUA](https://arxiv.org/abs/2612.31345) | primary-table-checked; Checked Table I. Task average 78.8%, position average 83.0%. No experience from the evaluation tasks. |

### Primary · Object perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Free-RUA · Qwen3.8-27B | [67 Successes (out of 80) · Object only](https://arxiv.org/html/2612.32974) | [Free-RUA](https://arxiv.org/abs/2612.32974) | primary-table-checked; Checked Table II. Four perturbations, ten tasks and two starts per task. Raw count over 80 attempts. |
| Free-RUA · InternVL3.5-14B | [64 Successes (out of 80) · Object only](https://arxiv.org/html/2612.32974) | [Free-RUA](https://arxiv.org/abs/2612.32974) | primary-table-checked; Checked Table II. Four perturbations, ten tasks and two starts per task. Raw count over 80 attempts. |

### Primary · Generation budget · 64k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [62.8% · Four perturbations of the 40 tasks](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. Four perturbations of the 40 tasks. Generation budget of 64k tokens. Success rate only. |

### Primary · Generation budget · 128k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [63.6% · Four perturbations of the 40 tasks](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. Four perturbations of the 40 tasks. Generation budget of 128k tokens. Success rate only. |

### Primary · Scripted demonstrations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Datum-4B · SFT | [63.4% · 112 trials for each of four conditions](https://arxiv.org/html/2612.35146) | [Datum-4B](https://arxiv.org/abs/2612.35146) | primary-table-checked; Checked Figure 4 and Table 11. 112 trials for each of four conditions. The training scripts cover all 40 base tasks. |
| Datum-4B · SFT-RL | [68.3% · 112 trials for each of four conditions](https://arxiv.org/html/2612.35146) | [Datum-4B](https://arxiv.org/abs/2612.35146) | primary-table-checked; Checked Figure 4 and Table 11. 112 trials for each of four conditions. The training scripts cover all 40 base tasks. |

### Primary · Position shift

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WorldRUA · DeepSeek | [71.4% · Long only](https://arxiv.org/html/2612.38306) | [WorldRUA](https://arxiv.org/abs/2612.38306) | primary-table-checked; Checked Table 1. Position perturbation on LIBERO-10 with rehearsal and active observations. |
| WorldRUA · Opus 5.5 | [82% · Long only](https://arxiv.org/html/2612.38306) | [WorldRUA](https://arxiv.org/abs/2612.38306) | primary-table-checked; Checked Table 1. Position perturbation on LIBERO-10 with rehearsal and active observations. |

### Primary · Task and Swap

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboHarness-RL · 9B | [73.3% · Four suites](https://arxiv.org/html/2611.32016) | [RoboHarness-RL](https://arxiv.org/abs/2611.32016) | primary-table-checked; Checked Table 2. 800 episodes across Task and Swap. Separate benchmark training. |
| Robo-MOPD | [72.9% · Four suites](https://arxiv.org/html/2611.30997) | [Robo-MOPD](https://arxiv.org/abs/2611.30997) | primary-table-checked; Checked Table S4. Round 8 consolidation across two domains. 800 manipulation episodes, separate from the kitchen evaluation. |

### Primary · Verifier and auditor

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RegHarness | [87.8% · Three suites](https://arxiv.org/html/2611.33739) | [RegHarness](https://arxiv.org/abs/2611.33739) | primary-table-checked; Checked Table 1. 158 of 180 paired trials over Object, Goal and Spatial. Position and Task shifts only. Includes camera extrinsics and depth. |

### Primary · OpenETA

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ETA0 | [82% · All evaluated tasks](https://arxiv.org/html/2612.40976) | [ETA0](https://arxiv.org/abs/2612.40976) | primary-table-checked; Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. |
| ETA0 | [51.6% · Long only](https://arxiv.org/html/2612.40976) | [ETA0](https://arxiv.org/abs/2612.40976) | primary-table-checked; Checked Table 3. The ten long tasks are included in the overall rate. The Pro evaluation spans five shifts. |

### Primary · Seven simulators

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RUA-R1 · Stage 2 | [83.8% · Four axes](https://arxiv.org/html/2612.41437v2) | [RUA-R1](https://arxiv.org/abs/2612.41437) | primary-table-checked; Version 2, Table 13. 780 episodes on 156 valid tasks. Four empty initial-state arrays excluded. Appearance, spatial swap, language and task shifts. Up to four actions per call and 100 turns. |

### Primary · Matched backbones study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| W-WAM | [43.55% · Five categories](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 5. Matched demonstrations, training schedule and action expert design. Future supervision at training only. Object, Swap, Language, Task and Environment. |
| Q-VLA | [34.47% · Five categories](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 5. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. Object, Swap, Language, Task and Environment. |

### Primary · Current-state initialization

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CPAR | [50.3% · Four categories](https://arxiv.org/html/2612.35237) | [CPAR](https://arxiv.org/abs/2612.35237) | primary-table-checked; Checked Table 2. Object, position, semantic and task perturbations. Position alone is 0.6%. |

### Primary · Lean action families

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LEAP · Open loop | [61.5% · Four suites](https://arxiv.org/html/2611.36564) | [LEAP](https://arxiv.org/abs/2611.36564) | primary-table-checked; Checked Table 2. Claude Opus 5.5, 50 instances per suite. Open loop execution. |
| LEAP · One replan | [95% · Four suites](https://arxiv.org/html/2611.36564) | [LEAP](https://arxiv.org/abs/2611.36564) | primary-table-checked; Checked Table 2. Claude Opus 5.5, 50 instances per suite. One replan execution. |

### Primary · Position and task

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MARGIN · 6 categories | [99.1% · Three suites](https://arxiv.org/html/2611.32093) | [MARGIN](https://arxiv.org/abs/2611.32093) | primary-table-checked; Checked Table 1. Position and task changes. Excludes Long.Risk-based program selection with a fixed budget. |
| MARGIN · 8 categories | [98.2% · Four suites](https://arxiv.org/html/2611.32093) | [MARGIN](https://arxiv.org/abs/2611.32093) | primary-table-checked; Checked Table 1. Position and task changes. Includes Long.Risk-based program selection with a fixed budget. |
| ReWeave · 6 categories | [99.5% · Three suites](https://arxiv.org/html/2611.31053) | [ReWeave](https://arxiv.org/abs/2611.31053) | primary-table-checked; Checked Table 1. Position and task changes. Excludes Long. Frozen policy with calibrated depth and revised task programs. |
| ReWeave · 8 categories | [98.75% · Four suites](https://arxiv.org/html/2611.31053) | [ReWeave](https://arxiv.org/abs/2611.31053) | primary-table-checked; Checked Table 1. Position and task changes. Includes Long. Frozen policy with calibrated depth and revised task programs. |
| Skeptic · Qwen3.8-27B | [78.3% · Eight categories](https://arxiv.org/html/2611.33560) | [Skeptic](https://arxiv.org/abs/2611.33560) | primary-table-checked; Checked Table 1. 80 tasks with 50 held-out seeds per task. Mean over eight columns. |

### Primary · Undisturbed evaluation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Predictive Code Worlds | [89.4% · 80 tasks](https://arxiv.org/html/2611.36808) | [Predictive Code Worlds](https://arxiv.org/abs/2611.36808) | primary-table-checked; Checked Table 1. Qwen3.8-Flash with self-improvement. Held-out seeds without additional disturbance. |

### Primary · SPAR scheduling

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AsyncRUA · Synchronous | [77.85% · Four suites](https://arxiv.org/html/2612.35234) | [AsyncRUA](https://arxiv.org/abs/2612.35234) | primary-table-checked; Checked Tables 1 and 6. Synchronous SPAR schedule. 6,228 successes in 8,000 trials. Mean episode time of 14.86 seconds includes failures. Table 6 separates joint successes. |
| AsyncRUA · Asynchronous | [79.4% · Four suites](https://arxiv.org/html/2612.35234) | [AsyncRUA](https://arxiv.org/abs/2612.35234) | primary-table-checked; Checked Tables 1 and 6. Asynchronous SPAR schedule. 6,352 successes in 8,000 trials. Mean episode time of 11.59 seconds includes failures. Table 6 separates joint successes. |

### Primary · RoboACE fixed panels

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboACE · Before evolution | [59% · Four available perturbation dimensions](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |
| RoboACE · After evolution | [74% · Four available perturbation dimensions](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |

### Primary · Transfer from RoboDojo

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RSIJudge · Empty library | [45 Successes (out of 60) · Six tasks](https://arxiv.org/html/2611.08318) | [RSIJudge](https://arxiv.org/abs/2611.08318) | primary-table-checked; Checked Table 2. Ten seeds per task scored with the native target criteria. The two learned libraries come from ten RoboDojo tasks. The empty library serves as the control. |
| RSIJudge · Hidden criteria | [48 Successes (out of 60) · Six tasks](https://arxiv.org/html/2611.08318) | [RSIJudge](https://arxiv.org/abs/2611.08318) | primary-table-checked; Checked Table 2. Ten seeds per task scored with the native target criteria. The two learned libraries come from ten RoboDojo tasks. The empty library serves as the control. |
| RSIJudge · Exposed criteria | [46 Successes (out of 60) · Six tasks](https://arxiv.org/html/2611.08318) | [RSIJudge](https://arxiv.org/abs/2611.08318) | primary-table-checked; Checked Table 2. Ten seeds per task scored with the native target criteria. The two learned libraries come from ten RoboDojo tasks. The empty library serves as the control. |

### Primary · Action selection

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PIVOT · Base policy | [49% · Eight position-swap tasks](https://arxiv.org/html/2612.36440) | [PIVOT](https://arxiv.org/abs/2612.36440) | primary-table-checked; Checked Table 4. 400 episodes across eight tasks. Mean of task success rates. This is a position-only subset. |
| PIVOT | [64.8% · Eight position-swap tasks](https://arxiv.org/html/2612.36440) | [PIVOT](https://arxiv.org/abs/2612.36440) | primary-table-checked; Checked Table 4. 400 episodes across eight tasks. Mean of task success rates. This is a position-only subset. |

### Primary · Planner post-training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AgenticRoboRL · Base | [18.1% · Task and swap across four suites](https://arxiv.org/html/2610.28589) | [AgenticRoboRL](https://arxiv.org/abs/2610.28589) | primary-table-checked; Checked Table 1. RPent with a 9B planner, frozen low-level controller and no external memory. Eight conditions including Long. Ten tasks and ten initial states per condition total 800 episodes. |
| AgenticRoboRL · Supervised | [65.1% · Task and swap across four suites](https://arxiv.org/html/2610.28589) | [AgenticRoboRL](https://arxiv.org/abs/2610.28589) | primary-table-checked; Checked Table 1. RPent with a 9B planner, frozen low-level controller and no external memory. Eight conditions including Long. Ten tasks and ten initial states per condition total 800 episodes. |
| AgenticRoboRL · Reinforcement learning | [71% · Task and swap across four suites](https://arxiv.org/html/2610.28589) | [AgenticRoboRL](https://arxiv.org/abs/2610.28589) | primary-table-checked; Checked Table 1. RPent with a 9B planner, frozen low-level controller and no external memory. Eight conditions including Long. Ten tasks and ten initial states per condition total 800 episodes. |

### Primary · OmniBrain-0 task and swap

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OmniBrain-0 · 4B | [62.4% · Four suites including Long](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 1 and Section 9. 100 episodes per condition across eight conditions, 800 total. Task and swap shifts only. |
| OmniBrain-0 · 9B | [65.5% · Four suites including Long](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 1 and Section 9. 100 episodes per condition across eight conditions, 800 total. Task and swap shifts only. |
| OmniBrain-0 · RSI | [69.3% · Four suites including Long](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 1 and Section 9. 100 episodes per condition across eight conditions, 800 total. Task and swap shifts only. |

### Primary · REA routing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| REA · Memory | [95.9% · Three suites without Long](https://arxiv.org/html/2610.42053) | [REA](https://arxiv.org/abs/2610.42053) | primary-table-checked; Checked Tables 1 and 3. 3,000 episodes across 60 tasks with 50 seeds each. Only 37 tasks share the same program files with all comparison methods. The paper excludes object, language and environment changes. |
| REA · Agent at dispatch | [95.9% · Three suites without Long](https://arxiv.org/html/2610.42053) | [REA](https://arxiv.org/abs/2610.42053) | primary-table-checked; Checked Tables 1 and 3. 3,000 episodes across 60 tasks with 50 seeds each. Only 37 tasks share the same program files with all comparison methods. The paper excludes object, language and environment changes. |

### Primary · RoboArchitect unseen scenes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboArchitect · MolmoAct-2 · Unseen scenes | [32% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the MolmoAct-2 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · OpenVLA-7B · Unseen scenes | [26% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the OpenVLA-7B controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · π0.5 · Unseen scenes | [24% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · RLinf-π0.5 · Unseen scenes | [40% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the RLinf-π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · SmolVLA · Unseen scenes | [38% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the SmolVLA controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |

### Primary · RoboArchitect unseen tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboArchitect · MolmoAct-2 · Unseen tasks | [15% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the MolmoAct-2 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · OpenVLA-7B · Unseen tasks | [22.5% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the OpenVLA-7B controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · π0.5 · Unseen tasks | [2.5% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · RLinf-π0.5 · Unseen tasks | [10% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the RLinf-π0.5 controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |
| RoboArchitect · SmolVLA · Unseen tasks | [27.5% · Long with position swaps](https://arxiv.org/html/2610.42141) | [RoboArchitect](https://arxiv.org/abs/2610.42141) | primary-table-checked; Checked Table 1. Iterative tool and memory edits with the SmolVLA controller frozen. The evaluation uses swapped object locations on LIBERO-Pro-10. The controller training corpora differ. |

### Primary · TinyAstral strict success

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TinyAstral · 2B | [69% · Three suites](https://arxiv.org/html/2610.41216) | [TinyAstral](https://arxiv.org/abs/2610.41216) | primary-table-checked; Checked Table 2. 300 episodes covering original conditions and four perturbation types with two seeds per case. The benchmark family supplies training data. |
| TinyAstral · 4B | [78.3% · Three suites](https://arxiv.org/html/2610.41216) | [TinyAstral](https://arxiv.org/abs/2610.41216) | primary-table-checked; Checked Table 2. 300 episodes covering original conditions and four perturbation types with two seeds per case. The benchmark family supplies training data. |

### Primary · Frozen v304

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Verifiable Experience · v304 | [87.6% · PRO 1.0](https://arxiv.org/html/2612.41881) | [Verifiable Experience](https://arxiv.org/abs/2612.41881) | primary-table-checked; Checked Table 6, panel A. Frozen full evaluation with 1,751 of 2,000 successes. Excludes development runs and the 56-episode blind subset. |

### Primary · DM1-Flash report

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DM1-Flash | [75.14% · Perturbation test](https://dexmal.github.io/opendm/paper/DM1-Flash-Towards-Dexterous-Intelligence.pdf) | [DM1-Flash](https://arxiv.org/abs/2612.44337) | primary-table-checked; Checked Table 5. Reported LIBERO-PRO aggregate only. The separate humanoid fine-tuning result does not apply. |

### Primary · Matched policy initialization

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Fast-RUA · Step 200 | [84.38% · Perturbation test](https://arxiv.org/html/2612.44628) | [GoodRUA](https://arxiv.org/abs/2612.44628) | primary-table-checked; Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. |
| GoodRUA · Step 200 | [88.12% · Perturbation test](https://arxiv.org/html/2612.44628) | [GoodRUA](https://arxiv.org/abs/2612.44628) | primary-table-checked; Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. |

### Primary · Verifiable simulator rewards

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| η₀-RL | [82.2% · Perturbation test](https://arxiv.org/html/2612.45317) | [η₀-RL](https://arxiv.org/abs/2612.45317) | primary-table-checked; Checked Table 1. 200 unseen test tasks. The comparison uses each agent’s native harness. See Appendix E for the token budget. |

### Primary · WoRV-0 · Four perturbation axes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WoRV-0 | [71.5% · Perturbation test](https://arxiv.org/html/2612.47164) | [WoRV-0](https://arxiv.org/abs/2612.47164) | primary-table-checked; Checked Table 10. Mean over object, position, language and task changes. |

### Primary · WoRV-0 · Three suites

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WoRV-0 · CaP-X protocol | [74.4% · Spatial, Object and Goal](https://arxiv.org/html/2612.47164) | [WoRV-0](https://arxiv.org/abs/2612.47164) | primary-table-checked; Checked Table 11. Position and task changes only. The CaP-X protocol uses 1,000 trials per suite. |

### Primary · PhaseRUA · 120 trials

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PhaseRUA | [94.17% · Perturbation test](https://arxiv.org/html/2612.48877) | [PhaseRUA](https://arxiv.org/abs/2612.48877) | primary-table-checked; Checked Table I. 113 successes over 120 episodes. Mean time across all trials was 461 seconds. |
| Robo-Harness K1 | [93.33% · Perturbation test](https://arxiv.org/html/2612.48877) | [PhaseRUA](https://arxiv.org/abs/2612.48877) | primary-table-checked; Checked Table I. 112 successes over 120 episodes. Mean time across all trials was 655 seconds. |

### Primary · Second Nature · Pro

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Second Nature · D0 | [62.7% · Pro](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 300 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |
| Second Nature · OPD-R-avg | [51.1% · Pro](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 300 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |

### Primary · AirDive · Shared starts

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [80.75% · Shared starts](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. One more success than the comparison system on 800 shared starts. |

### Primary · S²Ctrl · Four perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Direct · RLinf | [62.5% · Perturbation test](https://arxiv.org/html/2612.45130) | [S²Ctrl](https://arxiv.org/abs/2612.45130) | primary-table-checked; Checked Table 1a. 8,000 pairs across position, task, object and language changes. Smaller steering studies have separate budgets. |
| S²Ctrl | [65.81% · Perturbation test](https://arxiv.org/html/2612.45130) | [S²Ctrl](https://arxiv.org/abs/2612.45130) | primary-table-checked; Checked Table 1a. 8,000 pairs across position, task, object and language changes. Smaller steering studies have separate budgets. |

### Primary · Interject · Rotation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Interject · Held out | [58.59% · Matched starts](https://arxiv.org/html/2612.48327) | [Interject](https://arxiv.org/abs/2612.48327) | primary-table-checked; Checked Table 2. 2,048 matched starts per adapter, 24 training tasks per adapter. Unassisted π0.5 succeeds on 61.04% of the same starts. |
| Interject · Familiar | [64.99% · Matched starts](https://arxiv.org/html/2612.48327) | [Interject](https://arxiv.org/abs/2612.48327) | primary-table-checked; Checked Table 2. 2,048 matched starts per adapter, 24 training tasks per adapter. Unassisted π0.5 succeeds on 61.04% of the same starts. |

### Primary · ARMS · Five perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ARMS | [58.7% · Object, swap, language, task and environment](https://arxiv.org/html/2612.50263) | [ARMS](https://arxiv.org/abs/2612.50263) | primary-table-checked; Checked Table 1. Routes between π0 and π0.5. Pooled 2,000 episodes, 400 per perturbation. |

### Primary · Neso-Flash · Spatial

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Spatial | [65.4% · Spatial only](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. |

### Primary · Neso-Flash · Goal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Goal | [32.2% · Goal only](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. |

### Primary · Geometry access · Full geometry

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Composer · Full geometry | [92% · 200 tasks](https://arxiv.org/html/2612.51095) | [Geometry robustness](https://arxiv.org/abs/2612.51095) | primary-table-checked; Checked Matched geometry comparison, LIBERO-PRO row. GPT-6.2 Astra in the Composer harness. One matched episode per task. The agent has access to depth, calibration and projection tools. |

### Primary · Geometry access · RGB and proprioception

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Composer · RGB and proprioception | [87.5% · 200 tasks](https://arxiv.org/html/2612.51095) | [Geometry robustness](https://arxiv.org/abs/2612.51095) | primary-table-checked; Checked Matched geometry comparison, LIBERO-PRO row. GPT-6.2 Astra in the Composer harness. One matched episode per task. The agent keeps proprioception while depth, calibration and projection tools are removed. |

### Primary · WoI-RUA · Expert pruning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WoI-RUA · DeepSeek · 384 experts | [60.3% · 80 tasks](https://arxiv.org/pdf/2612.51082) | [WoI-RUA](https://arxiv.org/abs/2612.51082) | primary-table-checked; Checked Table 1. DeepSeek V4.1 Flash 1214, 1-bit weights. Expert usage measured on RoboTwin. Matched 400-episode test, five episodes per task. |
| WoI-RUA · DeepSeek · 128 experts | [58.5% · 80 tasks](https://arxiv.org/pdf/2612.51082) | [WoI-RUA](https://arxiv.org/abs/2612.51082) | primary-table-checked; Checked Table 1. DeepSeek V4.1 Flash 1214, 1-bit weights. Expert usage measured on RoboTwin. Matched 400-episode test, five episodes per task. |

### Primary · Physical RSI Gym · Held-out success

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HarnessPAI · GPT-6.2 Astra | [99.2% · Eight tasks](https://arxiv.org/html/2612.50975) | [Physical RSI Gym](https://arxiv.org/abs/2612.50975) | primary-table-checked; Checked Table 4. Final success over eight tasks with separate development and test episodes. Method-specific token budgets. |
| HarnessPAI · DeepSeek-V4.1-Flash | [99.2% · Eight tasks](https://arxiv.org/html/2612.50975) | [Physical RSI Gym](https://arxiv.org/abs/2612.50975) | primary-table-checked; Checked Table 4. Final success over eight tasks with separate development and test episodes. Method-specific token budgets. |

## LIBERO-Plus

### Primary · PAD seven perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PAD-WAM | [73.7% · Seven perturbations](https://arxiv.org/html/2612.14844) | [PAD-WAM](https://arxiv.org/abs/2612.14844) | primary-table-checked; Checked Table 1. Seven distribution shifts, using the PAD policy without embodied pretraining. |

### Primary · Zero-shot robot-use agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Phycoder | [72.5% · LIBERO-Plus overall](https://arxiv.org/html/2612.15470) | [Phycoder](https://arxiv.org/abs/2612.15470) | primary-table-checked; Checked Table 1. Zero-shot robustness evaluation of the same robot-use agent trained in nominal LIBERO. |

### Primary · HWM-0 seven-category macro average

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HWM-0 | [94.5% · Seven perturbations](https://arxiv.org/pdf/2612.24933) | [HWM-0](https://arxiv.org/abs/2612.24933) | primary-table-checked; Checked Table 8. Equal-weight mean across seven perturbations. The report also records a source-reported aggregate of 94.2% with different weighting. |

### Primary · Pointmap inputs under seven perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GeoAlign-WAM | [81% · Seven perturbations](https://arxiv.org/html/2612.16256) | [GeoAlign-WAM](https://arxiv.org/abs/2612.16256) | primary-table-checked; Checked Table 2. Overall LIBERO-Plus result with geometry-action alignment during training. The auxiliary future head is removed for execution. |

### Primary · Seven perturbations, nominal checkpoint

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| STARFlow Policy | [72.6% · Seven perturbations](https://arxiv.org/html/2612.16334) | [STARFlow Policy](https://arxiv.org/abs/2612.16334) | primary-table-checked; Checked Table 7. Same checkpoint as nominal LIBERO. The overall figure is computed across instances. |

### Primary · Region-weighted supervision · pooled perturbation trials

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RAS-WAM | [58.67% · Seven perturbations across four suites](https://arxiv.org/html/2612.18449) | [RAS-WAM](https://arxiv.org/abs/2612.18449) | primary-table-checked; Checked Table 1. At weight 0.75 the pooled success is 58.67%. The equally weighted category mean is 60.16%. Fast-WAM under the same recipe reports 50.25% pooled. No future video generation at deployment. |

### Primary · Color and ground-truth depth · transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SeGo-WAM | [79.7% · 10,030 perturbation trials](https://arxiv.org/html/2611.35609) | [SeGo-WAM](https://arxiv.org/abs/2611.35609) | primary-table-checked; Checked Table 2 and Table S1. Simulation supplies ground-truth depth alongside color. Trial-weighted success across seven perturbation types with the unchanged LIBERO checkpoint. |

### Primary · Unadapted transfer · seven factors

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GLA | [92.9% · 10,002 episodes as stated in the paper](https://arxiv.org/html/2612.18079) | [GLA](https://arxiv.org/abs/2612.18079) | primary-table-checked; Checked Table 4 and evaluation setup. Reuses the standard LIBERO checkpoint. The episode count differs from the 10,030 trials reported by other studies. |

### Primary · Native control · Fast

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SPAR-9B · Fast | [89.64% · Perturbation test](https://arxiv.org/html/2612.22941) | [SPAR](https://arxiv.org/abs/2612.22941) | primary-table-checked; Checked Table 3. Final 9B policy with zero reasoning tokens. Separate from the RoboDojo transfer checkpoints in Table 7. |

### Primary · Native control · Think

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SPAR-9B · Think | [89.71% · Perturbation test](https://arxiv.org/html/2612.22941) | [SPAR](https://arxiv.org/abs/2612.22941) | primary-table-checked; Checked Table 3. Final 9B policy with explicit reasoning. Separate from the RoboDojo transfer checkpoints in Table 7. |

### Primary · Specialized skills · with adaptation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Skill4Harness · with adaptation | [92.5% · Seven perturbation categories](https://arxiv.org/html/2612.22178) | [Emerge-Harness](https://arxiv.org/abs/2612.22178) | primary-table-checked; Checked Table 1. The Overall column covers perturbations. Only the unadapted row includes an original-suite measurement. |

### Primary · Specialized skills · without adaptation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Skill4Harness · without adaptation | [89.3% · Seven perturbation categories](https://arxiv.org/html/2612.22178) | [Emerge-Harness](https://arxiv.org/abs/2612.22178) | primary-table-checked; Checked Table 1. The Overall column covers perturbations. Only the unadapted row includes an original-suite measurement. |

### Primary · Tool-free 4B agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TurboRUA · RL | [68.9% · 280-episode subset](https://arxiv.org/html/2612.21840) | [TurboRUA](https://arxiv.org/abs/2612.21840) | primary-table-checked; Checked Table 2. Final reinforcement learning checkpoint. Privileged feedback is used during training. Evaluation uses direct action generation. |

### Primary · Auxiliary geometry during training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AuxGeoWAM | [74.72% · Seven perturbation categories](https://arxiv.org/html/2612.21728) | [AuxGeoWAM](https://arxiv.org/abs/2612.21728) | primary-table-checked; Checked Table 3. Unweighted mean across categories. The LIBERO checkpoint is evaluated without adaptation. |

### Primary · Zero-shot robustness · memory distillation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GoWAM | [78.7% · Seven perturbations](https://arxiv.org/html/2612.28160) | [GoWAM](https://arxiv.org/abs/2612.28160) | primary-table-checked; Checked Table 1. The student has no explicit history input at deployment. Zero-shot evaluation on perturbations. |

### Primary · DAWN · perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DAWN | [78.7% · Seven perturbations](https://arxiv.org/html/2612.23828) | [DAWN](https://arxiv.org/abs/2612.23828) | primary-table-checked; Checked Table II. Distilled policy without the world model at inference. Standard evaluation uses 50 episodes per task. |

### Primary · WAIM · perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WAIM | [86.86% · Seven perturbations](https://arxiv.org/html/2612.26898) | [WAIM](https://arxiv.org/abs/2612.26898) | primary-table-checked; Checked Table 1. Shared visual planner with robot-specific action decoding. Plus scores use separate perturbations. |

### Primary · CoLa-WAM-B · perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoLa-WAM-B | [87.4% · Seven perturbations](https://arxiv.org/html/2612.26488) | [CoLa-WAM](https://arxiv.org/abs/2612.26488) | primary-table-checked; Checked Table 2. The 0.5B variant uses compressed task-conditioned features. Keep the small variant separate. |

### Primary · Action-conditioned feature changes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| EffectVLA | [88.2% · Seven perturbations](https://arxiv.org/html/2612.25986) | [EffectVLA](https://arxiv.org/abs/2612.25986) | primary-table-checked; Checked Table 2. Perturbation evaluation after supervised fine-tuning. |

### Primary · Standard LIBERO training · 32k context

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Native-RUA-9B | [83.3% · Held-out Plus](https://arxiv.org/html/2612.28879) | [Native-RUA](https://arxiv.org/abs/2612.28879) | primary-table-checked; Checked Table 4. 10,030 episodes after standard LIBERO training. Episode-weighted result over seven axes. |

### Primary · Atomic training and limited reasoning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PEAR-Go | [64.8% · Plus](https://arxiv.org/html/2612.29072) | [PEAR-Go](https://arxiv.org/abs/2612.29072) | primary-table-checked; Checked Table 2. 10,030 episodes. Generated tokens per episode and context per turn measure different costs. |

### Primary · Self-verification

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Spec-WAM · OpenWAM-α | [70.8% · Seven shifts](https://arxiv.org/html/2612.29141) | [Spec-WAM](https://arxiv.org/abs/2612.29141) | primary-table-checked; Checked Table 3. Seven distribution shifts with the OpenWAM-α model. The reported mean latency is 220.40 ms. |

### Primary · Separate draft student

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SpecWAM · FastWAM | [51.42% · Seven shifts](https://arxiv.org/html/2612.05210) | [SpecWAM](https://arxiv.org/abs/2612.05210) | primary-table-checked; Checked Table 4. Zero-shot distribution shift test with the FastWAM teacher. |

### Primary · Training-time future change targets

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FWC-WAM | [79.1% · Seven shifts](https://arxiv.org/html/2612.05117) | [FWC-WAM](https://arxiv.org/abs/2612.05117) | primary-table-checked; Checked Table 1. Zero-shot perturbations after standard training. The paper reports the aggregate over seven shifts. |

### Primary · From scratch · Std

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · Std | [52.3% · Seven shifts](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Standard training on 2,000 demonstrations. |

### Primary · From scratch · 2D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · 2D | [67.4% · Seven shifts](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Standard demonstrations with pixel augmentation. |

### Primary · From scratch · Synth

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SwiftWAM · Synth | [81.1% · Seven shifts](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. |
| SwiftWAM-Async · Synth | [80.4% · Seven shifts](https://arxiv.org/html/2612.29342) | [SwiftWAM](https://arxiv.org/abs/2612.29342) | primary-table-checked; Checked Table 2(a). Training adds about 31,000 rendered demonstrations and text paraphrases. Training perturbations overlap with LIBERO-Plus. |

### Primary · RGB-only deployment with event prediction

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DreamPulse | [79.6% · Seven shifts](https://arxiv.org/pdf/2612.01440) | [DreamPulse](https://arxiv.org/abs/2612.01440) | primary-table-checked; Checked Table 3, page 6. The deployed model consumes RGB observations. The lighting condition reaches 84.6%. Table 3 includes baseline scores from both diagnostic and released protocols. |

### Primary · Zero-shot · third person

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Φ-WAM | [55% · Long only](https://arxiv.org/html/2612.06836v2) | [Φ-WAM](https://arxiv.org/abs/2612.06836) | primary-table-checked; Checked Table 2. Seven shifts on Long only with matched third-person observations. |

### Primary · No embodied pretraining

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Faster-WAM | [78.3% · Seven shifts](https://arxiv.org/html/2608.02365v3) | [Faster-WAM](https://arxiv.org/abs/2608.02365) | primary-table-checked; Checked Table 3. Version 3, average over three evaluation runs. |
| GC-WAM | [79.7% · Seven shifts](https://arxiv.org/html/2612.29886) | [GeoFirst](https://arxiv.org/abs/2612.29886) | primary-table-checked; Checked Table 1. No embodied pretraining. Separate shifted evaluation. |

### Primary · One step

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Drift-WAM | [73.2% · Seven shifts](https://arxiv.org/html/2612.29867) | [Drift-WAM](https://arxiv.org/abs/2612.29867) | primary-table-checked; Checked Table 2. Shifted evaluation with no embodied pretraining. |

### Primary · Embodied pretraining

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GC-WAM | [82.3% · Seven shifts](https://arxiv.org/html/2612.29886) | [GeoFirst](https://arxiv.org/abs/2612.29886) | primary-table-checked; Checked Table 1. Embodied pretraining. Separate shifted evaluation. |

### Primary · Scripted demonstrations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Datum-4B · SFT | [63.6% · 784 trials over seven perturbations](https://arxiv.org/html/2612.35146) | [Datum-4B](https://arxiv.org/abs/2612.35146) | primary-table-checked; Checked Figure 4 and Table 11. 784 trials over seven perturbations. The training scripts cover all 40 base tasks. |
| Datum-4B · SFT-RL | [73.2% · 784 trials over seven perturbations](https://arxiv.org/html/2612.35146) | [Datum-4B](https://arxiv.org/abs/2612.35146) | primary-table-checked; Checked Figure 4 and Table 11. 784 trials over seven perturbations. The training scripts cover all 40 base tasks. |

### Primary · Scene perturbation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DR-JEPA | [43.4% · Seven shifts](https://arxiv.org/html/2612.35193) | [DR-JEPA](https://arxiv.org/abs/2612.35193) | primary-table-checked; Checked Table 1. Single-camera policy with perturbed scenes. |

### Primary · Supervision only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PLATO | [88.82% · Seven shifts](https://arxiv.org/html/2612.34276) | [PLATO](https://arxiv.org/abs/2612.34276) | primary-table-checked; Checked Table 2. Supervision only. Same seven perturbation categories. |

### Primary · Continuous context

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PLATO | [89.88% · Seven shifts](https://arxiv.org/html/2612.34276) | [PLATO](https://arxiv.org/abs/2612.34276) | primary-table-checked; Checked Table 2. Continuous context. Same seven perturbation categories. |

### Primary · Wrapper-explicit memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SReWAM | [86% · Seven shifts](https://arxiv.org/html/2611.36798) | [SReWAM](https://arxiv.org/abs/2611.36798) | primary-table-checked; Checked Table 1. One denoising steps with the same memory variant. |
| SReWAM | [86.3% · Seven shifts](https://arxiv.org/html/2611.36798) | [SReWAM](https://arxiv.org/abs/2611.36798) | primary-table-checked; Checked Table 1. Four denoising steps with the same memory variant. |

### Primary · 20,000 adaptation steps

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CORA · π0 | [26.32% · Seven shifts](https://arxiv.org/html/2612.34384) | [AfterImage](https://arxiv.org/abs/2612.34384) | primary-table-checked; Checked Table 3. Pooled over 10,030 cases after LIBERO fine-tuning. |
| CORA · π0.5 | [77.21% · Seven shifts](https://arxiv.org/html/2612.34384) | [AfterImage](https://arxiv.org/abs/2612.34384) | primary-table-checked; Checked Table 3. Pooled over 10,030 cases after LIBERO fine-tuning. |

### Primary · Full protocol

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HA-WAM | [81.9% · Seven shifts](https://arxiv.org/html/2612.36753) | [HA-WAM](https://arxiv.org/abs/2612.36753) | primary-table-checked; Checked Table 1. All 10,030 cases, with auxiliary teachers removed during evaluation. |

### Primary · Predictive representations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| World Representation Policy | [84.2% · Seven shifts](https://arxiv.org/html/2612.36783) | [World Representation Policy](https://arxiv.org/abs/2612.36783) | primary-table-checked; Checked Table 2. Full method with semantic, temporal and geometric targets. |

### Primary · Panel only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Action Panel | [88.1% · 1,003-task shard](https://arxiv.org/html/2612.32223) | [Action Panel](https://arxiv.org/abs/2612.32223) | primary-table-checked; Checked Table 1. Standard task instructions. This shard is a subset of the full benchmark. |

### Primary · Long only

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CoRe-WAM | [74.35% · 2,519 cases](https://arxiv.org/html/2612.36925) | [CoRe-WAM](https://arxiv.org/abs/2612.36925) | primary-table-checked; Checked Table 3. Pooled success across Long under seven perturbations. |

### Primary · Geometry-derived contact

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| flex-π + 4DTac | [92.3% · Seven shifts](https://arxiv.org/html/2612.36281) | [4DTac](https://arxiv.org/abs/2612.36281) | primary-table-checked; Checked Table 2. The reported Total excludes original LIBERO. |

### Primary · Calibrated views

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VoxWAM · RGB | [82.51% · Seven shifts](https://arxiv.org/html/2612.40194) | [VoxWAM](https://arxiv.org/abs/2612.40194) | primary-table-checked; Checked Table 1. Full shifted suite. Table 4 uses a smaller ablation subset. |

### Primary · Zero-shot robustness

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ORIGIN-0 | [78.1% · Seven shifts](https://arxiv.org/html/2612.40796) | [ORIGIN-0](https://arxiv.org/abs/2612.40796) | primary-table-checked; Checked Table 8. Overall across seven perturbation types. |

### Primary · Selective generation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Intuit-WAM · Fast-WAM | [86.7% · Spatial · 210 cases](https://arxiv.org/pdf/2612.39582v1) | [Intuit-WAM](https://arxiv.org/abs/2612.39582) | primary-table-checked; Checked Table 5. 30 tasks per shift dimension. The compact model in Table 3 uses a different budget. |

### Primary · Joint training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MARPLE · 9B Joint | [79.4% · Seven shifts](https://arxiv.org/html/2612.39169) | [MARPLE](https://arxiv.org/abs/2612.39169) | primary-table-checked; Checked Table 1. One policy across embodiments. Shifted evaluation only. |
| MARPLE · 9B Joint + More Data | [80.3% · Seven shifts](https://arxiv.org/html/2612.39169) | [MARPLE](https://arxiv.org/abs/2612.39169) | primary-table-checked; Checked Table 1. One policy across embodiments. Shifted evaluation only. |

### Primary · Matched backbones study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| W-WAM | [71.05% · Seven shifts](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 4. Matched demonstrations, training schedule and action expert design. Future supervision at training only. Seven perturbation categories. |
| Q-VLA | [64.62% · Seven shifts](https://arxiv.org/html/2612.41454) | [W-WAM and Q-VLA](https://arxiv.org/abs/2612.41454) | primary-table-checked; Checked Table 4. Matched demonstrations, training schedule and action expert design. Qwen3-VL-8B backbone. Seven perturbation categories. |

### Primary · Current-state initialization

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CPAR | [78.2% · Seven shifts](https://arxiv.org/html/2612.35237) | [CPAR](https://arxiv.org/abs/2612.35237) | primary-table-checked; Checked Table 1. Seven perturbation categories. |

### Primary · Discrete flow

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DFM-VLA | [77.8% · Seven shifts](https://arxiv.org/html/2603.26320) | [DFM-VLA](https://arxiv.org/abs/2603.26320) | primary-table-checked; Checked Table 2. The total uses the full model, distinct from the ablation without MAAT. |

### Primary · Confidence calibration

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| JiL · Fast-WAM | [81.4% · Seven shifts](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. All suites under seven perturbation families. Conditional agent assistance, 30% agent setting. |
| JiL · LingBot-VA | [88.3% · Seven shifts](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. All suites under seven perturbation families. Conditional agent assistance, 30% agent setting. |
| JiL · Fast-WAM · standalone | [71.6% · Seven shifts](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. All suites under seven perturbation families. Consolidated controller, no agent calls. |
| JiL · LingBot-VA · standalone | [82.6% · Seven shifts](https://arxiv.org/html/2611.30188) | [JiL](https://arxiv.org/abs/2611.30188) | primary-table-checked; Checked Table 1. All suites under seven perturbation families. Consolidated controller, no agent calls. |

### Primary · SPAR scheduling

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AsyncRUA · Synchronous | [90.15% · Four suites](https://arxiv.org/html/2612.35234) | [AsyncRUA](https://arxiv.org/abs/2612.35234) | primary-table-checked; Checked Tables 1 and 6. Synchronous SPAR schedule. 9,042 successes in 10,030 trials. Mean episode time of 12.91 seconds includes failures. Table 6 separates joint successes. |
| AsyncRUA · Asynchronous | [90.5% · Four suites](https://arxiv.org/html/2612.35234) | [AsyncRUA](https://arxiv.org/abs/2612.35234) | primary-table-checked; Checked Tables 1 and 6. Asynchronous SPAR schedule. 9,077 successes in 10,030 trials. Mean episode time of 9.51 seconds includes failures. Table 6 separates joint successes. |

### Primary · RoboACE fixed panels

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboACE · Before evolution | [64.5% · Seven perturbation categories](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |
| RoboACE · After evolution | [94.5% · Seven perturbation categories](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |

### Primary · Planner post-training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AgenticRoboRL · Base | [19.2% · Seven perturbations](https://arxiv.org/html/2610.28589) | [AgenticRoboRL](https://arxiv.org/abs/2610.28589) | primary-table-checked; Checked Table 2. RPent with a 9B planner, frozen low-level controller and no external memory. All 10,030 configurations. The planner has no Plus-specific training. |
| AgenticRoboRL · Supervised | [66.7% · Seven perturbations](https://arxiv.org/html/2610.28589) | [AgenticRoboRL](https://arxiv.org/abs/2610.28589) | primary-table-checked; Checked Table 2. RPent with a 9B planner, frozen low-level controller and no external memory. All 10,030 configurations. The planner has no Plus-specific training. |
| AgenticRoboRL · Reinforcement learning | [72.2% · Seven perturbations](https://arxiv.org/html/2610.28589) | [AgenticRoboRL](https://arxiv.org/abs/2610.28589) | primary-table-checked; Checked Table 2. RPent with a 9B planner, frozen low-level controller and no external memory. All 10,030 configurations. The planner has no Plus-specific training. |

### Primary · OmniBrain-0 sampled variants

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OmniBrain-0 · 4B | [82.3% · Seven perturbations](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 2 and Section 9. Four suites with 30 tasks per perturbation and suite, all on seed zero. This is an 840-episode sample. |
| OmniBrain-0 · 9B | [83.8% · Seven perturbations](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 2 and Section 9. Four suites with 30 tasks per perturbation and suite, all on seed zero. This is an 840-episode sample. |
| OmniBrain-0 · RSI | [84.5% · Seven perturbations](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 2 and Section 9. Four suites with 30 tasks per perturbation and suite, all on seed zero. This is an 840-episode sample. |

### Primary · Key event timing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Fast-WAM · Anchor study | [70.04% · Seven perturbations](https://arxiv.org/html/2612.42918) | [AnchorWAM](https://arxiv.org/abs/2612.42918) | primary-table-checked; Checked Table 1. The authors evaluate both methods. Long alone yields 59.83%. The aggregate is the paper value. |
| AnchorWAM · Anchor study | [80.41% · Seven perturbations](https://arxiv.org/html/2612.42918) | [AnchorWAM](https://arxiv.org/abs/2612.42918) | primary-table-checked; Checked Table 1. The authors evaluate both methods. Long alone yields 76.18%. The aggregate is the paper value. |

### Primary · Frozen v304

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Verifiable Experience · v304 | [87.7% · Seven perturbations](https://arxiv.org/html/2612.41881) | [Verifiable Experience](https://arxiv.org/abs/2612.41881) | primary-table-checked; Checked Table 6, panel A. Frozen full evaluation with 8,797 of 10,030 successes. Excludes development runs and the 56-episode blind subset. |

### Primary · AlphaBrain 2.0

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AlphaBrain 2.0 | [93.06% · Seven perturbations](https://arxiv.org/html/2612.45040) | [AlphaBrain 2.0](https://arxiv.org/abs/2612.45040) | primary-table-checked; Checked Table 14. 9,334 successes in 10,030 episodes pooled across perturbations. |

### Primary · Matched policy initialization

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Fast-RUA · Step 200 | [83.93% · Seven perturbations](https://arxiv.org/html/2612.44628) | [GoodRUA](https://arxiv.org/abs/2612.44628) | primary-table-checked; Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. |
| GoodRUA · Step 200 | [86.79% · Seven perturbations](https://arxiv.org/html/2612.44628) | [GoodRUA](https://arxiv.org/abs/2612.44628) | primary-table-checked; Checked Table 2. Unprompted runs with identical supervised initialization, step 200 and a learning rate of 0.000001. |

### Primary · Inverse Forcing

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenWAM-α · baseline | [67.3% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| OpenWAM-α · Inverse Forcing | [81.9% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| Motus · baseline | [69.6% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| Motus · Inverse Forcing | [77.6% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| VPP2 · baseline | [74.5% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| VPP2 · Inverse Forcing | [75.8% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| LingBot-VA · baseline | [68% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| LingBot-VA · Inverse Forcing | [76.8% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| Fast-WAM · baseline | [62.3% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |
| Fast-WAM · Inverse Forcing | [80.4% · Seven perturbations](https://arxiv.org/html/2612.44619) | [Inverse Forcing](https://arxiv.org/abs/2612.44619) | primary-table-checked; Checked Table 2. Within-backbone comparison over seven perturbations. The auxiliary reverse objective changes training. |

### Primary · BasisMerge · Inferred source

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| BasisMerge · Prototype router | [65.19% · Seven perturbations](https://arxiv.org/html/2612.47872) | [BasisMerge](https://arxiv.org/abs/2612.47872) | primary-table-checked; Checked Table 2. Prototype routing with expert merging on seven perturbation types. |

### Primary · Second Nature · Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Second Nature · D0 | [64.5% · Plus](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 560 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |
| Second Nature · OPD-R-avg | [65.8% · Plus](https://arxiv.org/html/2612.47702) | [Second Nature](https://arxiv.org/abs/2612.47702) | primary-table-checked; Checked Table 2. 560 episodes. D0 uses full reasoning. OPD-R-avg includes replay. |

### Primary · AirDive · Plus

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [94.18% · Plus](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. Perturbation suite. |

### Primary · ERVLA · Direct transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ERVLA · Full | [86.9% · Seven perturbations](https://arxiv.org/html/2606.03784) | [ERVLA](https://arxiv.org/abs/2606.03784) | primary-table-checked; Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. |
| ERVLA · No choice | [62.5% · Seven perturbations](https://arxiv.org/html/2606.03784) | [ERVLA](https://arxiv.org/abs/2606.03784) | primary-table-checked; Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. |
| ERVLA · No explicit reasoning | [69.1% · Seven perturbations](https://arxiv.org/html/2606.03784) | [ERVLA](https://arxiv.org/abs/2606.03784) | primary-table-checked; Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. |
| ERVLA · No choice with knowledge insulation | [75.7% · Seven perturbations](https://arxiv.org/html/2606.03784) | [ERVLA](https://arxiv.org/abs/2606.03784) | primary-table-checked; Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. |
| ERVLA · Choice without knowledge truncation | [84.3% · Seven perturbations](https://arxiv.org/html/2606.03784) | [ERVLA](https://arxiv.org/abs/2606.03784) | primary-table-checked; Checked Table 3. Post-training on LIBERO with zero-shot transfer. The total is the reported aggregate across seven perturbations. |

### Primary · OpenLAM · Transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenWAM + OpenLAM | [71% · Seven perturbations](https://arxiv.org/pdf/2612.49308) | [OpenLAM](https://arxiv.org/abs/2612.49308) | primary-table-checked; Checked Table 12. Seven perturbation types with OpenWAM as the downstream policy. |

### Primary · CKT-WAM · Transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| CKT-WAM | [86.1% · Seven perturbations](https://arxiv.org/html/2605.06247) | [CKT-WAM](https://arxiv.org/abs/2605.06247) | primary-table-checked; Checked Table 1. Zero-shot transfer to seven perturbation categories. |

### Primary · Neso-Flash · Spatial

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Spatial | [63.6% · Spatial only](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. |

### Primary · Neso-Flash · Goal

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Neso-Flash · Goal | [34.1% · Goal only](https://arxiv.org/html/2612.49170) | [Neso-Flash](https://arxiv.org/abs/2612.49170) | primary-table-checked; Checked Table 1. Spatial is in-domain. Goal tests new objectives. No four-suite mean is implied. |

### Primary · Intuit-WAM v2 · Single model

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Intuit-WAM v2 · Single model | [97.2% · Seven perturbations](https://arxiv.org/html/2612.39582v2) | [Intuit-WAM](https://arxiv.org/abs/2612.39582) | primary-table-checked; Checked Table 1. Evaluated on all 1,518 perturbed tasks. One reader and memory across 40 base tasks. |

### Primary · Intuit-WAM v2 · Per suite

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Intuit-WAM v2 · Per suite | [98.1% · Seven perturbations](https://arxiv.org/html/2612.39582v2) | [Intuit-WAM](https://arxiv.org/abs/2612.39582) | primary-table-checked; Checked Table 1. Evaluated on all 1,518 perturbed tasks. Separate readers and memories by suite. |

## RMBench

### Primary · Hierarchical visual and action memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| M²-WAM | [65.78% · 9 tasks × 100 episodes](https://arxiv.org/html/2611.33710) | [M²-WAM](https://arxiv.org/abs/2611.33710) | primary-table-checked; Checked Section 4.1 and Table 2. Average across nine tasks that require a single past observation or accumulated history. Real robot tests use a separate trial budget. |

### Primary · Joint nine-task training · memory pretraining ablation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| WorldMemory · with memory pretraining | [86.67% · 9 tasks × 100 episodes](https://arxiv.org/html/2612.18403) | [WorldMemory](https://arxiv.org/abs/2612.18403) | primary-table-checked; Checked Table 1. One policy jointly trained on 50 demonstrations per task. Keep per-task baselines and physical trials separate. |
| WorldMemory · without memory pretraining | [85.22% · 9 tasks × 100 episodes](https://arxiv.org/html/2612.18403) | [WorldMemory](https://arxiv.org/abs/2612.18403) | primary-table-checked; Checked Table 1. One policy jointly trained on 50 demonstrations per task. Keep per-task baselines and physical trials separate. |

### Primary · History disambiguation · clean

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoryDP3 | [80% · Five-task subset](https://arxiv.org/html/2612.20459) | [MemoryDP](https://arxiv.org/abs/2612.20459) | primary-table-checked; Checked Table I. Point-cloud variant. The five-task RMBench subset and the four clean SABench tasks have separate averages. |

### Primary · Agent-selected memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AMiND | [95.8% · Nine tasks](https://arxiv.org/pdf/2612.24836) | [AMiND](https://arxiv.org/abs/2612.24836) | primary-table-checked; Checked Table 1. Five tasks require one past observation and four require multiple observations or events. |

### Primary · Semantic post-training

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Democritus | [91% · Ten tasks](https://arxiv.org/html/2612.33364) | [Democritus](https://arxiv.org/abs/2612.33364) | primary-table-checked; Checked Tables 1 and 3. Fifty Clean demonstrations and twenty trials per task. |

### Primary · History supervision

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| R3M-WAM · Per-task GRU | [66.6% · Per-task GRU](https://arxiv.org/html/2612.40741) | [R3M-WAM](https://arxiv.org/abs/2612.40741) | primary-table-checked; Checked Table 2. Nine task-specific checkpoints in the GRU condition and one shared checkpoint in the Mamba2 condition. |
| R3M-WAM · Joint Mamba2 | [61.1% · Joint Mamba2](https://arxiv.org/html/2612.40741) | [R3M-WAM](https://arxiv.org/abs/2612.40741) | primary-table-checked; Checked Table 2. Nine task-specific checkpoints in the GRU condition and one shared checkpoint in the Mamba2 condition. |

### Primary · TideWAM · Nine tasks

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TideWAM | [85.56% · Nine tasks](https://arxiv.org/html/2612.47704) | [TideWAM](https://arxiv.org/abs/2612.47704) | primary-table-checked; Checked Table I. The nine-task aggregate includes one task with zero success. |

### Primary · OnCue · History

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OnCue | [84% · Nine tasks](https://arxiv.org/html/2612.49986) | [OnCue](https://arxiv.org/abs/2612.49986) | primary-table-checked; Checked Table 1. Nine tasks and 100 trials per task. |

## RoboCasa365

### Primary · OmniBrain-0 task macro average

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OmniBrain-0 · 4B | [33.6% · Atomic and composite tasks](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 3 and Section 9. Each of 50 tasks is weighted equally. The 18 atomic tasks use ten seeds each and both groups of 16 composite tasks use five. The 340 episodes carry unequal weights. |
| OmniBrain-0 · 9B | [39.6% · Atomic and composite tasks](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 3 and Section 9. Each of 50 tasks is weighted equally. The 18 atomic tasks use ten seeds each and both groups of 16 composite tasks use five. The 340 episodes carry unequal weights. |
| OmniBrain-0 · RSI | [43.2% · Atomic and composite tasks](https://arxiv.org/html/2610.36013) | [OmniBrain-0](https://arxiv.org/abs/2610.36013) | primary-table-checked; Checked Table 3 and Section 9. Each of 50 tasks is weighted equally. The 18 atomic tasks use ten seeds each and both groups of 16 composite tasks use five. The 340 episodes carry unequal weights. |

### Primary · AirDive · Atomic

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| AirDive | [68.89% · Atomic](https://arxiv.org/html/2612.47757) | [AirDive](https://arxiv.org/abs/2612.47757) | primary-table-checked; Checked Table 2. Task-specific controllers. Atomic task setting. |

### Primary · VLMotion + HexaShell · Household

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| VLMotion + HexaShell | [97.2% · 50 tasks](https://arxiv.org/html/2612.44968) | [VLMotion](https://arxiv.org/abs/2612.44968) | primary-table-checked; Checked Table 3. 50 mobile single-arm RGB-only tasks. GPT-6.3-Astra high with HexaShell. Seen 97.1%, unseen 97.5%. |

### Primary · TermiAgent-RSI · Household

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TermiAgent-RSI | [93.2% · 50 tasks](https://arxiv.org/html/2612.49828) | [TermiAgent-RSI](https://arxiv.org/abs/2612.49828) | primary-table-checked; Checked Table 1. 30 trials each for 50 tasks. 1,398 successes over 1,500 attempts, including 448 of 480 unseen composites. |

### Primary · ConCap · Household

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ConCap | [93.8% · 50 tasks](https://arxiv.org/html/2612.50045) | [ConCap](https://arxiv.org/abs/2612.50045) | primary-table-checked; Checked Table 1b. Initial states 20 to 29. Atomic, seen and unseen composite tasks. The comparison rows use other settings. |

### Primary · ARMS · Household

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ARMS | [52.44% · 50 tasks](https://arxiv.org/html/2612.50263) | [ARMS](https://arxiv.org/abs/2612.50263) | primary-table-checked; Checked Table 1. 50 seeds per task across 2,500 episodes. Routing between GR00T N1.5 and π0.5. |

## BEHAVIOR-1K / 2026 Challenge

### Primary · GPT-6.2-Sol Max

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GroundedRUA · Single attempt | [70.7% · Single attempt](https://arxiv.org/html/2612.41331) | [GroundedRUA](https://arxiv.org/abs/2612.41331) | primary-table-checked; Checked Table 1. 100 tasks in the 2026 challenge. Binary success with a fixed model. Mean progress is a separate metric. |
| GroundedRUA · Pass@2 | [78% · Pass@2](https://arxiv.org/html/2612.41331) | [GroundedRUA](https://arxiv.org/abs/2612.41331) | primary-table-checked; Checked Table 1. 100 tasks in the 2026 challenge. Binary success with a fixed model. Mean progress is a separate metric. |

## RoboLab-120

### Primary · Zero-shot transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoMA-27B | [39.3% · 120 tasks](https://arxiv.org/pdf/2611.41797) | [RoMA](https://arxiv.org/abs/2611.41797) | primary-table-checked; Checked Table 4. 1,200 episodes with ten attempts per task. The graded subtask score of 53.0 is a different metric. |

### Primary · Generation budget · 64k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [27.9% · 120 unseen tasks on a new arm](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. 120 unseen tasks on a new arm. Generation budget of 64k tokens. Success rate only. |

### Primary · Generation budget · 128k

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| FlashRobo-27B | [33.3% · 120 unseen tasks on a new arm](https://arxiv.org/html/2612.36461) | [FlashRobo](https://arxiv.org/abs/2612.36461) | primary-table-checked; Checked Table 2. 120 unseen tasks on a new arm. Generation budget of 128k tokens. Success rate only. |

### Primary · Zero-shot programming with RGB-D

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PRIME | [46.4% · Default protocol](https://arxiv.org/html/2612.33800) | [PRIME](https://arxiv.org/abs/2612.33800) | primary-table-checked; Checked Table 2. Default protocol. No training on this benchmark. Original tool set. |
| PRIME + tools | [51.7% · Default protocol](https://arxiv.org/html/2612.33800) | [PRIME](https://arxiv.org/abs/2612.33800) | primary-table-checked; Checked Table 2. Default protocol. No training on this benchmark. Additional tools supplied at test time. |

### Primary · Seven simulators

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RUA-R1 · Stage 2 | [66.7% · All tiers](https://arxiv.org/html/2612.41437v2) | [RUA-R1](https://arxiv.org/abs/2612.41437) | primary-table-checked; Version 2, Table 14. Task success across difficulty tiers. Native subgoal score is 78.7. |

### Primary · Instruction routing · DROID checkpoint

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Cosmos 3 Nano · Default | [35.4% · 120 tasks · Two episodes each](https://arxiv.org/html/2612.51037) | [Instruction routing](https://arxiv.org/abs/2612.51037) | primary-table-checked; Checked Table 3. Released Cosmos3-Nano-Policy-DROID checkpoint. Only instruction phrasing changes. |
| Cosmos 3 Nano · Vague | [24.6% · 120 tasks · Two episodes each](https://arxiv.org/html/2612.51037) | [Instruction routing](https://arxiv.org/abs/2612.51037) | primary-table-checked; Checked Table 3. Released Cosmos3-Nano-Policy-DROID checkpoint. Only instruction phrasing changes. |
| Cosmos 3 Nano · Specific | [43.3% · 120 tasks · Two episodes each](https://arxiv.org/html/2612.51037) | [Instruction routing](https://arxiv.org/abs/2612.51037) | primary-table-checked; Checked Table 3. Released Cosmos3-Nano-Policy-DROID checkpoint. Only instruction phrasing changes. |

## LIBERO-Pro2.0

### Primary · Frozen v304

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Verifiable Experience · v304 | [79.3% · Dynamic perturbations](https://arxiv.org/html/2612.41881) | [Verifiable Experience](https://arxiv.org/abs/2612.41881) | primary-table-checked; Checked Table 6, panel A. Frozen full evaluation with 8,068 of 10,170 successes. Excludes development runs and the 56-episode blind subset. |

## VLN-CE

### Primary · A2G · R2R

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| A2G · R2R | [82.1% · R2R Val-Unseen](https://arxiv.org/html/2612.49133) | [A2G](https://arxiv.org/abs/2612.49133) | primary-table-checked; Checked Table 1. The graph uses five percent of the training split. Monocular RGB. Local odometry supports progress detection. |

### Primary · MoBoT 0.5 · R2R

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MoBoT 0.5 Lite · R2R | [78.9% · R2R](https://arxiv.org/html/2612.50262) | [ZYT-MoBoT-0.5](https://arxiv.org/abs/2612.50262) | primary-table-checked; Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. |
| MoBoT 0.5 Flash · R2R | [80.2% · R2R](https://arxiv.org/html/2612.50262) | [ZYT-MoBoT-0.5](https://arxiv.org/abs/2612.50262) | primary-table-checked; Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. |

### Primary · A2G · RxR

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| A2G · RxR | [84.2% · RxR Val-Unseen](https://arxiv.org/html/2612.49133) | [A2G](https://arxiv.org/abs/2612.49133) | primary-table-checked; Checked Table 1. Direct transfer from R2R without additional RxR training. Monocular RGB. Local odometry supports progress detection. |

### Primary · MoBoT 0.5 · RxR

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MoBoT 0.5 Lite · RxR | [79.1% · RxR](https://arxiv.org/html/2612.50262) | [ZYT-MoBoT-0.5](https://arxiv.org/abs/2612.50262) | primary-table-checked; Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. |
| MoBoT 0.5 Flash · RxR | [87.5% · RxR](https://arxiv.org/html/2612.50262) | [ZYT-MoBoT-0.5](https://arxiv.org/abs/2612.50262) | primary-table-checked; Checked Table 2. Single camera view per step. The separate navigation cost combines two suites. |

## LIBERO-Occ

### Primary · Occlusion with pointmap inputs

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GeoAlign-WAM | [83.1% · Spatial / Goal / Object / LIBERO-10](https://arxiv.org/html/2612.16256) | [GeoAlign-WAM](https://arxiv.org/abs/2612.16256) | primary-table-checked; Checked Table 4. Four-suite occlusion evaluation using robot-frame pointmaps alongside color images. |

### Primary · Occluded with imagined complementary view

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Viewpoint Imagination | [65.05% · Spatial / Goal / Object / LIBERO-10](https://arxiv.org/html/2606.10862) | [LIBERO-Occ](https://arxiv.org/abs/2606.10862) | primary-table-checked; Checked Table 2, Ours row. Occluded evaluation with a generated view. The ground-truth complementary view baseline is excluded. |

### Primary · KineBridge-WAM · No wrist camera

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| KineBridge-WAM · No wrist camera | [66.4% · Four occlusion suites](https://arxiv.org/html/2612.49933) | [KineBridge-WAM](https://arxiv.org/abs/2612.49933) | primary-table-checked; Checked Table 1. Spatial, Goal, Object and LIBERO-10 in the source. Wrist-camera availability is fixed per row. Sensor input recorded per condition. |

### Primary · KineBridge-WAM · Wrist camera

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| KineBridge-WAM · Wrist camera | [84.55% · Four occlusion suites](https://arxiv.org/html/2612.49933) | [KineBridge-WAM](https://arxiv.org/abs/2612.49933) | primary-table-checked; Checked Table 1. Spatial, Goal, Object and LIBERO-10 in the source. Wrist-camera availability is fixed per row. Sensor input recorded per condition. |

## LIBERO-Mem

### Primary · Ordered subgoal completion

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Naive E-SlotSSM · corrected | [36.6% · 10 memory tasks](https://arxiv.org/html/2511.11478) | [Embodied-SlotSSM](https://arxiv.org/abs/2511.11478) | primary-table-checked; Checked Version 4, Table 4. Corrected implementation, 32 tokens. This is the mean fraction of subgoals completed. Historical oracle-conditioned results are excluded. Reviewed revision 2026-12-07. |

### Primary · Recurrent traces · object memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RMR-VLA + GRPO | [90.08% · 10 tasks × 40 episodes per task](https://arxiv.org/html/2611.30145) | [RMR-VLA](https://arxiv.org/abs/2611.30145) | primary-table-checked; Checked Section 4.1 and Table 3. Averages tasks and three evaluation seeds. Keep the paper’s relaxed-success marker for comparison rows distinct from the reported method. |

### Primary · Structured notes

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| NoteVLA | [93% · Ten tasks](https://arxiv.org/html/2612.33253) | [NoteVLA](https://arxiv.org/abs/2612.33253) | primary-table-checked; Checked Table II. Mean success across the ten memory tasks using structured language memory. |

## LIBERO-Para

### Primary · LIBERO-Para benchmark study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenVLA-OFT goal | [64.7% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 97.9% and the separate difficulty-weighted PRIDE score was 58.8. |
| OpenVLA-OFT mixed | [63.7% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 96.1% and the separate difficulty-weighted PRIDE score was 56.3. |
| π0.5 | [71.4% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 97.6% and the separate difficulty-weighted PRIDE score was 65.4. |
| π0.5 expert-only | [39.1% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 78.6% and the separate difficulty-weighted PRIDE score was 32.0. |
| X-VLA | [62.1% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 97.8% and the separate difficulty-weighted PRIDE score was 52.7. |
| VLA-Adapter | [46.3% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 98.2% and the separate difficulty-weighted PRIDE score was 36.1. |
| Xiaomi-Robotics-0 | [76% · Goal-derived paraphrases](https://arxiv.org/html/2603.28301) | [LIBERO-Para](https://arxiv.org/abs/2603.28301) (benchmark study) | primary-table-checked; Checked Tables 2 and 3. Five seeds per task and paraphrase configuration. Uniform success is the main value. Nominal Goal success was 98.8% and the separate difficulty-weighted PRIDE score was 69.2. |

### Primary · Unadapted transfer · paraphrases

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GLA | [85% · 4,092 Goal paraphrases](https://arxiv.org/html/2612.18079) | [GLA](https://arxiv.org/abs/2612.18079) | primary-table-checked; Checked Table 1 and evaluation setup. Maximum 300 steps per episode using the standard LIBERO checkpoint with no further training. |

### Primary · Tool-free 4B agent

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TurboRUA · RL | [63.3% · 259 episodes across three categories](https://arxiv.org/html/2612.21840) | [TurboRUA](https://arxiv.org/abs/2612.21840) | primary-table-checked; Checked Table 3. Final reinforcement learning checkpoint. Privileged feedback is used during training. Evaluation uses direct action generation. |

## Bench2Dex

### Primary · Four perturbation channels

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| PyRUA-Dex | [60.6% · 26 tasks](https://arxiv.org/html/2611.33144) | [PyRUA-Dex](https://arxiv.org/abs/2611.33144) | primary-table-checked; Checked Table 1. Mean task success over four channels using observation-driven programs. The separate composite score is 72.9. No demonstrations were supplied. |

### Primary · Agent · tactile transfer

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| GrimoDex | [80.3% · All 26 tasks](https://arxiv.org/html/2612.28344) | [GrimoDex](https://arxiv.org/abs/2612.28344) | primary-table-checked; Checked Table 1. Tactile input and task transfer enabled, 50 episodes per category. The composite score is 86.4 and measures additional outcomes. |

### Primary · DexTactile · All

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DexTactile-Harness · All | [88.5% · All](https://arxiv.org/html/2612.50100) | [DexTactile-Harness](https://arxiv.org/abs/2612.50100) | primary-table-checked; Checked Table 3. 115 successes over 130 attempts. Standard step budget, visual and tactile demonstrations. |

### Primary · DexTactile · Matched

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DexTactile-Harness · Matched | [88.5% · Matched](https://arxiv.org/html/2612.50100) | [DexTactile-Harness](https://arxiv.org/abs/2612.50100) | primary-table-checked; Checked Table 3. 69 successes over 78 matched attempts. Standard step budget, visual and tactile demonstrations. |

## RoboSynChallenge

### Primary · 2026 physical finals

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SLA-TriMix | [53% · Ten tasks with 20 trials each](https://arxiv.org/html/2612.14281) | [SLA-TriMix](https://arxiv.org/abs/2612.14281) | primary-table-checked; Checked Table 4. 106 successes in 200 physical finals trials. Three stages of training use both synthetic and physical demonstrations. |

## LumiBench

### Primary · Nine illumination perturbations

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RDT | [81.3% · Mean retention · ten tasks](https://arxiv.org/html/2612.01180) | [LumiBench](https://arxiv.org/abs/2612.01180) (benchmark study) | primary-table-checked; Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 42.6%. This is not the perturbed task success rate. |
| OpenVLA-OFT | [88.3% · Mean retention · ten tasks](https://arxiv.org/html/2612.01180) | [LumiBench](https://arxiv.org/abs/2612.01180) (benchmark study) | primary-table-checked; Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 46.7%. This is not the perturbed task success rate. |
| FastWAM | [46.1% · Mean retention · ten tasks](https://arxiv.org/html/2612.01180) | [LumiBench](https://arxiv.org/abs/2612.01180) (benchmark study) | primary-table-checked; Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 54.3%. This is not the perturbed task success rate. |
| π0.5 | [90.4% · Mean retention · ten tasks](https://arxiv.org/html/2612.01180) | [LumiBench](https://arxiv.org/abs/2612.01180) (benchmark study) | primary-table-checked; Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 73.9%. This is not the perturbed task success rate. |
| LingBot-VA | [79% · Mean retention · ten tasks](https://arxiv.org/html/2612.01180) | [LumiBench](https://arxiv.org/abs/2612.01180) (benchmark study) | primary-table-checked; Checked Table I. Mean retention relative to baseline across nine conditions. Nominal success was 48.7%. This is not the perturbed task success rate. |

## RoboMME

### Primary · Recurrent traces · rollout refinement

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RMR-VLA + GRPO | [66.46% · 16 tasks × 50 episodes per task](https://arxiv.org/html/2611.30145) | [RMR-VLA](https://arxiv.org/abs/2611.30145) | primary-table-checked; Checked Section 4.1 and Table 2. Three evaluation seeds. Supervised demonstrations have trace labels. During evaluation the controller writes its own state and subgoals. |

### Primary · Agent · evolving review schedule

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Astra on RoboMME | [97.1% · All 16 tasks](https://arxiv.org/html/2612.26742) | [Astra on RoboMME](https://arxiv.org/abs/2612.26742) | primary-table-checked; Checked Table 5. 800 episodes with experience-dependent review timing and intervention. Base policy weights remain frozen. |

### Primary · Visual memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| State-WAM | [53.75% · Four suites](https://arxiv.org/html/2612.36341) | [State-WAM](https://arxiv.org/abs/2612.36341) | primary-table-checked; Checked Table 1. Unweighted mean of imitation, permanence, reference and counting. |

### Primary · RoboMME-Tempo · Standard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TDSG · Standard | [67.13% · 800 episodes](https://arxiv.org/html/2612.50651) | [RoboMME-Tempo](https://arxiv.org/abs/2612.50651) | primary-table-checked; Checked Table 3a. Standard timing with π0.5. The paired gain uses 799 episodes, distinct from this mean. |
| FrameSamp+Modul · Standard | [46.38% · 800 episodes](https://arxiv.org/html/2612.50651) | [RoboMME-Tempo](https://arxiv.org/abs/2612.50651) | primary-table-checked; Checked Table 3a. Standard timing with π0.5. The paired gain uses 799 episodes, distinct from this mean. |

### Primary · StateKV · Active memory

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| StateKV · 512 slots | [56.9% · 800 episodes](https://arxiv.org/html/2612.50662) | [StateKV](https://arxiv.org/abs/2612.50662) | primary-table-checked; Checked Table 2. 512 active memory slots, 16 tasks and 50 trials per task. |

## Nav2Manip-Bench

### Primary · Navigation to grasp · fine instructions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Nav2Manip · Fine | [45.6% · Four route splits](https://arxiv.org/html/2612.20732) | [Nav2Manip](https://arxiv.org/abs/2612.20732) | primary-table-checked; Checked Table 1. Average across seen and unseen scenes under short and long routes. Success requires satisfying the task without violations. |

### Primary · Navigation to grasp · coarse instructions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Nav2Manip · Coarse | [38.5% · Four route splits](https://arxiv.org/html/2612.20732) | [Nav2Manip](https://arxiv.org/abs/2612.20732) | primary-table-checked; Checked Table 1. Average across seen and unseen scenes under short and long routes. Success requires satisfying the task without violations. |

## SABench

### Primary · History disambiguation · clean

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoryDP3 | [96.8% · Four clean tasks](https://arxiv.org/html/2612.20459) | [MemoryDP](https://arxiv.org/abs/2612.20459) | primary-table-checked; Checked Table I. Point-cloud variant. The five-task RMBench subset and the four clean SABench tasks have separate averages. |

### Primary · History disambiguation · randomized

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoryDP3 · randomized | [64% · Four randomized tasks](https://arxiv.org/html/2612.20459) | [MemoryDP](https://arxiv.org/abs/2612.20459) | primary-table-checked; Checked Table I. The row marked (r) tests the randomized configuration. The clean score uses the same four task names. |

## LIBERO-Live

### Primary · 2 Hz · Static

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LiveRUA · Fast-RUA-9B-SFT | [77.5% · Static](https://arxiv.org/html/2612.34811) | [LiveRUA](https://arxiv.org/abs/2612.34811) | primary-table-checked; Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. |
| LiveRUA · Fast-RUA-27B-RL | [88.3% · Static](https://arxiv.org/html/2612.34811) | [LiveRUA](https://arxiv.org/abs/2612.34811) | primary-table-checked; Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. |

### Primary · 2 Hz · Target shift

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LiveRUA · Fast-RUA-9B-SFT | [45% · Target shift](https://arxiv.org/html/2612.34811) | [LiveRUA](https://arxiv.org/abs/2612.34811) | primary-table-checked; Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. |
| LiveRUA · Fast-RUA-27B-RL | [54.2% · Target shift](https://arxiv.org/html/2612.34811) | [LiveRUA](https://arxiv.org/abs/2612.34811) | primary-table-checked; Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. |

### Primary · 2 Hz · Goal switch

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| LiveRUA · Fast-RUA-9B-SFT | [17.5% · Goal switch](https://arxiv.org/html/2612.34811) | [LiveRUA](https://arxiv.org/abs/2612.34811) | primary-table-checked; Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. |
| LiveRUA · Fast-RUA-27B-RL | [55.8% · Goal switch](https://arxiv.org/html/2612.34811) | [LiveRUA](https://arxiv.org/abs/2612.34811) | primary-table-checked; Checked Table 3. Forty tasks per seed with the decoupled monitor. No monitor retraining for the 27B planner. Success differs from event recall. |

## LIBERO-Goal-Switch

### Primary · Hard augmentation

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| SHINE · π0.5 | [77.34% · Non-reset switching](https://arxiv.org/html/2612.37610) | [SHINE](https://arxiv.org/abs/2612.37610) | primary-table-checked; Checked Table 1. Instruction success requires all constraints. Target success alone is 85.06%. |

## WEDex

### Primary · Full harness

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Astra 6.3 | [45.2% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 149 of 330 physical trials succeeded. Human-rated step completion was 61.5%. |
| Astra 6.2 | [35.5% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 117 of 330 physical trials succeeded. Human-rated step completion was 49.9%. |
| Sol 6.2 | [20.3% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 67 of 330 physical trials succeeded. Human-rated step completion was 39.5%. |
| Fable 5.2 | [17.9% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 59 of 330 physical trials succeeded. Human-rated step completion was 32.9%. |
| Neon | [15.5% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 51 of 330 physical trials succeeded. Human-rated step completion was 33.5%. |
| Opus 5.5 | [9.1% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 30 of 330 physical trials succeeded. Human-rated step completion was 20.6%. |
| Carbon | [4.8% · 33 tasks](https://arxiv.org/html/2612.40532) | [WEDex](https://arxiv.org/abs/2612.40532) (benchmark study) | primary-table-checked; Checked Table 2. 16 of 330 physical trials succeeded. Human-rated step completion was 14%. |

## VersalScope

### Primary · Pretrained · success

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Versal · ARX X5 | [16.1% · ARX X5 · all instructions](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | primary-table-checked; Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 1080 trials. Instruction following scores the trajectory. Success checks task completion. |
| Versal · Franka 2F-85 | [8.9% · Franka 2F-85 · all instructions](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | primary-table-checked; Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. |
| Versal · Tianji Marvin | [7.5% · Tianji Marvin · all instructions](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | primary-table-checked; Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. |

### Primary · Pretrained · instruction

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Versal · ARX X5 | [23 Instruction following (0–100) · ARX X5 · all instructions](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | primary-table-checked; Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 1080 trials. Instruction following scores the trajectory. Success checks task completion. |
| Versal · Franka 2F-85 | [16.9 Instruction following (0–100) · Franka 2F-85 · all instructions](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | primary-table-checked; Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. |
| Versal · Tianji Marvin | [17.1 Instruction following (0–100) · Tianji Marvin · all instructions](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | [Versal](https://latentversetech.com/assets/docs/versal_technical_report.pdf) | primary-table-checked; Checked Section 3.2, Table 2. Single checkpoint with no RoboDojo post-training. 360 trials. Instruction following scores the trajectory. Success checks task completion. |

## RoboLab-Dex

### Primary · Default instructions

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| ProDigi | [91.7% · 120 tasks](https://arxiv.org/html/2612.41434) | [ProDigi](https://arxiv.org/abs/2612.41434) | primary-table-checked; Checked Table 1. 110 of 120 tasks with Proception 1. The authors separately report 113 after scoring corrections. The standard single-arm setup is different. |

## LIBERO-X

### Primary · RoboACE fixed panels

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| RoboACE · Before evolution | [19.5% · Five challenge levels](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |
| RoboACE · After evolution | [30.5% · Five challenge levels](https://arxiv.org/html/2611.13034) | [RoboACE](https://arxiv.org/abs/2611.13034) | primary-table-checked; Checked Tables 1 and 2. 200 fixed conditions per panel. Practice uses original LIBERO only. Frozen deployment counts timeouts and infrastructure errors as failures. |

## RoboHD

### Primary · XR with dynamic interrupts

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| Tripwire · Success | [38.7% · 168 scenes](https://arxiv.org/html/2611.27182) | [Tripwire](https://arxiv.org/abs/2611.27182) (benchmark study) | primary-table-checked; Checked Table 2. GPT-6.1-Sol rewrites interrupts while XR controls the robot. Safety and task completion have distinct denominators. |
| Tripwire · Safety | [81.3% · 150 scenes](https://arxiv.org/html/2611.27182) | [Tripwire](https://arxiv.org/abs/2611.27182) (benchmark study) | primary-table-checked; Checked Table 2. GPT-6.1-Sol rewrites interrupts while XR controls the robot. Safety and task completion have distinct denominators. |

## ForceBench

### Primary · ForceBench training study

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π0.5 · No force | [23.25% · Eight tasks](https://arxiv.org/html/2610.19604) | [ForceBench](https://arxiv.org/abs/2610.19604) (benchmark study) | primary-table-checked; Checked Table I. 200 episodes per task and method with a shared backbone. Each task contributes equally to the reported mean. |
| π0.5 · Prompt Fusion | [35.31% · Eight tasks](https://arxiv.org/html/2610.19604) | [ForceBench](https://arxiv.org/abs/2610.19604) (benchmark study) | primary-table-checked; Checked Table I. 200 episodes per task and method with a shared backbone. Each task contributes equally to the reported mean. |

## SIMPLE

### Primary · HITCH without reasoning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HITCH · Base tasks | [51.1% · SIMPLE](https://arxiv.org/html/2611.08039) | [HITCH](https://arxiv.org/abs/2611.08039) | primary-table-checked; Checked Table III. Qwen3.8-27B trained on five base tasks. No task-specific trajectories or reasoning at test time. The evaluation spans 180 episodes. |

## HumanoidArena

### Primary · HITCH without reasoning

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| HITCH · Base tasks | [42.5% · HumanoidArena subset](https://arxiv.org/html/2611.08039) | [HITCH](https://arxiv.org/abs/2611.08039) | primary-table-checked; Checked Table III. Qwen3.8-27B trained on five base tasks. No task-specific trajectories or reasoning at test time. The evaluation spans 80 episodes. |

## LIBERO-Lens

### Primary · Lens contamination

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| OpenVLA | [4.9% · Nine contaminated conditions](https://arxiv.org/html/2612.42555) | [LIBERO-Lens](https://arxiv.org/abs/2612.42555) (benchmark study) | primary-table-checked; Checked Tables II and III. External camera only. Clean success is 75%. The reported mean covers nine contaminated settings at 2,000 episodes each. |
| OpenVLA-OFT | [30% · Nine contaminated conditions](https://arxiv.org/html/2612.42555) | [LIBERO-Lens](https://arxiv.org/abs/2612.42555) (benchmark study) | primary-table-checked; Checked Tables II and III. External and wrist cameras. Clean success is 96.8%. The reported mean covers nine contaminated settings at 2,000 episodes each. |
| π0-FAST | [42.8% · Nine contaminated conditions](https://arxiv.org/html/2612.42555) | [LIBERO-Lens](https://arxiv.org/abs/2612.42555) (benchmark study) | primary-table-checked; Checked Tables II and III. External and wrist cameras. Clean success is 84%. The reported mean covers nine contaminated settings at 2,000 episodes each. |
| π0 | [51.8% · Nine contaminated conditions](https://arxiv.org/html/2612.42555) | [LIBERO-Lens](https://arxiv.org/abs/2612.42555) (benchmark study) | primary-table-checked; Checked Tables II and III. External and wrist cameras. Clean success is 92.5%. The reported mean covers nine contaminated settings at 2,000 episodes each. |
| π0.5 | [59% · Nine contaminated conditions](https://arxiv.org/html/2612.42555) | [LIBERO-Lens](https://arxiv.org/abs/2612.42555) (benchmark study) | primary-table-checked; Checked Tables II and III. External and wrist cameras. Clean success is 96.8%. The reported mean covers nine contaminated settings at 2,000 episodes each. |

## NeoSim

### Primary · N0-VTLA · Tactile policy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| N0-VTLA | [50.8% · Twelve tasks](https://arxiv.org/html/2607.23782) | [N0-VTLA](https://arxiv.org/abs/2607.23782) | primary-table-checked; Checked Table 2. Twelve tasks with tactile tokens. Single-arm and dual-arm means are 73.8 and 39.4. |

### Primary · N0-TWAM · Tactile signals

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| N0-TWAM · Full | [49.4% · Twelve tasks](https://arxiv.org/html/2607.23783) | [N0-TWAM](https://arxiv.org/abs/2607.23783) | primary-table-checked; Checked Table 8. Observed and predicted tactile signals. Mean over four single-arm and eight dual-arm tasks. |
| N0-TWAM · Without prediction | [41.1% · Twelve tasks](https://arxiv.org/html/2607.23783) | [N0-TWAM](https://arxiv.org/abs/2607.23783) | primary-table-checked; Checked Table 8. Removes the predicted tactile pathway. Mean over four single-arm and eight dual-arm tasks. |
| N0-TWAM · Without observations | [29.6% · Twelve tasks](https://arxiv.org/html/2607.23783) | [N0-TWAM](https://arxiv.org/abs/2607.23783) | primary-table-checked; Checked Table 8. Removes observed tactile signals. Mean over four single-arm and eight dual-arm tasks. |

## NeoReal

### Primary · N0-Foundation · Physical

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| π0.5 · NeoForce | [32.5% · Ten physical tasks](https://arxiv.org/html/2608.29601) | [N0-Foundation](https://arxiv.org/abs/2608.29601) | primary-table-checked; Checked Table 3. Ten physical tasks. The same row reports 47.5 partial progress. |

## RoboMME-Tempo

### Primary · RoboMME-Tempo · Matched backbone

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| TDSG | [64.39% · 5,440 rollouts](https://arxiv.org/html/2612.50651) | [RoboMME-Tempo](https://arxiv.org/abs/2612.50651) | primary-table-checked; Checked Table 3a. π0.5 backbone with timing changes, 320 base episodes and 17 conditions. |
| FrameSamp+Modul | [31.86% · 5,440 rollouts](https://arxiv.org/html/2612.50651) | [RoboMME-Tempo](https://arxiv.org/abs/2612.50651) | primary-table-checked; Checked Table 3a. π0.5 backbone with timing changes, 320 base episodes and 17 conditions. |

## LIBERO-RAND

### Primary · MemoWrist · Easy

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoWrist · Easy | [96.8% · Easy](https://arxiv.org/html/2612.49995) | [MemoWrist](https://arxiv.org/abs/2612.49995) | primary-table-checked; Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. |

### Primary · MemoWrist · Hard

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoWrist · Hard | [85.2% · Hard](https://arxiv.org/html/2612.49995) | [MemoWrist](https://arxiv.org/abs/2612.49995) | primary-table-checked; Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. |

### Primary · MemoWrist · Unchanged

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoWrist · Unchanged | [97.2% · Unchanged](https://arxiv.org/html/2612.49995) | [MemoWrist](https://arxiv.org/abs/2612.49995) | primary-table-checked; Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. |

### Primary · MemoWrist · Floor height

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| MemoWrist · Floor height | [86.2% · Floor height](https://arxiv.org/html/2612.49995) | [MemoWrist](https://arxiv.org/abs/2612.49995) | primary-table-checked; Checked Table 2. Wrist-only PointmapVLA with five seeds. The height setting pools changes of plus and minus eight centimeters. |

## DexJoCo2 · selected tasks

### Primary · DexTactile · Contact subset

| Model | Reported result | Paper / report | Status / conditions |
|---|---|---|---|
| DexTactile-Harness | [90.5% · Eleven tasks](https://arxiv.org/html/2612.50100) | [DexTactile-Harness](https://arxiv.org/abs/2612.50100) | primary-table-checked; Checked Table 4. 199 successes over 220 episodes under the same step budget as visual guidance. |

[Benchmark guide and remaining gaps](README.md) · [LIBERO table audit](../data/libero-table-audit.json)

## Complete model-to-paper mapping

Exact papers, family references, and unresolved versions are recorded separately. Direct links are retained for formal PDFs whose dates or other metadata remain unverified.

| Benchmark | Model | Paper relationship | Source / open issue |
|---|---|---|---|
| robodojo | GigaBrain-0.8-WAM-Preview | unresolved | GigaAI marks the paper and arXiv identifier as pending. The cited GigaWorld-Policy-0.5 predecessor cannot establish this preview checkpoint. |
| robodojo | GO-3 Nano Preview | unresolved | The adapter lists GE-Act 2.0 only as a method reference; no formal GO-3 Nano paper was verified. The Agent entry has an official protocol-exception marker and must be displayed separately. |
| robodojo | EmbodiedEvo | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.18867) |
| robodojo | WALL-OSS-1.0-lite | unresolved | The exact checkpoint card documents a Qwen3.5-based policy with keyframe retention and a residual action refiner. The complete report for this checkpoint remains unverified. |
| robodojo | VPP2 | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.10270) |
| robodojo | PhysicalRSI | unresolved | The project discusses the October evaluation. The adapter leaves the paper unspecified, and a current code release alone cannot identify the exact run. |
| robodojo | Awomo-0.5 | exact_model_report | [Paper / report](https://awomo-westlakedi.github.io/Awomo-0.5-page/assets/awomo-0.5-report.pdf) |
| robodojo | Simate-beta | unresolved | The adapter pins a training revision and supplies deployment instructions. It explicitly lists no paper or arXiv identifier. |
| robodojo | Rex-M1 Preview | unresolved | The official adapter README says the paper is unpublished. Referencing Xiaomi-Robotics-1 code does not establish a paper for this model. |
| robodojo | VPP2-Preview | family_report | [Paper / report](https://arxiv.org/abs/2610.10270) |
| robodojo | InternW0-Δ | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.31394) |
| robodojo | Liber-0 Preview | unresolved | The official adapter README marks the paper as pending. |
| robodojo | Liber-0 Lite | unresolved | The official adapter README marks the paper as pending. |
| robodojo | GPT-6-Astra | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | DM0.5 | unresolved | DM0 has a verified report (2602.14974), but no exact DM0.5 report was established. Do not assign the predecessor to this checkpoint. |
| robodojo | ME-Brain-1.0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.24271) |
| robodojo | GalaxeaVLA (G0.5) | exact_model_report | [Paper / report](https://arxiv.org/abs/2608.11739) |
| robodojo | Xiaomi-Robotics-1 | exact_model_report | [Paper / report](https://arxiv.org/abs/2607.15330) |
| robodojo | MachEmbodied-U0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.25627) |
| robodojo | OpenWAM-α | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.07398) |
| robodojo | Meituan-Robotics-0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.08577) |
| robodojo | HWM-CogWAM | unresolved | The official adapter README states that arXiv is not yet public; weights and implementation can be checked. |
| robodojo | Hy-Embodied-0.5-VLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2606.14409) |
| robodojo | KinRT | exact_model_report | [Paper / report](https://arxiv.org/abs/2607.26807) |
| robodojo | SimpleMemVLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.05533) |
| robodojo | Spatial Forcing | exact_model_report | [Paper / report](https://arxiv.org/abs/2510.12276) |
| robodojo | Pi-05 | exact_model_report | [Paper / report](https://arxiv.org/abs/2504.16054) |
| robodojo | InternVLA-A1.5 | exact_model_report | [Paper / report](https://arxiv.org/abs/2607.04988) |
| robodojo | StarVLA-PI_v3 | family_report | [Paper / report](https://arxiv.org/abs/2604.05014) |
| robodojo | VLAct | family_report | [Paper / report](https://arxiv.org/abs/2604.05014) |
| robodojo | X-VLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2510.10274) |
| robodojo | MolmoAct2 | exact_model_report | [Paper / report](https://arxiv.org/abs/2605.02881) |
| robodojo | StarVLA-GR00T | family_report | [Paper / report](https://arxiv.org/abs/2604.05014) |
| robodojo | StarVLA-OFT | family_report | [Paper / report](https://arxiv.org/abs/2604.05014) |
| robodojo | X-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2604.26694) |
| robodojo | Xiaomi-Robotics-0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2602.12684) |
| robodojo | StarVLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2604.05014) |
| robodojo | GigaWorld-Policy-0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2603.17240) |
| robodojo | GalaxeaVLA (G0) | exact_model_report | [Paper / report](https://arxiv.org/abs/2509.00576) |
| robodojo | LingBot-VLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2601.18692) |
| robodojo | EventVLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2606.20092) |
| robodojo | AHA-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2606.09811) |
| robodojo | ABot-M0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2602.11236) |
| robodojo | Fast-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2603.16666) |
| robodojo | Pi-0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2410.24164) |
| robodojo | DeepSeek-Flash | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | GROOT-N1.7 | unresolved | The current official README's Paper link points to GR00T N1 (2503.14734), not a dedicated N1.7 report. |
| robodojo | InternVLA-A1 | exact_model_report | [Paper / report](https://arxiv.org/abs/2601.02456) |
| robodojo | SmolVLA (Single Task) | exact_model_report | [Paper / report](https://arxiv.org/abs/2506.01844) |
| robodojo | LDA-1B | exact_model_report | [Paper / report](https://arxiv.org/abs/2602.12215) |
| robodojo | GPT-5.5 | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | ACT (Single Task) | exact_model_report | [Paper / report](https://arxiv.org/abs/2304.13705) |
| robodojo | GO-1 | exact_model_report | [Paper / report](https://arxiv.org/abs/2503.06669) |
| robodojo | H-RDT | exact_model_report | [Paper / report](https://arxiv.org/abs/2507.23523) |
| robodojo | RDT | exact_model_report | [Paper / report](https://arxiv.org/abs/2410.07864) |
| robodojo | DM0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2602.14974) |
| robodojo | Dexora-1B | exact_model_report | [Paper / report](https://arxiv.org/abs/2605.18722) |
| robodojo | A1 | exact_model_report | [Paper / report](https://arxiv.org/abs/2604.05672) |
| robodojo | Spirit v1.5 | unresolved | The implementation identifies the model family but no exact RoboDojo report is linked. Spirit v1.8 remains separate. |
| robodojo | TinyVLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2409.12514) |
| robodojo | OpenVLA-OFT | exact_model_report | [Paper / report](https://arxiv.org/abs/2502.19645) |
| robodojo | WorldScape-R²SI | model_paper | [Paper / report](https://r2si.worldscape.io/report.pdf) |
| robodojo | HexaShell-Preview | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.23479v2) |
| robodojo | EWAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.39973) |
| robodojo | PyRUA-Lean | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.01939) |
| robodojo | HWM-0 Preview | family_report | [Paper / report](https://arxiv.org/abs/2612.24933) |
| robodojo | Q0-Preview | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | SOLVE | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.34750) |
| robodojo | Agent-as-Policy | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.12541) |
| robodojo | Era0-Preview | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | SenseNova-RoboRSI | unresolved | The earlier technical report uses a different protocol. The board label does not identify the later 9B or 27B variant. Preserve the official exception. |
| robodojo | JoyAI-VL | unresolved | The official adapter README provides no paper. A RoboDojo implementation based on HexaShell is not an independent report. |
| robodojo | Bagel-Robotics-1 | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | SANA-Robot | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.28943) |
| robodojo | Motubrain 2.0 | exact_model_report | [Paper / report](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) |
| robodojo | Mibot-RUA | unresolved | The board records 83.95 progress and 79.33% success excluding Open. The preview repository reports 83.94 and 79.33%. It does not identify an exact report. Preserve the official protocol exception. |
| robodojo | WorldScape Policy 2.5-Preview | unresolved | The public adapter verifies Policy 2 (2607.18840), but not an exact report for Policy 2.5-Preview. |
| robodojo | HexaShell | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.23479v3) |
| robodojo | Era0 | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | BennuFork | exact_model_report | [Paper / report](https://arxiv.org/abs/2612.07080) |
| robodojo | ME_Brain_RSI | unresolved | No original paper or formal report for the exact version has been verified. Retain the official model row as unresolved; marketing material does not substitute for a paper. |
| robodojo | ResWAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.19559) |
| robodojo | PyRUA-REAL | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.06768) |
| robodojo | SLA-Preview | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.08373) |
| robodojo | MWA-Phoenix | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.24938) |
| robotwin | GigaBrain-0.7 | exact_model_report | [Paper / report](https://arxiv.org/abs/2608.15875) |
| robotwin | π0.5 | exact_model_report | [Paper / report](https://arxiv.org/abs/2504.16054) |
| robotwin | X-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2604.26694) |
| robotwin | X-VLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2510.10274) |
| robotwin | Xiaomi Robotics-0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2602.12684) |
| robotwin | EventVLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2606.20092) |
| robotwin | AHA-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2606.09811) |
| robotwin | FastWAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2603.16666) |
| robotwin | Spatial Forcing | exact_model_report | [Paper / report](https://arxiv.org/abs/2510.12276) |
| robotwin | starVLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2604.05014) |
| robotwin | Abot-M0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2602.11236) |
| robotwin | GalaxeaVLA | unresolved | The board does not identify G0 versus G0.5. The upstream project now uses G0.5, which does not establish the identity of an older board checkpoint. |
| robotwin | 4D-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2608.08023) |
| robotwin | OLA-Geo | unresolved | No public paper or official report matching this exact model name was located. |
| robotwin | UniWAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.02054) |
| robotwin | ME-Dex-1.0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.21449) |
| robotwin | WorldScape Policy 2.0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2607.18840) |
| robotwin | PatchWAM | paper_found_checkpoint_pending | [Paper / report](https://arxiv.org/abs/2609.25961) |
| robotwin | Discrete Forcing | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.39526) |
| robotwin | ViGAR | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.02368) |
| robotwin | RDT | exact_model_report | [Paper / report](https://arxiv.org/abs/2410.07864) |
| robotwin | π0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2410.24164) |
| robotwin | ACT | exact_model_report | [Paper / report](https://arxiv.org/abs/2304.13705) |
| robotwin | DP | exact_model_report | [Paper / report](https://arxiv.org/abs/2303.04137) |
| robotwin | DP3 | exact_model_report | [Paper / report](https://arxiv.org/abs/2403.03954) |
| robotwin | CloudRobo-WM-Preview | unresolved | A formal CloudRobo-WM PDF with November 13 in its filename was found, but its correspondence to the Preview checkpoint remains uncertain; the entries stay separate. |
| robotwin | MWA-Phoenix | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.24938) |
| robotwin | PrismWAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.26564) |
| robotwin | PrismWAM* | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.26564) |
| robotwin | WorldLA | unresolved | The adapter states that arXiv is unavailable. Its 20K cached frame anchors are derived supervision, not additional demonstrations; this is not an independently verified public paper. |
| robotwin | GO-3 Nano Preview | unresolved | The adapter cites GE-Act 2.0 (2609.05588) only as a method reference; no evidence establishes it as the formal report for GO-3 Nano Preview. |
| robotwin | EWAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2609.39973) |
| robotwin | PICA-WAM | exact_model_report | [Paper / report](https://arxiv.org/abs/2610.26813) |
| robotwin | SLA | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.08373) |
| robotwin | Awomo-0.6 | unresolved | Only the formal Awomo-0.5 report was located. Its report or results must not be presented as Awomo-0.6; the exact 0.6 report remains unverified. |
| robotwin | CloudRobo-WM | exact_model_report | [Paper / report](https://github.com/Barry-Liang/CloudRobo-WM/blob/main/Cloudrobo_WM_20261113.pdf) |
| robotwin | HumanWAM-Goal | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.06817) |
| robotwin | Motubrain 2.0 | report_link | [Paper / report](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) |
| robotwin | Noe-0-Preview | unresolved | No formal PDF or arXiv paper was located, and the blog does not establish an exact match to the December leaderboard version. Treat this as a research preview awaiting a paper, not formal paper News. |
| libero | LaRA-VLA | model_paper | [Paper / report](https://arxiv.org/abs/2602.01166) |
| libero | FLASH + Triton-π0 | model_paper | [Paper / report](https://arxiv.org/abs/2605.13778) |
| libero | Mixture of Horizons | model_paper | [Paper / report](https://arxiv.org/abs/2511.19433) |
| libero | SaiVLA-0 | model_paper | [Paper / report](https://arxiv.org/abs/2603.08124) |
| libero | Qwen-VLA-Instruct | model_paper | [Paper / report](https://arxiv.org/abs/2605.30280) |
| libero | Behavior Prompting Policy (BPP) | model_paper | [Paper / report](https://arxiv.org/abs/2606.30457) |
| libero | vla-adapter pro | model_paper | [Paper / report](https://arxiv.org/abs/2509.09372) |
| libero | pi0.5(Flow-Noise) | model_paper | [Paper / report](https://arxiv.org/abs/2510.25889) |
| libero | OpenVLA-OFT (RLinf-GRPO) | model_paper | [Paper / report](https://arxiv.org/abs/2510.06710) |
| libero | x-VLA | model_paper | [Paper / report](https://arxiv.org/abs/2510.10274) |
| libero | Flower | model_paper | [Paper / report](https://arxiv.org/abs/2509.04996) |
| libero | Pi0.5 | model_paper | [Paper / report](https://arxiv.org/abs/2504.16054) |
| libero | Pi0 | model_paper | [Paper / report](https://arxiv.org/abs/2410.24164) |
| libero | smolVLA(0.45b) | model_paper | [Paper / report](https://arxiv.org/abs/2506.01844) |
| libero | pi0fast | model_paper | [Paper / report](https://arxiv.org/abs/2501.09747) |
| libero | Octo | model_paper | [Paper / report](https://arxiv.org/abs/2405.12213) |
| libero | VLA-0 | model_paper | [Paper / report](https://arxiv.org/abs/2510.13054) |
| libero | GR00TN1.6 | unresolved | No exact formal paper verified; do not infer company affiliation from community metadata |
| libero | ThinkAct | model_paper | [Paper / report](https://arxiv.org/abs/2507.16815) |
| libero | OpenVLA-OFT | model_paper | [Paper / report](https://arxiv.org/abs/2502.19645) |
| libero | CoT-VLA | model_paper | [Paper / report](https://arxiv.org/abs/2503.22020) |
| libero | 3DWMT-ABC (Full) | unresolved | The repository referenced by the community index returned 404. No exact primary paper or original score table was verified. |
| libero | RotVLA | model_paper | [Paper / report](https://arxiv.org/abs/2605.13403) |
| libero | PredVLA | model_paper | [Paper / report](https://arxiv.org/abs/2608.26673) |
| libero | ImageWAM | model_paper | [Paper / report](https://arxiv.org/abs/2606.19531) |
| libero | SEAL | model_paper | [Paper / report](https://arxiv.org/abs/2510.16281) |
| libero | OAT (L, SigLIP) | model_paper | [Paper / report](https://arxiv.org/abs/2604.03191) |
| libero | CLAP-RF | model_paper | [Paper / report](https://arxiv.org/abs/2601.04061) |
| libero | SimpleVLA-RL (OpenVLA-OFT) | model_paper | [Paper / report](https://arxiv.org/abs/2509.09674) |
| libero | π0-PLD | model_paper | [Paper / report](https://arxiv.org/abs/2511.00091) |
| libero | SV-VLA | model_paper | [Paper / report](https://arxiv.org/abs/2604.02965) |
| libero | FAR (I-JEPA-H) | model_paper | [Paper / report](https://arxiv.org/html/2612.07966#S4.T2) |
| libero | VLD-WAM (DiT-L) | model_paper | [Paper / report](https://arxiv.org/html/2612.07087) |
| libero | VLD-WAM (DiT-L) · LIBERO-Plus | model_paper | [Paper / report](https://arxiv.org/html/2612.07087) |
| robotwin | FAR (DINOv3-H+) | model_paper | [Paper / report](https://arxiv.org/abs/2612.07966) |
| libero | Kairos 3.2 · standard LIBERO | model_paper | [Paper / report](https://arxiv.org/abs/2612.00978) |
| libero | Kairos 3.2 · LIBERO-Plus | model_paper | [Paper / report](https://arxiv.org/abs/2612.00978) |
| libero | Kairos 3.2 + agent · LIBERO-Plus | model_paper | [Paper / report](https://arxiv.org/abs/2612.00978) |
| robotwin | Kairos 3.2 standalone | model_paper | [Paper / report](https://arxiv.org/abs/2612.00978) |
| robotwin | Kairos 3.2 + agent | model_paper | [Paper / report](https://arxiv.org/abs/2612.00978) |
| libero | JAM (0.09B) | model_paper | [Paper / report](https://arxiv.org/abs/2612.10944) |
| robotwin | JAM Base (0.37B) | model_paper | [Paper / report](https://arxiv.org/abs/2612.10944) |
| libero | K9D-v2 · LIBERO-PRO | model_paper | [Paper / report](https://arxiv.org/abs/2612.08663) |
| libero | RAPID-WAM action-only · LIBERO-Plus | model_paper | [Paper / report](https://arxiv.org/abs/2612.08628) |
| robotwin | Hy-Embodied-Apexio-1.0 (m) without generative tier | model_paper | [Paper / report](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) |
| robotwin | Hy-Embodied-Apexio-1.0 (m) with generative tier | model_paper | [Paper / report](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0/blob/main/docs/Hy-Embodied-Apexio-1.0.pdf) |
| robotwin | StateWAM · Clean | model_paper | [Paper / report](https://arxiv.org/abs/2612.11841) |
| robotwin | StateWAM · Random | model_paper | [Paper / report](https://arxiv.org/abs/2612.11841) |
| libero | DuoWAM · LIBERO-Plus | model_paper | [Paper / report](https://arxiv.org/abs/2612.12636) |
| robodojo | WALL-WM-2.0-Preview | unresolved | X Square Robot publishes three WALL-WM 2.0 variants and starting weights for RoboDojo. Neither release identifies the evaluated Preview checkpoint or an exact report. |
| robodojo | RPent-HarnessVLA | family_report | [Paper / report](https://arxiv.org/abs/2607.08448) |
| robodojo | PhysBrain-1.5-VLA-3B | family_report | [Paper / report](https://arxiv.org/abs/2609.14973) |
| robodojo | HERON-WorldRUA | family_report | [Paper / report](https://arxiv.org/abs/2612.29099) |
| robodojo | HyperBrain-RSI | unresolved | The official asterisk flags task-specific tools. The generated board data give 86.13% success and the static chart gives 86.12%. This snapshot uses the generated data. No exact paper verified. |
| robodojo | SOLVE-Base | family_report | [Paper / report](https://arxiv.org/abs/2611.34750) |
| robodojo | ActBridge v1.0 | exact_model_report | [Paper / report](https://arxiv.org/abs/2612.44558) |
| robodojo | KnowinAgent-Uni Lite | exact_model_report | [Paper / report](https://arxiv.org/abs/2612.01893) |
| robodojo | Riemann-RUA | unresolved | The RGB evaluation adapter and 27B weights do not identify a paper. The data file gives 54.34% success and the embedded site snapshot gives 54.33%. Both exclude Open. |
| robodojo | Ghost Bot | family_report | [Paper / report](https://arxiv.org/abs/2612.39739) |
| robodojo | UniWAVE | family_report | [Paper / report](https://arxiv.org/abs/2612.11656) |
| robodojo | SimplEvo | family_report | [Paper / report](https://arxiv.org/abs/2611.11509) |
| robodojo | Galbot-RUA | unresolved | The adapter and research blog describe the agent. No formal paper identifying the exact leaderboard version was verified. |
| robodojo | EffectWAM-Preview | exact_model_report | [Paper / report](https://arxiv.org/abs/2611.32053) |
| robodojo | HWM-0 | family_report | [Paper / report](https://arxiv.org/abs/2612.24933) |
| robodojo | XIAOYU-AtomWAM | unresolved | The Runwu adapter still marks its paper and arXiv identifier as pending. Its name alone cannot identify the XIAOYU submission or establish an exact paper. |
| robodojo | GigaBrain-Harness | unresolved | Four categories excluding Open yield 93.86 progress and 92.48% success. A related GigaBrain report does not identify this harness. |

[Structured results](../data/leaderboard.json) · [Model registry](../data/model-registry.json) · [Official snapshots](../data/leaderboard-sources/) · [Verification audit](../data/benchmark-audit.json)
