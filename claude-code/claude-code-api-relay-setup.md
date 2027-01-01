# Claude Code 接入中转 API 教程：国内直连配置全流程

Claude Code 官方订阅对国内用户门槛较高：账号、支付、网络都要折腾。用兼容 Anthropic 接口的中转服务，只需改两个环境变量即可直连。本文以 [llai.pro（来啦 API）](https://llai.pro) 为例，注册赠测试额度，起充 1 元，返佣 10%。

## 一、安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

需要 Node.js 18 或更高版本。

## 二、在 llai.pro 创建 API Key

打开 [llai.pro](https://llai.pro) 注册登录，在控制台创建 API Key 并复制保存。先用赠送的测试额度验证，再决定是否充值，起充只要 1 元。

## 三、设置环境变量

macOS / Linux（写入 `~/.zshrc` 或 `~/.bashrc` 后重开终端）：

```bash
export ANTHROPIC_BASE_URL="https://llai.pro"
export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
```

Windows PowerShell：

```powershell
$env:ANTHROPIC_BASE_URL="https://llai.pro"
$env:ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
```

注意：Claude Code 的 `ANTHROPIC_BASE_URL` 填域名根地址 `https://llai.pro`，不要加 `/v1`，客户端会自动拼接接口路径；这与 OpenAI 兼容接口填 `https://llai.pro/v1` 不同，别混淆。

## 四、启动验证

```bash
cd 你的项目目录
claude
```

进入交互界面后随便问一句，能正常回复即接入成功。用 `/model` 可以查看和切换当前模型，模型名以 [llai.pro](https://llai.pro) 控制台列表为准。

## 五、常见问题

- **提示登录官方账号**：环境变量没生效，确认变量名拼写并重开终端。
- **401**：`ANTHROPIC_AUTH_TOKEN` 与控制台密钥不一致。
- **404**：多半是 `ANTHROPIC_BASE_URL` 多加了 `/v1`。
- **回复很慢**：换一个模型或检查本地网络，流式输出中断见排错分类。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%，一个 Key 调用 Claude、GPT、Gemini。
