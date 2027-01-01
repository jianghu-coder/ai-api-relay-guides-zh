# API Key 与 Base URL 是什么？新手接入中转 API 必懂的两个概念

第一次用中转 API，几乎所有教程都会让你填两个东西：API Key 和 Base URL。搞懂它们，后面接 Codex、Claude Code、Cursor 都是一通百通。本文以 [llai.pro](https://llai.pro) 为例，注册赠测试额度，起充 1 元，返佣 10%。

## API Key：你的通行证

API Key 是平台发给你的密钥，形如 `sk-xxxxxxxx`，作用是证明「这个请求是我发的、账记在我头上」。在 [llai.pro](https://llai.pro) 注册后到控制台创建，创建时完整显示一次，务必保存好。

安全守则：

- 不要把 Key 写进前端网页或公开的 Git 仓库，爬虫会全网扫描盗刷。
- 放进环境变量或服务端配置文件，并加入 `.gitignore`。
- 怀疑泄露立刻在控制台删除并重建，旧 Key 立即失效。
- 不同项目用不同 Key，方便看消耗与单独停用。

## Base URL：请求发到哪里

Base URL 是接口的根地址。官方 OpenAI 是 `https://api.openai.com/v1`，用中转则换成中转的地址，例如 [llai.pro](https://llai.pro) 的 OpenAI 兼容地址是：

```text
https://llai.pro/v1
```

SDK 会在它后面自动拼 `/chat/completions`、`/models` 等路径。常见填法错误：

- 漏掉 `/v1` → 404。
- 末尾多加斜杠或把完整路径都填上 → 路径重复、404。
- Claude Code 例外：`ANTHROPIC_BASE_URL` 填根域名 `https://llai.pro`，不带 `/v1`。

## 两分钟自测

```bash
curl https://llai.pro/v1/models -H "Authorization: Bearer sk-你的密钥"
```

返回模型列表 = Key 与 Base URL 都正确；401 = Key 有问题；404 = 地址拼错；连不上 = 网络问题。先用这条命令定位，再去改客户端配置，能省大量时间。

## 额度与计费

中转一般按 token 用量扣费，控制台可查每次请求明细。建议先用 [llai.pro](https://llai.pro) 注册赠送的测试额度跑通流程，再小额充值（起充 1 元），并给 Key 设置用量上限防意外消耗。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%。
