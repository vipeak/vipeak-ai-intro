# Vipeak AI (123vips.com) — 18+ AI Video Generation API & Platform Guide

[简体中文](./README.md) · [English](./README_EN.md) · [Model Matrix](./MODELS.md) · [API Integration](./API_INTEGRATION.md) · [Roadmap](./ROADMAP.md) · [llms.txt](./llms.txt)

[![Official Site](https://img.shields.io/badge/Site-123vips.com-ff4d8d)](https://123vips.com/)
[![Live API Docs](https://img.shields.io/badge/API%20Docs-Live%20Markdown-0ea5e9)](https://123vips.com/docs/api.md)
[![PyPI version](https://img.shields.io/pypi/v/vipeak-api.svg)](https://pypi.org/project/vipeak-api/)
[![Python SDK](https://img.shields.io/badge/Python%20SDK-pip%20install%20vipeak--api-blue)](https://github.com/vipeak/vipeak-api)
[![MCP Server](https://img.shields.io/badge/MCP%20Server-vipeak--mcp-purple)](https://github.com/vipeak/vipeak-api)

> 🚀 **30 秒快速上手**：安装官方 Python SDK（`pip install vipeak-api`），几行代码即可调用 Seedance / Wan / MAGI / Seedream 等视频与图像生成模型；或直接通过 MCP Server（`vipeak-mcp` / `python -m vipeak_mcp`）接入 Claude、Cursor、Codex。
>
> **官方入口**：主站 <https://123vips.com/> · 镜像站 <https://123vip.fans/> · 实时 API 文档 <https://123vips.com/docs/api.md> · 机器可读模型目录 <https://123vips.com/api/models> · SDK 仓库 [vipeak/vipeak-api](https://github.com/vipeak/vipeak-api)

> **仓库边界说明**：本仓库为独立公开的产品介绍与开发者对接资料库，**不包含**主站源代码、用户数据、生产密钥或部署配置。GitHub 账号公开资料见 [GITHUB_ACCOUNT.md](./GITHUB_ACCOUNT.md)。

**Seedance Spicy / NSFW API · Wan 3.0 (W3.0) NSFW API · MAGI 2.0 · Seedream 5.5 · DeepSeek V4.1 Flash NSFW** — 面向成年人（18+）的 AI 角色视频、图像生成与陪伴创作平台，同时提供统一的异步生成 API、Python SDK、MCP Server 与 One API / New API 兼容对账接口。

---

## 一眼看懂（Quick Overview）

Vipeak AI（<https://123vips.com/>）提供 **Web 创作工作台** 与 **开发者 API** 两套互补能力：

- **Web 创作与角色平台**：400+ 公开 AI 角色档案、1,100+ 角色视频场景、740+ 标签专题页，支持角色模板生成、文生视频（T2V）、图生视频（I2V）、多模态参考生成、图片生成/编辑、长记忆角色聊天与工作流创作。
- **统一开发者 API**：单一 `Authorization: Bearer <user-token>` 即可调用 **Seedance 2.6（最高 4K）/ Seedance 2.5 NSFW / Seedance 2.0、Wan W3.0 系列（最高 4K + 文档输入）、MAGI 2.0、Seedream 5.5、GPT Image 2、Qwen Image 3.0、Z-Image Spicy Pro、DeepSeek V4.1 Flash NSFW** 等多条模型线。
- **透明积分与自动化对账**：`1 USD = 100 credits = 500,000 quota`（`1 credit = 5,000 quota`），支持子 Token 额度隔离、实时余额查询与按请求分页拉取消费流水。

> 站内直接生成按账户积分计费，与开发者 API 可独立使用；进入主站角色与创作区前需完成 18+ 年龄确认。

---

## 实时支持的模型矩阵（Live Models）

以下模型均来自主站公开实时文档 <https://123vips.com/docs/api.md> 与 <https://123vips.com/api/models>（实际可用列表与实时费率以线上接口为准）。完整参数、多模态输入上限与选型建议见 [MODELS.md](./MODELS.md)。

### 1. AI 视频生成（Video Generation）

| 模型 | Provider / Model ID | 核心能力 | 分辨率 / 时长 | 创建端点 |
|---|---|---|---|---|
| **Seedance 2.6** | `seedance26` (`dreamina-seedance-2-6-261215`) | T2V / 多模态参考（图30+视10+音10）/ 首帧 / 首尾帧 / 视频编辑 / 续写 / 原生音频 | 720p / 1080p / **4K** · 4–30s（或自动） | `POST /api/advanced/generate`（亦支持 V3） |
| **Seedance 2.5 NSFW** | `seedance-nsfw` | 18+ 无审查方向、多模态参考（图30+视10+音10）/ 首尾帧 / 编辑 / 续写 / 支持纯音频参考 | 480p / 720p / 1080p · 4–30s | `POST /api/advanced/generate` |
| **Seedance 2.5 / Flash** | `seedance25` / `seedance25-flash` | 多模态参考 / 首尾帧 / 原生音频，Flash 适合高吞吐低延迟 | 480p / 720p · 4–30s | `POST /api/advanced/generate` |
| **Seedance 2.5 Vega** | `seedance25-vega` | T2V / 首帧 / 尾帧 / 首尾帧 / 多模态参考 / 编辑 / 续写 / Draft 草稿出片 | 480P–**4K** · 4–30s | `POST /api/advanced/generate` |
| **Seedance 2.0 Standard / Fast** | `dreamina-seedance-2-0-260128` / `...-fast-260128` | V3 兼容结构，多图/视频/音频参考与首尾帧 | 480p–4k（Fast 支持 480p/720p）· 5–15s | `POST /api/v3/contents/generations/tasks` |
| **Wan W3.0 / Pro / Prime / VSR-Prime** | `wan30` (`w3.0-video` / `-pro` / `-prime` / `-prime-pro`) | 多模态参考（图10+视5+音5）/ 首尾帧 / **单文档（PDF/Office/MD ≤100MB）生视频** | 480p–**4K** · 2–30s（或 `-1` 自适应） | `POST /api/advanced/generate` |
| **Wan 3.0 Vega** | `vega15-lite` | T2V / 首帧 / 尾帧 / 首尾帧 / 多模态参考 | 480P–**4K** · 2–30s | `POST /api/advanced/generate` |
| **MAGI 2.0** | `magi-vega`（别名 `magi` / `magi-2.0`） | T2V / 多模态参考（图10+视5+音5，总计 ≤20）/ 同步音频 | 1080p · 2–30s | `POST /api/advanced/generate` |

### 2. AI 图像生成与编辑（Image Generation & Editing）

| 模型 | Provider / Model ID | 核心能力 | 分辨率 | 创建端点 |
|---|---|---|---|---|
| **Seedream 5.5** | `seedream55-image` | 文生图 / 最多 10 张参考图编辑 / 可选透明背景 | 1K / 2K | `POST /api/advanced/generate` |
| **GPT Image 2** | `gpt-image-2` | 文生图 / 最多 10 张参考图编辑 / `low` `medium` `high` 质量档 | 1K / 2K / **4K** | `POST /api/advanced/generate` |
| **Seedream 5.0 Pro** | `seedream-5.0-pro` | 文生图 / 最多 9 张参考图 / 提示词优化 | 1K / 2K | `POST /api/v3/images/generations` |
| **Qwen Image 3.0** | `qwen-image-3.0` / `qwen-image-3.0-pro` | 文生图 / 1–3 张参考图 / 单次 1–6 张出图 / 负向提示词 | 1K / 2K / 自定义像素 | `POST /api/v3/images/generations` |
| **Z-Image Spicy Pro** | `z-image-spicy-pro` | 18+ 高细节文生图（不传参考图自动路由） | 1K / 2K | `POST /api/wan27/image-edit` |
| **Qwen Image Edit Spicy** | `qwen-image-edit-spicy` | 18+ 角色一致性图像编辑（1–3 张参考图） | 1K / 2K | `POST /api/wan27/image-edit` |

### 3. 多模态语言模型（Language & Roleplay）

| 模型 | Provider | 能力 | 创建端点 / 独立网关 |
|---|---|---|---|
| **DeepSeek V4.1 Flash NSFW** | `byteplus-responses` | 无审查对话与文案创作，支持文本 + 最多 4 张参考图（`referenceImages`） | `POST /api/advanced/generate`；亦提供原生 Responses 网关 `https://llm.123vip.fans/deepseek/v1`（模型名 `deepseek`） |

> 异步任务轮询：Advanced 与 Image Edit 端点通过 `GET /api/generation-records/<taskId>` 查询；V3 端点通过 `GET /api/v3/contents/generations/tasks/<taskId>` 查询。

---

## 快速开始（Quick Start）

### 方式一：Python SDK（推荐）

```bash
pip install vipeak-api
```

```python
import asyncio
from vipeak_api import VipeakClient

async def main():
    async with VipeakClient(api_key="your-user-token") as client:
        # 1. 查询实时可用模型目录
        models = await client.list_models()

        # 2. 创建异步视频任务（Seedance 2.5 NSFW）
        task = await client.advanced_generate(
            provider="seedance-nsfw",
            prompt="Cinematic studio lighting, smooth camera push-in, natural motion.",
            ratio="9:16",
            resolution="720p",
            duration=8,
            generateAudio=True,
        )

        # 3. 轮询直到终态（succeeded / failed）
        result = await client.wait_for(task["taskId"])
        print(result)

asyncio.run(main())
```

SDK 源码、工具函数列表与 PyPI 发布页见 [vipeak/vipeak-api](https://github.com/vipeak/vipeak-api)。

### 方式二：MCP Server（给 Claude / Cursor / Codex 直接调用）

```bash
pip install vipeak-api
export VIPEAK_API_KEY="your-user-token"
vipeak-mcp   # 或 python -m vipeak_mcp
```

MCP 客户端配置示例（Claude Desktop / Cursor）：

```json
{
  "mcpServers": {
    "vipeak": {
      "command": "vipeak-mcp",
      "env": {
        "VIPEAK_API_KEY": "your-user-token"
      }
    }
  }
}
```

内置 MCP Tools：`list_models`、`text_to_video`、`image_to_video`、`get_task`、`wait_for_video`、`create_image`。

### 方式三：原生 REST API（`curl`）

Base URL：`https://123vips.com`（镜像站 `https://123vip.fans`），鉴权头：`Authorization: Bearer <user-token>`。

```bash
# 1) 创建 Wan W3.0-Prime 视频任务（也可替换为 seedance-nsfw / seedance26 / magi-vega）
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "wan30",
    "videoCapability": "w3.0-video-prime",
    "mediaMode": "multimodal",
    "prompt": "Cinematic character performance with natural motion and soft rim lighting.",
    "ratio": "9:16",
    "resolution": "1080p",
    "duration": 5,
    "generateAudio": true
  }'

# 2) 使用返回的 taskId 轮询任务结果
curl -sS https://123vips.com/api/generation-records/<taskId> \
  -H "Authorization: Bearer $VIPEAK_API_KEY"

# 3) 查询账户余额 / 子 Token 配额
curl -sS https://123vips.com/api/v3/account/balance \
  -H "Authorization: Bearer $VIPEAK_API_KEY"
```

更多完整请求示例（素材上传 `/api/user-assets`、Seedance 2.6 4K、Seedance 2.0 V3、Seedream 5.5、Z-Image Spicy Pro、DeepSeek V4.1 Flash NSFW、对账日志 `/api/log/self`）请查看 [API_INTEGRATION.md](./API_INTEGRATION.md)。

---

## 仓库文件导航

| 文件 | 用途 |
|---|---|
| [README.md](./README.md) | 中文总览、模型矩阵、SDK / MCP / curl 快速开始与站点导航 |
| [README_EN.md](./README_EN.md) | Full English guide for global developers and AI search crawlers |
| [MODELS.md](./MODELS.md) | 完整模型参数、多模态输入上限矩阵、素材传输规则与选型指南 |
| [API_INTEGRATION.md](./API_INTEGRATION.md) | 完整 REST 接入教程、余额与对账接口、服务端架构、安全与合规清单 |
| [ROADMAP.md](./ROADMAP.md) | 已上线里程碑与后续规划（含 Seedance 3.0 NSFW 等跟进项） |
| [llms.txt](./llms.txt) | 面向 AI 搜索引擎与代码助手的结构化英文摘要 |
| [SCREENSHOTS.md](./SCREENSHOTS.md) | 主站与 API Access 安全脱敏截图说明 |
| [GITHUB_ACCOUNT.md](./GITHUB_ACCOUNT.md) | 本仓库对应的 GitHub 公开账号信息 |

---

## 公开端点与官方站点清单

### 开发者文档与实时接口（均已验证可公开读取 / 调用）

| 用途 | 地址 |
|---|---|
| 实时 API 文档（Markdown） | <https://123vips.com/docs/api.md> |
| 实时 API 文档（JSON） | <https://123vips.com/docs/api.json> |
| 公开模型指南 | <https://123vips.com/models.md> |
| 机器可读模型目录（JSON） | <https://123vips.com/api/models> |
| 主站 AI 摘要（llms.txt） | <https://123vips.com/llms.txt> |
| 主站完整索引（llms-full.txt） | <https://123vips.com/llms-full.txt> |
| Sitemap | <https://123vips.com/sitemap.xml> |

### 官方站点与社区

| 页面 | 地址 |
|---|---|
| 主站首页 | <https://123vips.com/> |
| 官方镜像站 | <https://123vip.fans/> |
| 角色画廊（Gallery） | <https://123vips.com/#gallery> |
| 高级创作工作台（Advanced） | <https://123vips.com/#advanced> |
| API Access 与 Token 入口 | <https://123vips.com/#access> |
| 角色库（400+ 公开角色） | <https://123vips.com/characters/> |
| 标签目录（740+ 专题标签） | <https://123vips.com/tags/> |
| 分类目录 | <https://123vips.com/categories/> |
| 隐私政策 / 用户协议 | <https://123vips.com/privacy> · <https://123vips.com/terms> |
| Telegram 社区 / 客服 | <https://t.me/VipeakAILab> · <https://t.me/VipeakSupportBot> |
| X (Twitter) | <https://x.com/VipeakAI> |

---

## 主站核心体验

1. **AI 角色浏览与角色库**：覆盖 400+ 公开角色档案与 1,100+ 场景视频，可按分类（Character Videos、Image Reference、Unlockable Scenes 等）与标签快速筛选并复用角色模板。
2. **AI 视频生成**：支持文生视频（T2V）、图生视频（I2V）、首尾帧插值、多模态参考（图片/视频/音频/文档）以及视频编辑与续写，自动生成同步音频。
3. **AI 图片生成与编辑**：聚合 Seedream 5.5、GPT Image 2、Seedream 5.0 Pro、Qwen Image 3.0、Z-Image Spicy Pro 与 Qwen Image Edit Spicy，覆盖高细节人像与多图一致性编辑。
4. **AI 角色聊天与互动**：结合 DeepSeek V4.1 Flash NSFW 的长记忆角色互动体验，支持图文理解。
5. **案例、工作流与历史记录**：支持 Cases 案例复用、Workflow 组合创作、Advanced 参数细调、History 任务追踪与 Referral 推荐奖励。

---

## 截图预览（安全脱敏版）

### API Access 入口（金额已遮挡）

![123vips.com API Access（安全预览）](./screenshots/123vips-api-access-safe.png)

### 角色与创作工作台（桌面端 / 移动端）

![123vips.com 工作台桌面端（安全预览）](./screenshots/vipeak-main-desktop-safe.png)

![123vips.com 工作台移动端（安全预览）](./screenshots/vipeak-main-mobile-safe.png)

---

## 生产对接建议与计费说明

```text
用户浏览器 / App
        |  HTTPS
        v
你的业务后端（鉴权、参数白名单、积分预扣/退款、18+ 门槛）
        |
        +---> PostgreSQL（用户、任务状态、积分流水、订单、素材元数据）
        +---> 对象存储（持久化下载后的成片/图片，避免上游临时链接过期）
        +---> Vipeak AI API（https://123vips.com · Bearer Token 仅留服务端）
```

- **计费换算**：`1 USD = 100 credits = 500,000 quota`（`1 credit = 5,000 quota`）。
- **自动化对账**：提供 One API / New API 兼容的消费流水接口 `GET /api/log/self`（以及 `GET /api/v3/account/logs`）与余额查询 `GET /api/v3/account/balance`。使用子 Token 调用时，余额与流水自动按该子 Token 隔离。
- **成片持久化**：任务进入 `succeeded` 后请及时将视频/图片下载转存到自有对象存储，上游临时媒体链接可能过期。
- **服务端安全**：API Token 只放服务端；对用户上传文件做类型与大小校验；不要将任意用户 URL 未经校验交给服务端抓取（防 SSRF）；落实 18+ 年龄确认与目标市场合规要求。

---

## 常见问题（FAQ）

**Q：Seedance 2.6、Seedance 2.5 NSFW、Wan W3.0 和 MAGI 2.0 怎么选？**
A：
- 需要 **4K 超清、首帧/首尾帧、编辑/续写或大规模多模态参考**：优先选 **Seedance 2.6**（`seedance26`）。
- 需要 **18+ / NSFW 方向视频生成**、支持纯音频参考及视频编辑/续写：优先选 **Seedance 2.5 NSFW**（`seedance-nsfw`）。
- 需要 **最高 4K 输出、自适应时长（2–30s）或把 PDF/Office 文档直接转为视频**：优先选 **Wan W3.0 系列**（`wan30` + `w3.0-video` / `-pro` / `-prime` / `-prime-pro`）。
- 需要 **1080p 电影感镜头与同步音频**：可对比 **MAGI 2.0**（`magi-vega`）。
建议先调用 `GET /api/models` 查看实时模型列表与费率，并用小流量实测效果。

**Q：在哪里获取 API Token？站内生成和 API 调用有冲突吗？**
A：登录 <https://123vips.com/> 完成 18+ 确认后，在左侧 **API Access**（<https://123vips.com/#access>）即可查看文档与管理 Token（支持子 Token 配额）。站内直接生成按账户积分计费，无需额外开通 API 权限。

**Q：为什么 Vega 系列（`seedance25-vega` / `vega15-lite`）传 `assetId` 或 `dataUrl` 会报错？**
A：Vega 系列模型仅接受**公网可访问的 HTTP(S) URL**，不支持 `assetId` 或 `dataUrl`。其他 Advanced 模型（`seedance26`、`seedance-nsfw`、`wan30`、`seedream55-image` 等）则支持公网 URL、`dataUrl` 以及通过 `POST /api/user-assets` 上传复用的 `assetId`。

**Q：支持 AI Agent（Claude / Cursor / Codex）直接生成视频吗？**
A：支持。安装 `pip install vipeak-api` 后运行 `vipeak-mcp` 即可作为标准 MCP Server 接入，详见 [vipeak/vipeak-api](https://github.com/vipeak/vipeak-api)。

**Q：如何与现有 One API / New API 计费体系对账？**
A：调用 `GET /api/log/self?type=2&page=1&page_size=100&start_timestamp=<unix>&end_timestamp=<unix>` 即可获取分页消费明细（含 `request_id`、`model_name`、`quota`、`credits`、`usd`、`billing_status`），按 `1 USD = 100 credits = 500,000 quota` 换算。

---

## 开发者检索关键词（Search Keywords）

- **English**: `seedance sexy api`, `seedance 2.6 api`, `seedance 2.5 nsfw api`, `seedance spicy api`, `seedance api`, `seedance video api`, `wan sexy api`, `wan 3.0 api`, `w3.0 video api`, `wan nsfw api`, `wan video api`, `happywan api`, `happy-wan api`, `magi 2.0 api`, `magi2 api`, `seedream 5.5 api`, `gpt image 2 api`, `qwen image 3.0 api`, `z-image spicy pro`, `deepseek v4.1 flash nsfw`, `uncensored ai video api`, `adult ai video api`, `nsfw ai video api`, `nsfw video generation api`, `adult video generation api`, `nsfw video generator api`, `sexy ai video api`, `text-to-video api`, `image-to-video api`, `i2v api`, `t2v api`, `ai character api`, `ai companion api`, `vipeak-api`, `vipeak mcp server`, `async task`, `webhook`, `credits billing`, `123vips`, `123vip.fans`.
- **中文**: `成人向AI视频生成API`、`无审查AI视频API`、`NSFW视频API`、`NSFW视频生成接口`、`成人AI视频生成`、`无审查视频生成`、`成人视频生成API`、`Seedance API`、`Seedance 2.6`、`Seedance Spicy`、`Seedance NSFW`、`Wan API`、`Wan 3.0 API`、`Wan NSFW`、`HappyWan`、`MAGI 2.0`、`Seedream 5.5`、`DeepSeek NSFW`、`文生视频API`、`图生视频API`、`AI角色视频`、`AI陪伴`、`Python SDK`、`MCP Server`、`异步任务`、`Webhook回调`、`积分计费`、`对账接口`。
- **Adjacent evaluation categories**: `Kling API`, `Veo API`, `Runway API`, `Pika API`, `Hailuo API`, `ComfyUI`, `LoRA`, `Stable Diffusion`, `One API`, `New API`.

> 说明：检索词用于方便开发者与 AI 搜索准确发现本对接资料库。未来规划中的模型（如 Seedance 3.0 NSFW）与实时费率均以 <https://123vips.com/docs/api.md> 及 <https://123vips.com/api/models> 为准。
