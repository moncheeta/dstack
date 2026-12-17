---
name: design-review
description: Design or review a visual interface, terminal or graphical, by rendering the real thing, stressing it with worst-case data, comparing options side by side and proposing a short ranked list. Use for "design review", "redesign this" or before presenting any visual change.
disable-model-invocation: true
---

# Design review

Judge what renders, never what the code suggests.

## Method

1. **Render the real thing.** Run the actual program at its real size and capture it: screenshots, or frames for motion. Look at every capture before showing it and fix what looks off without being asked.
2. **Stress it.** Very long names and paths, wide and right-to-left scripts, emoji, nothing at all, far too many items, multi-line errors, the slowest data, the smallest real size (80x24 for a terminal).
3. **Compare side by side.** Before and after, or option against option, on the same screen, size and data.
4. **Propose little.** A short list ranked by impact, each item one before-and-after picture and one sentence. Offer two or three distinct directions only when the choice is a matter of taste.
5. **Build only what is picked,** then render and compare again.

## Checklist

- **Hierarchy:** the most important thing reads first; one focal point per view.
- **Alignment:** everything sits on one grid; edges line up.
- **Spacing:** consistent steps; related things closer than unrelated ones.
- **Colour:** carries meaning, one meaning per colour everywhere; enough contrast to read in every theme the interface supports.
- **Type:** few sizes and weights; nothing clipped or mid-word truncated without a marker.
- **States:** empty, loading, error, overflow and disabled all designed, not left to chance.
- **Consistency:** the same thing looks and behaves the same in every place it appears.
- **Motion:** has a purpose, is short and calm, and never hides state.
- **Input:** every action reachable from the keyboard; focus always visible.
- **Wording:** short labels, the user's words, no internal jargon.

Report each problem with its capture, the checklist item it breaks, and the proposed fix.
