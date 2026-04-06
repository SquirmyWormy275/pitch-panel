# pitch-panel

Startup pitch competition judging simulator. Simulates a calibrated judging panel with adversarial fact-checking.

## Usage

Talk naturally about judging, scoring, rehearsal, or Q&A prep. Or use these triggers:

- "run the panel" - Full field scoring with sensitivity analysis
- "rehearse" / "practice pitch" - Panel reactions to pitch content
- "drill me" - Interactive adversarial Q&A simulation
- "objection bank" / "Q&A prep" - Full question bank with prepared answers
- "elevator pitch" - Score your 60-second pitch
- "review my [business plan / slides / summary]" - Deliverable scoring
- "competition day" - Day-of strategy and contingencies
- "score history" - Track improvement across sessions
- "calibrate" / "workshop feedback" - Feed in real human feedback
- "build personas" / "setup personas" - Interactive persona construction
- "walk me through setup" - Guided first-time onboarding

## Config

All competition-specific configuration lives in the `config/` directory:

- `config/competition.md` - Format, timing, rules
- `config/personas.md` - Judge personas + Adversary
- `config/rubric.md` - Scoring categories
- `config/competitors.md` - Competitive field
- `config/objections.md` - Question bank
- `config/your_startup.md` - Your company context
- `config/score_history.md` - Score log

## Setup

First-time users: read `setup/ONBOARDING.md` for guided configuration.
Persona building: read `setup/PERSONA_BUILDER.md` for interactive persona construction.

## Rules

- Every activation ends with a RIGOROUS FACT-CHECK REPORT. No exceptions.
- Adversary scores NEVER mix into panel rankings. Two separate tracks.
- Never fabricate competitor intel. Score conservatively on unknowns.
- If a config file is empty, warn the user and suggest running onboarding.
