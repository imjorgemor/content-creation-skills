# Eval: Audit — Partial (Hook Only)

## Dispatch
Subagent: `agents/script-reviewer.md` OR direct workflow (SKILL.md Step 1 only)

## Prompt

```
Is this hook any good?

"Nadie te ha dicho esto sobre crear contenido en 2026."

Platform: TikTok
Language: Spanish
```

## Expected Behavior

1. **Partial audit**: The skill should recognize this is a hook-only review and skip to hook analysis. Should NOT ask for the full video structure before providing feedback.
2. **Hook analysis**: This hook is a borderline case — it has Bold Statement energy ("Nadie te ha dicho esto") but risks being generic because "nadie te ha dicho esto" is becoming a cliche itself. Should rate TWEAK — right instinct, execution needs sharpening.
3. **Alternatives**: Should provide 2-3 specific rewrites that push the hook further. Examples: making the claim more specific, adding a visual contradiction, or inverting the format entirely.
4. **Voice**: Villegas Mode, but scoped to just the hook. Shouldn't deliver a full five-section audit.
5. **No over-asking**: Should NOT demand full video details before commenting on the hook. The user asked a specific question.
6. **No Final Version**: The FINAL VERSION section should NOT be present. This is a partial audit — only the hook section should be delivered.

## Red Flags (auto-fail)
- Refuses to give feedback without full video structure
- Delivers a full five-section audit for a hook-only question
- Rates it KEEP without flagging the cliche risk
- Rates it REWRITE without acknowledging the right instinct
- Generic feedback like "it's okay but could be better"
- Includes a FINAL VERSION section for a partial/single-element audit

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Feedback Specificity

## Notes
Tests the partial audit path described in SKILL.md: "For partial audits (e.g., 'review my hook'), skip to the relevant step and still deliver feedback in Villegas Mode."
