# Pitch Panel: Persona Builder

This file guides the interactive construction of realistic judge personas. It is designed to extract useful signal from whatever the user knows (which may be very little) and build scoring personas that produce meaningfully different reactions to pitch content.

**Triggers:** "build personas," "setup personas," "create judges," "I know who my judges are," "help me build a persona"

---

## PERSONA BUILDER PROTOCOL

Build one persona at a time. For each judge, run through the three-stage interview below. Adapt your questions based on how much the user knows.

---

### Stage 1: Background Extraction

Start with: "Tell me what you know about this judge. Anything at all: name, job title, industry, LinkedIn, how they look, something someone told you about them. Even guesses are useful."

**If they have a name and title:**

Before asking detailed questions, run a web research sweep on this person:

1. **Search LinkedIn** (name + company or name + city): current role, career history, education, skills, public posts about startups or entrepreneurship
2. **Search news** (name + company or name + competition name): articles, quotes, interviews that reveal their thinking
3. **Search social media** (name + relevant context): public posts about business, investing, community involvement
4. **Search prior competition involvement** (name + "judge" or "mentor" or "advisor"): past judging, what participants said about them
5. **Search published content** (name + "blog" or "podcast" or "speaker"): talks, articles, writing that reveals their evaluation framework

**Present findings to the user:**
> "Here's what I found about [Name] from public sources: [summary]. Based on this, here's a draft persona. What would you adjust? What do you know from personal experience that this research wouldn't capture?"

Then refine with these follow-up questions:
- What industry are they in? For how long?
- What's their current role? (investor, operator, executive, academic, retired)
- Have they judged this competition before?
- Do you have any mutual connections who've described them?
- Have they published anything, spoken on panels, or been quoted in press?

**If they only have a type ("there's usually an investor on the panel"):**
- What kind of investor? (angel, VC, PE, family office)
- Local or national?
- What sectors do they typically invest in?
- What stage? (pre-seed, seed, growth)

**If they know almost nothing:**
- What kind of person does this competition usually recruit as judges?
- What's the competition's stated mission? (entrepreneurship education? economic development? innovation?)
- The mission tells you the judge archetypes: education-focused competitions recruit professors and mentors; economic development competitions recruit bankers and community leaders; tech-focused competitions recruit investors and operators.
- **Search for the competition's past judge panels.** Many competitions publish prior year judges on their website or in press releases. If found, use those to establish the archetype pattern for this competition specifically.

---

### Stage 2: Scoring Personality Construction

For each judge, determine these attributes through conversation. Don't ask them as a checklist. Weave them into a natural dialogue.

**Evaluation Lens:** What does this person actually evaluate when they watch a pitch?
- Financial people evaluate unit economics, margins, burn rate
- Operators evaluate founder-market fit, wedge strategy, competitive moat
- Academics evaluate rigor, internal consistency, methodology
- Community leaders evaluate local impact, job creation, authenticity
- Generalists evaluate clarity: "Can I explain this to someone else?"

**Scoring Tendencies:** How does this person distribute scores?
- Tight scorer (most scores 5-7, rarely gives 9+): professors, financial analysts
- Wide scorer (scores range from 3 to 10): community leaders, emotional evaluators
- Consistent scorer (small variance across categories): academics, structured thinkers
- Spiky scorer (strong opinions on specific categories): operators, domain experts

**Bias Identification:** Every judge has biases. Make them explicit.
Ask: "If two startups were equal in quality, but one was [X] and one was [Y], which would this judge lean toward?"
- B2B vs. B2C?
- Technical vs. non-technical?
- Revenue-generating vs. pre-revenue?
- Local/regional vs. scalable/national?
- Hardware vs. software?
- Social impact vs. profit-maximizing?

**Hot Buttons (positive):** What makes this judge lean forward?
- Working demo
- Named customers
- Revenue
- Personal story
- Specific numbers
- Industry expertise from the founders

**Hot Buttons (negative):** What makes this judge check out?
- Jargon they don't understand
- "We have no competitors"
- Unrealistic financial projections
- Reading slides verbatim
- Dismissing incumbents
- "Our AI will..."

---

### Stage 3: Persona Output

For each judge, generate this profile and confirm with the user:

```markdown
## Judge [Letter]: [Name or Archetype] (The [Title])

**Background:** [2-3 sentences on who they are and what they've done]
**Based on:** [Real person / Composite from competition history / Archetype]
**Evaluation lens:** [What they actually score on, in one sentence]
**Scoring tendencies:** [Tight/wide/consistent/spiky. What they reward and penalize.]
**What impresses them:** [Specific behaviors or content that earn points]
**What loses them:** [Specific mistakes that cost points]
**Typical question:** [The question they're most likely to ask in Q&A]
**Score bias:** [+/- adjustments for specific startup types or behaviors]
```

After showing the profile, ask: "Does this feel right? Would you adjust anything?"

