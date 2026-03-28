# Villegas Skill — Eval Suite

Eval cases for testing the villegas-skill's two core workflows and two subagents.

## Structure

```
evals/
├── README.md                  # This file
├── run-evals.md               # Instructions for running evals
├── cases/
│   ├── content-creation/      # Content Creation workflow evals
│   │   ├── 01-organic-spanish.md
│   │   ├── 02-brand-collab-english.md
│   │   ├── 03-own-product-launch.md
│   │   ├── 04-event-mystery-campaign.md
│   │   └── 05-non-video-format.md
│   ├── content-audit/         # Content Audit workflow evals
│   │   ├── 01-generic-hook-audit.md
│   │   ├── 02-strong-content-audit.md
│   │   ├── 03-brand-integration-audit.md
│   │   └── 04-partial-audit-hook-only.md
│   └── edge-cases/            # Edge case evals
│       ├── 01-missing-info-gathering.md
│       └── 02-language-switching.md
└── rubric.md                  # Scoring rubric for all evals
```

## Running Evals

See [run-evals.md](run-evals.md) for instructions on executing eval cases using subagents.
