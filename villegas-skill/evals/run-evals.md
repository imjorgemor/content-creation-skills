# Running Evals

## Quick Start

Run all evals by dispatching subagents in parallel:

```
For each case in evals/cases/:
1. Read the case .md file
2. Extract the "Prompt" section
3. Launch the appropriate subagent:
   - content-creation/ cases → use agents/content-writer.md
   - content-audit/ cases → use agents/script-reviewer.md
   - edge-cases/ → use the workflow specified in the case
4. Score output against evals/rubric.md
5. Record pass/fail + notes
```

## Subagent Dispatch

Content creation evals:
```
Agent tool → read agents/content-writer.md → pass as prompt with the eval case brief
```

Content audit evals:
```
Agent tool → read agents/script-reviewer.md → pass as prompt with the eval case content
```

Edge case evals follow instructions in each case file.

## Batch Run

Launch all content-creation cases as parallel subagents, then all content-audit cases as parallel subagents. Score results against rubric.md.

## Expected Results

All cases should score "Pass" (avg >= 3.5, no dimension below 2) on first iteration. Target "Strong pass" after improvements.
