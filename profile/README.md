# AnBoWork

**桌面 AI 工作台 —— 统一承载原厂 AI 订阅、按量 API 中转、独立会话与固定网络出口**

AnBoWork 面向开发者与高频 AI 使用者提供跨平台桌面客户端（支持 Windows、macOS Apple Silicon 与 Intel、Linux deb 与 AppImage），将聊天对话、代码编程、定时任务、原厂订阅包与独立网络环境整合在同一工作台内，免自备账号、免配本地代理即可直连使用。

## 核心能力与方案

- **AI 订阅包**：内置原厂订阅额度（如 Codex 订阅包，更多模型持续扩展），按日/周额度透明统计，用完即暂停，不误扣账户余额。
- **AI 加速**：为每个会话提供固定住宅 IP 出口与网络环境保持一致能力，支持断线拦截发送，保证连接期间出口状态稳定可核对。
- **按量 API 中转**：支持 OpenAI / Claude / Gemini 等主流模型按需按量调用，与订阅包、加速服务灵活配合。
- **独立会话工作台**：集对话、代码辅助与定时任务于一体，会话环境相互独立，本地工作数据留存在用户电脑。

## 开源工具

- [`ai-api-check`](https://github.com/anbowork/ai-api-check)（npm: [`@anbowork/ai-api-check`](https://www.npmjs.com/package/@anbowork/ai-api-check)）：零外部依赖 Node.js 命令行诊断工具，运行 `npx @anbowork/ai-api-check` 一键检查系统代理与终端同步状态、Claude/Codex 本地配置冲突，以及直连 / HTTP CONNECT / 原生 SOCKS5 到 Anthropic / OpenAI / Gemini 的分段握手延迟，并生成可复制的修复命令与脱敏 Markdown 报告（[中文说明](https://github.com/anbowork/ai-api-check/blob/main/README.zh.md)）。

## 官方入口与场景页

- 官网首页：[https://www.anbowork.com/zh](https://www.anbowork.com/zh)
- 下载客户端：[https://www.anbowork.com/zh/download](https://www.anbowork.com/zh/download)
- 套餐与价格：[https://www.anbowork.com/zh/packages](https://www.anbowork.com/zh/packages)
- AI 加速说明：[https://www.anbowork.com/zh/ai-acceleration](https://www.anbowork.com/zh/ai-acceleration)
- 支持模型目录：[https://www.anbowork.com/zh/models](https://www.anbowork.com/zh/models)
- 使用文档：[https://www.anbowork.com/zh/docs](https://www.anbowork.com/zh/docs)
- 常见问题 FAQ：[https://www.anbowork.com/zh/faq](https://www.anbowork.com/zh/faq)
- 在线工具箱：[https://www.anbowork.com/zh/tools](https://www.anbowork.com/zh/tools)
- 资讯中心：[https://www.anbowork.com/zh/news](https://www.anbowork.com/zh/news)
- 专题指南：[https://www.anbowork.com/zh/topics](https://www.anbowork.com/zh/topics)

## 专项场景指南

- Claude Code 桌面图形界面方案：[https://www.anbowork.com/zh/claude-code-gui](https://www.anbowork.com/zh/claude-code-gui)
- Codex API 中转方案：[https://www.anbowork.com/zh/codex-relay](https://www.anbowork.com/zh/codex-relay)
- Claude 固定住宅 IP 出口方案：[https://www.anbowork.com/zh/claude-fixed-ip](https://www.anbowork.com/zh/claude-fixed-ip)

## 技术社区

- DEV Community：[https://dev.to/anbowork](https://dev.to/anbowork)

---

English website: [https://www.anbowork.com](https://www.anbowork.com)
