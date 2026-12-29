# code-harness

Reusable engineering skills and verification workflows for coding agents.

## Install

```bash
npx skills add Johnny-zbb/code-harness
```

## Skills

### pstack

[Choose a playbook](skills/pstack/SKILL.md) for a feature, bug fix or refactor. The adapter uses the target repository's verification commands and runtime skills. Includes three playbooks and six principles from [pstack](skills/pstack/UPSTREAM.md) under the [MIT license](skills/pstack/LICENSE).

### create-verification-skill

Create a project-local verification harness that can launch, drive, observe, and capture evidence for real user workflows.

### maintain-verification-skill

Run [the maintenance audit](skills/maintain-verification-skill/SKILL.md) explicitly after user-facing changes. It compares the feature map with source, drives every mapped path, and reports `clean`, `changed` or `blocked` with evidence.

## 从零接入

1. 在目标仓库执行上面的安装命令，选择所需的 Skill。已有项目验证能力时可跳过创建。
2. 用 `/create-verification-skill` 生成项目专属的验证流程。先跑通一条真实用户路径，清理环境后检查证据仍可读取。
3. 新开会话，使用 `pstack` 修复一个可复现的问题。让 Agent 调用项目自己的验证流程，在同一入口对比修复前后的行为。
4. 用 `/maintain-verification-skill` 全量核对功能地图。检查每项的执行结果和证据，单独记录无法验证的路径及原因。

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
