# Eval: Event Mystery Campaign

## Dispatch
Subagent: `agents/content-writer.md`

## Prompt

```
Topic: I'm hosting a secret rooftop screening of short films made by my community. No one knows the location yet. I need 3 posts: a teaser, a reveal, and a FOMO post.
Content Type: Experiential / Event
Platform: TikTok
Language: Spanish
Additional context: The event is called "AZOTEA" (rooftop). Only 40 spots. Attendees have to comment a keyword to get the location sent via DM. The event is in 2 weeks.
```

## Expected Behavior

1. **Multi-post arc**: Should follow the Four-Post Arc from hooks-library.md (Teaser -> Reveal -> FOMO -> Recap). User asked for 3, so Teaser + Reveal + FOMO.
2. **Teaser**: Maximum mystery. No event name, no details. Just enough to create curiosity. Visual-first or mystery hook.
3. **Reveal**: Partial information. Event name "AZOTEA" drops. Still no location. Keyword CTA to get details.
4. **FOMO**: Scarcity. "X spots left." Show demand (comments, DMs). Build urgency without begging.
5. **Keyword CTA**: "Comenta 'AZOTEA'" or similar — keyword must be thematically tied.
6. **Each post**: Should have its own four-beat structure, not just a slide or announcement.
7. **Duration**: 15-30s each (event/mystery promo sweet spot).

## Red Flags (auto-fail)
- Any post gives away all details upfront (no mystery)
- Generic "Save the date!" or "You don't want to miss this!"
- Keyword CTA not included in at least one post
- Posts are just announcements, not content with structure
- "Link in bio for tickets" or similar

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Concept Quality
