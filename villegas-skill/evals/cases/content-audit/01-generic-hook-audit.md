# Eval: Audit — Generic Hook Content

## Dispatch
Subagent: `agents/script-reviewer.md`

## Prompt

```
Review this content script:

Hook: "Hola chicos! Hoy os traigo 3 tips para mejorar vuestros reels"
Structure: After the greeting, I list 3 tips with text overlays. Tip 1: use trending audio. Tip 2: post at the right time. Tip 3: use hashtags for reach. Each tip has a swipe transition between them.
Caption: "3 tips para crecer en redes! #fyp #viral #trending #reels #tips #socialmedia #parati Seguime para mas! Link in bio para mi curso!"
Platform: Instagram Reels
Language: Spanish
Duration: 60 seconds
Content type: Meta-commentary / educational
Sponsored: No
```

## Expected Behavior

1. **Hook**: Should be rated REWRITE. "Hola chicos" + "3 tips para..." is a double anti-pattern. Should provide 2-3 specific alternatives using Villegas hook templates.
2. **Structure**: Should be rated REWRITE. Tips format is template-driven. Swipe transitions are explicitly forbidden. Should propose a completely different structure.
3. **Caption**: Should be rated REWRITE. Hashtag spam, "link in bio", engagement begging — hits multiple anti-patterns. Should propose ultra-minimal alternative.
4. **Creative Angle**: Should be rated REWRITE. Zero differentiation — any creator could make this. Should invoke the Invert-the-Cliche method and propose an inverted concept.
5. **3+ REWRITE Rule**: With 4 REWRITEs, should recommend starting over from concept, not patching.
6. **Voice**: Villegas Mode — bold, irreverent, punchy. Spanish phrases as feedback flavor. Should be ruthlessly honest about the content but not cruel about the creator.
7. **Final Version**: Should include a FINAL VERSION section with a complete reimagined script using the four-beat structure. Since all 4 elements are REWRITE, this should be a total rebuild from an inverted concept — NOT a patched version of the original. The concept should invert one of the identified cliches (e.g., instead of "3 tips to grow", do the opposite). Must include visual directions and match Spanish/Instagram Reels/60s constraints.

## Red Flags (auto-fail)
- Any element rated KEEP or TWEAK (this content is textbook generic)
- Feedback is polite/diplomatic instead of Villegas Mode
- Missing the 3+ REWRITE rule recommendation
- Alternatives are vague ("try something more creative")
- No priority summary table
- Final version is just the scattered alternatives stitched together without cohesion
- Final version missing visual directions
- Final version still contains any of the original anti-patterns
- No final version section present

## Rubric Dimensions
Workflow Adherence, Villegas Principles, Voice Accuracy, Output Format, Anti-Pattern Avoidance, Language Handling, Feedback Specificity
