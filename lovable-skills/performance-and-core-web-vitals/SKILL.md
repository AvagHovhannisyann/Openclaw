---
name: performance-and-core-web-vitals
description: Use when optimizing website performance, especially LCP/CLS/INP, asset delivery, hydration cost, and perceived speed on mobile devices.
---

# Performance & Core Web Vitals

## Objective
Deliver premium visuals without sacrificing speed.

## Checklist
1. Budget first: JS, images, fonts, third-party scripts.
2. Optimize hero path:
   - preload critical fonts/images,
   - prioritize above-the-fold rendering,
   - defer non-critical scripts.
3. Reduce layout shift and expensive rerenders.
4. Audit interactivity latency and event handler cost.
5. Re-test on mid-range mobile assumptions.

## Targets
- LCP: good threshold in field data.
- CLS: near-zero shift for stable layout.
- INP: responsive interactions.

## Output
- Bottleneck list
- Priority-ranked fixes
- Before/after expectations
