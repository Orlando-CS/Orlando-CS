# Peiyu Wang

Research Engineer & Tech Lead · [Skywork AI](https://skywork.ai/)<br/>
Founder of Skywork's Multimodal Understanding and Build Agent teams

<a href="mailto:peiyuwang.cs@gmail.com" title="peiyuwang.cs@gmail.com"><img src="https://cdn.simpleicons.org/gmail/EA4335" height="18" alt="Email" /></a>&nbsp;&nbsp;
<a href="https://scholar.google.com/citations?user=Xy7aIcwAAAAJ" title="Google Scholar"><img src="https://cdn.simpleicons.org/googlescholar/4285F4" height="18" alt="Google Scholar" /></a>&nbsp;&nbsp;
<a href="https://huggingface.co/OrlandoHugBot" title="Hugging Face"><img src="https://cdn.simpleicons.org/huggingface/FFD21E" height="18" alt="Hugging Face" /></a>&nbsp;&nbsp;
<a href="https://github.com/Orlando-CS" title="GitHub"><img src="https://cdn.simpleicons.org/github/6e7681" height="18" alt="GitHub" /></a>

<p>
  <img src="assets/avatar.jpg" width="176" alt="Peiyu Wang" />&nbsp;
  <a href="https://www.youtube.com/watch?v=l10MApNJvWo"><img src="https://github.com/user-attachments/assets/5558b421-f617-4053-b581-97c1fb3b95e7" width="478" alt="Skywork Super Agents launch demo" /></a><br/>
  <sub>Speaking at ML Summit 2025 · <a href="https://www.youtube.com/watch?v=l10MApNJvWo">Skywork Super Agents launch demo ▶</a></sub>
</p>

### Teaching large models to see, then to act.

I'm **Peiyu Wang**. My work follows one thread: **give large models eyes, then give them hands.** A model that can see understands the world it is asked about. A model that can act does something about it.

At Skywork I **founded one team for each half and built both from zero to one**:

- 🔵 **See:** the **Multimodal Understanding** team trains open models that perceive images and reason over them. I was first author of **Skywork R1V2** and **Skywork UniPic**.
- 🟠 **Act:** the **Build Agent** team turns those models into agents that plan, call tools, and finish real tasks. We launched **Skywork Super Agents** and the agent model **SkyClaw-v1.0**.

[Two teams I founded ↓](#two-teams-i-founded) &nbsp;&nbsp; [Selected publications ↓](#selected-publications) &nbsp;&nbsp; [Get in touch →](mailto:peiyuwang.cs@gmail.com)

<p align="center">
  <img src="assets/see-act.svg" width="100%" alt="Two teams I founded at Skywork: See (Multimodal Understanding) and Act (Build Agent)" />
</p>

## Two Teams I Founded

### 🔵 See · Multimodal Understanding

We started from a text-only LLM and asked how far it could get with eyes. In under a year the models learned to reason step by step over images, to judge answers with a multimodal reward model, and to understand and generate images in a single network.

**Apr 2025** · [Skywork R1V](https://arxiv.org/abs/2504.05599): open 38B VLM with chain-of-thought reasoning<br/>
**Apr 2025** · [Skywork R1V2](https://arxiv.org/abs/2504.16656): hybrid RL for multimodal reasoning &nbsp;<img src="https://img.shields.io/badge/First%20author-e11d48?style=flat-square" height="16" alt="First author" /><br/>
**May 2025** · [Skywork-VL Reward](https://arxiv.org/abs/2505.07263): reward model that scores perception and reasoning<br/>
**Aug 2025** · [Skywork UniPic](https://arxiv.org/abs/2508.03320): one 1.5B model for understanding, generation, and editing &nbsp;<img src="https://img.shields.io/badge/First%20author-e11d48?style=flat-square" height="16" alt="First author" /><br/>
**Dec 2025** · [Skywork-R1V4](https://arxiv.org/abs/2512.02395): multimodal reasoning with tool use

### 🟠 Act · Build Agent

A model that only answers questions leaves the work to the user. I founded the Build Agent team so our models could carry tasks through: break them into steps, call tools, check results, and deliver files and code. We shipped the product first, then trained our own agent model for it.

**May 2025** · [Skywork Super Agents](https://www.youtube.com/watch?v=l10MApNJvWo): end-to-end agents for office and research work<br/>
**May 2026** · [SkyClaw-v1.0](https://github.com/SkyworkAI/skyclaw/tree/main): agent model with million-token context for tool use, multi-turn execution, and code

### 🟢 Also at Skywork

[SkyReels V4](https://arxiv.org/abs/2602.21818) generates video and audio together and reached #1 on [Artificial Analysis](https://artificialanalysis.ai/) for text-to-video with audio. [Matrix-Game 3.0](https://matrix-game-v3.github.io/) is a real-time world model that remembers what it has shown, so long interactive sessions stay consistent.

## News

🟠 **May 2026** &nbsp; We released [SkyClaw-v1.0](https://github.com/SkyworkAI/skyclaw/tree/main), Skywork's agent model. Coverage: [量子位](https://www.qbitai.com/2026/05/424851.html), [凤凰网](https://www.163.com/dy/article/KTS3VJK40556I485.html), [网易](https://m.163.com/dy/article/KTS3BG810511AQHO.html).<br/>
🟢 **Apr 2026** &nbsp; [Matrix-Game 3.0](https://matrix-game-v3.github.io/) adds long-horizon memory to a real-time streaming world model.<br/>
🟢 **Feb 2026** &nbsp; [SkyReels V4](https://arxiv.org/abs/2602.21818) reached #1 on Artificial Analysis for text-to-video with audio.<br/>
🟢 **2026** &nbsp; I spoke on [interactive world models](https://ml-summit.org/speaker/1159?uid=c1048) at ML Summit 2026.<br/>
🟠 **2025** &nbsp; I spoke on [agent system design](https://www.ml-summit.org/speaker/1159?uid=c1047) at ML Summit 2025.<br/>
🟠 **May 2025** &nbsp; We launched [Skywork Super Agents](https://www.youtube.com/watch?v=l10MApNJvWo).<br/>
🔵 **Apr 2025** &nbsp; We open-sourced [Skywork R1V](https://arxiv.org/abs/2504.05599) and [R1V2](https://arxiv.org/abs/2504.16656), 38B multimodal reasoning models.

## Selected Publications

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> <img src="https://img.shields.io/badge/First%20author-e11d48?style=flat-square" height="16" alt="First author" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2504.16656"><b>Skywork R1V2</b>: Multimodal Hybrid Reinforcement Learning for Reasoning</a><br/>
<b>Peiyu Wang</b>, Yichen Wei, Yi Peng, Xiaokun Wang, Weijie Qiu, Wei Shen, et al.<br/>
Combining MPO and GRPO in one RL recipe lets a 38B VLM reason better without losing general perception.<br/>
<samp><a href="https://arxiv.org/abs/2504.16656">arXiv</a> &nbsp; <a href="https://github.com/SkyworkAI/Skywork-R1V">Code</a> &nbsp; <a href="https://huggingface.co/Skywork/Skywork-R1V2-38B">Model weights</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> <img src="https://img.shields.io/badge/First%20author-e11d48?style=flat-square" height="16" alt="First author" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2508.03320"><b>Skywork UniPic</b>: Unified Autoregressive Modeling for Visual Understanding and Generation</a><br/>
<b>Peiyu Wang</b>, Yi Peng, Yimeng Gan, Liang Hu, Tianyidan Xie, Xiaokun Wang, et al.<br/>
A single 1.5B autoregressive model handles image understanding, text-to-image, and editing, without task-specific adapters.<br/>
<samp><a href="https://arxiv.org/abs/2508.03320">arXiv</a> &nbsp; <a href="https://github.com/SkyworkAI/UniPic">Code</a> &nbsp; <a href="https://huggingface.co/Skywork/Skywork-UniPic-1.5B">Model weights</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2504.05599"><b>Skywork R1V</b>: Pioneering Multimodal Reasoning with Chain-of-Thought</a><br/>
Yi Peng, <b>Peiyu Wang</b>, Xiaokun Wang, Yichen Wei, Jiangbo Pei, Weijie Qiu, et al.<br/>
Transferring a text reasoning LLM to vision produces an open 38B VLM that reasons step by step over images.<br/>
<samp><a href="https://arxiv.org/abs/2504.05599">arXiv</a> &nbsp; <a href="https://github.com/SkyworkAI/Skywork-R1V">Code</a> &nbsp; <a href="https://huggingface.co/Skywork/Skywork-R1V-38B">Model weights</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2505.07263"><b>Skywork-VL Reward</b>: An Effective Reward Model for Multimodal Understanding and Reasoning</a><br/>
Xiaokun Wang, <b>Peiyu Wang</b>, Jiangbo Pei, Wei Shen, Yi Peng, Yunzhuo Hao, et al.<br/>
A reward model that scores both perception and long-form reasoning gives RL on multimodal models a usable signal.<br/>
<samp><a href="https://arxiv.org/abs/2505.07263">arXiv</a> &nbsp; <a href="https://huggingface.co/Skywork/Skywork-VL-Reward-7B">Model weights</a></samp>

<img src="https://img.shields.io/badge/WORLD%20MODEL-16a34a?style=flat-square" height="16" alt="World model" /> &nbsp;<sub>2026 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2604.08995"><b>Matrix-Game 3.0</b>: Real-Time and Streaming Interactive World Model with Long-Horizon Memory</a><br/>
Zile Wang, Zexiang Liu, Jiaxing Li, Kaichen Huang, Baixin Xu, Fei Kang, Mengyin An, <b>Peiyu Wang</b>, et al.<br/>
Memory keeps long interactive sessions consistent while the world model streams in real time at 720p.<br/>
<samp><a href="https://arxiv.org/abs/2604.08995">arXiv</a> &nbsp; <a href="https://matrix-game-v3.github.io/">Project page</a> &nbsp; <a href="https://github.com/SkyworkAI/Matrix-Game">Code</a></samp>

<img src="https://img.shields.io/badge/VIDEO-16a34a?style=flat-square" height="16" alt="Video" /> &nbsp;<sub>2026 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2602.21818"><b>SkyReels-V4</b>: Multi-modal Video-Audio Generation, Inpainting and Editing Model</a><br/>
Guibin Chen, Dixuan Lin, Jiangping Yang, …, <b>Peiyu Wang</b>, et al.<br/>
A dual-stream MMDiT generates synchronized video and audio, and also handles inpainting and editing.<br/>
<samp><a href="https://arxiv.org/abs/2602.21818">arXiv</a> &nbsp; <a href="https://skywork.ai/">Demo</a></samp>

<details>
<summary>Other publications (6)</summary>
<br/>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2026 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2601.15664"><b>Skywork UniPic 3.0</b>: Unified Multi-Image Composition via Sequence Modeling</a><br/>
Hongyang Wei, Hongbo Liu, Zidong Wang, …, <b>Peiyu Wang</b>, et al.<br/>
<samp><a href="https://arxiv.org/abs/2601.15664">arXiv</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2512.02395"><b>Skywork-R1V4</b>: Toward Agentic Multimodal Intelligence through Interleaved Thinking with Images and DeepResearch</a><br/>
Yifan Zhang, Liang Hu, Haofeng Sun, <b>Peiyu Wang</b>, et al.<br/>
<samp><a href="https://arxiv.org/abs/2512.02395">arXiv</a> &nbsp; <a href="https://github.com/SkyworkAI/Skywork-R1V">Code</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2509.04548"><b>Skywork UniPic 2.0</b>: Building Kontext Model with Online RL for Unified Multimodal Model</a><br/>
Hongyang Wei, Baixin Xu, Hongbo Liu, …, <b>Peiyu Wang</b>, et al.<br/>
<samp><a href="https://arxiv.org/abs/2509.04548">arXiv</a> &nbsp; <a href="https://unipic-v2.github.io/">Project page</a> &nbsp; <a href="https://huggingface.co/collections/Skywork/skywork-unipic2">Model weights</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2025 · Technical report</sub><br/>
<a href="https://arxiv.org/abs/2507.06167"><b>Skywork-R1V3</b> Technical Report</a><br/>
Wei Shen, Jiangbo Pei, Yi Peng, …, <b>Peiyu Wang</b>, et al.<br/>
<samp><a href="https://arxiv.org/abs/2507.06167">arXiv</a> &nbsp; <a href="https://huggingface.co/Skywork/Skywork-R1V3-38B">Model weights</a></samp>

<img src="https://img.shields.io/badge/SEE-2563eb?style=flat-square" height="16" alt="See" /> &nbsp;<sub>2025 · Benchmark</sub><br/>
<a href="https://arxiv.org/abs/2505.24120"><b>CSVQA</b>: A Chinese Multimodal Benchmark for Evaluating STEM Reasoning Capabilities of VLMs</a><br/>
Ai Jian, Weijie Qiu, Xiaokun Wang, <b>Peiyu Wang</b>, et al.<br/>
<samp><a href="https://arxiv.org/abs/2505.24120">arXiv</a> &nbsp; <a href="https://huggingface.co/datasets/Skywork/CSVQA">Dataset</a></samp>

<sub>2023 · Preprint</sub><br/>
<a href="https://arxiv.org/abs/2311.12524"><b>ALPHA</b>: AnomaLous Physiological Health Assessment Using Large Language Models</a><br/>
Jiankai Tang, Kegang Wang, Hongming Hu, Xiyuxing Zhang, <b>Peiyu Wang</b>, et al.<br/>
<samp><a href="https://arxiv.org/abs/2311.12524">arXiv</a></samp>

Full list on [Google Scholar](https://scholar.google.com/citations?user=Xy7aIcwAAAAJ).
</details>

## Experience

### Skywork AI
**Research Engineer & Tech Lead** · 2024 – Present

> 🔵 ***Founder, Multimodal Understanding team***<br/>
> I founded the team to give our language models vision, and built it from zero to one. We open-sourced the Skywork R1V reasoning series, the Skywork-VL Reward model, and the UniPic unified models. I was first author of R1V2 and UniPic.
>
> 🟠 ***Founder, Build Agent team***<br/>
> Once the models could see and reason, I founded a second team to make them act. We launched Skywork Super Agents and released SkyClaw-v1.0, an agent model for tool use and code.
>
> 🟢 ***Contributor***<br/>
> SkyReels V4 (video and audio generation) and Matrix-Game 3.0 (interactive world model).

### Zhipu AI
**Research Engineer** · 2023 – 2024<br/>
Trained and aligned large language models, the foundation the later vision and agent work builds on.

<sub>Earlier, I worked on recommendation systems at Xiaohongshu (2021 – 2023).</sub>

### University College London
**MSc Data Science** · 2020 – 2021

<details>
<summary>Media coverage</summary>
<br/>

**SkyReels V4**: [量子位](https://www.qbitai.com/2026/02/382803.html) · [量子位](https://www.qbitai.com/2026/03/389146.html) · [机器之心](https://jigou.jiqizhixin.com/articles/2026-02-27-7) · [新智元](https://zhuanlan.zhihu.com/p/2017937124356289459)<br/>
**Matrix-Game 3.0**: [量子位](https://www.qbitai.com/2026/03/392835.html)<br/>
**SkyClaw-v1.0**: [量子位](https://www.qbitai.com/2026/05/424851.html) · [凤凰网](https://www.163.com/dy/article/KTS3VJK40556I485.html) · [网易](https://m.163.com/dy/article/KTS3BG810511AQHO.html)
</details>

<details>
<summary>GitHub activity</summary>
<br/>
<p align="center">
  <img src="https://raw.githubusercontent.com/Orlando-CS/Orlando-CS/output/github-contribution-grid-snake.svg" alt="GitHub contribution snake" /><br/>
  <img src="https://github-readme-stats-defcon27.vercel.app/api?username=Orlando-CS&show_icons=true&line_height=21&theme=react" width="420" alt="GitHub stats" />
  <img src="https://komarev.com/ghpvc/?username=Orlando-CS&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>
</details>
