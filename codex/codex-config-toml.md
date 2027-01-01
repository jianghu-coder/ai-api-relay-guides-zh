# Codex config.toml 配置详解：模型、Provider 与审批策略

Codex 的核心配置都在 `~/.codex/config.toml`。理解这几个字段，就能自由切换官方与中转、控制权限与推理强度。本文以 [llai.pro](https://llai.pro) 中转为例，注册赠测试额度，起充 1 元，返佣 10%。

## 最小可用配置

```toml
model = "gpt-5.5"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"
```

- `model`：默认模型，须与 [llai.pro](https://llai.pro) 控制台模型列表一致。
- `model_provider`：当前使用的 provider 名称，对应下方表名。
- `base_url`：中转地址，固定填 `https://llai.pro/v1`。
- `env_key`：存放 API Key 的环境变量名，密钥本身不要写进配置文件，更不要提交到 Git。
- `wire_api`：接口协议，Codex 走 `responses`。

## 常用进阶字段

```toml
approval_policy = "on-request"
sandbox_mode = "workspace-write"
model_reasoning_effort = "medium"
```

- `approval_policy`：`untrusted` / `on-request` / `never`，决定执行命令前是否询问。
- `sandbox_mode`：`read-only` / `workspace-write` / `danger-full-access`，新手建议 `workspace-write`。
- `model_reasoning_effort`：`low` / `medium` / `high`，越高越慢也越耗额度，日常改代码用 `medium` 足够。

## 多 Provider 切换

可以在同一文件里定义多个 provider，改一行 `model_provider` 即可切换；也可以用 profile 区分工作与个人配置，启动时用 `codex --profile 名称` 指定。

## 改完不生效怎么办

1. 确认改的是用户目录下的 `~/.codex/config.toml`，不是项目里的同名文件。
2. TOML 对引号与方括号敏感，表头写错会导致整份配置被忽略。
3. 重开终端，让新的环境变量与配置重新加载。
4. 用 `curl https://llai.pro/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"` 先验证密钥。

---

> 示例服务：[llai.pro](https://llai.pro) —— 注册赠测试额度，起充 1 元，返佣 10%，一个 Key 调用 Claude、GPT、Gemini。
