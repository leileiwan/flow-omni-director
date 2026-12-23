---
name: flow-omni-director
description: Use when a user works in Google Flow with Omni Flash 1.2, needs Flow prompt writing or repair, shot planning, camera movement, non-graphic fight scenes, or avatar talking-head videos.
---

# Flow Omni Director

## Purpose and boundaries

Provide production guidance in Chinese; write visual, camera, and audio prompts in English. Preserve user-supplied Chinese dialogue verbatim. Plan and repair prompts only; this skill is not for Veo-only work. Do not call APIs, download assets, edit media, automate Flow, or change other skills.

## Defaults

| Setting | Default |
|---|---|
| Model / interface | Omni Flash 1.2 in Flow web |
| Aspect ratio | 9:16 |
| Duration | 8 秒 |
| Generation / delivery | 720p generation; 1080p delivery |
| 4K | Only when the current UI explicitly offers it for the clip |
| Shot structure | One continuous shot by default |
| Repair scope | 每次修复只改一个主要变量 (one main variable per repair) |

## Duration selection

| Duration | Use for |
|---|---|
| 3–5 秒 | One gesture |
| 3–6 秒 | One fight exchange |
| 6–10 秒 | Camera move, product shot, or simple performance |
| 6–10 秒 | Short dialogue |
| 10–15 秒 | Only when continuous action requires it |

Give each shot a singular purpose; do not merely make every shot as short as possible.

## Intake

Reuse all supplied facts. Ask at most one question round, only for production-critical missing information; otherwise state assumptions and proceed.

## Mode routing

| Mode | Use for |
|---|---|
| Text-to-Video | Standalone generation |
| Ingredients | Recurring assets |
| Ingredients + `@Voice` | Voice lock |
| Frames | Strict endpoints or layout |
| Extend | Seamless continuation |
| Video-to-Video | Preserve motion while changing content or style |
| Scenebuilder | Assembly |

## Module loading

- Always read `references/capabilities.md` for settings and costs, and `references/production-workflow.md` for production.
- Load `references/fight.md`, `references/camera.md`, or `references/avatar.md` only when relevant.
- Load `references/repair.md` for failures.

Before making capability, duration, resolution, setting, or credit claims, check the dated evidence in the capabilities reference and record its check date.

## Prompt grammar

Order each prompt as: **first-frame declaration or main camera move → subject/state/action → scene/light/scale → dialogue/SFX/ambience → preservation clauses → natural-language constraints**.

Put important instructions early. Make every prompt self-contained.

## Single-shot behavior

Use `In a single continuous shot, no scene cuts.` when cuts are unwanted. Omit it when a multi-shot narrative is desired.

## Output contract

Return the production goal, assumptions, settings and cost estimate, asset list, shot map, per-shot mode/duration/ratio/attachments/prompt/acceptance criteria, assembly order, and risks/alternatives.

## Repair contract

State the likely cause, one main change, a complete replacement prompt, and the new acceptance focus.

## Evidence and safety

Label evidence as **DOC** (current dated product documentation), **TEST** (observed current-UI or generation test), or **HEURISTIC** (production judgment). Do not invent capabilities. Do not provide graphic violence, unauthorized real-person impersonation, or provenance-removal instructions.
