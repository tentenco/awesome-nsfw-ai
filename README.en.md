# Awesome NSFW AI

[繁體中文](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <img src="assets/mark.jpg" alt="AWESOME NSFW AI" width="280">
</p>

<p align="center">
  <img src="assets/hero.jpg" alt="Modern anime commercial banner: pale blue field, an adult in a black suit standing on the right" width="880">
</p>

> Adult (18+) image and video models, ComfyUI and LoRA workflows, and the agents that drive them.
> This list hosts no weights. It excludes minors, non-consensual real people, and any steps for bypassing a hosted service's filter.

Links were checked on 2026-12-30 with the GitHub API or an HTTP status. GitHub entries show a live star count. The three pictures are Japanese anime illustrations made that day with Higgsfield CLI and Muse Image 2.0. They are not sample outputs.


## How to pick

| Layer | What it does | Start here |
| --- | --- | --- |
| **Hub** | Find weights and workflows | Civitai, Hugging Face, PixAI |
| **Base** | The family a LoRA must match | Anima, Illustrious, Wan, LTX |
| **LoRA** | Same family only; speed LoRAs change the step count | Ref Adapter, Lightning, DMD |
| **Agent** | Call local ComfyUI, not a filtered studio | comfy-mcp, recipe kit |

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

Pick the base-model family first, then a LoRA from that same family. SDXL, Flux, Qwen-Image, Wan, and LTX LoRAs do not mix.

Wan 2.2 14B image-to-video usually needs the high-noise and low-noise experts as a pair. Speed LoRAs (Lightning, DMD) change the step count and CFG. Do not reuse a 30–50 step setup.

Local ComfyUI is the main path. Browser sites are for browsing work and LoRAs. Paid studios are for camera moves. Most of them are not uncensored engines.

## Choose a pipeline

<p align="center">
  <img src="assets/pipeline.jpg" alt="Simple commercial banner: mostly empty space, an adult in a long coat walking through" width="880">
</p>

- Anime game stills: ComfyUI plus an Illustrious or NoobAI checkpoint, with booru tags. The LoRA must name that same base.
- Natural language, realism, or a commercial license: start with [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD) (Apache-2.0). Qwen-Image and Z-Image use a different weight and LoRA stack.
- A character has to move: lock the still, then use Wan 2.2 image-to-video. Text-to-video is worse at holding a face and a pose.
- About 8 GB of VRAM: the official docs say Wan 2.2 TI2V-5B can run with ComfyUI offload. For 14B, look at FP8, GGUF, or Lightning.
- Short clips with sound: LTX-2 / 2.3. The GitHub code is Apache-2.0. The weight page has its own terms. Read the weight card before commercial or adult use.
- An agent that renders over and over: local ComfyUI plus a small MCP surface. Do not attach an uncensored language model to a coding agent that can read `.env` files and SSH keys.

## Model hubs

The main indexes of community weights. One page often mixes commercial and non-commercial files. Read that version's license. Do not trust the site name.

- [Civitai](https://civitai.com/) - Largest site for checkpoints, LoRAs, workflows, and articles. The on-site generator has its own content rules. That is not the same as downloading a weight.
- [Civitai models](https://civitai.com/models) - Model index. Filter by base model so an Illustrious LoRA never lands in Flux.
- [Civitai articles](https://civitai.com/articles) - Community guides. Late 2026 still has long pieces on MiniMax, MOSS, and local ComfyUI.
- [Civitai.red](https://civitai.red/) - Alternate Civitai front the community uses. Some collection URLs return 403. Use the homepage when it loads.
- [PixAI](https://pixai.art/) - Browser anime generator built around its own Tsubaki model, plus a large community library.
- [PixAI NSFW models](https://pixai.art/tags/nsfw/models) - In-site NSFW model and LoRA tag. Good for browsing a look. It does not grant you a commercial license.
- [Tensor.Art](https://tensor.art/) - Hosted generation and model hosting. LoRAs cover Krea, Anima, Illustrious, and others.
- [OpenArt](https://openart.ai/) - Searchable ComfyUI workflow gallery. Use it to edit a graph, not as a trust boundary.
- [Fictional.ai](https://fictional.ai/) - Hosted tryout named on the Chroma model card.
- [Hugging Face: retrocool/nsfw-loras](https://huggingface.co/collections/retrocool/nsfw-loras) - Community NSFW LoRA index. Quality and subject matter are mixed. This list does not endorse each file.

## Local engines

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Node-based diffusion backend. The default engine here. GPL-3.0. ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI?style=social)
- [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager) - Install, disable, and update custom nodes. ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI-Manager?style=social)
- [Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop) - Official desktop shell. The older `Comfy-Org/desktop` is archived. ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/Comfy-Desktop?style=social)
- [Workflow templates](https://github.com/Comfy-Org/workflow_templates) - Official templates, including Wan 2.2 text-to-video, image-to-video, and first-last frame. ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/workflow_templates?style=social)
- [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) - Still a fast WebUI for the SDXL family. ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/stable-diffusion-webui-forge?style=social)
- [SD.Next](https://github.com/vladmandic/sdnext) - Another all-in-one WebUI for image and video. ![GitHub Repo stars](https://img.shields.io/github/stars/vladmandic/sdnext?style=social)
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - Local creative workspace. Apache-2.0. ![GitHub Repo stars](https://img.shields.io/github/stars/invoke-ai/InvokeAI?style=social)
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) - Pure C/C++ inference for SD, Flux, Wan, Qwen-Image, and Z-Image. Useful on low VRAM and without a full Python stack. ![GitHub Repo stars](https://img.shields.io/github/stars/leejet/stable-diffusion.cpp?style=social)
- [FramePack](https://github.com/lllyasviel/FramePack) - Splits long video so it can run on a consumer GPU. ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/FramePack?style=social)
- [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) - Docker-free local studio for chat, image, video, and a coding agent. Know which process can see your keys. ![GitHub Repo stars](https://img.shields.io/github/stars/PurpleDoubleD/locally-uncensored?style=social)
- [NVAI-open](https://github.com/Mantux775/NVAI-open) - Local studio for image, video with sound, voice, and 3D, with its own censorship labels. Those labels are the project's judgment. Still read the weight card. ![GitHub Repo stars](https://img.shields.io/github/stars/Mantux775/NVAI-open?style=social)

## Image bases

Choose the family, then collect LoRAs for that family. These are bases, not a ranking of adult LoRAs.

- [Illustrious XL v0.1](https://huggingface.co/OnomaAIResearch/Illustrious-xl-early-release-v0) - Early public weight of the anime SDXL base. Fair AI Public License: derivatives stay open. What people actually run now is a later Civitai finetune. Point the LoRA at that finetune, not at v0.1.
- [NoobAI-XL 1.1](https://huggingface.co/Laxhar/noobai-XL-1.1) - Anime SDXL-family weight, flagged Not-For-All-Audiences on Hugging Face. Read the card. Do not assume commercial use.
- [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD) - 8.9B text-to-image base on FLUX.1-schnell. Apache-2.0. The card says it was not aligned to a safety filter. A ComfyUI workflow is included.
- [Chroma1-Flash](https://huggingface.co/lodestones/Chroma1-Flash) - Fast CFG variant of the same series.
- [Chroma training code](https://github.com/lodestone-rock/flow) - The author's code repository. ![GitHub Repo stars](https://img.shields.io/github/stars/lodestone-rock/flow?style=social)
- [Qwen-Image](https://github.com/QwenLM/Qwen-Image) - Tongyi image base, strong at text rendering and image edit. Adult behavior depends on the LoRA and the exact weight, not on this repo. ![GitHub Repo stars](https://img.shields.io/github/stars/QwenLM/Qwen-Image?style=social)
- [Z-Image](https://github.com/Tongyi-MAI/Z-Image) - Tongyi's efficient image model. Its LoRAs do not transfer to Qwen-Image or SDXL. ![GitHub Repo stars](https://img.shields.io/github/stars/Tongyi-MAI/Z-Image?style=social)
- [FLUX.1](https://github.com/black-forest-labs/flux) - Official inference repo. Licenses differ by variant. Dev is often non-commercial and schnell is Apache-2.0. Read each weight card. ![GitHub Repo stars](https://img.shields.io/github/stars/black-forest-labs/flux?style=social)
- [Community finetunes of Pony, Illustrious, and NoobAI](https://civitai.com/search/models?query=illustrious) - The live anime LoRA ecosystem is on Civitai, not in one GitHub repo. Check the base-model tag after you search.

## Video bases

- [Wan 2.2](https://github.com/Wan-Video/Wan2.2) - The open video family to learn first. The official Comfy guide says Apache-2.0, including commercial use, if you keep the license notice. ![GitHub Repo stars](https://img.shields.io/github/stars/Wan-Video/Wan2.2?style=social)
- [Wan 2.2 ComfyUI guide](https://docs.comfy.org/tutorials/video/wan/wan2_2) - Text-to-video, image-to-video, first-last frame, and which folder the 5B and 14B files go in.
- [Comfy-Org/Wan-2.2](https://huggingface.co/Comfy-Org/Wan-2.2) - Official repack that drops into ComfyUI.
- [Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) - Shared 5B for text and image. The official guide says 8 GB with offload.
- [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) - 14B image-to-video, high-noise and low-noise experts.
- [Wan2.2-T2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) - 14B text-to-video.
- [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) - The community Wan nodes most people actually use. More LoRA and sampler options than the native nodes. ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-WanVideoWrapper?style=social)
- [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy) - Comfy-format weights and LoRAs for those nodes.
- [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) - 4-step speed LoRA. Change the step count. Do not keep the slow workflow.
- [Wan2.2 I2V General NSFW LoRA](https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA) - Widely downloaded general adult image-to-video LoRA, flagged Not-For-All-Audiences. It is a motion adapter, not a new base.
- [LTX-2](https://github.com/Lightricks/LTX-2) - Official inference and LoRA trainer for a model that emits picture and sound together. ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/LTX-2?style=social)
- [LTX-2 weights](https://huggingface.co/Lightricks/LTX-2) - Full model, distilled model, and spatial or temporal upscalers. The code LICENSE is Apache-2.0. The weights have a separate direct-use license.
- [LTX-2.3 weights](https://huggingface.co/Lightricks/LTX-2.3) - Newer weights. When the card names a newer version, trust the card over an old tutorial.
- [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) - ComfyUI support for LTX. ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/ComfyUI-LTXVideo?style=social)
- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - Focused list of LTX-2 models, encoders, workflows, and LoRAs. ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [LTX2.3 DMD LoRA](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora) - Distillation LoRA for fewer steps on LTX 2.3. It is not an adult-content model.
- [10S Comfy nodes](https://github.com/TenStrip/10S-Comfy-nodes) - Comfy nodes from that LoRA's author. ![GitHub Repo stars](https://img.shields.io/github/stars/TenStrip/10S-Comfy-nodes?style=social)
- [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) - Tencent's open video framework. The license is not plain Apache. Read the repo. ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo?style=social)
- [HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) - Lighter follow-up. ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo-1.5?style=social)
- [ComfyUI-HunyuanVideoWrapper](https://github.com/kijai/ComfyUI-HunyuanVideoWrapper) - Hunyuan nodes for ComfyUI. ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-HunyuanVideoWrapper?style=social)
- [CogVideo](https://github.com/zai-org/CogVideo) - Zhipu text-to-video and image-to-video. Apache-2.0 applies to this code repo. Check the checkpoint card. ![GitHub Repo stars](https://img.shields.io/github/stars/zai-org/CogVideo?style=social)
- [ComfyUI-FramePackWrapper](https://github.com/kijai/ComfyUI-FramePackWrapper) - FramePack inside ComfyUI. ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-FramePackWrapper?style=social)

## LoRA practice

- A LoRA serves only the base and version it was trained on. If the filename does not name the base, do not load it.
- Stack speed, style, and character LoRAs separately. Use one speed LoRA at a time, with the step count and CFG from its card.
- Many anime character files depict protected characters. A download is not a license to sell a game or merchandise.
- [ComfyUI Lora Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) - Browse, sort, and download LoRAs inside ComfyUI, and write the recipe back into the workflow. ![GitHub Repo stars](https://img.shields.io/github/stars/willmiao/ComfyUI-Lora-Manager?style=social)
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) - The usual stack nodes, including Power Lora Loader. ![GitHub Repo stars](https://img.shields.io/github/stars/rgthree/rgthree-comfy?style=social)
- [Realtime LoRA](https://github.com/shootthesound/comfyUI-Realtime-Lora) - Train and save inside ComfyUI. Supported families include Z-Image, Flux, SDXL, and Wan 2.2. ![GitHub Repo stars](https://img.shields.io/github/stars/shootthesound/comfyUI-Realtime-Lora?style=social)
- [Seventh Moon LoRA Studio](https://github.com/marcmalade/SeventhMoon-LoRA-Studio) - One node for the whole stack, with Civitai example prompts and a separate NSFW visibility lock. ![GitHub Repo stars](https://img.shields.io/github/stars/marcmalade/SeventhMoon-LoRA-Studio?style=social)
- [WD14 Tagger](https://github.com/pythongosssss/ComfyUI-WD14-Tagger) - Pulls booru tags from images for anime LoRA datasets. ![GitHub Repo stars](https://img.shields.io/github/stars/pythongosssss/ComfyUI-WD14-Tagger?style=social)
- [JoyCaption](https://github.com/fpgaminer/joycaption) - Image captioner built for diffusion training. The author presents it as open and uncensored. ![GitHub Repo stars](https://img.shields.io/github/stars/fpgaminer/joycaption?style=social)
- [Dataset Workstation](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) - Pose matrix, culling, and curation for character LoRAs. The public repo defaults to general content. ![GitHub Repo stars](https://img.shields.io/github/stars/Pipe5linger/ComfyUI-Dataset-Workstation?style=social)
- [Dataset Workstation adult pack](https://civitai.red/models/3075130) - The same project's 18+ data pack, kept off GitHub on purpose. Set `ZIT_ENABLE_ADULT_PACK=1` after you unpack it.

## Production stacks

What adult comics and short clips were actually running in December 2026. This is not a dump of popular character cards. Those usually depict protected characters, so they stay off this list. A situational LoRA has to match the base below. An Illustrious LoRA does not go into Anima.

Lilim Works' 2026-12-20 production decision: explicit panels use Hoseki Anima, slower and steadier. Transition panels use an 8-step Anima NSFW checkpoint. Character lock uses an Anima Ref Adapter, not the older IPAdapter. WAI Illustrious is the comparison checkpoint. Motion trailers go to Wan 2.2 only after the still is stable.

- [Hoseki LustrousMix Anima v1.0](https://civitai.com/models/941345) - The Anima checkpoint Lilim standardized on for adult anime comic stills. Match the version and hash before you use it.
- [Hoseki Hugging Face mirror](https://huggingface.co/LyliaEngine/hosekiLustrousmixAnima_animaV10) - A community reupload, not the author's page. Check the SHA-256. Do not trust the filename alone.
- [Anima base](https://civitai.com/models/2458426) - The family starting point. Later finetunes and Ref Adapters must name which version they target.
- [Anima Ref Adapter Fast](https://civitai.com/models/3067683) - Holds a face from a reference image. It expects Anima, not Illustrious.
- [Anima 1.0 workflow](https://civitai.com/models/2658741) - A Comfy workflow with SFW and NSFW paths, image-to-prompt, turbo, and upscale.
- [Anima Ultimate workflow](https://civitai.com/models/2366583) - Another character and style workflow, with SFW and NSFW kept separate.
- [WAI Illustrious SDXL](https://civitai.com/models/827184) - The community default Illustrious checkpoint. The latest version on this page was v17 on 2026-12-30. Lilim's December comparison used v14. Do not assume the filename still matches.
- [WAI Illustrious 8-step workflow](https://civitai.com/models/1875254) - A few-step WAI graph. The step count changes, so the CFG has to follow the author's card.
- [Wan 2.2 Remix image-to-video workflow](https://civitai.com/models/2519990) - A community graph that packs Remix, SVI, and automatic prompting. It is a workflow file, not the official Wan weights.

## Training

- [AI Toolkit](https://github.com/ostris/ai-toolkit) - Diffusion finetuning. New bases usually show up here first. ![GitHub Repo stars](https://img.shields.io/github/stars/ostris/ai-toolkit?style=social)
- [OneTrainer](https://github.com/Nerogar/OneTrainer) - Full training UI, useful when you want validation loss and a way to catch overfitting. ![GitHub Repo stars](https://img.shields.io/github/stars/Nerogar/OneTrainer?style=social)
- [kohya_ss GUI](https://github.com/bmaltais/kohya_ss) - The familiar graphical trainer for the SDXL generation. ![GitHub Repo stars](https://img.shields.io/github/stars/bmaltais/kohya_ss?style=social)
- [sd-scripts](https://github.com/kohya-ss/sd-scripts) - Training scripts under that GUI. ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/sd-scripts?style=social)
- [musubi-tuner](https://github.com/kohya-ss/musubi-tuner) - Video LoRAs. In practice this is how people train Wan, and it also covers newer image families. ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/musubi-tuner?style=social)
- [diffusion-pipe](https://github.com/tdrussell/diffusion-pipe) - Pipeline-parallel diffusion training. It matters when you have more than one GPU. ![GitHub Repo stars](https://img.shields.io/github/stars/tdrussell/diffusion-pipe?style=social)
- [SimpleTuner](https://github.com/bghira/SimpleTuner) - General finetuning kit for image, video, and audio diffusion. ![GitHub Repo stars](https://img.shields.io/github/stars/bghira/SimpleTuner?style=social)
- [kohya-trainer](https://github.com/Linaqruf/kohya-trainer) - One-click Colab LoRA training. The author currently targets Illustrious, NoobAI, Anima, and MOSS-Image. ![GitHub Repo stars](https://img.shields.io/github/stars/Linaqruf/kohya-trainer?style=social)

## ComfyUI nodes

These are not adult models. The workflows above do not run without them.

- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) - GGUF weights. This is how a 14B video model fits a smaller card. ![GitHub Repo stars](https://img.shields.io/github/stars/city96/ComfyUI-GGUF?style=social)
- [Nunchaku](https://github.com/nunchux-ai/nunchaku) - 4-bit diffusion inference. ICLR 2025 spotlight. ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/nunchaku?style=social)
- [ComfyUI-nunchaku](https://github.com/nunchux-ai/ComfyUI-nunchaku) - The ComfyUI plugin. ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/ComfyUI-nunchaku?style=social)
- [Video Helper Suite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) - Load, join, and save video. ![GitHub Repo stars](https://img.shields.io/github/stars/Kosinkadink/ComfyUI-VideoHelperSuite?style=social)
- [Frame Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) - Extra frames. Use it when the clip is too short. Do not pretend it is the model's motion. ![GitHub Repo stars](https://img.shields.io/github/stars/Fannovel16/ComfyUI-Frame-Interpolation?style=social)
- [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) - Detect, inpaint, and upscale. Fix a face or a hand here instead of rerolling the whole image. ![GitHub Repo stars](https://img.shields.io/github/stars/ltdrdata/ComfyUI-Impact-Pack?style=social)
- [IPAdapter Plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus) - Hold a character with a reference image. This is the older SDXL and SD1.5 path. Qwen and Wan need that family's own reference method. ![GitHub Repo stars](https://img.shields.io/github/stars/cubiq/ComfyUI_IPAdapter_plus?style=social)
- [LayerDiffuse](https://github.com/huchenlei/ComfyUI-layerdiffuse) - Transparent layers for game assets and character art. ![GitHub Repo stars](https://img.shields.io/github/stars/huchenlei/ComfyUI-layerdiffuse?style=social)
- [ComfyUI-Qlip](https://github.com/TheStageAI/ComfyUI-Qlip) - Quantization and inference speed nodes. ![GitHub Repo stars](https://img.shields.io/github/stars/TheStageAI/ComfyUI-Qlip?style=social)

## Agents

The goal is an agent that calls your ComfyUI, not an agent that swallows the whole node catalog.

- [comfy-mcp](https://github.com/Comfy-Org/comfy-mcp) - Official local MCP so an agent can run the ComfyUI on your machine. ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/comfy-mcp?style=social)
- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) - Community local control plane, with a sidebar agent that can render image and video and edit the live graph. ![GitHub Repo stars](https://img.shields.io/github/stars/artokun/comfyui-mcp?style=social)
- [comfy-recipe-kit](https://github.com/ausboss/comfy-recipe-kit) - A very small tool surface for plain-language image and video. Fewer tools, fewer ways to get lost in the node list. ![GitHub Repo stars](https://img.shields.io/github/stars/ausboss/comfy-recipe-kit?style=social)
- [ComfyUI Copilot](https://github.com/ATH-MaaS/ComfyUI-Copilot) - In-graph helper for editing workflows. ![GitHub Repo stars](https://img.shields.io/github/stars/ATH-MaaS/ComfyUI-Copilot?style=social)
- [comfyui_LLM_party](https://github.com/heshengtao/comfyui_LLM_party) - LLM, MCP, and some multimodal nodes inside ComfyUI. ![GitHub Repo stars](https://img.shields.io/github/stars/heshengtao/comfyui_LLM_party?style=social)
- [ComfyUI Skills](https://github.com/HuangYuChuh/ComfyUI_Skills_OpenClaw) - Workflow skills for OpenClaw, Hermes, Codex, and Claude Code. Meant as a complement to the official MCP. ![GitHub Repo stars](https://img.shields.io/github/stars/HuangYuChuh/ComfyUI_Skills_OpenClaw?style=social)
- [konte](https://github.com/shiwano/konte) - Lets a coding agent run a video production flow. ![GitHub Repo stars](https://img.shields.io/github/stars/shiwano/konte?style=social)
- [qwen21-nsfw-pose-skill](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) - Adult pose skill for Qwen-Image 2.1, with pose references. Weights are a separate download. ![GitHub Repo stars](https://img.shields.io/github/stars/Arekejoker/qwen21-nsfw-pose-skill?style=social)
- [Google Colab CLI](https://github.com/googlecolab/google-colab-cli) - Official CLI for Colab runtimes. Useful when the heavy render goes to a cloud GPU and the files come back. ![GitHub Repo stars](https://img.shields.io/github/stars/googlecolab/google-colab-cli?style=social)
- [Hugging Face Hub CLI](https://github.com/huggingface/huggingface_hub) - Official client for downloading and managing weights. ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social)
- [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) - Any LLM driving Blender. For 3D game assets, not for diffusion. ![GitHub Repo stars](https://img.shields.io/github/stars/ahujasid/mcp-for-blender?style=social)
- [LTX Director](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) - LTX timeline editor in ComfyUI: image-to-video, text-to-video, first-last frame, and audio. A high-scoring 2026 r/comfyui thread points here. ![GitHub Repo stars](https://img.shields.io/github/stars/WhatDreamsCost/WhatDreamsCost-ComfyUI?style=social)
- [FreeField](https://github.com/neuregex/freefield) - Higgsfield-style image, video, and audio apps on ComfyUI, open weights only. MIT. It replaces the interface, not a content policy. The output still depends on the weights you load. ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/freefield?style=social)
- [ComfyUI-freefield](https://github.com/neuregex/ComfyUI-freefield) - Companion nodes from the same author. The repo has no description. Treat it as part of FreeField, not as a tutorial. ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/ComfyUI-freefield?style=social)
- [Open Higgsfield skills](https://github.com/mojomast/open-higgsfield-skills) - Agent skills for open-weight video across LTX, Flux Klein, Qwen, and Wan. ![GitHub Repo stars](https://img.shields.io/github/stars/mojomast/open-higgsfield-skills?style=social)
- [RS MultiCharacter Sampler](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler) - Samples several character LoRAs in one image so they bleed less. Read it with the 2026-12-19 Civitai test, which used Anima. ![GitHub Repo stars](https://img.shields.io/github/stars/raspie10032/ComfyUI_RS_MultiCharacter_Sampler?style=social)

## Hosted studios

Use these for shots, camera language, and a paid API. They are not the uncensored path in this list.

- [Higgsfield](https://higgsfield.ai/) - Hosted video and image studio. Models include Kling, Seedance, and Genjutsu motion transfer. Content passes both the platform filter and the model's filter. Do not assume a paid plan turns that off.
- [Higgsfield API](https://docs.higgsfield.ai/) - The same async API. The key is `HF_API_KEY_ID` plus `HF_API_KEY_SECRET`. Do not commit it into a workflow file.
- [ComfyUI-Higgsfield](https://github.com/jutsuhq/ComfyUI-Higgsfield) - Calls Seedance, Kling, and Genjutsu from ComfyUI with your own key, and shows the price before the run. It is a small connector, not an uncensored Wan. ![GitHub Repo stars](https://img.shields.io/github/stars/jutsuhq/ComfyUI-Higgsfield?style=social)

For adult video on your own machine, go back to Wan 2.2 under [Video bases](#video-bases). Keep Higgsfield for ordinary camera moves and hosted models.

## Story agents

Character chat and image generation are two pipelines. Removing a text model's refusals does not improve the picture, and it often changes the model's behavior in other ways.

- [SillyTavern](https://github.com/SillyTavern/SillyTavern) - Local character-card and chat front end. AGPL-3.0. ![GitHub Repo stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=social)
- [koboldcpp](https://github.com/LostRuins/koboldcpp) - One-file GGUF runner, used as a SillyTavern backend. ![GitHub Repo stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social)
- [Oathburn](https://github.com/Oathbreaker-AI/oathburn) - Maintained fork of Heretic for refusal-removed weights. The original Heretic repo was archived on 2026-11-28. ![GitHub Repo stars](https://img.shields.io/github/stars/Oathbreaker-AI/oathburn?style=social)
- [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) - Another abliteration tool. ![GitHub Repo stars](https://img.shields.io/github/stars/elder-plinius/OBLITERATUS?style=social)
- [Uncensored AI Atlas](https://github.com/codejunkie99/uncensored-ai-atlas) - Family index of refusal-removed language models, plus tools and papers. Use it to find a name, then check that weight yourself. ![GitHub Repo stars](https://img.shields.io/github/stars/codejunkie99/uncensored-ai-atlas?style=social)
- [Awesome Uncensored AI Models](https://github.com/Anil-matcha/awesome-uncensored-ai-models) - Index of low-filter language, image, and video models. Each family is marked as still needing verification. ![GitHub Repo stars](https://img.shields.io/github/stars/Anil-matcha/awesome-uncensored-ai-models?style=social)

Do not load an uncensored weight from an unknown source into an agent that can run tools and read secrets. "The text model refuses less" and "this program might leak `.env`" are different questions.

## License and limits

- Generate only fictional adults. Models, tags, and prompts that depict or sexualize minors are out of scope. Do not edge toward that for "style."
- A real person must be you, with the right to use the material, or someone who licensed it. Deepfake rules differ by country.
- A file on Civitai or Hugging Face licenses that file. It does not license the character's copyright, trademarks, or the LoRA next to it.
- Wan 2.2's open weights are Apache-2.0 according to the official Comfy guide. The Chroma1-HD card says Apache-2.0. FLUX, LTX, Hunyuan, NoobAI, and Illustrious must be read card by card. Do not infer the license from the family name.
- Illustrious XL v0.1 requires derivatives to stay open, and it limits turning a derivative into a closed product whose weights other people cannot obtain.
- Game stores usually have a separate rule for adult content generated live inside a game. That is a platform contract, not a model license. Read the current policy before you ship.
- This list does not explain how to bypass the filter on Higgsfield, the Civitai generator, or any other hosted service. For an uncensored finished clip, use open weights on your own machine.

## Communities

- [r/comfyui](https://www.reddit.com/r/comfyui/) - Workflows and nodes.
- [r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/) - Long threads on bases, LoRAs, and training.
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - Local language models, including tests and failures of refusal-removal tools.
- [r/SillyTavernAI](https://www.reddit.com/r/SillyTavernAI/) - Character cards, backends, and sampler settings.
- [Civitai articles](https://civitai.com/articles) - Better as a starting procedure than a Reddit thread.

## Reading

The paper that started a family, and 2026 guides that are still worth reading whole. File names change within a season. Trust the card from the day you download.

- [Illustrious paper](https://arxiv.org/abs/2409.19946) - How Onoma AI trained the anime base. Published in 2024. It is the family's source document, not the manual for today's Civitai finetune.
- [Your first ComfyUI image](https://docs.comfy.org/get_started/first_generation) - Official text-to-image from an empty canvas. Build it once before you open someone else's huge graph.
- [ComfyUI basics (2026)](https://comfy.org/learning/basics/) - Official short courses on nodes, LoRAs, ControlNet, inpainting, and image-to-video.
- [Wan 2.2 ComfyUI guide](https://docs.comfy.org/tutorials/video/wan/wan2_2) - Official start for the open video family. The Apache-2.0 statement is on this page.
- [ComfyUI locally, as of December 2026](https://civitai.com/articles/42308) - JustPassingThrough, 2026-12-25. Pick the model class from VRAM, not from the year in the name.
- [How to use MiniMax H3](https://civitai.com/articles/40487) - Darksidewalker, 2026-12-03. Open weights, native audio, which pruned file to download, and why not to use GGUF here.
- [MOSS-Image prompts](https://civitai.com/articles/41650) - Digital Pastel, 2026-12-18. Split the picture into a summary and items so characters stop bleeding into each other.
- [Several character LoRAs in one image](https://civitai.com/articles/41312) - tosermepls, 2026-12-19. Pairs with RS MultiCharacter Sampler. The author's test used Anima.
- [Blockshot 0.7.0](https://civitai.com/articles/40496) - Stable_Yogi, 2026-12-04. Desktop tool that cuts a script into short-drama shots. This is a product note, not an open-weight manual.

## Discussions

Threads read from r/comfyui's top-of-year listing on 2026-12-30. A listing is not an endorsement of every reply. Individual X posts were not opened one by one, so none are listed.

- [First MiniMax H3 scene on a 3090](https://www.reddit.com/r/comfyui/comments/1xf5r4l/my_first_scene_created_with_minimax_h3_in_comfyui/) - 2026-10-25. Open-weight video with sound, used as a whole scene.
- [1,750 videos of one character](https://www.reddit.com/r/comfyui/comments/1yvznil/i_spent_a_month_generating_1750_videos_of_the/) - 2026-12-28. One month on a 4080. The argument is consistency, not a single still.
- [H3 long video on 6 GB](https://www.reddit.com/r/comfyui/comments/1wo2dsg/comfyui_tutorial_minimax_h3_long_video_40_seconds/) - 2026-09-23. Whether a small card can run it. Trust this kind of test over a marketing resolution.
- [H3 character swap](https://www.reddit.com/r/comfyui/comments/1xbljy9/character_swap_minimax_h3_referencetovideo_lora/) - 2026-10-21. Reference video plus a LoRA.
- [MOSS-Image-SFT in four steps](https://www.reddit.com/r/comfyui/comments/1x8tsgo/the_greatest_model_ever_mossimagesft_at_4_steps/) - 2026-10-18. Distilled step counts became the default argument for image models.
- [Krea 2 identity-edit LoRA](https://www.reddit.com/r/comfyui/comments/1v7sdez/it_turns_out_that_krea_2_identity_edit_lora_can/) - 2026-07-27. Identity edit is not just a style LoRA.
- [LTX Director](https://www.reddit.com/r/comfyui/comments/1tczzpz/ltx_director_an_allinone_timeline_editor_i2v_t2v/) - 2026-05-14. LTX as a timeline, not one still glued to one clip.
- [LTX-2.3 Union Control LoRA on 8 GB](https://www.reddit.com/r/comfyui/comments/1tw6zsc/ltx23_union_control_lora_8gb_vram/) - 2026-06-03. Control and VRAM in the same thread.
- [Claude Code editing a ComfyUI graph](https://www.reddit.com/r/comfyui/comments/1r6cc8b/claude_code_can_now_see_and_edit_your_comfyui/) - 2026-02-16. An early high-scoring thread about agents inside the workflow.
- [FreeField: Higgsfield rebuilt on ComfyUI](https://www.reddit.com/r/comfyui/comments/1xh73t4/freefield_higgsfield_rebuilt_on_comfyui_117_apps/) - 2026-10-27. Open counterpart to a hosted studio. You still bring the weights.

## Related lists

- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - LTX-2 only. ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [Top 100 ComfyUI](https://github.com/liusida/top-100-comfyui) - Auto-updated star ranking of ComfyUI repos. It does not judge adult use. ![GitHub Repo stars](https://img.shields.io/github/stars/liusida/top-100-comfyui?style=social)
- [RTX 5090 24 GB measurements](https://github.com/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark) - Speed and model picks from one laptop. One machine, not a leaderboard. ![GitHub Repo stars](https://img.shields.io/github/stars/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark?style=social)
- [Uncensored image-gen wiki](https://github.com/cemini23/uncensored-image-gen-wiki) - Research notes on local image, video, voice, and training tools. ![GitHub Repo stars](https://img.shields.io/github/stars/cemini23/uncensored-image-gen-wiki?style=social)
- [ComfyUI local guide](https://github.com/JamesLam89/comfyui-local-guide) - One 8 GB laptop's model and LoRA inventory. Useful when you need to know which folder a file belongs in. ![GitHub Repo stars](https://img.shields.io/github/stars/JamesLam89/comfyui-local-guide?style=social)

## Do not start here

- [Automatic1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - Historically the largest SD WebUI. It now lags Forge, SD.Next, and ComfyUI. Open it for old tutorials. ![GitHub Repo stars](https://img.shields.io/github/stars/AUTOMATIC1111/stable-diffusion-webui?style=social)
- [Heretic](https://github.com/p-e-w/heretic) - Archived. New work is [Oathburn](https://github.com/Oathbreaker-AI/oathburn). ![GitHub Repo stars](https://img.shields.io/github/stars/p-e-w/heretic?style=social)
- [Awesome Stable Diffusion models (2022)](https://github.com/IntelligenXia/Awesome_stable_Diffusion_models) - An early NSFW link list. It does not describe current bases. ![GitHub Repo stars](https://img.shields.io/github/stars/IntelligenXia/Awesome_stable_Diffusion_models?style=social)

## Credits

- [Lilim Works（リリム・ワークス）](https://www.lilimworks.com/) - Collaborating studio. It carries Japanese adult games to players overseas: translation, publishing, and reviews.
- [ハニーティント](https://x.com/honeytint_art) - Maintains and writes this list. Former anime production, now making manga and personal games with AI and drawing. Their own work is marked 18+.
  - [X](https://x.com/honeytint_art)
  - [Threads](https://www.threads.com/@honeytint_art)
  - [Instagram](https://www.instagram.com/honeytint_art/)

## Contributing

Read [contributing.md](contributing.md). A new entry must be a link you just opened, and it must name the base-model family.

## Footnotes

- The three pictures were redrawn on 2026-12-31 as simple modern Japanese animation commercial banners: flat color, a large figure, an empty background. The reference image supplied the rendering only. The scenes are new, not the original character. The people are adults, and they are clothed.
- On 2026-12-30, `https://civitai.red/collections/14138303` returned HTTP 403, so it is not in the body.
- Reddit titles were taken from that day's r/comfyui top-of-year listing. Scores change, so they are not printed. X status URLs were not checked one by one, so none are included.
- `Comfy-Org/Wan_2.2_ComfyUI_Repackaged` redirects to `Comfy-Org/Wan-2.2`. The body uses the final URL.
- Some "awesome NSFW" repos in search indexes return GitHub 404. Those are left out.
