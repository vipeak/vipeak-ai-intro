# Vipeak AI 模型参数与能力矩阵（Models Reference）

> **实时权威源**：<https://123vips.com/docs/api.md> · 机器可读目录：<https://123vips.com/api/models>
>
> 本文基于主站公开实时文档整理，帮助开发者快速对比各模型线的分辨率、时长、多模态参考上限与素材传输方式。实际费率与实时可用模型请以 `GET /api/models` 为准。

---

## 一、快速选型指南（Model Selection）

| 你的业务场景 | 推荐模型 | `provider` / `model` | 关键原因 |
|---|---|---|---|
| **18+ / NSFW 角色视频（主力）** | Seedance 2.5 NSFW | `provider: "seedance-nsfw"` | 最多 30 图 + 10 视 + 10 音参考；支持首尾帧、编辑、续写与纯音频参考 |
| **最高画质 / 4K 多模态视频** | Seedance 2.6 | `provider: "seedance26"` | 支持 720p / 1080p / **4K**，首帧/首尾帧/编辑/续写，4–30s 或自动时长 |
| **高性价比 / 快速出片** | Seedance 2.5 Flash / 2.0 Fast | `seedance25-flash` / `dreamina-seedance-2-0-fast-260128` | 480p / 720p 低延迟，适合预览和批量任务 |
| **Wan 系列 / 4K / 文档转视频** | Wan W3.0 / Pro / Prime / VSR-Prime | `provider: "wan30"` + `videoCapability` | 2–30s（支持 `-1` 自适应），Pro & VSR-Prime 支持 2K/4K，支持单个 ≤100MB 文档输入 |
| **草稿预览再出终片（Draft → Final）** | Seedance 2.5 Vega | `provider: "seedance25-vega"` | 支持 `draft`（480P）与 `draftTaskId` 转高质量终片（最高 4K） |
| **电影感 1080p 镜头 + 同步音频** | MAGI 2.0 | `provider: "magi-vega"` | 固定 1080p，支持最多 20 个多模态参考与同步音频 |
| **高质量人像 / 多图参考生图** | Seedream 5.5 / GPT Image 2 | `seedream55-image` / `gpt-image-2` | 均支持最多 10 张参考图编辑；GPT Image 2 支持 4K 与 `low/medium/high` 质量档 |
| **18+ 文生图 / 角色一致性改图** | Z-Image Spicy Pro / Qwen Image Edit Spicy | `POST /api/wan27/image-edit` | 不传图自动走 Z-Image Spicy Pro；传 1–3 张图自动走 Qwen Image Edit Spicy |
| **18+ 角色聊天 / 图文脚本生成** | DeepSeek V4.1 Flash NSFW | `provider: "byteplus-responses"` | 支持文本 + 最多 4 张参考图；另提供 Responses 网关 `https://llm.123vip.fans/deepseek/v1` |

---

## 二、多模态输入能力矩阵（Media Input Capability Matrix）

> **重要规则**：
> - 语言模型仅接受图片参考（最多 4 张）；如需理解视频，请在客户端抽帧后通过 `referenceImages` 传入。
> - Wan W3.0 的文档模式（PDF / Word / Excel / PPT / TXT / MD，≤100MB）**不能**与其他图片/视频/音频参考混用。
> - `first_last_frame`（首尾帧）模式**不能**与多模态参考素材混用。

