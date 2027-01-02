# Claude Code VS Code 扩展接入中转 API：settings.json 配置与重启验证

在 VS Code 里用 Claude Code 扩展时，配置入口和命令行版不完全一样。本篇把中转地址写进 settings.json，重启后验证是否生效。

## 一、准备
- VS Code 已装 Claude Code 扩展。
- 在 [llai.pro](https://llai.pro) 创建 API Key，确认控制台模型列表里有你要用的 Claude 模型。

## 二、写 settings.json
打开 VS Code 设置 JSON（命令面板搜 Open User Settings JSON），加入：
```json
{
  "claudeCode.environmentVariables": [
    { "name": "ANTHROPIC_BASE_URL", "value": "https://llai.pro" },
    { "name": "ANTHROPIC_AUTH_TOKEN", "value": "sk-你的密钥" }
  ]
}
```
注意 ANTHROPIC_BASE_URL 填到域名即可，不要加 `/v1`，这和 OpenAI 兼容接口的填法不同，填错会 404。

## 三、重启验证
保存后完全退出 VS Code 再重开（只关窗口不够，扩展进程可能还留着旧变量）。打开 Claude Code 面板发一句简单问题，能回复即生效；再到 llai.pro 控制台看用量记录，有新增调用说明请求确实走了中转。

## 四、常见坑
- 改完不重启：旧进程继续用旧地址。
- 把 AUTH_TOKEN 和 API_KEY 两个变量混填：中转场景用 AUTH_TOKEN 即可。
- 密钥带了空格或换行：从控制台复制时注意首尾。

---
> 本文示例服务：[来啦AI(llai.pro)](https://llai.pro) —— 注册赠测试额度，加入 QQ 群 13909619 送 3 刀，起充 1 元，邀请返佣 10%，倍率 0.05 起。Base URL：`https://llai.pro/v1`。
