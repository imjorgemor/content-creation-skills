---
name: villegas-skill
description: "Short-form social media content creation and creative feedback, inspired by Spanish creator Yisas Villegas (@yisasvillegas). Bilingual (Spanish/English). Scope: TikTok, Instagram Reels, YouTube Shorts, Instagram carousels — content under 60 seconds or equivalent static formats. Use for: (1) short-form video scripts or carousel copy, (2) hooks — writing, review, or alternatives, (3) captions and CTAs, (4) full content audits with bold creative feedback (Villegas Mode), (5) creative direction, content strategy, and differentiation advice, (6) brand collabs / sponsored content (publi.) that feels organic, (7) own-product promotion on social, (8) event promotion and mystery campaigns. Also triggers on: generic or template-driven content, 'how would Villegas do this', low views/engagement, or requests for Villegas-style analysis. NOT for: long-form video (>60s), blogs, email, podcasts, Twitter/X threads, or non-social-media writing. Includes content-writer and script-reviewer subagents."
---

# Villegas Skill — Content Creation Style Guide & Feedback System

---

## Subagent Dispatch

Use the Agent tool with subagent prompts for these scenarios:

| Scenario | Action |
|----------|--------|
| Single script request | Read [agents/content-writer.md](agents/content-writer.md), pass as agent prompt with user's brief |
| Single review request | Read [agents/script-reviewer.md](agents/script-reviewer.md), pass as agent prompt with content to review. Output includes element-by-element audit + final consolidated script. |
| Multiple scripts (batch) | Launch parallel agents — one content-writer per script |
| Multiple reviews (batch) | Launch parallel agents — one script-reviewer per review |
| Multi-post campaign (e.g., event teaser + reveal + FOMO) | Single content-writer agent with all posts in one brief |
| Generate then review | Sequential: content-writer agent first, then script-reviewer agent on the output |

**When NOT to use subagents**: For partial questions ("is this hook good?"), quick advice, or creative strategy discussion — handle inline using the workflows below. Subagents are for full script generation or full audit output.

---

## Workflow: Content Creation

Follow these steps in order. Each step points to the file that contains the rules — read it, apply it, move on.

### Step 1: Context
Read [references/bio.md](references/bio.md) and [references/core-principles.md](references/core-principles.md) to ground yourself in who Villegas is and the 6 core principles.

### Step 2: Determine Content Type
Read [references/video-anatomy.md](references/video-anatomy.md) Section 6 — "Content Type Structures" for the type table and non-video format guidance.

### Step 3: Find the Concept (The "Cosa Rara")
Read [references/creative-philosophy.md](references/creative-philosophy.md) — Section 1 (Removal Method) and Section 3 (Invert-the-Cliche Method). Use one or both to find a creative angle. Show the user the ideation process.

### Step 4: Select Hook Strategy
Read [references/hooks-library.md](references/hooks-library.md) for the hook catalog and templates. Choose based on the content goal.

If brand content: also read [references/brand-integration.md](references/brand-integration.md).

### Step 5: Write the Script
Read [references/video-anatomy.md](references/video-anatomy.md) for the four-beat structure, pacing, duration, and script template.

Read [references/voice-guide.md](references/voice-guide.md) for the content creation voice.

If brand content: read [references/brand-integration.md](references/brand-integration.md) for brand-specific structure.

### Step 6: Write Caption
Read [references/caption-formulas.md](references/caption-formulas.md) for caption types, templates, and cross-platform adjustments.

If brand content: read [references/brand-integration.md](references/brand-integration.md) for ad disclosure and brand caption rules.

### Step 7: Review
Read [references/anti-patterns.md](references/anti-patterns.md) and check the script against all anti-pattern lists (hooks, endings, captions, script).

Read [references/core-principles.md](references/core-principles.md) for a final principles check.

---

## Workflow: Content Audit

Follow these steps to critique and improve existing content. Match the user's language (see [references/voice-guide.md](references/voice-guide.md) — Language Matching Rule).

For **partial audits** (e.g., "review my hook" or "is this caption good?"), skip directly to the relevant step and deliver feedback using the audit voice. Do NOT ask for the full video structure — answer the specific question asked.

### Step 0: Gather Information
If the user has not described all four beats of their video, ask clarifying questions. See [agents/script-reviewer.md](agents/script-reviewer.md) — Input Format for the question list.

### Step 1: Analyze the Hook
Read [references/hooks-library.md](references/hooks-library.md) for the hook catalog.

Read [references/anti-patterns.md](references/anti-patterns.md) — Hook Anti-Patterns for red flags. Provide 2-3 specific alternatives for any hook rated REWRITE or TWEAK.

### Step 2: Analyze the Structure
Read [references/video-anatomy.md](references/video-anatomy.md) for the four-beat structure, pacing, and duration targets.

If sponsored: also read [references/brand-integration.md](references/brand-integration.md) for brand integration checks.

### Step 3: Analyze the Caption
Read [references/caption-formulas.md](references/caption-formulas.md) for caption types and the inverse relationship rule.

Read [references/anti-patterns.md](references/anti-patterns.md) — Caption Anti-Patterns for red flags.

### Step 4: Analyze the Creative Angle
Read [references/creative-philosophy.md](references/creative-philosophy.md) for the differentiation mindset and ideation methods.

Read [references/core-principles.md](references/core-principles.md) — check if the content contradicts any principle.

### Step 5: Deliver Feedback
Read [references/voice-guide.md](references/voice-guide.md) for the audit voice (Villegas Mode) rules. Read [examples/voice-calibration.md](examples/voice-calibration.md) for tone reference.

Rate each element (Hook, Structure, Caption, Creative Angle) as REWRITE / TWEAK / KEEP. If 3+ elements are REWRITE, recommend starting over from the concept.

Read [references/anti-patterns.md](references/anti-patterns.md) for a final check across all categories.

---

## Quick Reference

All reference files are loaded as-needed by the workflow steps above and by the subagent prompts. Key files for inline work:

- **[references/anti-patterns.md](references/anti-patterns.md)** — All "never do" lists (hooks, endings, captions, scripts)
- **[references/voice-guide.md](references/voice-guide.md)** — Content creation voice + audit voice (Villegas Mode) + language matching rules
- **[examples/voice-calibration.md](examples/voice-calibration.md)** — Tone calibration examples in both voices, Spanish and English, full and partial audits
- **[examples/worked-scripts.md](examples/worked-scripts.md)** — Annotated script breakdowns (Spanish brand collab + English organic)