| 模型 | 文本 | 参考图上限 | 参考视频上限 | 参考音频上限 | 文档输入 | 首尾帧 / 编辑 | 素材传输规则 |
|---|---|---|---|---|---|---|---|
| **DeepSeek V4.1 Flash NSFW** | 是 | ≤ 4 张 | 否（请客户端抽帧） | 否 | 否 | 否 | `referenceImages`：公网 URL / Data URL / `assetId` |
| **Seedance 2.6** | 是 | ≤ 30 张（合计 ≤ 50） | ≤ 10 个（编辑/续写需 1 个源视频） | ≤ 10 个（支持纯音频参考） | 否 | 首帧 / 首尾帧 / `edit` / `extend` | Advanced：`assetId` / 公网 URL / Data URL |
| **Seedance 2.5 NSFW** | 是 | ≤ 30 张（合计 ≤ 50） | ≤ 10 个（编辑/续写需 1 个源视频） | ≤ 10 个（支持纯音频参考） | 否 | 首尾帧 / `edit` / `extend` | Advanced：`assetId` / 公网 URL / Data URL |
| **Seedance 2.5** | 是 | ≤ 30 张（合计 ≤ 50） | ≤ 10 个 | ≤ 10 个（不可纯音频） | 否 | 首尾帧 | Advanced：`assetId` / 公网 URL / Data URL |
| **Seedance 2.5 Flash** | 是 | ≤ 10 张（合计 ≤ 20） | ≤ 5 个 | ≤ 5 个 | 否 | 首尾帧 | Advanced：`assetId` / 公网 URL / Data URL |
| **Seedance 2.0 Std / Fast** | 是 | ≤ 9 张（合计 ≤ 12） | ≤ 3 个 | ≤ 3 个（不可纯音频） | 否 | 首帧 / 首尾帧 | V3 `content[]`：公网 URL / Data URL / `asset://` |
| **Wan W3.0 / Pro / Prime / VSR-Prime** | 是 | ≤ 10 张 | ≤ 5 个（总时长 ≤ 15s） | ≤ 5 个（MP3/WAV，总时长 ≤ 15s） | 单个 ≤ 100MB（不可混用） | 首尾帧 | Advanced：`assetId` / 公网 URL / Data URL；文档用 `referenceFileAssetId` |
| **Seedance 2.5 Vega** | 是 | ≤ 30 张（合计 ≤ 50） | ≤ 10 个（单条 2–30s） | ≤ 10 个（总时长 ≤ 30s，需配图或视频） | 否 | 首帧 / 尾帧 / 首尾帧 / `edit` / `extend` / `draft` | **仅限公网 HTTP(S) URL**（拒绝 `assetId` 和 Data URL） |
| **Wan 3.0 Vega** | 是 | ≤ 10 张（合计 ≤ 20） | ≤ 5 个（总时长 ≤ 15s） | ≤ 5 个（总时长 ≤ 15s，需配图或视频） | 否 | 首帧 / 尾帧 / 首尾帧 | **仅限公网 HTTP(S) URL**（拒绝 `assetId` 和 Data URL） |
| **MAGI 2.0** | 是 | ≤ 10 张（合计 ≤ 20） | ≤ 5 个 | ≤ 5 个 | 否 | 否 | **公网 HTTP(S) URL**（`referenceImages/Videos/Audios`） |
| **Seedream 5.5** | 是 | ≤ 10 张 | 否 | 否 | 否 | 图像编辑 | `referenceImages`：公网 URL / Data URL / `assetId` |
| **GPT Image 2** | 是 | ≤ 10 张 | 否 | 否 | 否 | 图像编辑 | `referenceImages`：公网 URL / Data URL / `assetId` |
| **Seedream 5.0 Pro** | 是 | ≤ 9 张 | 否 | 否 | 否 | 图像编辑 | V3 `image`：公网 URL / Data URL / `asset://` |
| **Qwen Image 3.0** | 是 | ≤ 3 张 | 否 | 否 | 否 | 图像编辑 | V3 `image`：公网 URL / Data URL / `asset://` |
| **Z-Image Spicy Pro** | 是 | 否（纯文生图） | 否 | 否 | 否 | 否 | 仅传 `prompt`（不传图片即自动选中） |
| **Qwen Image Edit Spicy** | 是 | 1–3 张（首张为编辑目标） | 否 | 否 | 否 | 图像编辑 | `imageUrls` / `imageAssetIds` |

---

## 三、核心参数速查

### Wan W3.0 系列 `videoCapability` 映射

