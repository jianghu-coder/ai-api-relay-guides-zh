# Windows 上 Codex 接入中转 API：PowerShell 环境变量与 config.toml 一次配对

Windows 上配 Codex 最容易卡在两处：环境变量只在当前窗口生效、config.toml 路径找错。本篇一次配对，重启终端也不失效。

## 一、准备
- Node.js 18+，`npm install -g @openai/codex` 装好 Codex CLI。
- 在 [llai.pro](https://llai.pro) 注册并在控制台创建 API Key。

## 二、持久化环境变量（PowerShell）
临时写法 `$env:OPENAI_API_KEY="sk-..."` 关窗口就没了。要持久化，用：
```powershell
[Environment]::SetEnvironmentVariable("OPENAI_API_KEY", "sk-你的密钥", "User")
```
执行后**新开一个 PowerShell 窗口**，用 `echo $env:OPENAI_API_KEY` 能看到密钥才算生效。

## 三、config.toml
文件在 `%USERPROFILE%\.codex\config.toml`，没有就新建：
```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"
```
模型名以控制台模型列表为准，照抄不要自己改大小写。

## 四、验证
新窗口里进任意项目目录执行 `codex "用一句话介绍这个项目"`，有正常回复即配通。报 401 先查环境变量是否在新窗口生效；报 404 查 base_url 是否漏了 `/v1`。

---
> 本文示例服务：[来啦AI(llai.pro)](https://llai.pro) —— 注册赠测试额度，加入 QQ 群 13909619 送 3 刀，起充 1 元，邀请返佣 10%，倍率 0.05 起。Base URL：`https://llai.pro/v1`。
