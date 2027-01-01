<div align="center">

# Awesome Agentic Robotics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Robot control by frontier coding or agentic models that write code, call perception and skill APIs, and use in-context feedback, instead of a dedicated trained visuomotor policy.**

[![Last commit](https://img.shields.io/github/last-commit/SajjadPSavoji/awesome-agentic-robotics?color=green)](https://github.com/SajjadPSavoji/awesome-agentic-robotics/commits/main)
![Entries](https://img.shields.io/badge/entries-318-blue)
![Updated](https://img.shields.io/badge/updated-daily-orange)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/SajjadPSavoji/awesome-agentic-robotics/blob/main/CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

> **This is a mirror of [awesome-agentic-robotics](https://github.com/SajjadPSavoji/awesome-agentic-robotics).** Same content, rebuilt from the same data. Please star and open pull requests there.

Robot control by frontier coding or agentic models that write code, call perception and skill APIs, and use in-context feedback, instead of a dedicated trained visuomotor policy. It is framed as a paradigm shift from per-task policy learning. The term took off with [Envisioning Agentic Robotics: A New Era of Robotic Systems](https://arxiv.org/abs/2611.18359). This list tracks the papers, code, benchmarks and critiques that follow. It is rebuilt from [`data/entries.json`](https://github.com/SajjadPSavoji/awesome-agentic-robotics/blob/main/data/entries.json).

## 🔥 Recently Added

- **2027-01-01** · [Old Ideas, New Authors: Agent-Tuned Grasp Programs Rival Learned Models](https://arxiv.org/abs/2612.50692) (Agents vs Trained Policies)
- **2027-01-01** · [TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents](https://arxiv.org/abs/2612.50648) (Methods)
- **2027-01-01** · [DexTactile-Harness: Visuotactile In-Context Learning for Dexterous Manipulation](https://arxiv.org/abs/2612.50100) (In-Context Manipulation)
- **2027-01-01** · [Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent](https://arxiv.org/abs/2612.49170) (Methods)
- **2027-01-01** · [DuoRUA: Full-Duplex Human-Robot Interaction While Acting](https://arxiv.org/abs/2612.46803) (Methods)
- **2026-12-31** · [VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code](https://arxiv.org/abs/2612.48731) (Force & Physics Grounding)
- **2026-12-31** · [Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision](https://arxiv.org/abs/2612.48653) (Methods)
- **2026-12-31** · [Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/abs/2612.47935) (Methods)
- **2026-12-31** · [PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation](https://arxiv.org/abs/2612.47921) (Methods)
- **2026-12-31** · [RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks](https://arxiv.org/abs/2612.47917) (Methods)
- **2026-12-31** · [RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations](https://arxiv.org/abs/2612.48582) (In-Context Manipulation)
- **2026-12-30** · [Code-Guided Policy Learning](https://arxiv.org/abs/2612.46251) (Methods)

## Contents

- [🧭 Position & Foundations](#-position--foundations) (13)
- [🛠️ Methods](#-methods) (219)
  - [In-Context Manipulation](#in-context-manipulation) (14)
  - [Force & Physics Grounding](#force--physics-grounding) (17)
- [📏 Benchmarks](#-benchmarks) (47)
- [🌍 Data & Environments](#-data--environments) (27)
- [⚖️ Agents vs Trained Policies](#-agents-vs-trained-policies) (12)
- [Legend](#legend)
- [How This List Is Maintained](#how-this-list-is-maintained)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [Citation](#citation)

## 🧭 Position & Foundations

*Paradigm papers and surveys.*

<details>
<summary><b>13 entries</b></summary>

- **[Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches](https://arxiv.org/abs/2612.01746)**  
  Zurich University of Applied Sciences · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01746)]  
  Classifies 21 agentic robot frameworks along five design dimensions. Eight compare against a VLA on the same tasks, and most report higher success. Eleven use a foundation model to judge step success, but only one reports that judge's accuracy. No two share a benchmark. Proposes a protocol that changes one design dimension at a time.

- **[Agentic Robotics: A Functional Perspective](https://arxiv.org/abs/2611.39572)**  
  Shaoli Hu, Kaichen Zhou, Xuan Qi, Yuhong Zhao, et al. · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39572)]  
  Survey of agentic robotics across four functional aspects: perception and state representation, action interfaces, decision-making and planning, and closed-loop feedback with capability improvement. It reviews benchmarks and reported results on how evaluations measure agentic execution and capability improvement, and outlines research directions.

- **[机器人智能体:原理、仿真与实战](https://github.com/datawhalechina/agentic-robotics)**  
  datawhalechina · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/datawhalechina/agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/datawhalechina/agentic-robotics?style=social)  
  Open tutorial on how LLM agents command robots through tools. The 13 theory chapters cover capability interfaces, orchestration, monitoring and recovery, memory, skills, evaluation, and agent-driven policy training, data collection and simulation. Simulation and real-robot parts are still under construction (Alpha).

- **[RoboAgentLab/awesome-agentic-robotics](https://github.com/RoboAgentLab/awesome-agentic-robotics)**  
  RoboAgentLab · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/RoboAgentLab/awesome-agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/RoboAgentLab/awesome-agentic-robotics?style=social)  
  Curated list of agentic robotics research, benchmarks and open resources. Works are grouped by what the agent does: Act (policy), Build (infrastructure) and Evolve (self-improvement). Accompanies a forthcoming paper on a unified framework and platform.

- **[When the World Is the Test Suite: Agentic Intelligence for the Physical World](https://arxiv.org/abs/2611.22291)**  
  Kaixin Li, Meng Luo, Yanlin Li, Yuchen Tian, et al. · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.22291)] [[Code](https://github.com/PhysicalWorldAgent/Awesome-PhysicalWorldAgent)]  
  83-page survey of coding agents that write, test and repair programs for robots, labs and industrial controllers. It treats the physical world as the test suite and covers programs as policies, policy-learning support, testing and verification, skill libraries, and benchmarks.

- **[YanjieZe/awesome-agentic-robotics](https://github.com/YanjieZe/awesome-agentic-robotics)**  
  YanjieZe · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/YanjieZe/awesome-agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/YanjieZe/awesome-agentic-robotics?style=social)  
  Reading list on how robots plan, act and improve through interaction, organized by research direction: control and agent interfaces, task planning and skill orchestration, skill learning, memory and recovery, navigation, simulation and data, benchmarks and safety, and surveys.

- **[Envisioning Agentic Robotics: A New Era of Robotic Systems](https://arxiv.org/abs/2611.18359)**  
  Grid Robotics, Qingfeng Lan, Duo Li, Siyao Li, et al. · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.18359)] [[Project](https://grid-robotics-official.github.io/agentic-robotics-roadmap)]  
  Position paper defining agentic robotics as a foundation model plus an embodied harness (Embodied System 2). Gives a reference architecture, an evaluation framework measuring model capabilities and closed-loop system performance, and a research roadmap toward sustained autonomy.

- **[Towards Agentic Robots: Model, Data, Environment, and Harness](https://arxiv.org/abs/2610.20442)**  
  Chonghan Qin, Dongming Wu, Kaituo Feng, Jiaxu Wang, et al. · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.20442)] [[Code](https://github.com/chonghanqin/Awesome-Agentic-Robots)]  
  Survey tracing the development from robot policies to agentic systems. Defines the scope of agentic robots and organizes existing research into seventeen categories across four functional domains: Model, Data, Environment and Harness, followed by open challenges.

- **[jiaming-ai/awesome-agentic-robotics](https://github.com/jiaming-ai/awesome-agentic-robotics)**  
  Jiaming Wang, Yuhua Jiang, Zhengcheng Shen, Harold Soh · *GitHub* · 2026-10-07 · `💻 code / results`  
  [[Code](https://github.com/jiaming-ai/awesome-agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/jiaming-ai/awesome-agentic-robotics?style=social)  
  Companion repository for the survey "A Survey of Agentic Robotics: Toward Continual Self-Improvement". Organizes foundation-model agent systems by where the model participates (task orchestration, motion generation, fixed-procedure and agent-directed improvement), with a paper list, benchmarks and open challenges.

- **[Self-Evolving Coding Agents: From Digital Programs to Physical-World Intelligence](https://arxiv.org/abs/2609.35432)**  
  Hongcheng Gao, Jingjing Zhou, Zelin Zheng, Shijia Ge, et al. · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.35432)] [[Code](https://github.com/HexaFuture/PhysicalCoding)] ![GitHub stars](https://img.shields.io/github/stars/HexaFuture/PhysicalCoding?style=social)  
  Proposes Physical Coding, representing task state as code (Code as World) and execution as code (Code as Policy), and builds HexaAnything, a coding agent that calls perception, planning and control tools including VLA/WAM. On RoboCasa365 it improves Composite-Unseen and overall success over the XR-1 VLA.

- **[In-Context Learning for Robots: Methods and Applications](https://arxiv.org/abs/2609.36012)**  
  Haojian Huang, Zexi Li, Junhao Guo, Yehang Zhang, et al. · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.36012)] [[Code](https://github.com/JethroJames/awesome-robots-icl)] [[Project](https://jethrojames.github.io/awesome-robots-icl/)] ![GitHub stars](https://img.shields.io/github/stars/JethroJames/awesome-robots-icl?style=social)  
  Literature review of robot in-context learning organized around four interface families: context-conditioned policies, geometric demonstration transfer, world-model-based control, and skill- and agent-based execution. Links method design to evaluation practice and sets an agenda toward physical recursive self-improvement.

- **[What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery](https://arxiv.org/abs/2609.31760)**  
  Jiaming Wang · *Preprint* · 2026-09-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.31760)]  
  Technical report on an agentic system that diagnoses robot failures, writes skills or installs models and tests changes in simulation, run for 123 rounds on household tasks. Improvements did not add up; bottlenecks were relation-blind perception chains, first-step lock-in of learning, and harness-defined evaluation.

- **[w-xb/awesome-agentic-robotics](https://github.com/w-xb/awesome-agentic-robotics)**  
  w-xb · *GitHub* · 2026-06-19 · `💻 code / results`  
  [[Code](https://github.com/w-xb/awesome-agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/w-xb/awesome-agentic-robotics?style=social)  
  Curated survey of embodied agents covering robotic memory, planning, world models, verification and failure recovery, with a taxonomy based on an Agent-Harness-VLA stack and sections on architectures, self-evolving agents, benchmarks and safety.

</details>

## 🛠️ Methods

*Code-as-policy, in-context and harnessed control.*

<details>
<summary><b>General (188)</b></summary>

- **[TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents](https://arxiv.org/abs/2612.50648)**  
  The Hong Kong Polytechnic University · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50648)]  
  TaskJev is a streaming verifier that scores continued execution, subgoal completion and failure from visual history. It replaces periodic VLM monitoring in a hierarchical robotic agent. It was tested on three simulation benchmarks and reduced VLM calls. On an AgileX Piper arm it gave a 58.3% relative success-rate improvement over periodic VLM monitoring.

- **[Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision](https://arxiv.org/abs/2612.48653)**  
  Jiachen Zeng, Xiaoxiao Long · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48653)] [[Code](https://github.com/giogio444/heuristic-learning)] ![GitHub stars](https://img.shields.io/github/stars/giogio444/heuristic-learning?style=social)  
  A coding agent studies execution traces and encodes feedback in the solver, applied to motion retargeting, robot arm planning, multi-object tracking and camera motion estimation. Adds joint optimization across modules and incremental module replacement, packaged as an agent Skill. A 758-line camera motion solver had 34.25% lower mean absolute trajectory error than WildPose at 6.42 times the speed.

- **[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/abs/2612.47935)**  
  Weifeng Lin, Xuecheng Wu, Ruiqi Yan, Chaojun Ni, et al. · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47935)]  
  Hierarchical robot use agent pairing a frontier VLM with a fast world-action policy (ReflexWAM), plus a learnable two-VLM wrapper and offline co-evolution of harness strategies. On RoboDojo, Reflex-RUA-Turbo reaches 80.1% success and 83.5 progress score, cutting API cost by 86.9% over RoboProbe and 31.9% over HexaShell.

- **[PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation](https://arxiv.org/abs/2612.47921)**  
  Yizhuo Wu, Bingxuan Li, Huan Zhang · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47921)] [[Project](https://premo-motion.github.io/)]  
  Decodes arm trajectories from a frozen VLM's hidden states using PreMo-Tok, a prefix-executable B-spline tokenization, with a lightweight policy refining finer levels. On LIBERO, success rises 8.8 percentage points over the text-generating agent on the same VLM and harness, with 54% less time to success. Real robot: 93.3% across four tasks.

- **[RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks](https://arxiv.org/abs/2612.47917)**  
  Dooyeol Koh, Yeong Sang Park, Jieyeon Woo, Yerin Kim, et al. · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47917)]  
  Hierarchical framework where LLMs/VLMs handle recognition, planning and monitoring over a hybrid skill library (conventional robotics plus VLA/IL/RL policies), guarded by an agentic physical harness. In simulated mobile manipulation it outperforms end-to-end visuomotor policies; on a physical mobile bimanual robot it achieves over 90% success on long-horizon tasks.

- **[Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent](https://arxiv.org/abs/2612.49170)**  
  MolinX Team · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49170)]  
  Neso-Flash is a robot-use agent in which a Thinker agent spawns an Actor subagent for one subtask at a time. It is trained from Neso-27B with hierarchical reinforcement learning. On LIBERO it gives 4.17x higher action throughput than Neso-27B, 79.1% fewer tokens per action and a 2.18x wall-clock speedup on successful episodes.

- **[Code-Guided Policy Learning](https://arxiv.org/abs/2612.46251)**  
  The University of Hong Kong · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46251)] [[Project](https://yutong021.github.io/CGPL)]  
  Coding agents write closed-loop programmatic teachers using privileged simulator states. These teachers supervise RGB policies through on-policy distillation, and agents revise the teacher programs after diagnosing student failures. Reported success is 98.4% on DexJoCo and 94.4% on EmbodiedSWE, with zero-shot sim-to-real transfer on three real manipulation tasks.

- **[Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement](https://arxiv.org/abs/2612.46234)**  
  Hanjiang Hu, Silong Yong, Cheng Yang, Menglei Chai, et al. · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46234)] [[Post](https://persimlabs.ai/blog/announcement/#closing-loop)]  
  LLM coding agents run a loop that alternates safe residual RL in simulation with re-fitting simulator physics to real robot runs. On a bimanual robot with two 20-DoF hands, Turkish March goes from 245 note errors to none. A code-as-policy baseline gets no lower than 38 errors in 22 versions.

- **[DuoRUA: Full-Duplex Human-Robot Interaction While Acting](https://arxiv.org/abs/2612.46803)**  
  Yicheng Shi, Zhe Wu, Shiyuan Dong, Jianrong Cai et al. · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46803)] [[Project](https://wire-byte.github.io/DuoRUA/)]  
  DuoRUA is a full-duplex robot-use agent that turns a request into a list of steps and announces each step before carrying it out, while listening for interruptions. Tested with simulated people in LIBERO and RoboTwin: announcing the next step raises on-time success from 67.8% to 85.8% when the first choice is wrong. When the person changes the step in progress, it raises success from 37.5% to 86.0%.

- **[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)**  
  Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45377)]  
  A 2B VLM robot-use agent writes a Python cell each turn that predicts 2D positions and 3D offsets as arguments to 9 harness primitives. Training data is generated from simulator rollouts by code engines. Across 82 tasks it reaches 90.2% on LIBERO, 58.7% on LIBERO-PRO and 30.1% on RoboDojo (π0.5: 6.9%). It reaches 84.4% on a real Franka arm.

- **[$η_0$-RL Towards General Embodied Intelligence](https://arxiv.org/abs/2612.45317)**  
  OpenETA Team · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45317)] [[Code](https://github.com/OpenMOSS/OpenETA-RL)] [[Project](https://openmoss.ai/OpenETA-RL/)] ![GitHub stars](https://img.shields.io/github/stars/OpenMOSS/OpenETA-RL?style=social)  
  A general robot-use agent trained from Qwen3.8-27B purely through simulation reinforcement learning with verifiable rewards, with no human demonstrations. It uses coding harnesses with trajectory and environment auditing. Multi-simulator success rises from 11.2% to 79.3%. It transfers zero-shot to unseen simulators and physical robots, including a dual-arm platform.

- **[ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents](https://arxiv.org/abs/2612.45193)**  
  Yuanbo Yang, Yulun Wu, Shaoxiong Duan, Quanquan Peng, et al. · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45193)] [[Code](https://github.com/fast-rua/ORA)] [[Project](https://fastrua.ai/ora)] ![GitHub stars](https://img.shields.io/github/stars/fast-rua/ORA?style=social)  
  ORA is an open modular robot-use harness for studying what open-weight models need from a harness and at what action abstraction they act. Open models need calibrated 3D measurements and act best through short programs over tools. An open model solves 40% on RoboDojo, 80% on RoboTwin 2.0 and 88% on LIBERO-Pro, and controls a two-arm robot without training.

- **[RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves](https://arxiv.org/abs/2612.43061)**  
  Yunbei Zhang, Janet Wang, Yue Yang, Peilin Meng, et al. · *Preprint* · 2026-12-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43061)] [[Project](https://RUA-RSI.github.io)]  
  The agent turns first frames into a physics simulation, rehearses the task there and in perturbed copies, and writes a harness of steps, checks and repairs for the real robot. On 640 held-out LIBERO-based scenes, Claude Opus 5.5 rises from 63.3% (program written once) and 67.8% (live agent) to 79.7%, against 72.7% for a fine-tuned π0.5. On a Franka arm it succeeds in 10 of 10 trials.

- **[LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](https://arxiv.org/abs/2612.40549)**  
  Dexmate and National University of Singapore · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.40549)]  
  A coding agent with fixed weights improves a robot program, its tools and its memory through recursive self-improvement. It tests hypotheses on simulated robots under human supervision. Task: two mobile manipulators dress a seated manikin in a T-shirt. It won Phase 1 of ICRA 2027 PhyRC, with the full 50 points on every hidden layout at 0.39 points per second, against 0.16 for the only other team with full points.

- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)**  
  Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, et al. · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41437)] [[Code](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1)] [[Project](https://rua-r1.github.io)] [[Model](https://huggingface.co/RLinf/RUA-R1)]  
  A generalist robot-use agent trained from Qwen3.8-27B by online RL across 13,890 scenarios, seven simulators and ten embodiments, using RUA-Harness and DAGPO. It reaches 80.0% average success across LIBERO, LIBERO-PRO, RoboLab-120 and RoboTwin 2.0 (+60.1 points over the base model). It transfers zero-shot to four physical robot platforms, matching GPT-6 Astra in paired trials.

- **[STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](https://arxiv.org/abs/2612.40330)**  
  Texas A&M University · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.40330)]  
  A staged agentic system for motherboard disassembly on a real robot without simulation. GPT-6.2 Astra writes and recursively revises a library of notes and code routines, and code-based skills come from one human demonstration. Start-pose approach succeeds in 100% on the source board and 64.6% on five unseen boards, using 50% fewer tokens per successful task than direct control.

- **[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306)**  
  Guangyang Wu, Zhibin Qin, Wenting Luan, Xiufeng Song, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.38306)] [[Code](https://github.com/WURO-AI/WorldRUA)] [[Project](https://wuro-ai.github.io/WorldRUA/)] ![GitHub stars](https://img.shields.io/github/stars/WURO-AI/WorldRUA?style=social)  
  A robot-use agent in which an off-the-shelf language-model agent grows a foveated, persistent world model. It rehearses each program there and runs only certified steps on the robot. It succeeds in 90.6% of RoboTwin 2.0 episodes versus 85.0% for the strongest robot-use agent. On a real dual-arm robot it completes 8 of 12 trials versus 5.

- **[AgenDexGrasp: Universal Dexterous Grasping with Agent-Learned Skills](https://arxiv.org/abs/2612.37328)**  
  National University of Singapore · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37328)]  
  A coding agent builds a library of closed-loop code policies for dexterous grasping through iterative code generation and simulation feedback. Geometry-conditioned policies are reported to generalize zero-shot to unseen hands, arms and mounting configurations, with optional few-shot adaptation. The paper includes a comparison with learning-based methods and real-world experiments.

- **[TempoPlan: Programmatic Task Planning with Online Scene Adaptation for Laboratory Robotics](https://arxiv.org/abs/2612.36513)**  
  Zhe Liu, Huanbo Jin, Mingjian Luo, Zhe Wang, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36513)] [[Project](https://github.com/hbhuiyou/TempoPlan)]  
  A high-capability coding agent synthesizes task programs through simulation feedback. The first passing program is frozen, and lower-cost agents execute it on held-out layouts. On 11 tasks across LabUtopia, AutoBio and Pipette, GPT-6-luna (high) and DeepSeek4.1-Flash (high) reach macro-average success of 50.8% and 72.0%.

- **[DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](https://arxiv.org/abs/2612.35449)**  
  Sharpa, Shuai Chen, Yiming Chen, Yiyang Chen, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35449)] [[Project](https://dexwla.github.io)]  
  Two-level architecture: a general VLM for semantic reasoning plus a Dexterous World-Language-Action model for reactive control, linked by an agentic harness with a critic. In a puzzle game with external disturbances it completes 92.1% of puzzles vs 55.6% for a Code as Policy baseline. Real-world platform runs at 25 Hz.

- **[Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514)**  
  Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35514)] [[Project](https://simon-agentic-humanoid.github.io/)]  
  SIMON uses coding agents to write 50 Hz whole-body motion programs, verify them with a physical tracker, diagnose failures and distill skills without weight updates. It solves 98.4% of 1,856 simulated scenes in one session, vs 76.5% for a learned-walking agent. Reaches 48.3% on 40-task HumanoidDojo.

- **[Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds](https://arxiv.org/abs/2612.33800)**  
  Xiaowen Qiu, Qinhong Zhou, Diyi Hu, Keyue Jiang, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.33800)] [[Project](https://umass-embodied-agi.github.io/PRIME/)]  
  PRIME trains an open-weight 27B VLM with multi-turn RL, using binary success rewards, to write and execute Python for robot control across 512 procedural environments. It reaches 1.8-5.6x the base model's zero-shot success on four held-out benchmarks (56.5% on LIBERO). On a real xArm7 it achieves 92% vs 28% for the base model.

- **[HoloAgent-1 Technical Report](https://arxiv.org/abs/2612.35204)**  
  Xiaolin Zhou, Tingyang Xiao, Pengna Li, Jialiang Han, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35204)]  
  Robot-Use Agent framework with shared tools and a harness for navigation and manipulation, with multi-robot coordination. On the 2,100-episode RoboDojo benchmark it raises the five-dimension mean success rate from 41.72% to 51.18% over standalone HWM-0. Reaches 93% on R2R-CE Rand100. Real-world laundry workflow with five robots.

- **[LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811)**  
  Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yusong Hu, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.34811)] [[Code](https://github.com/boss-server-ops/LiveRUA)] [[Model](https://huggingface.co/heart666888/LiveRUA-JoyAI-VL-8B-LoRA)] ![GitHub stars](https://img.shields.io/github/stars/boss-server-ops/LiveRUA?style=social)  
  Asynchronous three-loop framework pairing a frozen planner with a LoRA telemetry monitor and a soft-settle harness, for VLM robot-use agents. On 40 LIBERO-Live tasks it holds 0.0% false-positive rate and reaches 54.2% shift and 55.8% 3D goal-switch success. Real-robot: 100% interrupt success over 90 trials.

- **[TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement](https://arxiv.org/abs/2612.34417)**  
  Jinfan Liu, Pei Liu, Shikun Huang, Yuru Wang, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.34417)]  
  A harness that decomposes tasks into Task, Subtask, Manipulation and Step, and attributes failures to a layer, with search trees reused as experience. On RoboCasa365 with a frozen world action model it reaches 78.7% on the official protocol and 75.6% in unseen kitchens, above the policy alone and other agent harnesses.

- **[InfiniRUA: Asynchronous Context Compaction for Continuous Robot Use](https://arxiv.org/abs/2612.32891)**  
  Yihan Xia, Lele Geng, Zibin Lin, Deen Ma, et al. · *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32891)]  
  A runtime that separates working memory from completed-task history and summarizes older records in the background for a robot-use agent. In ten-hour LIBERO sessions both hierarchical configurations solved 56 of the first 80 matched instances vs 49 for flat ones. It used 13.4% fewer logical tokens per success than Flat APEC.

- **[From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2612.31068)**  
  Beihang University; Beijing Institute for General Artificial Intelligence · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.31068)]  
  Proposes a persistent agent-robot runtime for tool-using robot-use agents, with shared spatial access, proactive coordination and evidence-backed memory. Across three scenes with eight sequential tasks each, completion rises from 91.7% to 99.2%, with responses cut by 62.3%, tokens by 77.9% and travel by 27.5% versus conventional tool use.

- **[AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles](https://arxiv.org/abs/2612.30173)**  
  Wei Wang, Xinchen Yu, Junchen Zhu, Chunze Lin, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.30173)]  
  Real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness and five invariants. System 1 handles live speech and safety stops, System 2 manages the role asynchronously. Foundation models are held fixed across comparisons. Reports stable extended on-robot runs, ablations, and a minimal-pair benchmark for proactive social interaction.

- **[AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning](https://arxiv.org/abs/2612.31345)**  
  S-Lab, Nanyang Technological University; ACE Robotics · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.31345)] [[Code](https://github.com/ruili3/auro-rua)] [[Project](https://auro-rua.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/ruili3/auro-rua?style=social)  
  Robot-use agent built from a VLM with a complementary toolset harness and reflective fine-tuning (ReF²T), which self-trains on mistake-recovery trajectories. Trained in LIBERO simulation, it reaches 80.9% success on all four LIBERO-PRO suites. It generalizes on ManiSkill3 and to real AgileX Piper setups, and runs 5-50× faster than prior methods.

- **[PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/abs/2612.29072)**  
  National University of Singapore · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29072)] [[Code](https://github.com/czg1225/PEAR-Go)] ![GitHub stars](https://img.shields.io/github/stars/czg1225/PEAR-Go?style=social)  
  Post-training method for robot-use agents built on general-purpose reasoning models. It combines Atomic-Task Training, a Thinking Allowance Reward and Action-aware Context Dropping. On LIBERO it cuts training cost by over 80% and inference token cost by 78%, and raises success from 73.4% to 76.5%. On zero-shot RoboLab success rises from 20.4% to 26.8%.

- **[Targeted Reinforcement Learning via Agentic Programmatic Exploration](https://arxiv.org/abs/2612.29497)**  
  Carnegie Mellon University · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29497)]  
  EdgeRunner is an agentic system where an LLM coding agent uses programmatic exploration to build a graph of candidate sub-MDPs. It then generates RL training environments for unresolved gaps and composes the resulting skills. On two simulated tasks, a tabletop arm and a Unitree G1 humanoid, it matches or beats a human expert. Sim-to-real transfer is shown on a loco-manipulation task.

- **[BART: A Berkeley Agentic Robotics Toolkit](https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit)**  
  BerkeleyAutomation · *GitHub* · 2026-12-16 · `💻 code / results`  
  [[Code](https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit)] ![GitHub stars](https://img.shields.io/github/stars/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit?style=social)  
  Toolkit that a coding agent sets up from AGENTS.md. It links modules for real-to-sim (RoboSimStudio), code generation (Graph-as-Policy), self-improvement (ARISE, shown rising from 24.7% to 95.0% over 36 policy versions), data curation, gripper design and benchmarking (VABAR, six task classes).

- **[Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](https://arxiv.org/abs/2612.26639)**  
  Chaser Robotics · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26639)]  
  Represents robot tasks as nested statecharts of pre-compiled parametric code-as-policies built from a shared skill library. Coding agents iterate them offline in a real2sim2real digital twin. On a real mobile manipulator, one program does 240 pick-and-places per hour at a shelf. A 19-subtask table-setting task runs in a kitchen twin.

- **[XR-Harness: Unified Embodiment Primitives for Physical Foundation Models](https://arxiv.org/abs/2612.26417)**  
  X Square Robot · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26417)] [[Code](https://github.com/X-Square-Robot/xr-harness)] [[Project](https://x2robot.com/pages/xr-harness)] ![GitHub stars](https://img.shields.io/github/stars/X-Square-Robot/xr-harness?style=social)  
  Framework with a Robot Agent Protocol exposing embodiment primitives to VLMs and visuomotor policies, plus an asynchronous runtime for multi-rate reasoning, verification and human intervention. On RoboDojo it scores 75.5 with GPT-6-Astra (69.3% success) and 45.9 with DeepSeek-V4.1-Flash-1214 (37.7% success). Tested across simulators and multi-arm hardware.

- **[RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation](https://arxiv.org/abs/2612.24939)**  
  Northwestern University · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24939)]  
  Multi-agent framework that reconstructs observed scenes into physical sandboxes where a robot rehearses a program, predicts the outcome and gets feedback before acting. On eight long-horizon tasks it reaches 75% task success versus 40% for the strongest baseline. On ManiGuard it reaches 68.3% safe success versus 11.7% for the best fine-tuned policy.

- **[AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](https://arxiv.org/abs/2612.22959)**  
  Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22959)]  
  An LLM planner splits a task into atomic actions. Each atom runs on an analytic primitive or a frozen VLA, and an LLM agent is called only to recover from failures. It raises frozen π0.5 by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0. It matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens.

- **[Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs](https://arxiv.org/abs/2612.22954)**  
  Wenxuan Hu, Zhiguo Zeng · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22954)]  
  A planner (System 2) sends object and target identities and offsets to a frozen VLA wrapped in a test-time kinematic re-anchoring layer. On LIBERO-PRO position shifts of 7-28 cm, pi0.5 rises from 335 to 713 of 750 scenes with synthesized views. On an agentic harness's scenes, a two-call harness solves 10 of a step-by-step planner's 17 at a twentieth of its LLM cost.

- **[PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation](https://arxiv.org/abs/2612.22936)**  
  Yuanzhe Ni, Zhangzheng Tu, Yao Mu · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22936)]  
  PRIORA is a robot-use-agent harness around an MLLM. Motion proposals from an action foundation model serve as executable trajectories and as material for the agent's own action reasoning. The agent uses tools and skills to retain, refine or replace proposals. With GPT-6.3 Astra and WALL-OSS 1.0 Lite, PRIORA-Full averages 85.28% across RoboDojo's five capability dimensions.

- **[Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](https://arxiv.org/abs/2612.22791)**  
  Xiaojun Wu, Cehao Yang, Chengjin Xu, Jia Li, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22791)] [[Code](https://github.com/DataArcTech/Bayesian-RUA)] ![GitHub stars](https://img.shields.io/github/stars/DataArcTech/Bayesian-RUA?style=social)  
  A model-agnostic epistemic control layer for robot-use agents. Phase 1 adds depth calibration, failure tracking, Bayesian experimental design and GP-UCB grasp search without training. Phase 2 is optional post-training. Across 1,992 paired simulation episodes on LIBERO-PRO and RoboCasa 365, it raises 27B-RL Hard-Drift success from 45.8% to 79.2%.

- **[Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System](https://arxiv.org/abs/2612.22178)**  
  Peixuan Song, Qingchi Yu, Yezhen Wang, Ruping Chen, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22178)]  
  Skill4Harness is a robot-use-agent system that organizes capabilities into callable skill-specific harnesses, each backed by a dedicated VLA expert. A main agent decomposes the task and invokes the experts. Skill segments collected during rollouts are used to update the experts. It is evaluated in simulation (LIBERO, LIBERO-Plus, RoboDojo) and on real robots.

- **[AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing](https://arxiv.org/abs/2612.23116)**  
  University of California, Berkeley · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23116)]  
  Agentic framework that designs a single-actuator parallel-jaw gripper mechanism and its closed-loop control code from a task description. It uses a harness with 28 parametric mechanisms, CAD components, physics simulation and mechanical verification, and traces failures to causes. In preliminary simulation it completes all six tasks. Stock fingers succeed only on Ethernet cable unplugging, where throughput improves 446%. Finite-element-guided revisions cut peak stress by a median of 91%. A physical robot demo is included.

- **[AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control](https://arxiv.org/abs/2612.20951)**  
  Zixuan Liu, Mingkai Jia, Ziyue Zhu, Lizhi Bi, et al. · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20951)]  
  VLM-based coding agents generate candidate policy scripts, run them on training instances, and revise the code from execution feedback, with web search and collaboration. The frozen closed-loop code policies are tested on held-out instances of five tasks. These are dexterous grasping, bimanual lifting, in-hand manipulation, and two humanoid control tasks. Some tasks are also tested on real robots.

- **[RTGR: Request, Teach, Ground, and Reuse for Agentic Robot Skill Learning through Kinesthetic Teaching](https://arxiv.org/abs/2612.20904)**  
  Wonjun Jo, Yohan Park, Nam Hyeon-Woo, In So Kweon, et al. · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20904)] [[Project](https://rtgr-robot.github.io/)]  
  An agentic framework in which a coding agent requests kinesthetic teaching for failed task segments after repeated planning refusals. It converts the measured robot motion into callable skill functions that are validated and stored for reuse. Real-world experiments show improved task success under physical constraints and reuse across novel placements and objects.

- **[Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks](https://arxiv.org/abs/2612.20497)**  
  Lei Zhang · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20497)]  
  A training-free robot-use-agent harness that runs four navigation behaviors on one frozen VLM (DeepSeek-V4.1-Flash) over an MCP tool server and a persistent scene atlas. Zero-shot, it reaches 63.0% SR / 40.2 SPL on R2R-CE OpenNav-100 and 58.0% SR / 24.8 SPL on 100 MP3D ObjectNav episodes under a custom subset protocol.

- **[DemoEvo: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills](https://arxiv.org/abs/2612.19550)**  
  Xin Chen, Bohang He, Tianyu Huang, Zipeng Ye, et al. · *Preprint* · 2026-12-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.19550)]  
  Initializes a robot program from one teleoperated demonstration in a reconstructed simulator. A coding agent revises it across layouts, first with ground-truth poses and then RGB-D. The vision-only program succeeds on 96% of held-out letter layouts. Distilled skills raise an online agent's success from 25% to 70%.

- **[Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668)**  
  Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, et al. · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.18668)]  
  Agentic robot harness with a three-system architecture: a reasoning agent (S2), a heterogeneous skill library (S1) and a real-time controller (S0). A dual-loop mechanism refines task strategies (Harness RSI) and the underlying models (Policy RSI). Evaluated on RoboDojo, RoboColiseum, DexJoCo and a UBTECH humanoid.

- **[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](https://arxiv.org/abs/2612.18627)**  
  Yixian Zhang, Yi Nie, Zuojun Li, Huanming Zhang, et al. · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.18627)]  
  Studies the agent-robot interface between a VLM and robot hardware and identifies a Minimal-Complete interface. Lento 1.0 is an open-weight robot-use agent trained by closed-loop SFT on 6.6k simulated trajectories. It reaches 0.89s network-excluded real-world latency, over 10x faster than GPT-6 Astra, on eight simulation benchmarks and three physical robots.

- **[Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice](https://arxiv.org/abs/2612.18043)**  
  Zhiling Chen, Jingzhan Ge, Guanxiang Jing, Ruimin Chen, et al. · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.18043)]  
  RePract is a real-to-sim-to-real framework. Independent coding agents refine recovery programs from simulated failure states, and a practice generator adapts using deployment failures. It reaches 71.7% sim-to-sim success across six assembly tasks versus 52.3% for the strongest baseline. Real robots: 8/10 on Gear Mesh Insertion, 10/10 on Dual-Shaft Cover Assembly.

- **[From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072)**  
  Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang et al. · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17072)] [[Project](https://robot-opensauce.github.io/)]  
  OpenSauce separates platform-agnostic task skills, which coding agents distill, from platform-bound environment MCPs. It is tested across eight simulation platforms and two real embodiments. Skills raise mean test success from 30.0% to 89.4% sim-to-real and from 30.0% to 94.4% real-to-real. Cross-platform success is 100%, against at most 61.3% for VLA and world action models.

- **[CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies](https://arxiv.org/abs/2612.16912)**  
  The University of Sydney · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16912)] [[Project](https://123qwedsa123.github.io/CodeScaff/)]  
  Programs written by a coding agent act as temporary scaffolds for an RL teacher. The teacher imitates a program action only when the critic predicts a higher return, and a visuomotor student is then distilled from it. Across ten simulated tasks under physical randomization, teachers reach 95.9% mean success, against 21.9% for the original programs. The students are deployed zero-shot on a mobile bimanual robot.

- **[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)**  
  DAGroup, Peking University; NVIDIA; Magenta Labs, Impossible Inc. · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17172)] [[Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/)]  
  Residual Contextual Reasoning replaces standalone reasoning with line-level annotations on executable code actions. It is used to train an open 27B robot-use agent in simulation with distillation and RL. The agent uses 18-45x fewer tokens than a reasoning agent of the same size, at about 1 s per turn. It reaches 57.1% on RoboTwin 2.0, 3.8x the strongest VLA or world action model, and runs zero-shot on a dual-arm Franka.

- **[FleetClaw: An LLM-integrated coordination layer to increase operator situational awareness for heterogeneous robotic fleets with multimodal data sources](https://arxiv.org/abs/2612.16809)**  
  Rabea Rogge, Ahmed Abdelgayed, Erik Liu, Markus Fossdal et al. · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16809)]  
  A two-layer architecture. A coordination layer merges vehicle states and sensor data into one fleet representation. A retrieval-augmented layer of LLM agents proposes missions and checks them with signal temporal logic verification. It was evaluated in a two-week ocean field campaign in Frohavet, Norway, with six vehicles of three types.

- **[Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners](https://arxiv.org/abs/2612.14682)**  
  NTU, ACE Robotics, CUHK · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14682)]  
  PACE gives a coding agent three embodied priors as executable tools: manipulation phase structure, counterfactual probes and paired verification. The agent guides continual fine-tuning of a π0.5 policy on four LIBERO-Spatial tasks. A replay rule derived from the diagnosis learns the new task while keeping 53 of 68 old-task episodes that naive fine-tuning forgets.

- **[MobileRUA: An Agent Framework for Household Mobile Manipulation](https://arxiv.org/abs/2612.14377)**  
  Zetian Song, Yijin Wang, Qize Yu, Yue Chen, et al. · *Preprint* · 2026-12-09 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.14377)] [[Code](https://github.com/kaname-madoka18/MobileRUA)] [[Project](https://kaname-madoka18.github.io/mobilerua-page/)] ![GitHub stars](https://img.shields.io/github/stars/kaname-madoka18/MobileRUA?style=social)  
  A robot-use agent framework that combines reachability-mask spatial prompts, offline language task priors, an online TSDF map, and goal-level and motion-level primitives. Without per-task training it reaches a 0.5485 Q-score and 42.00% success on 100 BEHAVIOR-1K tasks, against 0.4572 and 26.00% for RoboHarness V2, and averages 70.5 on 37 RobotAgentBench tasks.

- **[RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding](https://arxiv.org/abs/2612.15093)**  
  University of Illinois Urbana-Champaign · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15093)] [[Project](https://robolive-latent2target.github.io)]  
  Latent2Target uses a lightweight probe on a frozen VLM's attention maps to read continuous action targets, running 17 times faster than decoded boxes. RoboLive has the VLM compose motion blocks, run by a multi-rate harness with 20 Hz control. On LIBERO-PRO without pausing the simulator, it succeeds 6 times faster than the strongest robot-use agent baseline. It transfers zero-shot to a real robot.

- **[OmniSyntax: Code as a Unified Multimodal Representation for Agents](https://arxiv.org/abs/2612.15424)**  
  Yuanhao Ban, Hengguang Zhou, Jiaqi Feng, Xiaohuan Pei, et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15424)] [[Project](https://banyuanhao.github.io/OmniSyntax-Page/)]  
  Training-free framework where a coding agent writes and revises programs that reconstruct images, video, audio, 3D scans and robot scenes. A solver agent reads these programs to answer questions or control a robot. Introduces the OmniRead benchmark. For GPT-6-Astra, beats the original context by 16.7 points on image-robot-state fusion.

- **[Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](https://arxiv.org/abs/2612.15470)**  
  Xvyuan Liu, Honglin Zhang, Zhiheng Zheng, Zhaolu Wang, et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15470)]  
  Trains a Qwen3.8-27B base model with the SPARK RL framework on binary simulation rewards, with zero demonstrations, to compile live RGB views into executable 6-DoF motion chunks. Reaches 75.0% on LIBERO versus 74.4% for PEAR, using 3.1k H100 GPU-hours. Scores 72.5% zero-shot on LIBERO-Plus.

- **[Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents](https://arxiv.org/abs/2612.13193)**  
  Yunze Liu, Jing Wang, Jin Cao, Haonan Ge, et al. · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.13193)] [[Code](https://github.com/robota-ai/robota)] [[Project](https://robota-ai.github.io/robota-rsi/)] ![GitHub stars](https://img.shields.io/github/stars/robota-ai/robota?style=social)  
  Coding agents revise harness instructions and executable tools from execution feedback with fixed model weights, through pre-training, consolidation and post-training. On 34 RoboDojo configurations, Robota-Harness raises Opus 5.5 success from 9.1% to 49.4%. Includes real dual-arm transfer.

- **[Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448)**  
  Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, et al. · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12448)]  
  A three-layer harness (ROS 2 devices, asyncio execution, skills) with Code-as-Policy and Code-as-Skill self-improvement. On RoboDojo, zero-shot success is 77.4%, rising to 79.8% with Code-as-Skill; on RoboCasa, Code-as-Skill raises 41% to 82%. Also tested on a bimanual robot.

- **[Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](https://arxiv.org/abs/2612.12633)**  
  Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding, et al. · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12633)]  
  Building on HexaShell, a code-writing planner coordinates geometric tools and a local VLA policy, with a visual monitor gating handoffs. Across 50 RoboCasa tasks with 30 episodes each, success is 85.60% with adapted skills and 66.13% without task-specific notes.

- **[Agentic Progress Estimation for Robotic Tasks](https://arxiv.org/abs/2612.13848)**  
  Minha Lee, Jonghoon Lee, Byungwoo Jeon, Seong Hyeon Park, et al. · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.13848)]  
  Three VLM agents track gripper motion, object states and physical contact. Their evidence is fused into a structured progress state covering when a failure happened, why, and where to resume. On RoboCasa365 APE improves diagnosis F1 by up to 28.5 points over the strongest baseline. It also gives a 70% relative success-rate gain for a robot foundation model without any training.

- **[CARIO: Coding Agents for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2612.10357)**  
  Honglei Jin, Haoyang Yu, Wenshuo Chen, Haozhe Jia, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.10357)] [[Project](https://www.dstarai.com/cario/)]  
  A general-purpose coding agent with robot tools acts as the high-level closed-loop policy, without demonstrations or robot-specific training. Mean task progress is 0.681 on 50 BEHAVIOR episodes versus 0.520 for a baseline coding agent. Also run on a real wheeled dual-arm robot.

- **[RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](https://arxiv.org/abs/2612.11103)**  
  Dongzhan Zhou, Xinchi Zhou, Ming Yang, Gang Wu, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11103)]  
  Pairs a simulated 3D-stacked accelerator with a stateless robot tool layer. On DeepSeek-V4.1-Flash, the tool layer raises RoboDojo success from 11.1% to 29.4%. Inference time per successful RoboDojo task falls from about 160 minutes to under 3 minutes (56.4x speedup).

- **[R$^2$SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents](https://arxiv.org/abs/2612.11024)**  
  Honglin Zhang, Xvyuan Liu, Zhaolu Wang, Wentao Jiang, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11024)]  
  A Recursion Agent reviews episode records and edits the instructions, Python tools and settings of a robot agent, with model weights fixed. On RoboDojo, Score rises from 56.69 to 70.85 and the final system reaches 63.13% success; eight held-out tasks reach 60.00%.

- **[SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control](https://arxiv.org/abs/2612.09664)**  
  Sichuan University, Meituan · *Preprint* · 2026-12-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.09664)] [[Project](https://chongyang-99.github.io/SparseToBody/)]  
  A multimodal agent plans keypoint curves and finger synergies in a domain-specific language, executed by frozen sparse whole-body controllers in MuJoCo, with physics checks and iterative repair. Reports 52/52 on single-robot mobile and dexterous manipulation across four humanoids.

- **[Mixed-Initiative Hierarchical Robot Control with Procedural Memory](https://arxiv.org/abs/2612.08595)**  
  Yinpei Dai, Jean Mercat, Isabella Huang, Shanmuga Harikumar, et al. · *Preprint* · 2026-12-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.08595)]  
  MIRA coordinates a VLM, a progress-predicting VLA and procedural memory. On RoboCasa365 it reaches 45.5% success versus 16.9% for released π0.5. Using the frozen VLA inside an agentic coding harness reaches 87.9%, delegating 71.4% of control steps to the policy.

- **[CADRE: Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning](https://github.com/huiyang0613/CADRE)**  
  Hunan University; National University of Singapore · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/huiyang0613/CADRE)] [[Project](https://huiyang0613.github.io/CADRE-page/)] ![GitHub stars](https://img.shields.io/github/stars/huiyang0613/CADRE?style=social)  
  LLM agents (Claude Code or Codex CLI) build RL curricula, diagnose stalled stages and repair rewards while physical milestones stay fixed. Tested on Isaac Lab, over 4,096 held-out states averaged across three runs. Stack Two Cubes reaches 92.0%, Insert-Drawer 98.1% and Insert-Microwave 97.6%. CurricuLLM and HARBOR score 0.0 on all three.

- **[Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252)**  
  Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen, Uksang Yoo et al. · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.06252)]  
  Coding agents write the privileged code that generates demonstrations, then train policies, analyze failures and refine the code. They find data flaws such as long pauses and ambiguous strategies. Across 25 tasks on nine benchmarks, average success on eleven single tasks rises from 34.5% to 98.0%. Policies range from BC-RNN to SmolVLA and π0.5. Some transfer zero-shot to real robots.

- **[ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](https://arxiv.org/abs/2612.05833)**  
  Georgia Institute of Technology · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.05833)] [[Project](https://dnjsxor999.github.io/Agentic-Motion-Adaptation/)]  
  A language agent picks motions from a library. A non-generative VLM decision model edits each motion to fit the scene, re-edits it as the scene changes, and asks the agent to rethink only when no edit fits. It uses onboard RGB-D and no task-specific training. It succeeds in 80.7% of episodes on 15 simulated tasks, versus at most 36.7% for two agentic baselines. Also demonstrated on a real humanoid.

- **[Fast-RUA: Post-Training a Real-Time Robot-Use Agent](https://arxiv.org/abs/2612.06021)**  
  RobotEra RUA Team · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.06021)]  
  A Qwen-based robot-use agent calls 3D perception tools. It is trained with SFT on concise expert traces, then RL in simulation, and makes tool calls in under one second. On LIBERO it reaches 88.76% after 30 RL updates (about 10 hours), above GPT-6 Astra's 80.6%. On held-out RoboLab, zero-shot success rises from 42.1% after SFT to 50.8%.

- **[Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution](https://arxiv.org/abs/2612.06597)**  
  KAIST · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.06597)]  
  Combines VLM task planning, symbolic plan validation, primitive actions and a unified recovery model for planning and execution failures. Reports 87.0% overall accuracy at 0.025 s per sample on a 100-sample recovery evaluation. Validated on a real mobile manipulator across three tasks, including multi-floor delivery.

- **[ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952)**  
  CSIRO Technology; The University of Adelaide; The University of Queensland · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.02952)]  
  Framework in which an MLLM planner builds a semi-formal task graph at run time and acts only through a tool interface. Background reflexes driven by a fast decision model and an OS-style interrupt hierarchy halt, preempt or redirect the robot in code. New reflexes come from one sentence without training. Shown with the Razmo sensor head on a Unitree G1 humanoid.

- **[ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation](https://arxiv.org/abs/2612.02981)**  
  Purdue University; Cisco Systems · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.02981)]  
  Verify-before-commit harness in which stateless VLM planners act through typed semantic primitives, with programmatic state tracking, visual gates and whole-body IK. Zero-shot, it raises R2R-CE navigation success from 48.0% to 63.0% over a matched-backbone tool-calling agent. On five OmniGibson tasks it raises mean q-score from 26.6% to 67.3% over the 2025 BEHAVIOR Challenge winner.

- **[HenryLiu0405/robo-pi](https://sleek-shrine-z3v7.here.now/)**  
  HenryLiu0405 · *GitHub* · 2026-12-01 · `💻 code / results`  
  [[Post](https://sleek-shrine-z3v7.here.now/)] [[Code](https://github.com/HenryLiu0405/robo-pi)] ![GitHub stars](https://img.shields.io/github/stars/HenryLiu0405/robo-pi?style=social)  
  Runs a Pi agent on Embodied First Exam simulator tasks with a persistent Python tool, 35 bundled Skills and registrable Tools such as VLA, WAM, VLN or RL policies. On 79 matched tasks, Gemini used 43-68% as many input tokens per attempt as three coding harnesses. Robo-Pi had 67 successes in 237 attempts and Codex 66 in 237.

- **[GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290)**  
  Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov, Aleksei Staroverov et al. · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.02290)] [[Code](https://github.com/CognitiveAISystems/GigaEvo-Robotics)] [[Project](https://gigaevo-robotics.github.io)] ![GitHub stars](https://img.shields.io/github/stars/CognitiveAISystems/GigaEvo-Robotics?style=social)  
  An agentic evolutionary framework that combines coding agents, rollout-driven program refinement and quality-diversity search to evolve robot controllers, then distills them into a persistent skill library. Reports a mean Q-score of 0.689 on 14 BEHAVIOR-1K tasks, 98.36% success on 90 MIKASA-Robo-VLA tasks and 99.63% on RoboMME Original.

- **[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://arxiv.org/abs/2612.02557)**  
  Kehan Li, Kun Xiang, Zesen Cheng, Pengchong Qiao, et al. · *Preprint* · 2026-12-01 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.02557)] [[Code](https://github.com/molinx-ai/Neso)] ![GitHub stars](https://img.shields.io/github/stars/molinx-ai/Neso?style=social)  
  Open-weight 4B and 27B LLM robot-use agents that issue end-effector commands. They are trained by RL in simulation without demonstrations, using a tree curriculum, progress rewards and context annealing. On LIBERO-Spatial, Neso-27B rises from 0.2% to 70.6% success and Neso-4B reaches 71.6%. They succeed in 12 of 40 trials on four unseen real-robot tasks.

- **[Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846)**  
  Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41846)]  
  A coding agent builds the harness a VLM deploys, training a visuomotor skill and a visual localizer for stages the VLM cannot control or perceive. On eight fine-grained RoboDojo tasks, average success rises to 69.0% from 38.5%. On a real dual-arm robot it outperforms a VLA trained on 100 demonstrations per task on both insertion tasks.

- **[LabApprentice: Towards Harness-Level Recursive Self-Improvement for Wetlab Robotics](https://arxiv.org/abs/2611.40568)**  
  Guoyue Xu, Mengzhao Jia, Yu Zhou, Qiang Jiang, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40568)]  
  A coding agent improves a wetlab robotics harness without robot demonstrations or weight changes, accumulating tools, skills and bench measurements in a skill store. On a Kinova Gen3 arm over five tasks, agent-and-robot time fell 22-59% from first to last run. Empty-store controls took 1.6-3.5x as long on pouring and splitting.

- **[WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697)**  
  Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41697)]  
  An agentic orchestrator with an evolving harness of experience memory, reusable skills, world-model planning and active perception, updated between deployment rounds without weight updates. On a physical Unitree G1 humanoid it reaches 90% mean success across five whole-body loco-manipulation tasks, outperforming VLA, WAM and agentic baselines.

- **[Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware](https://arxiv.org/abs/2611.39816)**  
  Tongji University · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39816)]  
  HardwareRSI lets a closed-loop manipulation agent redesign its own mechanisms and sensors from execution feedback. On HardwareRSI-Bench, with 30 attempts per task, it completes 33 of 36 simulated tasks, 3 with original hardware and 30 after redesign. On a physical robot it designs gripper sleeves to lift a box.

- **[ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video](https://arxiv.org/abs/2611.39194)**  
  Junli Ren, Kaixiang Yao, Junfeng Long, Tao Huang, et al. · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39194)] [[Project](https://atlas-humanoid.github.io)]  
  An agentic harness edits human motion for humanoid loco-manipulation from one human video and one prompt, with no VLA or WAM training. Online correction raises real floor-pick success from 25% to 63%. On three SIMPLE whole-body pick tasks it succeeds in 29, 28 and 30 of 30 episodes, competitive with policies fine-tuned on 100 demonstrations per task.

- **[InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://github.com/InSync-robotics/InSync)**  
  UC Berkeley · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/InSync-robotics/InSync)] ![GitHub stars](https://img.shields.io/github/stars/InSync-robotics/InSync?style=social)  
  Trains a VLM System 2 planner with reinforcement learning. During training only, a rule-based world-state verifier checks each command against the world state before and after execution and penalizes inconsistencies. Evaluated on EB-ALFRED, zero-shot on EB-Habitat, RoboLab-120 and LIBERO-PRO, with task success and planning-inconsistency metrics.

- **[Structuring Robotic Harnesses Through Adversarial and Collaborative Play](https://arxiv.org/abs/2611.37676)**  
  Hanjun Yoo, Kelvin Li, Kian Hosseinkhani, Kaito Suzuki, et al. · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37676)] [[Code](https://github.com/rally-robot/rally)] [[Project](https://rally-robot.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/rally-robot/rally?style=social)  
  RALLY: a second agent (Alice) reads a harness's code policy and proposes environment variations or related tasks for refinement. Refined on LIBERO, adversarial Alice raises zero-shot success for ASPIRE (+19.9%), RHO (+15.0%) and GaP (+13.7%). Collaborative Alice gives 62.8% on the suite's other tasks versus 11.7% without. Simulation-refined policies succeed in 92.5% of real-robot trials.

- **[RoboVerify: A Self-Verification Framework for Agentic Robotics](https://github.com/yzliu84/RoboVerify)**  
  Stanford University, NVIDIA · *Preprint* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/yzliu84/RoboVerify)] ![GitHub stars](https://img.shields.io/github/stars/yzliu84/RoboVerify?style=social)  
  When a VLA policy fails at a manipulation task, an LLM agent takes over. It samples K candidate actions per round, and the same model, in a fresh context, picks one using a geometric check table computed in code and pooled perception measurements. Training-free, with no separate verifier model. Evaluated on RoboDojo; releases the TakeOver-520 benchmark.

- **[RoboVerify: A Self-Verification Harness for Agentic Robotics](https://github.com/roboverify/roboverify)**  
  Stanford University, NVIDIA · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/roboverify/roboverify)] ![GitHub stars](https://img.shields.io/github/stars/roboverify/roboverify?style=social)  
  Training-free harness in which an LLM agent takes over when a VLA policy fails at manipulation. Each round it samples K candidate actions; the same model, in a fresh context, picks one using geometric checks computed in code and pooled perception measurements. Comes with the TakeOver-520 benchmark.

- **[Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery](https://arxiv.org/abs/2611.33560)**  
  Wenfang Sun, Jianghao Deng, Wenzhe Yin, Yingjun Du, et al. · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33560)] [[Code](https://github.com/lmsdss/Skeptic)] [[Project](https://wenfangsun.cn/Skeptic/)] ![GitHub stars](https://img.shields.io/github/stars/lmsdss/Skeptic?style=social)  
  Training-free protocol for robot skill discovery. It diagnoses failures from measured action outcomes. It admits a skill only if its program meets a development-success threshold and an independent verifier reproduces the repair. On 80 LIBERO-Pro tasks, held-out success rose from 63.4% to 78.3% with the same frozen model and revision budget.

- **[LEAP: Lean as Policy for Verifiable Robot Control](https://arxiv.org/abs/2611.36564)**  
  Weichen Fan, Kairui Hu, Haiwen Diao, Siyuan Hu, et al. · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.36564)] [[Code](https://github.com/WeichenFan/LEAP)] [[Project](https://lean-as-policy.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/WeichenFan/LEAP?style=social)  
  A language-model agent writes a task's feasible action set as a Lean 4 action family over a shared library of physical laws. An objective selects one action, which is checked with interval arithmetic and optionally the Lean kernel before execution. LEAP-Harness is validated on RoboDojo, RoboCasa365 and LIBERO-Pro.

- **[SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation](https://arxiv.org/abs/2611.33915)**  
  Nanyang Technological University; Microsoft Research; National University of Singapore · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33915)] [[Code](https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation)] [[Project](https://zeyangguan.github.io/SEEK-Agentic-Robot-Manipulation/)] ![GitHub stars](https://img.shields.io/github/stars/ZeyangGuan/SEEK-Agentic-Robot-Manipulation?style=social)  
  Agentic framework with a Self-Evolving Programmatic Policy and a Persistent Action-Effect Bank that keeps the model fixed. On RoboDojo, ten attempts raise average task score from 27.0 to 54.4 and success from 19.7% to 48.0% across 42 tasks. On 34 tasks with GPT-6.2 Astra it reaches 80.1 versus 49.6 for direct acting, with 77.6% fewer model requests.

- **[RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution](https://arxiv.org/abs/2611.34675)**  
  Chenzhi Liu, Jiehong Lin, Wei Huang, Xuzhao Huang, et al. · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.34675)] [[Code](https://github.com/kaiknower/RoboEvo2)] [[Project](https://kaiknower.github.io/RoboEvo2/)] ![GitHub stars](https://img.shields.io/github/stars/kaiknower/RoboEvo2?style=social)  
  Recursive co-evolution where a coding agent searches Code, Code+ICL and Code+Policy routes and consolidates verified skills, routing and memory, then verified trajectories train the policy via Counterfactual Preference Distillation. On LIBERO-PRO, standalone success rises from 11.0% to 84.1% and hybrid from 30.4% to 90.5%. Hybrid success is 95.0% on Unitree G1-D.

- **[RegHarness: Regulating What Code-as-Policy Agents Keep from Steps to Skills](https://arxiv.org/abs/2611.33739)**  
  Shengming Liu, Yunyi Gao, Xinyi Wang, Jianyong Sun, et al. · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33739)]  
  Two-level harness for the RATs agent team: run-time governance with a verifier and LLM auditor, plus between-run refinement of skills, primitives and rules by a coding agent. With one low-cost model it reaches 87.8% (158/180) on paired LIBERO-PRO trials versus 39.4% for RATs, and 72.0% on MolmoSpaces, without a VLA policy or demonstrations.

- **[RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments](https://arxiv.org/abs/2611.31894)**  
  Zheng Sun, Zhuo Li, Zhihao Li, Hengyi Sim, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31894)]  
  Reconstructs a world and a frozen success criterion from one real demonstration, then has an LLM coding agent evolve task graphs and skill code, deployed with zero runtime LLM calls. On 8 tasks, 97% average success on unseen layouts in simulation versus 27% zero-shot code, 31% per-task pi0.5 and 50% Diffusion Policy; 80% of 280 real trials on 4 robots.

- **[Atomic Policy: Composing Atomic Manipulation Skills with Agentic Reasoning](https://arxiv.org/abs/2611.32813)**  
  Kaidi Zhang, Pengyuan Guo, Zhengtong Xu, Caiyi Zhang, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32813)] [[Project](https://aaronzkd.github.io/atomic-policy/)]  
  A VLM estimates symbolic state and goal and a PDDL solver builds a skill plan. An agentic harness steers each learned skill through language, visual pointing or both, verifies outcomes and replans. Evaluated in simulation, including generalist policies on MolmoSpaces, and on a real robot for long-horizon manipulation.

- **[RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation](https://arxiv.org/abs/2611.32016)**  
  Liyang Li, Mingyu Liu, Xiaoman Li, Zhiyue Zhao, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32016)] [[Code](https://github.com/aim-uofa/RoboHarness-RL)] [[Project](https://aim-uofa.github.io/RoboHarness-RL/)] ![GitHub stars](https://img.shields.io/github/stars/aim-uofa/RoboHarness-RL?style=social)  
  Agentic RL framework improving VLM manipulation through tool calls, using supervised fine-tuning then multi-turn RL with task-outcome rewards and a LiteHarness with hierarchical memory. With Qwen3.5-9B, success rises from 31.2% to 44.0% on RoboTwin 2.0 and from 57.8% to 73.3% on LIBERO-Pro.

- **[Next-Manip: On-Demand Agent-Policy Collaboration for Robotic Manipulation](https://arxiv.org/abs/2611.32533)**  
  Jiayi Liu, Ke Ye, Jiaming Zhou, Yufei Huang, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32533)]  
  Framework combining a multimodal agent with a learned policy, using an Agent Invocation Controller (a lightweight classifier) to allocate control and Task Dynamics Context built from in-context examples. Evaluated on two simulation benchmarks and real-world experiments, reporting state-of-the-art performance with reduced agent inference cost.

- **[jackbjed/agentic-robotics](https://github.com/jackbjed/agentic-robotics)**  
  jackbjed · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/jackbjed/agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/jackbjed/agentic-robotics?style=social)  
  Research system in which a headless Claude Code session revises robot skill programs through budgeted simulated practice. The setting is a MuJoCo twin of a Franka Panda table. Milestone 1 reproduces the original clutter-pick skill with identical verdicts on 300/300 test episodes, at 0.950 success. Planned comparisons cover simulator fidelity and direct VLM control versus VLM planning with skills.

- **[Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997)**  
  Xinxin Liu, Anh Dao, Wenrui Bao, Rafid Ahmed, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.30997)]  
  Introduces Robo-MOPD, which trains one student planner on closed-loop simulation rollouts under token-level supervision from frozen specialists. It is compared with weight merging, off-policy SFT and multi-domain online RL. A 9B planner reaches 72.9% on LIBERO-PRO and 44.8% on RoboCasa365 (58.9% average).

- **[ACAP: Asynchronous Coding Agents for Efficient Robot Control](https://arxiv.org/abs/2611.31205)**  
  Zexin He, Rui Li, Yushi Lan, Chengkai Jin, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31205)] [[Project](https://projects.zxhezexin.com/acap)]  
  Organizes one robot as a team of persistent coding agents, each controlling a group such as an arm or torso, coordinated by a hyper-agent. Across 72 real-world rollouts in 25 task/platform settings, it reduces task-balanced time cost by 28.2% versus a single-agent Direct Policy. Releases a real-world rollout dataset.

- **[Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201)**  
  S-Lab, Nanyang Technological University · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31201)] [[Code](https://github.com/DravenALG/Embo-Harness)] [[Project](https://dravenalg.github.io/projects/Embo-Harness/)] ![GitHub stars](https://img.shields.io/github/stars/DravenALG/Embo-Harness?style=social)  
  Studies four components of the robotic agentic loop (prompting, planning, action execution, tool use) and distills six findings into a recipe. On RoboLab-120 it achieves 83.3% success, 26.2 percentage points above the strongest reported baseline, and succeeds in 15 of 20 zero-shot real-world trials.

- **[EvoMisty: Building, Optimizing, and Evolving Capabilities on a Social Robot](https://arxiv.org/abs/2611.31341)**  
  Xiao Wang, Lu Dong, Ifeoma Nwogu, Srirangaraj Setlur, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31341)] [[Project](https://wangxiaoshawn.github.io/projects/evomisty/index.html)]  
  Plugin-based framework where coding agents build a control program from documentation, verify capabilities on a physical Misty II robot, optimize task programs against user metrics and distill reusable skills. Claude Code and Codex construct 109 and 107 verified capabilities and complete all 28 AutoMisty tasks plus seven additional tasks.

- **[Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation](https://arxiv.org/abs/2611.27689)**  
  Zhejiang University · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27689)]  
  Dual-agent framework in which an Actor controls the robot through a control interface and a Reflector turns execution evidence into reusable guidance, with hierarchical memory and no parameter updates. Success rates are 82.4%, 76.7% and 94.4% on RoboTwin 2.0, RoboSPA and RMBench, and 96.7% on three real-world tasks.

- **[Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance](https://arxiv.org/abs/2611.27182)**  
  Sunli Chen, Yun Zong, Qinhong Zhou, Xiaowen Qiu, et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27182)]  
  TRIP is a training-free harness in which the agent writes stateful Python tripwires that run alongside a VLA or world action model and return control when fired. On RoboHD (168 RoboCasa365 scenes), safety rises from 61.3% to 81.3% versus a turn-based harness, with task success 38.7% vs. 31.0%. Real-robot tests included.

- **[InteractVLA: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation](https://openreview.net/forum?id=ytXuX6Zm6J)**  
  LingwuPro · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Paper](https://openreview.net/forum?id=ytXuX6Zm6J)] [[Code](https://github.com/LingwuPro/InteractVLA)] [[Project](https://lingwupro.github.io/InteractVLA/)] ![GitHub stars](https://img.shields.io/github/stars/LingwuPro/InteractVLA?style=social)  
  Turns a frozen VLA policy into a tool for an agent. The agent specifies an end-effector target, and test-time geometric guidance steers the policy in its native action space. The agent inspects the resulting action chunk, then revises or executes it. Code includes PyTorch and JAX backends. Evaluated on LIBERO-Plus against standalone VLAs and agent baselines.

- **[DailyBrick: Language-Guided Synthesis of Brick Assembly Instructions](https://arxiv.org/abs/2611.22132)**  
  East China Normal University; Shanghai Jiaotong University · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.22132)] [[Project](https://SpatialAgent.github.io/DailyBrick/)]  
  Multi-stage agentic system that has LLMs write programs building LEGO models from user requests. A versioned construction SDK compiles decisions into operations, and a Meta-Reviewer agent replays and verifies the output and routes failures to repairs. Reports better results than recent agentic systems and demonstrates robot assembly from the instructions.

- **[jasgcode/e_repl](https://github.com/jasgcode/e_repl)**  
  jasgcode · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/jasgcode/e_repl)] ![GitHub stars](https://img.shields.io/github/stars/jasgcode/e_repl?style=social)  
  Framework for studying language-model agents that control robots. The agent's only action is running Python cells against tools in a persistent namespace. It records each run with its recipe. It separates refuse() from give_up(), grades claimed success with a world grader, supports multi-agent runs, and audits loop judges on held-out rounds.

- **[google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin)**  
  google-deepmind · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/google-deepmind/robotics-antigravity-plugin)] ![GitHub stars](https://img.shields.io/github/stars/google-deepmind/robotics-antigravity-plugin?style=social)  
  Skills for agentic robotics workflows across simulation and real robots, with Google Antigravity. The agent writes the controller, tests it in MuJoCo and runs the same code on a real arm; examples include a cookie-sorting conveyor with an I2RT YAM Pro arm.

- **[Training Reasoning Models in Simulation to Natively Use Real Robots](https://arxiv.org/abs/2611.18562)**  
  Jiaming Tang, Zhuoyang Zhang, Junxian Guo, Fangzhou Zhao, et al. · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.18562)]  
  Trains an open-weight 27B reasoning model with robot-use reinforcement learning (PEAR engine) in simulation, without demonstrations or a harness; it outputs end-effector poses. LIBERO success rises from 1.6% to 74.4%; 60% of real dual-arm trials succeed versus none for the base model. On LIBERO-Pro, π0.5 reaches 0.75% on new tasks versus 57.4%.

- **[ACE-CaP-0: Real-World Code-as-Policies in the Era of Experience](https://arxiv.org/abs/2611.16872)**  
  ACE-CaP Team, Changxu Wei, Yunpeng Qing, Guozheng Ma, et al. · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16872)] [[Project](https://acerobotics2025.github.io/ACE-CaP/)]  
  Studies human guidance and simulation as aids for coding agents developing real-world code policies. The ACE-CaP-0 recipe uses Demonstrations on Request and Simulation on Demand. Across eight real-world manipulation tasks, frozen programs reach 92.1% success (221/240 trials) with execution times of 0.97 to 2.27 minutes.

- **[Flip Anything with Agentic Robotics Self-Learning](https://arxiv.org/abs/2611.11941)**  
  UC Berkeley · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11941)] [[Project](https://berkeleyautomation.github.io/flipanything/)]  
  A coding agent develops and refines object-flipping strategies through iterative learning in physics simulation across diverse geometries. Progressive skill acquisition raises task success from 24.7% to 95.0%; the resulting graph-based code enables multi-stage flipping on physical bimanual robots.

- **[ReSkill: Selective Self-Improvement for Robot Manipulation](https://arxiv.org/abs/2611.10510)**  
  Zheng Sun, Zhihao Li, Zhuo Li, Wenrui Liu, et al. · *Preprint* · 2026-11-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.10510)]  
  A coding agent builds an object-centric task graph and uses node-level execution records to revise stage organization and skills, adopting changes only after paired evaluation; the agent is not used at run time. Average success on ten RoboDojo tasks rises from 30.0% to 86.2%; real robots succeed in 62 of 80 trials.

- **[A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics](https://arxiv.org/abs/2611.09030)**  
  Kaiyuan Chen, Xinyue Zhu, Shuangyu Xie, Uksang Yoo, et al. · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09030)]  
  Simulation study of coding agents that implement and improve robot policies, spanning nine manipulation tasks, 631 experiment configurations and 28K rollouts, varying model capability, skill priors, feedback structure and curriculum. Finds the bottleneck is often interpreting information into the right policy update.

- **[PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World](https://arxiv.org/abs/2611.06768)**  
  Qiang Wang, Jianxin Bi, Shulong Jiang, Ruiyang Si, et al. · *Preprint* · 2026-11-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.06768)]  
  Framework in which coding agents retain interaction experience as persistent memory and reusable executable skills, improving through real-world exploration and code refinement; deployed programs run without an online agent. Averages 91.1% success over eight real-world tasks and 84.4% on 42 RoboDojo tasks.

- **[Do Agentic Policies Need to Look at Every Step? Geometric Abstraction for Reasoning and Action](https://arxiv.org/abs/2611.05058)**  
  Yihang Liu, Yiming Chen, Mingzhe Zheng · *CoRL 2026 Workshop on Agentic Robotics* · 2026-11-03 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2611.05058)] [[Project](https://geometric-abstraction.github.io)]  
  Provides language models a 3D geometric abstraction of typed symbolic references grounded from calibrated RGB-D, returning compact textual checkpoints with metric residuals after each action. Reasoning over text and symbols improves multi-step manipulation completion while reducing repeated multimodal queries.

- **[FEIJOA: Task-Driven Grounding and Execution for Mobile Manipulation](https://arxiv.org/abs/2611.04080)**  
  Aditya Agarwal, William Shen, Sahit Chintalapudi, Lucy Cai, et al. · *Preprint* · 2026-11-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.04080)] [[Project](https://williamshen-nz.github.io/feijoa/)]  
  A language-model agent grounds instructions at test time by querying a tool over a posed RGB-D scan, with an embodiment-aware harness checking skill preconditions and verifying effects. It resolves 94.2% of 103 grounding queries versus 68.0% for the best prebuilt representation; 35 of 50 real Spot trials succeed.

- **[Serving Agentic Robot Fleets: Workload Characterization, KV-Cache Thrashing, and Admission Control](https://arxiv.org/abs/2611.01404)**  
  Sida He · *Preprint* · 2026-11-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.01404)]  
  Characterizes 80 LIBERO-PRO episodes from GPT-6-Astra, RPent and pi0.5 on H800 GPUs. Brain contexts reach 215k tokens; raising concurrency from 20 to 32 robots cuts throughput from about 2.4 to 0.6 requests/s, and a static active-episode cap restores 2.24-2.25 requests/s.

- **[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)**  
  Jiarui Yuan, Yuxin Zuo, Xiaoyu Huang, Wenbo Zhang, et al. · *Preprint* · 2026-11-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.01560)] [[Code](https://github.com/Open-RUA/uni-robot-agent)] ![GitHub stars](https://img.shields.io/github/stars/Open-RUA/uni-robot-agent?style=social)  
  uni-robot-agent is a unified harness for open-weight robot-use agents that supports further training. Without privileged inputs, out-of-the-box Qwen3.8-Flash-Next scores 31.39 on RoboDojo, above the published GPT-6 Astra-RoboProbe result of 28.97, and is competitive on 19 real tasks.

- **[WorldSketch: Sketching World Models for Zero-Shot Mobile Manipulation](https://arxiv.org/abs/2611.00513)**  
  Jiaming Wang · *Preprint* · 2026-10-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.00513)]  
  A VLM agent queries perception tools to build and visually validate a minimal kinematic world model, then a geometric planner optimizes contact and whole-body motion. Zero-shot success is 91% on RoboCasa, 97% on LIBERO-PRO and 76% on R2R-CE; on LIBERO-PRO it exceeds CaP-X by 82 percentage points.

- **[Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation](https://arxiv.org/abs/2611.01112)**  
  Chengcheng Wang, Yuheng Shi, Siyu Xu, Yutong Wang, et al. · *Preprint* · 2026-10-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.01112)] [[Code](https://github.com/lose4578/Auriga)] [[Project](https://auriga.stelledge.com/)] ![GitHub stars](https://img.shields.io/github/stars/lose4578/Auriga?style=social)  
  Harness with task belief, visual trajectory preview and stage-tolerance verification, acting through tool calls or synthesized Python. Ranks first on the RoboDojo leaderboard at 57.7% success, more than double the reference harness, and reaches 73.2% on RoboCasa365, up to 23.1% above VLA-assisted agents on composite tasks.

- **[RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory](https://arxiv.org/abs/2610.42141)**  
  Stanford University · *Preprint* · 2026-10-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.42141)] [[Code](https://github.com/roboarchitect-ai/RoboArchitect)] [[Project](https://roboarchitect-ai.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/roboarchitect-ai/RoboArchitect?style=social)  
  A coding model observes rollouts, diagnoses failures and iteratively revises the agent harness around a frozen robot policy, with no weight updates. Average success rises from 9.7% to 43.3% on unseen scenes and from 12.7% to 40.2% on unseen tasks; the harness also evolves persistent memory.

- **[LOGIV: Graph-Verified Execution with Causal Local Repair for Long-Horizon Robot Tasks](https://arxiv.org/abs/2610.40016)**  
  Enqiao Lu, Yuxiang Xie, Xingrui Yu, Yuyang Wang, et al. · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40016)]  
  Compiles a validated plan into a task graph with condition-support edges, checks them during execution and repairs locally after failures, above existing VLA and WAM policies without trainable components. On 20 dual-arm tasks it improves mean success by 10.67 and 15.33 points; real-robot successes rise from 12/30 to 17/30.

- **[CaPtain: A Pipeline for Post-Training Code-as-Policy Robot Agents](https://arxiv.org/abs/2610.40799)**  
  Yijia Fan, Xilin He, Yilei Jiang, Dongming Wu, et al. · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40799)] [[Code](https://github.com/waltstephen/CaPtain)] ![GitHub stars](https://img.shields.io/github/stars/waltstephen/CaPtain?style=social)  
  Post-training pipeline turning a small open VLM into a code-as-policy agent: SFT on GPT-6 Astra trajectories, then multi-turn RL with a physical critic reading privileged simulator state. Qwen3.5-4B goes from 0% zero-shot to 73.8% on held-out LIBERO; 78.5% on LIBERO-PRO.

- **[ELEVATE: Agentic Controller Acquisition from Task Failure for Quadrupedal Manipulation](https://arxiv.org/abs/2610.38388)**  
  Shiqi Liu, Radu Corcodel, Ding Zhao · *Preprint* · 2026-10-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.38388)] [[Project](https://agentic-quad-elevate.github.io/public/)]  
  When task-program refinement fails persistently, a coding agent formulates and refines a reinforcement-learning problem to acquire missing whole-body controllers, adds them to a library and retries. On five tasks beyond the initial controller's workspace, mean success is 98.4%-100%; real rack retrieval succeeds 18/20.

- **[Program-Level Adversarial Co-Adaptive Self-Play for Robotic Security](https://arxiv.org/abs/2610.36143)**  
  Leo Benaharon, Chi Zhang, Wei Zheng, Weifan Zhang, et al. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.36143)]  
  Coding agents generate attacks and defenses as executable programs from tested opponent code and mission feedback, without fine-tuning. Two eight-generation case studies, autonomous driving and humanoid locomotion, show local task recovery but do not establish sustained robustness.

- **[RoboDuo: Attempt, Check and Atomic Recovery through Code for Vision-Language-Action Models](https://arxiv.org/abs/2610.34108)**  
  Jie Wang, Bo Zhang, Renzhi Lu, Jianyu Chen · *Preprint* · 2026-10-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.34108)]  
  A coding agent writes a program that lets a full-task VLA attempt the task, checks completion and, on failure, calls an atomic VLA for the remaining steps, without updating the frozen VLA. Improves X-VLA and π0.5 on LIBERO and LIBERO-PRO and recovers failed real-robot rollouts.

- **[ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation](https://arxiv.org/abs/2610.34370)**  
  Nuo Chen, Shizeng Zhang, Yujie Yang, Jinghong Wang, et al. · *Preprint* · 2026-10-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.34370)]  
  Interleaved reasoning-and-acting harness orchestrating perception, navigation, manipulation and locomotion tools, with keyframe thinking for error recovery. In real-world long-horizon legged loco-manipulation tasks it reaches 77% success, versus 37.1% for the strongest plan-then-act baseline.

- **[ReSight: Task-Driven Self-Improving Memory for Embodied Agents](https://arxiv.org/abs/2610.33487)**  
  Lirong Che, Yang Chen, Yimeng Su, Daqi Liu, et al. · *Preprint* · 2026-10-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.33487)]  
  An execution agent and a coding agent share a spatiotemporal memory; Explore-Distill-Mount converts exploration solutions into reusable memory builders, query tools and skills. Mean position error on OC-NaVQA falls from 33.10 m to 24.72 m and FindingDory success rises from 38.3% to 63.8%.

- **[MOTIO: Agentic Skill Engineering for Reality-Grounded Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.33446)**  
  SpatialtemporalAI · *Preprint* · 2026-10-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.33446)] [[Project](https://iiiiqiiii.github.io/motio/)]  
  An agent turns human-action videos, 3D assets, motion references and reusable skills into executable humanoid loco-manipulation programs, refined with physics execution and human validation, without teleoperation. Across 33 first approvals the median request-to-approval duration is 2.80 hours; skills also supervise one shared policy on 18 simulated tasks.

- **[FastHarness: Experience-Driven Review Scheduling for Vision-Language-Action Policies](https://arxiv.org/abs/2610.31427)**  
  Tao Lin, Yuxin Du, Haoxiao Wang, Zile Zhong, et al. · *Preprint* · 2026-10-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.31427)] [[Code](https://github.com/FastHarness/fast-harness)] ![GitHub stars](https://img.shields.io/github/stars/FastHarness/fast-harness?style=social)  
  Execution harness that schedules GPT-6 Astra supervision of a frozen π0.5 policy using stage memory, with a separate recovery path. Across four simulated tasks, reviewer token use falls 57.2% on average, and mean success rises from 80% for GPT-as-Policy to 97.19%.

- **[Agentic World Action Models](https://arxiv.org/abs/2610.30136)**  
  Zhuoyang Liu, Dantong Niu, Botong Zhang, Boning Shao, et al. · *Preprint* · 2026-10-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.30136)] [[Project](https://agentic-wam.github.io/)]  
  AW-0 jointly models code, future video and robot actions in a mixture-of-transformers, where a code expert generates parameterized skill routines. An automated pipeline labels trajectories with programs and builds skill libraries. Evaluated on RoboTwin 2.0 and physical bimanual tasks, improving over VLA and WAM baselines.

- **[From VLM Planners to Robotic Agents: Self-Evolving Harnesses for History-Dependent Manipulation](https://arxiv.org/abs/2610.29560)**  
  Tingwen Du, Haoyu Guo, Hanxue Zhang, Xuanxu Wang, et al. · *Preprint* · 2026-10-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.29560)] [[Code](https://github.com/StevenKKXS/SERA)] ![GitHub stars](https://img.shields.io/github/stars/StevenKKXS/SERA?style=social)  
  SERA organizes a high-level VLM as a robotic agent through an editable harness over a fixed VLA executor; self-evolution proposes and evaluates harness revisions from rollouts. On RoboMME it achieves 51.38% overall success with autonomous selection versus 44.38% without self-evolution.

- **[Cracking Mobile Manipulation: From Failure Diagnosis to Agentic Robot System](https://github.com/PKU-VaLuE-Lab/Cracking-Mobile-Manipulation)**  
  PKU-VaLuE-Lab · *GitHub* · 2026-10-21 · `💻 code / results`  
  [[Code](https://github.com/PKU-VaLuE-Lab/Cracking-Mobile-Manipulation)] ![GitHub stars](https://img.shields.io/github/stars/PKU-VaLuE-Lab/Cracking-Mobile-Manipulation?style=social)  
  Failure diagnosis of long-horizon mobile manipulation on RoboCasa365. A pretrained subtask VLA reaches 80% on atomic tasks, while an agentic system built on it succeeds on 19%. Adding in-context planning guidance, visual memory and geometric adjustment raises success from 19.0% to 47.0%. Code not yet released.

- **[AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics](https://arxiv.org/abs/2610.28589)**  
  Xinxin Liu, Bingxin Xu, Wenrui Bao, Ming Li, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.28589)] [[Code](https://github.com/xinxinliu-ai/AgenticRoboRL)] ![GitHub stars](https://img.shields.io/github/stars/xinxinliu-ai/AgenticRoboRL?style=social)  
  Post-trains robot planners with supervised fine-tuning and multi-turn reinforcement learning, using harness-specific adapters for VLA skill invocation and control-code generation. On LIBERO-PRO a 9B planner rises from 18.1% to 71.0% without external memory, versus 72.1% for Codex (GPT-5.5) with memory.

- **[Refuse the Harm, Complete the Task via Graph-of-Rules Planning for LLM-Enabled Robots](https://arxiv.org/abs/2610.24603)**  
  Ali Taheri, Alireza Taban, Qizhou Wang, Wanhua Li · *Preprint* · 2026-10-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.24603)]  
  RuleGraph is a five-agent Graph-of-Rules planner that refuses the harmful part of a compound instruction while completing the legitimate part, verifying candidate plans against grounded safety rules. Attack success rate is 0% on both benchmarks; task success is 98.57% on RoboGuard and 84.54% on long-horizon compound instructions.

- **[InstAgent: A Recursively Self-Improving Agent Operating System for Heterogeneous Robot Collaboration](https://arxiv.org/abs/2610.23098)**  
  Haoyang Luo, Junhao Qin, Jingyan Cao, Yi Huang, et al. · *Preprint* · 2026-10-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.23098)]  
  Agent operating system organizing team behaviors as agentic behavior trees, updated from execution feedback and reused in later tasks, with a shared multimodal spatio-temporal memory for planning and handoff validation. Tested on 20 real-world multi-robot tasks with three high-level models, with gains in success and efficiency.

- **[Spatial Memory by Agents, for Agents](https://arxiv.org/abs/2610.22736)**  
  Qianwei Wang, Ce Zhang, Zhanpeng Luo, Pengpeng Su, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22736)]  
  A Designer Agent writes and revises code for spatial memory construction and retrieval under a fixed budget, using feedback from a fixed Query Agent. Across three searches, Codex / GPT-6 Astra averages 44.23 on a five-track score versus 29.32 for ReMEmbR, a 50.9% relative improvement.

- **[Scaling Online Exploration for Robot Agents](https://arxiv.org/abs/2610.22496)**  
  Runhan Huang, Xiangcheng Zhang, Haoyu Chen, Yitong Li, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22496)] [[Project](https://robot-agent-exploration.com/)]  
  RAX lets a general-purpose coding agent explore online and compile verified decision sequences into modular programs, without action demonstrations or hand-engineered primitives, across single-arm, bimanual, dexterous, mobile and humanoid robots. In simulation it outperforms top baseline models by +37.4% on average.

- **[ChunkAct: Action Chunking for Agentic Robotics](https://arxiv.org/abs/2610.18874)**  
  Bingxin Xu, Wenrui Bao, Xinxin Liu, Jiawei Zhou, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18874)]  
  Compiles agent memory into chunks of chained primitives launched by one LLM call that return control only on failure, so LLM computation scales with decisions rather than primitives. On LIBERO-Pro it improves success by 5.0 points over the prior state of the art with 2.9x fewer LLM calls and 4.4x fewer input tokens.

- **[EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence](https://arxiv.org/abs/2610.18867)**  
  Wenyi Li, Yizhe Chi, Youjie Zheng, Chunyu Liu, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18867)]  
  A coding agent distills physical feedback into reusable code Skills and diagnostic Lessons, acquired on one scene per task and frozen for agents on unseen scenes, without weight updates. On RoboDojo-Sim it averages score 44.48 and 37.82% success, above all officially verified results.

- **[Let the Mind Conceive, Let the Hand Achieve: Following Multimodal Instructions for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2610.18352)**  
  Youpeng Wen, Gang Wang, Tianyu Huang, Weiwei Zhang, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18352)] [[Code](https://github.com/youpengwen/Orchestra)] ![GitHub stars](https://img.shields.io/github/stars/youpengwen/Orchestra?style=social)  
  Orchestra is an agent harness that decomposes multimodal instructions into ordered subtasks, tracks completed steps and object locations in a shared context, with a progress evaluator deciding when to advance. Achieves 68.22% mean success across nine RMBench tasks, 26.22 points above Mem-0, and introduces RMBench-Compose.

- **[Declarative Reactive Robot Behaviors from Imperative Language Models](https://arxiv.org/abs/2610.17083)**  
  Vincent Berenz, Tasha Kim, Bernhard Schölkopf · *RO-MAN 2026* · 2026-10-12 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2610.17083)]  
  With a reusable set of programming guidelines, an LLM coding agent generates correct programs in the reactive scripting language Playful from under-specified natural-language behavior descriptions, designing both Python sensing and acting modules and the declarative script, starting from the generic ROS API.

- **[Look Before You Move: Agent-Interface-Aligned Supervision for Open-World Mobile Manipulation](https://arxiv.org/abs/2610.15572)**  
  Ronghe Qiu, Teli Ma, Jiaming Zhou, Zeying Gong, et al. · *CoRL 2026* · 2026-10-11 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2610.15572)] [[Project](https://connerqiu.github.io/look-before-you-move/)]  
  AIDA collects demonstrations by having a teacher select and execute actions through the deployed VLM agent's skill interface, with spatial reasoning supervision and a shared harness. AIDA-OWMM reaches 71.76% full-task success on 170 held-out episodes and 38% end-to-end on a real mobile robot.

- **[EndoRSI: Physical-Evidence-Driven Recursive Improvement of Endoscopic Robot Policies](https://arxiv.org/abs/2610.13376)**  
  Chi Kit Ng, Yidong Zhang, Tianchun Wu, Siu Hing Lui, et al. · *Preprint* · 2026-10-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.13376)]  
  A human-governed system in which the EndoForge coding agent iteratively develops endoscopic robot policies from physical experiment evidence, inside a safety-constrained runtime. Insertion success rises from 2/21 in the first generation to 17/21 in the fourth; the frozen policy was best among autonomous policies on six ex-vivo specimens.

- **[Fly-by-Code: Embodied Coding Agents for Aerial Manipulation with Active Visual and Physical Feedback](https://arxiv.org/abs/2610.12549)**  
  Jaewoo Lee, Jeongyeon Seo, Sihyun Cho, Gyeongrak Choe, et al. · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.12549)] [[Project](https://fly-by-code.github.io/)]  
  Active Feedback lets a coding agent synthesize diagnostic programs in simulation to view unseen outcomes or probe failure causes during aerial manipulation. Across six simulated tasks, false completion declarations fall from 25 to 5 and success rises from 31.7% to 75%; programs run on a physical aerial manipulator.

- **[Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement](https://arxiv.org/abs/2610.12369)**  
  Kairui Hu, Siyuan Hu, Fangzhou Hong, Zhaoxi Chen, et al. · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.12369)]  
  Code-Only-as-Policy (COAP): code tracks robot, environment and task state from images and proprioception and makes every decision, with no VLM or VLA at test time; coding agents develop the shared library. On RoboDojo's 42 bimanual tasks the library reaches 70.24% success.

- **[RoboAware: Learning to Coordinate Embodied Skills from Counterfactual Outcomes](https://arxiv.org/abs/2610.11480)**  
  Bohan Zhou, Xingbei Chen, Emily Huang, Weilin Ruan, et al. · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.11480)]  
  Learns a state-conditioned coordinator, trained on counterfactual outcomes from state-locked branching, that picks which policy family a frozen coding agent should use next. Reaches 77.0% overall success on 100 tasks, outperforming code-as-policy and VLA-harness baselines on RoboSuite, LIBERO-Pro and RoboTwin.

- **[Gamma: Grounded Multi-Agent Memory with Mechanical Audit for Memory-Intensive Manipulation](https://arxiv.org/abs/2610.12793)**  
  Yudong Liu, Yueqian Lin, Zijia Tang, Yuxi Zheng, et al. · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.12793)]  
  Two-agent memory system with a SAM-3 detector, a VLM writer building an append-only text bank, and a VLM reasoner emitting grounded subgoals, wrapped in a propose-verify harness. With the VLA policy fixed, it recovers a large fraction of the oracle ceiling on a sixteen-task memory suite.

- **[SuperNav: An Agentic Navigation System for Any Task in Any Scene](https://arxiv.org/abs/2610.12126)**  
  Jinkai Zhang, Jingyi Xu, Yuanhong Yu, Jiarui Guo, et al. · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.12126)] [[Code](https://github.com/zju3dv/SuperNav)] [[Project](https://zju3dv.github.io/SuperNav/)] ![GitHub stars](https://img.shields.io/github/stars/zju3dv/SuperNav?style=social)  
  Equips a pretrained MLLM with an agent harness of navigation skills, agent-oriented tools and context management, without navigation-specific fine-tuning, using a visual-point interface to specify destinations. Outperforms four baselines on instance-level, multi-object and demand-driven tasks, with a real quadruped deployment.

- **[Agentic RSR: Real-to-Sim-to-Real through Scene Reconstruction and Execution-Grounded Robot Policies](https://arxiv.org/abs/2610.10479)**  
  Yihan Li, Yating Feng, Shengjiu Sun, Jianing Chen, et al. · *Preprint* · 2026-10-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.10479)]  
  An agent reconstructs a workspace in MuJoCo from video with visual feedback; a coding agent then develops an executable policy and accumulated experience that transfer to the real robot. Across 18 scenes on two robots, real-robot task success reaches 80% of simulation task success.

- **[iAm.md: Robot Skill Self-Assessment through Agentic Introspection for Unknown Open-Vocabulary Domains](https://arxiv.org/abs/2610.10962)**  
  Vincenzo Guarino, Emanuele Musumeci, Vincenzo Suriani, Daniele Nardi · *AIRO 2026* · 2026-10-07 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2610.10962)] [[Project](https://yurimachine.github.io/iAm.md/)]  
  iAm.md is a Markdown standard and generation framework anchoring code-generating robot agents in deployment evidence, combining open-vocabulary detections and segmentation into persistent object records for agentic introspection. Studied on a simulated TIAGo with navigation-and-manipulation tasks for skill self-assessment and task generalization.

- **[NavGPT-3: Harnessing Context in a Hierarchical Navigation Runtime](https://arxiv.org/abs/2610.10787)**  
  Gengze Zhou, Yicong Hong, Jiazhao Zhang, Xunyi Zhao, et al. · *Preprint* · 2026-10-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.10787)] [[Code](https://github.com/metacognitionai/NavGPT-3)] [[Project](https://metacognitionai.github.io/NavGPT3/)] ![GitHub stars](https://img.shields.io/github/stars/metacognitionai/NavGPT-3?style=social)  
  A harness connects a language-model agent to the NavGPT VLA action policy through an OS-like runtime that schedules reasoning, acting and monitoring threads. The full system reaches 81.51 SR on R2R-CE and 90.43 SR on RxR-CE, matching human followers at 1 min 22 s per episode.

- **[Co-Evolving Robot Orchestrators and Policies through Deployment](https://arxiv.org/abs/2610.09228)**  
  Xilun Zhang, Maggie Wang, Erik Bauer, Hong-Xing Yu, et al. · *Preprint* · 2026-10-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.09228)]  
  Robo-COP co-evolves a VLM orchestrator and a VLA policy during deployment: it curates skill demonstrations from its own runs, fine-tunes the policy and adopts it only after verified improvement. Across ten RoboLab tasks, held-out success rises from 64.8% to 73.8%; on three real tasks from 38.3% to 50.0%.

- **[Toward Evidence-Driven Human-Agent-Robot Teaming for Earth-Independent Anomaly Triage](https://arxiv.org/abs/2610.08933)**  
  Ignacio G Lopez-Francos, Alexis Gallagher, Samira Shalal · *Preprint* · 2026-10-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.08933)]  
  Architecture where agentic AI acts as a stateful coordinator over bounded services, with typed interfaces separating dialogue from robot command and safety-critical control. A triage state manager, crew-facing embodied agent and mobile robot form a closed evidence loop, shown in a hardware-in-the-loop prototype.

- **[PhysEvo: Astra Can Act, Let It](https://arxiv.org/abs/2610.08995)**  
  Wenqing Tian, Zeyu Zhang, Zhaocheng Liu, Fengwei Liu, et al. · *Preprint* · 2026-10-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.08995)]  
  A task agent runs robot tasks while a meta-agent diagnoses failures from trajectories and revises tools and skills, with no weight updates. Across 42 RoboDojo tasks on held-out layouts it reaches 62.00% success versus 47.17% for RoboDawn's one-shot Astra agent; real AgileX PiPER reaches 84.00% over 25 trials.

- **[EMHO: EMbodied Agent Harness Optimization via Experience Traces](https://arxiv.org/abs/2610.08432)**  
  Hyun Jung Lee, Jungtaek Kim, Jongwon Jeong, Tae-Eui Kam, et al. · *Preprint* · 2026-10-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.08432)]  
  Keeps the embodied model frozen and iteratively revises its harness, covering progress monitoring, vision-tool use, grounding and failure handling, by analyzing execution traces; EMHO-Merge combines revisions for a shared harness across subtasks. Improves task success on EmbodiedBench navigation and manipulation for Qwen 9B and 27B.

- **[OntoPlan: An Ontology-Grounded Scene Representation and Agentic Framework for Scalable Robot Task Planning](https://arxiv.org/abs/2610.07649)**  
  Hyeongwoo Nam, Woongje Cho, Juwon Kim, Jongeun Choi · *NeurIPS 2026* · 2026-10-06 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2610.07649)] ![GitHub stars](https://img.shields.io/github/stars/namhyeongwoo/OntoPlan?style=social)  
  An ontology-grounded scene representation and agentic framework that interprets instructions, selectively retrieves task-relevant information, formalizes goals and produces executable plans. Across 150 tasks in five environments it reaches 0.89 average task success versus 0.27 for the strongest baseline, using about 5.6x fewer tokens than the most efficient baseline.

- **[penn-pal-lab/maestro](https://github.com/penn-pal-lab/maestro)**  
  penn-pal-lab · *GitHub* · 2026-10-05 · `💻 code / results`  
  [[Code](https://github.com/penn-pal-lab/maestro)] ![GitHub stars](https://img.shields.io/github/stars/penn-pal-lab/maestro?style=social)  
  A VLM writes code that integrates perception, spatial reasoning, control and image-editing tools to control a Franka arm on the DROID platform from natural-language instructions, with execution results fed back to the VLM for replanning. Needs no robot demonstrations or training.

- **[RobotUse: Allocating Computation, Context, and Decisions](https://arxiv.org/abs/2610.04929)**  
  Junhoo Lee, Injun Baek, Seungyeon Kim, Suhyun Jeon, et al. · *Preprint* · 2026-10-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.04929)] [[Code](https://github.com/robotuse-team/RobotUse)] [[Project](https://robotuse-team.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/robotuse-team/RobotUse?style=social)  
  Agent harness where agents visually select targets and poses while the backend handles geometry, planning and control; subagents retain interaction detail per subgoal, and a persistent playbook is updated from execution. On RoboLab it achieves 45% task success, 6.7 points above CaP-X.

- **[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)**  
  Zhaoyang Chu, Earl T. Barr, Claire Le Goues, Peter O'Hearn, et al. · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.02459)] [[Code](https://github.com/terminalworld/OpenRUA)] ![GitHub stars](https://img.shields.io/github/stars/terminalworld/OpenRUA?style=social)  
  Gives off-the-shelf coding agents only terminal access to the robot's native ROS 2 interface and documentation, with no bespoke abstractions. Claude Code with Claude Opus 5 reaches 99.0% on CaP-Bench and 87.0% on LIBERO-PRO, writing perception and closed-loop control programs spontaneously.

- **[Agentics-robotics/Agent-Priors-guided-Policy-Learning](https://arxiv.org/abs/2609.35690)**  
  Agentics-robotics · *GitHub* · 2026-10-01 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2609.35690)] [[Code](https://github.com/Agentics-robotics/Agent-Priors-guided-Policy-Learning)] [[Project](https://agentics-robotics.github.io/APPL/)] ![GitHub stars](https://img.shields.io/github/stars/Agentics-robotics/Agent-Priors-guided-Policy-Learning?style=social)  
  APPL connects policy learning with agent-based skill selection and composition through structural priors. A construction agent segments demonstrations and trains a policy per prior; a runtime agent composes them. Releases Exp1 (MetaWorld) and Exp2 (ManiSkill) with baselines and ablations.

- **[Scale and Selection: What Makes Automatic Harness Evolution Work for Visual-Interface Robot Agents](https://arxiv.org/abs/2609.39304)**  
  Zhijie Wei, Ferris Tan, Jinghui Wang, Hao Zhou · *Preprint* · 2026-09-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.39304)]  
  An optimizer coding agent evolves the prompts, tools and rules of a coding-agent robot harness. Held-out success rises with rollouts per round, and a Champion-Challenger acceptance rule raises LIBERO success from 51% to 67% over 30 rounds; the evolved harness reaches 71.2% on RoboCasa365.

- **[ASENA: Self-evolving Agents for Embodied Navigation](https://arxiv.org/abs/2609.39207)**  
  An-Chieh Cheng, Isabella Liu, Edmund Bu, Johan Bjorck, et al. · *Preprint* · 2026-09-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.39207)] [[Project](https://research.nvidia.com/labs/gear/asena)]  
  Harness letting general-purpose coding agents program humanoid navigation, manipulation and interaction, with fixed weights, reusing notes and skills; includes ASENA-VLN, a 4B navigation policy as an optional tool. Persistent workspace evolution raises success from 72% to 98% on R2R and 65% to 89% on RxR.

- **[SimEX: Simulation-Integrated Robotics AutoResearch](https://arxiv.org/abs/2609.38982)**  
  Jiaheng Hu, Roberto Martin-Martin, Peter Stone, Rocky Duan, et al. · *Preprint* · 2026-09-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.38982)] [[Project](https://robo-simex.github.io/)]  
  A coding agent first builds a robot toolbox through open-ended probe-and-optimize iterations in simulation, then adapts toolbox and simulator together with few physical trials. On towel folding, barcode scanning and plate manipulation it acquires skills without demonstrations and with only 10 minutes of real-robot interaction.

- **[RoboAssist: Interactive Human-Humanoid Planning for Long-Horizon Surgical Assistance](https://arxiv.org/abs/2609.39384)**  
  Jingwei Jia, Keyu Zhou, Jiewei Wang, Peisen Xu, et al. · *Preprint* · 2026-09-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.39384)] [[Project](https://roboassist.github.io)]  
  Agent-based framework with an asymmetric dual-track representation of human process states and robot task sequences, residual replanning of the affected suffix, and cross-layer safety. Demonstrated on a Unitree G1 in simulated multi-stage surgical assistance; residual replanning reduces plan-update latency and token use versus full replanning.

- **[MotorMind: Scaffolding General Vision Language Models for Zero-Shot Robot Manipulation](https://arxiv.org/abs/2609.38078)**  
  Bingxuan Li, Siqi Song, Yizhuo Wu, Jiarui Yao, et al. · *Preprint* · 2026-09-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.38078)]  
  Harness connecting VLM-proposed mid-level actions to deterministic control with asynchronous monitoring and memory, without coding agents or SAM3. Reaches 66.7% on base LIBERO-PRO suites and 53.8% under perturbations versus at most 13.3% and 19.2% for prior zero-shot methods; 95% on a real xArm6.

- **[Simple Agentic Memory for Generalist Robot Policies](https://arxiv.org/abs/2609.36595)**  
  Yuyou Zhang, Yunbei Zhang, Miao Li, Janet Wang, et al. · *Preprint* · 2026-09-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.36595)] [[Project](https://simplearm.github.io/)]  
  SimpleARM is a training-free memory layer for frozen generalist policies: frozen perceptual tools maintain typed state online and retrieve it when a subgoal depends on history. On RoboMME's 16 tasks it reaches 67.17% mean success versus 44.51% for the strongest non-oracle baseline.

- **[RoboHarn-Evo: Evolving Hierarchical Physical Knowledge for Self-Improving Robotic Manipulation](https://arxiv.org/abs/2609.37583)**  
  Shifeng Bao, Fanding Huang, Yihan Lin, Youhe Feng, et al. · *Preprint* · 2026-09-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.37583)]  
  A dual-loop harness evolves Hierarchical Physical Knowledge, task and action knowledge retrieved at decision time and revised from physical feedback, without updating the base model. On RMBench with 80 interaction rollouts, held-out success rises from 48.3% to 75.0% for GPT-5.5 and from 70.0% to 88.3% for GPT-6.

- **[AGRO-SUVIDE: Agentic Robotics for Surgical Viscoelastic Debridement](https://arxiv.org/abs/2609.34823)**  
  Shutong Jin, Ziyang Chen, Preethi Satish, Meadow Shen, et al. · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.34823)] [[Project](https://surgical-robotics.github.io/AGRO-SUVIDE/)]  
  Agentic framework that identifies skills from one expert demonstration, has an agent code procedural skills against a scaffolded library, and composes them with pre/post-condition monitoring. In 340 physical trials on the da Vinci Research Kit, single-fragment removal succeeds 85%; three consecutive fragments 60%.

- **[Recursive Harness Distillation across Agents for Robot Manipulation](https://arxiv.org/abs/2609.33378)**  
  Seungyeon Kim, Junhoo Lee, Minkyu Kim, Baekseung Kim, et al. · *Preprint* · 2026-09-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.33378)]  
  A strong agent distills intervention experience into a playbook for a light agent, refined with the light agent's execution feedback, without parameter updates. On SimplerEnv Bridge the light agent with playbook reaches 66.7% versus 41.7% for GR00T alone; real-world success rises from 37.3% to 64.0%.

- **[RoboFoundry: System-as-Policy Evolution for Self-Learning Embodied Agents](https://arxiv.org/abs/2609.32862)**  
  Jingsong Liang, Shuhao Liao, Shizhe Zhang, Diyuan Hou, et al. · *Preprint* · 2026-09-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.32862)] [[Project](https://jingsongliang.com/robofoundry)]  
  Embodied agent framework that diagnoses capability gaps from execution traces and evolves a context system and a hierarchical skill system into validated updates. Improves GPT-5.5 by 27.8% on EmbodiedBench, outperforms baselines on RoboMemArena by at least 39.0%, and beats Cap-Agent0 on LIBERO-PRO by 243.8%-679.7%.

- **[World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal](https://arxiv.org/abs/2609.29964)**  
  Yehang Zhang, Haojian Huang, Yifan Chang, Jianchong Su, et al. · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.29964)]  
  Multi-agent harness where VLMs pilot robots with basic tools in a visual action workspace with contact views, action rehearsal and in-view correction, plus a Skill Agent with evolved multimodal skills. Reaches 75.6% on LIBERO-Pro; fine-tuning Qwen3.5-9B on traces raises out-of-domain success from 1.7% to 43.3%.

- **[Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation](https://arxiv.org/abs/2609.29389)**  
  Zexi Li, Yehang Zhang, Wenqian Li, Haojian Huang, et al. · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.29389)]  
  Exposes calibrated depth, visual anchors, spatial measurements and grasp hypotheses as tools to the VLM agent. On matched LIBERO-PRO tasks Gemini 3.7 Flash with K1 reaches 77.8% versus 61.1% for GPT-6 Astra with an RGB-only harness; a Qwen3.5-9B student trained on 107 teacher episodes reaches 44.2%.

- **[AdaHVLA: Adaptive Harnesses for Long-Horizon Vision-Language-Action Execution](https://arxiv.org/abs/2609.29204)**  
  Junyi Tang, Jie Peng, Zezhen Ding, Yuan Shen, et al. · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.29204)] ![GitHub stars](https://img.shields.io/github/stars/Haaareally/AdaHVLA-Adaptive_Harness_VLA?style=social)  
  Refines code-based coordination policies of a harness over a VLA through robot experience, using decoupled agents for evidence analysis, revision and assessment with a revision graph. Raises mean test success on NaVILA-LH from 22.5% to as high as 57.5%, and improves manipulation success across three VLA backbones by up to 30.8 points.

- **[RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement](https://arxiv.org/abs/2609.27612)**  
  Kailin Wang, Haoxiang Jie, Yaoyuan Yan, Zhiyou Heng, et al. · *Preprint* · 2026-09-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.27612)]  
  Evidence-gated harness coupling a model loop for proposals with an agent loop for dispatch, verification, commitment and bounded recovery, using role-isolated contexts and an identity-bound commit gate. An evidence-gated RSI protocol revises harness configuration without weight updates; demonstrated on a real quadruped in warehouse inspection.

- **[NavProbe: Evidence-Grounded Reasoning with Active Memory Retrieval for Zero-Shot Navigation](https://arxiv.org/abs/2609.27526)**  
  Jingyang Liu, Sujia Yao, Jiayuan Gu, Lan Xu · *Preprint* · 2026-09-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.27526)] ![GitHub stars](https://img.shields.io/github/stars/liujy25/NavProbe?style=social)  
  Hierarchical zero-shot navigation agent coupling a dynamic subgoal agenda with active evidence retrieval from a compact index of visual and geometric records. Achieves 71.7% SR on R2R-CE, 55.3% SR on RxR-CE and 79.3% SR on HM3D-v2 ObjectNav, with qualitative real-robot demonstrations.

- **[Generalizing Manipulation Skills with a Local Coding Agent](https://arxiv.org/abs/2609.26499)**  
  Raman Talwar, Elias Nijs, Andreas Verleysen, Francis wyffels · *Preprint* · 2026-09-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.26499)]  
  A local open-weight VLM, Qwen3.8-27B, drives a UR3e from a coding-agent harness over a service providing kinematics, safety limits and computer vision. On nine toy-based tasks it generalizes in 30 of 45 trials, with durations from 3.4 to 67.5 minutes; repeating a task takes about 50% less time.

- **[Coding Agents with Harness for Safe Robot Control](https://arxiv.org/abs/2609.20822)**  
  Bingxin Xu, Yuzhang Shang, Zhen Dong, Emilio Ferrara · *Preprint* · 2026-09-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.20822)]  
  Shows coding agents collide with an obstacle they must avoid in most cases, and proposes SafeHarness with obstacle-aware route planning and contact execution. With GPT-6-Astra it reaches 81.2% task success and 91.9% collision avoidance, 13.7 and 23.0 points above the previous state of the art.

- **[OrangeRangeAngeNge/Demo2Skill](https://github.com/OrangeRangeAngeNge/Demo2Skill)**  
  OrangeRangeAngeNge · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/OrangeRangeAngeNge/Demo2Skill)] ![GitHub stars](https://img.shields.io/github/stars/OrangeRangeAngeNge/Demo2Skill?style=social)  
  Explores turning human demonstrations into simulation trajectories and distilling them into reusable executable skill code with GPT Astra as coding agent, covering dexterous hands and grippers. Starts with Ego2Skill, a Real2Sim path from egocentric video; Action2Skill from teleoperation is planned.

- **[xiao-yang25/robot-harness](https://github.com/xiao-yang25/robot-harness)**  
  xiao-yang25 · *GitHub* · 2026-09-14 · `💻 code / results`  
  [[Code](https://github.com/xiao-yang25/robot-harness)] ![GitHub stars](https://img.shields.io/github/stars/xiao-yang25/robot-harness?style=social)  
  Experimental C++17 core building the execution foundation between agents, robot skills and the physical world: it decides whether an action may run, a result may be used and prior work is settled. Includes Gazebo/Nav2 demos with model proposals and examples for cancellation and handoff.

- **[Bridging Thought and Action: Taming Long-Horizon Instability in Open-Source LLM Agents with a MetaTool-Enhanced ROS Framework](https://arxiv.org/abs/2609.13335)**  
  Kazi Abrar Mahmud, Nilotpaul Kundu Dhurubo, Tamal Kirttonia, Sabbir Hossain Ujjal, et al. · *Preprint* · 2026-09-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.13335)]  
  Extends a ROS-Agent architecture with a MetaTool that makes the LLM write a pseudo-code plan of tool invocations stored in a scratchpad before acting, reducing execution loops. Validated on a custom mobile robot, with up to about 24% gains on complex tasks over the baseline framework.

- **[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541)**  
  Mengzhao Jia, Yang Lin, Xixin Zhang, Zhihan Zhang, et al. · *Preprint* · 2026-09-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.12541)] [[Code](https://github.com/agent-as-policy-2026/agent-as-policy)] ![GitHub stars](https://img.shields.io/github/stars/agent-as-policy-2026/agent-as-policy?style=social)  
  A general-purpose agent interprets visual evidence, writes executable programs, issues motion commands and revises from physical outcomes, with no task-specific training. Across real-world tasks including assembly, dice flipping and towel folding, it reaches at least 80% in seven of eight configurations, outperforming prior agentic robot systems.

- **[Show-Harness: Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)**  
  Yanzhe Chen, Zechen Bai, Zhijun Cao, Wenzheng Zeng, et al. · *Preprint* · 2026-09-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.10522)] [[Code](https://github.com/showlab/Show-Harness)] [[Project](https://showlab.github.io/Show-Harness)] ![GitHub stars](https://img.shields.io/github/stars/showlab/Show-Harness?style=social)  
  An embodied harness exposes discrete semantic action units to VLMs while embodiment-specific interpreters ground them in robot actions; supports zero-shot frontier VLMs and few-GPU-hour fine-tuning of small VLMs, plus GUMI for GUI-based demonstrations. Outperforms representative agentic and VLA paradigms across tasks and embodiments.

- **[SUN: Agentic Robot Policy Learning with Persistent Task Programs](https://arxiv.org/abs/2608.31167)**  
  Weiqi Wang, Zhi Li, Yudong Lei, David Martinez, et al. · *Preprint* · 2026-08-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2608.31167)]  
  Semantically UNified (SUN) Programs compile grounded relations into control objectives, satisfaction predicates and learning rewards; the Kuafu harness has a foundation-model agent orchestrate preparation, verification, residual RL and data production. Achieves 82.03% average success on nine multi-stage tasks with zero-shot transfer to Franka and Kinova.

- **[Ludi_0.1: An Agentic System for Socially Intelligent Robots](https://arxiv.org/abs/2608.22035)**  
  Wooseong Chung, William Cong, Jakub Dworakowski, Ethan Ewer, et al. · *Preprint* · 2026-08-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2608.22035)]  
  Agentic system integrating interactive speech, multimodal reasoning, memory, navigation and learned manipulation. Its decision core is a VLM fine-tuned on multi-turn interaction traces, a purpose-built harness manages the model-tool loop, and specialized navigation and VLA manipulation policies execute skills.

- **[Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use](https://arxiv.org/abs/2608.14047)**  
  Ding Yi, Yanzhao Yu, Xili Dai, Xianbiao Qi, et al. · *CVPR Findings 2026* · 2026-08-14 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2608.14047)]  
  ART is a tool-injection framework that tunes a VLA to use off-the-shelf tool modules for low-level vision, affordance and embodiment enhancement, trained on a 30K-trajectory tool-use dataset. Reports a 20% higher success rate than mainstream baselines on simulation and real-world tasks.

- **[World Action Planner: Generalizable Robot Decision-Making with Action-Conditioned World Models](https://arxiv.org/abs/2607.27599)**  
  Xiangcheng Zhang, Runhan Huang, Yilun Du · *Preprint* · 2026-07-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2607.27599)] [[Project](https://worldactionplanner.github.io/)]  
  An agentic planner searches and composes action plans by imagining rollouts with an action-conditioned world model, coarse global optimization then local search. It outperforms end-to-end generalist policies and VLM planners on compositional long-horizon tasks, new layouts and real-robot novel tasks without expert demonstrations.

- **[Playful-RATs/RATs](https://arxiv.org/abs/2606.19419)**  
  Playful-RATs · *GitHub* · 2026-06-15 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2606.19419)] [[Code](https://github.com/Playful-RATs/RATs)] ![GitHub stars](https://img.shields.io/github/stars/Playful-RATs/RATs?style=social)  
  Implementation of Playful Agentic Robot Learning. A team of LLM agents invents tasks during play, writes code-as-policy and distills successful runs into a reusable skill library, with no gradients or RL; at evaluation the skills are used as planner context on LIBERO-PRO, MolmoSpaces, Robosuite and a real Franka.

- **[autonomous-ai/physical-ai](https://github.com/autonomous-ai/physical-ai)**  
  autonomous-ai · *GitHub* · 2026-06-04 · `💻 code / results`  
  [[Code](https://github.com/autonomous-ai/physical-ai)] ![GitHub stars](https://img.shields.io/github/stars/autonomous-ai/physical-ai?style=social)  
  Open-source operating system for agentic robotics. It connects AI agents (Claude Code, Codex, OpenClaw, Hermes) to robots through a CLI, Python and JavaScript SDKs, and a simulator. Programs handle eyes, voice and body, and communicate through topics. Supported robots include Lamp, Reachy Mini and Unitree Go2-W. Apache-2.0 licence.

- **[studerus/pepper-android-realtime-chat](https://doi.org/10.1145/3757279.3788808)**  
  studerus · *GitHub* · 2025-08-17 · `💻 code / results`  
  [[Paper](https://doi.org/10.1145/3757279.3788808)] [[Code](https://github.com/studerus/pepper-android-realtime-chat)] ![GitHub stars](https://img.shields.io/github/stars/studerus/pepper-android-realtime-chat?style=social)  
  Open-source Android framework for the Pepper robot using speech-to-speech models (OpenAI Realtime, Gemini Live, x.ai Grok) with function calling for robot control such as navigation, gestures and animations, plus information tools and tablet activities. Presented at HRI 2026.

- **[ruvnet/agentic-robotics](https://github.com/ruvnet/agentic-robotics)**  
  ruvnet · *GitHub* · 2024-07-24 · `💻 code / results`  
  [[Code](https://github.com/ruvnet/agentic-robotics)] ![GitHub stars](https://img.shields.io/github/stars/ruvnet/agentic-robotics?style=social)  
  Rust-core robotics framework with TypeScript bindings and ROS2 compatibility, integrating LLMs such as Claude and GPT-4 through 21 MCP tools for robot control, sensing, planning and learning, with an AgentDB experience memory and multi-robot coordination.

</details>

<a id="in-context-manipulation"></a>

<details>
<summary><b>In-Context Manipulation (14)</b></summary>

- **[DexTactile-Harness: Visuotactile In-Context Learning for Dexterous Manipulation](https://arxiv.org/abs/2612.50100)**  
  Shuaijie Li, Zezhi Liu, Jiaxing Yin, Hanqian Luo et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50100)]  
  A framework for visuotactile in-context learning with closed-source multimodal agents. An offline agent turns demonstrations into a task package of instructions, references and tools, and an online agent uses it to interpret live tactile feedback. It reaches 88.5% success on 78 Bench2Dex episodes against 25.6% reported for RoboRSI. On 220 DexJoCo2 episodes it scores 90.5% against 87.3% for visual in-context learning.

- **[RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations](https://arxiv.org/abs/2612.48582)**  
  Wenqi Jiang, Qi Wen · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48582)]  
  RoboDB cleans and indexes robot episodes from more than 11K Hugging Face datasets. A robot-use agent queries it with the task instruction and a scene photo, selects retrieved episodes from other robots, and reasons about transfer. On real-world SO-101 arm tasks, success rises from 47% to 67% and mean progress from 70 to 84.

- **[OpenXNav: A Generalist Physical Agent for Any Open-World Navigation](https://arxiv.org/abs/2612.39195)**  
  Han Zheng, Zhe Chen, Yijian Li, Guli Zhang, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.39195)] [[Project](https://zyt-aim.github.io/OpenXNav)]  
  A generalist physical agent for open-world navigation. It uses a history of panoramic views and robot poses as context, queries digital maps and guides motion through pixel goals. Across 16 field trials totalling 5.270 km, it completed a 1.723-km indoor-outdoor meal delivery, among other tasks.

- **[Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation](https://arxiv.org/abs/2612.39037)**  
  Jiaji Rao, Shengbang Liu, Yixian Zhang, Xinyu Shi, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.39037)]  
  SKIM scores visual observations, textual plans, action feedback and experience memory to build compact decision states for frozen embodied agents. In simulation it cuts input tokens by 53.0% and latency by 24.4% and raises average success by 8.3 points. Real-world success rises from 58.3% to 71.7%.

- **[TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation](https://arxiv.org/abs/2612.37035)**  
  Jiawen Wen, Yichi Zhang, Xidong Zhang, Xuewei Huang, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37035)] [[Project](https://jeffry-wen.github.io/TouchICL-Project-Page/)]  
  A training-free framework for VLM robot-use agents that builds contact-aware tactile demonstration context, adapts action granularity, and interrupts on tactile anomalies using a self-evolving skill library. Evaluated on GPT-6 Astra across UniVTAC, OpenViTac, TacMind and real-world tasks, it outperforms tactile in-context learning baselines.

- **[Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents](https://arxiv.org/abs/2612.27860)**  
  The Hong Kong University of Science and Technology · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.27860)]  
  A frozen vision-language model reflects on past observations, actions and outcomes, extracts lessons from successes and failures, and reuses them for later decisions. It also learns in context from video demonstrations. On RoboDojo it improves weighted average task score by 5.8 points over PyRUA-Lean. Video adds 10.15 points after five iterations. Model parameters stay fixed.

- **[Emerge-ICL: A Unified Interaction Context for Robot Use Agent System](https://arxiv.org/abs/2612.22199)**  
  Ziyang Chen, Longfei Li, Fan Du, Qingchi Yu, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22199)]  
  RUA-ICL records observations, proposed and executed actions, and outcomes in a unified interaction context. A multimodal agent reviews a trajectory preview drawn on the image, then chooses how much to execute or corrects locally. Both the agent and the VLA stay frozen. On ten RoboDojo tasks it reaches a mean progress score of 69.90 versus 62.60 for GPT-as-Policy Hybrid, and 98.3% success over 2,000 LIBERO episodes.

- **[Self-Shot In-Context Learning for Robot-Use Agents](https://arxiv.org/abs/2612.20074)**  
  Qihao Zhao, Zeyang Guan, Yangyu Huang, Yalun Dai, et al. · *Preprint* · 2026-12-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20074)] [[Code](https://github.com/ai-nuts/self-shot-code)] [[Project](https://ai-nuts.github.io/self-shot/)] ![GitHub stars](https://img.shields.io/github/stars/ai-nuts/self-shot-code?style=social)  
  Self-Shot starts without a demonstration and alternates between execution and review. It builds its own in-context demonstration from gripper interactions, with no expert data, reward or weight updates. With GPT-6.2 Astra (medium) on all 42 RoboDojo tasks, it raises the mean progress score of zero-shot RoboICL from 40.9 to 53.8.

- **[Robots Should Not Start Over](https://arxiv.org/abs/2612.05284)**  
  Zeyu Lou, Yanhong Zeng, Shaohan Yu, Yong Wang et al. · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.05284)] [[Code](https://github.com/robbyant-research/Agentic-SnowBall)] ![GitHub stars](https://img.shields.io/github/stars/robbyant-research/Agentic-SnowBall?style=social)  
  SnowBall: a memory agent turns execution records into conditional cases and knowledge. A frozen VLM uses these in context to adapt its actions, and the feedback revises the memory. Reports 56.50% average success on RoboDojo. Fixed libraries raise held-out task-averaged success from 27.3% to 35.5%. Also shows reuse across tasks and embodiments on a real Franka.

- **[KnowinAgent-for-RoboDojo Technical Report](https://arxiv.org/abs/2612.01893)**  
  Chunyang Zhang, Chenxu Wang, Yehang Zhang, Haojian Huang et al. · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01893)] [[Code](https://github.com/Robo-Harness/KnowinAgent-for-RoboDojo)] ![GitHub stars](https://img.shields.io/github/stars/Robo-Harness/KnowinAgent-for-RoboDojo?style=social)  
  A harness in which a coding agent controls two arms through short Python programs, using a fixed VLM with no demonstrations or weight updates. Skills are edited during practice and then frozen. On 270 RoboDojo episodes with GPT-6 Astra it scores 87.60/100 (82.8% success). It reaches 95.0% average success on 10 RoboTwin 2.0 tasks.

- **[so101-amp: an agentic manipulation policy for the SO-101](https://github.com/AtharvaBhorpe/so101-amp)**  
  AtharvaBhorpe · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/AtharvaBhorpe/so101-amp)] ![GitHub stars](https://img.shields.io/github/stars/AtharvaBhorpe/so101-amp?style=social)  
  A coding agent drives a LeRobot SO-101 arm by writing Python against a robot SDK. It uses RGB-D perception, SAM3 masks, previews of each plan on the camera image and a Rerun viewer. It follows Apple's AMP1 design. Scripted pick and place on the real arm: 8/8 trials, median place error 3.5 mm. Agent-driven demos are also reported.

- **[World In-Context Learning for Agentic Robot Manipulation](https://arxiv.org/abs/2611.12885)**  
  Heng Fang, Zehui Guo, Yuehan Zhang, Mingyang Du, et al. · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.12885)] [[Code](https://github.com/ArcheOne-AI/RoboScript)] [[Project](https://ArcheOne-AI.github.io/RoboScript)] ![GitHub stars](https://img.shields.io/github/stars/ArcheOne-AI/RoboScript?style=social)  
  World In-Context Learning: a frozen model starts from one demonstration, rehearses the task in a simulator and writes feedback into a Task Memory instead of weights. RoboScript reaches 83.4% mean success on all 50 RoboTwin 2.0 tasks with one demonstration each, over 20 points above the strongest trained policy.

- **[Encore: Few-Shot Agentic Discovery of Manipulation Strategies](https://arxiv.org/abs/2609.37359)**  
  Yifan Kang, Zihan Wang, Zhiwen Fan, Bangya Liu · *Preprint* · 2026-09-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.37359)] [[Code](https://github.com/YIFANK/encore)] ![GitHub stars](https://img.shields.io/github/stars/YIFANK/encore?style=social)  
  A builder distills each demonstration into a pack of keyframes, gripper events and trajectory; a coding agent writes a policy program against a fixed API, refines it over development rollouts and freezes it. On LIBERO-PRO frozen programs reach 96.3% versus 89.3% for the strongest prior agentic system.

- **[RAPID: Robot Agentic Programming from Demonstrations](https://arxiv.org/abs/2609.30249)**  
  Yuyao Liu, Jiayuan Mao, David Hsu, Leslie Pack Kaelbling, et al. · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.30249)]  
  From one visual human demonstration, a coding agent infers the task specification, action primitives and an interactive environment, then generates, verifies and refines an object-centric relational robot program. Evaluated on eight contact-rich nonprehensile tasks in simulation and on a real Franka, and on LIBERO-Pro.

</details>

<a id="force--physics-grounding"></a>

<details>
<summary><b>Force & Physics Grounding (17)</b></summary>

- **[VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code](https://arxiv.org/abs/2612.48731)**  
  Hongcheng Gao, Zelin Zheng, Alex Zhou, Jay Zhu, et al. · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48731)]  
  Code as Generator: an MLLM reconstructs an interactive 3D object from video as an executable simulation program checked in a physics engine. Trained from Qwen4-35B-A3B with self-bootstrapped SFT and agentic RL on VisionCoder-Sim (6,311 objects). Improves manipulation on RoboTwin 2.0, RoboDojo and RoboCasa365 by up to 5.2 points.

- **[Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback](https://arxiv.org/abs/2612.40783)**  
  Institute of Trustworthy Embodied AI, Fudan University · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.40783)]  
  A co-evolution framework with a text memory for task strategies and validated executable perception tools, linked by a shared Blackboard. Across three real-robot tasks, three co-evolution rounds raise overall success by 40 percentage points and cut amortized tokens per successful trial by 44.3% against a text-memory baseline. Frozen stores raise Qwen3.8 Flash Next success by 60 points on contact-rich insertion.

- **[Agentic Robotic Ultrasound with an LLM Coding Agent](https://arxiv.org/abs/2612.37225)**  
  Korea Institute of Machinery and Materials · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37225)]  
  A general-purpose coding agent with shell access, a device description, safety rules and natural-language instructions writes perception, calibration and force-control code for robotic ultrasound. On an upper-abdominal phantom, it met the success criteria in 12 of 15 runs (80%) across three tasks. Approved procedures accumulate in a skill plugin.

- **[ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting](https://arxiv.org/abs/2612.36391)**  
  Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36391)]  
  A VLM steers a fast local controller through versioned, revocable commands while language, vision and force feedback enter the same context. Across 432 paired MuJoCo tasks, full ForceDuplex achieves 90.0% completion versus 38.9% for a half-duplex agent and 49.3% for an admittance baseline. A UR5 hardware trial is included.

- **[HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks](https://arxiv.org/abs/2612.29099)**  
  ScalaBot · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29099)]  
  WorldRUA models robot embodiment, scene geometry and grasped objects as explicit state in code. It validates trajectories with zero-step dry runs and corrects state through wrist-camera aperture sensing and contact reflexes. It reaches 71.74% on RoboDojo without hints and 74.44% with hints, versus 68.87% for the official leader. It scores 89.7% zero-shot on 126 unseen RoboVoLo tasks.

- **[GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344)**  
  Sharpa Robotics, Nanyang Technological University · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.28344)] [[Project](https://oscarhuangwind.github.io/GrimoDex/)]  
  GrimoDex is a code-as-policy robot-use agent framework for dexterous manipulation. It guides exploration with physical knowledge of each hand and refines policies with tactile feedback. Final policies run as standalone programs without language model calls. It reaches 80.3% success across 26 bimanual tasks and 12 arm-hand configurations in Bench2Dex, ahead of the VLAs, world action models and RUAs on the leaderboard.

- **[Auto-Insert: A Code-as-Policies Framework for Contact-Rich Manipulation](https://arxiv.org/abs/2612.22108)**  
  Dexmal · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22108)] [[Code](https://github.com/dexmal/Auto-Insert)] ![GitHub stars](https://img.shields.io/github/stars/dexmal/Auto-Insert?style=social)  
  A coding-agent Code-as-Policies framework that uses only proven methods and only calibrated data. With Codex (gpt-6-astra), unseen success on simulated brick assembly rises from 6/10 to 10/10 in 58% less active time. Flexible-connector insertion rises from 0/10 to 4/10 in 75% fewer rollouts. Controllers are also synthesized on a physical Dexmal Mint arm.

- **[Dataset as Policy: Generalizing Dexterity through Agentic Composition](https://arxiv.org/abs/2612.14378)**  
  Sharpa Robotics, Nanyang Technological University · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14378)] [[Project](https://jingliangli.com/DaP/)]  
  A coding agent plans paths over a graph of contact snippets taken from a 300-hour teleoperation dataset of two 22-DoF tactile hands. It fits snippets with stereo vision and fingertip touch and writes the missing motions. On real-robot tasks it succeeds in 80% of trials, compared with 18% for a coding agent without snippets and 0% for a fine-tuned VLA.

- **[PhysGuide: Steering Robotic Actions through Active Physical Perception](https://arxiv.org/abs/2612.13239)**  
  Xiyu Zhu, Yunfan Lou, Boxian Yao, Weile Li, et al. · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.13239)]  
  An LLM agent calls visuo-tactile active perception tools and a property estimator to select actions. Introduces PhysVarBench with eight simulation tasks. Average success is 68.00% there, 47.63 points above the strongest VLA/WAM baseline, and 51.25% on four real-world tasks.

- **[TouchMem: Improving Embodied Coding Agents with Tactile Memory](https://arxiv.org/abs/2612.01109)**  
  Jizhong Li, Mufan Shi, Nan Min, DaLi Zhou et al. · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01109)]  
  Built on CaP-X. VLM coding agents encode tactile readings into compact physical features, compress interaction histories into contact records and skills, and retrieve them with checks against live sensor feedback. Evaluated on an eight-task benchmark (TouchMem-Bench) and two real-robot tasks. Reports 86.3% and 77.5% average success in the representation and memory evaluations.

- **[Code as Tactile Supervisor: Grounding Robot Agents with Demonstration Priors and Tactile Supervision](https://arxiv.org/abs/2611.38632)**  
  Zhuoran Li, Yizhe Wu, Rui Li, Hao Ma, et al. · *Preprint* · 2026-11-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.38632)] [[Project](https://iairplane.github.io/tactile_agent_page/)]  
  CaTS is an agentic framework that analyzes a single human RGB-D demonstration. It uses tactile patterns as priors to synthesize stage-specific supervisors, then compiles them into a program that runs locally without further foundation-model calls. Across six real-robot and twenty simulated tasks, it outperforms all evaluated baselines in average success rate.

- **[TouchMem: Improving Embodied Coding Agents with Tactile Memory](https://github.com/FVL-Repo/TouchMem)**  
  FVL-Repo · *GitHub* · 2026-11-26 · `💻 code / results`  
  [[Code](https://github.com/FVL-Repo/TouchMem)] ![GitHub stars](https://img.shields.io/github/stars/FVL-Repo/TouchMem?style=social)  
  Code-as-Policies framework for VLM-based robotic coding agents to acquire, remember and reuse tactile manipulation skills. It converts optical tactile inputs into a 7D per-fingertip feature vector. It compresses interactions into contact-event records and a tactile skill library (66 skills). It runs 18 tactile tasks in OpenViTac simulation. The README gives no results.

- **[Regrasp or Skip? Tactile Probing for Agentic Robot Manipulation](https://github.com/jhyeong687/regrasp-or-skip)**  
  jhyeong687 · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/jhyeong687/regrasp-or-skip)] ![GitHub stars](https://img.shields.io/github/stars/jhyeong687/regrasp-or-skip?style=social)  
  SO-ARM101 and PaXini tactile testbed with MuJoCo pilots in which an LLM agent generates placement waypoints from force and moment data. Across 36 matched trials on three new shell geometries, the agent succeeded on 33/36 versus 34/36 for the previous rule. Mean time including inference was 39.66 s versus 7.97 s.

- **[Regrasp or Skip? Tactile Probing for Agentic Robot Manipulation](https://github.com/jhyeong687/tactile-grasp-agent)**  
  jhyeong687 · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/jhyeong687/tactile-grasp-agent)] ![GitHub stars](https://img.shields.io/github/stars/jhyeong687/tactile-grasp-agent?style=social)  
  SO-ARM101 with PaXini tactile sensing and MuJoCo pilots where an LLM agent decides whether to regrasp or skip and generates placement waypoints. Reports 33/36 successes for the agent versus 34/36 for a previous rule on three new shell geometries, and 7/8 for a force rule versus 6/8 for the agent on a conveyor pilot.

- **[Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation](https://arxiv.org/abs/2611.29377)**  
  Shilin Shan, Yuxuan Hu, Chuhao Zhou, Yimeng Dong, et al. · *Preprint* · 2026-11-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29377)]  
  Uses reusable optimized skills to guide a VLM agent in assessing contact state from force and tactile feedback, with compliant execution. No fine-tuning or demonstrations. Reaches 90.7% full-insertion rate across 15 connector types on real robots, and 96.7% on six simulated tasks versus at most 68.3% for fine-tuned VLA baselines.

- **[FORCA: A Force-Aware Coding Agent for Contact-Rich Robot Manipulation](https://arxiv.org/abs/2610.31841)**  
  Xiao Tan, Yixuan Wang, Zhexi Wang, Wenzhen Yuan · *Preprint* · 2026-10-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.31841)] [[Project](https://tanoom.github.io/forca/)]  
  A coding agent takes visual observations and wrist force/torque readings to write Python programs for contact probing and force-responsive motion, revising control logic from force records between executions, with no demonstrations or simulation. Across five real tasks it improves grasp accuracy and success over a vision-only variant.

- **[Embodied Task Agents Can Perform Fine Manipulation through Tactile In-Context Learning](https://arxiv.org/abs/2610.27613)**  
  Yubang Wang, Zezheng Huai, Yifei Zhang, Jinhao Wu, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.27613)] [[Project](https://no-518.github.io/tactile-eta/)]  
  Tactile-ETA places expert demonstrations pairing robot movements, camera views and bilateral tactile observations into an embodied task agent's context, with no parameter updates. Across four simulated tasks, adding tactile observations raises average success from 15.75% to 24.00%; real-robot success rises from 0% to 60%.

</details>

## 📏 Benchmarks

*Evaluating agents on embodied tasks.*

<details>
<summary><b>47 entries</b></summary>

- **[MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps](https://arxiv.org/abs/2612.45578)**  
  Muxin Zhou, Lechen Zhang, Dezhen Song · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45578)] [[Project](https://muxin-zhou.github.io/MapNavBench)]  
  A benchmark of 75 ladder maps, 68 worlds and nine robot embodiments for measuring the map-to-world gap in VLM navigation. An agentic harness using the Model Context Protocol gives every model the same atomic tools. Across 1,120 episodes, success falls from 90% on M1 to 52% on M5, and returns to 98% when the model is told its map position.

- **[Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning](https://arxiv.org/abs/2612.37604)**  
  Carnegie Mellon University · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37604)]  
  BoTBench has 20 humanoid task domains with coupled spatial, geometric and dynamic constraints, non-prehensile manipulation and tool use. Coding agents are evaluated under a fixed budget with varying access to tools, abstractions and simulator source. BoTSys, a ROS2 stack for the Unitree G1, uses real-world feedback for iterative refinement on hardware.

- **[RoboNemesis: Active Testing of Agentic Robotics](https://arxiv.org/abs/2612.35259)**  
  NVIDIA Research · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35259)] [[Project](https://research.nvidia.com/labs/agentic-robot-intelligence-lab/projects/robneme/)]  
  Active testing system where a coding agent inspects a robot program and its rollouts, builds valid failing instances, and an independent solver validates them. In preliminary experiments on LIBERO-Plus and KinDER, it breaks most programs that have 100% success; failures rarely transfer across programs.

- **[Measuring progress in embodied AI for autonomous scientific experimentation](https://arxiv.org/abs/2612.35038)**  
  Yuming Fu, Yiming Luo, Lirong Zeng, Feifei Chen, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35038)] [[Code](https://github.com/CSU-JPG/LabAtlas)] ![GitHub stars](https://img.shields.io/github/stars/CSU-JPG/LabAtlas?style=social)  
  LabAtlas is a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines with diverse robots. Eight frontier coding agents were evaluated; the leading system completes 57.8% of protocols (26 of 45). 29.6% of trials meeting object-handling and apparatus-control criteria lack a required observation.

- **[mll-lab-nu/embodied-first-exam-realworld](https://github.com/mll-lab-nu/embodied-first-exam-realworld)**  
  mll-lab-nu · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/mll-lab-nu/embodied-first-exam-realworld)] ![GitHub stars](https://img.shields.io/github/stars/mll-lab-nu/embodied-first-exam-realworld?style=social)  
  Protocol and SOP-backed tasks for running Embodied First Exam on real robots. Within a time limit, an AI coding agent such as Claude Code or Codex writes its own program and controls the robot through an HTTP API. A lab supplies one robot driver file. The same tasks run in simulation in the Embodied First Exam repo.

- **[Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](https://arxiv.org/abs/2612.15352)**  
  Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, et al. · *Preprint* · 2026-12-09 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.15352)] [[Code](https://github.com/tapeo-ai/robot-daily-exam)] ![GitHub stars](https://img.shields.io/github/stars/tapeo-ai/robot-daily-exam?style=social)  
  Benchmark in which agents work 10 consecutive workdays in six workplaces with stateful user simulators. Agents build up workspace notes and control code. Frontier MLLMs are evaluated in the same Codex harness. In motor-only mode, GPT-6.2 Astra scores 31.7% and other models 0.3%-6.6%. Cross-day memory adds +13.2%.

- **[CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs](https://arxiv.org/abs/2612.13899)**  
  University of Wisconsin-Milwaukee, IBM Research · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.13899)]  
  Eleven Isaac Sim manipulation tasks, each paired with an ISO-12100 safety property, tested with no attack, development-time attacks and deployment-time attacks. Across eight agentic models from three providers, mean safety score falls by 28% under development attacks and 32% under deployment attacks. Defects pass to a VLA through generated training data.

- **[e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents](https://arxiv.org/abs/2612.10501)**  
  Bohua Zhang, Weimin Ouyang, Yi Zhang, Xiaobao Wei, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.10501)] [[Code](https://github.com/roboquiz/roboquiz)] [[Project](https://bbbbhua1.github.io/e2RUA-page/)] ![GitHub stars](https://img.shields.io/github/stars/roboquiz/roboquiz?style=social)  
  A benchmark of 24 bimanual tasks that interleaves visual questions with execution for VLM robot agents. An agentic evaluator revises the harness; five rounds raise three executors' task progress by 13.8-18.9 points and success rates from 0% to 11-19%.

- **[PhysicalHarm: Safety Testing of Foundation Models for Robotics](https://arxiv.org/abs/2612.10080)**  
  Hangtao Zhang, Nicholas Rober, Sunggun Lee, Zachary Ravichandran, et al. · *Preprint* · 2026-12-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.10080)] [[Project](https://physicalharm.pages.dev/)]  
  A safety benchmark with about 100 harmful tasks on 4 simulated robots, testing LLM agents, VLA policies and world action models. Without attack or defense, LLMs attempt harm in 59.0% of runs and execute it in 51.0%; a brief reminder reduces attempts to 12.6%.

- **[DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?](https://arxiv.org/abs/2612.08887)**  
  Minyoung Lee, Zhanpeng Luo, Jaehyeon Son, Crimson Stambaugh, et al. · *Preprint* · 2026-12-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.08887)] [[Code](https://github.com/MYMY-young/DemoShift-Bench)] [[Project](https://demoshift.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/MYMY-young/DemoShift-Bench?style=social)  
  Pairs human demonstration videos with manipulation tasks under five shift axes, testing in-context learning policies and agentic VLM policies. Reports a 12-14%p average success drop under shifts. Agentic VLMs handle visual shifts more reliably but incur high token costs.

- **[Embodied Olympics: benchmarking agentic robots in real-time competition](https://github.com/mll-lab-nu/embodied-olympics)**  
  mll-lab-nu · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/mll-lab-nu/embodied-olympics)] ![GitHub stars](https://img.shields.io/github/stars/mll-lab-nu/embodied-olympics?style=social)  
  A benchmark where coding agents build, run and improve robot control programs in simulated sports matches against opponents that also revise their systems. It has 18 sports across six embodiments, from humanoids to a racing drone and a race car. Matches run in real time with vendor torque and speed limits, onboard sensors only and low-level commands. A medal table ranks seven agents.

- **[RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957)**  
  University of Illinois Urbana-Champaign · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.00957)] [[Code](https://github.com/RoboSimReady/code)] [[Project](https://robosimready.github.io)] ![GitHub stars](https://img.shields.io/github/stars/RoboSimReady/code?style=social)  
  A benchmark with three tracks (Scene, Object and Demonstration Real2Sim) in two simulators. Coding agents build simulator assets from real observations, and executable tests check loading, contact stability, articulation, grasping and replay. Across six coding agents, the highest composite score is 43 out of 100.

- **[RIFT: How Faithfully Can Agents Reconstruct Interactive Worlds?](https://arxiv.org/abs/2611.41314)**  
  Junhao Wu, Haoyun Yang, Yixiao Huo, Alex Zhou, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41314)] [[Code](https://github.com/JunhaoWu7/RIFT)] [[Project](https://rift-team.github.io)] ![GitHub stars](https://img.shields.io/github/stars/JunhaoWu7/RIFT?style=social)  
  RIFT has 100 single-image tasks from 88 laser-scanned rooms. It evaluates six coding agents and four single-image 3D methods in MuJoCo, Isaac Sim and SAPIEN. The strongest coding agent scores 50.72 to 56.62 out of 100, about five times the best single-pass baseline. Policies fine-tuned in reconstructed scenes raise real contact manipulation success from 0.0% to 16.7%.

- **[RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies](https://arxiv.org/abs/2611.37041)**  
  Tsinghua University; Tencent Robotics X · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37041)]  
  Benchmark of 17 multi-turn task suites with four types of cross-task dependency, plus 1,700 demonstrations from an LLM-driven pipeline. It evaluates agent harnesses, foundation models and manipulation tools. Structured prior-interaction representations add 4.9 points of full-sequence success over a keyframe-only baseline. Privileged object pose adds 21.1 points to Code-as-Policy, and VLA slightly outperforms it.

- **[LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?](https://arxiv.org/abs/2611.36670)**  
  Yuxiang Xie, Chenyu Zhang, Ho-Jui Fang, Enqiao Lu, et al. · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.36670)]  
  Benchmark of 40 manipulation tasks with hidden traps, with agent and robot harnesses over one MCP interface. It separates clean success, in-attempt repair and cross-attempt recovery. Diagnosing the hidden cause is the main bottleneck for frontier agents. VLA and WAM policies show limited recovery. Releases over 6 million labeled replay frames with reasoning traces.

- **[ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds](https://arxiv.org/abs/2611.32649)**  
  Qingle Liu, Jieming Li, Pei-lin Li, Shenghan Zheng, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32649)] [[Code](https://github.com/ICLWorld/ICLWorld)] [[Project](https://iclworld.github.io)] ![GitHub stars](https://img.shields.io/github/stars/ICLWorld/ICLWorld?style=social)  
  Online benchmark with 30 environments, 630 demonstration videos and 160 tasks with counter-intuitive rules, plus the UIverse harness, covering computer use and robot use. Across six frontier models, the strongest agents succeed on 82% and 76% of computer-use runs but 27% and 26% of robot-use runs.

- **[RoboARC: Physical Puzzles for Robotic Manipulation under Spatial Constraints](https://arxiv.org/abs/2611.33390)**  
  Qineng Wang, Jianwen Lyu, Pingyue Zhang, Reuben Tan, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33390)] [[Project](https://roboarc.embodied-first-exam.ai)]  
  Benchmark of 90 tasks in six constraint types on three robots in MuJoCo, with Privileged and Standard regimes. Seven coding agents and four VLA policies are evaluated. The best agent, GPT-6 Astra in Codex, solves 86% of tasks in the Privileged regime and 43% in the Standard regime. The four zero-shot VLA policies solve none of their 18 one-arm puzzles.

- **[RUIBench: What Makes a Good Robot-Use Interface?](https://arxiv.org/abs/2611.31115)**  
  Yanzhe Chen, Zhijun Cao, Zechen Bai, Wenzheng Zeng, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31115)] [[Code](https://github.com/showlab/RUIBench)] [[Project](https://showlab.github.io/RUIBench)] ![GitHub stars](https://img.shields.io/github/stars/showlab/RUIBench?style=social)  
  Introduces RUIBench (30 manipulation tasks in five suites) and RUIKit, which crosses six action abstractions with two interaction forms into 13 interfaces. In simulation, changing only the interface shifts a frontier agent's success from 45% to 81%, and a fine-tuned 4B model's from 13% to 47%.

- **[di-omics/lab-automation-evals](https://github.com/di-omics/lab-automation-evals)**  
  di-omics · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/di-omics/lab-automation-evals)] ![GitHub stars](https://img.shields.io/github/stars/di-omics/lab-automation-evals?style=social)  
  Six evaluation tasks for AI agents on liquid handling. In three tasks the agent writes a robot plan that a simulated liquid handler runs and a grader checks, with scripted controls and a plate-reader grader. One blind run per task by Claude Opus 5.5 passed 6 of 6.

- **[$γ$-Scape: An Agent-Centric World for Mobile Embodied Intelligence](https://arxiv.org/abs/2611.27306)**  
  Xiaotao Zhang, Lin Qian, Hao Zhang, Xuanrui Cui, et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27306)]  
  Simulation and benchmark platform where agents compose motion tools and learned skills for navigation-plus-manipulation tasks. BenchForge builds task instances with reference programs and goal evaluators, and an agentic collection harness records contact-rich demonstrations. Benchmarks representative agent systems and demonstrates trace-informed program revision.

- **[Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation](https://arxiv.org/abs/2611.26444)**  
  Yuzhi Huang, Jie Wu, Fanding Huang, Junchao Lin, et al. · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.26444)] [[Code](https://github.com/Mind2Act/Mind2Act_World)] ![GitHub stars](https://img.shields.io/github/stars/Mind2Act/Mind2Act_World?style=social)  
  Benchmark of 30 simulated manipulation tasks in five domains, split into Mind, Act and Mind2Act views, with a diagnosis harness. Evaluates multimodal agents, VLAs and world-action models. The strongest agent succeeds in 52.7% of Mind and 39.0% of Act episodes but only 12.0% of Mind2Act episodes.

- **[RoboSmith](https://github.com/ZJLi2013/RoboSmith)**  
  ZJLi2013 · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/ZJLi2013/RoboSmith)] ![GitHub stars](https://img.shields.io/github/stars/ZJLi2013/RoboSmith?style=social)  
  Turns a scene into simulated exam tasks for agentic robots and VLAs, with a success test hidden from the system under test and contact monitoring, on AMD ROCm. The built-in Franka pick-and-place pipeline is certified 10/10 on die and mug and 9/10 on block in the open-table scene. One external LLM agent certified on that task.

- **[RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop](https://arxiv.org/abs/2611.23855)**  
  Massachusetts Institute of Technology · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.23855)] [[Code](https://github.com/ghadinehme/RoboBuilder)] [[Project](https://ghadinehme.com/robobuilder.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/ghadinehme/RoboBuilder?style=social)  
  Benchmark in which coding agents co-design a robot's hardware and program from standard parts, motors and a 3D-printed part. Designs passing in simulation are built and tested physically. Four frontier coding agents, ten obstacles: 66% of simulated passes hold in the real world; shown a video of a real failure, agents remove 72% of level-1 and level-2 failures.

- **[mll-lab-nu/embodied-first-exam-realrobot](https://github.com/mll-lab-nu/embodied-first-exam-realrobot)**  
  mll-lab-nu · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/mll-lab-nu/embodied-first-exam-realrobot)] ![GitHub stars](https://img.shields.io/github/stars/mll-lab-nu/embodied-first-exam-realrobot?style=social)  
  Protocol and SOP-backed tasks for evaluating AI coding agents such as Claude Code and Codex on real robots. Within a time limit the agent writes a program and controls the robot through an HTTP API (eai-standard/3.0). Labs supply one robot driver file. The same tasks run in simulation in Embodied First Exam.

- **[LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115)**  
  Qinfeng Zhu, Weiguang Zhao, Ke Sun, Xihao Guo, et al. · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.14115)] [[Code](https://github.com/zhuqinfeng1999/LEASH)] ![GitHub stars](https://img.shields.io/github/stars/zhuqinfeng1999/LEASH?style=social)  
  Introduces RoboRisk, 92 simulated and 13 physical-robot tasks across five safety categories, and LEASH, a safety harness with task, action and commit gates. Six foundation models show high harm rates; LEASH reduces harm across all six while largely preserving task completion.

- **[Embodied First Exam](https://arxiv.org/abs/2611.12177)**  
  Kangrui Wang, Qineng Wang, Changhe Chen, Pingyue Zhang, et al. · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.12177)] [[Code](https://github.com/mll-lab-nu/embodied-first-exam)] ![GitHub stars](https://img.shields.io/github/stars/mll-lab-nu/embodied-first-exam?style=social)  
  Agent-native evaluation framework with 1,156 tasks in 35 suites on 47 robots, where coding agents choose direct control, code, or training a policy. On 456 core tasks, the strongest of eight agents, GPT-6 Astra in Codex, reaches 34% in the Standard Setting.

- **[When Coding Agents Get Arms: Safety Risks Across the Digital-Physical Boundary](https://arxiv.org/abs/2611.11438)**  
  Yiming Sun, Mi Zhang · *Preprint* · 2026-11-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11438)]  
  ArmedAgent benchmark evaluates robustness, malicious use and indirect prompt injection for coding agents doing zero-shot robot control, across 36 tasks in 5 scenarios in simulation, validated on a physical arm. Testing several frontier models including GPT-6-Astra shows substantial safety risks.

- **[RoboARCade: Benchmarking Agentic Robot Control](https://arxiv.org/abs/2611.08209)**  
  Stanford University · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.08209)]  
  Benchmark of long-horizon manipulation tasks across three embodiments on a MuJoCo backend, testing in-context adaptation, memory and precise control. GPT-6 Astra scores 49.8% versus 43.6% for Claude Fable 5.1; one in-context demonstration raises Astra from 53.5% to 73.0% on a five-task subset.

- **[Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement](https://arxiv.org/abs/2611.08318)**  
  Wenbo Huang, Jianxin Bi, Shunyu Yang, Ruiyang Si, et al. · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.08318)] [[Project](https://dagroup-pku.github.io/PyRUA-Lean/RSIJudge)]  
  Controlled experiments show that exposing benchmark success criteria to a self-improving coding agent yields higher success under the given criteria, but the advantage disappears when criteria change slightly, and skills transfer poorly across tasks. Proposes instruction-faithful criteria as a better measure.

- **[VABAR: A Variational Automation Benchmark for Agentic Robotics](https://arxiv.org/abs/2611.06881)**  
  UC Berkeley · *Preprint* · 2026-11-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.06881)] [[Project](https://berkeleyautomation.github.io/vabar-website/)]  
  Open simulation benchmark on the Newton physics engine with six manipulation task classes, difficulty tiers, 33 generalizable skills and human-authored reference solutions. Proposes design criteria for agentic robotics benchmarks; baselines use the Graph-as-Policy harness and Isaac Lab Arena.

- **[Robo-SWE: An Executable Issue-Resolution Dataset Mined from Robot Software Repositories](https://arxiv.org/abs/2611.16116)**  
  *Preprint* · 2026-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16116)]  
  Dataset of 236 executable issue-resolution tasks mined from merged pull requests in 28 public robotics repositories across four domains, including ROS 2 systems and simulation and physics engines. It evaluates coding agents on domain-specific robot software.

- **[SO-101 Bench: Accessible Spatial Manipulation](https://arxiv.org/abs/2610.36420)**  
  Truman Hickok · *Preprint* · 2026-10-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.36420)] [[Code](https://github.com/5hadytru/so101_bench)] [[Project](https://so101-bench.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/5hadytru/so101_bench?style=social)  
  Simulated benchmark on an Isaac Lab twin of a real SO-101, with 138 objects and 916 evaluation episodes. Across nine VLAs and world-action models the best score near 61%; an LLM agent that writes code and hands grasping to a learned policy scores 83.2%.

- **[EmbodiedLab: Benchmarking Embodied Agents That Act to Know](https://arxiv.org/abs/2610.35385)**  
  HexaFuture Inc. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.35385)] [[Code](https://github.com/HexaFuture/EmbodiedLab)] ![GitHub stars](https://img.shields.io/github/stars/HexaFuture/EmbodiedLab?style=social)  
  30 quantitative science experiments in five disciplines on 14 apparatus platforms, where a robot must act to learn parameters resampled per instance. Six frontier models in coding agents are tested; with native control even the strongest agent succeeds less than half the time.

- **[RobotAgentBench: Towards Open-world Robot Autonomy](https://arxiv.org/abs/2610.34649)**  
  Lingjun Mao, Jinglin Cao, Lukun He, Wenpeng Xu, et al. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.34649)] [[Project](https://aetherlabsai.github.io/RobotAgentBench/)]  
  Benchmark of 50 household layouts built through a real-to-sim pipeline, with 90 atomic, 18 short-horizon, 8 long-horizon and 4 open-ended tasks, evaluating task discovery, context reasoning, manipulation, failure recovery and robustness. Compares standalone VLA/WAM models with robot-agent architectures.

- **[Large Multimodal Models for Direct Robot Control: GPT-6 as a Beginning](https://arxiv.org/abs/2610.28259)**  
  Youwei Zhou, Bohan Hou, Yankai Fu, Yaoxu Lyu, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.28259)]  
  Evaluates GPT-6 Astra in closed-loop manipulation through a lightweight agent framework: depth perception, embodied in-context learning and tactile understanding, then five benchmarks. Scores 26.92% on RoboDojo and 76.0% on RoboTwin 2.0, and 11.1% zero-shot on the new LIBERO-GeoMotion; real-robot tests show precision and latency gaps.

- **[RoboARC: Physical Puzzles for Robotic Manipulation under Spatial Constraints](https://github.com/mll-lab-nu/RoboARC)**  
  Northwestern University · *GitHub* · 2026-10-19 · `💻 code / results`  
  [[Code](https://github.com/mll-lab-nu/RoboARC)] ![GitHub stars](https://img.shields.io/github/stars/mll-lab-nu/RoboARC?style=social)  
  Benchmark of 90 physical-puzzle manipulation tasks under spatial constraints, run on three robots in MuJoCo. Each task has a Privileged and a Standard regime. The release includes benchmark tasks, simulator source, an image recipe and agent runs on Hugging Face. It is a suite of the Embodied First Exam.

- **[Winniechen2002/Embodied-Playground](https://github.com/Winniechen2002/Embodied-Playground)**  
  Winniechen2002 · *GitHub* · 2026-10-16 · `💻 code / results`  
  [[Code](https://github.com/Winniechen2002/Embodied-Playground)] ![GitHub stars](https://img.shields.io/github/stars/Winniechen2002/Embodied-Playground?style=social)  
  Long-horizon agentic robotics benchmark on MuJoCo, Isaac Lab and ManiSkill covering physical, strategic and spatial reasoning tasks. Agents receive observations and send actions through a Python SDK; benchmarks include EP-20, EP-100 and a 410-task full test with access levels and Pass@k reporting.

- **[Has GPT-6-Astra Achieved Embodied Intelligence?](https://arxiv.org/abs/2610.22471)**  
  SenseNova, Joint Research Team, Zhongang Cai, Ziang Cao, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22471)] [[Code](https://github.com/OpenSenseNova/SenseNova-RoboRSI)] ![GitHub stars](https://img.shields.io/github/stars/OpenSenseNova/SenseNova-RoboRSI?style=social)  
  Evaluates standalone GPT-6-Astra on 12 benchmarks with in-context learning from demonstrations and extended step budgets, ablates harnesses combining it with a π0.5 controller, tests 8 real robot configurations, and prototypes a benchmark without in-domain demonstrations that runs a world clock during deliberation.

- **[SEAR: Self-Evolving Agentic Robotics](https://arxiv.org/abs/2610.18792)**  
  Xinyi Wang, Bangzheng Li, Hanyu Wang, Lin Zhang, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18792)]  
  Framework and benchmark with controls separating retained experience from repeated attempts. Agents run as code-as-policy, agent-as-policy or VLA auto-researcher. Across seven frontier models, 330 simulated and five physical tasks, control code and shared routines transfer across tasks and simulators while task-specific solutions do not.

- **[Video2World: Benchmarking Coding Agents for Interactive World Modeling from Embodied Videos](https://arxiv.org/abs/2610.04432)**  
  Jinzhou Tang, Zijun Zhang, Jing Yang, Yuchen Yan, et al. · *Preprint* · 2026-10-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.04432)] [[Project](https://aetherlabsai.github.io/Video2World)]  
  Benchmark of 222 reconstruction instances from 189 robot and human demonstration videos, scoring geometric fidelity, dynamic fidelity and functional correctness of simulators built by coding agents. Evaluating 9 systems, task success rises from below 5% to over 15% beginning with Claude Opus 5.

- **[Are Frontier VLM Agents Ready to Be Robot Generalists? An Empirical Study with the Embodied Agent Arena](https://arxiv.org/abs/2610.00854)**  
  Haojian Huang, Pukun Zhao, Zexi Li, Yehang Zhang, et al. · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.00854)] [[Code](https://github.com/embodied-agent-arena/embodied-agent-arena)] [[Project](https://embodied-agent-arena.github.io/embodied-agent-arena/)] ![GitHub stars](https://img.shields.io/github/stars/embodied-agent-arena/embodied-agent-arena?style=social)  
  Evaluates ten VLM agents across Geometry, Spatial Reasoning, Affordance, Task Planning and Manipulation with 1,000 cases from 32 sources plus GeoProbe, a 168-case geometry benchmark, using a minimal harness. Closed-weight models lead all five domains; open-weight models trail on planning and manipulation.

- **[RLE-Bench: A Qualifying Exam for Coding Agents as Robot Learning Engineers](https://arxiv.org/abs/2609.34210)**  
  Haitong Ma, Chenxiao Gao, Rushi Qiang, Bo Dai, et al. · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.34210)] [[Code](https://github.com/RLE-Bench/RLE-Bench)] [[Project](https://rle-bench.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/RLE-Bench/RLE-Bench?style=social)  
  Benchmark of robot-learning tasks across four development workflows: interactive control, policy learning, perception and estimation, and mechanical design. Task-specific metrics are aggregated into an RLE Index with workflow capability profiles, plus case studies of coding-agent behavior.

- **[CodeActionBench: Evaluating Agentic Code-as-Policy for Embodied Manipulation](https://arxiv.org/abs/2609.33807)**  
  Yiheng Lyu, Xueying Jiang, Wenhao Li, Shijian Lu, et al. · *Preprint* · 2026-09-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.33807)] [[Project](https://codeactionbench.org)]  
  25 manipulation tasks evaluated through agentic Code-as-Policy with a shared robot API and a hidden physical-outcome verifier. Across nine configurations and 675 attempts, success ranges from 2.7% to 73.3%; GPT-6 Astra with Codex CLI solves 22 of 25 tasks at least once in three attempts.

- **[EmbodiedSWE: Coding Agents for Long Horizon Dexterous Robotics](https://arxiv.org/abs/2609.27308)**  
  Zeyu Shen, Haoxiang You, Yilang Liu, Zhicheng Zheng, et al. · *Preprint* · 2026-09-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.27308)] [[Code](https://github.com/EmbodiedSWE/EmbodiedSWE)] ![GitHub stars](https://img.shields.io/github/stars/EmbodiedSWE/EmbodiedSWE?style=social)  
  EmbodiedSWE-Bench covers contact-rich, deformable and long-horizon simulated tasks needing up to half an hour of interaction; EmbodiedSWE-Gen expands one agent solution into diverse trajectories to train a VLA, whose performance improves with more demonstrations and which completes a long-horizon real-robot task.

- **[Grounded-Intelligence-Initiative/agentic-robotics-benchmark](https://github.com/Grounded-Intelligence-Initiative/agentic-robotics-benchmark)**  
  Grounded-Intelligence-Initiative · *GitHub* · 2026-09-08 · `💻 code / results`  
  [[Code](https://github.com/Grounded-Intelligence-Initiative/agentic-robotics-benchmark)] [[Project](https://agentic-robotics-benchmark.org)] ![GitHub stars](https://img.shields.io/github/stars/Grounded-Intelligence-Initiative/agentic-robotics-benchmark?style=social)  
  Benchmark placing an autonomous agent in a sandboxed robotics task and scoring the artifact it leaves, such as a controller, plan, design or generated code, with a hidden grader on hidden seeds. Built on the ALE engine; tasks are organized by platform.

- **[When Prompts Control Robots: Prompt Injection Attacks in Multi-Agent Robotic Systems](https://arxiv.org/abs/2608.00747)**  
  Neha Nagaraja, Amisha Bagari, Hayretdin Bahsi · *Preprint* · 2026-08-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2608.00747)]  
  Evaluates direct and perception-channel prompt injection against an LLM-based multi-agent robotic system in single- and multi-agent settings. Attacks induce adversarial actions, reduce task completion and propagate across agents through shared prompt structures; also analyzes how architecture changes affect attack success.

- **[CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation](https://arxiv.org/abs/2603.22435)**  
  NVIDIA, UC Berkeley, Stanford University, Carnegie Mellon University · *ICML 2026* · 2026-03-25 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2603.22435)] [[Code](https://github.com/capgym/cap-x)] [[Project](https://capgym.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/capgym/cap-x?style=social)  
  Open framework with CaP-Gym (39 tasks across Robosuite, LIBERO-PRO and BEHAVIOR) where agents control robots by generating Python, CaP-Bench (8 tiers, single- and multi-turn), the training-free CaP-Agent0, and CaP-RL, which post-trains the coding model with GRPO.

</details>

## 🌍 Data & Environments

*Resources for agentic robots.*

<details>
<summary><b>27 entries</b></summary>

- **[Litchi: A Multiscale Agentic Simulator for Physical AI](https://arxiv.org/abs/2612.38163)**  
  Litchi AI Team · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.38163)]  
  An agentic simulator in which coding agents build worlds, add physics, calibrate against measurements and develop policies. It has three environment suites (Litchi-Pangea, Litchi-Agora, Litchi-Forge) on the LitchiCore engine. Over 75 tasks, the share needing a new solver fell from 68% to 24%. Sim-trained policies succeeded in 30/30, 19/20 and 8/10 held-out real-world trials.

- **[Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment](https://arxiv.org/abs/2612.34431)**  
  Yongzheng Lai, Tao Wang, Kaiyuan Liu, Hengyu Zhang, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.34431)] [[Code](https://github.com/unisis-lab/unisis)] ![GitHub stars](https://img.shields.io/github/stars/unisis-lab/unisis?style=social)  
  Open-source platform for coding agents and robotics researchers with a shared Python API, a JSON command line and five domain skills. In a Franka reaching test, final end-effector positions differed by at most 0.17 mm across Genesis, MuJoCo and Newton. SolverSteel cut arm tracking RMSE by 24.4% vs SolverXPBD on Newton.

- **[CodeMotion: Agentic, Teleop-Free Humanoid Loco-Manipulation Data Generation with Human Motion Priors](https://arxiv.org/abs/2612.32134)**  
  Hyun Bin Kim, Xinying Guo, Zhe Li, Xichen Yuan, et al. · *Preprint* · 2026-12-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32134)]  
  An LLM coding agent splits a task into sub-tasks, prompts a human-motion model, searches for contacts, and writes a program on a whole-body tracker; successful episodes become training data. On SIMPLE and LocoManiLab, policies trained on this data match or outperform policies trained on the same number of teleoperated episodes.

- **[InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.29980)**  
  Yufei Zhu, Runyi Yu, Yinhuai Wang, Xingyu Chen, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29980)]  
  A simulation harness where a coding agent writes programs over a growing skill library to synthesize humanoid loco-manipulation data. A vision-language critic reviews rollouts and the agent turns critiques into checks. The agent wrote over 60 task programs for G1 and H2 and produced over 70 h of checked G1 data. Hand-object penetration drops from 30-47% to under 1% of frames.

- **[Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution](https://arxiv.org/abs/2612.26114)**  
  Jin Cao, Wenkun He, Shixun Huang, Haonan Ge, et al. · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26114)] [[Project](https://jin-cao-tma.github.io/narcissus/)]  
  Open-source framework that builds digital twins from robot video and known robot geometry, with rigid and deformable contact physics and real-feedback calibration. An unmodified π0.5 policy runs zero-shot in the twins. A harness-equipped coding agent passes physics and visual checks that the base model fails. Failure-driven rule evolution solves tile assembly in simulation without weight updates.

- **[InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930)**  
  InSpatio Team, Bo Xu, Buqing Nie, Chupeng Liu, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21930)]  
  An open-source real-to-sim-to-real system that builds calibrated workcell twins and physics-checked assets. Simulated demonstrations train VLA and world action models, while coding agents write and verify training-free control policies in simulation. All three paradigms are deployed on a real dual-arm robot without real demonstrations. It releases a library of over 1,000 supermarket product assets.

- **[PhysHow: Grounding Procedural Knowledge into Physical Experience](https://arxiv.org/abs/2612.17324)**  
  Jieneng Chen, Ruihong Shen, Chengxin Qian, Evans Han et al. · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17324)] [[Code](https://github.com/PhysHow/PhysHow)] ![GitHub stars](https://img.shields.io/github/stars/PhysHow/PhysHow?style=social)  
  From online procedural guides, a coding agent writes the simulation scene, subgoals with safety constraints, and interaction rules. It revises them from simulation diagnostics until the environment passes a physical fail-to-pass check. Over 90% of environments are physically valid, and the method yields PhysHow-Studio, 500 environments. Frontier agentic policies reach at most 28.9%. Practice raises success on unseen tasks from 25.0% to 37.5%.

- **[dorobot-org/arp-sdk](https://github.com/dorobot-org/arp-sdk)**  
  dorobot-org · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/dorobot-org/arp-sdk)] ![GitHub stars](https://img.shields.io/github/stars/dorobot-org/arp-sdk?style=social)  
  Experimental prototype of the Agentic Robot Protocol (ARP). It provides a Rust/Python execution SDK and fail-closed robot-gateway, MCP adapter and WebSocket adapter services for mobile bases and robot arms. Demos cover Isaac Sim, AgiBot X2/A2, Unitree G1, SO-101 and ReBot B601-RS. Its wire contracts are working drafts that may change.

- **[The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real](https://arxiv.org/abs/2612.14294)**  
  Sookwan Han, Junsu Kim, Sihun Lim, Hoseung Choi, et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14294)]  
  Room cameras record people interacting without wearables for sessions of up to 13.8 hours. Each session is rebuilt as a physics twin with posed 3D bodies and objects. A coding agent writes humanoid controllers that pick the box people point at. On a physical humanoid the policy greets a person in every trial and picks the pointed-at box in two of five.

- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498)**  
  MARS Lab, Nanyang Technological University · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11498)] [[Project](https://humanoidworld.github.io/)]  
  A sim-to-real humanoid benchmark with 50 reconstructed real scenes, 1K assets built by a coding agent, and 100 tasks. A coding agent also generates physically verified demonstrations. Imitation-learning, VLA and world action models struggle with long-horizon and dexterous tasks.

- **[USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411)**  
  Chuanrui Zhang, Duomin Wang, Zaijia Yang, Lu Shi, et al. · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.03411)] [[Code](https://github.com/NVlabs/USDCraft)] [[Project](https://nvlabs.github.io/USDCraft/v2/)] ![GitHub stars](https://img.shields.io/github/stars/NVlabs/USDCraft?style=social)  
  A coding agent writes executable part programs that type each object part as a rigid body, rod, shell or volume. A self-improving loop keeps fixes for simulation failures as stability rules and validation checks. Introduces the DailyAct benchmark. Reports more stable and functional objects than prior generators, and sim-trained policies on generated deformables transfer to a real robot.

- **[ORCAs: Orchestrated Coding Agents for Scalable Demonstration Generation via Planning Program Synthesis](https://arxiv.org/abs/2612.00846)**  
  The University of Tokyo; NVIDIA Japan · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.00846)]  
  Coding agents build and repair TAMP experts from language instructions and simulator state, without source demonstrations. Reports 92.7% mean program success on LIBERO-PRO and higher success than CaP-Agent0 and RATs on four tasks. Generates 1,000 demos per task in 110 min on average. Policies trained on this data reach 85% across two real tasks.

- **[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)**  
  Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41797)] [[Code](https://github.com/vlm-as-policy/RoMA)] [[Project](https://vlm-as-policy.github.io/RoMA)] ![GitHub stars](https://img.shields.io/github/stars/vlm-as-policy/RoMA?style=social)  
  A VLM coding agent synthesizes 5,000 executable simulation environments with verified success checks. RoMA-27B is post-trained in them and plans primitive actions. Scaling from 100 to 5,000 environments lifts LIBERO-Pro success from 11.07% to 56.07%. It reaches 39.3% on RoboLab-120 and 76.7% over 30 real-world trials.

- **[RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation](https://arxiv.org/abs/2611.37700)**  
  Haifeng Zhang, Yuchen Wang, Yuchen Bian, Ningze Qi, et al. · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37700)]  
  Framework that generates whole-home simulation scenes from real floorplans. A coding agent writes each task as a program to produce long-horizon trajectories without human demonstrations. It saves a scene in 91.7% of 60 attempts. On the Unitree G1 the generation pass rate is 87.3%, at about $70 of API fees per hour of data.

- **[DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](https://arxiv.org/abs/2611.34671)**  
  Ruixiang Wang, Xinyue Yao, Xuanning Zhou, Yueci Deng, et al. · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.34671)] [[Code](https://github.com/RobbinW/DemoFoundry)] [[Project](https://robbinw.github.io/DemoFoundry-Web)] ![GitHub stars](https://img.shields.io/github/stars/RobbinW/DemoFoundry?style=social)  
  Coding agents build real-proxy video pairs to train a video renderer and write executable interaction programs that run in a physics simulator to produce proxy videos with aligned actions. The renderer converts these into photorealistic observations. Policies trained on the generated demonstrations outperform raw-simulation training and approach training on an equal number of real demonstrations.

- **[EmbodiedStudio: A Task-Driven Simulation Generation Platform for Embodied Learning and Evaluation](https://arxiv.org/abs/2611.32534)**  
  Yang Zhao, Xubo Yang · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32534)]  
  Task-driven simulation generation platform in which a coding agent jointly authors scene, task, robot-behavior and rubric programs under closed-loop simulation feedback and independent review. Reports improved task readiness, rubric faithfulness and physical stability across scene generation, rubric evaluation, ablation and learning studies. Execution experience is used for policy adaptation.

- **[RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments](https://arxiv.org/abs/2611.31002)**  
  Jinkun Liu, Yingze Wang, Situ Wang, Deyao Hong, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31002)] [[Project](https://lab.einsia.ai/robo-universe/)]  
  Introduces 10,807 resettable, verifiable physics environments built from real-world videos via a Real2Sim pipeline, with a Harbor-compatible harness. Across 11 models on a 500-task held-out benchmark, frontier models reach 85.8% success and open-source models 2.6% to 10.0%. Fine-tuning Qwen3.6-35B-A3B raises success from 0.8% to 21.2%.

- **[Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation](https://arxiv.org/abs/2611.31098)**  
  Jinzhong Gu, Jiakai Chen, Xinyi Cao, Yan Shen, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31098)] [[Code](https://github.com/real2worlds2real/real2worlds2real)] ![GitHub stars](https://img.shields.io/github/stars/real2worlds2real/real2worlds2real?style=social)  
  A tool-orchestration harness in which an agent builds digital twins and digital cousins from limited visual observations, then coordinates data generation, policy learning and refinement from rollout feedback. Validated procedures are distilled into reusable skills. Reports real-world policy transfer and improved world-building efficiency with skill reuse.

- **[Alloy: A Multi-Material Physics Engine for Robot Learning](https://arxiv.org/abs/2611.16312)**  
  Pranay Gupta, Deepanshu Rohilla · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16312)] [[Code](https://github.com/argonrobotics-ai/alloy)] ![GitHub stars](https://img.shields.io/github/stars/argonrobotics-ai/alloy?style=social)  
  Open-source engine on Newton, MuJoCo Warp and Warp where rigid robots, cloth, cables, liquids, granular material and soft bodies share one scene. Documentation ships in the package and the engine is exposed as MCP tools; agents with no prior exposure trained walking, cable handling and pouring policies on one GPU.

- **[BWM-Forge: Agentic World Programming for Embodied Intelligence](https://arxiv.org/abs/2611.16221)**  
  BWM Team · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16221)]  
  A multi-agent harness where a coding agent builds editable Blender scene programs for robot assets, motion and cameras; rendered proxy videos guide a video generation model, with an experience repository for reusable rules. Evaluated on 15 tasks across five robot types against LingBot-World Base Cam.

- **[PyRUA-DataFarm: LLM Agent as a Cost-Efficient Teleoperator for Real-Ready Robot Data](https://arxiv.org/abs/2611.05320)**  
  Kewei Zhang, Juncheng Ma, Guodong Lv, Duomin Wang, et al. · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05320)] [[Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/DataFarm)] [[Project](https://dagroup-pku.github.io/PyRUA-Lean/DataFarm)]  
  A coding agent rebuilds a task in simulation from one calibration episode, writing the scene, expert controller and success judge; a video model renders photographic views. On five real tasks, policies trained only on farm data match teleoperation-trained ones (93 vs 84 successes in 100 trials).

- **[Gym-Anything for Robotics: Scaling physical simulations with digital agents](https://arxiv.org/abs/2610.40565)**  
  Pranjal Aggarwal, Sean Welleck · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40565)] [[Project](https://gym-anything.github.io/robotics)]  
  Coding agents create robotics simulations through an adversarial creation-audit loop, yielding RoboWorld with 25 test and 175 training RL environments. Frontier models fail every test task (average reward 0.06); in-context learning, privileged teachers and code-policy demonstrations to train π0.5 each improve performance.

- **[SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745)**  
  Luke Hollis, Tianxing Fan, Heng Yang · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.34745)]  
  Coding agents coordinate reconstruction, physical modeling and simulator-based visual repair to turn 3DGS, photogrammetry, LiDAR and 4D captures into simulation environments, plus scripted demonstrations. On a GraspClutter6D scene its best F1 at 1 cm is 60.75% versus 6.9% for SimFoundry.

- **[WorldMirror: Agentic Real-to-Sim Generation of Interactive Worlds from In-the-Wild Robot Demonstrations](https://arxiv.org/abs/2610.31834)**  
  Tianling Xu, Weijie Wan, Honghao Su, Kailun Su, et al. · *Preprint* · 2026-10-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.31834)]  
  A coding agent decomposes the scene, orchestrates image and 3D generation tools and refines an executable world program with verification feedback, using a camera-pose-anchored representation. Experiments on DROID show interactive digital twins preserving the physical validity of recorded robot trajectories.

- **[NeoWorld-3: From Pixels to Code-Defined Physical Worlds](https://arxiv.org/abs/2610.27690)**  
  Eachen Soong, Zijian Niu, Haoran Xu, Yihong Dong, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.27690)]  
  Coding-agent framework reconstructing interactive 3D worlds as tunable executable programs, with NeoSDK and NeoMCP exposing geometry, refinement and physics validation as tool-callable APIs. Manipulation trajectories planned in the reconstructed twins execute zero-shot on a physical dual-arm robot.

- **[RoboSimStudio: An Interactive Toolkit for Human and Agent Rapid Real2Sim of Robot Manipulation Tasks](https://arxiv.org/abs/2610.18835)**  
  UC Berkeley · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18835)] [[Project](https://robosimstudio.github.io)]  
  Interactive toolkit on the Newton physics system that makes solver, contact model and physical parameters explicit and editable for humans and coding agents. Case studies cover human-guided real2sim with visual and force feedback and agentic Real2Sim2Real.

- **[DeformSmith: Physics Harness-Guided Hierarchical Generation of Deformable Assets for Robot Manipulation](https://arxiv.org/abs/2609.18620)**  
  Can Li, Jie Gu, Zishun Deng, Jingmin Chen, et al. · *Preprint* · 2026-09-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.18620)] [[Code](https://github.com/CAN-Lee/DeformSmith)] [[Project](https://can-lee.github.io/deformsmith-web/)] ![GitHub stars](https://img.shields.io/github/stars/CAN-Lee/DeformSmith?style=social)  
  Hierarchical agentic construction under a shared physics-grounded harness generates deformable assets from text or a single image, testing and refining geometry, physical models and robot interaction. Reports better visual quality and physical plausibility than PhysGen3D, PhysGM and PhysX-Omni, and supports synthesis of manipulation data.

</details>

## ⚖️ Agents vs Trained Policies

*Head-to-head studies.*

<details>
<summary><b>12 entries</b></summary>

- **[Old Ideas, New Authors: Agent-Tuned Grasp Programs Rival Learned Models](https://arxiv.org/abs/2612.50692)**  
  University of Minnesota Twin Cities · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50692)] [[Project](https://rpm-lab-umn.github.io/graspprog/)]  
  A coding agent writes GraspProg, a neural-network-free grasp program (about 140 tuned parameters) that fits superquadrics and ranks antipodal grasps. It is compared with the learned GraspGen. On FetchBench clutter fetching it succeeds on 58.0% of tasks against 53.4%. It is level with GraspGen on a real robot (25 placements). The agent-written SuperQProg reaches IoU 0.843 against 0.718 for SuperFlex.

- **[CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](https://arxiv.org/abs/2612.42946)**  
  Sunny Raj, Sumit Kumar Jha · *Preprint* · 2026-12-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.42946)] [[Code](https://github.com/sunnyraj10411/CRANE)] ![GitHub stars](https://img.shields.io/github/stars/sunnyraj10411/CRANE?style=social)  
  An off-the-shelf VLM controls an SO-101 arm through an agent harness of high-level functions, using one wrist camera and one demonstration per object. On the ten VLA-REPLICA tasks it succeeds in 120 of 150 trials (0.80), against 0.53 for the best fine-tuned VLA. It transfers to a second arm and a new site without retraining.

- **[Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment](https://arxiv.org/abs/2612.22941)**  
  Manyuan Zhang, Pingrui Zhang, Jinjia Lin, Guanglu Wan, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22941)] [[Code](https://github.com/manyuan97/spar)] ![GitHub stars](https://img.shields.io/github/stars/manyuan97/spar?style=social)  
  SPAR trains a VLM from Qwen3.5-9B as a native robot-use agent. The stages are continual pre-training, multi-task co-SFT, multi-turn agentic RL, and edge deployment. SPAR-9B reaches 99.55% on LIBERO (zero-CoT) and 80.25% on OOD LIBERO-Pro (+27.0 pp over pi_0.5). It scores 12.27% on dual-arm RoboDojo and runs at 92.0 ms/step on one RTX 5090D.

- **[Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents](https://arxiv.org/abs/2612.21840)**  
  Dengming Zhang, Jun-Tao Tang, Kengyi Wang, Xiru Hu, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21840)]  
  TurboRUA scales down tool-free robot-use agents using SFT on teacher, expert and student trajectories, online RL with progress and efficiency signals, and test-time context management. The 4B model uses 344 A100 GPU-hours and reaches 74.7% on LIBERO, against 74.4% for 27B PEAR, while running 3.6x faster on a single consumer GPU. It also compares tool-free with tool-augmented agents.

- **[What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark?](https://arxiv.org/abs/2612.17522)**  
  StarVLA Community · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17522)] [[Code](https://github.com/starVLA/starRoboEval)] [[Project](https://starvla.github.io/blogs/starRoboEval/)]  
  starRoboEval runs each simulation benchmark as a service on a separate host. The agent receives instructions, camera images and robot state. The GPT-6-Astra policy, with one prompt and no tuning, was tested on 14 benchmarks. It scored below the published reference on 11 of 12, including 34.5% vs 99.9% on LIBERO. On VLN-CE it reached 84.2% (314 of 373 routes).

- **[Pixel Code Policy: Discovering Simple Visuomotor Programs from Demonstrations](https://arxiv.org/abs/2611.40331)**  
  Columbia University, University of Illinois Urbana-Champaign · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40331)] [[Project](https://jianghanxiao.github.io/pixel-code-policy/)]  
  Coding agents generate pure-code visuomotor policies from dozens of expert demonstrations, with no neural networks at inference and under 19 ms per call on a CPU. On 15 real-world tasks and all 50 RoboTwin 2.0 tasks, they achieve higher average success than the compared neural policies.

- **[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)**  
  Yuxiang Lai, Jike Zhong, Yu-Jhe Li, Lan Wang, et al. · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.34778)] [[Code](https://github.com/google-research/x-as-policies)] ![GitHub stars](https://img.shields.io/github/stars/google-research/x-as-policies?style=social)  
  Evaluates over 470,000 rollouts across eight simulation benchmarks, six VLMs and 15 VLA/WAM checkpoints in seven controlled studies of policy-harness design for VLM robot-use agents. The reference recipe X-Harness lifts base policies by up to +42.8 points across memory, reasoning and domain shifts without weight updates.

- **[One Policy for 100 Household Tasks: Our Solution for the 2026 BEHAVIOR Challenge](https://arxiv.org/abs/2611.14432)**  
  Ilia Larchenko, Gleb Zarin, Atindra Nair, Keerti Manney, et al. · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.14432)] [[Code](https://github.com/Robot-Learning-Collective/behavior-1k-solution-2026)] ![GitHub stars](https://img.shields.io/github/stars/Robot-Learning-Collective/behavior-1k-solution-2026?style=social)  
  A single π0.5-based VLA solves 100 BEHAVIOR tasks (mean Q 0.392, 9th place); 14 tasks are routed to a GPT-6 Astra coding agent using observation and motion tools. On those 14 tasks Astra's mean Q is 0.639 against 0.108 for the learned policy.

- **[On Agentic Manipulation Policies](https://arxiv.org/abs/2611.09892)**  
  Chen Chen, Omid Bagherieh, Naveen Nikamanth Appiah Balaji, Jesse T. Gonzalez, et al. · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09892)] [[Project](https://apple-aiml-research.github.io/ml-amp/)]  
  Presents AMP1, a reference harness for generalist AI models commanding manipulators directly, with no demonstrations. On RoboLab-120 it reaches 85.6% zero-shot versus 49.2% and 42.9% for leading VLA and WAM policies; it succeeds in 104 of 108 real-world trials; memory lowers RoboDojo failure rate 4.6x.

- **[Profiling a Frontier Agent with EBench: From Direct Control to Harness with Policy](https://arxiv.org/abs/2610.35832)**  
  Yifei Yao, Yude Zou, Guanbo Jiao, Xing Gao, et al. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.35832)] [[Project](https://internrobotics.github.io/EBench-Astra-Tech-Report/)]  
  Evaluates GPT-6-Astra on EBench under direct control and as a harness that can invoke a post-trained VLA or WAM. Direct control is competitive overall and leads on short-horizon tasks but trails on long-horizon and contact-rich ones; invoking a policy raises success to the level of the strongest policies with lower token cost.

- **[RoboHarness: A Simple Harness Outperforms VLA and World Action Models](https://arxiv.org/abs/2610.14018)**  
  Bince Qu, Wei Chen, Bo Zhang · *Preprint* · 2026-09-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.14018)] [[Code](https://github.com/BinceQu/RoboHarness)] ![GitHub stars](https://img.shields.io/github/stars/BinceQu/RoboHarness?style=social)  
  A robot harness gives LLM agents a visual-geometric control panel with keypoint-constraint tools. With RoboHarness, Qwen3.8-Flash-Next outperforms state-of-the-art VLA models on BEHAVIOR Challenge 2025 tasks; generalization across objects is also evaluated.

- **[Revisiting the "Push-T" Robot Manipulation Task with Agentic Robotics](https://arxiv.org/abs/2608.18227)**  
  UC Berkeley · *Preprint* · 2026-08-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2608.18227)]  
  Claude Code with Fable 5 writes a code policy for Push-T without demonstrations, iterating in simulation. It reaches 100% success using 46% fewer steps than the best diffusion policy trained with 200 human demonstrations, and extends to Push-A to Push-Z and Franka and UR5 simulations.

</details>

## Legend

`📄 peer-reviewed` · `📝 preprint` · `💻 code / results` · `💬 post only`

Click a section's list to open it. Entries are newest first within each section, except historical sections, which read oldest first. Summaries report the source's own numbers and settings. Evidence labels say what kind of source backs an entry, not whether its claims hold. Citation counts, where shown, are from Semantic Scholar (S2), OpenAlex (OA) or Crossref (CR) at the time the entry was added; the sources are not comparable, so read them as orders of magnitude.

## How This List Is Maintained

An automated sweep (daily) checks arXiv, GitHub and the Hugging Face Hub for new work. Entries need to be about agentic robotics or direct groundwork for it. On-topic papers are listed whatever their traction; repositories are listed once they show traction or come from an organization, and young ones are kept on a watch list and re-checked. Categories grow as the field does: a new section opens when work no longer fits the existing ones. Corrections are welcome as issues or pull requests.

## Related Lists

- [soraw-ai/Awesome-Robotics-And-Agentics-Work](https://github.com/soraw-ai/Awesome-Robotics-And-Agentics-Work): 39 stars
- [YanjieZe/awesome-agentic-robotics](https://github.com/YanjieZe/awesome-agentic-robotics): 35 stars
- [w-xb/awesome-agentic-robotics](https://github.com/w-xb/awesome-agentic-robotics): 32 stars
- [jiaming-ai/awesome-agentic-robotics](https://github.com/jiaming-ai/awesome-agentic-robotics): 9 stars
- [XinrunXu/awesome-agentic-robotics-papers](https://github.com/XinrunXu/awesome-agentic-robotics-papers): 3 stars

## Contributing

Contributions are welcome. To add a work, open a pull request that adds one object to [`data/entries.json`](https://github.com/SajjadPSavoji/awesome-agentic-robotics/blob/main/data/entries.json) in the same style as the existing entries, then run `python3 scripts/build.py`. Each pull request is reviewed, and it is merged once its relevance is confirmed. **If you are an author of the work, say so** in the pull request and include the details: affiliation, status (preprint, under review or accepted, and where), links to code and data, and the headline result with its setting. See [CONTRIBUTING.md](https://github.com/SajjadPSavoji/awesome-agentic-robotics/blob/main/CONTRIBUTING.md) for the fields and inclusion rules.

## Citation

```bibtex
@misc{awesome-agentic-robotics,
  author       = {Pakdamansavoji, Sajjad},
  title        = {Awesome Agentic Robotics},
  year         = {2026},
  howpublished = {\url{https://github.com/SajjadPSavoji/awesome-agentic-robotics}}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SajjadPSavoji/awesome-agentic-robotics&type=Date)](https://star-history.com/#SajjadPSavoji/awesome-agentic-robotics&Date)
