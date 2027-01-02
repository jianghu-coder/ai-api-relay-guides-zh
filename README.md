# AI API 中转中文教程：Codex、Claude Code、ChatGPT 中转接入与排错

面向国内开发者的 AI API 中转分类教程，覆盖 Codex、Claude Code、ChatGPT 及常见工具的接入、配置与排错。

示例服务为 [llai.pro（来啦 API）](https://llai.pro)：GPT、Claude 多模型 API 中转，**注册赠测试额度，加入 QQ 群 13909619 送 3 刀，起充 1 元，邀请返佣 10%，倍率 0.05 起**。OpenAI 兼容 Base URL 为 `https://llai.pro/v1`。

## 快速开始

1. 打开 [llai.pro](https://llai.pro) 注册，领取测试额度。
2. 在控制台创建 API Key。
3. 按下面对应工具的教程填入 Base URL 与 Key，跑通后再小额充值。

## 分类目录

### Codex

- [Codex 接入中转 API 教程：用 llai.pro 配置 Base URL 与 API Key](codex/codex-api-relay-setup.md)
- [Codex config.toml 配置详解：模型、Provider 与审批策略](codex/codex-config-toml.md)
- [Windows 上 Codex 接入中转 API：PowerShell 环境变量与 config.toml 一次配对](codex/windows-codex-api-relay-config.md)
- [Codex 报 model_not_found 怎么办：模型名、分组权限与 Base URL 排查顺序](codex/codex-model-not-found-fix.md)

### Claude Code

- [Claude Code 接入中转 API 教程：国内直连配置全流程](claude-code/claude-code-api-relay-setup.md)
- [Claude Code 环境变量详解：ANTHROPIC_BASE_URL 与 AUTH_TOKEN 怎么填](claude-code/claude-code-env-vars.md)
- [Claude Code VS Code 扩展接入中转 API：settings.json 配置与重启验证](claude-code/claude-code-vscode-extension-api.md)
- [Claude Code 上下文太长费用涨得快：/compact、/clear 与会话拆分实操](claude-code/claude-code-context-compact-cost.md)

### ChatGPT 中转

- [ChatGPT 中转 API 使用指南：一个 Key 调用 GPT、Claude、Gemini](chatgpt/chatgpt-api-relay-guide.md)
- [ChatGPT Plus 和中转 API 有什么区别：网页订阅与按量调用怎么选](chatgpt/chatgpt-api-relay-vs-plus.md)
- [GPT API 费用怎么估算：输入输出 Token、缓存与倍率换算方法](chatgpt/gpt-api-cost-estimate.md)

### API 基础

- [API Key 与 Base URL 是什么？新手接入中转 API 必懂的两个概念](api-basics/api-key-and-base-url.md)
- [OpenAI 兼容接口是什么？换 Base URL 就能切换 GPT / Claude / Gemini](api-basics/openai-compatible-api.md)
- [API Key 泄露怎么办：轮换、限额、环境变量与 Git 提交前检查清单](api-basics/api-key-security.md)
- [流式输出 stream=true 是什么：SSE 分块、首字延迟与中断重试](api-basics/streaming-sse-explained.md)

### 排错

- [API 报错排错大全：401 / 403 / 404 / 429 / 500 分别是什么意思](troubleshooting/api-errors-401-403-429.md)
- [API 超时与流式输出中断怎么办：中转接口稳定性排查指南](troubleshooting/timeout-and-streaming.md)
- [API 报 429 Too Many Requests：限流、并发、重试退避与额度排查](troubleshooting/429-rate-limit-fix.md)

### 工具

- [Cursor / Continue 接入中转 API 教程：自定义模型与 Base URL 配置](tools/cursor-continue-api-setup.md)
- [Cherry Studio 接入中转 API：添加自定义 Provider、拉取模型与连通测试](tools/cherry-studio-api-relay-config.md)

## 关键词

Codex 中转、Claude Code 中转、ChatGPT 中转 API、OpenAI 兼容接口、API Key、Base URL、国内直连、AI 编程工具配置、API 排错。

## 说明

本仓教程持续更新。文中价格与活动（注册赠测试额度，加入 QQ 群 13909619 送 3 刀、起充 1 元、返佣 10%）以 [llai.pro](https://llai.pro) 官网实时信息为准；请勿把 API Key 提交到公开仓库。
