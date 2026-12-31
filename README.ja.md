# Awesome NSFW AI

[繁體中文](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <img src="assets/mark.jpg" alt="AWESOME NSFW AI" width="280">
</p>

<p align="center">
  <img src="assets/hero.jpg" alt="マゼンタとチャコールのバー。角のある成人のバーテンダーが左、右はタイトル余白" width="880">
</p>

> 成人向け（18+）の画像・動画モデル、ComfyUI / LoRA のワークフロー、そしてそれを動かす AI Agent。
> 重みは置かない。未成年、同意のない実在人物、ホスティングサービスのフィルタを回避する手順は収録しない。

リンクは 2026-12-30 に GitHub API または HTTP ステータスで確認した。星数はすぐ古くなるので書いていない。冒頭の3枚は同日、Higgsfield CLI の Muse Image 2.0 で作った日本のアニメ絵で、作例ではない。


## 選び方

| 層 | 役割 | 入口 |
| --- | --- | --- |
| **拠点** | 重みとワークフローを探す | Civitai、Hugging Face、PixAI |
| **底** | LoRA が合わなければならない系統 | Anima、Illustrious、Wan、LTX |
| **LoRA** | 同じ系統だけ。加速 LoRA はステップが変わる | Ref Adapter、Lightning、DMD |
| **Agent** | ローカルの ComfyUI を呼ぶ | comfy-mcp、recipe kit |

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

先に底モデルの系統を決め、その系統の LoRA だけを足す。SDXL、Flux、Qwen-Image、Wan、LTX の LoRA は混ぜない。

Wan 2.2 の 14B 画像から動画は、通常 high-noise と low-noise を対で使う。加速 LoRA（Lightning、DMD）はステップ数と CFG が変わる。30–50 ステップの設定を流用しない。

このリストの本線は手元の ComfyUI。ブラウザのサイトは作品と LoRA を眺める場所。有料スタジオはカメラワーク向けで、多くは無審査のエンジンではない。

## Choose a pipeline

<p align="center">
  <img src="assets/pipeline.jpg" alt="客席から。手前にピンクのショット、向かいに同じバーテンダー" width="880">
</p>

- 二次元ゲームの静止画: ComfyUI に Illustrious か NoobAI 系の checkpoint。プロンプトは booru タグ。LoRA はその同じ底を名指ししていること。
- 自然言語、写実、商用ライセンス: まず [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD)（Apache-2.0）。Qwen-Image と Z-Image は別の重みと LoRA。
- キャラを動かす: 静止画を固めてから Wan 2.2 の画像から動画。テキストから動画は顔とポーズが崩れやすい。
- VRAM がおよそ 8GB: 公式文書は Wan 2.2 TI2V-5B を ComfyUI の offload と組み合わせられると書く。14B は FP8、GGUF、Lightning を検討する。
- 音声つき短編: LTX-2 / 2.3。GitHub のコードは Apache-2.0。重みページには別の利用条件がある。商用と成人向けは重みカードを読む。
- Agent に繰り返し描かせる: 手元の ComfyUI に小さい MCP を足す。`.env` や SSH 鍵を読める coding agent に、拒否を外した言語モデルを繋がない。

## Model hubs

コミュニティ重みの索引。同じページに商用可と商用不可が並ぶ。サイト名ではなく、その版のライセンスを読む。

- [Civitai](https://civitai.com/) - checkpoint、LoRA、ワークフロー、記事の最大のサイト。サイト内ジェネレータの規則と、重みを手元に落とすことは別。
- [Civitai models](https://civitai.com/models) - モデル一覧。底モデルで絞り、Illustrious の LoRA を Flux に入れない。
- [Civitai articles](https://civitai.com/articles) - コミュニティの解説。2026 年末も MiniMax、MOSS、ローカル ComfyUI の長文が更新されている。
- [Civitai.red](https://civitai.red/) - コミュニティが使う Civitai の別入口。コレクション URL が 403 になることがある。トップが開いてから辿る。
- [PixAI](https://pixai.art/) - ブラウザのアニメ生成。自社の Tsubaki と、大量のコミュニティモデル。
- [PixAI NSFW models](https://pixai.art/tags/nsfw/models) - サイト内の NSFW モデルと LoRA。見た目を探す場所であり、商用権を渡す場所ではない。
- [Tensor.Art](https://tensor.art/) - オンライン生成とモデル配布。LoRA は Krea、Anima、Illustrious などをカバーする。
- [OpenArt](https://openart.ai/) - 検索できる ComfyUI ワークフロー集。グラフを直すために使い、信頼の境界にはしない。
- [Fictional.ai](https://fictional.ai/) - Chroma のモデルカードが名指しするホスト試用。
- [Hugging Face: retrocool/nsfw-loras](https://huggingface.co/collections/retrocool/nsfw-loras) - コミュニティの NSFW LoRA 集。質も題材も混在する。中身を一件ずつ推薦はしない。

## Local engines

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - ノード式の拡散バックエンド。このリストの既定エンジン。GPL-3.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI?style=social)
- [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager) - カスタムノードの導入、無効化、更新。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI-Manager?style=social)
- [Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop) - 公式デスクトップ。古い `Comfy-Org/desktop` はアーカイブ済み。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/Comfy-Desktop?style=social)
- [Workflow templates](https://github.com/Comfy-Org/workflow_templates) - 公式テンプレート。Wan 2.2 のテキスト、画像、最初と最後のフレームを含む。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/workflow_templates?style=social)
- [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) - SDXL 系を素早く出す WebUI として今も使える。 ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/stable-diffusion-webui-forge?style=social)
- [SD.Next](https://github.com/vladmandic/sdnext) - 画像と動画をまとめた別の WebUI。 ![GitHub Repo stars](https://img.shields.io/github/stars/vladmandic/sdnext?style=social)
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - 制作者向けのローカル作業場。Apache-2.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/invoke-ai/InvokeAI?style=social)
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) - 純粋な C/C++ 推論。SD、Flux、Wan、Qwen-Image、Z-Image。低 VRAM や、Python 一式を避けたいとき。 ![GitHub Repo stars](https://img.shields.io/github/stars/leejet/stable-diffusion.cpp?style=social)
- [FramePack](https://github.com/lllyasviel/FramePack) - 長い動画を分割し、一般向け GPU で回す方法。 ![GitHub Repo stars](https://img.shields.io/github/stars/lllyasviel/FramePack?style=social)
- [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) - Docker なしのローカル工作室。会話、画像、動画、coding agent が同居する。どのプロセスが鍵を読めるか先に分ける。 ![GitHub Repo stars](https://img.shields.io/github/stars/PurpleDoubleD/locally-uncensored?style=social)
- [NVAI-open](https://github.com/Mantux775/NVAI-open) - 画像、音声つき動画、声、3D のローカル工作室。審査ラベルはプロジェクト側の判断。重みカードは別に読む。 ![GitHub Repo stars](https://img.shields.io/github/stars/Mantux775/NVAI-open?style=social)

## Image bases

系統を決めてから、その系統の LoRA を集める。下は底であり、成人 LoRA の順位ではない。

- [Illustrious XL v0.1](https://huggingface.co/OnomaAIResearch/Illustrious-xl-early-release-v0) - 二次元 SDXL 底の初期公開重み。Fair AI Public License で、派生も公開を保つ。今コミュニティが使っているのは Civitai 上の後続微調整。LoRA は v0.1 ではなく、その微調整に合わせる。
- [NoobAI-XL 1.1](https://huggingface.co/Laxhar/noobai-XL-1.1) - 二次元 SDXL 系。Hugging Face では Not-For-All-Audiences。カードを読む。商用できると思い込まない。
- [Chroma1-HD](https://huggingface.co/lodestones/Chroma1-HD) - FLUX.1-schnell ベースの 8.9B テキストから画像。Apache-2.0。カードは安全フィルタへの整列がないと書く。ComfyUI ワークフロー付き。
- [Chroma1-Flash](https://huggingface.co/lodestones/Chroma1-Flash) - 同じ系列の高速 CFG 版。
- [Chroma の学習コード](https://github.com/lodestone-rock/flow) - 作者のコード置き場。 ![GitHub Repo stars](https://img.shields.io/github/stars/lodestone-rock/flow?style=social)
- [Qwen-Image](https://github.com/QwenLM/Qwen-Image) - 通義の画像底。文字描画と画像編集が強い。成人向けの挙動は LoRA と重みの版次第で、このリポジトリ自体の性質ではない。 ![GitHub Repo stars](https://img.shields.io/github/stars/QwenLM/Qwen-Image?style=social)
- [Z-Image](https://github.com/Tongyi-MAI/Z-Image) - 通義の効率的な画像モデル。LoRA は Qwen-Image とも SDXL とも共通しない。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tongyi-MAI/Z-Image?style=social)
- [FLUX.1](https://github.com/black-forest-labs/flux) - Black Forest Labs の公式推論。変種ごとにライセンスが違う。dev は非商用、schnell は Apache-2.0 であることが多い。重みカードを見る。 ![GitHub Repo stars](https://img.shields.io/github/stars/black-forest-labs/flux?style=social)
- [Pony、Illustrious、NoobAI のコミュニティ微調整](https://civitai.com/search/models?query=illustrious) - 二次元の成人 LoRA は Civitai にある。単一の GitHub リポジトリではない。検索後に底のタグを確認する。

## Video bases

- [Wan 2.2](https://github.com/Wan-Video/Wan2.2) - 最初に学ぶべきオープンな動画系統。Comfy 公式は Apache-2.0、商用可、ライセンス表示の保持と書く。 ![GitHub Repo stars](https://img.shields.io/github/stars/Wan-Video/Wan2.2?style=social)
- [Wan 2.2 ComfyUI ガイド](https://docs.comfy.org/tutorials/video/wan/wan2_2) - テキスト、画像、最初と最後のフレーム。5B と 14B をどのフォルダに置くか。
- [Comfy-Org/Wan-2.2](https://huggingface.co/Comfy-Org/Wan-2.2) - 公式が ComfyUI 用に詰め直した重み。
- [Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) - テキストと画像を兼ねる 5B。公式は 8GB と offload と書く。
- [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) - 14B の画像から動画。高ノイズと低ノイズの二つのエキスパート。
- [Wan2.2-T2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) - 14B のテキストから動画。
- [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) - 実際によく使われる Wan ノード。LoRA とサンプラの選択肢がネイティブより多い。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-WanVideoWrapper?style=social)
- [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy) - 上のノード向けの Comfy 形式の重みと LoRA。
- [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) - 4 ステップの加速 LoRA。ステップ数を変える。遅いワークフローを流用しない。
- [Wan2.2 I2V General NSFW LoRA](https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA) - ダウンロードの多い汎用の成人向け画像から動画 LoRA。Not-For-All-Audiences。動きのアダプタであり、新しい底ではない。
- [LTX-2](https://github.com/Lightricks/LTX-2) - 絵と音を一つのモデルで出す公式推論と LoRA 学習。 ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/LTX-2?style=social)
- [LTX-2 の重み](https://huggingface.co/Lightricks/LTX-2) - フル、蒸留、空間・時間のアップスケーラ。コードの LICENSE は Apache-2.0。重みには別の直接利用条件がある。
- [LTX-2.3 の重み](https://huggingface.co/Lightricks/LTX-2.3) - 新しい重み。カードが更新版を名指ししたら、古い解説よりカードを優先する。
- [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) - LTX の ComfyUI 対応。 ![GitHub Repo stars](https://img.shields.io/github/stars/Lightricks/ComfyUI-LTXVideo?style=social)
- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - LTX-2 のモデル、エンコーダ、ワークフロー、LoRA だけのリスト。 ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [LTX2.3 DMD LoRA](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora) - LTX 2.3 のステップを減らす蒸留 LoRA。成人コンテンツのモデルではない。
- [10S Comfy nodes](https://github.com/TenStrip/10S-Comfy-nodes) - その LoRA 作者の Comfy ノード。 ![GitHub Repo stars](https://img.shields.io/github/stars/TenStrip/10S-Comfy-nodes?style=social)
- [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) - テンセントのオープンな動画フレームワーク。ライセンスは単なる Apache ではない。リポジトリを読む。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo?style=social)
- [HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) - 軽い後継。 ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo-1.5?style=social)
- [ComfyUI-HunyuanVideoWrapper](https://github.com/kijai/ComfyUI-HunyuanVideoWrapper) - Hunyuan の Comfy ノード。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-HunyuanVideoWrapper?style=social)
- [CogVideo](https://github.com/zai-org/CogVideo) - 智譜のテキスト・画像から動画。Apache-2.0 なのはこのコード。チェックポイントはカードを見る。 ![GitHub Repo stars](https://img.shields.io/github/stars/zai-org/CogVideo?style=social)
- [ComfyUI-FramePackWrapper](https://github.com/kijai/ComfyUI-FramePackWrapper) - ComfyUI の中の FramePack。 ![GitHub Repo stars](https://img.shields.io/github/stars/kijai/ComfyUI-FramePackWrapper?style=social)

## LoRA practice

- LoRA は学習した底と版にだけ効く。ファイル名に底が無いなら入れない。
- 加速、スタイル、キャラの LoRA は分けて積む。加速 LoRA は一度に一つ。ステップ数と CFG はそのカードに従う。
- 二次元キャラのファイルには権利のあるキャラが多い。ダウンロードできても、ゲーム販売や商品化の許可にはならない。
- [ComfyUI Lora Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) - ComfyUI 内で LoRA を見て、分類し、落とし、レシピをワークフローへ戻す。 ![GitHub Repo stars](https://img.shields.io/github/stars/willmiao/ComfyUI-Lora-Manager?style=social)
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) - Power Lora Loader のようなスタックノードの定番。 ![GitHub Repo stars](https://img.shields.io/github/stars/rgthree/rgthree-comfy?style=social)
- [Realtime LoRA](https://github.com/shootthesound/comfyUI-Realtime-Lora) - ComfyUI の中で学習して保存。対応系統に Z-Image、Flux、SDXL、Wan 2.2。 ![GitHub Repo stars](https://img.shields.io/github/stars/shootthesound/comfyUI-Realtime-Lora?style=social)
- [Seventh Moon LoRA Studio](https://github.com/marcmalade/SeventhMoon-LoRA-Studio) - 一つのノードでスタック全体。Civitai の例示プロンプトと、NSFW 表示の別ロック。 ![GitHub Repo stars](https://img.shields.io/github/stars/marcmalade/SeventhMoon-LoRA-Studio?style=social)
- [WD14 Tagger](https://github.com/pythongosssss/ComfyUI-WD14-Tagger) - 画像から booru タグを抜く。二次元 LoRA のデータセット用。 ![GitHub Repo stars](https://img.shields.io/github/stars/pythongosssss/ComfyUI-WD14-Tagger?style=social)
- [JoyCaption](https://github.com/fpgaminer/joycaption) - 拡散モデルの学習用キャプション。作者はオープンで無審査と位置づける。 ![GitHub Repo stars](https://img.shields.io/github/stars/fpgaminer/joycaption?style=social)
- [Dataset Workstation](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) - キャラ LoRA のポーズ行列、選別、キュレーション。公開リポジトリの既定は一般向け。 ![GitHub Repo stars](https://img.shields.io/github/stars/Pipe5linger/ComfyUI-Dataset-Workstation?style=social)
- [Dataset Workstation の成人パック](https://civitai.red/models/3075130) - 同じプロジェクトの 18+ データ。意図的に GitHub の外。展開後に `ZIT_ENABLE_ADULT_PACK=1`。

## Production stacks

2026年12月に成人向け漫画と短編が実際に使っていた構成。Civitai の人気キャラカードの再録ではない。保護されたキャラの LoRA は入れない。状況 LoRA は下の底と同じ系統だけ。Illustrious 用を Anima に挿さない。

Lilim Works の 2026-12-20 の量産判断は、明示コマは Hoseki Anima（遅いが安定）、つなぎは 8 ステップの Anima NSFW checkpoint、顔の固定は Anima Ref Adapter で、古い IPAdapter ではない。対照が WAI Illustrious。動きの予告は静止画が固まってから Wan 2.2。

- [Hoseki LustrousMix Anima v1.0](https://civitai.com/models/941345) - Lilim が成人向け二次元漫画の量産に固定した Anima checkpoint。版とハッシュを合わせてから使う。
- [Hoseki の Hugging Face ミラー](https://huggingface.co/LyliaEngine/hosekiLustrousmixAnima_animaV10) - コミュニティの再掲で、作者のページではない。SHA-256 を見る。ファイル名だけで判断しない。
- [Anima 底模](https://civitai.com/models/2458426) - 系統の起点。後続の微調整と Ref Adapter は、どの版向けかを書く。
- [Anima Ref Adapter Fast](https://civitai.com/models/3067683) - 参照画像で顔を保つ。Anima 用で、Illustrious 用ではない。
- [Anima 1.0 ワークフロー](https://civitai.com/models/2658741) - SFW／NSFW、画像からプロンプト、turbo、拡大を含む Comfy ワークフロー。
- [Anima Ultimate ワークフロー](https://civitai.com/models/2366583) - 別のキャラとスタイルのワークフロー。SFW と NSFW は分ける。
- [WAI Illustrious SDXL](https://civitai.com/models/827184) - Illustrious 系の現在のコミュニティ既定。2026-12-30 の最新は v17。Lilim の 12 月対照は v14。ファイル名が同じとは思わない。
- [WAI Illustrious 8 ステップ](https://civitai.com/models/1875254) - WAI を少ステップにしたワークフロー。ステップが変わるので CFG は作者のカードに従う。
- [Wan 2.2 Remix 画像から動画](https://civitai.com/models/2519990) - Remix、SVI、自動プロンプトをまとめたコミュニティのワークフロー。公式の Wan 重みではない。

## Training

- [AI Toolkit](https://github.com/ostris/ai-toolkit) - 拡散モデルの微調整。新しい底はここに先に出ることが多い。 ![GitHub Repo stars](https://img.shields.io/github/stars/ostris/ai-toolkit?style=social)
- [OneTrainer](https://github.com/Nerogar/OneTrainer) - 一通りの学習 UI。検証損失を見て過学習を掴みたいとき。 ![GitHub Repo stars](https://img.shields.io/github/stars/Nerogar/OneTrainer?style=social)
- [kohya_ss GUI](https://github.com/bmaltais/kohya_ss) - SDXL 世代で馴染みのグラフィカル学習器。 ![GitHub Repo stars](https://img.shields.io/github/stars/bmaltais/kohya_ss?style=social)
- [sd-scripts](https://github.com/kohya-ss/sd-scripts) - その GUI の下にある学習スクリプト。 ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/sd-scripts?style=social)
- [musubi-tuner](https://github.com/kohya-ss/musubi-tuner) - 動画 LoRA。実務では Wan を学び、新しい画像系統もカバーする。 ![GitHub Repo stars](https://img.shields.io/github/stars/kohya-ss/musubi-tuner?style=social)
- [diffusion-pipe](https://github.com/tdrussell/diffusion-pipe) - pipeline parallel で拡散を学習。複数 GPU で意味が出る。 ![GitHub Repo stars](https://img.shields.io/github/stars/tdrussell/diffusion-pipe?style=social)
- [SimpleTuner](https://github.com/bghira/SimpleTuner) - 画像、動画、音声の拡散向け汎用微調整。 ![GitHub Repo stars](https://img.shields.io/github/stars/bghira/SimpleTuner?style=social)
- [kohya-trainer](https://github.com/Linaqruf/kohya-trainer) - Colab で LoRA を一発学習。作者は今、Illustrious、NoobAI、Anima、MOSS-Image を対象と書く。 ![GitHub Repo stars](https://img.shields.io/github/stars/Linaqruf/kohya-trainer?style=social)

## ComfyUI nodes

これらは成人モデルではない。無いと上のワークフローが動かない。

- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) - GGUF 量子化。14B の動画モデルが小さいカードに入る理由。 ![GitHub Repo stars](https://img.shields.io/github/stars/city96/ComfyUI-GGUF?style=social)
- [Nunchaku](https://github.com/nunchux-ai/nunchaku) - 4-bit の拡散推論。ICLR 2025 spotlight。 ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/nunchaku?style=social)
- [ComfyUI-nunchaku](https://github.com/nunchux-ai/ComfyUI-nunchaku) - Nunchaku の ComfyUI プラグイン。 ![GitHub Repo stars](https://img.shields.io/github/stars/nunchux-ai/ComfyUI-nunchaku?style=social)
- [Video Helper Suite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) - 動画の読み込み、結合、書き出し。 ![GitHub Repo stars](https://img.shields.io/github/stars/Kosinkadink/ComfyUI-VideoHelperSuite?style=social)
- [Frame Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) - フレーム補間。長さが足りないときに使う。モデル自身の動きのふりをさせない。 ![GitHub Repo stars](https://img.shields.io/github/stars/Fannovel16/ComfyUI-Frame-Interpolation?style=social)
- [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) - 検出、部分再描画、拡大。顔と手は全体を引き直すよりここで直す。 ![GitHub Repo stars](https://img.shields.io/github/stars/ltdrdata/ComfyUI-Impact-Pack?style=social)
- [IPAdapter Plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus) - 参照画像でキャラを保つ。対象は旧来の SDXL / SD1.5。Qwen や Wan はその系統の参照方法に替える。 ![GitHub Repo stars](https://img.shields.io/github/stars/cubiq/ComfyUI_IPAdapter_plus?style=social)
- [LayerDiffuse](https://github.com/huchenlei/ComfyUI-layerdiffuse) - 透明レイヤー。ゲーム素材と立ち絵。 ![GitHub Repo stars](https://img.shields.io/github/stars/huchenlei/ComfyUI-layerdiffuse?style=social)
- [ComfyUI-Qlip](https://github.com/TheStageAI/ComfyUI-Qlip) - 量子化と推論の加速ノード。 ![GitHub Repo stars](https://img.shields.io/github/stars/TheStageAI/ComfyUI-Qlip?style=social)

## Agents

狙いは、Agent に自分の ComfyUI を呼ばせること。ノード一覧を全部コンテキストへ入れない。

- [comfy-mcp](https://github.com/Comfy-Org/comfy-mcp) - 公式のローカル MCP。Agent が自分のマシンの ComfyUI を動かす。 ![GitHub Repo stars](https://img.shields.io/github/stars/Comfy-Org/comfy-mcp?style=social)
- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) - コミュニティのローカル制御面。サイドバーの Agent が出図、動画、今のグラフ編集ができる。 ![GitHub Repo stars](https://img.shields.io/github/stars/artokun/comfyui-mcp?style=social)
- [comfy-recipe-kit](https://github.com/ausboss/comfy-recipe-kit) - ツール面を小さくし、平易な言葉で画像と動画を出す。ツールが少ないほどノード一覧で迷子になりにくい。 ![GitHub Repo stars](https://img.shields.io/github/stars/ausboss/comfy-recipe-kit?style=social)
- [ComfyUI Copilot](https://github.com/ATH-MaaS/ComfyUI-Copilot) - グラフ内の補助ノード。ワークフローを直す。 ![GitHub Repo stars](https://img.shields.io/github/stars/ATH-MaaS/ComfyUI-Copilot?style=social)
- [comfyui_LLM_party](https://github.com/heshengtao/comfyui_LLM_party) - LLM、MCP、いくつかのマルチモーダルノードを ComfyUI に入れる。 ![GitHub Repo stars](https://img.shields.io/github/stars/heshengtao/comfyui_LLM_party?style=social)
- [ComfyUI Skills](https://github.com/HuangYuChuh/ComfyUI_Skills_OpenClaw) - OpenClaw、Hermes、Codex、Claude Code 向けのワークフロー skill。公式 MCP の補完。 ![GitHub Repo stars](https://img.shields.io/github/stars/HuangYuChuh/ComfyUI_Skills_OpenClaw?style=social)
- [konte](https://github.com/shiwano/konte) - coding agent に動画制作の流れを実行させる。 ![GitHub Repo stars](https://img.shields.io/github/stars/shiwano/konte?style=social)
- [qwen21-nsfw-pose-skill](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) - Qwen-Image 2.1 の成人向けポーズ skill。ポーズ参照つき。重みは別ダウンロード。 ![GitHub Repo stars](https://img.shields.io/github/stars/Arekejoker/qwen21-nsfw-pose-skill?style=social)
- [Google Colab CLI](https://github.com/googlecolab/google-colab-cli) - Colab runtime の公式 CLI。重い描画をクラウド GPU に出し、ファイルを戻す。 ![GitHub Repo stars](https://img.shields.io/github/stars/googlecolab/google-colab-cli?style=social)
- [Hugging Face Hub CLI](https://github.com/huggingface/huggingface_hub) - 重みの取得と管理の公式クライアント。 ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social)
- [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) - 任意の LLM で Blender を操作。ゲームの 3D 用で、拡散モデルとは別。 ![GitHub Repo stars](https://img.shields.io/github/stars/ahujasid/mcp-for-blender?style=social)
- [LTX Director](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) - ComfyUI の LTX タイムライン。画像から動画、テキストから動画、最初と最後のフレーム、音声。2026 年の r/comfyui 高得点スレッドがここを指す。 ![GitHub Repo stars](https://img.shields.io/github/stars/WhatDreamsCost/WhatDreamsCost-ComfyUI?style=social)
- [FreeField](https://github.com/neuregex/freefield) - オープン重みだけで、ComfyUI 上に Higgsfield 型の画像・動画・音声アプリを組む。MIT。替えるのは界面で、審査方針ではない。出来は読み込んだ重み次第。 ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/freefield?style=social)
- [ComfyUI-freefield](https://github.com/neuregex/ComfyUI-freefield) - 同じ作者の ComfyUI ノード。説明文がない。FreeField の付属として扱い、単体の教材にしない。 ![GitHub Repo stars](https://img.shields.io/github/stars/neuregex/ComfyUI-freefield?style=social)
- [Open Higgsfield skills](https://github.com/mojomast/open-higgsfield-skills) - オープン重みの動画を Agent にやらせる skill。LTX、Flux Klein、Qwen、Wan。 ![GitHub Repo stars](https://img.shields.io/github/stars/mojomast/open-higgsfield-skills?style=social)
- [RS MultiCharacter Sampler](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler) - 複数キャラ LoRA を一枚の中で分けてサンプルし、混色を減らす。Civitai の 2026-12-19 の実測（Anima）と一緒に読む。 ![GitHub Repo stars](https://img.shields.io/github/stars/raspie10032/ComfyUI_RS_MultiCharacter_Sampler?style=social)

## Hosted studios

画角、カメラ、有料 API に使う。このリストの無審査ルートではない。

- [Higgsfield](https://higgsfield.ai/) - ホストされた動画・画像スタジオ。Kling、Seedance、Genjutsu のモーショントランスファーを含む。プラットフォームとモデルの両方のフィルタを通る。「課金すれば審査が切れる」とは前提にしない。
- [Higgsfield API](https://docs.higgsfield.ai/) - 同じ非同期 API。鍵は `HF_API_KEY_ID` と `HF_API_KEY_SECRET`。ワークフローファイルに書かない。
- [ComfyUI-Higgsfield](https://github.com/jutsuhq/ComfyUI-Higgsfield) - 自分の Higgsfield 鍵で Seedance、Kling、Genjutsu を ComfyUI から呼び、実行前に価格を出す。小さい接続ノードであり、無審査の Wan ではない。 ![GitHub Repo stars](https://img.shields.io/github/stars/jutsuhq/ComfyUI-Higgsfield?style=social)

手元で成人向け動画を作るなら [Video bases](#video-bases) の Wan 2.2 に戻る。Higgsfield は普通のカメラワークと、ホストされたモデルが要るカットに残す。

## Story agents

会話と作画は二本の管。テキストモデルの拒否を外しても絵は良くならず、別の振る舞いの偏りがつくことが多い。

- [SillyTavern](https://github.com/SillyTavern/SillyTavern) - ローカルのキャラカードと会話フロント。AGPL-3.0。 ![GitHub Repo stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=social)
- [koboldcpp](https://github.com/LostRuins/koboldcpp) - 単一ファイルで GGUF。SillyTavern のバックエンド。 ![GitHub Repo stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social)
- [Oathburn](https://github.com/Oathbreaker-AI/oathburn) - Heretic の保守フォーク。拒否を外した重みを作る。元の Heretic は 2026-11-28 にアーカイブされた。 ![GitHub Repo stars](https://img.shields.io/github/stars/Oathbreaker-AI/oathburn?style=social)
- [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) - 別の abliteration ツール。 ![GitHub Repo stars](https://img.shields.io/github/stars/elder-plinius/OBLITERATUS?style=social)
- [Uncensored AI Atlas](https://github.com/codejunkie99/uncensored-ai-atlas) - 拒否を外した言語モデルを系統別に並べ、ツールと論文も付ける。名前を探す目次。各重みは自分で確認する。 ![GitHub Repo stars](https://img.shields.io/github/stars/codejunkie99/uncensored-ai-atlas?style=social)
- [Awesome Uncensored AI Models](https://github.com/Anil-matcha/awesome-uncensored-ai-models) - 言語、画像、動画の低フィルタ索引。各系統は「まだ検証が要る」と印がある。 ![GitHub Repo stars](https://img.shields.io/github/stars/Anil-matcha/awesome-uncensored-ai-models?style=social)

出所の不明な無審査重みを、ツールを実行でき秘密を読める Agent に入れない。テキストの拒否が減ることと、そのプログラムが `.env` を漏らすかは別の話。

## License and limits

- 生成するのは、明らかに成人のフィクションだけ。未成年を描く、または未成年の方へ寄せるモデル、タグ、プロンプトは範囲外。「スタイル」を理由に近づけない。
- 実在人物は、使う権利のある本人か、許諾された素材だけ。ディープフェイクの規則は地域で違う。
- Civitai や Hugging Face で落とせるのは、そのファイルのライセンスだけ。キャラの著作権、商標、隣の LoRA の商用権は含まれない。
- Wan 2.2 のオープン重みは、Comfy 公式によれば Apache-2.0。Chroma1-HD のカードも Apache-2.0。FLUX、LTX、Hunyuan、NoobAI、Illustrious はカードごとに読む。系統名から推測しない。
- Illustrious XL v0.1 は派生の公開を求め、他者が重みを得られないクローズド商品にすることを制限する。
- ゲームのストアは、ゲーム内で成人コンテンツをその場生成することに別規則を置くことが多い。それはプラットフォーム契約であり、モデルライセンスではない。公開前に現行の方針を読む。
- このリストは、Higgsfield、Civitai のジェネレータ、その他ホストのフィルタを回避する手順を書かない。無審査の完成動画は、自分のマシンのオープン重みで作る。

## Communities

- [r/comfyui](https://www.reddit.com/r/comfyui/) - ワークフローとノード。
- [r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/) - 底、LoRA、学習の長い議論。
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - ローカル言語モデル。拒否除去ツールの実測と失敗を含む。
- [r/SillyTavernAI](https://www.reddit.com/r/SillyTavernAI/) - キャラカード、バックエンド、サンプラ。
- [Civitai articles](https://civitai.com/articles) - 手順の起点としては Reddit のスレッドより読みやすい。

## Reading

系統の出発点になった論文と、2026 年にまだ通読する価値のある解説。ファイル名は一季で変わる。落とした日のカードを信じる。

- [Illustrious 論文](https://arxiv.org/abs/2409.19946) - Onoma AI が二次元の底をどう学習したか。2024 年。この系統の原文書であり、今の Civitai 微調整の説明書ではない。
- [ComfyUI で最初の一枚](https://docs.comfy.org/get_started/first_generation) - 空のキャンバスからテキスト画像を組む公式手順。他人の巨大グラフを開く前に一度やる。
- [ComfyUI 基礎（2026）](https://comfy.org/learning/basics/) - ノード、LoRA、ControlNet、再描画、画像から動画の公式短講。
- [Wan 2.2 ComfyUI ガイド](https://docs.comfy.org/tutorials/video/wan/wan2_2) - オープン動画系統の公式の入口。Apache-2.0 の記述はこのページ。
- [ローカル ComfyUI、2026-12 の現況](https://civitai.com/articles/42308) - JustPassingThrough、2026-12-25。型番の年ではなく VRAM でモデルのクラスを決める。
- [MiniMax H3 の使い方](https://civitai.com/articles/40487) - Darksidewalker、2026-12-03。オープン重み、ネイティブ音声、どの剪定ファイルを落とすか、ここで GGUF を使わない理由。
- [MOSS-Image のプロンプト](https://civitai.com/articles/41650) - Digital Pastel、2026-12-18。画面を summary と items に分け、キャラの混色を避ける。
- [一枚に複数のキャラ LoRA](https://civitai.com/articles/41312) - tosermepls、2026-12-19。RS MultiCharacter Sampler と組む。著者の実測は Anima。
- [Blockshot 0.7.0](https://civitai.com/articles/40496) - Stable_Yogi、2026-12-04。台本を短劇のカットに切るデスクトップツール。製品案内であり、オープン重みの説明ではない。

## Discussions

2026-12-30 に r/comfyui の年間高得点一覧から読んだスレッド。一覧は全返信の推薦ではない。X の個別投稿は一件ずつ開いていないので、ステータス URL は入れない。

- [3090 での MiniMax H3 最初のシーン](https://www.reddit.com/r/comfyui/comments/1xf5r4l/my_first_scene_created_with_minimax_h3_in_comfyui/) - 2026-10-25。音声つきオープン重みで、一つの場面を作る話。
- [同一キャラの 1,750 本](https://www.reddit.com/r/comfyui/comments/1yvznil/i_spent_a_month_generating_1750_videos_of_the/) - 2026-12-28。一ヶ月、4080 一枚。論点は一貫性で、一枚絵ではない。
- [6GB の H3 長尺](https://www.reddit.com/r/comfyui/comments/1wo2dsg/comfyui_tutorial_minimax_h3_long_video_40_seconds/) - 2026-09-23。小さいカードで回るか。宣伝解像度よりこの種の実測。
- [H3 のキャラ差し替え](https://www.reddit.com/r/comfyui/comments/1xbljy9/character_swap_minimax_h3_referencetovideo_lora/) - 2026-10-21。参照動画と LoRA。
- [MOSS-Image-SFT を 4 ステップ](https://www.reddit.com/r/comfyui/comments/1x8tsgo/the_greatest_model_ever_mossimagesft_at_4_steps/) - 2026-10-18。蒸留ステップ数が画像モデルの既定の論争になった。
- [Krea 2 のアイデンティティ編集 LoRA](https://www.reddit.com/r/comfyui/comments/1v7sdez/it_turns_out_that_krea_2_identity_edit_lora_can/) - 2026-07-27。アイデンティティ編集はスタイル LoRA だけではない。
- [LTX Director](https://www.reddit.com/r/comfyui/comments/1tczzpz/ltx_director_an_allinone_timeline_editor_i2v_t2v/) - 2026-05-14。LTX をタイムラインにする。静止画一枚に動画一本を貼る話ではない。
- [8GB の LTX-2.3 Union Control LoRA](https://www.reddit.com/r/comfyui/comments/1tw6zsc/ltx23_union_control_lora_8gb_vram/) - 2026-06-03。制御と VRAM が同じスレッド。
- [Claude Code が ComfyUI のグラフを直接編集](https://www.reddit.com/r/comfyui/comments/1r6cc8b/claude_code_can_now_see_and_edit_your_comfyui/) - 2026-02-16。ワークフローに Agent を入れる初期の高得点スレッド。
- [FreeField: ComfyUI で Higgsfield を組み直す](https://www.reddit.com/r/comfyui/comments/1xh73t4/freefield_higgsfield_rebuilt_on_comfyui_117_apps/) - 2026-10-27。ホストスタジオのオープン版。重みは自分で用意する。

## Related lists

- [Awesome LTX-2](https://github.com/wildminder/awesome-ltx2) - LTX-2 だけ。 ![GitHub Repo stars](https://img.shields.io/github/stars/wildminder/awesome-ltx2?style=social)
- [Top 100 ComfyUI](https://github.com/liusida/top-100-comfyui) - 星数で自動更新される ComfyUI リポジトリ榜。成人向けの判断はしない。 ![GitHub Repo stars](https://img.shields.io/github/stars/liusida/top-100-comfyui?style=social)
- [RTX 5090 24GB の実測](https://github.com/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark) - ノート一台の速度とモデル選択。一台の記録であり、ランキングではない。 ![GitHub Repo stars](https://img.shields.io/github/stars/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark?style=social)
- [Uncensored image-gen wiki](https://github.com/cemini23/uncensored-image-gen-wiki) - ローカルの画像、動画、声、学習ツールの研究ノート。 ![GitHub Repo stars](https://img.shields.io/github/stars/cemini23/uncensored-image-gen-wiki?style=social)
- [ComfyUI local guide](https://github.com/JamesLam89/comfyui-local-guide) - 8GB ノート一台のモデルと LoRA 棚卸し。ファイルをどのフォルダに置くかの対照。 ![GitHub Repo stars](https://img.shields.io/github/stars/JamesLam89/comfyui-local-guide?style=social)

## Do not start here

- [Automatic1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - 歴史上最大の SD WebUI。保守は Forge、SD.Next、ComfyUI に遅れた。古い解説を追うときだけ。 ![GitHub Repo stars](https://img.shields.io/github/stars/AUTOMATIC1111/stable-diffusion-webui?style=social)
- [Heretic](https://github.com/p-e-w/heretic) - アーカイブ済み。新しい作業は [Oathburn](https://github.com/Oathbreaker-AI/oathburn)。 ![GitHub Repo stars](https://img.shields.io/github/stars/p-e-w/heretic?style=social)
- [Awesome Stable Diffusion models（2022）](https://github.com/IntelligenXia/Awesome_stable_Diffusion_models) - 初期の NSFW リンクリスト。今の底モデルを表さない。 ![GitHub Repo stars](https://img.shields.io/github/stars/IntelligenXia/Awesome_stable_Diffusion_models?style=social)

## Credits

- [Lilim Works（リリム・ワークス）](https://www.lilimworks.com/) - このリストの協力会社。日本の成人向けゲームを、翻訳・発行・選評として海外のプレイヤーへ届ける。
- [ハニーティント](https://x.com/honeytint_art) - リストの維持と執筆。元アニメ制作で、今は AI と手描きで漫画と個人ゲームを作る。本人の表記どおり成人向け。18歳未満は見ない。
  - [X](https://x.com/honeytint_art)
  - [Threads](https://www.threads.com/@honeytint_art)
  - [Instagram](https://www.instagram.com/honeytint_art/)

## Contributing

[contributing.md](contributing.md) を読む。新しい項目は、自分で開いたリンクであり、どの底の系統かを書く。

## Footnotes

- 冒頭の3枚は 2026-12-31 に、飴日和（@anbiyori）のバービジュアルから描き直した。マゼンタ、チャコール、太い墨、光るアーチ窓。本文の図解ではなく、ゲーム UI もない。成人のバーテンダーで、服を着ている。
- 2026-12-30 時点で `https://civitai.red/collections/14138303` は HTTP 403。本文には入れていない。
- Reddit の題は当日の r/comfyui 年間高得点一覧から取った。点数は変わるので書かない。X のステータス URL は一件ずつ確認していないので入れない。
- `Comfy-Org/Wan_2.2_ComfyUI_Repackaged` は `Comfy-Org/Wan-2.2` へ転送される。本文は転送後の URL。
- 検索インデックス上の「awesome NSFW」リポジトリには GitHub 404 がある。開けない項目は入れない。
