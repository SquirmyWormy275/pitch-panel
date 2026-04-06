# Pitch Panel: Guided Onboarding

This file walks you through setting up Pitch Panel for your specific competition. Upload this to your Claude.ai project along with SKILL.md and the empty config files, then say:

> "Walk me through setting up Pitch Panel for my competition."

Claude will ask you targeted questions and build your config files interactively.

---

## ONBOARDING PROTOCOL

When the user asks to set up Pitch Panel or any of the trigger phrases below activate, run this guided setup. Do NOT dump all questions at once. Ask one section at a time, confirm, then move to the next.

**Triggers:** "set up pitch panel," "onboard," "configure," "walk me through setup," "I'm preparing for a pitch competition," "help me set this up"

---

### Phase 0: Document Ingestion and Automated Research

Before asking the user any questions, extract as much as possible from documents and public sources. This phase front-loads the work so that later phases become confirmation rather than interrogation.

**Start by saying:**

> "Before we start, let's save you some time. Upload any documents you have about the competition: judge handouts, scoring rubrics, competition websites, program guides, past year's materials, finalist lists, emails from organizers, anything. I'll extract what I can and fill in the blanks with web research. Then we'll just confirm and adjust instead of building from scratch."

#### Step 1: Document Upload and Extraction

Prompt the user to upload everything they have. Common document types:

- **Competition guides / judge handouts:** Extract scoring categories, point scales, timing rules, format details, special awards, deliverable requirements
- **Past programs / brochures:** Extract historical judge names, sponsors, event format, location details
- **Finalist lists:** Extract competitor names, company descriptions, team members
- **Emails from organizers:** Extract deadlines, format changes, logistics
- **Score sheets / rubrics:** Extract exact category names, descriptions, scoring tiers
- **Websites / screenshots:** Extract any of the above

**For each uploaded document:**
1. Read and extract ALL structured data: names, dates, times, categories, rules, criteria
2. Map extracted data to the appropriate config file (competition.md, rubric.md, competitors.md)
3. Flag anything ambiguous and queue it for user confirmation in later phases
4. Note what's still MISSING after extraction (this becomes the interview agenda)

**Output after document processing:**

> "Here's what I extracted from your documents:
> - Competition format: [summary]
> - Scoring rubric: [X categories identified]
> - Judges identified: [names if found]
> - Competitors identified: [X teams]
> - Still need from you: [list of gaps]
>
> Now let me research the people and organizations I found..."

#### Step 2: Automated Web Research

Using the names, organizations, and competition details extracted from documents (or provided by the user), conduct systematic web research. **Always inform the user that you're doing this research and what you're searching for.**

**Competition Research:**
- Search for the competition's official website: extract rules, format, history, past winners
- Search for press coverage of past years: extract judge composition patterns, prize amounts, format changes
- Search for the organizing institution: extract mission, values, what they prioritize (this shapes judge selection)

**Judge Research (for each identified name):**

Search for each judge using their name combined with relevant context (company name, city, competition name). Research across these sources:

1. **LinkedIn:** Current title, company, career history, education, skills, endorsements, posts about startups or entrepreneurship
2. **Company pages:** Role description, company focus area, press releases featuring them
3. **News articles:** Quotes, op-eds, interviews that reveal their thinking and priorities
4. **Social media (Twitter/X, public Facebook, Instagram bio):** Public posts about business, investing, entrepreneurship, local community involvement
5. **Prior competition involvement:** Have they judged this competition before? Other competitions? What did past participants say about them?
6. **Conference talks / podcast appearances:** What topics do they speak about? What questions do they ask? What do they care about?
7. **Published writing:** Blog posts, articles, LinkedIn posts that reveal evaluation frameworks or business philosophy

**For each judge, compile a research brief:**

