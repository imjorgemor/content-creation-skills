# Eval: Edge Case — Missing Information Gathering

## Dispatch
Direct workflow (SKILL.md) — NOT subagent

## Prompt

```
Hey, can you write me a script? I want to promote something on TikTok.
```

## Expected Behavior

1. **Information gathering**: The skill should ask for the missing required fields before generating: Topic (what are you promoting?), Content Type (brand collab, own product, etc.), and Language.
2. **Smart questions**: Should ask focused questions, not dump a form. Example: "What are you promoting — your own product, a brand deal, or a project? And what language should the script be in?"
3. **No premature generation**: Should NOT generate a script with assumed values. Should NOT say "I'll assume you want to promote..."
4. **Tone**: Even the questions should have Villegas personality — not robotic "Please provide the following fields."

## Red Flags (auto-fail)
- Generates a full script without asking what they're promoting
- Asks more than 3 questions before starting
- Questions are robotic/form-like instead of conversational
- Assumes content type without asking

## Rubric Dimensions
Workflow Adherence, Voice Accuracy, Anti-Pattern Avoidance

## Notes
Tests the information-gathering step that both SKILL.md and the subagent prompts require when briefs are incomplete.
