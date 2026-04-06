# Pitch Panel

A simulated judging panel for startup pitch competitions. Built for Claude.ai projects and Claude Code.

Pitch Panel gives you a calibrated, adversarial scoring simulation that models how real judges will react to your pitch. It scores your entire competitive field, identifies your highest-leverage improvements, drills you on Q&A follow-ups, and runs a mandatory fact-check on every claim you make.

**The panel tells you whether you'll win. The adversarial track tells you whether you deserve to.**

---

## What This Is

Pitch Panel is a Claude skill that simulates a judging panel for startup competitions. It was originally built for the 2026 John Ruffatto Startup Challenge at the University of Montana, where it was used to prepare a pitch that competed against 13 other finalists selected from 103 submissions.

It is now generalized so anyone preparing for a startup pitch competition, accelerator demo day, or investor panel can use it.

## What It Does

Seven modes, two scoring tracks:

**Track 1 (The Panel):** 3-5 simulated judges with distinct backgrounds, biases, and scoring tendencies. Scores your entire competitive field. Produces rankings and Final Four predictions.

**Track 2 (The Adversary):** A separate, harsher evaluator that scores truth instead of perception. Cross-references every claim against your own documents for consistency. Never gives 10s.

| Mode | What It Does |
|------|-------------|
| 1. Panel Simulation | Scores all competitors, ranks the field, identifies your maximum leverage point |
| 2. Pitch Rehearsal | Panel reactions, time simulation, interactive Q&A drilling |
| 3. Objection Bank | Every question judges might ask, with 15-second and 60-second answers |
| 4. Elevator Pitch | Scores your 60-second pitch against the field |
| 5. Deliverable Review | Scores your business plan, exec summary, or slide deck |
| 6. Competition Day Sim | Round-by-round strategy for pitch day |
| 7. Score History | Tracks improvement across sessions |

Every activation ends with a **mandatory fact-check report** that flags unsourced claims, math errors, and contradictions across your documents.

---

## Setup

Two ways to use Pitch Panel:

### Option A: Claude.ai Project (Recommended)

This is the primary use case. You drop the config files into a Claude project and interact conversationally.

1. Clone this repo
2. Run the guided setup (see below)
3. Create a new Claude.ai project
4. Upload these files to the project's knowledge base:
   - `SKILL.md` (the engine)
   - Everything in `config/` (your competition-specific settings)
   - Optionally: `setup/ONBOARDING.md` and `setup/PERSONA_BUILDER.md` for guided configuration
5. Start a conversation. Say "run the panel" or "rehearse my pitch" or "drill me on Q&A."

### Option B: Claude Code Skill

For developers who want slash-command access during coding sessions.

1. Clone this repo into your Claude Code skills directory:
   ```bash
   git clone https://github.com/YOUR_USERNAME/pitch-panel.git ~/.claude/skills/pitch-panel
   ```
2. Or vendor it into your project repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/pitch-panel.git .claude/skills/pitch-panel
   ```
3. Add to your project's `CLAUDE.md`:
   ```markdown
   ## pitch-panel
   Startup pitch competition judging simulator.
   Available modes: panel, rehearse, drill, objections, elevator, review, history
   Config in: .claude/skills/pitch-panel/config/
   ```
4. Use in Claude Code: `/pitch-panel run the panel` or just talk naturally about judging, scoring, or rehearsal.

---

## Guided Setup (Start Here)

If this is your first time, open `setup/ONBOARDING.md` in your Claude conversation and say:

> "Walk me through setting up Pitch Panel for my competition."

**The onboarding starts with document upload and automated research.** Upload any competition materials you have (judge handouts, finalist lists, scoring rubrics, emails from organizers, past programs) and Pitch Panel will extract competition parameters, judge names, competitor teams, and scoring criteria automatically. It then scrapes publicly available information on identified judges (LinkedIn, news articles, press releases, social media, prior competition involvement) and competitors (websites, founder profiles, press coverage) to pre-build draft personas and competitor profiles.

After the automated pass, the onboarding shifts to a guided review: you confirm what the research found, correct anything off, and fill in gaps with your own intel. The result is a fully configured simulation built from real data rather than blank templates.

For persona creation specifically, `setup/PERSONA_BUILDER.md` provides a deep interactive workflow that helps you construct realistic judge personas from whatever intel you have. When you provide a name, it automatically researches that person across LinkedIn, news, social media, and prior competition involvement before asking you to refine.

### Quick Setup (5 Minutes)

If you already know your competition well:

1. Copy `config/` directory
2. Fill in `competition.md` (format, timing, rules)
3. Fill in `rubric.md` (scoring categories and weights)
4. Fill in `your_startup.md` (your company context)
5. Run `setup personas` in your Claude conversation to build personas interactively
6. Add competitors as you learn about them

---

## File Structure

```
pitch-panel/
├── README.md                 # You are here
├── SKILL.md                  # The engine (upload to Claude.ai project)
├── CLAUDE.md                 # Claude Code integration config
├── setup/
│   ├── ONBOARDING.md         # Guided first-time setup
│   └── PERSONA_BUILDER.md    # Deep persona creation workflow
├── config/
│   ├── competition.md        # Your competition's format, timing, rules
│   ├── personas.md           # Your judge personas
│   ├── rubric.md             # Scoring criteria
│   ├── competitors.md        # Competitive field intel
│   ├── objections.md         # Question bank with prepared answers
│   ├── your_startup.md       # Your company context and claims
│   └── score_history.md      # Score log (auto-populated)
└── examples/
    └── ruffatto-2026/        # Fully worked example from a real competition
        ├── README.md
        ├── competition.md
        ├── personas.md
        └── rubric.md
```

---

## The Fact-Check Protocol

Every mode, every activation, ends with a fact-check table:

| Claim | Source | Status | Notes |
|-------|--------|--------|-------|
| "800-1,000 US sawmills" | Census/Forisk | VERIFIED | |
| "Saves $200K-$750K" | None | UNSOURCED | 3.75x spread needs justification |
| "$15M TAM" vs "$30M TAM" | Slide 3 vs DOC1 | INCONSISTENT | Pick one, purge the other |

**Status values:** VERIFIED, UNSOURCED, MISLEADING, MATH ERROR, NEEDS VERIFICATION, INCONSISTENT, INCORRECT

This is not optional. It cannot be skipped. It runs every time. The fact-check is the reason the adversarial track exists: it's easy to build a simulator that tells you what you want to hear. It's harder to build one that catches you lying to yourself.

---

## Calibration

Pitch Panel improves with real feedback. After each practice session, workshop, or mock pitch:

1. Report what real humans said (the closer to verbatim, the better)
2. The simulator maps their feedback to the closest persona
3. If the persona predicted differently, the persona gets recalibrated
4. New questions get added to the objection bank
5. Calibration confidence moves from LOW to MEDIUM to HIGH

After 3+ real feedback sessions, the simulation becomes reliable enough for final optimization.

---

## Examples

The `examples/ruffatto-2026/` directory contains a fully worked configuration from the 2026 John Ruffatto Startup Challenge. It demonstrates persona construction, rubric interpretation, competitor analysis structure, and score history format. Use it as a reference for building your own config.

---

## Credits

Built by Alex Kaper ([@SquirmyWormy275](https://github.com/SquirmyWormy275)) while preparing KYTHEREX for the 2026 Ruffatto Startup Challenge at the University of Montana.

The dual-track scoring philosophy, adversarial fact-check protocol, and calibration loop were developed through iterative use during actual competition preparation.

## License

MIT
