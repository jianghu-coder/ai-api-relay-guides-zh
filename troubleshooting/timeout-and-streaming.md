# API 超时与流式输出中断怎么办：中转接口稳定性排查指南

请求转圈半天没反应、流式输出打到一半断掉，是用中转 API 最常见的两类体验问题。本文给出可操作的排查清单，示例服务为 [llai.pro](https://llai.pro)，注册赠测试额度，起充 1 元，返佣 10%。

## 先分清：连不上、首字慢、还是中途断

```bash
curl -o /dev/null -s -w "connect:%{time_connect} first:%{time_starttransfer} total:%{time_total}\n" https://llai.pro/v1/models -H "Authorization: Bearer sk-你的密钥"
```

- connect 大：网络/DNS 问题，先换网络或关掉失效代理再测。
- first 大、total 正常：模型排队或推理慢，换模型或降推理强度。
- 中途断开：多为本地网络抖动、代理超时或客户端读超时太短。

## 客户端超时设置

长回答与深度推理天然耗时，默认 30~60 秒超时很容易误杀。建议把读超时放宽到 300~600 秒：

```python
client = OpenAI(api_key="sk-你的密钥", base_url="https://llai.pro/v1", timeout=600, max_retries=2)
```

Claude Code 可设置 `API_TIMEOUT_MS=600000`；Codex 长任务同理，避免在工具层先超时。

## 流式输出（stream）要点

- 开 `stream: true` 能显著改善体感：首字到达即开始显示。
- 自建反向代理时务必关闭响应缓冲（如 Nginx `proxy_buffering off`），否则流式会被攒成整包。
- 前端用 SSE 时注意心跳与断线重连；断线后不要自动重发完整请求，避免重复扣费。
- 收到 `[DONE]` 才算正常结束；没有就断开多为网络层问题。

## 降低超时的实用技巧

1. 控制上下文长度：历史消息定期摘要，输入越长首字越慢。
2. 限制 `max_tokens`，别让模型无上限生成。
3. 高峰时段换更快的中档模型，旗舰模型排队更久。
4. 批量任务加并发上限与退避重试，别把自己打进 429 限流。
5. 代理工具里把 llai.pro 设为直连，避免绕远路增加延迟与断流。

## 什么时候该找平台

同一 Key、同一模型连续多次 5xx 或大面积超时，且 curl 自测也复现时，记录请求时间、模型名、状态码联系 [llai.pro](https://llai.pro) 客服；先用赠送额度或小额余额（起充 1 元）在备用模型上验证业务不中断。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%。
