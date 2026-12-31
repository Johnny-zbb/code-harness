# code-harness

Reusable engineering skills and verification workflows for coding agents.

## Install

```bash
npx skills add Johnny-zbb/code-harness
```

## Skills

### init-code-harness

[Initialize a repository](skills/init-code-harness/SKILL.md) on explicit request. Reuse existing project automation, connect working routes to agent instructions, and verify one user path. Re-running reconciles missing setup without duplicating instructions.

### pstack

[Choose a playbook](skills/pstack/SKILL.md) for a feature, bug fix or refactor. The adapter uses the target repository's verification commands and runtime skills. Includes three playbooks and six principles from [pstack](skills/pstack/UPSTREAM.md) under the [MIT license](skills/pstack/LICENSE).

### create-verification-skill

Create a project-local verification harness that can launch, drive, observe, and capture evidence for real user workflows.

### maintain-verification-skill

Run [the maintenance audit](skills/maintain-verification-skill/SKILL.md) explicitly after user-facing changes. It compares the feature map with source, drives every mapped path, and reports `clean`, `changed` or `blocked` with evidence.

### audit-documentation

[Audit documentation](skills/audit-documentation/SKILL.md) against source and tests. Preserve contracts and design decisions, identify redundant implementation details and verify links after cleanup.

安装时选择 `audit-documentation`。按需使用以下指令。

- 只读审计：`使用 audit-documentation 审计 docs/，逐项列出源码证据和删除风险。`
- 执行清理：`使用 audit-documentation 清理 docs/ 中的纯代码复述，保留契约和设计取舍，检查引用并报告前后变化。`

## 从零接入

1. 在目标仓库执行上面的安装命令，选择 `init-code-harness`、`pstack` 和 `create-verification-skill`。需要全量审计时再选 `maintain-verification-skill`。
2. 在 Agent 中输入「请使用 init-code-harness 初始化当前仓库」。已有项目验证 Skill 时直接复用，只有测试脚本时基于它们创建验证入口。初始化会补充项目指引、实跑一条用户路径，并在清理环境后核对证据。
3. 新开会话，使用 `pstack` 修复一个可复现的问题。让 Agent 调用项目自己的验证流程，在同一入口对比修复前后的行为。
4. 用 `/maintain-verification-skill` 全量核对功能地图。检查每项的执行结果和证据，单独记录无法验证的路径及原因。

初始化结果为 `ready` 时，检查实际命令、观察结果和证据路径。若为 `blocked`，补齐报告中的缺失条件后再次执行初始化。同一项目重复接入应复用原有指引和功能地图。单条路径验收仅证明接入可用。

## Other skills

### software-design-philosophy

Apply ideas from John Ousterhout's *A Philosophy of Software Design* when designing, refactoring, or reviewing code. Emphasizes deep modules, information hiding, design alternatives, simple interfaces, and meaningful—not narrational—code comments.

- [Skill](skills/software-design-philosophy/SKILL.md)
- [Optional project AGENTS.md rules](skills/software-design-philosophy/references/AGENTS.example.md)
- [Illustrative Agent lifecycle refactor](skills/software-design-philosophy/references/next-console-example.md)

Invoke for meaningful architectural or module-boundary work; small edits do not require a design ceremony.

## Philosophy

A coding agent should not only write code.

It should build the tools that prove the code works, and structure the code to minimize long-term complexity.
