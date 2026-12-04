---
title: "Closing LLM UX Audit Blind Spots: Open-Sourcing CycleChain/lawofux-skill"
date: 2026-12-04T02:45:00+03:00
author: "Fatih Mert Doğancan"
draft: false
description: "How we built CycleChain/lawofux-skill: combining all 30 Laws of UX with 35+ verified HCI & 2024–2026 arXiv papers, a zero-dependency live DOM probe, an OpenCV UI screenshot decomposer, and composable --extend adapters."
tags: ["ux", "hci", "ai", "agent-skills", "arxiv", "wcag", "opencv", "open-source", "imgui", "shadcn"]
categories: ["artificial-intelligence"]
slug: "lawofux-evidence-grounded-ux-and-agentic-ui"
cover:
  image: "images/lawofux-skill-cover.png"
  alt: "CycleChain lawofux-skill: Evidence-grounded Laws of UX and HCI/arXiv Agent Skill"
  caption: "CycleChain/lawofux-skill — 30 Laws of UX, 35+ verified HCI/arXiv papers, and a live DOM UX probe"
  relative: false
images:
  - "images/lawofux-skill-cover.png"
---

{{< toc-accordion title="Table of Contents" >}}

## The Problem: Why AI Agents Produce Fragile UX Audits

Ask a coding agent to "audit this UI's UX" from a screenshot and three failure patterns show up almost immediately:

