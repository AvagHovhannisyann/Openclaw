---
name: premium-3d-web-foundation
description: Use when creating a premium website or app UI with 3D visuals, immersive sections, and high-end interactions. Not for simple text-only pages or low-compute prototypes.
---

# Premium 3D Web Foundation

## Goal
Design and build cinematic, performant 3D-first interfaces that feel premium while staying usable.

## Workflow
1. Define visual concept: mood, lighting style, material language, camera behavior.
2. Choose 3D strategy by budget:
   - Low: layered 2D + subtle parallax.
   - Medium: lightweight WebGL scene + selective effects.
   - High: full hero scene + scroll-linked storytelling.
3. Build structure: clear content hierarchy before visual effects.
4. Add 3D progressively: hero first, then supporting sections.
5. Provide graceful fallback for low-end devices and reduced-motion users.

## Non-negotiables
- Keep text readable over 3D backgrounds.
- Primary CTA always visible within first viewport.
- Respect `prefers-reduced-motion`.
- Avoid effects that hurt form completion or navigation.

## Output format
- Concept summary
- Scene plan per section
- Implementation checklist
- Fallback plan
