# Design Premium Skill

**Make the interface feel intentional, not just animated.**

An open-source Agent Skill for auditing, proposing, implementing, and validating high-quality UI motion and microinteractions across existing mobile and web applications. It helps AI coding agents find the right UI elements, explain what is missing, and improve them **only after the developer approves each change**.

[Read the skill](skills/design-premium/SKILL.md) · [Bahasa Indonesia](README.id.md) · [MIT License](LICENSE)

## What it does

| Principle | Recommended starting point | Typical surfaces |
| --- | --- | --- |
| Easing | Ease-out on entrance | Sheets, dialogs, toasts |
| Stagger | 50 ms between relevant items | Lists, search results, cards |
| Press feedback | Scale to 0.96 and spring back | Buttons, interactive cards |
| Duration | 200–300 ms for ordinary transitions | Menus, tabs, dialogs |
| Origin | Animate from the actual trigger | Popovers, dropdowns, FAB menus |

These are design heuristics, not universal requirements. Preserve native conventions, existing design systems, accessibility preferences, and functional behavior. A static interface may be the better choice.

## How it works

```mermaid
flowchart TD
    A[Inspect code and available UI] --> B[Inventory components and motion]
    B --> C[Match relevant effects and propose changes]
    C --> D{Explicit approval per proposal}
    D -->|Approved| E[Implement approved scope]
    D -->|Rejected or deferred| F[Leave unchanged]
    D -->|Adjust or preview| C
    E --> G[Verify behavior and compare before / after]
    G --> H{User accepts result?}
    H -->|Yes| I[Report accepted changes]
    H -->|Revise| C
    H -->|Revert| J[Roll back only the skill's changes]
```

The audit is read-only by default. Findings distinguish source-code evidence, observed runtime behavior, and unverified assumptions. The agent will not blindly add animation to every element or create features just to satisfy an effect.

## Quick start

Clone or download this repository:

```sh
git clone https://github.com/Layentino/Design-Premium-Skill.git
```

Copy the entire [skills/design-premium](skills/design-premium) directory into the skill location supported by your agent. Keep `SKILL.md` and its `references/` together. Do not overwrite an existing skill directory without reviewing it.

- **Codex / agents supporting Agent Skills:** use your agent's skill installation mechanism or ask it to read the skill directly.
- **Claude Code:** a project-local skill can be placed under `.claude/skills/design-premium/`.
- **Cursor:** supported releases can discover Agent Skills; use its skill import mechanism or point the agent at the file.
- **Kiro, GitHub Copilot, or any other coding agent:** if native skills are unavailable, attach or point to `skills/design-premium/SKILL.md` and instruct it to follow the linked references.

Installation and automatic discovery vary by client/version. See the official [OpenAI skill documentation](https://developers.openai.com/plugins/concepts/skills), [Claude Code documentation](https://code.claude.com/docs/en/large-codebases), and [Cursor skill announcement](https://cursor.com/changelog/2-4). No package, API key, or dedicated animation dependency is required to use the instructions.

Open your application's project with your AI coding agent and try:

> Use the design-premium skill to audit the entire application. Match motion effects to actual UI components. Do not edit any files until I approve each proposal. Ask me in my preferred language, then verify the approved changes on the available platform.

Or request a focused audit:

> Audit only the settings screen and shared toggle/button components. Identify all affected screens and propose relevant motion improvements. Wait for my approval.

### What you will receive

- A UI inventory with actual paths, components, states, and evidence.
- A motion audit with MATCH, PARTIAL, MISSING, INCONSISTENT, NOT APPLICABLE, and UNVERIFIED findings.
- A proposal per relevant effect and component, including affected locations, exact parameters, expected behavior, and risk.
- A decision log that separates approval to implement from acceptance of the final result.
- Before/after evidence when runtime tools are available, and an honest verification summary.

## Supported project types

Designed to be framework-agnostic, with practical guidance for Flutter, React Native / Expo, SwiftUI / UIKit, Android Compose / Views, and web/PWA (including React, Vue, and Svelte). The agent must identify your actual stack and inspect installed versions before choosing APIs. These are implementation patterns, not prebuilt libraries or tested integrations in every framework.

## Repository contents

```text
Design-Premium-Skill/
├── README.md
├── README.id.md
├── LICENSE
├── CONTRIBUTING.md
├── examples/
│   └── audit-example.md
└── skills/
    └── design-premium/
        ├── SKILL.md
        ├── agents/openai.yaml
        └── references/
            ├── motion-patterns.md
            ├── audit-template.md
            ├── platform-guide.md
            └── verification.md
```

## Philosophy

Motion is useful when it communicates cause and effect, conveys state, guides attention, or improves perceived responsiveness. More animation is not automatically better. This skill prioritizes **clarity, user control, accessibility, consistency, performance, and original design**.

Inspired by the five high-level motion principles discussed in [Why's Design's short video](https://www.tiktok.com/@whys.ux/video/7719943183744044340). The workflow, templates, technical guidance, and acceptance gates in this repository are original additions; no source video or proprietary UI assets are included.

## Contributing and license

Contributions for additional frameworks, accessible patterns, and reproducible audit examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Released under the [MIT License](LICENSE).
