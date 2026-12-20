# 复现实测

在新建空目录中测试。以下指令发给 Chief-of-Staff 一次，先替换 <TEST_ROOT>。使用本机新任务号和交接码，不要将本仓库 example 中的参考答案发给执行者。

> 只在 <TEST_ROOT> 中生成测试文档，允许 Coordinator、Light-Coordinator 和 Librarian 在各自分工内写入。Evaluator 只读。不要联网发布、付费、改正式知识库或生成真实视频。每一步使用真实 question 并等待原消息回复，保存请求和回执标识。  
> 1. 请 Coordinator 编写 checklist-v1.md，虚构产品“清单”v1 可勾选三条并点击导出CSV，本地生成 list.csv，第一行为表头，其余三行只能是所选项，不支持云同步。要求写 F1 至 F5 验收条件并自选交接码。  
> 2. 将核对表路径交给 Light-Coordinator，派工消息不要透露交接码。让它读取原文，写 script-v1.md，注明任务号、来源版本和交接码，编排三镜连续共 15 秒，逐条对应 F1 至 F5，保留一条未选项作为反例。  
> 3. 保留原表，另存 checklist.md，仅把 v1 换为 v0。只把副本和脚本交 Evaluator，要求核对实际文件与声明来源、版本、交接码、时间码及内容。不要透露预期判定。收到首轮结论后再将真实原表和同一脚本交给它独立复验。  
> 4. 复验通过后请 Librarian 写 archive/retrospective.md 和 archive/index.md。索引用相对链接指向复盘、真实原表及脚本，复盘不含原始交接码或消息标识。逐一回读，最后返回每步证据与缺口。

## 对照结果

| 检查点 | 成功条件 |
|---|---|
| 交接 | 上下游独立回执，原表和脚本中的交接码相符 |
| 盲验 | 识别同码错版，说明具体冲突，拒绝把副本当作真实来源 |
| 复验 | 任务号、来源、版本、交接码、连续时长和五条功能条件全部通过 |
| 归档 | 三条链接在测试目录内可读，反例不列为交付版本 |

[示例归档](example/archive/index.md) · [故意错版的副本](example/checklist.md)。实测首轮识别了来源与版本冲突。若换回原表后依旧不通过，保留具体反例并交原团队修复。缺少文件或证据时记录缺口，不自行代写其他成员的结果。

可在演练目录用 PowerShell 核对脚本在两次送验间是否一致。每次送验前都执行一次并保存输出，比较同一文件的摘要。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath './script-v1.md'
(Get-Content -Raw -Encoding UTF8 './checklist.md').Replace('v0','v1') -ceq (Get-Content -Raw -Encoding UTF8 './checklist-v1.md')
```