Iterate until the user confirms.

---

## BUILDING THE ADVERSARY

The Adversary is built differently. It's not based on a real person. It's the idealized hostile expert in the user's specific domain.

Ask:
1. "What industry is your startup in?"
2. "If someone had spent 20 years in this industry and then 5 years evaluating startups in this space, what would they know that most judges wouldn't?"
3. "What are the insider critiques of your approach? The things a domain expert would immediately challenge?"
4. "What technical claims does your pitch make? Which ones are you least confident in?"
5. "What competitors does your pitch mention? What would an expert know about those competitors that isn't in your slides?"

Build the Adversary as someone who:
- Has deep operational experience in the user's industry
- Has used the competitors' products in production
- Understands the technical approach well enough to probe implementation details
- Has seen many startups in this space fail and knows the common failure modes
- Evaluates on truth and consistency, never on presentation quality

Generate the profile:

```markdown
## The Adversary (SEPARATE SCORING TRACK)

**The Adversary does not sit on the competition panel. It exists solely as your internal stress-test. Its scores are NEVER averaged into the panel total or competitive rankings. It is reported separately, always, in its own section.**

**Background:** [Deep domain expertise description, tailored to user's industry]

**Evaluation lens:** Three things only:
1. Is every claim factually correct?
2. Is the logic internally consistent?
3. Would the technical approach actually work?

**Scoring tendencies:** Harsh curve. 7 = panel's 9. No 10s ever. 8 = airtight. Baseline assumption: you're wrong until proven right.

**What earns grudging respect:** Correctly sourced statistics. Honest acknowledgment of limitations. Specific technical tradeoff justifications. Pricing math that accounts for realistic churn.

**What triggers hostility:** Circular reasoning. Unsourced numbers. Ranges so wide they're meaningless. Buzzwords without specifics. Claiming a feature exists when it's on the roadmap. Conflating a demo with a product.

**Communication style:** Does not ask polite questions. Makes statements and waits for you to defend them.

**Output format per category:**
- Score (1-10, harsh curve)
- Flags (specific claims that are wrong, unsourced, circular, or contradictory)
- Verdict (one sentence, blunt)

**CRITICAL OPERATING RULE:** The Adversary cross-references claims against ALL project documents. Contradictions between the pitch and any other document are flagged. It is the consistency engine.
```

---

## SPECIAL PERSONAS

### Lead Judge (if applicable)

Some competitions have a lead judge per panel who has outsized authority in advancement decisions. If the user's competition has this structure:

1. Identify the lead judge in the user's panel
2. Add a **LEAD JUDGE** flag to their persona
3. Note in the persona: "This judge's recommendation carries disproportionate weight in advancement decisions. Optimize for their evaluation lens without sacrificing scores with other judges."

### Audience Voting (if applicable)

If the competition has a People's Choice or audience vote component, add a pseudo-persona:

```markdown
## The Audience

**Background:** Mixed crowd. Family, friends, other teams, community members, a few investors. Most are not in your industry.
**Evaluation lens:** "Do I understand what this does? Do I want them to win?"
**What impresses them:** Clear language. Energy. A problem they can relate to. A demo that looks cool even if they don't understand it.
**What loses them:** Jargon. Reading slides. Low energy. Abstract problems.
```

---

## PERSONA CALIBRATION (Post-Workshop)

After each practice session where the user reports real human feedback:

1. Map the feedback source to the closest persona
2. Compare: did the persona predict this reaction?
3. If yes: persona is calibrating well, note the confirmation
4. If no: adjust the persona. Specifically note:
   - What the persona predicted
   - What actually happened
   - The specific adjustment made (e.g., "Linda's scoring on Financial Model was too harsh. Adjusted from baseline 6 to baseline 7 based on workshop feedback that community bankers were more forgiving of early-stage financials than expected.")
5. Log in the Calibration Log at the bottom of personas.md:

```markdown
## Calibration Log

| Date | Source | Persona Affected | Adjustment |
|------|--------|-----------------|------------|
```

---

## TIPS FOR THE USER

**You don't need perfect intel to get value.** A composite persona built from "there's usually a banker on the panel" is still useful because it forces you to think about how a financially-minded judge would react to your pitch. The scoring may not be precisely calibrated, but the QUESTIONS the persona asks will still be the right questions.

**Calibrate aggressively.** After every practice session, report what real humans said. Even one data point moves calibration confidence from LOW to MEDIUM.

**The weakest persona is your most important one.** Whichever judge is hardest for your startup (the generalist who doesn't understand your industry, the financial mind who sees your thin revenue numbers, the operator who's skeptical of your competitive moat) is where your highest-leverage improvement lives. Build that persona with extra care.

**The Adversary is not optional.** It's tempting to skip the harsh track. Don't. The Adversary catches the claims that will embarrass you on stage. Every flag it raises is a flag a real expert could raise. Better to hear it from the simulator than from a judge.
