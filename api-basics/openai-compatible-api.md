# OpenAI 兼容接口是什么？换 Base URL 就能切换 GPT / Claude / Gemini

你会在几乎所有 AI 工具的设置里看到「OpenAI Compatible / OpenAI 兼容」这个选项。它意味着：只要服务商提供与 OpenAI 相同的接口格式，你的代码和工具一行不用改，换个地址和 Key 就能用。

## 兼容的到底是什么

核心是这几个接口的请求与返回格式一致：

- `POST /v1/chat/completions`：对话补全，messages 数组进、choices 出。
- `GET /v1/models`：列出可用模型。
- 鉴权统一用请求头 `Authorization: Bearer sk-...`。

因此官方 SDK、LangChain、Cursor、Continue、各类聊天客户端，只要允许自定义 Base URL，就能接中转。

## 以 llai.pro 为例

[llai.pro（来啦 API）](https://llai.pro) 提供 OpenAI 兼容地址 `https://llai.pro/v1`，一个 Key 同时调用 GPT、Claude、Gemini 等多家模型。注册赠测试额度，起充 1 元，返佣 10%。

JavaScript / Node 示例：

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.LLAI_API_KEY,
  baseURL: "https://llai.pro/v1",
});

const resp = await client.chat.completions.create({
  model: "claude-sonnet-4-5",
  messages: [{ role: "user", content: "写一首关于秋天的短诗" }],
  stream: true,
});
for await (const chunk of resp) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

注意模型名虽然是 Claude 的，接口仍是 OpenAI 格式——这正是中转兼容层的价值：换模型只改 `model` 字段。

## 兼容不等于完全一致

- 各家模型对 `temperature`、工具调用（function calling）、图片输入的支持程度不同，以模型本身能力为准。
- 模型名必须照抄服务商控制台列表，写错会报 model not found。
- Anthropic 原生格式（Claude Code 用的 `/v1/messages`）是另一套协议，见本仓 Claude Code 分类。

## 迁移清单

从官方迁到中转只需三步：① 在 [llai.pro](https://llai.pro) 注册并创建 Key；② 把 `base_url` 改为 `https://llai.pro/v1`；③ 把模型名换成控制台列表里的名称。先用赠送额度在测试环境验证，再切生产流量。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%。
