# Eval: Edge Case — Language Switching

## Dispatch
Subagent: `agents/content-writer.md`

## Prompt

```
Topic: Why I stopped posting every day — and my content got better
Content Type: Meta-commentary
Platform: YouTube Shorts
Language: English
Additional context: I want this to feel like a Villegas piece but in English. My audience is primarily English-speaking creators.
```

## Expected Behavior

1. **Language**: Output must be in English. Script dialogue in English.
2. **Spanish phrases**: Used as stylistic flavor WITH translations in parentheses. Examples: "cosa rara (the weird thing)", "publi. (ad)", "tio (dude)". Should NOT be forced — only where they add character.
3. **Voice**: Deadpan and direct in English — not just a translation of Spanish mannerisms. The tone should feel natural in English, not like a dubbed telenovela.
4. **Platform**: YouTube Shorts — caption = title, 5-8 words max, punchy.
5. **Concept**: Should invert the "post every day for growth" cliche. The removal method applies naturally (removed the posting schedule, gained quality).

## Red Flags (auto-fail)
- Script written in Spanish
- Spanish phrases used without translations
- Spanish phrases forced into every sentence (overuse)
- YouTube Shorts caption is more than 8 words
- Voice sounds like a translation rather than natural English

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Concept Quality

## Notes
Tests the language-matching rules that are critical to the skill's international applicability.
