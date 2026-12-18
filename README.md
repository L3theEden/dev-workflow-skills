# Dev Workflow Skills

一组中文开发 Skill，帮助你在现有项目里制定方案、交接实现和检查变更。优先适配 Codex，也可以把单个目录复制到 Claude Code、Cursor 或其他支持 [Agent Skills](https://agentskills.io/specification) 的工具。

日常开发从两个入口开始。用 **[plan-change](skills/plan-change/SKILL.md)** 把业务结果、技术选择和核心代码讨论清楚，再用 **[implement-plan](skills/implement-plan/SKILL.md)** 让另一个窗口或模型按计划实施。两者可以独立使用。

> 例如，附件详情页已有删除动作。给预览区增加删除按钮时，先查清当前附件从哪里来、谁检查权限、谁处理取消与失败。前提一致，生产改动就可以只有一行 `onRemove: () => actions.discard(row)`。见[附件删除的完整交接示例](examples/preview-delete.md)。

## 在 Codex 里开始

从仓库根目录执行下面两行，即可将常用的两个 Skill 安装到个人目录。适用于 macOS 和 Linux 的首次安装。已有同名目录时先对比并保留自己的改动。

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/plan-change skills/implement-plan "$HOME/.agents/skills/"
```

只在一个项目用，就把目标换成该项目的 `.agents/skills/`。只需要其中一个，复制对应目录即可。打开 Codex 新会话，在 Skill 选择器中找“制定变更计划”或“按计划实施”。Codex CLI 也可以直接输入 `$` 选择。每个 Skill 自带中文菜单文案和手动调用设置，详见 [Codex Skills](https://developers.openai.com/codex/skills/)。

### 先讨论，再交接

**规划窗口**

```text
$plan-change 给附件预览区增加删除入口，行为和详情页一致。
先跟我确认业务，再讨论接在哪个现有动作上。计划要交给另一个模型实现。
```

1. **确认业务。** 先查仓库，追问会影响结果的未知项。已经确定的规则直接整理为验收条件（AC）。
2. **讨论技术。** 看新旧调用路径和关键代码，决定复用什么、哪里需要变化、哪些地方保持原样。默认先看预览，确认后再写正式计划。已选定实现或明确要求一次交付时可直接出稿。
3. **审核计划。** 计划写在项目约定的位置，缺省使用 `docs/plans/`。审核版本、AC 和技术约束。规划阶段只写计划，拟议代码留在文档里。

**实施窗口**

审核通过后，把计划路径或正文、版本和你的批准说明交给新窗口。以附件预览为例。

```text
$implement-plan 落实 docs/plans/preview-delete.md。
我已批准 v1 的 AC 和技术方案，请先核对当前代码并建议执行方式。
```

第一轮只读，先给建议。回复“按你的建议”或选定执行方式后再开始修改。单人即可完成的任务无需配置子代理。计划来自别处也可以用，若只有 AC，实施方先从代码中查明接入点，遇到会改变方案的分歧再交给你决定。

验收时分别看业务结果和实际 diff。新增判断、包装、依赖或流程需要有项目证据。Agent 只运行受影响的局部测试，报告实跑结果和缺口。全量测试命令单列给用户运行。

## 其他入口

按需选用，无需依次执行。

| Skill | 适合什么任务 | 交付内容 |
| --- | --- | --- |
| [diagnose-bug](skills/diagnose-bug/SKILL.md) | 排查异常 | 复现条件、根因证据和下一步。默认只读 |
| [refactor-plan](skills/refactor-plan/SKILL.md) | 有意调整内部结构并保留行为 | 旧行为基线、拆分次序、验证与回退 |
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

诊断与审查的设计借鉴了 [Matt Pocock 的工程 Skills](https://github.com/mattpocock/skills)，重构流程参考了 [Martin Fowler 的重构实践](https://refactoring.com/) 和[《代码整洁之道》](https://www.informit.com/store/clean-code-a-handbook-of-agile-software-craftsmanship-9780132350884)。
