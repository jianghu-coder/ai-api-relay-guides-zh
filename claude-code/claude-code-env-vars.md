# Claude Code 环境变量详解：ANTHROPIC_BASE_URL 与 AUTH_TOKEN 怎么填

Claude Code 接中转翻车，八成是环境变量填错。本文把每个变量的作用与正确写法讲清，示例服务为 [llai.pro](https://llai.pro)，注册赠测试额度，起充 1 元，返佣 10%。

## 两个必填变量

```bash
export ANTHROPIC_BASE_URL="https://llai.pro"
export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
```

- `ANTHROPIC_BASE_URL`：接口根地址。填 `https://llai.pro`，**不要**加 `/v1`，Claude Code 会自己拼 `/v1/messages`。
- `ANTHROPIC_AUTH_TOKEN`：在 [llai.pro](https://llai.pro) 控制台创建的 API Key，用 Bearer 方式发送。

与之相对，OpenAI 兼容工具（Codex、Cursor 等）填的是 `https://llai.pro/v1`。同一个服务、两种填法，是最常见的混淆点。

## 可选变量

```bash
export ANTHROPIC_MODEL="claude-sonnet-4-5"
export ANTHROPIC_SMALL_FAST_MODEL="claude-haiku-4-5"
export API_TIMEOUT_MS="600000"
```

- `ANTHROPIC_MODEL`：默认主模型，须在控制台模型列表内。
- `ANTHROPIC_SMALL_FAST_MODEL`：后台小任务用的快速模型，选便宜快的能省额度。
- `API_TIMEOUT_MS`：请求超时（毫秒），长任务频繁超时可适当调大。

## 持久化配置

临时 `export` 只对当前终端有效。长期使用请写入 `~/.zshrc` / `~/.bashrc`，或写进 `~/.claude/settings.json` 的 `env` 字段：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://llai.pro",
    "ANTHROPIC_AUTH_TOKEN": "sk-你的密钥"
  }
}
```

Windows 用户在「系统属性 → 环境变量」里新建同名变量，保存后重开终端。

## 验证与排错

```bash
echo $ANTHROPIC_BASE_URL
curl https://llai.pro/v1/models -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN"
```

变量为空说明没加载成功；curl 返回模型列表说明密钥有效，问题出在客户端配置。密钥不要提交到 Git 仓库，泄露后立即在控制台删除重建。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%。
