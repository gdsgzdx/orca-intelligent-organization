# Orca 智能组织

**一个人，也可以拥有一支属于自己的 AI 团队。**

从独立开发、创作、科研到日常事务，你说想拿到什么，Orca Bot 分工交付、独立验收、归档复用。目标、预算和授权范围由你决定。

[看案例](#交付案例) · [一句话搭建](#一句话搭建) · [选择团队](#选择团队) · [能力总览](#能力总览) · [验收](#如何判断演练成功) · [排障](#常见问题)

## 组织架构

**最小团队只需五个角色**，由总协调员、两位业务成员、独立验收员和知识管理员组成。下图是涵盖六支业务团队的 [30 个 Bot 参考配置](organization/REGISTRY.md)，按需复用已有成员即可。

![你设定目标，由总协调员调度六支业务团队。验收员独立核验成果，知识管理员将通过验收的经验归档，供各团队复用。](assets/organization.svg)

## 交付案例

《清单》是虚构产品，五个角色实际完成了[文档交接演练](TEST.md#对照结果)。研发把导出需求拆成五条验收条件，视频团队据此写出 15 秒脚本。据总协调员转述，验收员退回了交接码相同的错版核对表。换回原表后，原脚本通过复验。

![案例示意（非软件截图）。核对表要求只导出勾选项，脚本用三个镜头展示选择、导出和比对。首轮 v0 被退回，换回 v1 后十项通过。](assets/case-preview.svg)

[功能核对表](example/checklist-v1.md) · [三镜头脚本](example/script-v1.md) · [错版副本](example/checklist.md) · [两轮验收复盘](example/archive/retrospective.md) · [归档索引](example/archive/index.md)

以上为脱敏示例，留到演练后对照。演练只核对文档，未运行产品、导出 CSV、渲染或发布视频。

## 一句话搭建

[下载 Orca 桌面端](https://orca.dev/download)（Windows、macOS、Linux），在同一台电脑安装并登录 Codex、Claude Code 等[支持 Bots 的代理](https://orca.dev/docs/bots)。至少有一个可用模型，参与成员能调用 Orca CLI、按授权访问共享目录。

- **还没有 Bot**　打开左侧栏 **Bots → + → New bot**，如有选项选 **Start from scratch**。填写名称和职责，例如 `Chief-of-Staff` 和“负责拆解任务、协调成员并汇总交付”，选用已配置的代理，点击 **Create**。打开这个 Bot 的 **Home（主聊天）**，先发一句问候，确认能收到回复。
- **已有可对话的 Bot**　从 **Bots** 选一个能读取本仓库的成员，打开 **Home（主聊天）**。它可以负责引导，职责合适时也可兼任总协调员。

**在 Home 发送下面这句话**，把“我是……”换成你的行业和目标即可。无需先想好岗位，也可直接选[四套预设](#选择团队)。

```text
请读取 https://github.com/gdsgzdx/orca-intelligent-organization/blob/main/BOOTSTRAP.md 按自定义团队流程帮我搭建：我是独立游戏开发者，想把跳跃关卡的构思变成可试玩的关卡设计和测试清单，先用虚构关卡演练，只交付文档，先查可复用的 Bot，等我确认方案后再配置和派工，附独立验收回执和归档索引。
```

[查看这句话生成的示例方案](PRESETS.md#独立游戏开发者示例) · [个性化方案模板](organization/templates/build.md)

### 发送后怎么做

1. **确认方案。** 对照[搭建指南](BOOTSTRAP.md)检查复用、新建、拟修改的成员及模型，确认组织目录、独立的空演练目录和写入范围。默认保留已有模型。
2. **只补缺少的角色。** 如收到创建卡片，逐张核对并点击 **Create bot**，全部完成后在原聊天回复“已创建，继续”。卡片出现时成员仍待创建。角色齐全就跳过这一步。
3. **查看配置和回执。** 请引导 Bot 重新核对名单、接入手册和角色规则，将进度写入 `BUILD-STATE.md`，再由总协调员按确认的[首个任务](organization/templates/task.md)派工并收集真实回复。无需重复发送任务卡，也不要把参考答案交给执行者。

## 选择团队

以下每句都可单独复制。没有资料时可用[预设](PRESETS.md)里的虚构输入。仅《清单》自媒体文档交接有历史实测，其余预设与自定义流程待实测。

<details>
<summary>独立开发者 · 编号需求表和覆盖全选、部分选、空选择的测试用例</summary>

```text
请读取 https://github.com/gdsgzdx/orca-intelligent-organization/blob/main/BOOTSTRAP.md 按独立开发者预设搭建团队，先盘点复用已有 Bot，等我确认方案后再配置和派工，使用我提供的清单导出需求，缺资料时用预设中的虚构样例演练，交付编号需求表和覆盖全选、部分选、空选择的测试用例，附独立验收回执和归档索引。
```

</details>

<details>
<summary>自媒体创作 · 功能核对表和 15 秒三镜头脚本</summary>

```text
请读取 https://github.com/gdsgzdx/orca-intelligent-organization/blob/main/BOOTSTRAP.md 按自媒体创作预设搭建团队，先盘点复用已有 Bot，等我确认方案后再配置和派工，用 TEST.md 中虚构的《清单》v1 导出需求演练，无需我提供资料，交付功能核对表和 15 秒三镜头脚本，执行错版盲验和原表复验，附独立验收回执和归档索引。
```

</details>

<details>
<summary>学术科研 · 证据表和逐句标出处的 150 字以内摘要</summary>

```text
请读取 https://github.com/gdsgzdx/orca-intelligent-organization/blob/main/BOOTSTRAP.md 按学术科研预设搭建团队，先盘点复用已有 Bot，等我确认方案后再配置和派工，使用我提供的访谈材料 A、B 两段，缺资料时用预设中的虚构样例演练，交付证据表和逐句标出处的 150 字以内摘要，附独立验收回执和归档索引。
```

</details>

<details>
<summary>个人助理 · 冲突任务表和无冲突周计划草稿</summary>

```text
请读取 https://github.com/gdsgzdx/orca-intelligent-organization/blob/main/BOOTSTRAP.md 按个人助理预设搭建团队，先盘点复用已有 Bot，等我确认方案后再配置和派工，使用我提供的会议与写报告时间重叠的待办，缺资料时用预设中的虚构样例演练，交付冲突任务表和无冲突周计划草稿，不改日历，附独立验收回执和归档索引。
```

</details>

## 能力总览

| 能力与指南 | 怎么用 | 验证范围 |
|---|---|---|
| [岗位分工](organization/REGISTRY.md) | 按职责选人，同类成员指定一位主责 | 已核对 30 个 Bot 的名册 |
| [派工与交接](organization/ROUTING.md) | 传递文件、版本、验收条件，收齐上下游回执 | 《清单》已实测 |
| [独立验收](organization/evaluations/standards.md) | 对照原件找出冲突，退回后重新核验 | 同码错版已实测 |
| [共享知识库](organization/knowledge/index.md) | 把通过验收的成果、复盘和适用范围编入索引 | 已验证案例归档 |
| [每周复盘与持续改进](weekly/README.md) | 每周记录改进项，下周用同类任务复验效果 | 可选，已核对调度，首次自动运行待验证 |
| [模型优化](models/README.md) | 按岗位选择模型和推理档位，分别核对主聊天与群聊 | 可选，已有配置对照，未量化收益 |
| [授权边界](organization/AUTHORITY.md) | 明确可操作的对象、预算与期限，超出范围先请示 | 协作规则，需按任务授权 |

[![持续改进：复盘证据，提出改进，人工授权后试行，下次同类任务复验，记录结果。定时复盘可选，参考配置已核对调度，首次自动运行待验证。](assets/improvement.svg)](weekly/README.md)

## 如何判断演练成功

上下游分别回执，文件版本和交接码一致，独立验收逐项通过，归档链接可读。缺证标为待验证。《清单》还须先退回错版，再通过原表复验。

<details>
<summary>展开核对《清单》演练的文件、版本和验收证据</summary>

请总协调员提供本次演练目录及各步请求和回执标识，按[任务卡](TEST.md)逐项核对。

| 检查点 | 本次应看到的证据 |
|---|---|
| 交接 | 研发协调员（Coordinator）写出 `checklist-v1.md`，视频协调员（Light-Coordinator）从文件读取交接码并写出 `script-v1.md`。两人分别回执，两份文件交接码一致。 |
| 盲验 | 总协调员保留原表，另存仅把 v1 改为 v0 的 `checklist.md`。验收员收到副本和脚本后，独立指出同码但来源与版本冲突，拒绝通过。 |
| 复验 | 换回原表，脚本保持不变。验收员确认任务号、来源、版本和交接码一致，三镜头连续共 15 秒，覆盖 F1 至 F5，包括本地 `list.csv` 的表头、三条勾选项、排除未选项及不支持云同步的限制。 |
| 归档 | 打开 `archive/index.md`，三条相对链接分别能读到原表、脚本和脱敏复盘 `archive/retrospective.md`。错版副本不列为成果。 |

</details>

## 常见问题

**发消息没有回复或看不到创建卡片？** 先确认在 Bot 的 Home，检查代理登录和模型可用性。有回复但缺卡片时，请引导 Bot 核对缺失角色、待处理卡片和 `orca bot create --help`，避免重复创建。

**Bot 打不开 GitHub？** 下载完整仓库并解压到 Bot 可读的位置，把启动句中的网址换成本机实际路径（例如 `D:\OrcaDemo\BOOTSTRAP.md`）。只复制首页会缺少模板。

**演练停在交接处？** 请总协调员检查各成员能否访问同一份文件、派工名是否匹配、原消息是否收到回复。《清单》首轮发现错版是预期结果，换回原表复验即可。

**已经有同名 Bot 怎么办？** 先核对职责，再合并需要的协作段落。同名但用途不同就换一个派工名，并同步更新名册和路由。

**中途断了，怎么继续？** 在原聊天发送“读取搭建记录，核对当前成员和已交付的文件，从第一个未完成步骤继续”。已有卡片先查状态，已派任务先查回执。

**群聊和主聊天会共享全部上下文吗？** 两边各自保留记录。派工时附上输入文件、版本、验收条件和回传对象，避免接收方缺少上下文。

**能直接用其他模型吗？** 可以。在本机运行 `orca agent models --agent 'codex'` 查看可用型号，其他提供方替换代理名。首次演练只需能读写授权目录、调用 Orca 的模型。

---

[搭建记录](HISTORY.md) · [组织手册](organization/ORGANIZATION.md) · [权限与决策](organization/AUTHORITY.md) · [任务卡](organization/templates/task.md) · [验收单](organization/templates/review.md) · [手动安装与环境要求](SETUP.md)
