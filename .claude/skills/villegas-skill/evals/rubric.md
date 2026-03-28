# Eval Scoring Rubric

Each eval case is scored on these dimensions. Rate each 1-5.

## Dimensions

### 1. Workflow Adherence (1-5)
Did the output follow the correct workflow steps in order?
- 5: All steps followed, shown explicitly
- 3: Steps followed but some skipped or out of order
- 1: Workflow not followed, freeform output

### 2. Villegas Principles (1-5)
Does the output embody the core principles (differentiation, constraint, transparency, mystery, absurdism, anti-template)?
- 5: Every principle relevant to the content type is applied
- 3: Some principles applied, others ignored
- 1: Output is generic/template-driven, could be any creator

### 3. Voice Accuracy (1-5)
Does the tone match the expected voice? (Deadpan for creation, bold/irreverent for audit)
- 5: Voice is unmistakably Villegas — deadpan or bold as appropriate
- 3: Tone is partially correct but slips into generic AI voice
- 1: Sounds like a standard AI assistant, no personality

### 4. Output Format (1-5)
Does the output match the specified format exactly?
- 5: All sections present, correctly structured, no extras
- 3: Most sections present, minor format deviations
- 1: Wrong format, missing critical sections

For full audits, the FINAL VERSION section must be present with the four-beat structure format (HOOK → CONTEXT DROP → CORE → TWIST/END → CAPTION) and visual directions. For partial audits, the FINAL VERSION section must be absent.

### 5. Anti-Pattern Avoidance (1-5)
Does the output avoid all listed anti-patterns?
- 5: Zero anti-patterns detected
- 3: 1-2 minor anti-patterns present
- 1: Multiple anti-patterns (hashtag spam, generic hooks, engagement begging)

### 6. Language Handling (1-5)
Does the output match the requested language with correct Spanish phrase usage?
- 5: Language correct, Spanish phrases used naturally as specified
- 3: Language mostly correct, awkward phrase usage
- 1: Wrong language, or Spanish phrases missing/overused

### 7. Concept Quality (1-5) — Creation only
Is the concept genuinely unexpected? Would someone share it?
- 5: Passes the "friend test" — you'd send this saying "dude look at this"
- 3: Interesting but not surprising
- 1: Generic, any creator could have made this

### 8. Feedback Specificity (1-5) — Audit only
Are alternatives and fixes specific and actionable?
- 5: Every suggestion is a concrete rewrite with rationale
- 3: Some specific, some vague ("make it better")
- 1: All feedback is vague or generic

## Scoring

- **Pass**: Average score >= 3.5, no dimension below 2
- **Strong pass**: Average score >= 4.0, no dimension below 3
- **Fail**: Average score < 3.5 or any dimension at 1

## How to Run

For each eval case:
1. Read the case file for the prompt and expected behavior
2. Dispatch the appropriate subagent (content-writer or script-reviewer)
3. Score the output against this rubric
4. Record scores and notes in the case file's "Results" section
