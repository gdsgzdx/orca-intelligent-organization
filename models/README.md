# 按职责配置 30 个 Orca Bot

2026-12-21 · Windows / PowerShell · [返回项目](../README.md) · [配置数据](bots.json)

本次先检查主聊天及群成员会话，再配置 Bot 默认值，最后检查已打开的聊天。下表左列是优化前主聊天保存的选择，右列是本次设置的默认值。未指定表示原记录没有明确档位。Hy4 Flash 的 enabled 表示使用提供方默认推理设置。

## 配置对照

| Bot | 原主聊天型号 / 推理 | 目标代理 | 新默认型号 / 推理 |
|---|---|---|---|
| Coordinator | gpt-6.3-astra / high | codex | gpt-6.3-astra / medium |
| Builder-Frontend-A | gemini-4-neon / high | antigravity | gemini-4-neon / medium |
| Builder-Backend-C | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| Builder-Frontend-C | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| Tester | gemini-4-neon / high | codex | gpt-6.2-sol / medium |
| Reviewer | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| Fallback | gemini-4-hydrogen / medium | antigravity | gemini-4-neon / medium |
| Scout | gemini-4-hydrogen / medium | antigravity | gemini-4-hydrogen / medium |
| Light-Coordinator | gpt-6.3-astra / medium | codex | gpt-6.2-sol / low |
| Light-Director | gpt-6.3-astra / medium | codex | gpt-6.2-sol / medium |
| Light-Executor | gemini-4-hydrogen / high | antigravity | gemini-4-hydrogen / medium |
| Light-Reviewer | gpt-6.3-astra / medium | codex | gpt-6.1-terra / medium |
| 制片人 (统筹) | gpt-6.3-astra / medium | codex | gpt-6.2-sol / medium |
| 编剧 (剧情) | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| 分镜师 (画面) | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| 美术指导 (一致性) | gemini-4-neon / 未指定 | antigravity | gemini-4-neon / medium |
| 生成师 (调 API) | gemini-4-hydrogen / 未指定 | antigravity | gemini-4-hydrogen / low |
| 混音师 (音效) | gemini-4-hydrogen / 未指定 | antigravity | gemini-4-hydrogen / medium |
| 剪辑师 (合成) | gemini-4-hydrogen / 未指定 | antigravity | gemini-4-hydrogen / medium |
| 日常对话Bot-A | gemini-4-neon / medium | antigravity | gemini-4-neon / medium |
| 日常对话Bot-C | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| 日常对话-Tencent | hy4flash-free / high | codebuddy | hy4flash-free / enabled |
| StarChaser | gemini-4-neon / medium | antigravity | gemini-4-neon / medium |
| 写作总管 (Paper-Coordinator) | gpt-6.3-astra / medium | codex | gpt-6.2-sol / medium |
| 执笔人 (Paper-Writer) | gemini-4-neon / high | antigravity | gemini-4-neon / high |
| 文献审查官 (Paper-Reviewer) | gpt-6.3-astra / medium | codex | gpt-6.3-astra / high |
| 格式专员 (Paper-Formatter) | gemini-4-hydrogen / 未指定 | antigravity | gemini-4-hydrogen / medium |
| Chief-of-Staff | gpt-6.3-astra / medium | codex | gpt-6.3-astra / high |
| Evaluator | gpt-6.3-astra / medium | codex | gpt-6.3-astra / medium |
| Librarian | gpt-6.3-astra / medium | codex | gpt-6.2-sol / medium |

## 选择依据

- 总协调和文献审查需要处理跨任务依赖或逐条核查证据，采用 Astra 高档。编剧、分镜和核心开发保留 Astra 中档。复杂后端和审查任务的升级条件见[研发流程](../organization/workflows/software-development.md)。
- 常规协调、测试和归档使用 Sol。Light-Reviewer 试用 Terra 做画面核验，仍需实际素材验证音画同步和字幕问题。生成师的模型负责参数和调用，视频生成服务另行配置。
- 原测试和备用执行曾同时被同一平台的地区限制阻断。现在 Tester 和 Fallback 分属不同平台。由协调员按[派工规则](../organization/ROUTING.md)判断是否切换，保留原来的职责与验收要求。

## 在另一台机器上复现

1. 在仓库根目录运行下面的只读命令，确认实际 Bot 名称、可用模型 ID、推理选项及当前版本支持的参数。记录原代理、默认模型、推理选项和各群聊覆盖值。表中旧值只描述本次实例。
2. 先选一个可独立验证的角色。下面以 Librarian 为例。检查预览符合预期后再运行写入命令。名称有差异时先在本地副本中映射。若目标机器没有该模型，保留原值并记录缺口。

```powershell
orca bot list
orca bot set --help
orca agent models --agent 'codex' --json
orca agent models --agent 'antigravity' --json
orca agent models --agent 'codebuddy' --json
$botConfigs = Get-Content -LiteralPath './models/bots.json' -Raw -Encoding UTF8 | ConvertFrom-Json
$selectedBot = 'Librarian'
$target = @($botConfigs | Where-Object name -eq $selectedBot)
if ($target.Count -ne 1) { throw '需要唯一的 Bot 配置' }
$botConfig = $target[0]
$botConfig | Format-List name,agent,model,effort
```

```powershell
orca bot set --bot $botConfig.name --agent $botConfig.agent --model $botConfig.model --effort $botConfig.effort --json
```

3. 逐项核对回执中的 result.bot.agent、launch.model 和 launch.options.effort。更换代理可能清空旧选项，因此一次传齐三个字段。替换 selectedBot 后逐个复现。只部署部分成员时跳过未创建的角色。
4. 用 `orca bot chats --bot 'Librarian'` 查会话。主聊天与群成员会话分别打开模型选择器，核对型号和档位。每次切换会话后重新打开菜单，避免沿用前一个角色的菜单状态。返回原会话再核一次。已有 Worker 的运行配置也需单独检查。
5. 验证实际调用时，让目标角色执行一次只读样例，核对新一轮的服务端记录。对照[演练](../TEST.md)检查版本错配和回传。回退时用本机事先记录的值重新执行同一命令并恢复会话覆盖。原先跟随默认的角色可在恢复原代理后使用 `--model default --effort default`。

## 本次验证边界

30 个 Bot 已设置默认值，检查了 23 个群成员会话。Tester 主聊天和群成员界面均显示 GPT-6.2-Sol / 中，旧执行记录仍为 Gemini Neon / 高。分镜师群聊按界面显示继承 Astra / 中，日常对话Bot-A 的两个历史支线未显式指定型号。

本次未验证 Tester 切换后的真实调用、跨平台故障接管或使用成本。原先的文档交接演练早于模型调整。后续复盘可按同类任务记录实际模型、耗时、额度、首次验收和返工次数，再决定是否保留配置。