1. **Heuristic dogma:** Turning nuanced psychology into rigid quotas ("Miller's Law caps menus at 7 items", "Hick's Law means cut everything to 3 choices").
2. **Unmeasured claims:** Estimating hit targets, keyboard focus order, screen-reader behavior, or "+25% conversion lifts" from static pixels alone.
3. **Documented multimodal blind spots:** As Zhong, McDonald, and Hsieh ([arXiv:2507.02306](https://arxiv.org/abs/2507.02306)) demonstrated, multimodal LLMs perform well on single-screen layout checks yet struggle with **cross-screen consistency, component conventions, user control, and click-triggered runtime behavior** ([Bian et al., arXiv:2508.14104](https://arxiv.org/abs/2508.14104)).

To solve this, we open-sourced [`CycleChain/lawofux-skill`](https://github.com/CycleChain/lawofux-skill) under the MIT License.

- **GitHub Repository:** https://github.com/CycleChain/lawofux-skill
- **Interactive Live Demo & DOM Probe:** https://cyclechain.github.io/lawofux-skill/
- **One-Command Install:** `npx skills add CycleChain/lawofux-skill`

## 1. Epistemic Discipline: Four-Tier Evidence Tagging

Every major finding in `lawofux` must be tagged as **Observation**, **Measurement**, **Hypothesis**, or **Unverified**.

Agents are explicitly forbidden from claiming verified tab order, screen-reader announcements, or conversion gains from screenshots alone. Severity (`S4–S0`), Scope, Confidence, and Cost stay separate rather than collapsing into a fabricated "UX score".

## 2. Beyond Summaries: 35+ Verified HCI & 2024–2026 arXiv Studies

Built around Jon Yablonski's 30 [Laws of UX](https://lawsofux.com/) (without reproducing copyrighted site text or posters), `lawofux` pairs classical heuristics with peer-reviewed HCI and 2024–2026 arXiv findings:

- **Touchscreen precision floor (FFitts Law):** Bi, Li, and Zhai (CHI 2013) proved finger touch carries an absolute precision floor independent of speed–accuracy trade-offs.
- **Visual search vs. Hick-Hyman in menus:** Cockburn, Gutwin, and Greenberg (CHI 2007) showed novice menu selection is governed by visual search, transitioning to logarithmic Hick-Hyman only with expertise.
- **Reverse aesthetic–usability effect:** Hamborg et al. (2014) showed poor task usability actively degrades post-use perceived aesthetics ("what is usable is beautiful").
- **Deceptive design (Dark Patterns) audit protocol:** Commercial 7-category taxonomy ([Mathur et al., CSCW 2019, arXiv:1907.07032](https://arxiv.org/abs/1907.07032)), 64-type ontology (Gray et al., CHI 2024), WCAG/EAA intersection ([Pellkvist et al., arXiv:2604.15338](https://arxiv.org/abs/2604.15338)), and 11 conversational LLM dark patterns ([Shi et al., CHI 2026, arXiv:2509.10830](https://arxiv.org/abs/2509.10830)).
- **Human–AI & Agentic UI guardrails:** 18 Human–AI Interaction Guidelines (Amershi et al., CHI 2019), overreliance and verification cost-benefit ([Buçinca et al., arXiv:2102.09692](https://arxiv.org/abs/2102.09692); [Vasconcelos et al., arXiv:2212.06823](https://arxiv.org/abs/2212.06823)), and 12 human–agent interaction failure modes across autonomy checkpoints ([Wang et al., arXiv:2611.00291](https://arxiv.org/abs/2611.00291)).

## 3. Measurement Over Guessing: Zero-Dependency Live DOM UX Probe

[`scripts/dom_ux_probe.js`](https://github.com/CycleChain/lawofux-skill/blob/main/scripts/dom_ux_probe.js) ships as a dual-mode UMD/Node bundle (verified on Node 20, Node 22, and live Chromium) with zero external dependencies:

- WCAG 2.2 AA `24×24 CSS px` target size and 24px spacing-circle collision geometry + AAA `44×44` advisory,
- WCAG 2.2 sRGB relative luminance (`0.04045` threshold) with alpha-composited contrast ratios (`4.5:1` / `3:1`),
- Unlabeled form controls, placeholder-only inputs, positive `tabindex > 0`, missing `alt`, `320px` Reflow horizontal overflow, and unmuted autoplay media.

Try it directly against interactive flawed vs. fixed sandboxes on the [live demo page](https://cyclechain.github.io/lawofux-skill/).

## 4. OpenCV Screenshot Decomposer & Composable `--extend` Adapters (`v1.2.0`)

For native apps and screenshot-only reviews where no DOM is available (Dear ImGui, SwiftUI, desktop/mobile UIs), [`scripts/ui_vision_probe.py`](https://github.com/CycleChain/lawofux-skill/blob/main/scripts/ui_vision_probe.py) decomposes any UI screenshot into four pixel-measured layers using OpenCV:

- **Chrome / Outer Frame:** Top/bottom bars, sidebars, and safe margins.
- **Bordered Containers:** Card/panel/modal hierarchy with nesting depth, inner padding, and sibling gaps.
- **Content Blocks:** Text lines, media regions, and compact hit-target candidates (`small-widget-candidate`).
- **Visual Clutter & Salience:** Whitespace ratio, edge density, salience hotspots, annotated overlay (`annotated.png`), and optional `--crop` exports.

When generating or patching UI, invoke `/lawofux --extend shadcn`, `--extend bootstrap`, `--extend imgui`, or any installed UI skill (`--extend <skill>`). The extension contract (`extensions/`) composes `lawofux`'s HCI/WCAG invariants directly onto your framework's tokens and component primitives.

## 5. Copy-Paste Cross-Language Examples

Audits are most useful when they translate cleanly into idiomatic UI code. The repo includes four standalone, zero-build-setup components:

- **Vanilla HTML + CSS + JS:** Error-preserving accessible form verified at 1280px and 320px with `0` probe failures.
- **React / Tailwind (shadcn-style):** 4-state `scoping → checkpoint → executing → done` AI agent card with provenance badges, cognitive forcing on exceptions, accessible Stop, and Undo.
- **Dear ImGui (C++20):** Native tool/engine inspector with DPI-scaled Fitts targets, Undo snapshot, non-blocking async status, and an isolated Danger Zone.
- **SwiftUI:** `>= 44×44 pt` FFitts/HIG targets, bottom-anchored thumb-zone primary CTA, and Dynamic Type / VoiceOver labels.

## Install & Contribute

```bash
npx skills add CycleChain/lawofux-skill
```

The core (`SKILL.md`, `references/hci-research-and-ai-ux.md`, `extensions/`, `scripts/`, `examples/`, `evals/`, `docs/`) is authored in English for global contributors while matching the user's prompt language automatically. Verify local changes with `node --test scripts/dom_ux_probe.test.mjs && python3 -m unittest scripts/test_ui_vision_probe.py && node scripts/validate_skill.mjs`.
