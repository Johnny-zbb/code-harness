---
name: pstack
description: Apply evidence-backed playbooks to feature development, bug fixes and refactoring. Use when asked for pstack or when a non-trivial change needs a repeatable verification plan.
---

# pstack

Follow the user's scope and the target repository's instructions. This adapter governs how to use the [vendored guidance](UPSTREAM.md), including individual principles.

## Route the work

Read the matching playbook and only the principles needed for the task.

- [Feature](playbooks/feature.md) for new behavior. Define observable success and compare viable designs before implementing.
- [Bug fix](playbooks/bug-fix.md) for defects. Reproduce, isolate the cause and verify the original trigger on the same surface.
- [Refactoring](playbooks/refactoring.md) for structural changes. Capture the current contract and compare before and after.
- For an explicit full feature map audit, use the separately installed `/maintain-verification-skill`. If missing, identify the missing skill. The archived upstream workflow is reference material only.

For other tasks follow the repository rules directly. A review request authorizes review only.

## Adapt upstream steps

- Treat named models, tools, delegation, isolation and scheduling as harness-specific. Use available, authorized capabilities. Otherwise investigate and implement directly, then review the diff separately. Preserve required skip reasons.
- Resolve routine choices independently. Follow project rules for questions and publication. Playbooks grant no permission to stage, commit, rewrite history, push or open a PR. Preserve compatibility and user changes.
- Reuse an existing test, script or reproducible command when it proves the result. Add durable tooling only for repeated needs, migration risk or a verification gap. Follow local documentation rules for lessons.
- Select checks by the changed boundaries and local verification guidance. Use the project's verification skill (often `.agents/skills/verify-*/`) for runtime evidence. If unavailable, drive the actual UI, CLI or service with existing tools. Report untested paths and blockers. A build alone cannot establish user behavior.

## Principles

[Minimize change](principles/principle-laziness-protocol/SKILL.md) · [Build the lever](principles/principle-build-the-lever/SKILL.md) · [Prove it works](principles/principle-prove-it-works/SKILL.md) · [Fix root causes](principles/principle-fix-root-causes/SKILL.md) · [Limit context](principles/principle-guard-the-context-window/SKILL.md) · [Encode lessons](principles/principle-encode-lessons-in-structure/SKILL.md)
