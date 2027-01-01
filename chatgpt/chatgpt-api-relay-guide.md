# ChatGPT 中转 API 使用指南：一个 Key 调用 GPT、Claude、Gemini

想用 ChatGPT 的 API 做开发、接入自己的应用或聊天客户端，官方渠道对国内用户并不友好：注册、绑卡、网络层层受限。中转 API 把这些问题打包解决——注册拿 Key，把 Base URL 换成中转地址即可。本文以 [llai.pro（来啦 API）](https://llai.pro) 为例，注册赠测试额度，起充 1 元，返佣 10%。

## 中转 API 是什么

中转服务在你的请求与官方模型之间转发：你按 OpenAI 兼容格式发请求，中转负责鉴权、路由到 GPT / Claude / Gemini 等模型并返回结果。好处是一个 Key 多模型、国内直连、按量付费、不用绑海外卡。

## 三步开始使用

1. 打开 [llai.pro](https://llai.pro) 注册，领取测试额度，在控制台创建 API Key。
2. 把代码里的 Base URL 改为 `https://llai.pro/v1`，API Key 换成控制台的 Key。
3. 模型名从控制台列表里选，如 `gpt-5.5`、`claude-sonnet-4-5`、`gemini-2.5-pro`。

## Python 示例

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-你的密钥",
    base_url="https://llai.pro/v1",
)

resp = client.chat.completions.create(
    model="gpt-5.5",
    messages=[{"role": "user", "content": "你好，介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

## curl 示例

```bash
curl https://llai.pro/v1/chat/completions \
  -H "Authorization: Bearer sk-你的密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-5.5","messages":[{"role":"user","content":"你好"}]}'
```

## 选模型与省钱技巧

- 日常问答、写代码：中档模型足够，速度与价格均衡。
- 复杂推理、长文档：再上旗舰模型。
- 批量小任务：用 mini / haiku 级别小模型，成本差数倍。
- 先用测试额度跑通，再小额充值（起充 1 元）观察消耗，邀请好友还有 10% 返佣。

## 注意事项

密钥只放在服务端环境变量里，不要写进前端代码或提交到公开仓库；出现 401 / 429 等报错时，先看本仓排错分类。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%。
