# Dev Workflow Skills

一组中文开发 Skill，帮助团队在现有项目里制定计划、交接实现并验收结果。主要面向 [Claude Code](https://code.claude.com/docs/en/skills)，同样可用于 Codex 等支持 [Agent Skills](https://agentskills.io/specification) 的工具。

## 三个核心 Skill

| 这次想做什么 | 调用 | 产出 |
| --- | --- | --- |
| 新增功能、修复缺陷或改变业务规则 | [`/plan-change`](skills/plan-change/SKILL.md) | 验收条件（AC）、技术方案、按增量组织的计划 |
| 降低维护成本、理顺职责 | [`/refactor-plan`](skills/refactor-plan/SKILL.md) | 行为基线（AC）、设计目标（D）、迁移计划 |
| 已有批准的计划，准备动手 | [`/implement-plan`](skills/implement-plan/SKILL.md) | 第一轮交付清单，选定方式后的实现与验收报告 |

三个 Skill 都只能手动调用（`disable-model-invocation: true`），Agent 不会自动触发。每个 Skill 可以单独安装。

## 设计原则

- **按完整业务流程决定改多少。** 从入口追到最终结果，会让本次改动重复、难读或容易漏改的旧代码一起改；改动大小服从可读性、复用性和维护成本。会改变既有契约的调整单列，交用户决定。
- **每项设计回答四问：** 原因、收益、代价、验证。再做一次删除测试：去掉它，复杂度会回流到调用方吗？
- **以先例为范式。** 新代码的命名、数据建模、错误处理和测试写法，跟随仓库里最相似的现有实现；仓库没有先例时，采用该语言和框架的社区惯用法。Skill 本身不绑定任何语言。
- **分离规划与实施。** 规划只写计划。实施先只读核对，用户选定执行方式后才写代码。
- **证据诚实。** 验证点只有“通过”“失败”“未验证”三种状态。Agent 只运行受影响的局部测试，全量测试交给用户。

## 安装

在仓库根目录执行，安装到个人目录：

```sh
mkdir -p ~/.claude/skills
cp -R skills/plan-change skills/refactor-plan skills/implement-plan ~/.claude/skills/
```

只在一个项目使用时，把目标换成该项目的 `.claude/skills/`。请复制整个目录，`implement-plan/references/` 是第二轮要读取的文件。项目目录和个人目录选一个安装，避免出现同名入口。

| 工具 | 项目目录 | 个人目录 | 调用 |
| --- | --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/plan-change` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$plan-change` |

`agents/openai.yaml` 只提供 Codex 的菜单文案，并同样关闭自动调用。

## 一次完整流程

**1. 规划**

```text
/plan-change 给附件预览区增加删除入口，行为和详情页一致。
```

Skill 先澄清业务并写出 AC，再给一轮技术预览：先例在哪里、一起改哪些旧代码、关键 diff。你确认后，它定稿为“待审核”计划，写入 `docs/plans/`。纯重构用 `/refactor-plan`，它会先列出值得改的候选，等你选方向。

**2. 批准并交接**

审核通过后，Skill 会给出一条可直接复制的消息。可以在新窗口或换一个模型执行：

```text
/implement-plan 我已批准 docs/plans/preview-delete.md v1 的全部 AC 和技术方案。
本轮只读核对代码，列出交付清单和执行方式建议，然后停下等我选择。
```

**3. 选定方式并实施**

第一轮结尾会附一条确认语，里面写明最容易漏掉的测试文件或入口。核对清单后发送它，Agent 再逐个增量执行：先写测试并在旧代码上运行，再改实现并复验，最后对照清单交付逐条 AC 和 D 的证据。

**交给较弱的模型时**，一次只交一个增量，指定本步要新建的测试文件、运行命令和通过条件。Skill 提供操作指引，无法强制模型停下或保证每条用例都实际执行过，验收时请查看实际 diff 和测试输出。

## 案例

- [给预览区直接绑定已有删除动作](examples/preview-delete.md)：已有完整动作，只缺触发点。
- [沿批量打标签走到单条编辑](examples/related-cleanup.md)：哪些旧问题值得一起改，哪些交给用户决定。
- [比较直接复用与提取共享计价](examples/refactor-checkout.md)：多个入口维护同一规则时的取舍。

## 其他 Skill

仓库还保留了三个辅助 Skill，按需使用：[diagnose-bug](skills/diagnose-bug/SKILL.md)（排查异常，默认只读）、[build-e2e](skills/build-e2e/SKILL.md)（设计或构建端到端测试）、[review-diff](skills/review-diff/SKILL.md)（只读审查变更）。

## 参考

写法参考了 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills)，特别是 [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md)、[codebase-design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md) 和 [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md)，以及 [Martin Fowler 的重构实践](https://refactoring.com/)。