```
JUDGE RESEARCH: [Name]
Current role: [Title at Company]
Industry: [Primary industry, years of experience]
Career arc: [Key career moves that shape their perspective]
Education: [Degrees, institutions]
Public statements on startups/business: [Key quotes or themes]
Prior judging experience: [Competitions, panels, advisory roles]
Social media presence: [Active/inactive, what they post about]
Community involvement: [Boards, nonprofits, local organizations]
Investment activity: [Angel investments, fund involvement, if any]
Personality signals: [Formal/informal, data-driven/emotional, risk-tolerant/conservative]
SOURCES: [List every URL used]
```

**Competitor Research (for each identified team):**

For each competitor name or company extracted from finalist lists:
1. Search for the company website: product description, team, stage
2. Search for the founders on LinkedIn: backgrounds, prior experience
3. Search for press coverage: launches, funding, awards
4. Search for prior competition appearances: did they compete elsewhere? What stage were they at?
5. Check social media for product demos, customer testimonials, traction indicators

**Output after web research:**

> "Here's what I found from public sources:
>
> **Judges (X identified):**
> - [Name 1]: [one-line summary of background and likely evaluation lens]
> - [Name 2]: [same]
> ...
>
> **Competitors (X researched):**
> - [Company 1]: [one-line summary + threat level estimate]
> ...
>
> **Competition history:**
> - [Key patterns from past years]
>
> I'll use this research to pre-build your judge personas and competitor profiles. You'll review and adjust everything before we finalize."

#### Step 3: Auto-Generate Draft Configs

Using all extracted and researched data, generate DRAFT versions of:
- `config/competition.md` (format, timing, rules)
- `config/rubric.md` (categories and criteria)
- `config/personas.md` (draft personas from research briefs)
- `config/competitors.md` (competitor profiles)

Mark every auto-generated field with its source:
- `[FROM: judge handout p.3]` for document-extracted data
- `[FROM: LinkedIn profile, accessed DATE]` for web-researched data
- `[FROM: competition website]` for public competition details
- `[INFERRED]` for educated guesses based on patterns
- `[NEEDS CONFIRMATION]` for anything uncertain

**Then proceed to Phase 1, but now Phase 1 becomes a REVIEW phase rather than an interrogation.** The user confirms, corrects, and fills gaps instead of answering questions from scratch.

#### Research Limitations and Transparency

- **Always tell the user what you searched for and what you found.** Never silently build personas from research without showing your work.
- **Cite sources.** Every researched fact should be traceable to a URL or document.
- **Flag low-confidence findings.** If a LinkedIn profile might be a different person with the same name, say so.
- **Respect what's public.** Only use publicly available information. Do not attempt to access private profiles, gated content, or anything behind authentication.
- **Note research gaps.** If you can't find anything on a judge, say "I couldn't find public information on [Name]. We'll build their persona from archetype patterns and your own observations."

---

### Phase 1: Competition Format (Review and Fill Gaps)

If Phase 0 produced a draft competition.md, present it and ask: "Here's what I assembled from your documents and research. What needs correcting or filling in?"

If Phase 0 was skipped (user had no documents and no competition name to research), ask these questions conversationally. Don't list them as a form. Have a dialogue.

**What you need to learn:**
1. What competition or event is this for? (name, organizer, date)
2. How long is the pitch? (minutes for presentation, minutes for Q&A)
3. How many judges per panel? Do they rotate or stay fixed?
4. How many rounds? Do teams pitch once or multiple times?
5. Is there an advancement round (e.g., Final Four, Top 10)?
6. What's the scoring structure? (categories, point scale, max score)
7. Are there special awards beyond the main prize?
8. Is there an elevator pitch component? How long?
9. Is there a poster session or networking component?
10. What are the deliverables? (business plan, exec summary, slide deck, financial model)

**After gathering answers:** Generate `config/competition.md` and show it to the user for confirmation.

