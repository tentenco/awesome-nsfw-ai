# Awesome NSFW AI

[繁體中文](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <img src="assets/mark.jpg" alt="AWESOME NSFW AI" width="280">
</p>

<p align="center">
  <img src="assets/hero.jpg" alt="同人志封面的留白：一位成年角色靠在左侧，右边是标题的空位" width="880">
</p>

> 成人向（18+）图像与影片生成的模型、ComfyUI / LoRA 工作流，以及能驱动它们的 AI Agent。
> 本清单不托管权重，只做策展。不收录未成年人、非自愿的真人，也不写如何绕过商用 API 的过滤器。

连结在 2026-12-30 用 GitHub API 或 HTTP 状态核对过。星数会变，所以不写进条目。页首三张图是同一天用 Higgsfield CLI 的 Muse Image 2.0 生成的日本动漫画面，不是范例成片。


## 怎么选

| 层 | 做什么 | 从这里开始 |
| --- | --- | --- |
| **站点** | 找权重与工作流 | Civitai、Hugging Face、PixAI |
| **底模** | LoRA 必须对上的家族 | Anima、Illustrious、Wan、LTX |
| **LoRA** | 只能同家族；加速 LoRA 会改步数 | Ref Adapter、Lightning、DMD |
| **Agent** | 呼叫本机 ComfyUI，不是有过滤的工作室 | comfy-mcp、recipe kit |

## Contents

- [Start here](#start-here)
- [Choose a pipeline](#choose-a-pipeline)
- [Model hubs](#model-hubs)
- [Local engines](#local-engines)
- [Image bases](#image-bases)
- [Video bases](#video-bases)
- [LoRA practice](#lora-practice)
- [Production stacks](#production-stacks)
- [Training](#training)
- [ComfyUI nodes](#comfyui-nodes)
- [Agents](#agents)
- [Hosted studios](#hosted-studios)
- [Story agents](#story-agents)
- [License and limits](#license-and-limits)
- [Communities](#communities)
- [Reading](#reading)
- [Discussions](#discussions)
- [Related lists](#related-lists)
- [Do not start here](#do-not-start-here)
- [Credits](#credits)

## Start here

成人向工作流先选“底模家族”，再选同家族的 LoRA。SDXL、Flux、Qwen-Image、Wan、LTX 的 LoRA 不能混插。

Wan 2.2 的 14B 图生影片通常要 high-noise 与 low-noise 成对。加速 LoRA（Lightning、DMD）会改步数与 CFG，跟普通 30–50 步的设定分开用。

本机 ComfyUI 是这份清单的主路径。浏览器站点适合翻作品与 LoRA；付费工作室适合运镜参考，多数不是无审查引擎。

## Choose a pipeline

<p align="center">
  <img src="assets/pipeline.jpg" alt="单行本封面的气氛：黄昏的天空占了大部分，人物很小" width="880">
</p>

- 二次元游戏静帧：ComfyUI + Illustrious 或 NoobAI 家族的 checkpoint，提示词用 booru 标签。LoRA 必须标明同一个基底。
- 自然语言、写实或要商用授权：先看 [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD)（Apache-2.0）。Qwen-Image 与 Z-Image 走另一套权重与 LoRA。
- 角色要动：先把静帧做稳，再用 Wan 2.2 图生影片。文字生影片比较难控脸与姿势。
- 显存约 8GB：官方文件写 Wan 2.2 TI2V-5B 可搭配 ComfyUI offload。14B 再考虑 FP8、GGUF 或 Lightning。
- 要声音的短片：看 LTX-2 / 2.3。它的 GitHub 程式库是 Apache-2.0，权重页另有使用条款，商用与成人内容以权重卡为准。
- 要 Agent 反复出图：本机 ComfyUI 加一个小工具面的 MCP。不要把去审查语言模型接到能读 `.env` 与 SSH 金钥的 coding agent。

## Model hubs

社群权重的主索引。同一页里常同时有可商用与禁止商用的档案，下载前读该版本的授权，不要看站点名称。

- [Civitai](https://civitai.com/) - 最大的 checkpoint、LoRA、工作流与文章站。生成器有自己的内容规则，跟“把权重拉回本机”不是同一件事。
- [Civitai models](https://civitai.com/models) - 模型总表。用基底模型筛选，避免把 Illustrious LoRA 装进 Flux。
- [Civitai articles](https://civitai.com/articles) - 社群教学。2026 年底仍在更新 MiniMax、MOSS、ComfyUI 在地安装这类长文。
- [Civitai.red](https://civitai.red/) - 社群在用的 Civitai 替代入口。部分收藏连结会直接 403，首页可用时再往下点。
- [PixAI](https://pixai.art/) - 浏览器里的动漫生成器，主打自研 Tsubaki，并挂大量社群模型。
- [PixAI NSFW models](https://pixai.art/tags/nsfw/models) - 站内 NSFW 模型与 LoRA 标签页。适合翻风格，不代表你拥有那些权重的商用权。
- [Tensor.Art](https://tensor.art/) - 线上生成加模型托管，LoRA 覆盖 Krea、Anima、Illustrious 等家族。
- [OpenArt](https://openart.ai/) - 可搜寻的 ComfyUI 工作流图库，用来改图，不要整包当信任来源。
- [Fictional.ai](https://fictional.ai/) - Chroma 作者在模型卡上点名的托管试用。
- [Hugging Face：retrocool/nsfw-loras](https://huggingface.co/collections/retrocool/nsfw-loras) - 社群自建的 NSFW LoRA 合集，好坏与题材混在一起。本清单不逐条推荐里面的权重。

## Local engines

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - 节点式扩散后端，这份清单的预设引擎。GPL-3.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI?style=social)
- [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager) - 安装、停用、更新自订节点。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI-Manager?style=social)
- [Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop) - 官方桌面壳。旧的 `Comfy-Org/desktop` 已封存。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/Comfy-Desktop?style=social)
- [Workflow templates](https://github.com/Comfy-Org/workflow_templates) - 官方模板，含 Wan 2.2 的文生、图生、首尾帧。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/workflow_templates?style=social)
- [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) - 仍适合 SDXL 家族快速出图的 WebUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/stable-diffusion-webui-forge?style=social)
- [SD.Next](https://github.com/vladmandic/sdnext) - 另一个涵盖图像与影片的一体 WebUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/vladmandic/sdnext?style=social)
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - 偏创作者工作区的本地生成界面。Apache-2.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/invoke-ai/InvokeAI?style=social)
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) - 纯 C/C++ 推理，涵盖 SD、Flux、Wan、Qwen-Image、Z-Image。适合低显存与不想开整套 Python。 ![GitHub Repo stars](https://img.shields.io/github/stars/leejet/stable-diffusion.cpp?style=social)
- [FramePack](https://github.com/lllyasviel/FramePack) - 把长影片拆成可在消费级显卡上跑的推理法。 ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/FramePack?style=social)
- [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) - 免 Docker 的本机工作室，把对话、图像、影片与一个 coding agent 放在一起。用之前先分清哪个程序拿得到金钥。 ![GitHub Repo stars](https://img.shields.io/github/stars/PurpleDoubleD/locally-uncensored?style=social)
- [NVAI-open](https://github.com/Mantux775/NVAI-open) - 本机图像、有声影片、声音与 3D 的工作室，并给模型打上审查标签。标签是这个专案的判断，仍要回权重卡。 ![GitHub Repo stars](https://img.shields.io/github/stars/Mantux775/NVAI-open?style=social)

## Image bases

先选家族，再收集该家族的 LoRA。下列是基底，不是某一支成人 LoRA 的排行。

- [Illustrious XL v0.1](https://huggingface.co/OnomaAIResearch/Illustrious-xl-early-release-v0) - 二次元 SDXL 基底的早期公开权重，Fair AI Public License，衍生模型要保持开放。现在社群实际在用的是 Civitai 上的后续微调，LoRA 仍要对准那个微调，而不是对准这颗 v0.1。
- [NoobAI-XL 1.1](https://huggingface.co/Laxhar/noobai-XL-1.1) - 二次元 SDXL 系权重，Hugging Face 标成 Not-For-All-Audiences。下载前读模型卡，不要假设能商用。
- [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD) - 基于 FLUX.1-schnell 的 8.9B 文生图基底，Apache-2.0，模型卡写明没有对齐安全过滤。附 ComfyUI 工作流。
- [Chroma1-Flash](https://huggingface.co/lodestones/Chroma1-Flash) - 同一系列的快速 CFG 版本。
- [Chroma 训练程式](https://github.com/lodestone-rock/flow) - Chroma 作者的程式库。 ![GitHub Repo stars](https://img.shields.io/github/stars/lodestone-rock/flow?style=social)
- [Qwen-Image](https://github.com/QwenLM/Qwen-Image) - 通义的图像基底，强项是文字渲染与图像编辑。成人向能力取决于你加的 LoRA 与具体权重版本，不是这个仓库本身。 ![GitHub Repo stars](https://img.shields.io/github/stars/QwenLM/Qwen-Image?style=social)
- [Z-Image](https://github.com/Tongyi-MAI/Z-Image) - 通义的高效图像模型。LoRA 与 Qwen-Image、SDXL 都不通用。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tongyi-MAI/Z-Image?style=social)
- [FLUX.1](https://github.com/black-forest-labs/flux) - Black Forest Labs 的官方推理库。各变体授权不同，常见情况是 dev 非商用、schnell 为 Apache-2.0，以每个权重卡为准。 ![GitHub Repo stars](https://img.shields.io/github/stars/black-forest-labs/flux?style=social)
- [Pony、Illustrious、NoobAI 的社群微调](https://civitai.com/search/models?query=illustrious) - 二次元成人 LoRA 的实际生态在 Civitai，不在某个单一 GitHub 仓库。搜寻后再看基底标签。

## Video bases

- [Wan 2.2](https://github.com/Wan-Video/Wan2.2) - 目前最值得先学的开放影片家族。Comfy 官方教学写明 Apache-2.0，可商用，并保留授权声明。 ![GitHub Repo stars](https://img.shields.io/github/stars/Wan-Video/Wan2.2?style=social)
- [Wan 2.2 ComfyUI 教学](https://docs.comfy.org/tutorials/video/wan/wan2_2) - 文生影片、图生影片、首尾帧，以及 5B 与 14B 要放哪个资料夹。
- [Comfy-Org/Wan-2.2](https://huggingface.co/Comfy-Org/Wan-2.2) - 官方重新打包、直接放进 ComfyUI 的权重。
- [Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) - 文生与图生共用的 5B。官方教学写 8GB 显存可搭配 offload。
- [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) - 14B 图生影片，高噪与低噪两个专家。
- [Wan2.2-T2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) - 14B 文生影片。
- [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) - 社群最常用的 Wan 节点，LoRA 与取样选项比原生节点多。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-WanVideoWrapper?style=social)
- [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy) - 搭配上面节点的 Comfy 格式权重与 LoRA。
- [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) - 4 步加速 LoRA。使用时要改步数，不能沿用慢速工作流。
- [Wan2.2 I2V General NSFW LoRA](https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA) - 下载量很高的通用成人图生影片 LoRA，页面标成 Not-For-All-Audiences。它是动作适配，不是新的底模。
- [LTX-2](https://github.com/Lightricks/LTX-2) - 单模型同时出画面与声音的官方推理与 LoRA 训练库。 ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/LTX-2?style=social)
- [LTX-2 权重](https://huggingface.co/Lightricks/LTX-2) - 全模型、蒸馏版与空间／时间放大器。程式库 LICENSE 是 Apache-2.0，权重另有直接使用条款。
- [LTX-2.3 权重](https://huggingface.co/Lightricks/LTX-2.3) - 新一代权重。模型卡写明有更新版本时，以这页而不是旧教学为准。
- [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) - LTX 的 ComfyUI 支援。 ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/ComfyUI-LTXVideo?style=social)
- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - LTX-2 模型、编码器、工作流与 LoRA 的专题清单。 ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [LTX2.3 DMD LoRA](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora) - 蒸馏用的加速 LoRA，让 LTX 2.3 少步取样。它不是成人内容模型。
- [10S Comfy nodes](https://github.com/TenStrip/10S-Comfy-nodes) - 上面这颗 LoRA 作者附的 Comfy 节点。 ![GitHub Repo stars](https://img.shields.io/github/stars/TenStrip/10S-Comfy-nodes?style=social)
- [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) - 腾讯的开放影片框架。授权不是单纯的 Apache，读仓库。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo?style=social)
- [HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) - 较轻的后续版本。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo-1.5?style=social)
- [ComfyUI-HunyuanVideoWrapper](https://github.com/kijai/ComfyUI-HunyuanVideoWrapper) - Hunyuan 的 Comfy 节点。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-HunyuanVideoWrapper?style=social)
- [CogVideo](https://github.com/zai-org/CogVideo) - 智谱的文生／图生影片模型。Apache-2.0 的是这个程式库，具体检查点再看权重卡。 ![GitHub Repo stars](https://img.shields.io/github/stars/zai-org/CogVideo?style=social)
- [ComfyUI-FramePackWrapper](https://github.com/kijai/ComfyUI-FramePackWrapper) - 在 ComfyUI 里用 FramePack。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-FramePackWrapper?style=social)

## LoRA practice

- 一个 LoRA 只服务它训练时的底模与版本。档名没写基底就不要装。
- 加速 LoRA、风格 LoRA、角色 LoRA 分开叠。一次只加一个加速 LoRA，并采用该卡写的步数与 CFG。
- 二次元角色卡很多是受保护角色。能下载不代表能拿去卖游戏或印商品。
- [ComfyUI Lora Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) - 在 ComfyUI 里浏览、分类、下载 LoRA，并把配方写回工作流。 ![GitHub Repo stars](https://img.shields.io/github/stars/willmiao/ComfyUI-Lora-Manager?style=social)
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) - Power Lora Loader 这类堆叠节点的事实标准。 ![GitHub Repo stars](https://img.shields.io/github/stars/rgthree/rgthree-comfy?style=social)
- [Realtime LoRA](https://github.com/shootthesound/comfyUI-Realtime-Lora) - 在 ComfyUI 里直接训练与存档，支援的家族含 Z-Image、Flux、SDXL、Wan 2.2。 ![GitHub Repo stars](https://img.shields.io/github/stars/shootthesound/comfyUI-Realtime-Lora?style=social)
- [Seventh Moon LoRA Studio](https://github.com/marcmalade/SeventhMoon-LoRA-Studio) - 一个节点管整个 LoRA 堆叠，可看 Civitai 范例提示词，并把 NSFW 显示分开锁。 ![GitHub Repo stars](https://img.shields.io/github/stars/marcmalade/SeventhMoon-LoRA-Studio?style=social)
- [WD14 Tagger](https://github.com/pythongosssss/ComfyUI-WD14-Tagger) - 从图抽出 booru 标签，给二次元 LoRA 资料集用。 ![GitHub Repo stars](https://img.shields.io/github/stars/pythongosssss/ComfyUI-WD14-Tagger?style=social)
- [JoyCaption](https://github.com/fpgaminer/joycaption) - 为扩散模型训练做的图像描述模型，作者定位是开放且不审查。 ![GitHub Repo stars](https://img.shields.io/github/stars/fpgaminer/joycaption?style=social)
- [Dataset Workstation](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) - 角色 LoRA 的姿势矩阵、筛图与策展台。公开仓库预设是一般内容。 ![GitHub Repo stars](https://img.shields.io/github/stars/Pipe5linger/ComfyUI-Dataset-Workstation?style=social)
- [Dataset Workstation 成人包](https://civitai.red/models/3075130) - 同一专案的 18+ 资料包，作者故意不放在 GitHub。解压后要设 `ZIT_ENABLE_ADULT_PACK=1`。

## Production stacks

2026 年 12 月社群实际在跑的成人向漫画与短片，不是把 Civitai 热门角色卡再列一遍。角色 LoRA 多半绑着受保护角色，这份不收。情境 LoRA 必须跟下面的底模同一家族，Illustrious 的不能插进 Anima。

Lilim Works 在 2026-12-20 的量产决定是：显性格走 Hoseki Anima，慢但稳；过场格走 8 步的 Anima NSFW checkpoint；角色一致用 Anima Ref Adapter，不要用旧的 IPAdapter。对照组才是 WAI Illustrious。动态预告才接到 Wan 2.2。

- [Hoseki LustrousMix Anima v1.0](https://civitai.com/models/941345) - 二次元成人漫画目前 Lilim 量产在用的 Anima checkpoint。下载前对版本与杂凑。
- [Hoseki 的 Hugging Face 镜像](https://huggingface.co/LyliaEngine/hosekiLustrousmixAnima_animaV10) - 社群转存，不是作者本页。下载后对 SHA-256，不要只看档名。
- [Anima 底模](https://civitai.com/models/2458426) - 家族的起点。后续微调与 Ref Adapter 都要写自己对准哪一版。
- [Anima Ref Adapter Fast](https://civitai.com/models/3067683) - 用参考图守脸。它吃 Anima，不吃 Illustrious。
- [Anima 1.0 工作流](https://civitai.com/models/2658741) - 含 SFW／NSFW、图生提示词、turbo 与放大的 Comfy 工作流。
- [Anima Ultimate 工作流](https://civitai.com/models/2366583) - 另一套角色与风格工作流，SFW 与 NSFW 分开。
- [WAI Illustrious SDXL](https://civitai.com/models/827184) - Illustrious 家族现在的社群预设 checkpoint。2026-12-30 这页最新版是 v17。Lilim 12 月的对照用的是 v14，不要假设档名还一样。
- [WAI Illustrious 8 步工作流](https://civitai.com/models/1875254) - 把 WAI 收成少步流程。步数改了，CFG 也要跟作者卡走。
- [Wan 2.2 Remix 图生影片工作流](https://civitai.com/models/2519990) - 社群把 Remix、SVI 与自动提示词包成的工作流。这是流程档，不是官方 Wan 权重。

## Training

- [AI Toolkit](https://github.com/ostris/ai-toolkit) - 扩散模型微调工具，新底模通常最先出现在这里。 ![GitHub Repo stars](https://img.shields.io/github/stars/ostris/ai-toolkit?style=social)
- [OneTrainer](https://github.com/Nerogar/OneTrainer) - 另一套完整训练界面，适合要看验证损失、避免练过拟合的人。 ![GitHub Repo stars](https://img.shields.io/github/stars/Nerogar/OneTrainer?style=social)
- [kohya_ss GUI](https://github.com/bmaltais/kohya_ss) - SDXL 世代最熟的图形训练器。 ![GitHub Repo stars](https://img.shields.io/github/stars/bmaltais/kohya_ss?style=social)
- [sd-scripts](https://github.com/kohya-ss/sd-scripts) - 上面那个 GUI 底下的训练脚本。 ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/sd-scripts?style=social)
- [musubi-tuner](https://github.com/kohya-ss/musubi-tuner) - 影片 LoRA，实务上用来练 Wan，也涵盖较新的图像家族。 ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/musubi-tuner?style=social)
- [diffusion-pipe](https://github.com/tdrussell/diffusion-pipe) - 用 pipeline parallel 练扩散模型，多卡时才有明显意义。 ![GitHub Repo stars](https://img.shields.io/github/stars/tdrussell/diffusion-pipe?style=social)
- [SimpleTuner](https://github.com/bghira/SimpleTuner) - 图像、影片、音讯扩散模型的通用微调套件。 ![GitHub Repo stars](https://img.shields.io/github/stars/bghira/SimpleTuner?style=social)
- [kohya-trainer](https://github.com/Linaqruf/kohya-trainer) - Colab 一键练 LoRA，作者目前写明对准 Illustrious、NoobAI、Anima、MOSS-Image。 ![GitHub Repo stars](https://img.shields.io/github/stars/Linaqruf/kohya-trainer?style=social)

## ComfyUI nodes

这些不是成人模型，但没有它们，上面的工作流跑不起来。

- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) - 用 GGUF 量化权重，14B 影片模型靠它才进得了较小的显卡。 ![GitHub Repo stars](https://img.shields.io/github/stars/city96/ComfyUI-GGUF?style=social)
- [Nunchaku](https://github.com/nunchux-ai/nunchaku) - 4-bit 扩散推理。ICLR 2025 spotlight。 ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/nunchaku?style=social)
- [ComfyUI-nunchaku](https://github.com/nunchux-ai/ComfyUI-nunchaku) - Nunchaku 的 ComfyUI 外挂。 ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/ComfyUI-nunchaku?style=social)
- [Video Helper Suite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) - 载入、合并、输出影片。 ![GitHub Repo stars](https://img.shields.io/github/stars/Kosinkadink/ComfyUI-VideoHelperSuite?style=social)
- [Frame Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) - 补帧。生成长度不够时用，不要拿它假装模型本身的动态。 ![GitHub Repo stars](https://img.shields.io/github/stars/Fannovel16/ComfyUI-Frame-Interpolation?style=social)
- [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) - 侦测、局部重绘、放大。修脸与修手靠这类细节器，而不是把整张图重抽。 ![GitHub Repo stars](https://img.shields.io/github/stars/ltdrdata/ComfyUI-Impact-Pack?style=social)
- [IPAdapter Plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus) - 用参考图守角色。它管的是旧一代 SDXL／SD1.5 路线，换到 Qwen 或 Wan 要改用该家族的参考方法。 ![GitHub Repo stars](https://img.shields.io/github/stars/cubiq/ComfyUI_IPAdapter_plus?style=social)
- [LayerDiffuse](https://github.com/huchenlei/ComfyUI-layerdiffuse) - 透明图层，做游戏素材与立绘时用。 ![GitHub Repo stars](https://img.shields.io/github/stars/huchenlei/ComfyUI-layerdiffuse?style=social)
- [ComfyUI-Qlip](https://github.com/TheStageAI/ComfyUI-Qlip) - 量化与推理加速节点。 ![GitHub Repo stars](https://img.shields.io/github/stars/TheStageAI/ComfyUI-Qlip?style=social)

## Agents

目标是让 Agent 呼叫你自己的 ComfyUI，而不是把整个节点清单塞进上下文。

- [comfy-mcp](https://github.com/Comfy-Org/comfy-mcp) - Comfy 官方的本机 MCP，让 Agent 跑你这台机器上的 ComfyUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/comfy-mcp?style=social)
- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) - 社群的本机控制面，含侧边栏 Agent，能出图、出影片、改当前图。 ![GitHub Repo stars](https://img.shields.io/github/stars/artokun/comfyui-mcp?style=social)
- [comfy-recipe-kit](https://github.com/ausboss/comfy-recipe-kit) - 把 ComfyUI 收成很小的工具面，用自然语言出图与出片。工具越少，Agent 越不容易在节点目录里迷路。 ![GitHub Repo stars](https://img.shields.io/github/stars/ausboss/comfy-recipe-kit?style=social)
- [ComfyUI Copilot](https://github.com/ATH-MaaS/ComfyUI-Copilot) - 图内的辅助节点，帮你改工作流。 ![GitHub Repo stars](https://img.shields.io/github/stars/ATH-MaaS/ComfyUI-Copilot?style=social)
- [comfyui_LLM_party](https://github.com/heshengtao/comfyui_LLM_party) - 把 LLM、MCP 与若干多模态节点放进 ComfyUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/heshengtao/comfyui_LLM_party?style=social)
- [ComfyUI Skills](https://github.com/HuangYuChuh/ComfyUI_Skills_OpenClaw) - 给 OpenClaw、Hermes、Codex、Claude Code 用的工作流 skill，定位是官方 MCP 的补充。 ![GitHub Repo stars](https://img.shields.io/github/stars/HuangYuChuh/ComfyUI_Skills_OpenClaw?style=social)
- [konte](https://github.com/shiwano/konte) - 让 coding agent 跑影片制作流程。 ![GitHub Repo stars](https://img.shields.io/github/stars/shiwano/konte?style=social)
- [qwen21-nsfw-pose-skill](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) - Qwen-Image 2.1 的成人向姿势出图 skill，含姿势参考，权重另下。 ![GitHub Repo stars](https://img.shields.io/github/stars/Arekejoker/qwen21-nsfw-pose-skill?style=social)
- [Google Colab CLI](https://github.com/googlecolab/google-colab-cli) - 官方 CLI，用来操作 Colab runtime。适合把重的出图丢到云端 GPU，再把档案拉回本机。 ![GitHub Repo stars](https://img.shields.io/github/stars/googlecolab/google-colab-cli?style=social)
- [Hugging Face Hub CLI](https://github.com/huggingface/huggingface_hub) - 下载、上传与管理权重的官方客户端。 ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social)
- [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) - 任何 LLM 控制 Blender。游戏资产要进 3D 时用，跟扩散模型无关。 ![GitHub Repo stars](https://img.shields.io/github/stars/ahujasid/mcp-for-blender?style=social)
- [LTX Director](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) - ComfyUI 里的 LTX 时间轴编辑器，涵盖图生影片、文生影片、首尾帧与声音。2026 年 r/comfyui 的高分讨论指向这支开放剪辑工具。 ![GitHub Repo stars](https://img.shields.io/github/stars/WhatDreamsCost/WhatDreamsCost-ComfyUI?style=social)
- [FreeField](https://github.com/neuregex/freefield) - 用开放权重在 ComfyUI 上重做一层 Higgsfield 式的图像、影片与声音应用。MIT。它换的是界面，不是审查政策；成片仍看你载入的权重。 ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/freefield?style=social)
- [ComfyUI-freefield](https://github.com/neuregex/ComfyUI-freefield) - 同一作者的 ComfyUI 节点。仓库没有自述，当 FreeField 的配套，不要单独当成教学。 ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/ComfyUI-freefield?style=social)
- [Open Higgsfield skills](https://github.com/mojomast/open-higgsfield-skills) - 给 Agent 的开放权重影片技能，涵盖 LTX、Flux Klein、Qwen、Wan。 ![GitHub Repo stars](https://img.shields.io/github/stars/mojomast/open-higgsfield-skills?style=social)
- [RS MultiCharacter Sampler](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler) - 让多个角色 LoRA 在同一张图里分开取样，减少互相染色。Civitai 上 2026-12-19 的实测文是搭配阅读。 ![GitHub Repo stars](https://img.shields.io/github/stars/raspie10032/ComfyUI_RS_MultiCharacter_Sampler?style=social)

## Hosted studios

这些服务拿来做出镜、运镜与付费 API。它们不是这份清单里的无审查路径。

- [Higgsfield](https://higgsfield.ai/) - 托管的影片与图像工作室，模型含 Kling、Seedance、Genjutsu 运镜。内容会经过平台与模型双方的过滤，没有一个“付费就关闭审查”的开关可当前提。
- [Higgsfield API](https://docs.higgsfield.ai/) - 同一套异步 API。金钥是 `HF_API_KEY_ID` 加 `HF_API_KEY_SECRET`，不要写进工作流档。
- [ComfyUI-Higgsfield](https://github.com/jutsuhq/ComfyUI-Higgsfield) - 用你自己的 Higgsfield 金钥在 ComfyUI 里呼叫 Seedance、Kling 与 Genjutsu，执行前显示价格。节点很小，当接线参考，不要把它理解成无审查 Wan。 ![GitHub Repo stars](https://img.shields.io/github/stars/jutsuhq/ComfyUI-Higgsfield?style=social)

本机要成人影片时，回到 [Video bases](#video-bases) 的 Wan 2.2。Higgsfield 留着做一般运镜与需要托管模型的镜头。

## Story agents

角色对话与出图是两条管线。文字模型的“去审查”不自动带来更好的图，也常常伴随行为偏差。

- [SillyTavern](https://github.com/SillyTavern/SillyTavern) - 本机角色卡与对话前端。AGPL-3.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=social)
- [koboldcpp](https://github.com/LostRuins/koboldcpp) - 单档跑 GGUF，给 SillyTavern 当后端。 ![GitHub Repo stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social)
- [Oathburn](https://github.com/Oathbreaker-AI/oathburn) - Heretic 的维护分叉，用来做消审查权重。Heretic 原仓库已于 2026-11-28 封存。 ![GitHub Repo stars](https://img.shields.io/github/stars/Oathbreaker-AI/oathburn?style=social)
- [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) - 另一套消审查／abliteration 工具。 ![GitHub Repo stars](https://img.shields.io/github/stars/elder-plinius/OBLITERATUS?style=social)
- [Uncensored AI Atlas](https://github.com/codejunkie99/uncensored-ai-atlas) - 依家族整理的消审查语言模型目录，附工具与论文索引。用目录找名字，再自己核对每个权重。 ![GitHub Repo stars](https://img.shields.io/github/stars/codejunkie99/uncensored-ai-atlas?style=social)
- [Awesome Uncensored AI Models](https://github.com/Anil-matcha/awesome-uncensored-ai-models) - 语言、图像、影片的低过滤模型索引，每个家族都标了“还要再验证”。 ![GitHub Repo stars](https://img.shields.io/github/stars/Anil-matcha/awesome-uncensored-ai-models?style=social)

不要把来路不明的消审查权重装进能执行工具、能读密钥的 Agent。文字去审查与“这个程式会不会外泄 `.env`”是两件事。

## License and limits

- 只生成明确是成年人的虚构角色。未成年人相关的模型、标签与提示词不在本清单的范围，也不要为了“风格”去擦边。
- 真人必须是你有权使用的本人或已获授权的素材。各地对深度伪造的规定不同。
- 能在 Civitai 或 Hugging Face 下载，只代表那个档案的授权，不代表角色著作权、商标或邻近的 LoRA 也能商用。
- Wan 2.2 的开放权重，依 Comfy 官方教学，是 Apache-2.0。Chroma1-HD 的模型卡写 Apache-2.0。FLUX、LTX、Hunyuan、NoobAI、Illustrious 都要逐个权重卡看，不要用家族名称推测。
- Illustrious XL v0.1 要求衍生模型保持开放，并限制把衍生模型做成别人拿不到权重的闭源商品。
- 游戏上架平台通常另有“游戏内即时生成成人内容”的规则。那是平台合约，不是模型授权，上架前读当前版本。
- 本清单不提供绕过 Higgsfield、Civitai 生成器或其他托管服务过滤器的步骤。要无审查成片，用你自己机器上的开放权重。

## Communities

- [r/comfyui](https://www.reddit.com/r/comfyui/) - 工作流与节点。
- [r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/) - 底模、LoRA 与训练方法的长讨论。
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - 本机语言模型，含消审查工具的实测与翻车。
- [r/SillyTavernAI](https://www.reddit.com/r/SillyTavernAI/) - 角色卡、后端与取样参数。
- [Civitai articles](https://civitai.com/articles) - 中长篇教学比 Reddit 串更适合当操作起点。

## Reading

经典论文与 2026 年仍值得整篇读的教学。操作细节以文章当时的模型卡为准，权重档名一季就会换。

- [Illustrious 论文](https://arxiv.org/abs/2409.19946) - Onoma AI 对这颗二次元基底怎么训练的说明。2024 年发表，仍是这个家族的源头文件，不是现在 Civitai 上那颗微调的说明书。
- [ComfyUI 第一张图](https://docs.comfy.org/get_started/first_generation) - 官方从空白画布接出文生图。先做一次，再打开别人的巨型工作流。
- [ComfyUI 基础课（2026）](https://comfy.org/learning/basics/) - 官方的节点、LoRA、ControlNet、重绘与图生影片短课。
- [Wan 2.2 ComfyUI 教学](https://docs.comfy.org/tutorials/video/wan/wan2_2) - 开放影片家族的官方起点。Apache-2.0 的说法写在这页。
- [本机 ComfyUI，2026-12 现况](https://civitai.com/articles/42308) - JustPassingThrough，2026-12-25。用显存而非型号年份决定你该跑哪一类模型。
- [MiniMax H3 用法](https://civitai.com/articles/40487) - Darksidewalker，2026-12-03。开放权重、原生声音、该下哪个剪枝档、以及不要用 GGUF 的理由。
- [MOSS-Image 提示词](https://civitai.com/articles/41650) - Digital Pastel，2026-12-18。把画面拆成 summary 与 items，避免多个角色互相染色。
- [一张图里的多个角色 LoRA](https://civitai.com/articles/41312) - tosermepls，2026-12-19。搭配 RS MultiCharacter Sampler，作者实测的是 Anima。
- [Blockshot 0.7.0](https://civitai.com/articles/40496) - Stable_Yogi，2026-12-04。从剧本切成短剧镜头的桌面工具。这是产品文，不是开放权重说明。

## Discussions

2026-12-30 从 r/comfyui 的年度高分列表读到的讨论，不是全文背书。X 的单则贴文这次没有逐条打开，所以不收状态连结。

- [MiniMax H3 在 3090 上的第一个镜头](https://www.reddit.com/r/comfyui/comments/1xf5r4l/my_first_scene_created_with_minimax_h3_in_comfyui/) - 2026-10-25。开放权重有声影片开始被拿来做完整场景。
- [同一角色的 1,750 支影片](https://www.reddit.com/r/comfyui/comments/1yvznil/i_spent_a_month_generating_1750_videos_of_the/) - 2026-12-28。一个月、一张 4080，讨论的是角色一致性而不是单张图。
- [6GB 显存的 H3 长片教学](https://www.reddit.com/r/comfyui/comments/1wo2dsg/comfyui_tutorial_minimax_h3_long_video_40_seconds/) - 2026-09-23。低显存能不能跑，看这类实测，不要看模型卡上的行销分辨率。
- [H3 角色替换](https://www.reddit.com/r/comfyui/comments/1xbljy9/character_swap_minimax_h3_referencetovideo_lora/) - 2026-10-21。参考影片加 LoRA 的换角路线。
- [MOSS-Image-SFT 四步](https://www.reddit.com/r/comfyui/comments/1x8tsgo/the_greatest_model_ever_mossimagesft_at_4_steps/) - 2026-10-18。蒸馏步数成为图像模型的预设争论。
- [Krea 2 身份编辑 LoRA](https://www.reddit.com/r/comfyui/comments/1v7sdez/it_turns_out_that_krea_2_identity_edit_lora_can/) - 2026-07-27。身份编辑不只是风格 LoRA。
- [LTX Director](https://www.reddit.com/r/comfyui/comments/1tczzpz/ltx_director_an_allinone_timeline_editor_i2v_t2v/) - 2026-05-14。把 LTX 收成时间轴，而不是一张静帧接一支影片。
- [8GB 的 LTX-2.3 Union Control LoRA](https://www.reddit.com/r/comfyui/comments/1tw6zsc/ltx23_union_control_lora_8gb_vram/) - 2026-06-03。控制与显存同时被拿出来讨论。
- [Claude Code 直接改 ComfyUI 图](https://www.reddit.com/r/comfyui/comments/1r6cc8b/claude_code_can_now_see_and_edit_your_comfyui/) - 2026-02-16。Agent 进工作流的早期高分串。
- [FreeField：用 ComfyUI 重做 Higgsfield](https://www.reddit.com/r/comfyui/comments/1xh73t4/freefield_higgsfield_rebuilt_on_comfyui_117_apps/) - 2026-10-27。托管工作室的开源对照，权重仍须自备。

## Related lists

- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - 只收 LTX-2。 ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [Top 100 ComfyUI](https://github.com/liusida/top-100-comfyui) - 依星数自动更新的 ComfyUI 仓库榜，不含成人向判断。 ![GitHub Repo stars](https://img.shields.io/github/stars/liusida/top-100-comfyui?style=social)
- [RTX 5090 24GB 实测](https://github.com/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark) - 一台笔电的速度与模型选择纪录，是单一硬件的数据，不是排行榜。 ![GitHub Repo stars](https://img.shields.io/github/stars/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark?style=social)
- [Uncensored image-gen wiki](https://github.com/cemini23/uncensored-image-gen-wiki) - 本地生成媒体的研究笔记，涵盖图像、影片、声音与训练工具。 ![GitHub Repo stars](https://img.shields.io/github/stars/cemini23/uncensored-image-gen-wiki?style=social)
- [ComfyUI local guide](https://github.com/JamesLam89/comfyui-local-guide) - 一台 8GB 笔电上的模型与 LoRA 盘点，适合对照“这个档到底放哪个资料夹”。 ![GitHub Repo stars](https://img.shields.io/github/stars/JamesLam89/comfyui-local-guide?style=social)

## Do not start here

- [Automatic1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - 历史上最大的 SD WebUI，维护速度已经落后 Forge、SD.Next 与 ComfyUI。查旧教学才需要。 ![GitHub Repo stars](https://img.shields.io/github/stars/AUTOMATIC1111/stable-diffusion-webui?style=social)
- [Heretic](https://github.com/p-e-w/heretic) - 已封存。新的工作改看 [Oathburn](https://github.com/Oathbreaker-AI/oathburn)。 ![GitHub Repo stars](https://img.shields.io/github/stars/p-e-w/heretic?style=social)
- [Awesome Stable Diffusion models（2022）](https://github.com/IntelligenXia/Awesome_stable_Diffusion_models) - 早期 NSFW 连结清单，不能代表现在的底模。 ![GitHub Repo stars](https://img.shields.io/github/stars/IntelligenXia/Awesome_stable_Diffusion_models?style=social)

## Credits

- [Lilim Works（リリム・ワークス）](https://www.lilimworks.com/) - 这个清单的协力公司。做的是把日本成人向游戏交给海外玩家：翻译、发行与选评。
- [ハニーティント](https://x.com/honeytint_art) - 清单的维护与写作。原动画制作现场，现在以 AI 与手绘做漫画和个人游戏。本人标明作品含成人向，未满 18 岁不要看。
  - [X](https://x.com/honeytint_art)
  - [Threads](https://www.threads.com/@honeytint_art)
  - [Instagram](https://www.instagram.com/honeytint_art/)

## Contributing

读 [contributing.md](contributing.md)。新条目要是你打得开的连结，并说明它属于哪个底模家族。

## Footnotes

- 页首的 `assets/mark.jpg`、`assets/hero.jpg`、`assets/pipeline.jpg` 在 2026-12-31 依 X 上同人志表纸的构图重画：人物偏一边，留一块标题空位。不是内文的图解。画面是成年角色，没有裸露。
- 2026-12-30 检查时，`https://civitai.red/collections/14138303` 回 HTTP 403，因此没有放进正文。
- Reddit 条目的标题取自当天的 r/comfyui 年度高分列表。单则贴文的分数会变，所以不写点数。X 的状态连结没有逐条核对，因此不收。
- `Comfy-Org/Wan_2.2_ComfyUI_Repackaged` 会转到 `Comfy-Org/Wan-2.2`，正文用转址后的连结。
- 搜索引擎索引里有些“awesome NSFW”仓库实际回 GitHub 404。本清单不收录打不开的条目。