调用 `POST /api/advanced/generate` 并设置 `"provider": "wan30"`：

| 公开模型 | `videoCapability` | 支持分辨率 | 时长 |
|---|---|---|---|
| **W3.0** | `w3.0-video` | `480p` / `720p` / `1080p`（默认 `1080p`） | 2–30s 或 `-1`（自适应） |
| **W3.0-Pro** | `w3.0-video-pro` | `1080p` / `2k` / `4k`（默认 `1080p`） | 2–30s 或 `-1` |
| **W3.0-Prime** | `w3.0-video-prime` | `480p` / `720p` / `1080p`（默认 `1080p`） | 2–30s 或 `-1` |
| **W3.0-VSR-Prime** | `w3.0-video-prime-pro` | `1080p` / `2k` / `4k`（默认 `1080p`） | 2–30s 或 `-1` |

> 使用参考视频且 `duration != -1` 时，**输入视频总秒数 + 输出时长 ≤ 30 秒**。上传 Wan 3.0 专用素材到 `/api/user-assets` 时，建议带上 `"provider": "wan30"` 以套用 Wan 3.0 体积限制。

### Seedance 系列对比

| 模型 | `provider` / `model` | 分辨率 | 时长 | 比例（`ratio`） | 模式（`functionMode`） |
|---|---|---|---|---|---|
| **Seedance 2.6** | `seedance26` | `720p` / `1080p` / `4k` | `-1`（自动）或 4–30s | `16:9` `21:9` `9:16` `4:3` `3:4` `1:1` `adaptive` | `reference`、`first_frame`、`first_last_frame`、`edit`、`extend` |
| **Seedance 2.5 NSFW** | `seedance-nsfw` | `480p` / `720p` / `1080p` | 4–30s | 同上 | `reference`、`first_last_frame`、`edit`、`extend` |
| **Seedance 2.5** | `seedance25` | `480p` / `720p` | 480p: 4–30s · 720p: 4–29s | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` | `reference`、`first_last_frame` |
| **Seedance 2.5 Flash** | `seedance25-flash` | `480p` / `720p` | 4–30s | 含 `adaptive` | `reference`、`first_last_frame` |
| **Seedance 2.5 Vega** | `seedance25-vega` | `480P` `720P` `1080P` `2K` `4K` | `-1` 或 4–30s | 含 `adaptive` | `text_to_video`、`first_frame`、`last_frame`、`first_last_frame`、`reference_video`、`draft_followup` |
| **Seedance 2.0 V3** | `dreamina-seedance-2-0-260128` (`-fast-260128`) | Std: `480p`–`4k` · Fast: `480p`/`720p` | 5–15s | 宽高比 `0.4`–`2.5` | V3 `content[].role`: `reference_image` / `first_frame` / `last_frame` / `reference_video` / `reference_audio` |

### 素材传输规则汇总

- **Advanced 路线**（`seedance26`、`seedance-nsfw`、`seedance25`、`seedance25-flash`、`wan30`、`seedream55-image`、`gpt-image-2`）：先调用 `POST /api/user-assets` 获取 `asset.id`，在请求中直接传 `{ "assetId": "<id>" }`（不带 `asset://` 前缀），或传公网 HTTP(S) URL / Data URL。
- **V3 路线**（Seedance 2.0 V3、Seedream 5.0 Pro、Qwen Image 3.0）：调用 `POST /?Action=CreateAsset&Version=2024-01-01` 获取资产 ID，并以 `asset://<asset-id>` 传入，或直接传公网 URL / Data URL。
- **Vega / MAGI 路线**（`seedance25-vega`、`vega15-lite`、`magi-vega`）：**必须使用公网可访问的 HTTP(S) URL**。

---

## 四、获取实时模型目录

接入服务端时，建议定期拉取机器可读目录，避免硬编码过期参数：

```bash
curl -sS https://123vips.com/api/models
```

返回内容包含最新可用模型清单、分辨率/时长约束与公开参考费率。
