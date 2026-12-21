# Roadmap

> 项目规划与近期进展。本仓库是 **123vips.com（Vipeak AI）** 18+ AI 视频、图像与角色生成 API 的公开开发者对接资料库。

## 已完成里程碑（2026-12）

- [x] **公开实时 API 文档上线**：`https://123vips.com/docs/api.md`、`https://123vips.com/docs/api.json` 与机器可读模型目录 `https://123vips.com/api/models`
- [x] **多条主力视频模型线文档化**：Seedance 2.6（最高 4K）、Seedance 2.5 NSFW / Flash / Vega、Seedance 2.0 V3、Wan W3.0 / Pro / Prime / VSR-Prime（含文档输入）与 Wan 3.0 Vega、MAGI 2.0
- [x] **图像与语言模型线补全**：Seedream 5.5、GPT Image 2、Seedream 5.0 Pro、Qwen Image 3.0、Z-Image Spicy Pro、Qwen Image Edit Spicy、DeepSeek V4.1 Flash NSFW
- [x] **官方 Python SDK 与 MCP Server 发布**：`pip install vipeak-api`（[vipeak/vipeak-api](https://github.com/vipeak/vipeak-api)）及 `vipeak-mcp`
- [x] **余额与对账接口文档化**：`GET /api/v3/account/balance` 与 One API / New API 兼容消费流水 `GET /api/log/self`
- [x] **中英双语文档与模型参数速查表**：新增 [README_EN.md](./README_EN.md) 与 [MODELS.md](./MODELS.md)，并更新 [API_INTEGRATION.md](./API_INTEGRATION.md) 与 [llms.txt](./llms.txt)

## 近期计划

- [ ] **Seedance 3.0 NSFW** 正式上线后，第一时间同步模型详情、端点与参数示例
- [ ] 补充 TypeScript / Node.js 接入示例与 Webhook 回调签名验签示例
- [ ] 补充多步骤工作流模板（参考图生成 → 首尾帧视频 → 音频/字幕后处理）
- [ ] 持续扩充开发者排查 FAQ 与常见错误码速查表

## 长期方向

- [ ] 保持中英双语文档与主站 `/docs/api.md`、`/api/models` 的持续同步
- [ ] 扩展 MCP Server 工具集与更多 AI Agent 框架集成示例
- [ ] 跟进平台新模型上线，及时更新能力矩阵、检索关键词与选型指南

## 说明

- 本仓库不含主站源代码、用户数据、生产密钥或部署配置，只做产品介绍与开发者对接资料整理。
- 实际可调用模型、参数、计费与接口路径，请始终以主站实时文档 <https://123vips.com/docs/api.md> 及 <https://123vips.com/api/models> 为准。
