# 🚀 项目雷达 · GitHub Tracker

> 每日快照 star 数，按 **7 日增速** 排序。增速比总量更能反映「现在大家在做什么」。
> 数据来自 `data/repos.json`（含每个仓库的 star 历史），由 `scripts/track_github.py` 维护。

[← 返回总览](../README.md) · [自动周报](digest.md)

---

## 榜单口径

| 项目 | 说明 |
| :-- | :-- |
| 入选 | 配置中的种子仓库 + 按赛道关键词搜索命中（`stars ≥ 阈值`、近半年有 push、非归档、不在黑名单） |
| 排序 | 7 日 star 增量 → 30 日增量 → 总 star；**快照不足 7 天时用日均增速折算兜底** |
| `≈+N` | **估算值**：按 `总 star ÷ 仓库存活天数 × 7` 折算，不是实测增量，仅供建库首日排序参考 |
| `—` | 该窗口无法计算，也没有估算依据（如缺少创建时间） |
| `🆕` | 仓库创建于近 120 天内 |

> 为什么不用总 star 排？因为总 star 是**存量**，会把多年前的老项目顶在上面；
> 增速是**流量**，才看得出赛道当前的注意力在哪。
>
> 为什么首日要用估算兜底？因为本仓库的快照是逐日累积的，刚建库时所有仓库都只有一天记录，
> 真实 7 日增量算不出来。若此时直接按总 star 排，榜单会退化成「老牌大项目榜」，
> 刚爆发的项目永远上不来。所以用日均速度折算成 7 日估计值顶上，
> **满 7 天后自动切换为真实增量**，估算值随之消失。

## 当前榜单

先看增速，再看明细——条形长度是 7 日 star 增量，颜色是所属赛道：

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/ranking-dark.svg">
  <img src="../assets/ranking-light.svg" alt="项目 star 增速 Top 12">
</picture>

完整名单含语言、赛道、30 日增量：

