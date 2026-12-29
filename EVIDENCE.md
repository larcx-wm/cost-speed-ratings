# What was found: Cost speed ratings

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Indirect only. The VLA-XPU paper says robot use is held back by real-time speed under tight cost and energy budgets (https://arxiv.org/abs/2604.24447), and WBench-Long finds that the 5 models best at remembering places need at least 3.43 s of compute per generated second (https://arxiv.org/abs/2612.05396). A developer post works out Genie 4 at about $6 per generated minute (https://dev.to/eth_shihao_26864ff19b7b61/ai-video-and-world-model-api-cost-math-in-2026-357f). No one was found asking to buy a rating.

## Who might pay
Unproven. Possibly chip makers and hosting companies wanting a neutral score to advertise, or robot makers choosing an onboard computer.

## What the second check changed
The status stays the same, but the gap is smaller than the first answer said. It reported finding no energy figures for world models. EmbodiedPerf (24 December 2026) gives time and energy per finished task for Fast-WAM on an H100, a Jetson Thor and a Jetson Orin: about 1.25, 0.39 and 0.38 kJ, although the energy is measured at different points on each platform. Fast-WAM skips drawing the future when it runs, so this is only a partial match. Nebius, a cloud seller, also published an open method and results for NVIDIA's Cosmos 3 Super on two GPU types, counted in valid video seconds per machine-hour, which is close to the unit this idea proposes. SemiAnalysis's InferenceX is a closer neighbour than Artificial Analysis for the 'on each chip' part, because it compares many chips. EmbodiedPerf also weakens the idea itself: one model's calls were 26 times faster than another's, yet its robot tasks finished only 2% sooner. A general speed table could therefore mislead a robot maker. Promise stays at 2.

## Closest matches
- [EmbodiedPerf](https://arxiv.org/abs/2612.40954) (paper, near): Measures delay and energy per call and per finished robot task across several robot-control models, including the world-action model Fast-WAM, on an H100, a Jetson Thor and a Jetson Orin.
- [Nebius Cosmos 3 Super serving benchmark](https://nebius.com/blog/posts/serving-world-models-latency-node-throughput.md) (company, near): A cloud seller times one NVIDIA world model on its own B200 and H200 machines and reports waiting time, valid video seconds per machine-hour and relative cost, with a public method and results file; it is not independent and covers one model.
- [InferenceX by SemiAnalysis](https://inferencex.semianalysis.com/) (company, near): Compares AI chips and systems from several makers on language-model agent workloads; no world-model test appeared on the page, and the copy that loaded carried a banner calling itself an unofficial deployment.
- [world-models.io leaderboard](https://world-models.io/en/leaderboard/) (other, loose): Ranks 69 world models with a mixed score of benchmark results, research impact, adoption and design novelty; it does not list cost or speed by chip.
- [Reactor Turbine](https://www.reactor.inc/blog/turbine) (company, loose): Reactor's own internal system uses AI agents to speed up the models it serves on different chips, measuring each change against the original; it is not a public rating.
- [Artificial Analysis (video provider comparison, and AA-Robotics v0.1)](https://artificialanalysis.ai/video/providers) (company, near): Independent site with a page set up to compare video-generation providers on time to generate and price per minute; its October 2026 robotics test covers language models driving a robot arm, and no world-model section appeared on the pages opened.
- [WBench-Long](https://arxiv.org/abs/2612.05396) (paper, near): Tests 17 open interactive world models and reports compute time per generated second, slowest-case response time and memory, all on one H800 GPU; only one model ran faster than real time.
- [VLA-HWBench](https://arxiv.org/abs/2610.34717) (paper, near): Times 18 open robot-control models on an NVIDIA Jetson Thor and an AMD robot-class chip, split into seven stages; its model table cites Fast-WAM, a world-action model, but the set is mostly not world models.
- [VLA-XPU leaderboard (Characterizing Vision-Language-Action Models across XPUs)](https://arxiv.org/abs/2604.24447) (paper, near): Shanghai Jiao Tong University paper with a public leaderboard that ranks pairs of robot-control model and chip by hardware cost, energy and time.
- [WBench](https://arxiv.org/abs/2605.25874) (paper, near): Scores 20 interactive world models mainly on quality, and also lists how long each takes to generate compared with video length, with open models on one A100 GPU.
- [Reactor](https://www.reactor.inc/praxis-1) (company, loose): Hosts world models and robot policies and publishes its own speed and price, for example Praxis-1 at under 260 ms and $1.80 per hour; this is a seller's figure, not an independent rating.

## Turned out not to match
- VLA-HWBench: real and correctly rated only 'near', but it is a test of robot-control models. Fast-WAM appears in its model table, and nothing else on the page showed world models being tested.
- VLA-XPU leaderboard: the abstract covers robot-control models only, not world models.
- Artificial Analysis: confirmed as a neighbour only. Its home page lists language, image, video, speech and a robot-arm test for language models, with no world-model section.

## LLM companies it came from
Silicon Data, Tensor Machines
