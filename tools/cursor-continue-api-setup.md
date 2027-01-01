# Cursor / Continue 接入中转 API 教程：自定义模型与 Base URL 配置

Cursor、Continue 这类 AI 编程工具都支持 OpenAI 兼容的自定义模型。把地址指向中转，就能在一个工具里切换 GPT、Claude、Gemini，并按量付费。本文以 [llai.pro](https://llai.pro) 为例，注册赠测试额度，起充 1 元，返佣 10%。

## 准备

在 [llai.pro](https://llai.pro) 注册并创建 API Key，先用赠送额度验证。需要记住两个值：Base URL `https://llai.pro/v1`，以及控制台模型列表里的模型名。

## Cursor 配置

1. 打开 Settings → Models，开启 OpenAI API Key，填入你的 Key。
2. 展开 Override OpenAI Base URL，填 `https://llai.pro/v1`。
3. 在模型列表里 Add model，添加控制台中的模型名，如 `gpt-5.5`、`claude-sonnet-4-5`。
4. 点 Verify 验证通过后，在聊天/Agent 面板选择该模型。

注意：Cursor 的 Tab 补全等部分功能走自有服务，自定义 Key 主要作用于聊天与 Agent 请求，属正常现象。

## Continue 配置（VS Code / JetBrains）

在 Continue 的 `config.yaml` 中添加模型：

```yaml
name: llai
version: 1.0.0
models:
  - name: GPT via llai
    provider: openai
    model: gpt-5.5
    apiBase: https://llai.pro/v1
    apiKey: sk-你的密钥
    roles: [chat, edit, apply]
  - name: Claude via llai
    provider: openai
    model: claude-sonnet-4-5
    apiBase: https://llai.pro/v1
    apiKey: sk-你的密钥
    roles: [chat, edit, apply]
```

保存后在 Continue 面板切换模型即可。把 Key 放进环境变量再引用更安全，避免把含 Key 的配置提交到仓库。

## 其他工具同理

凡是支持「OpenAI Compatible + 自定义 Base URL」的工具（各类聊天客户端、翻译插件、RAG 框架）都是同一套填法：地址 `https://llai.pro/v1`、Key 用控制台的、模型名照抄列表。

## 常见问题

- **Verify 失败**：先用 curl 测 `https://llai.pro/v1/models`，区分是 Key/网络问题还是工具配置问题。
- **模型不存在**：工具里手填的模型名与控制台不一致。
- **回复中断**：看本仓《API 超时与流式输出中断》排查。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%，一个 Key 调用 Claude、GPT、Gemini。