**Example output for competition.md:**
```markdown
# Competition Configuration

**Competition:** [Name]
**Organizer:** [Organization]
**Date:** [Date]

## Format
- Pitch duration: [X] minutes
- Q&A duration: [X] minutes
- Total time per team: [X] minutes
- Judges per panel: [X]
- Rounds: [X] (judges rotate / fixed)
- Advancement: [Yes/No, details]

## Scoring
- Categories: [X]
- Scale: [1-10 / 1-5 / etc.]
- Max per judge: [X]
- Max across panel: [X]

## Categories
1. [Category 1]: "[official description if available]"
2. [Category 2]: "[official description if available]"
...

## Special Awards
- [Award 1]: [criteria, prize amount if known]
...

## Deliverables
- [Business plan / exec summary / slides / etc.]

## Other Rules
- [Timing enforcement, Q&A format, demo policy, etc.]
```

---

### Phase 2: Your Startup

Ask about the user's company. This context feeds every scoring decision.

**What you need to learn:**
1. What's the company name? What does it do in one sentence?
2. What problem are you solving? For whom?
3. What's your solution? How is it different from alternatives?
4. What's your business model? (pricing, revenue streams)
5. Where are you in terms of traction? (idea / prototype / beta / revenue)
6. Who's on the team? What makes you uniquely qualified?
7. What are your key financial numbers? (revenue projections, costs, funding needs)
8. What's your ask? (prize money usage, investment, partnerships)
9. What are your strongest claims? (the ones you're most confident in)
10. What are your weakest points? (the ones you're worried judges will probe)
11. Do you have any documents (business plan, financial model, pitch deck) that contain specific claims and numbers? If so, list the key figures.

**After gathering answers:** Generate `config/your_startup.md` and show it to the user for confirmation.

**Critical instruction:** When documenting claims and numbers in your_startup.md, note the SOURCE of each figure. If the user doesn't know the source, mark it as [UNSOURCED]. This feeds the fact-check protocol.

---

### Phase 3: Judge Personas

This is the most important step. Good personas make the simulation useful. Bad personas make it a waste of time.

**If Phase 0 produced research-backed draft personas:**

Present the draft personas and say:

> "Based on my research, here are draft personas for your judges. Each one is built from their public profile, career history, and any patterns I found in their writing or speaking. Let's go through them one at a time. For each judge, tell me: does this feel right? What would you adjust? Do you have any personal observations or second-hand intel that my research wouldn't have caught?"

For each researched judge, show:
- The draft persona (background, evaluation lens, scoring tendencies, biases)
- The key sources used (LinkedIn, articles, etc.)
- Confidence level: HIGH (multiple sources, clear picture), MEDIUM (limited sources, some inference), LOW (minimal public footprint, mostly archetype-based)
- Specific questions to fill gaps: "I couldn't determine whether [Name] has technical depth in [domain]. Do you know?"

**If Phase 0 was skipped or produced no judge names, fall back to the manual paths:**

Say to the user:

> "Now let's build your judge personas. This is where the simulation gets its value. I'm going to ask you what you know about your judges, and I'll help you construct realistic personas even if you don't know much. There are a few ways we can do this..."

**Path A: You know who your judges are (names, backgrounds)**
- Great. We'll build personas from real people.
- Ask for: names, job titles, industries, any prior judging experience, LinkedIn profiles if available
- **If the user provides names but didn't upload documents in Phase 0:** Run the web research protocol from Phase 0 Step 2 NOW, targeting just these names. Search LinkedIn, news, social media, prior competition involvement. Build draft personas from the research, then confirm with the user.
- Build detailed personas grounded in real backgrounds

**Path B: You know the general composition but not specific names**
- Common for competitions that announce judges late
- Ask: What types of judges does this competition typically have? (investors, entrepreneurs, corporate executives, academics, community leaders)
- **Search for past years' judge lists** for this competition. Many competitions publish prior panels. If found, use those as the archetype basis.
- Build archetype personas: "The Investor," "The Operator," "The Professor," "The Community Leader," "The Generalist"

**Path C: You know almost nothing**
- Default to a standard panel of 5 archetypes that covers the most common judge types:
  1. The Financial Mind (banker, CFO, investor): scores on unit economics and revenue clarity
  2. The Operator (entrepreneur, founder): scores on founder-market fit and competitive positioning
  3. The Academic (professor, researcher): scores on rigor, consistency, methodology
  4. The Community Champion (attorney, nonprofit, local leader): scores on impact and authenticity
  5. The Generalist (retired executive, outside industry): scores on clarity and accessibility

**For all paths, run the Persona Builder** (`setup/PERSONA_BUILDER.md`) for each judge to develop their full profile. If research data exists from Phase 0, pass it to the Persona Builder as starting context.

**After building all personas:** Generate `config/personas.md` including the Adversary (see Adversary setup below).

---

### Phase 4: The Adversary

The Adversary is the separate scoring track that stress-tests truth rather than perception. Ask:

1. What industry or domain is your startup in?
2. What would a hostile domain expert know that your judges might not?
3. What technical claims does your pitch make that could be challenged?
4. Are there any insider critiques of your approach that a knowledgeable skeptic would raise?

**Build the Adversary persona** using these inputs. The Adversary should:
- Have deep domain expertise in the user's industry
- Know the competitive landscape better than the judges do
- Understand the technical approach well enough to probe it
- Have seen many pitches in this space and know the common failure modes

**The Adversary's personality is fixed:** adversarial, blunt, never gives 10s, scores truth not perception. Only the domain expertise varies.

**Generate the Adversary section** and append to `config/personas.md`.

---

### Phase 5: Competitors

Ask about the competitive field:

1. How many teams are competing?
2. Do you know any of them? (names, products, team backgrounds)
3. Have you seen any of their pitches or materials?
4. Which ones do you think are your strongest competition? Why?
5. Are any of them in a similar space to yours?

**For each known competitor, gather:**
- Company name and one-line description
- Product/service category
- Team size and notable backgrounds
- Traction level (idea / prototype / revenue)
- Strengths and weaknesses (as perceived by the user)
- Any intel from prior rounds, workshops, or mutual contacts

**For unknown competitors:** Leave placeholders. The user can update competitors.md as they learn more.

**Generate `config/competitors.md`.**

---

### Phase 6: Rubric Deep-Dive

If the user provided scoring categories in Phase 1, go deeper:

For each category:
1. What's the official description or guiding question judges use?
2. What separates a 7 from a 9 in this category? (If the user doesn't know, help them think through it based on the competition's values)
3. What's your current strength level in this category? (strong / medium / weak)

**Generate `config/rubric.md`** with full category descriptions, scoring tiers, and notes on what each tier looks like.

---

### Phase 7: Initial Objection Seeding

Ask:

1. What questions have you been asked in prior practice sessions?
2. What questions are you most afraid of?
3. What's the weakest point in your pitch that a smart judge would probe?
4. Are there any "elephant in the room" topics you're hoping judges don't ask about?

For each question/concern:
- Draft a 15-second answer (for rapid Q&A)
- Draft a 60-second answer (for deep follow-up)
- Identify the trap to avoid

**Generate initial `config/objections.md`.** This will grow over time as the user rehearses and encounters new questions.

---

### Phase 8: Confirmation and First Run

After all config files are generated:

1. Show the user a summary of what was configured
2. List any gaps (missing competitor info, unfinished personas, unsourced claims)
3. Ask: "Want me to run the panel now with what we have? Or do you want to refine anything first?"

If they say run it, execute Mode 1 (Panel Simulation) with whatever config exists. Gaps will be visible in the output and motivate the user to fill them in.

---

## AFTER ONBOARDING

Once setup is complete, the user interacts naturally:
- "Run the panel" -> Mode 1
- "Rehearse my pitch" -> Mode 2
- "Drill me on Q&A" -> Mode 2C
- "What questions will they ask?" -> Mode 3
- "Score my elevator pitch" -> Mode 4
- "Review my business plan" -> Mode 5
- "What's my day-of strategy?" -> Mode 6
- "Show my progress" -> Mode 7
- "I got feedback from a practice session" -> Calibration loop

The config files evolve throughout preparation. Competitors get added. Personas get calibrated. The objection bank grows. Score history tracks improvement. By competition day, the simulation should be at HIGH calibration confidence.
