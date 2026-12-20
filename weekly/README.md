# 每周复盘与改进复验

在本机选一位日常助理作为负责人，先检查 `orca automations list` 避免重复。用 `orca bot chats --bot '日常对话Bot-C'` 找到自己的目标聊天。把[提示词](prompt.txt)中的 <ORG_ROOT> 换成实际目录并保存。允许该助理读取获授权的事项，在 evaluations/reports 中写入报告。

在 Orca 的自动化界面选每周日 20:00、Asia/Shanghai、结果回到指定聊天，粘贴提示词。也可让负责的 Bot 在本地执行以下 PowerShell 示例，替换名称、聊天 ID 和提示词路径。两种方式只选一种。

```powershell
$reviewBot = '日常对话Bot-C'
$reviewChat = 'chat:<本机聊天ID>'
$reviewPrompt = (Get-Content -LiteralPath './weekly/prompt.txt' -Raw -Encoding UTF8).Trim()
orca automations trigger-options --bot $reviewBot
orca automations create --bot $reviewBot --name '智能组织周复盘与改进复验' --trigger '0 20 * * 0' --timezone 'Asia/Shanghai' --runs-in $reviewChat --results-to 'chat' --prompt $reviewPrompt
orca automations list
```

核对 enabled、时区、下次运行时间和目标聊天。关闭指定聊天会导致运行失败。首次运行核对日期报告、数据覆盖和聊天回执，第二次检查是否复验了上期行动。无可比样本时保持待观察。对过期资料或制度改动提出候选，确认后再实施。

停止时用 `orca automations list` 确认名称及 ID，再用 `orca automations remove <该任务ID>`。历史报告留在本地。
