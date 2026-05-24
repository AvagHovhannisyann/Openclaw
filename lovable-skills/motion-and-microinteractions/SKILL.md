---
name: motion-and-microinteractions
description: Use when adding animations, transitions, and microinteractions to make interfaces feel polished, tactile, and premium.
---

# Motion & Microinteractions

## Intent
Use motion to communicate hierarchy, feedback, and delight.

## Sequence
1. Identify interaction moments: hover, click, load, state change, scroll reveal.
2. Assign motion purpose: orient, confirm, emphasize, or narrate.
3. Pick timing:
   - micro feedback: ~120–220ms,
   - panel/route transitions: ~220–420ms.
4. Use easing that feels natural, not robotic.
5. Add reduced-motion alternatives.

## Constraints
- No constant autoplay motion near forms.
- Avoid stacked animations that compete for attention.
- Keep GPU-heavy effects limited to key moments.

## Output
- Motion map by component
- Timing/easing spec
- Reduced-motion fallback behavior