<!-- table:start repos -->
| 排名 | 项目 | 一句话 | ⭐ | 7 日 Δ | 30 日 Δ | 语言 | 赛道 |
| --: | :-- | :-- | --: | --: | --: | :-- | :-- |
| 1 | [**OpenBMB/MiniCPM-o**](https://github.com/OpenBMB/MiniCPM-o) | See, listen, and speak while thinking and acting. | ⭐ 28,160 | +777 | — | Python | `omni` |
| 2 | [**vllm-project/vllm-omni**](https://github.com/vllm-project/vllm-omni) | A framework for efficient model inference with omni-modality models | ⭐ 8,771 | +199 | +694 | Python | `omni` |
| 3 | [**OpenBMB/CPM-o-Desktop**](https://github.com/OpenBMB/CPM-o-Desktop) 🆕 | CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5… | ⭐ 343 | ≈+133 | — | TypeScript | `omni` |
| 4 | [**yangzhanyu1994/CPM-DIVE**](https://github.com/yangzhanyu1994/CPM-DIVE) 🆕 | CPM DIVE — Native Swift 6 macOS desktop AI assistant with MiniCPM-o 5.5 realti… | ⭐ 99 | ≈+99 | — | Swift | `omni` |
| 5 | [**Andrea010725/Skydive-CoDriver**](https://github.com/Andrea010725/Skydive-CoDriver) 🆕 | Exploring full-duplex streaming AI (Skydive paradigm) for real-time autonomous… | ⭐ 142 | ≈+62 | — | Python | `pretraining` |
| 6 | [**yizhangagi/PITA**](https://github.com/yizhangagi/PITA) 🆕 | PITA: Unified Multimodal Flow Modeling in Raw Pixel Space | ⭐ 105 | ≈+52 | — | — | `unified-ug` |
| 7 | [**verl-project/verl-omni**](https://github.com/verl-project/verl-omni) | Multimodal RL training framework for diffusion & omni models | ⭐ 1,915 | +49 | +275 | Python | `omni` |
| 8 | [**OpenBMB/MiniCPM-o-Demo**](https://github.com/OpenBMB/MiniCPM-o-Demo) | Demo of the MiniCPM-o model | ⭐ 484 | +24 | +45 | JavaScript | `omni` |
| 9 | [**dyfcalid/code-any-shape**](https://github.com/dyfcalid/code-any-shape) 🆕 | ✏️ Code Any Shape: one image in, an editable 3D program out… | ⭐ 319 | +23 | — | Python | `pretraining` |
| 10 | [**QwenLM/Qwen3-VL**](https://github.com/QwenLM/Qwen3-VL) | Qwen3-VL is the multimodal large language model series developed by Qwen team… | ⭐ 20,389 | +22 | +98 | Jupyter Notebook | `pretraining` |
| 11 | [**OpenBMB/MiniCPM-OCR**](https://github.com/OpenBMB/MiniCPM-OCR) 🆕 | Fast, accurate OCR with correctness assessment. | ⭐ 1,226 | +21 | +63 | TypeScript | `omni` |
| 12 | [**jingyaogong/minimind-o**](https://github.com/jingyaogong/minimind-o) | 🎙️ A 0.1B Omni model trained from scratch, capable of listening, speaking… | ⭐ 2,885 | +20 | +69 | Python | `omni` |
| 13 | [**redai-studio/Relax**](https://github.com/redai-studio/Relax) | An Asynchronous Reinforcement Learning Engine for Omni-Modal Post-Training at… | ⭐ 756 | +18 | +71 | Python | `omni` |
| 14 | [**QwenLM/Qwen3-Omni**](https://github.com/QwenLM/Qwen3-Omni) | Qwen3-omni is a natively end-to-end, omni-modal LLM developed by the Qwen team… | ⭐ 4,160 | +12 | +32 | Jupyter Notebook | `any-to-any` |
| 15 | [**Tencent/WePocketModel**](https://github.com/Tencent/WePocketModel) 🆕 | A compact, unified multimodal model family with a single shared vision–languag… | ⭐ 1,313 | +11 | +761 | Python | `unified-ug` |
| 16 | [**OpenSQZ/MiniCPM-V-CookBook**](https://github.com/OpenSQZ/MiniCPM-V-CookBook) | Cook up amazing AI applications effortlessly with MiniCPM / MiniCPM-V / MiniCP… | ⭐ 688 | +10 | +12 | Python | `omni` |
| 17 | [**Tencent-Hunyuan/UniRL**](https://github.com/Tencent-Hunyuan/UniRL) | UniRL is a Framework for Unified Multimodal Model Reinforcement Learning | ⭐ 1,083 | +7 | +18 | Python | `unified-ug` |
| 18 | [**1038lab/ComfyUI-QwenVL**](https://github.com/1038lab/ComfyUI-QwenVL) | ComfyUI-QwenVL custom node: Integrates the Qwen-VL series… | ⭐ 955 | +7 | +17 | Python | `pretraining` |
| 19 | [**openai/CLIP**](https://github.com/openai/CLIP) | CLIP (Contrastive Language-Image Pretraining)… | ⭐ 34,760 | +6 | +71 | Jupyter Notebook | `pretraining` |
| 20 | [**gokayfem/awesome-vlm-architectures**](https://github.com/gokayfem/awesome-vlm-architectures) | Curated visual catalog of 200+ vision-language model (VLM/MLLM) architectures… | ⭐ 1,398 | +6 | +26 | Markdown | `pretraining` |
| 21 | [**lucasjinreal/Crane**](https://github.com/lucasjinreal/Crane) | A Pure Rust based LLM, VLM, VLA, TTS, OCR Inference Engine… | ⭐ 558 | +5 | +17 | Rust | `omni` |
| 22 | [**ZJU4HealthCare/HealthGPT**](https://github.com/ZJU4HealthCare/HealthGPT) | 【ICML 2025 Spotlight】 Official Repo for Paper ‘’HealthGPT : A Medical Large Vi… | ⭐ 1,678 | +5 | +4 | Python | `pretraining` |
| 23 | [**NVlabs/Eagle**](https://github.com/NVlabs/Eagle) | Eagle: Frontier Vision-Language Models with Data-Centric Strategies | ⭐ 3,910 | +3 | +29 | Python | `pretraining` |
| 24 | [**NVIDIA-Omniverse/usd-content-agents**](https://github.com/NVIDIA-Omniverse/usd-content-agents) | AI-powered agents for automating 3D content workflows using Vision-Language Mo… | ⭐ 268 | +3 | +14 | Python | `pretraining` |
| 25 | [**ydyhello/Awesome-VLM-Streaming-Video**](https://github.com/ydyhello/Awesome-VLM-Streaming-Video) | 📚 A curated collection of papers and open-source code repositories dedicated t… | ⭐ 230 | +3 | +8 | — | `pretraining` |
| 26 | [**bytedance/Lance**](https://github.com/bytedance/Lance) | A 3B-active-parameter native unified multimodal model for image and video unde… | ⭐ 1,381 | +3 | +5 | Python | `unified-ug` |
| 27 | [**FoundationVision/LlamaGen**](https://github.com/FoundationVision/LlamaGen) | Autoregressive Model Beats Diffusion: 🦙 Llama for Scalable Image Generation | ⭐ 1,977 | +3 | +4 | Python | `tokenizers` |
| 28 | [**Omni-Galaxies/UniM**](https://github.com/Omni-Galaxies/UniM) | [CVPR 2026] Official repo of "UniM: A Unified Any-to-Any Interleaved Multimoda… | ⭐ 104 | ≈+3 | — | Python | `any-to-any` |
| 29 | [**ByteDance-Seed/Bagel**](https://github.com/ByteDance-Seed/Bagel) | Open-source unified multimodal model | ⭐ 6,241 | +2 | +9 | Python | `unified-ug` |
| 30 | [**QwenLM/Qwen2.5-Omni**](https://github.com/QwenLM/Qwen2.5-Omni) | Qwen2.5-Omni is an end-to-end multimodal model by Qwen team at Alibaba Group… | ⭐ 4,112 | +2 | +7 | Jupyter Notebook | `omni` |
| 31 | [**InternLM/xtuner**](https://github.com/InternLM/xtuner) | A Next-Generation Training Engine Built for Ultra-Large MoE Models | ⭐ 5,228 | +2 | +6 | Python | `pretraining` |
| 32 | [**modelscope/mcore-bridge**](https://github.com/modelscope/mcore-bridge) | MCore-Bridge: Providing Megatron-Core model definitions for state-of-the-art l… | ⭐ 114 | +2 | +6 | Python | `omni` |
| 33 | [**FoundationVision/VAR**](https://github.com/FoundationVision/VAR) | [NeurIPS 2024 Best Paper Award][GPT beats diffusion🔥] [scaling laws in visual… | ⭐ 8,784 | +2 | +5 | Jupyter Notebook | `tokenizers` |
| 34 | [**jingyi0000/VLM_survey**](https://github.com/jingyi0000/VLM_survey) | Collection of AWESOME vision-language models for vision tasks | ⭐ 3,136 | +2 | +4 | — | `pretraining` |
| 35 | [**VITA-Group/VLM-3R**](https://github.com/VITA-Group/VLM-3R) | [CVPR 2026] VLM-3R: Vision-Language Models Augmented with Instruction-Aligned… | ⭐ 464 | +2 | +4 | Python | `pretraining` |
| 36 | [**Tencent-Hunyuan/Hunyuan3D-Buffalo1.0**](https://github.com/Tencent-Hunyuan/Hunyuan3D-Buffalo1.0) | [Tech Report] A Unified Multimodal Model for Scalable 3D Generation… | ⭐ 277 | +2 | +4 | — | `unified-ug` |
| 37 | [**VectorSpaceLab/OmniGen2**](https://github.com/VectorSpaceLab/OmniGen2) | OmniGen2: Exploration to Advanced Multimodal Generation… | ⭐ 4,123 | +2 | +2 | Jupyter Notebook | `unified-ug` |
| 38 | [**TianHuiLab/Falcon**](https://github.com/TianHuiLab/Falcon) | Falcon-Instruct: Towards Universal, Multi-Granularity Visual Instruction Tunin… | ⭐ 392 | +2 | — | Python | `pretraining` |
| 39 | [**jd-opensource/JoyAI-Image**](https://github.com/jd-opensource/JoyAI-Image) | JoyAI-Image is the unified multimodal foundation model for image understanding… | ⭐ 2,232 | +2 | -14 | Python | `unified-ug` |
| 40 | [**YuyangSunshine/Awesome-Continual-learning-of-Vision-Language-Models**](https://github.com/YuyangSunshine/Awesome-Continual-learning-of-Vision-Language-Models) | Awesome Continual Learning for Vision-Language Models (VLMs) & MLLMs: Official… | ⭐ 234 | ≈+2 | — | TeX | `pretraining` |
| 41 | [**dongyangli-del/EEG_Image_decode**](https://github.com/dongyangli-del/EEG_Image_decode) | [NeurIPS 2024] Using vision-language models to decode natural image perception… | ⭐ 226 | ≈+1 | — | Python | `pretraining` |
| 42 | [**mstar-project/mstar**](https://github.com/mstar-project/mstar) | A high-performance, universal serving framework for any-to-any models. | ⭐ 136 | +1 | +17 | Python | `any-to-any` |
| 43 | [**OpenSenseNova/SenseNova-Vision**](https://github.com/OpenSenseNova/SenseNova-Vision) | [ICLR 2027] Vision as Unified Multimodal Generation | ⭐ 749 | +1 | +14 | Python | `unified-ug` |
| 44 | [**CompVis/taming-transformers**](https://github.com/CompVis/taming-transformers) | Taming Transformers for High-Resolution Image Synthesis | ⭐ 6,537 | +1 | +5 | Jupyter Notebook | `tokenizers` |
| 45 | [**gokayfem/ComfyUI_VLM_nodes**](https://github.com/gokayfem/ComfyUI_VLM_nodes) | ComfyUI nodes for vision-language models: Qwen3-VL, Moondream 3, Florence-2… | ⭐ 600 | +1 | +5 | Python | `pretraining` |
| 46 | [**Dicklesworthstone/franken_ocr**](https://github.com/Dicklesworthstone/franken_ocr) | Pure-Rust, CPU-only OCR engine for Baidu Unlimited-OCR… | ⭐ 353 | +1 | +4 | Rust | `pretraining` |
| 47 | [**IBM/terramind**](https://github.com/IBM/terramind) | TerraMind is the first any-to-any generative foundation model for Earth Observ… | ⭐ 343 | +1 | +4 | Jupyter Notebook | `any-to-any` |
| 48 | [**Sage-PhysicalAI/InternVLA-M1**](https://github.com/Sage-PhysicalAI/InternVLA-M1) | InternVLA-M1: A Spatially Guided Vision-Language-Action Framework for Generali… | ⭐ 441 | +1 | +2 | Python | `pretraining` |
| 49 | [**lifinance/sdk**](https://github.com/lifinance/sdk) | LI.FI - Bridge & DEX aggregation: Any-to-Any Cross-Chain-Swap SDK | ⭐ 267 | +1 | +2 | TypeScript | `any-to-any` |
| 50 | [**FoundationVision/Liquid**](https://github.com/FoundationVision/Liquid) | (Accepted by IJCV) Liquid: Language Models are Scalable and Unified Multi-moda… | ⭐ 644 | +1 | +1 | Python | `unified-ug` |
| 51 | [**baaivision/Emu3**](https://github.com/baaivision/Emu3) | Next-Token Prediction is All You Need | ⭐ 2,458 | +1 | 0 | Python | `unified-ug` |
| 52 | [**vulab-AI/Awesome-Spatial-VLMs**](https://github.com/vulab-AI/Awesome-Spatial-VLMs) | [Awesome-Spatial-VLMs] This repository is the official… | ⭐ 453 | +1 | -21 | Python | `pretraining` |
| 53 | [**modelscope/ms-swift**](https://github.com/modelscope/ms-swift) | Use PEFT or Full-parameter to CPT/SFT/DPO/GRPO 600+ LLMs (Qwen3.8… | ⭐ 16,351 | 0 | +137 | Python | `omni` |
| 54 | [**OpenBMB/MiniCPM-V**](https://github.com/OpenBMB/MiniCPM-V) | See, hear, and interact on your local devices. | ⭐ 27,288 | 0 | +62 | Python | `omni` |
| 55 | [**jamjamjon/usls**](https://github.com/jamjamjon/usls) | A Rust library integrated with ONNXRuntime… | ⭐ 455 | 0 | +5 | Rust | `pretraining` |
| 56 | [**mala-lab/Awesome-Anomaly-Detection-Foundation-Models**](https://github.com/mala-lab/Awesome-Anomaly-Detection-Foundation-Models) | A curated list of papers & resources on anomaly detection foundation models us… | ⭐ 232 | 0 | +4 | — | `pretraining` |
| 57 | [**EvolvingLMMs-Lab/NEO**](https://github.com/EvolvingLMMs-Lab/NEO) | NEO Series: Native Vision-Language Models from First Principles | ⭐ 935 | 0 | +3 | Python | `pretraining` |
| 58 | [**czvvd/PartLLM**](https://github.com/czvvd/PartLLM) 🆕 | [SIGGRAPH Asia 2026 (TOG)] PartLLM: A Unified Multimodal Foundation for 3D Par… | ⭐ 169 | 0 | +3 | Python | `unified-ug` |
| 59 | [**EvolvingLMMs-Lab/lmms-engine**](https://github.com/EvolvingLMMs-Lab/lmms-engine) | A simple, unified multimodal models training engine… | ⭐ 837 | 0 | +2 | Python | `unified-ug` |
| 60 | [**anyantudre/florence-2-cookbook**](https://github.com/anyantudre/florence-2-cookbook) | Unofficial notebooks and resources for Microsoft's Florence-2 vision-language… | ⭐ 226 | 0 | +2 | Jupyter Notebook | `pretraining` |
<!-- table:end repos -->

## 怎么读这张榜

- **`unified-ug` 拉起来**：通常对应一次开源统一模型发布（Janus / BAGEL / Show-o 这一档）。
- **`omni` 和 `any-to-any` 交叉**：同一仓库可能同时被两条赛道搜到，表格里会打两个标签。
- **`tokenizers` 仓库偏少**：研究密集、工程复现少，是典型的早期特征。
- **增速突然拉起的仓库**，通常对应一次模型发布或一篇高传播度论文，值得点进去看 commit 时间线。

## 想看更细的？

- 每个仓库的完整 star 历史：`data/repos.json` → `repos.<full_name>.history`
- 赛道分布与总量：`data/stats.json`
- 想加仓库：改 `config/taxonomy.yml` 的 `github_seed` 或 `github_queries`，或直接提 Issue。

---

[← 返回总览](../README.md) · [自动周报](digest.md)
