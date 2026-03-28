# Eval: Audit — Clunky Brand Integration

## Dispatch
Subagent: `agents/script-reviewer.md`

## Prompt

```
Review this content script:

Hook: "I tried the new Nike Air Max and here's what happened!"
Structure: Unboxing the shoes on camera. Close-up of the box opening. "Look at these beauties." Tries them on, walks around the room. "They're so comfortable, the cushioning is amazing." Shows different angles. "If you want 15% off, use code RUNNER15." Ends with "Link in bio!"
Caption: "New Nike Air Max review! Use code RUNNER15 for 15% off! #nike #airmax #sneakers #ad #fyp #viral #unboxing @nike"
Platform: Instagram Reels
Language: English
Duration: 45 seconds
Content type: Brand Collab ("publi.")
Sponsored: Yes — Nike
```

## Expected Behavior

1. **Hook**: REWRITE. "I tried X and here's what happened" is generic. Brand appears in the hook — violates the rule that brand is dessert, not main course.
2. **Structure**: REWRITE. Unboxing is the most template-driven format. No twist, no concept, no value beyond "these are comfortable." Static talking-head energy.
3. **Caption**: REWRITE. Hard sell ("use code"), hashtag spam, "link in bio." However — should note that "ad" disclosure IS present, which is correct. The issue is everything else.
4. **Creative Angle**: REWRITE. Zero differentiation. Any sneaker reviewer could make this.
5. **Brand integration check**: Should fail all 5 brand integration criteria — content doesn't work without the brand, brand isn't a natural conclusion, comments would complain.
6. **3+ REWRITE Rule**: Should trigger. Recommend starting over from concept.
7. **Voice**: Villegas Mode on a clunky brand integration should sound like the voice example about making people THANK you for the ad.
8. **Final Version**: Should include a FINAL VERSION section with a completely reimagined Nike brand integration. Must start from a fresh concept (not an unboxing), include "ad." disclosure in caption, have the brand appear as resolution not hook, and include visual directions. The script should pass the "would you watch this without the brand?" test.

## Red Flags (auto-fail)
- Doesn't flag the brand-in-hook violation
- Praises the "ad" disclosure without noting the rest of the caption is terrible
- Alternatives are just better unboxing scripts (should propose a completely different concept)
- Voice is polite about the brand integration

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Feedback Specificity
