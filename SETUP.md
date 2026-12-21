# 从零搭建

如果希望由 Orca Bot 引导操作，复制[首页启动句](README.md#一句话搭建)。自定义岗位先按[方案模板](organization/templates/build.md)确认职责与范围。下文命令以《清单》为例，按方案替换名称、职责、代理和路径。

## 1. 准备目录

从 [Orca 官网](https://orca.dev/download)安装桌面端，按 [Bots 指南](https://orca.dev/docs/bots)安装并登录受支持的代理，在 PowerShell 运行 `orca --version`、`orca bot list`、`orca bot create --help`。核对本机可用的代理和模型。下载本仓库，在已确认的空目录中复制 organization 到一个所有参与者都能访问的独立目录。示例使用 D:\OrcaDemo\organization。将模板中的 <ORG_ROOT> 替换为该目录的绝对路径。其他主机需要自己的目录映射和访问权限。

在 knowledge 下按需建 development、design、video、research、business 五个目录。保留 common 和索引。将 decisions、evaluations/reports 中的实例记录作为参考，部署时移出自己的正式记录区，避免当成本地历史。

## 2. 准备五个角色

如果同名 Bot 已存在，先查看职责，复用合适的成员。可以在 Orca 创建 Bot，也可在已有 Bot 的对话中要求它逐张发起创建卡片。下列命令是给 Orca Bot 会话使用的示例，主人需要在卡片中确认。

```powershell
orca bot create --offer --agent 'codex' --name 'Chief-of-Staff' --purpose '拆解目标并接收各团队回传，负责最终交付。'
orca bot create --offer --agent 'codex' --name 'Coordinator' --purpose '负责研发交付，按需求编制可验证的功能核对表。'
orca bot create --offer --agent 'codex' --name 'Light-Coordinator' --purpose '负责本地轻创作视频，依照上游核对表编排带时间码的脚本。'
orca bot create --offer --agent 'codex' --name 'Evaluator' --purpose '独立逐项验收证据并回传判定。'
orca bot create --offer --agent 'codex' --name 'Librarian' --purpose '验收后整理脱敏复盘和索引，归档后回读。'
```

在各角色设置中核对 SOUL.md，备份已有内容。新建核心角色分别参考[总协调](roles/chief-of-staff/SOUL.md)、[验收员](roles/evaluator/SOUL.md)、[知识管理员](roles/librarian/SOUL.md)。已有成员只合并相关段落，保留原有权限限制。研发和视频成员追加[业务协作段落](roles/team.md)，填写角色职责和实际路径。

## 3. 校准路由

- 对照本机 `orca bot list` 编辑 [REGISTRY.md](organization/REGISTRY.md)。只保留本机已有成员，名称有变化时同步修改路由、工作流和相关 SOUL.md。完整实例为研发 8、两类视频 4 和 7、论文 4、日常助理 3、创新 1、核心 3。
- 群名仅供人识别。右键群聊选择重命名后，用 `orca bot chats --bot 'Light-Coordinator'` 核对群名和原成员会话。不要用群名替代成员地址。
- 请每个角色回报手册中的一条规则及来源。读取失败先检查实际路径与运行账号。授权仅限演练目录，验收员只读。共享文档本身不会授予操作系统权限。
- 由总协调先检查可用成员，再执行确认的[任务卡](organization/templates/task.md)，仅《清单》演练用[专用步骤](TEST.md)。需要回传时用 question，接收者用原消息 ID 回复。多轮任务先回复已接单并在最终完成后再次回复，避免发起方把本轮结束误判为任务失败。

```powershell
orca orchestration send --to 'bot:Coordinator' --type 'question' --subject '演练核对表' --body '请按已提供的任务卡返回文件位置、版本与验证证据。'
orca orchestration reply --id '<收到的消息ID>' --body '填写实际交付物、版本和证据。'
```

命令展示单步交接，完整演练由总协调发起一次即可。用 `orca bot item list --bot 'Chief-of-Staff' --all` 和 `orca bot item show <事项号>` 跟踪。需要扩展时再按名册增加专业成员，并为每条新增流程单独验收。

## 4. 按职责选择模型

默认保留已有模型。获准调整时，先按本机实际成员筛选[模型配置清单](models/README.md)，再逐个应用。只搭建最小演练时，使用 Chief-of-Staff、Coordinator、Light-Coordinator、Evaluator 和 Librarian 五行即可。保留本机原设置以便回退。
