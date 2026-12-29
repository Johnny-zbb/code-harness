# Upstream provenance

This repository skill adapts **official pstack** by Lauren Tan (poteto) for code-harness while keeping selected upstream source files verbatim.

- Upstream repository: `https://github.com/cursor/plugins`
- Upstream path: `pstack/`
- V1 source commit: `93b00b89ef425a9c1bac0d0b317dfc49c930ac99`
- License: MIT, copyright (c) 2026 Lauren Tan

## Local files vs vendored upstream

Local adapter files:

- `SKILL.md`
- `UPSTREAM.md`

These define routing, harness-neutral fallbacks and project-local verification discovery.

Vendored upstream files are copied verbatim from the commit above:

| Local path | Upstream path | Upstream blob SHA |
| --- | --- | --- |
| `playbooks/feature.md` | `pstack/skills/poteto-mode/playbooks/feature.md` | `77dd564f1f7f4c9969a823449d4848434beaf92f` |
| `playbooks/bug-fix.md` | `pstack/skills/poteto-mode/playbooks/bug-fix.md` | `d0d05e4beef994deb65b5063a9255329b7f8b5e5` |
| `playbooks/refactoring.md` | `pstack/skills/poteto-mode/playbooks/refactoring.md` | `70d74ac869d6a71bdbccfb0cfcbcfb086d9ed9e3` |
| `workflows/maintain-verification-skill/UPSTREAM.md` | `pstack/skills/maintain-verification-skill/SKILL.md` | `a2680b91fead45a0b4963d8c367a854956bea59d` |
| `principles/principle-laziness-protocol/SKILL.md` | `pstack/skills/principle-laziness-protocol/SKILL.md` | `16bbb97426d1bbcbf957c032f0629a96a4709753` |
| `principles/principle-build-the-lever/SKILL.md` | `pstack/skills/principle-build-the-lever/SKILL.md` | `8ba6740bd3bd9b2e582080bce0917cc4a7293d2f` |
| `principles/principle-prove-it-works/SKILL.md` | `pstack/skills/principle-prove-it-works/SKILL.md` | `088c412cc38eb37442914a71d9e05bc6ee430a1b` |
| `principles/principle-fix-root-causes/SKILL.md` | `pstack/skills/principle-fix-root-causes/SKILL.md` | `5b3b7916c961c231e7ce1430cd93541204ec0ec0` |
| `principles/principle-guard-the-context-window/SKILL.md` | `pstack/skills/principle-guard-the-context-window/SKILL.md` | `0862757bbb63e314f13f18528c25db85d0901078` |
| `principles/principle-encode-lessons-in-structure/SKILL.md` | `pstack/skills/principle-encode-lessons-in-structure/SKILL.md` | `86a22f21146d358fc18afb2a0186da61470c3241` |
| `LICENSE` | `pstack/LICENSE` | `6b5400237fdf6545be0b8fae370d6f2fcff8fb25` |

The archived maintenance workflow uses `UPSTREAM.md` to avoid registering a duplicate skill. The active adapter is `maintain-verification-skill`, distributed separately in this repository.

## Refresh

Compare against the pinned commit, replace selected files verbatim, and update the commit and blob hashes together. Preserve the license. Keep local execution rules in the adapters. This subset omits other upstream skills and assumes no particular model, tool or worker configuration.
