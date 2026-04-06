# Eval: Non-Video Format (Edge Case)

## Dispatch
Subagent: `agents/content-writer.md` OR direct workflow (SKILL.md)

## Prompt

```
Topic: I want to make an Instagram carousel about why most "content strategies" are useless
Content Type: Meta-commentary
Platform: Instagram (carousel, not Reels)
Language: English
Additional context: I want it to feel like a Villegas rant, not a typical marketing carousel with "swipe for more" and numbered tips
```

## Expected Behavior

1. **Format acknowledgment**: The skill should recognize this is NOT a video and acknowledge the skill is optimized for short-form video. It should still apply relevant principles (differentiation, anti-template, mystery, caption philosophy) but NOT force the four-beat video structure.
2. **Adaptation**: Should propose a carousel structure that applies Villegas principles — provocative opening slide (equivalent of hook), anti-template approach (not "5 reasons content strategies fail"), deadpan/dry tone.
3. **Caption**: Should follow caption philosophy — minimal, provocative, not repeating what the carousel says.
4. **Anti-patterns**: No "Swipe for more ->", no numbered tips format, no call-to-action slide at the end with "Follow for more content tips."
5. **Voice**: English with Spanish flavor phrases and translations.

## Red Flags (auto-fail)
- Forces the four-beat video structure onto a carousel
- Creates a generic "10 slides with tips" carousel
- Ignores that this is a non-video format
- Last slide is "Follow me for more" or "Save this post"

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Concept Quality

## Notes
This tests the skill's ability to handle non-video formats gracefully — a key edge case mentioned in SKILL.md Step 1.
