---
title: "Harness Loop by Thinh Le"
source_url: https://claude.com/marketplace/plugins/harness-loop-by-thinh-le
description: "A portable process for AI coding agents: UI design, technical design, write, review, verify. Five stage skills and five role agents; run `npx @thinhledev/harness init` in a project to record its facts and guardrails (also sets the project up for Codex)."
updated: 2026-12-28
---

# Harness Loop by Thinh Le

A portable process for AI coding agents: UI design, technical design, write, review, verify. Five stage skills and five role agents; run \`npx @thinhledev/harness init\` in a project to record its facts and guardrails (also sets the project up for Codex).

- **Developer tier:** Verified
- **Made by:** Thinh Le
- **Source:** [GitHub](https://github.com/thinhledev/harness)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/thinhledev/harness), [Documentation](https://github.com/thinhledev/harness), [Support](https://github.com/thinhledev/harness/issues), [Privacy policy](https://github.com/thinhledev/harness/blob/master/PRIVACY.md), [Terms of service](https://github.com/thinhledev/harness/blob/master/LICENSE)

## What’s included

### Skills

- **harness-review**: Stage 4 of the Harness loop. Use after implementation and before verification to read the change set for correctness, contract fidelity, duplication and convention drift — reports findings and triages…
- **harness-tech-design**: Stage 2 of the Harness loop. Use before implementing any change that adds or alters an interface, a data shape, stored state, a dependency, or behaviour across more than one area — produces architectu…
- **harness-ui-design**: Stage 1 of the Harness loop (conditional). Use before building or changing a user-facing interface — new screens, visual changes, or a project's first design system — to fix tokens, type scale, layout…
- **harness-verify**: Stage 5 of the Harness loop. Use after review, and per slice as slices land, to cross-read every seam from both sides and run the project's own checks, ending in a single verdict. Skipped and blocked…
- **harness-write**: Stage 3 of the Harness loop. Use when implementing slices from a settled technical design — builds against the recorded contracts, one builder per area in parallel, and records the as-built contract f…

### Agents

- **architect**: Harness stage 2 owner. Use before implementation to settle architecture, exact contracts, failure modes and acceptance criteria written as checks, and to resolve project facts that are still unknown.
- **builder**: Harness stage 3 owner. Use to implement one slice of a settled technical design within one area of the codebase; several builders run in parallel, one per area, against the same contracts. Records the…
- **designer**: Harness stage 1 owner. Use for UI design before any interface component is built — the visual system, tokens, and named screens with their states. Renders and checks its own designs instead of asking…
- **reviewer**: Harness stage 4 owner. Use after implementation to review the change set for correctness, contract fidelity, duplication, convention drift and guardrail breaches. Reports findings with concrete failur…
- **verifier**: Harness stage 5 owner. Use after review, and per slice as slices land, to cross-read every seam from producer and consumer in the same pass and run the project's recorded checks. Read-only; returns on…
