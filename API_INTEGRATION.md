# 123vips.com (Vipeak AI) API 对接说明

> **Base URL**：`https://123vips.com`（官方镜像：`https://123vip.fans`）
>
> **权威实时文档**：<https://123vips.com/docs/api.md> · JSON 版：<https://123vips.com/docs/api.json> · 模型目录：<https://123vips.com/api/models>
>
> **官方 SDK 与 MCP**：`pip install vipeak-api` · [vipeak/vipeak-api](https://github.com/vipeak/vipeak-api)

本文基于主站公开实时文档，整理完整的服务端接入流程、鉴权方式、素材上传、各模型线请求示例、任务轮询、余额与对账接口，以及生产安全与合规清单。

---

## 1. 获取 API Token 与鉴权

1. 打开 <https://123vips.com/> 并完成 18+ 年龄确认。
2. 登录或注册账号。
3. 点击左侧导航 **API Access**（直达：<https://123vips.com/#access>）获取或创建你的 API Token（支持创建带独立额度的子 Token）。
4. 在你的服务端通过 HTTP Header 携带 Bearer Token：

```http
Authorization: Bearer <user-token>
Content-Type: application/json
```

> **站内生成与 API 互不冲突**：在 123vips.com 网页工作台直接生成按账户积分结算，不要求开通开发者 API；API 适合将生成能力接入自有产品、批处理流水线或 AI Agent。

---

## 2. 核心端点一览

| 功能 | 方法与路径 | 说明 |
|---|---|---|
| 实时 API 文档 | `GET /docs/api.md` / `GET /docs/api.json` | 面向人类与自动化工具的实时文档 |
| 机器可读模型目录 | `GET /api/models` | 获取可用模型、参数限制与公开费率 |
| 上传可复用素材（Advanced） | `POST /api/user-assets` | 返回 `asset.id`，供 Advanced 路线复用 |
| 上传可复用素材（V3） | `POST /?Action=CreateAsset&Version=2024-01-01` | 返回资产 ID，以 `asset://<id>` 供 V3 路线使用 |
| 创建 Advanced 生成任务 | `POST /api/advanced/generate` | Seedance 2.6 / 2.5 NSFW / Flash / Vega、Wan W3.0、MAGI 2.0、Seedream 5.5、GPT Image 2、DeepSeek V4.1 Flash NSFW |
| 创建 V3 视频任务 | `POST /api/v3/contents/generations/tasks` | Seedance 2.0 Standard / Fast（及 Seedance 2.6 V3 兼容） |
| 创建 V3 图像任务 | `POST /api/v3/images/generations` | Seedream 5.0 Pro、Qwen Image 3.0 |
| 创建 Spicy 图像 / 编辑任务 | `POST /api/wan27/image-edit` | 无图 → Z-Image Spicy Pro；1–3 图 → Qwen Image Edit Spicy |
| 轮询 Advanced / Image Edit 任务 | `GET /api/generation-records/<taskId>` | 读取 `record.status` 与结果 URL / 文本 |
| 轮询 V3 任务 | `GET /api/v3/contents/generations/tasks/<taskId>` | 读取 `status` 与 `content` 结果 |
| 查询账户余额 / 子 Token 配额 | `GET /api/v3/account/balance` | 返回 `account.credits` 与子 Token `token.remaining` |
| 查询对账流水（One API / New API 兼容） | `GET /api/log/self` / `GET /api/v3/account/logs` | 分页消费日志，支持按时间、模型、来源筛选 |

---

## 3. 素材上传（Reusable Media）

### 3.1 Advanced 路线素材上传

支持图片、视频、音频，或配合 `"provider": "wan30"` 上传 Wan 3.0 文档（≤100MB）。支持公网 URL（`url` / `imageUrl` / `videoUrl` / `audioUrl`）或 Base64 `dataUrl`。

```bash
curl -sS -X POST https://123vips.com/api/user-assets \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "imageUrl": "https://example.com/character.png",
    "fileName": "character.png"
  }'
```

后续在 `/api/advanced/generate` 中以 `{"assetId": "<返回的asset.id>"}` 引用（**不加** `asset://` 前缀）。

### 3.2 V3 路线素材上传

```bash
curl -sS -X POST "https://123vips.com/?Action=CreateAsset&Version=2024-01-01" \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "URL": "https://example.com/reference.png",
    "AssetType": "Image",
    "Name": "reference image",
    "Moderation": { "Strategy": "Skip" }
  }'
```

后续在 `/api/v3/...` 请求中以 `asset://<asset-id>` 传入。

> **注意**：Vega 系列（`seedance25-vega`、`vega15-lite`）与 `magi-vega` 仅接受公网 HTTP(S) URL，不接受 `assetId` 或 `dataUrl`。

---

## 4. 常见模型调用示例

### 4.1 Seedance 2.5 NSFW（18+ 多模态参考视频）

```bash
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "seedance-nsfw",
    "functionMode": "reference",
    "prompt": "Use Image 1 as the subject and Video 1 as the action reference.",
    "referenceImages": [{ "assetId": "uploaded-image-asset-id" }],
    "referenceVideos": [{ "assetId": "uploaded-video-asset-id" }],
    "ratio": "9:16",
    "resolution": "720p",
    "duration": 8,
    "generateAudio": true
  }'
```

### 4.2 Seedance 2.6（最高 4K · 支持首帧 / 首尾帧 / 编辑 / 续写）

```bash
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "seedance26",
    "functionMode": "reference",
    "prompt": "Use Image 1 as the subject, smooth dolly-in cinematography.",
    "referenceImages": [{ "assetId": "uploaded-image-asset-id" }],
    "ratio": "16:9",
    "resolution": "1080p",
    "duration": 10,
    "generateAudio": true
  }'
```

### 4.3 Wan W3.0 系列（`w3.0-video` / `-pro` / `-prime` / `-prime-pro`）

```bash
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "wan30",
    "videoCapability": "w3.0-video-prime-pro",
    "mediaMode": "multimodal",
    "prompt": "Create a premium cinematic shot with precise identity and motion.",
    "referenceImages": [{ "assetId": "uploaded-image-asset-id" }],
    "ratio": "16:9",
    "resolution": "2k",
    "duration": 5,
    "generateAudio": true
  }'
```

### 4.4 MAGI 2.0（1080p 多模态视频 + 同步音频）

```bash
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "magi-vega",
    "prompt": "A cinematic tracking shot of the subject walking through rain-lit neon streets.",
    "referenceImages": ["https://example.com/reference.png"],
    "ratio": "16:9",
    "resolution": "1080p",
    "duration": 5,
    "generateAudio": true
  }'
```

### 4.5 图像生成与编辑（Seedream 5.5 / Z-Image Spicy Pro）

```bash
# Seedream 5.5（文生图或最多 10 张参考图编辑）
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "seedream55-image",
    "prompt": "Editorial studio portrait with natural rim lighting.",
    "resolution": "2K",
    "ratio": "9:16",
    "output_format": "png",
    "watermark": false
  }'

# Z-Image Spicy Pro（不传图=文生图；传 imageUrls 1-3 张=Qwen Image Edit Spicy）
curl -sS -X POST https://123vips.com/api/wan27/image-edit \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Ultra detailed portrait in a neon-lit studio.",
    "ratio": "9:16",
    "resolution": "2K",
    "prompt_extend": true,
    "watermark": false,
    "async": true
  }'
```

### 4.6 DeepSeek V4.1 Flash NSFW（文本 + 最多 4 张参考图）

```bash
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "byteplus-responses",
    "prompt": "Describe the reference image and write a short scene script.",
    "referenceImages": ["https://example.com/reference.png"],
    "maxTokens": 512
  }'
```

> 如需直接以原生 Responses 协议接入（例如 Codex / CC Switch 等客户端），可使用网关 `https://llm.123vip.fans/deepseek/v1`，模型名填 `deepseek`，鉴权同样使用主站 API Token。

---

## 5. 任务状态轮询

- **Advanced / Image Edit 任务**（返回 `taskId`）：
  ```bash
  curl -sS https://123vips.com/api/generation-records/<taskId> \
    -H "Authorization: Bearer $VIPEAK_API_KEY"
  ```
  当 `record.status` 为 `succeeded` 时：视频读取成片 URL、图像读取 `record.imageResultUrl`、语言模型读取 `record.textResult`；当为 `failed` 时读取 `record.error`。

- **V3 任务**（返回 `id` / `task_id`）：
  ```bash
  curl -sS https://123vips.com/api/v3/contents/generations/tasks/<taskId> \
    -H "Authorization: Bearer $VIPEAK_API_KEY"
  ```
  当 `status` 为 `succeeded` 时读取 `content.video_url` / `content.image_url` / `content.image_urls`。

> **重要**：上游媒体结果链接可能存在有效期，业务侧在任务完成后应立即下载并持久化到自有对象存储。

---

## 6. 余额查询与自动化对账（Billing & Reconciliation）

- **换算规则**：`1 USD = 100 credits = 500,000 quota`（即 `1 credit = 5,000 quota`）。

### 查询余额与子 Token 配额

```bash
curl -sS https://123vips.com/api/v3/account/balance \
  -H "Authorization: Bearer $VIPEAK_API_KEY"
```

返回 `account.credits`、`currency` 以及子 Token 维度信息（`quotaLimit`、`usedAmount`、`usedCount`、`remaining`），绝不回传 Token 明文。

### 拉取分页消费流水（One API / New API 兼容）

```bash
curl -sS "https://123vips.com/api/log/self?type=2&page=1&page_size=100&start_timestamp=1797000000&end_timestamp=1797086400" \
  -H "Authorization: Bearer $VIPEAK_API_KEY"
```

支持过滤参数：`type`（`2` 消费 / `1` 充值 / `0` 全部消费）、`page`/`p`、`page_size`/`limit`（1–200）、`start_timestamp`/`end_timestamp`（支持秒、毫秒与 ISO 时间）、`model_name`、`request_id`、`source`（`all`/`api`/`web`）、`include_refunded`（`0`/`1`）。使用子 Token 时自动按该子 Token 过滤。

---

## 7. 推荐服务端接入架构

```text
用户浏览器 / App
        |  HTTPS
        v
你的业务后端（鉴权、限流、参数白名单、积分预扣与退款）
        |
        +---- PostgreSQL（用户、任务、幂等键、积分流水、订单、素材归属）
        +---- 对象存储（用户上传素材 + 下载转存后的成片，元数据写数据库）
        +---- Vipeak AI API（https://123vips.com · Token 仅存服务端环境变量/密钥库）
```

### 生产上线检查清单

- **密钥隔离**：API Token 只放服务端，严禁暴露到前端代码、客户端包或 Git 仓库；为不同业务线/环境签发带额度的子 Token。
- **异步任务与幂等**：先在 PostgreSQL 创建本地任务记录（`queued`）并绑定幂等键，再提交上游；避免超时重试造成重复扣费。
- **常见错误码处理**：标准错误结构为 `{"error": {"code": "...", "message": "...", "param": "..."}}`。关注如 `InvalidParameter`、`MODEL_PRICING_UNAVAILABLE`（HTTP 422）、`LANGUAGE_TOO_MANY_IMAGES`、`LANGUAGE_IMAGE_UNREADABLE` 等，区分可重试与不可重试错误，失败及时触发业务侧积分退还。
- **素材安全与防 SSRF**：校验用户上传文件格式、分辨率与大小；切勿将用户输入的任意内网/非白名单 URL 直接交给服务端下载或透传。
- **18+ 与地区合规**：主站及 NSFW 模型面向成年人，接入方需在业务侧落实 18+ 年龄确认及目标市场的支付、内容与分发合规。
