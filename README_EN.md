# Vipeak AI (123vips.com) — 18+ AI Video Generation API & Developer Guide

[简体中文](./README.md) · [English](./README_EN.md) · [Model Matrix](./MODELS.md) · [API Integration](./API_INTEGRATION.md) · [Roadmap](./ROADMAP.md) · [llms.txt](./llms.txt)

[![Official Site](https://img.shields.io/badge/Site-123vips.com-ff4d8d)](https://123vips.com/)
[![Live API Docs](https://img.shields.io/badge/API%20Docs-Live%20Markdown-0ea5e9)](https://123vips.com/docs/api.md)
[![PyPI version](https://img.shields.io/pypi/v/vipeak-api.svg)](https://pypi.org/project/vipeak-api/)
[![Python SDK](https://img.shields.io/badge/Python%20SDK-pip%20install%20vipeak--api-blue)](https://github.com/vipeak/vipeak-api)
[![MCP Server](https://img.shields.io/badge/MCP%20Server-vipeak--mcp-purple)](https://github.com/vipeak/vipeak-api)

> **Vipeak AI** (<https://123vips.com/> · mirror <https://123vip.fans/>) is an 18+ AI character video, image generation, and companion platform with a unified asynchronous developer API covering **Seedance 2.6 (up to 4K)**, **Seedance 2.5 NSFW / Spicy**, **Wan 3.0 (W3.0 / Pro / Prime / VSR-Prime)**, **MAGI 2.0**, **Seedream 5.5**, **GPT Image 2**, **Qwen Image 3.0**, **Z-Image Spicy Pro**, and **DeepSeek V4.1 Flash NSFW**.

> **Repository scope**: Public product overview and developer integration documentation only. Contains **no** platform source code, user data, credentials, or production deployment configuration.

---

## Quick Start (30 Seconds)

### 1. Python SDK (`pip install vipeak-api`)

```bash
pip install vipeak-api
```

```python
import asyncio
from vipeak_api import VipeakClient

async def main():
    async with VipeakClient(api_key="your-user-token") as client:
        models = await client.list_models()
        resp = await client.advanced_generate(
            provider="seedance-nsfw",
            prompt="Cinematic studio lighting, smooth camera push-in, natural motion.",
            ratio="9:16",
            resolution="720p",
            duration=8,
            generateAudio=True,
        )
        result = await client.wait_for(resp["taskId"])
        print(result)

asyncio.run(main())
```

Official SDK & MCP repository: [vipeak/vipeak-api](https://github.com/vipeak/vipeak-api) · PyPI: [vipeak-api](https://pypi.org/project/vipeak-api/)

### 2. MCP Server (Claude Desktop, Cursor, Codex)

```bash
pip install vipeak-api
export VIPEAK_API_KEY="your-user-token"
vipeak-mcp
```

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

Available MCP tools: `list_models`, `text_to_video`, `image_to_video`, `get_task`, `wait_for_video`, `create_image`.

### 3. Direct REST API (`curl`)

- **Base URL**: `https://123vips.com` (mirror: `https://123vip.fans`)
- **Auth**: `Authorization: Bearer <user-token>`
- **Canonical live docs**: <https://123vips.com/docs/api.md> · Machine-readable catalog: <https://123vips.com/api/models>

```bash
# Create an async video generation task (Seedance 2.6, up to 4K)
curl -sS -X POST https://123vips.com/api/advanced/generate \
  -H "Authorization: Bearer $VIPEAK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "seedance26",
    "functionMode": "reference",
    "prompt": "Use Image 1 as the subject with cinematic natural motion.",
    "referenceImages": [{"url": "https://example.com/subject.png"}],
    "ratio": "9:16",
    "resolution": "1080p",
    "duration": 8,
    "generateAudio": true
  }'

# Poll until status is "succeeded" or "failed"
curl -sS https://123vips.com/api/generation-records/<taskId> \
  -H "Authorization: Bearer $VIPEAK_API_KEY"
```

---

## Live Supported Models

Synced with <https://123vips.com/docs/api.md> and <https://123vips.com/api/models>. See [MODELS.md](./MODELS.md) for full parameter limits and media input matrices.

### Video Generation

| Model | Provider / Model ID | Modes & Capabilities | Resolution / Duration | Endpoint |
|---|---|---|---|---|
| **Seedance 2.6** | `seedance26` (`dreamina-seedance-2-6-261215`) | T2V, multimodal refs (up to 30 img / 10 vid / 10 audio), first frame, first+last frame, edit, extend, native audio | 720p / 1080p / **4K** · 4–30s or auto | `POST /api/advanced/generate` (also V3) |
| **Seedance 2.5 NSFW** | `seedance-nsfw` | 18+ uncensored video, multimodal refs (30 img / 10 vid / 10 audio), first+last frame, edit, extend, audio-only ref supported | 480p / 720p / 1080p · 4–30s | `POST /api/advanced/generate` |
| **Seedance 2.5 / Flash** | `seedance25` / `seedance25-flash` | Multimodal reference, first+last frame, native audio | 480p / 720p · 4–30s | `POST /api/advanced/generate` |
| **Seedance 2.5 Vega** | `seedance25-vega` | T2V, first/last/first+last frame, multimodal refs, edit, extend, draft-to-final | 480P–**4K** · 4–30s | `POST /api/advanced/generate` |
| **Seedance 2.0 Standard / Fast** | `dreamina-seedance-2-0-260128` / `...-fast-260128` | BytePlus-style V3 schema (`content[]`), multimodal refs & frames | 480p–4k (Fast: 480p/720p) · 5–15s | `POST /api/v3/contents/generations/tasks` |
| **Wan W3.0 / Pro / Prime / VSR-Prime** | `wan30` (`w3.0-video` / `-pro` / `-prime` / `-prime-pro`) | Multimodal refs (10 img / 5 vid / 5 audio), first+last frame, **document-to-video** (PDF/Office/TXT/MD ≤ 100MB) | 480p–**4K** · 2–30s or `-1` adaptive | `POST /api/advanced/generate` |
| **Wan 3.0 Vega** | `vega15-lite` | T2V, first/last/first+last frame, multimodal refs | 480P–**4K** · 2–30s | `POST /api/advanced/generate` |
| **MAGI 2.0** | `magi-vega` (`magi`, `magi-2.0`) | T2V & multimodal reference (up to 10 img / 5 vid / 5 audio), synced audio | 1080p · 2–30s | `POST /api/advanced/generate` |

### Image Generation & Editing

| Model | Provider / Model ID | Modes | Resolution | Endpoint |
|---|---|---|---|---|
| **Seedream 5.5** | `seedream55-image` | Text-to-image & up to 10 reference image edits, optional transparent background | 1K / 2K | `POST /api/advanced/generate` |
| **GPT Image 2** | `gpt-image-2` | Text-to-image & up to 10 reference image edits (`low`/`medium`/`high` quality) | 1K / 2K / **4K** | `POST /api/advanced/generate` |
| **Seedream 5.0 Pro** | `seedream-5.0-pro` | Text-to-image & up to 9 reference images, prompt optimization | 1K / 2K | `POST /api/v3/images/generations` |
| **Qwen Image 3.0** | `qwen-image-3.0` / `qwen-image-3.0-pro` | Text-to-image & 1–3 reference images, 1–6 outputs per request | 1K / 2K / custom | `POST /api/v3/images/generations` |
| **Z-Image Spicy Pro** | `z-image-spicy-pro` | 18+ high-detail text-to-image | 1K / 2K | `POST /api/wan27/image-edit` |
| **Qwen Image Edit Spicy** | `qwen-image-edit-spicy` | 18+ identity-preserving image editing (1–3 input images) | 1K / 2K | `POST /api/wan27/image-edit` |

### Language & Multimodal Chat

| Model | Provider | Capabilities | Endpoint |
|---|---|---|---|
| **DeepSeek V4.1 Flash NSFW** | `byteplus-responses` | Uncensored chat & generation with text + up to 4 reference images (`referenceImages`) | `POST /api/advanced/generate` or Responses relay `https://llm.123vip.fans/deepseek/v1` (model: `deepseek`) |

---

## Core API Endpoints

| Purpose | Method & Path |
|---|---|
| Live API documentation (Markdown / JSON) | `GET /docs/api.md` · `GET /docs/api.json` |
| Machine-readable model catalog | `GET /api/models` |
| Upload reusable media (Advanced) | `POST /api/user-assets` |
| Upload reusable media (V3 BytePlus-compatible) | `POST /?Action=CreateAsset&Version=2024-01-01` |
| Create Advanced generation task | `POST /api/advanced/generate` |
| Create V3 video task (Seedance 2.0 / 2.6) | `POST /api/v3/contents/generations/tasks` |
| Create V3 image task (Seedream 5.0 Pro / Qwen 3.0) | `POST /api/v3/images/generations` |
| Create Spicy image / edit task | `POST /api/wan27/image-edit` |
| Poll Advanced / Image Edit task | `GET /api/generation-records/<taskId>` |
| Poll V3 task | `GET /api/v3/contents/generations/tasks/<taskId>` |
| Query account balance & sub-token quota | `GET /api/v3/account/balance` |
| Paginated consumption logs (One API / New API compatible) | `GET /api/log/self` · `GET /api/v3/account/logs` |

### Billing & Reconciliation

- **Conversion**: `1 USD = 100 credits = 500,000 quota` (`1 credit = 5,000 quota`).
- **Sub-tokens**: When calling with a sub-token, `/api/v3/account/balance` returns `token.remaining` and `/api/log/self` is automatically scoped to that sub-token.
- **Asset persistence**: Download completed videos/images promptly into your own object storage, as upstream temporary links may expire.

---

## Official Links & Community

- **Main Platform**: <https://123vips.com/> (mirror: <https://123vip.fans/>)
- **Character Library (400+ profiles, 1,100+ scenes)**: <https://123vips.com/characters/>
- **Tags & Categories**: <https://123vips.com/tags/> · <https://123vips.com/categories/>
- **Workspace Shortcuts**: [Gallery](https://123vips.com/#gallery) · [Advanced Studio](https://123vips.com/#advanced) · [API Access](https://123vips.com/#access)
- **AI Crawler Index**: <https://123vips.com/llms.txt> · <https://123vips.com/llms-full.txt>
- **Community & Support**: [Telegram Lab](https://t.me/VipeakAILab) · [Telegram Support](https://t.me/VipeakSupportBot) · [X (@VipeakAI)](https://x.com/VipeakAI)
- **Legal**: [Privacy](https://123vips.com/privacy) · [Terms](https://123vips.com/terms)

---

## Developer Search Keywords

`seedance sexy api`, `seedance 2.6 api`, `seedance 2.5 nsfw api`, `seedance spicy api`, `seedance api`, `seedance video api`, `wan sexy api`, `wan 3.0 api`, `w3.0 video api`, `wan nsfw api`, `happywan api`, `magi 2.0 api`, `seedream 5.5 api`, `gpt image 2 api`, `qwen image 3.0 api`, `z-image spicy pro`, `deepseek v4.1 flash nsfw`, `uncensored ai video api`, `nsfw video generation api`, `adult ai video api`, `nsfw image to video api`, `text to video api`, `image to video api`, `ai character api`, `ai companion api`, `vipeak-api`, `vipeak mcp server`, `123vips`, `123vip.fans`.

> Platform content is intended for adults (18+). Live model availability, exact pricing, and terms are always governed by <https://123vips.com/docs/api.md> and <https://123vips.com/api/models>.
