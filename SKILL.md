---
name: first-principles-ui
description: Create distinctive app and web UIs from first principles instead of copying category defaults. Use when designing, redesigning, critiquing, or implementing product interfaces, dashboards, mobile apps, onboarding flows, trackers, productivity tools, AI-native workflows, social/cohort experiences, or any UI where the user asks for a fresh, differentiated, non-generic interface.
---

# First Principles UI

## Overview

Use this skill to turn a category convention into a deliberate interface choice. The goal is not visual weirdness. The goal is to find the hidden assumption in a category, decide whether it is false for this product, then redesign the workflow around the better premise.

## Workflow

### 1. Name the category default

Before designing, identify:

- The incumbent interface shape: list, feed, form, calendar, search box, dashboard, wizard, canvas, chat, map, etc.
- The assumed primary action: type, search, scroll, select, confirm, compare, configure, upload, ask, approve, log.
- The assumed user state: focused, motivated, patient, expert, consistent, solitary, rational, willing to read.
- The copied feature race: more filters, more views, more integrations, more notifications, more settings.

Do not start by styling the same old shape.

### 2. Pick the strongest inversion

Use one primary move, at most two.

**Niche depth**
Use when a specific audience experiences the category differently from the mass market. Replace the generic structure with one that matches their cognition, context, or constraints.

Example move: tasks are not text rows for ADHD users, they are visual time blocks with duration and icons.

**Technology primitive reset**
Use when new technology changes the cheapest or most natural input/output. Make the new primitive the interface foundation, not a button bolted onto the old flow.

Example move: food logging starts with camera capture, not manual search and selection.

**No-shame tracking**
Use when the category assumes users need pressure, guilt, streaks, red warnings, or perfect compliance. Design around real behavior and recover gracefully from misses.

Example move: a nutrition tracker expects missed targets, models trends, and adapts instead of punishing the user.

**Synchronized ritual**
Use when the work is usually solitary but motivation, accountability, or retention improves through shared cadence. Make the shared moment part of the workflow, not an optional community tab.

Example move: everyone in a cohort does the same workout on the same day, so absence becomes visible.

### 3. Redesign the primitive screen

For the primary screen or flow, define:

- New default object: block, photo, trend, cohort, command, timeline, checklist, simulation, map, queue, workspace.
- New default action: capture, adjust, resume, compare, join, approve, drag, scan, annotate, decide.
- What becomes the exception path: manual entry, correction, settings, advanced filters, historical views.
- What to remove: copied dashboards, guilt states, busy feature panels, redundant tabs, generic onboarding, decorative novelty.

The first viewport should make the inversion obvious through structure, not explanatory copy.

### 4. Build or specify concretely

When implementing UI, turn the decision into actual controls, layout, states, and data examples. Include:

- A primary screen that embodies the chosen inversion.
- Empty, loading, success, error, and correction states where relevant.
- Realistic sample data, not placeholder lorem ipsum.
- Interaction details for the new primitive.
- Accessibility and responsive behavior.

When only giving design direction, output the hidden assumption, chosen inversion, key screens, primary interactions, and risks.

## Guardrails

- Do not make the UI distinctive by adding decorative chaos. Distinction must come from workflow structure.
- Do not keep the old category flow and add the new idea as a secondary button.
- Do not use social pressure for sensitive, private, or high-stakes work without clear consent and control.
- Do not remove feedback if the user needs it for safety, finance, health, compliance, or irreversible actions.
- Keep conventional patterns where they reduce cognitive load: navigation, forms, permissions, destructive actions, accessibility affordances.
- If building a frontend, verify the result in a browser or simulator when tooling is available.

## Output Pattern

Use this compact structure when explaining the design:

```text
Category default:
Hidden assumption:
Chosen inversion:
Primary screen:
Core interaction:
What was removed:
Risks:
Implementation notes:
```
