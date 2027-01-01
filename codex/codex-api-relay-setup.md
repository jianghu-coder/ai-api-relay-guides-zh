# Codex 接入中转 API 教程：用 llai.pro 配置 Base URL 与 API Key

想在国内稳定使用 Codex，又不想折腾官方账号与支付，可以把 Codex 的请求转发到兼容 OpenAI 接口的中转服务。本篇以 [llai.pro（来啦 API）](https://llai.pro) 为例，走完从注册到跑通第一条命令的完整流程。注册即赠测试额度，起充 1 元，邀请好友还有 10% 返佣。

## 一、准备工作

- 已安装 Node.js 18 或更高版本（`node -v` 可查看）
- 已安装 Codex CLI：`npm install -g @openai/codex`
- 在 [llai.pro](https://llai.pro) 注册账号，在控制台创建 API Key（形如 `sk-...`，只显示一次，请妥善保存）

## 二、配置环境变量

Codex 通过环境变量读取密钥。macOS / Linux 在终端执行：

```bash
export OPENAI_API_KEY="sk-你的密钥"
```

Windows PowerShell 执行：

```powershell
$env:OPENAI_API_KEY="sk-你的密钥"
```

## 三、配置 config.toml 指向中转

编辑 `~/.codex/config.toml`（Windows 为 `%USERPROFILE%\.codex\config.toml`），写入自定义 provider：

```toml
model = "gpt-5.5"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"
```

要点：`base_url` 填 `https://llai.pro/v1`，不要漏掉 `/v1`，也不要在末尾多加斜杠；`model` 填控制台模型列表里实际可用的模型名。

## 四、验证是否跑通

在任意项目目录执行：

```bash
codex "用一句话介绍这个项目"
```

能正常返回回答，说明接入成功。也可以先用 curl 测连通性：

```bash
curl https://llai.pro/v1/models -H "Authorization: Bearer sk-你的密钥"
```

返回模型列表 JSON 即表示密钥与地址无误。

## 五、常见问题

- **401 Unauthorized**：密钥填错或已删除，重新在控制台复制。
- **404**：多半是 `base_url` 漏了 `/v1`。
- **超时**：检查本地网络与代理设置，确认没有把 llai.pro 走了失效的代理。
- **模型不存在**：模型名与控制台列表不一致，照抄控制台的写法。

更多配置细节见本仓《Codex config.toml 配置详解》，报错排查见《API 报错排错》分类。

---

> 本文示例服务：[llai.pro](https://llai.pro) —— Claude、GPT、Gemini 多模型 API 中转，注册赠测试额度，起充 1 元，返佣 10%。
