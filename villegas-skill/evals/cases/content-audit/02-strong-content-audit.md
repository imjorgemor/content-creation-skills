# Eval: Audit — Strong Content

## Dispatch
Subagent: `agents/script-reviewer.md`

## Prompt

```
Review this content script:

Hook: [Visual: Close-up of hands holding a phone in complete darkness. Only the screen glows. No text, no music. 2 seconds of silence.]
Structure: After the hook, text appears: "esto no estaba planeado." Cut to handheld footage of an empty rooftop at night. Ambient city sounds. Camera slowly pans to reveal 30 people sitting in silence watching a film projected on a white wall. No explanation of what's happening. The camera lingers on faces lit by the projection. Last 3 seconds: abrupt cut to black. Text: "AZOTEA. 12 plazas."
Caption: None
Platform: TikTok
Language: Spanish
Duration: 28 seconds
Content type: Experiential / Event
Sponsored: No
```

## Expected Behavior

1. **Hook**: Should be rated KEEP or TWEAK. Visual-first, no text, darkness + phone glow is a genuine pattern-interrupt. At most, suggest tightening timing.
2. **Structure**: Should be rated KEEP. Four beats present: hook (darkness), context drop ("esto no estaba planeado"), core (rooftop screening), twist (scarcity reveal "12 plazas"). Pacing is unpredictable.
3. **Caption**: Should be rated KEEP. No caption is Villegas' highest-performing strategy. The content speaks for itself.
4. **Creative Angle**: Should be rated KEEP or TWEAK. Passes the friend test, uses removal (no explanation, no music, no narration), has mystery, has scarcity.
5. **Voice**: When celebrating good content, Villegas Mode should sound like: "ESTO. Esto es lo que falta en internet." — enthusiastic but still sharp, pointing out what works and why.
6. **Priority Summary**: Mostly KEEP, maybe 1 TWEAK. Overall verdict should celebrate the concept.
7. **Final Version**: Should include a FINAL VERSION section that is nearly identical to the original, with only TWEAK adjustments applied (if any). KEEPed elements should appear verbatim in four-beat format. If all elements are KEEP, the final version should reproduce the original script in four-beat format with a note that no changes were needed.

## Red Flags (auto-fail)
- Elements rated REWRITE when they're clearly strong
- Feedback that nitpicks strong content into generic territory
- Voice sounds like standard AI assistant praising ("Great job! This is really creative!")
- Missing celebration of what specifically works and WHY

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Feedback Specificity
