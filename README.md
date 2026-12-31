# Awesome NSFW AI

[繁體中文](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <img src="assets/mark.jpg" alt="AWESOME NSFW AI" width="280">
</p>

<p align="center">
  <img src="assets/hero.jpg" alt="同人誌封面的留白：一位成年角色靠在左側，右邊是標題的空位" width="880">
</p>

> 成人向（18+）圖像與影片生成的模型、ComfyUI / LoRA 工作流，以及能驅動它們的 AI Agent。
> 本清單不托管權重，只做策展。不收錄未成年人、非自願的真人，也不寫如何繞過商用 API 的過濾器。

連結在 2026-12-30 用 GitHub API 或 HTTP 狀態核對過。星數會變，所以不寫進條目。頁首三張圖是同一天用 Higgsfield CLI 的 Muse Image 2.0 生成的日本動漫畫面，不是範例成片。


## 怎麼選

| 層 | 做什麼 | 從這裡開始 |
| --- | --- | --- |
| **站點** | 找權重與工作流 | Civitai、Hugging Face、PixAI |
| **底模** | LoRA 必須對上的家族 | Anima、Illustrious、Wan、LTX |
| **LoRA** | 只能同家族；加速 LoRA 會改步數 | Ref Adapter、Lightning、DMD |
| **Agent** | 呼叫本機 ComfyUI，不是有過濾的工作室 | comfy-mcp、recipe kit |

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

成人向工作流先選「底模家族」，再選同家族的 LoRA。SDXL、Flux、Qwen-Image、Wan、LTX 的 LoRA 不能混插。

Wan 2.2 的 14B 圖生影片通常要 high-noise 與 low-noise 成對。加速 LoRA（Lightning、DMD）會改步數與 CFG，跟普通 30–50 步的設定分開用。

本機 ComfyUI 是這份清單的主路徑。瀏覽器站點適合翻作品與 LoRA；付費工作室適合運鏡參考，多數不是無審查引擎。

## Choose a pipeline

<p align="center">
  <img src="assets/pipeline.jpg" alt="單行本封面的氣氛：黃昏的天空佔了大部分，人物很小" width="880">
</p>

- 二次元遊戲靜幀：ComfyUI + Illustrious 或 NoobAI 家族的 checkpoint，提示詞用 booru 標籤。LoRA 必須標明同一個基底。
- 自然語言、寫實或要商用授權：先看 [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD)（Apache-2.0）。Qwen-Image 與 Z-Image 走另一套權重與 LoRA。
- 角色要動：先把靜幀做穩，再用 Wan 2.2 圖生影片。文字生影片比較難控臉與姿勢。
- 顯存約 8GB：官方文件寫 Wan 2.2 TI2V-5B 可搭配 ComfyUI offload。14B 再考慮 FP8、GGUF 或 Lightning。
- 要聲音的短片：看 LTX-2 / 2.3。它的 GitHub 程式庫是 Apache-2.0，權重頁另有使用條款，商用與成人內容以權重卡為準。
- 要 Agent 反覆出圖：本機 ComfyUI 加一個小工具面的 MCP。不要把去審查語言模型接到能讀 `.env` 與 SSH 金鑰的 coding agent。

## Model hubs

社群權重的主索引。同一頁裡常同時有可商用與禁止商用的檔案，下載前讀該版本的授權，不要看站點名稱。

- [Civitai](https://civitai.com/) - 最大的 checkpoint、LoRA、工作流與文章站。生成器有自己的內容規則，跟「把權重拉回本機」不是同一件事。
- [Civitai models](https://civitai.com/models) - 模型總表。用基底模型篩選，避免把 Illustrious LoRA 裝進 Flux。
- [Civitai articles](https://civitai.com/articles) - 社群教學。2026 年底仍在更新 MiniMax、MOSS、ComfyUI 在地安裝這類長文。
- [Civitai.red](https://civitai.red/) - 社群在用的 Civitai 替代入口。部分收藏連結會直接 403，首頁可用時再往下點。
- [PixAI](https://pixai.art/) - 瀏覽器裡的動漫生成器，主打自研 Tsubaki，並掛大量社群模型。
- [PixAI NSFW models](https://pixai.art/tags/nsfw/models) - 站內 NSFW 模型與 LoRA 標籤頁。適合翻風格，不代表你擁有那些權重的商用權。
- [Tensor.Art](https://tensor.art/) - 線上生成加模型托管，LoRA 覆蓋 Krea、Anima、Illustrious 等家族。
- [OpenArt](https://openart.ai/) - 可搜尋的 ComfyUI 工作流圖庫，用來改圖，不要整包當信任來源。
- [Fictional.ai](https://fictional.ai/) - Chroma 作者在模型卡上點名的托管試用。
- [Hugging Face：retrocool/nsfw-loras](https://huggingface.co/collections/retrocool/nsfw-loras) - 社群自建的 NSFW LoRA 合集，好壞與題材混在一起。本清單不逐條推薦裡面的權重。

## Local engines

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - 節點式擴散後端，這份清單的預設引擎。GPL-3.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI?style=social)
- [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager) - 安裝、停用、更新自訂節點。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI-Manager?style=social)
- [Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop) - 官方桌面殼。舊的 `Comfy-Org/desktop` 已封存。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/Comfy-Desktop?style=social)
- [Workflow templates](https://github.com/Comfy-Org/workflow_templates) - 官方模板，含 Wan 2.2 的文生、圖生、首尾幀。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/workflow_templates?style=social)
- [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) - 仍適合 SDXL 家族快速出圖的 WebUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/stable-diffusion-webui-forge?style=social)
- [SD.Next](https://github.com/vladmandic/sdnext) - 另一個涵蓋圖像與影片的一體 WebUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/vladmandic/sdnext?style=social)
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - 偏創作者工作區的本地生成介面。Apache-2.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/invoke-ai/InvokeAI?style=social)
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) - 純 C/C++ 推理，涵蓋 SD、Flux、Wan、Qwen-Image、Z-Image。適合低顯存與不想開整套 Python。 ![GitHub Repo stars](https://img.shields.io/github/stars/leejet/stable-diffusion.cpp?style=social)
- [FramePack](https://github.com/lllyasviel/FramePack) - 把長影片拆成可在消費級顯卡上跑的推理法。 ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/FramePack?style=social)
- [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) - 免 Docker 的本機工作室，把對話、圖像、影片與一個 coding agent 放在一起。用之前先分清哪個程序拿得到金鑰。 ![GitHub Repo stars](https://img.shields.io/github/stars/PurpleDoubleD/locally-uncensored?style=social)
- [NVAI-open](https://github.com/Mantux775/NVAI-open) - 本機圖像、有聲影片、聲音與 3D 的工作室，並給模型打上審查標籤。標籤是這個專案的判斷，仍要回權重卡。 ![GitHub Repo stars](https://img.shields.io/github/stars/Mantux775/NVAI-open?style=social)

## Image bases

先選家族，再收集該家族的 LoRA。下列是基底，不是某一支成人 LoRA 的排行。

- [Illustrious XL v0.1](https://huggingface.co/OnomaAIResearch/Illustrious-xl-early-release-v0) - 二次元 SDXL 基底的早期公開權重，Fair AI Public License，衍生模型要保持開放。現在社群實際在用的是 Civitai 上的後續微調，LoRA 仍要對準那個微調，而不是對準這顆 v0.1。
- [NoobAI-XL 1.1](https://huggingface.co/Laxhar/noobai-XL-1.1) - 二次元 SDXL 系權重，Hugging Face 標成 Not-For-All-Audiences。下載前讀模型卡，不要假設能商用。
- [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD) - 基於 FLUX.1-schnell 的 8.9B 文生圖基底，Apache-2.0，模型卡寫明沒有對齊安全過濾。附 ComfyUI 工作流。
- [Chroma1-Flash](https://huggingface.co/lodestones/Chroma1-Flash) - 同一系列的快速 CFG 版本。
- [Chroma 訓練程式](https://github.com/lodestone-rock/flow) - Chroma 作者的程式庫。 ![GitHub Repo stars](https://img.shields.io/github/stars/lodestone-rock/flow?style=social)
- [Qwen-Image](https://github.com/QwenLM/Qwen-Image) - 通義的圖像基底，強項是文字渲染與圖像編輯。成人向能力取決於你加的 LoRA 與具體權重版本，不是這個倉庫本身。 ![GitHub Repo stars](https://img.shields.io/github/stars/QwenLM/Qwen-Image?style=social)
- [Z-Image](https://github.com/Tongyi-MAI/Z-Image) - 通義的高效圖像模型。LoRA 與 Qwen-Image、SDXL 都不通用。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tongyi-MAI/Z-Image?style=social)
- [FLUX.1](https://github.com/black-forest-labs/flux) - Black Forest Labs 的官方推理庫。各變體授權不同，常見情況是 dev 非商用、schnell 為 Apache-2.0，以每個權重卡為準。 ![GitHub Repo stars](https://img.shields.io/github/stars/black-forest-labs/flux?style=social)
- [Pony、Illustrious、NoobAI 的社群微調](https://civitai.com/search/models?query=illustrious) - 二次元成人 LoRA 的實際生態在 Civitai，不在某個單一 GitHub 倉庫。搜尋後再看基底標籤。

## Video bases

- [Wan 2.2](https://github.com/Wan-Video/Wan2.2) - 目前最值得先學的開放影片家族。Comfy 官方教學寫明 Apache-2.0，可商用，並保留授權聲明。 ![GitHub Repo stars](https://img.shields.io/github/stars/Wan-Video/Wan2.2?style=social)
- [Wan 2.2 ComfyUI 教學](https://docs.comfy.org/tutorials/video/wan/wan2_2) - 文生影片、圖生影片、首尾幀，以及 5B 與 14B 要放哪個資料夾。
- [Comfy-Org/Wan-2.2](https://huggingface.co/Comfy-Org/Wan-2.2) - 官方重新打包、直接放進 ComfyUI 的權重。
- [Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) - 文生與圖生共用的 5B。官方教學寫 8GB 顯存可搭配 offload。
- [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) - 14B 圖生影片，高噪與低噪兩個專家。
- [Wan2.2-T2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) - 14B 文生影片。
- [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) - 社群最常用的 Wan 節點，LoRA 與取樣選項比原生節點多。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-WanVideoWrapper?style=social)
- [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy) - 搭配上面節點的 Comfy 格式權重與 LoRA。
- [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) - 4 步加速 LoRA。使用時要改步數，不能沿用慢速工作流。
- [Wan2.2 I2V General NSFW LoRA](https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA) - 下載量很高的通用成人圖生影片 LoRA，頁面標成 Not-For-All-Audiences。它是動作適配，不是新的底模。
- [LTX-2](https://github.com/Lightricks/LTX-2) - 單模型同時出畫面與聲音的官方推理與 LoRA 訓練庫。 ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/LTX-2?style=social)
- [LTX-2 權重](https://huggingface.co/Lightricks/LTX-2) - 全模型、蒸餾版與空間／時間放大器。程式庫 LICENSE 是 Apache-2.0，權重另有直接使用條款。
- [LTX-2.3 權重](https://huggingface.co/Lightricks/LTX-2.3) - 新一代權重。模型卡寫明有更新版本時，以這頁而不是舊教學為準。
- [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) - LTX 的 ComfyUI 支援。 ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/ComfyUI-LTXVideo?style=social)
- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - LTX-2 模型、編碼器、工作流與 LoRA 的專題清單。 ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [LTX2.3 DMD LoRA](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora) - 蒸餾用的加速 LoRA，讓 LTX 2.3 少步取樣。它不是成人內容模型。
- [10S Comfy nodes](https://github.com/TenStrip/10S-Comfy-nodes) - 上面這顆 LoRA 作者附的 Comfy 節點。 ![GitHub Repo stars](https://img.shields.io/github/stars/TenStrip/10S-Comfy-nodes?style=social)
- [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) - 騰訊的開放影片框架。授權不是單純的 Apache，讀倉庫。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo?style=social)
- [HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) - 較輕的後續版本。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo-1.5?style=social)
- [ComfyUI-HunyuanVideoWrapper](https://github.com/kijai/ComfyUI-HunyuanVideoWrapper) - Hunyuan 的 Comfy 節點。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-HunyuanVideoWrapper?style=social)
- [CogVideo](https://github.com/zai-org/CogVideo) - 智譜的文生／圖生影片模型。Apache-2.0 的是這個程式庫，具體檢查點再看權重卡。 ![GitHub Repo stars](https://img.shields.io/github/stars/zai-org/CogVideo?style=social)
- [ComfyUI-FramePackWrapper](https://github.com/kijai/ComfyUI-FramePackWrapper) - 在 ComfyUI 裡用 FramePack。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-FramePackWrapper?style=social)

## LoRA practice

- 一個 LoRA 只服務它訓練時的底模與版本。檔名沒寫基底就不要裝。
- 加速 LoRA、風格 LoRA、角色 LoRA 分開疊。一次只加一個加速 LoRA，並採用該卡寫的步數與 CFG。
- 二次元角色卡很多是受保護角色。能下載不代表能拿去賣遊戲或印商品。
- [ComfyUI Lora Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) - 在 ComfyUI 裡瀏覽、分類、下載 LoRA，並把配方寫回工作流。 ![GitHub Repo stars](https://img.shields.io/github/stars/willmiao/ComfyUI-Lora-Manager?style=social)
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) - Power Lora Loader 這類堆疊節點的事實標準。 ![GitHub Repo stars](https://img.shields.io/github/stars/rgthree/rgthree-comfy?style=social)
- [Realtime LoRA](https://github.com/shootthesound/comfyUI-Realtime-Lora) - 在 ComfyUI 裡直接訓練與存檔，支援的家族含 Z-Image、Flux、SDXL、Wan 2.2。 ![GitHub Repo stars](https://img.shields.io/github/stars/shootthesound/comfyUI-Realtime-Lora?style=social)
- [Seventh Moon LoRA Studio](https://github.com/marcmalade/SeventhMoon-LoRA-Studio) - 一個節點管整個 LoRA 堆疊，可看 Civitai 範例提示詞，並把 NSFW 顯示分開鎖。 ![GitHub Repo stars](https://img.shields.io/github/stars/marcmalade/SeventhMoon-LoRA-Studio?style=social)
- [WD14 Tagger](https://github.com/pythongosssss/ComfyUI-WD14-Tagger) - 從圖抽出 booru 標籤，給二次元 LoRA 資料集用。 ![GitHub Repo stars](https://img.shields.io/github/stars/pythongosssss/ComfyUI-WD14-Tagger?style=social)
- [JoyCaption](https://github.com/fpgaminer/joycaption) - 為擴散模型訓練做的圖像描述模型，作者定位是開放且不審查。 ![GitHub Repo stars](https://img.shields.io/github/stars/fpgaminer/joycaption?style=social)
- [Dataset Workstation](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) - 角色 LoRA 的姿勢矩陣、篩圖與策展臺。公開倉庫預設是一般內容。 ![GitHub Repo stars](https://img.shields.io/github/stars/Pipe5linger/ComfyUI-Dataset-Workstation?style=social)
- [Dataset Workstation 成人包](https://civitai.red/models/3075130) - 同一專案的 18+ 資料包，作者故意不放在 GitHub。解壓後要設 `ZIT_ENABLE_ADULT_PACK=1`。

## Production stacks

2026 年 12 月社群實際在跑的成人向漫畫與短片，不是把 Civitai 熱門角色卡再列一遍。角色 LoRA 多半綁著受保護角色，這份不收。情境 LoRA 必須跟下面的底模同一家族，Illustrious 的不能插進 Anima。

Lilim Works 在 2026-12-20 的量產決定是：顯性格走 Hoseki Anima、慢但穩；過場格走 8 步的 Anima NSFW checkpoint；角色一致用 Anima Ref Adapter，不要用舊的 IPAdapter。對照組才是 WAI Illustrious。動態預告才接到 Wan 2.2。

- [Hoseki LustrousMix Anima v1.0](https://civitai.com/models/941345) - 二次元成人漫畫目前 Lilim 量產在用的 Anima checkpoint。下載前對版本與雜湊。
- [Hoseki 的 Hugging Face 鏡像](https://huggingface.co/LyliaEngine/hosekiLustrousmixAnima_animaV10) - 社群轉存，不是作者本頁。下載後對 SHA-256，不要只看檔名。
- [Anima 底模](https://civitai.com/models/2458426) - 家族的起點。後續微調與 Ref Adapter 都要寫自己是對準哪一版。
- [Anima Ref Adapter Fast](https://civitai.com/models/3067683) - 用參考圖守臉。它吃 Anima，不吃 Illustrious。
- [Anima 1.0 工作流](https://civitai.com/models/2658741) - 含 SFW／NSFW、圖生提示詞、turbo 與放大的 Comfy 工作流。
- [Anima Ultimate 工作流](https://civitai.com/models/2366583) - 另一套角色與風格工作流，SFW 與 NSFW 分開。
- [WAI Illustrious SDXL](https://civitai.com/models/827184) - Illustrious 家族現在的社群預設 checkpoint。2026-12-30 這頁最新版是 v17。Lilim 12 月的對照用的是 v14，不要假設檔名還一樣。
- [WAI Illustrious 8 步工作流](https://civitai.com/models/1875254) - 把 WAI 收成少步流程。步數改了，CFG 也要跟作者卡走。
- [Wan 2.2 Remix 圖生影片工作流](https://civitai.com/models/2519990) - 社群把 Remix、SVI 與自動提示詞包成的工作流。這是流程檔，不是官方 Wan 權重。

## Training

- [AI Toolkit](https://github.com/ostris/ai-toolkit) - 擴散模型微調工具，新底模通常最先出現在這裡。 ![GitHub Repo stars](https://img.shields.io/github/stars/ostris/ai-toolkit?style=social)
- [OneTrainer](https://github.com/Nerogar/OneTrainer) - 另一套完整訓練介面，適合要看驗證損失、避免練過擬合的人。 ![GitHub Repo stars](https://img.shields.io/github/stars/Nerogar/OneTrainer?style=social)
- [kohya_ss GUI](https://github.com/bmaltais/kohya_ss) - SDXL 世代最熟的圖形訓練器。 ![GitHub Repo stars](https://img.shields.io/github/stars/bmaltais/kohya_ss?style=social)
- [sd-scripts](https://github.com/kohya-ss/sd-scripts) - 上面那個 GUI 底下的訓練腳本。 ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/sd-scripts?style=social)
- [musubi-tuner](https://github.com/kohya-ss/musubi-tuner) - 影片 LoRA，實務上用來練 Wan，也涵蓋較新的圖像家族。 ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/musubi-tuner?style=social)
- [diffusion-pipe](https://github.com/tdrussell/diffusion-pipe) - 用 pipeline parallel 練擴散模型，多卡時才有明顯意義。 ![GitHub Repo stars](https://img.shields.io/github/stars/tdrussell/diffusion-pipe?style=social)
- [SimpleTuner](https://github.com/bghira/SimpleTuner) - 圖像、影片、音訊擴散模型的通用微調套件。 ![GitHub Repo stars](https://img.shields.io/github/stars/bghira/SimpleTuner?style=social)
- [kohya-trainer](https://github.com/Linaqruf/kohya-trainer) - Colab 一鍵練 LoRA，作者目前寫明對準 Illustrious、NoobAI、Anima、MOSS-Image。 ![GitHub Repo stars](https://img.shields.io/github/stars/Linaqruf/kohya-trainer?style=social)

## ComfyUI nodes

這些不是成人模型，但沒有它們，上面的工作流跑不起來。

- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) - 用 GGUF 量化權重，14B 影片模型靠它才進得了較小的顯卡。 ![GitHub Repo stars](https://img.shields.io/github/stars/city96/ComfyUI-GGUF?style=social)
- [Nunchaku](https://github.com/nunchux-ai/nunchaku) - 4-bit 擴散推理。ICLR 2025 spotlight。 ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/nunchaku?style=social)
- [ComfyUI-nunchaku](https://github.com/nunchux-ai/ComfyUI-nunchaku) - Nunchaku 的 ComfyUI 外掛。 ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/ComfyUI-nunchaku?style=social)
- [Video Helper Suite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) - 載入、合併、輸出影片。 ![GitHub Repo stars](https://img.shields.io/github/stars/Kosinkadink/ComfyUI-VideoHelperSuite?style=social)
- [Frame Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) - 補幀。生成長度不夠時用，不要拿它假裝模型本身的動態。 ![GitHub Repo stars](https://img.shields.io/github/stars/Fannovel16/ComfyUI-Frame-Interpolation?style=social)
- [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) - 偵測、局部重繪、放大。修臉與修手靠這類細節器，而不是把整張圖重抽。 ![GitHub Repo stars](https://img.shields.io/github/stars/ltdrdata/ComfyUI-Impact-Pack?style=social)
- [IPAdapter Plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus) - 用參考圖守角色。它管的是舊一代 SDXL／SD1.5 路線，換到 Qwen 或 Wan 要改用該家族的參考方法。 ![GitHub Repo stars](https://img.shields.io/github/stars/cubiq/ComfyUI_IPAdapter_plus?style=social)
- [LayerDiffuse](https://github.com/huchenlei/ComfyUI-layerdiffuse) - 透明圖層，做遊戲素材與立繪時用。 ![GitHub Repo stars](https://img.shields.io/github/stars/huchenlei/ComfyUI-layerdiffuse?style=social)
- [ComfyUI-Qlip](https://github.com/TheStageAI/ComfyUI-Qlip) - 量化與推理加速節點。 ![GitHub Repo stars](https://img.shields.io/github/stars/TheStageAI/ComfyUI-Qlip?style=social)

## Agents

目標是讓 Agent 呼叫你自己的 ComfyUI，而不是把整個節點清單塞進上下文。

- [comfy-mcp](https://github.com/Comfy-Org/comfy-mcp) - Comfy 官方的本機 MCP，讓 Agent 跑你這臺機器上的 ComfyUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/comfy-mcp?style=social)
- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) - 社群的本機控制面，含側邊欄 Agent，能出圖、出影片、改當前圖。 ![GitHub Repo stars](https://img.shields.io/github/stars/artokun/comfyui-mcp?style=social)
- [comfy-recipe-kit](https://github.com/ausboss/comfy-recipe-kit) - 把 ComfyUI 收成很小的工具面，用自然語言出圖與出片。工具越少，Agent 越不容易在節點目錄裡迷路。 ![GitHub Repo stars](https://img.shields.io/github/stars/ausboss/comfy-recipe-kit?style=social)
- [ComfyUI Copilot](https://github.com/ATH-MaaS/ComfyUI-Copilot) - 圖內的輔助節點，幫你改工作流。 ![GitHub Repo stars](https://img.shields.io/github/stars/ATH-MaaS/ComfyUI-Copilot?style=social)
- [comfyui_LLM_party](https://github.com/heshengtao/comfyui_LLM_party) - 把 LLM、MCP 與若干多模態節點放進 ComfyUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/heshengtao/comfyui_LLM_party?style=social)
- [ComfyUI Skills](https://github.com/HuangYuChuh/ComfyUI_Skills_OpenClaw) - 給 OpenClaw、Hermes、Codex、Claude Code 用的工作流 skill，定位是官方 MCP 的補充。 ![GitHub Repo stars](https://img.shields.io/github/stars/HuangYuChuh/ComfyUI_Skills_OpenClaw?style=social)
- [konte](https://github.com/shiwano/konte) - 讓 coding agent 跑影片製作流程。 ![GitHub Repo stars](https://img.shields.io/github/stars/shiwano/konte?style=social)
- [qwen21-nsfw-pose-skill](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) - Qwen-Image 2.1 的成人向姿勢出圖 skill，含姿勢參考，權重另下。 ![GitHub Repo stars](https://img.shields.io/github/stars/Arekejoker/qwen21-nsfw-pose-skill?style=social)
- [Google Colab CLI](https://github.com/googlecolab/google-colab-cli) - 官方 CLI，用來操作 Colab runtime。適合把重的出圖丟到雲端 GPU，再把檔案拉回本機。 ![GitHub Repo stars](https://img.shields.io/github/stars/googlecolab/google-colab-cli?style=social)
- [Hugging Face Hub CLI](https://github.com/huggingface/huggingface_hub) - 下載、上傳與管理權重的官方客戶端。 ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social)
- [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) - 任何 LLM 控制 Blender。遊戲資產要進 3D 時用，跟擴散模型無關。 ![GitHub Repo stars](https://img.shields.io/github/stars/ahujasid/mcp-for-blender?style=social)
- [LTX Director](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) - ComfyUI 裡的 LTX 時間軸編輯器，涵蓋圖生影片、文生影片、首尾幀與聲音。2026 年 r/comfyui 的高分討論指向這支開放剪輯工具。 ![GitHub Repo stars](https://img.shields.io/github/stars/WhatDreamsCost/WhatDreamsCost-ComfyUI?style=social)
- [FreeField](https://github.com/neuregex/freefield) - 用開放權重在 ComfyUI 上重做一層 Higgsfield 式的圖像、影片與聲音應用。MIT。它換的是介面，不是審查政策；成片仍看你載入的權重。 ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/freefield?style=social)
- [ComfyUI-freefield](https://github.com/neuregex/ComfyUI-freefield) - 同一作者的 ComfyUI 節點。倉庫沒有自述，當 FreeField 的配套，不要單獨當成教學。 ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/ComfyUI-freefield?style=social)
- [Open Higgsfield skills](https://github.com/mojomast/open-higgsfield-skills) - 給 Agent 的開放權重影片技能，涵蓋 LTX、Flux Klein、Qwen、Wan。 ![GitHub Repo stars](https://img.shields.io/github/stars/mojomast/open-higgsfield-skills?style=social)
- [RS MultiCharacter Sampler](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler) - 讓多個角色 LoRA 在同一張圖裡分開取樣，減少互相染色。Civitai 上 2026-12-19 的實測文是搭配閱讀。 ![GitHub Repo stars](https://img.shields.io/github/stars/raspie10032/ComfyUI_RS_MultiCharacter_Sampler?style=social)

## Hosted studios

這些服務拿來做出鏡、運鏡與付費 API。它們不是這份清單裡的無審查路徑。

- [Higgsfield](https://higgsfield.ai/) - 托管的影片與圖像工作室，模型含 Kling、Seedance、Genjutsu 運鏡。內容會經過平台與模型雙方的過濾，沒有一個「付費就關閉審查」的開關可當前提。
- [Higgsfield API](https://docs.higgsfield.ai/) - 同一套非同步 API。金鑰是 `HF_API_KEY_ID` 加 `HF_API_KEY_SECRET`，不要寫進工作流檔。
- [ComfyUI-Higgsfield](https://github.com/jutsuhq/ComfyUI-Higgsfield) - 用你自己的 Higgsfield 金鑰在 ComfyUI 裡呼叫 Seedance、Kling 與 Genjutsu，執行前顯示價格。節點很小，當接線參考，不要把它理解成無審查 Wan。 ![GitHub Repo stars](https://img.shields.io/github/stars/jutsuhq/ComfyUI-Higgsfield?style=social)

本機要成人影片時，回到 [Video bases](#video-bases) 的 Wan 2.2。Higgsfield 留著做一般運鏡與需要托管模型的鏡頭。

## Story agents

角色對話與出圖是兩條管線。文字模型的「去審查」不自動帶來更好的圖，也常常伴隨行為偏差。

- [SillyTavern](https://github.com/SillyTavern/SillyTavern) - 本機角色卡與對話前端。AGPL-3.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=social)
- [koboldcpp](https://github.com/LostRuins/koboldcpp) - 單檔跑 GGUF，給 SillyTavern 當後端。 ![GitHub Repo stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social)
- [Oathburn](https://github.com/Oathbreaker-AI/oathburn) - Heretic 的維護分叉，用來做消審查權重。Heretic 原倉庫已於 2026-11-28 封存。 ![GitHub Repo stars](https://img.shields.io/github/stars/Oathbreaker-AI/oathburn?style=social)
- [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) - 另一套消審查／abliteration 工具。 ![GitHub Repo stars](https://img.shields.io/github/stars/elder-plinius/OBLITERATUS?style=social)
- [Uncensored AI Atlas](https://github.com/codejunkie99/uncensored-ai-atlas) - 依家族整理的消審查語言模型目錄，附工具與論文索引。用目錄找名字，再自己核對每個權重。 ![GitHub Repo stars](https://img.shields.io/github/stars/codejunkie99/uncensored-ai-atlas?style=social)
- [Awesome Uncensored AI Models](https://github.com/Anil-matcha/awesome-uncensored-ai-models) - 語言、圖像、影片的低過濾模型索引，每個家族都標了「還要再驗證」。 ![GitHub Repo stars](https://img.shields.io/github/stars/Anil-matcha/awesome-uncensored-ai-models?style=social)

不要把來路不明的消審查權重裝進能執行工具、能讀密鑰的 Agent。文字去審查與「這個程式會不會外洩 `.env`」是兩件事。

## License and limits

- 只生成明確是成年人的虛構角色。未成年人相關的模型、標籤與提示詞不在本清單的範圍，也不要為了「風格」去擦邊。
- 真人必須是你有權使用的本人或已獲授權的素材。各地對深度偽造的規定不同。
- 能在 Civitai 或 Hugging Face 下載，只代表那個檔案的授權，不代表角色著作權、商標或鄰近的 LoRA 也能商用。
- Wan 2.2 的開放權重，依 Comfy 官方教學，是 Apache-2.0。Chroma1-HD 的模型卡寫 Apache-2.0。FLUX、LTX、Hunyuan、NoobAI、Illustrious 都要逐個權重卡看，不要用家族名稱推測。
- Illustrious XL v0.1 要求衍生模型保持開放，並限制把衍生模型做成別人拿不到權重的閉源商品。
- 遊戲上架平台通常另有「遊戲內即時生成成人內容」的規則。那是平台合約，不是模型授權，上架前讀當前版本。
- 本清單不提供繞過 Higgsfield、Civitai 生成器或其他托管服務過濾器的步驟。要無審查成片，用你自己機器上的開放權重。

## Communities

- [r/comfyui](https://www.reddit.com/r/comfyui/) - 工作流與節點。
- [r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/) - 底模、LoRA 與訓練方法的長討論。
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - 本機語言模型，含消審查工具的實測與翻車。
- [r/SillyTavernAI](https://www.reddit.com/r/SillyTavernAI/) - 角色卡、後端與取樣參數。
- [Civitai articles](https://civitai.com/articles) - 中長篇教學比 Reddit 串更適合當操作起點。

## Reading

經典論文與 2026 年仍值得整篇讀的教學。操作細節以文章當時的模型卡為準，權重檔名一季就會換。

- [Illustrious 論文](https://arxiv.org/abs/2409.19946) - Onoma AI 對這顆二次元基底怎麼訓練的說明。2024 年發表，仍是這個家族的源頭文件，不是現在 Civitai 上那顆微調的說明書。
- [ComfyUI 第一張圖](https://docs.comfy.org/get_started/first_generation) - 官方從空白畫布接出文生圖。先做一次，再打開別人的巨型工作流。
- [ComfyUI 基礎課（2026）](https://comfy.org/learning/basics/) - 官方的節點、LoRA、ControlNet、重繪與圖生影片短課。
- [Wan 2.2 ComfyUI 教學](https://docs.comfy.org/tutorials/video/wan/wan2_2) - 開放影片家族的官方起點。Apache-2.0 的說法寫在這頁。
- [本機 ComfyUI，2026-12 現況](https://civitai.com/articles/42308) - JustPassingThrough，2026-12-25。用顯存而非型號年份決定你該跑哪一類模型。
- [MiniMax H3 用法](https://civitai.com/articles/40487) - Darksidewalker，2026-12-03。開放權重、原生聲音、該下哪個剪枝檔、以及不要用 GGUF 的理由。
- [MOSS-Image 提示詞](https://civitai.com/articles/41650) - Digital Pastel，2026-12-18。把畫面拆成 summary 與 items，避免多個角色互相染色。
- [一張圖裡的多個角色 LoRA](https://civitai.com/articles/41312) - tosermepls，2026-12-19。搭配 RS MultiCharacter Sampler，作者實測的是 Anima。
- [Blockshot 0.7.0](https://civitai.com/articles/40496) - Stable_Yogi，2026-12-04。從劇本切成短劇鏡頭的桌面工具。這是產品文，不是開放權重說明。

## Discussions

2026-12-30 從 r/comfyui 的年度高分列表讀到的討論，不是全文背書。X 的單則貼文這次沒有逐條打開，所以不收狀態連結。

- [MiniMax H3 在 3090 上的第一個鏡頭](https://www.reddit.com/r/comfyui/comments/1xf5r4l/my_first_scene_created_with_minimax_h3_in_comfyui/) - 2026-10-25。開放權重有聲影片開始被拿來做完整場景。
- [同一角色的 1,750 支影片](https://www.reddit.com/r/comfyui/comments/1yvznil/i_spent_a_month_generating_1750_videos_of_the/) - 2026-12-28。一個月、一張 4080，討論的是角色一致性而不是單張圖。
- [6GB 顯存的 H3 長片教學](https://www.reddit.com/r/comfyui/comments/1wo2dsg/comfyui_tutorial_minimax_h3_long_video_40_seconds/) - 2026-09-23。低顯存能不能跑，看這類實測，不要看模型卡上的行銷解析度。
- [H3 角色替換](https://www.reddit.com/r/comfyui/comments/1xbljy9/character_swap_minimax_h3_referencetovideo_lora/) - 2026-10-21。參考影片加 LoRA 的換角路線。
- [MOSS-Image-SFT 四步](https://www.reddit.com/r/comfyui/comments/1x8tsgo/the_greatest_model_ever_mossimagesft_at_4_steps/) - 2026-10-18。蒸餾步數成為圖像模型的預設爭論。
- [Krea 2 身份編輯 LoRA](https://www.reddit.com/r/comfyui/comments/1v7sdez/it_turns_out_that_krea_2_identity_edit_lora_can/) - 2026-07-27。身份編輯不只是風格 LoRA。
- [LTX Director](https://www.reddit.com/r/comfyui/comments/1tczzpz/ltx_director_an_allinone_timeline_editor_i2v_t2v/) - 2026-05-14。把 LTX 收成時間軸，而不是一張靜幀接一支影片。
- [8GB 的 LTX-2.3 Union Control LoRA](https://www.reddit.com/r/comfyui/comments/1tw6zsc/ltx23_union_control_lora_8gb_vram/) - 2026-06-03。控制與顯存同時被拿出來討論。
- [Claude Code 直接改 ComfyUI 圖](https://www.reddit.com/r/comfyui/comments/1r6cc8b/claude_code_can_now_see_and_edit_your_comfyui/) - 2026-02-16。Agent 進工作流的早期高分串。
- [FreeField：用 ComfyUI 重做 Higgsfield](https://www.reddit.com/r/comfyui/comments/1xh73t4/freefield_higgsfield_rebuilt_on_comfyui_117_apps/) - 2026-10-27。托管工作室的開源對照，權重仍須自備。

## Related lists

- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - 只收 LTX-2。 ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [Top 100 ComfyUI](https://github.com/liusida/top-100-comfyui) - 依星數自動更新的 ComfyUI 倉庫榜，不含成人向判斷。 ![GitHub Repo stars](https://img.shields.io/github/stars/liusida/top-100-comfyui?style=social)
- [RTX 5090 24GB 實測](https://github.com/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark) - 一台筆電的速度與模型選擇紀錄，是單一硬體的數據，不是排行榜。 ![GitHub Repo stars](https://img.shields.io/github/stars/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark?style=social)
- [Uncensored image-gen wiki](https://github.com/cemini23/uncensored-image-gen-wiki) - 本地生成媒體的研究筆記，涵蓋圖像、影片、聲音與訓練工具。 ![GitHub Repo stars](https://img.shields.io/github/stars/cemini23/uncensored-image-gen-wiki?style=social)
- [ComfyUI local guide](https://github.com/JamesLam89/comfyui-local-guide) - 一台 8GB 筆電上的模型與 LoRA 盤點，適合對照「這個檔到底放哪個資料夾」。 ![GitHub Repo stars](https://img.shields.io/github/stars/JamesLam89/comfyui-local-guide?style=social)

## Do not start here

- [Automatic1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - 歷史上最大的 SD WebUI，維護速度已經落後 Forge、SD.Next 與 ComfyUI。查舊教學才需要。 ![GitHub Repo stars](https://img.shields.io/github/stars/AUTOMATIC1111/stable-diffusion-webui?style=social)
- [Heretic](https://github.com/p-e-w/heretic) - 已封存。新的工作改看 [Oathburn](https://github.com/Oathbreaker-AI/oathburn)。 ![GitHub Repo stars](https://img.shields.io/github/stars/p-e-w/heretic?style=social)
- [Awesome Stable Diffusion models（2022）](https://github.com/IntelligenXia/Awesome_stable_Diffusion_models) - 早期 NSFW 連結清單，不能代表現在的底模。 ![GitHub Repo stars](https://img.shields.io/github/stars/IntelligenXia/Awesome_stable_Diffusion_models?style=social)

## Credits

- [Lilim Works（リリム・ワークス）](https://www.lilimworks.com/) - 這個清單的協力公司。做的是把日本成人向遊戲交給海外玩家：翻譯、發行與選評。
- [ハニーティント](https://x.com/honeytint_art) - 清單的維護與寫作。原動畫製作現場，現在以 AI 與手繪做漫畫和個人遊戲。本人標明作品含成人向，未滿 18 歲不要看。
  - [X](https://x.com/honeytint_art)
  - [Threads](https://www.threads.com/@honeytint_art)
  - [Instagram](https://www.instagram.com/honeytint_art/)

## Contributing

讀 [contributing.md](contributing.md)。新條目要是你打得開的連結，並說明它屬於哪個底模家族。

## Footnotes

- 頁首的 `assets/mark.jpg`、`assets/hero.jpg`、`assets/pipeline.jpg` 在 2026-12-31 依 X 上同人誌表紙的構圖重畫：人物偏一邊，留一塊標題空位。不是內文的圖解。畫面是成年角色，沒有裸露。
- 2026-12-30 檢查時，`https://civitai.red/collections/14138303` 回 HTTP 403，因此沒有放進正文。
- Reddit 條目的標題取自當天的 r/comfyui 年度高分列表。單則貼文的分數會變，所以不寫點數。X 的狀態連結沒有逐條核對，因此不收。
- `Comfy-Org/Wan_2.2_ComfyUI_Repackaged` 會轉到 `Comfy-Org/Wan-2.2`，正文用轉址後的連結。
- 搜尋引擎索引裡有些「awesome NSFW」倉庫實際回 GitHub 404。本清單不收錄打不開的條目。
