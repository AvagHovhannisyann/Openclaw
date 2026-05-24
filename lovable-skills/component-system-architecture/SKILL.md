---
name: component-system-architecture
description: Use when designing or refactoring UI into reusable components, tokens, patterns, and maintainable design-system architecture.
---

# Component System Architecture

## Goal
Build a scalable component system that ships fast and stays consistent.

## Method
1. Define primitives: color, type, spacing, radius, elevation, motion tokens.
2. Build semantic components:
   - buttons, inputs, cards, nav, modals, tables.
3. Establish variants and states (default, hover, focus, disabled, loading, error).
4. Enforce composability over one-off components.
5. Document usage and anti-patterns.

## Rules
- No hardcoded arbitrary values when token exists.
- Accessibility states required for all interactive elements.
- Avoid deep component nesting without value.

## Output
- Component inventory
- Token + variant matrix
- Refactor checklist
