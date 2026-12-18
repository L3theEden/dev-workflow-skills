# Dev Workflow Skills

一组中文开发 Skill，帮助你在现有项目里制定方案、交接实现和检查变更。优先适配 Codex，也可以把单个目录复制到 Claude Code、Cursor 或其他支持 [Agent Skills](https://agentskills.io/specification) 的工具。

## 选哪个入口

| 这次想做什么 | 先用哪个 Skill | 审核重点 |
| --- | --- | --- |
| 新增功能、修复缺陷或改变业务规则 | [plan-change](skills/plan-change/SKILL.md) | 用户能观察到什么变化，在哪里接入现有实现 |
| 精简代码、理顺职责或寻找值得重构的地方 | [refactor-plan](skills/refactor-plan/SKILL.md) | 哪些行为必须保持，下一次维护会怎样变简单 |
| 已有批准的计划，准备动手 | [implement-plan](skills/implement-plan/SKILL.md) | 逐步实施并验证结果，重构还要检查实际设计收益 |

两个规划入口共用 `implement-plan`。三者都可单独安装。功能开发中必要的局部整理可以写进同一份计划。若同时要重构并改变业务规则，分开写出保留旧行为和实现新行为的步骤，各自验收。

例如，给预览区增加一个删除入口可以[直接绑定已有删除动作](examples/preview-delete.md)。若预览和提交各自计算同一笔运费，重构计划就要说明[怎样让一条规则只维护一次](examples/refactor-checkout.md)。

## 在 Codex 里开始

从仓库根目录执行下面两行，即可将规划与实施的三个 Skill 安装到个人目录。适用于 macOS 和 Linux 的首次安装。已有同名目录时先对比并保留自己的改动。

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/plan-change skills/refactor-plan skills/implement-plan "$HOME/.agents/skills/"
```

只在一个项目用，就把目标换成该项目的 `.agents/skills/`。只需要其中一个，复制对应目录即可。打开 Codex 新会话，在 Skill 选择器中找“制定变更计划”“制定重构计划”或“按计划实施”。Codex CLI 也可以直接输入 `$` 选择。每个 Skill 自带中文菜单文案和手动调用设置，详见 [Codex Skills](https://developers.openai.com/codex/skills/)。

### 先讨论，再交接

**功能规划**

```text
$plan-change 给附件预览区增加删除入口，行为和详情页一致。
先跟我确认业务，再讨论接在哪个现有动作上。计划要交给另一个模型实现。
```

1. **确认业务。** 先查仓库，追问会影响结果的未知项。已经确定的规则直接整理为验收条件（AC）。
2. **讨论技术。** 看新旧调用路径和关键代码，决定复用什么、哪里需要变化、哪些地方保持原样。默认先看预览，确认后再写正式计划。已选定实现或明确要求一次交付时可直接出稿。
3. **审核计划。** 计划写在项目约定的位置，缺省使用 `docs/plans/`。审核版本、AC 和技术约束。规划阶段只写计划，拟议代码留在文档里。

**重构规划**

```text
$refactor-plan 每次调整运费，我都要核对预览和提交两处。
请先比较可行的改法，讨论清楚后写一份能交给其他开发者的计划。
```

目标明确就直接分析该路径。不确定从哪里开始时，可让它先列出值得做的候选项。评估设计模式时，先看已有实现能否复用，再比较引入新抽象的收益与成本。

计划分别列出 **AC（行为验收条件）** 和 **D（设计目标）**。例如，免运门槛上下的应付金额、保存和通知顺序都要保持。另需沿两个入口确认它们使用同一处计价规则，下一次改门槛只改一处。前者靠同条件测试，后者要读实际改动和调用方。

**交给实施窗口**

审核通过后，把计划路径或正文、版本和你的批准说明交给新窗口。可以换用另一个模型。以结算重构为例。

```text
$implement-plan 落实 docs/plans/checkout.md。
我已批准 v1 计划、AC、设计目标和技术方案。请先核对当前代码并建议执行方式。
```

第一轮只读，先给建议。回复“按你的建议”或选定执行方式后再开始修改。单人即可完成的任务无需配置子代理。计划来自别处也可以用，若只有 AC，实施方先从代码中查明接入点，遇到会改变方案的分歧再交给你决定。

验收时分别看业务结果和实际 diff。新增判断、包装、依赖或流程需要有项目证据。Agent 只运行受影响的局部测试，报告实跑结果和缺口。全量测试命令单列给用户运行。

## 其他入口

按需选用，无需依次执行。

| Skill | 适合什么任务 | 交付内容 |
| --- | --- | --- |
| [diagnose-bug](skills/diagnose-bug/SKILL.md) | 排查异常 | 复现条件、根因证据和下一步。默认只读 |
| [build-e2e](skills/build-e2e/SKILL.md) | 设计或构建端到端测试 | 用户旅程、独立断言和受影响用例 |
| [review-diff](skills/review-diff/SKILL.md) | 只读审查变更 | 用新旧流程和具体数据区分原有、本次引入或放大的问题 |

## 其他工具与升级

`skills/<名称>/SKILL.md` 包含完整流程。`agents/openai.yaml` 只提供 Codex 的界面和调用设置。项目目录和个人目录选一个安装，避免出现同名入口。

| 工具 | 项目目录 | 个人目录 | 调用示例 |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$plan-change` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/plan-change` |
| [Cursor](https://cursor.com/docs/skills) | `.cursor/skills/` | `~/.cursor/skills/` | `/plan-change` |

复制整个 Skill 文件夹，确保目标路径形如 `.claude/skills/plan-change/SKILL.md`。Claude Code 和 Cursor 的自动调用设置由各自的工具决定。要沿用旧版仅手动调用的行为，在安装副本的 `SKILL.md` 顶部两个 `---` 之间加一行 `disable-model-invocation: true`。

### 从 cursor-workflow-skills 升级

- 六个 Skill 的源文件已从 `.cursor/skills/` 移到 [skills/](skills/)。升级时对比并替换目标项目中的同名目录，保留自己的定制。若有旧版 `.cursor/commands/plan-change.md` 或 `implement-plan.md`，确认内容已迁移后移除对应的旧命令。
- [Cursor 协作规则与作者配置](integrations/cursor/) 可选。沿用旧版分工时，把其中的 `rules/` 和 `agents/` 分别合并到目标项目的 `.cursor/` 下。只用 Codex 或 Claude Code 时可以跳过。
- 旧仓库的 SSH 克隆可以在本地仓库运行 `git remote set-url origin git@github.com:L3theEden/dev-workflow-skills.git` 更新地址。

诊断与审查的设计借鉴了 [Matt Pocock 的工程 Skills](https://github.com/mattpocock/skills)。重构规划也参考了他的[重构候选调查](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md)和[模块设计原则](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md)，以及 [Martin Fowler 的重构实践](https://refactoring.com/)和[《代码整洁之道》](https://www.informit.com/store/clean-code-a-handbook-of-agile-software-craftsmanship-9780132350884)。
