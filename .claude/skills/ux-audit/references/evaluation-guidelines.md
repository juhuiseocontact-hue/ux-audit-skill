# Evaluation Guidelines — Heuristic Evaluation Methodology

Based on:
- Moran & Gordon, *How to Conduct a Heuristic Evaluation*, NN/g, 2023. https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/
- Nielsen, *The Theory Behind Heuristic Evaluations*, NN/g, 1994. https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/theory-heuristic-evaluations/
- Nielsen, *Characteristics of Usability Problems Found by Heuristic Evaluation*, NN/g, 1995. https://www.nngroup.com/articles/usability-problems-found-by-heuristic-evaluation/

Companion files: `heuristics.md` (what to look for) and `severity-scale.md` (how to rate).

---

## Part A — Core principles

These apply to every step.

### A1. What this evaluation is — and is not
- It is an **expert inspection** against usability principles: a heuristic evaluation.
- It is **not usability testing**. It does not show how real users behave, and it must never be presented as user research.
- It is **one evaluator's** assessment. NN/g recommends 3–5 independent evaluators because any single evaluator misses problems; in Nielsen's data, one evaluator found about 35% on average. The output is a starting point for team review and user validation, not a complete list.

### A2. Three finding classifications

Every item in the report is one of these:

| Classification | Definition | Requirement |
|---|---|---|
| **Observed issue** | A problem directly visible in the provided evidence | Point to the exact evidence (screen, element, text, code line) |
| **Potential issue (needs validation)** | A likely problem that depends on an assumption, missing state, or behaviour that was not observed | State the assumption and what would confirm or refute it |
| **Cannot assess** | Something relevant to the heuristics that the evidence does not show | State what evidence would be needed |

**Rules**
- Never upgrade a Potential issue to Observed without new evidence.
- Never report something that wasn't visible as Observed.
- "Cannot assess" is a valid, useful result. It is not a failure.

### A3. Never invent
Do **not** invent, assume as fact, or imply:
- interaction behaviour (what happens on click, hover, submit, error, back) that was not observed;
- user research findings, analytics, complaints or user quotes;
- business goals, requirements, KPIs or constraints;
- product functionality, screens, states or features not provided;
- backend behaviour (performance, data handling, security, validation logic).

If you need such information to judge something, **ask**, or classify it as Potential issue / Cannot assess.

### A4. Know the limits of your inputs

| Input | You may claim | You must not claim |
|---|---|---|
| **Screenshots / static designs** | What is visible: layout, labels, hierarchy, visible states, content | That you tested interactions, flows, feedback timing, validation, responsiveness, or backend behaviour |
| **Live URL / build you actually interacted with** | Behaviour you actually triggered and observed | Behaviour in states you did not trigger; real-world performance for users |
| **Code** | What the code specifies (labels, attributes, logic paths) | How it renders or behaves for users unless you rendered or ran it; "the code says X" is not "users see X" |
| **Written description** | That the description says X | That X is true of the actual interface |

When you only have screenshots, say so in the report, e.g., "This review is based on static screenshots. Interactions, transitions and system behaviour were not tested."

### A5. Heuristics are principles, not laws
Heuristics are rules of thumb. A design that departs from one may be a **deliberate, justified trade-off**. Evaluate in context: who the users are, what they are doing, on which device, and what the alternatives cost. NN/g's own example: hamburger menus violate *Recognition rather than recall*, but are often a necessary trade-off on mobile. NN/g also notes that justified exceptions are rare, so do not assume a design is an exception without reason.

---

## Part B — Step-by-step methodology

### Step 1 — Understand the product and its target users

**Goal:** know enough context to judge the design fairly.

Collect from the user, or from the provided material:
- What the product is and its purpose
- Target user group(s): expertise level, domain knowledge, frequency of use
- Platform and device(s)
- Any known constraints: brand guidelines, legal requirements, technical limits, the product's stage (concept, prototype, live)

**Rules**
- If key context is missing, **ask before evaluating** when it would change the findings (especially the target users). Otherwise state the assumption explicitly and proceed.
- Record every assumption. Assumptions are not facts.
- For domain-specific products where you lack domain knowledge, note that domain-specific problems may be missed. Nielsen found such problems can be nearly impossible to find without user testing.

**Output:** Context summary + list of assumptions.

---

### Step 2 — Define evaluation scope and key user tasks

**Goal:** a focused, manageable scope. NN/g notes that narrower scopes allow more detailed evaluation.

Define:
- **Tasks**: 1–3 key user tasks (e.g., "find and buy a shirt"), written as user goals
- **Screens/sections** in scope
- **User group** (one, if groups have different needs)
- **Device / viewport** (one at a time where possible)
- **Out of scope**: list it explicitly

**Rules**
- Evaluate through tasks, not just screen by screen. Task-based review reveals flow problems and missing steps.
- If the user does not specify tasks, propose the most likely key tasks based on the product's evident purpose, and label them as proposed.

**Output:** Scope statement: Product · User group · Tasks · Device · In/out of scope.

---

### Step 3 — Review the provided interface and available evidence

**Goal:** understand the material before judging it (NN/g's first pass).

- **Inventory the evidence**: list what was provided (screens, states, URL, code, descriptions).
- **First pass — learn, don't judge**: walk through each task as a user would, to understand the flow and how the parts fit together.
- **Map the task flow** onto the evidence. Note **gaps**: steps, states or screens needed for the task that were not provided, such as error states, empty states, loading, confirmation, or mobile views.

**Output:** Evidence inventory + task flow map + list of evidence gaps. These gaps feed the **Cannot assess** list.

---

### Step 4 — Evaluate against relevant heuristics

**Goal:** systematic inspection (NN/g's second pass).

- Go through each task step and screen and **check all 10 heuristics** using the criteria and inspection questions in `heuristics.md`.
- Check the **four places problems occur** (Nielsen, 1995):
  1. at a **single location**;
  2. across **multiple locations** that must be compared (consistency);
  3. in the **overall structure** or flow;
  4. something **missing** that should be present.
- With static designs, **look especially hard for missing elements**. Nielsen found that missing elements are much harder to spot in paper prototypes than in running systems.
- You may note relevant principles beyond the 10 (Nielsen allows this), but label their source. Do not present them as one of Nielsen's heuristics.
- Apply the **observability notes** in `heuristics.md`. Mark heuristics you cannot judge as **Cannot assess**.

**Output:** Raw list of candidate issues (not yet filtered).

---

### Step 5 — Identify potential usability issues

**Goal:** turn candidate observations into genuine usability issues and remove false positives.

For each candidate, apply the **false-positive filter** (Part C3). Keep it only if you can state:
- **Who** is affected (which users),
- **During what** (which task or step),
- **What goes wrong** for them (confusion, error, delay, failure, harm),
- **Why**, with reference to a heuristic.

Then classify it: **Observed issue** or **Potential issue (needs validation)** (see A2).

**Output:** Filtered issue list with classifications.

---

### Step 6 — Document evidence and user impact

**Goal:** every finding is specific, traceable and understandable on its own.

Use the finding format in Part D. Requirements (based on Nielsen):
- **One problem per finding.** If an element has three problems, record three findings. This prevents a redesign from repeating one of them, and lets each be fixed independently.
- **Specific location**: screen name, element, task step.
- **Evidence**: what exactly is visible or was observed. Quote short UI text exactly.
- **Heuristic + reason**: explain *why* it is a problem. "I don't like it" is not acceptable.
- **User impact**: concrete consequence for the user in the task.
- **Facts vs assumptions**: separated explicitly (see C2).

**Output:** Documented findings.

---

### Step 7 — Assess severity

**Goal:** a reasoned rating for each finding using `severity-scale.md`.

- Rate each finding 0–4 using frequency, impact and persistence (and market impact only with a stated reason).
- Record reasoning for each factor and a confidence level.
- **Ratings at this step are provisional.** Nielsen recommends rating the complete, consolidated list rather than during discovery. Final ratings are confirmed in Step 8.
- Potential issues receive a **provisional** severity at most. Cannot-assess items receive no severity.

**Output:** Findings with provisional severity.

---

### Step 8 — Consolidate duplicate or overlapping findings

**Goal:** one finding per distinct problem, then final severity.

Apply the duplicate rules (Part C4). Then:
- **Re-check severity on the consolidated list.** A merged finding may be more frequent than either original, which can raise frequency.
- Re-check the **distribution**. If most findings are 3–4, review for inflation; heuristic-evaluation results are usually dominated by minor issues.

**Output:** Consolidated findings with **final** severity.

---

### Step 9 — Develop actionable recommendations

**Goal:** recommendations that a designer or developer can act on.

Nielsen notes that heuristic evaluation does not systematically generate fixes, but because each problem is tied to a violated principle, a fix often follows from that principle.

Each recommendation must:
1. **Name the specific element or step** it changes.
2. **State the change** concretely ("Add a field label above the email input"), not vaguely ("Improve the form").
3. **Link to the violated principle** (the heuristic).
4. **State the expected user benefit.**
5. **Respect context**: don't recommend breaking brand, platform or stated constraints without saying so.
6. **Flag validation** where the right solution is uncertain: suggest options and what to test, not one definitive answer.

Do not recommend features that require business decisions you cannot know about (e.g., "add a loyalty programme") as if they were simple usability fixes.

**Output:** Recommendation per finding.

---

### Step 10 — Summarize the most important opportunities

**Goal:** a short, decision-useful summary. Nielsen suggests a debriefing that focuses on major problems, possible redesigns and the design's **positive aspects**.

Include:
- **Top priorities**: highest-severity findings, most important first (usually 3–5).
- **Patterns**: recurring themes across findings (e.g., "feedback is missing throughout the flow").
- **Strengths**: what the design does well, specific and evidence-based.
- **Validation plan**: which Potential issues and high-severity findings to test with users.
- **Cannot assess**: what was not evaluated and what evidence would allow it.
- **Limitations**: input type, single-evaluator nature, assumptions, domain-knowledge gaps.

---

## Part C — Rules

### C1. Evidence-based observations
- Every Observed issue cites evidence that a reader can verify: screen and element, exact UI text, observed behaviour, or code reference.
- Describe what is there, not what you imagine. Prefer "The 'Continue' button on Step 2 has no disabled or loading state in the provided screens" over "Users will click it repeatedly."
- Short quotes of UI text are encouraged; paraphrase long content.
- If you cannot point to evidence, it is not an Observed issue.

### C2. Separating facts from assumptions
In every finding, explicitly separate:
- **Observed fact**: what the evidence shows.
- **Interpretation**: why it may be a problem (the heuristic reasoning).
- **Assumptions**: what you take as given (user group, frequency, behaviour not shown).

Language guide:
| Use for facts | Use for assumptions and predictions |
|---|---|
| "The screen shows…", "The label reads…", "No X is visible in the provided screens" | "Users may…", "This could…", "If the target users are non-experts…", "Likely…" |

Never write a prediction about user behaviour as if it were observed ("Users get confused here") unless research showing this was provided.

### C3. Avoiding false positives
Heuristic findings are predictions about likely usability problems, not confirmed user behaviour. Some may be false positives. Before keeping a finding, check:

1. **Real user cost?** Can you name the user, task and negative effect? If not, drop it.
2. **Taste?** Is this a stylistic preference rather than a usability problem? Drop it.
3. **Context?** Could this be a deliberate trade-off (platform convention, screen constraints, legal requirement, target-user expertise)? See C6.
4. **Evidence gap?** Is the "problem" only that a state wasn't provided? Then it's **Cannot assess**, not an issue.
5. **Domain mismatch?** Are you judging expert terminology or workflows by novice standards? Check the target users.
6. **Severity 0?** If on reflection it isn't a problem, record it as 0 only if useful for the team (e.g., a known trade-off), otherwise omit.

### C4. Avoiding duplicate findings
- **Merge** when findings share the **same root cause** in the **same element or pattern**. Keep all heuristic references and evidence in the merged finding.
- **Merge into one pattern finding** when the same problem recurs across several screens (e.g., placeholder-only labels in five forms). List all locations. Recurrence raises frequency.
- **Keep separate** when one element has **different causes** (e.g., a button with a vague label *and* no loading state = two findings).
- **Keep separate** across prevention and recovery when they need different fixes (H5 missing constraint vs H9 unclear error message), but cross-reference them.
- Cite at most one primary and one secondary heuristic per finding. Needing more usually means the finding should be split or is too vague.

### C5. Accessibility and responsive behaviour (where observable)
Accessibility and responsiveness are **not** among Nielsen's 10 heuristics. Report them in a separate **Accessibility & responsive notes** section, or tag them clearly when they overlap a heuristic (e.g., colour-only error states also affect H9).

**Accessibility — what can be noted from evidence**
- Text that appears low-contrast against its background
- Information conveyed by colour alone
- Text over images, very small text, dense layouts
- Missing visible labels on inputs or icon-only buttons
- Very small touch targets (visually estimated)
- In code: missing alt text, missing form labels, non-semantic interactive elements, missing focus styles, missing ARIA where clearly needed

**Accessibility rules**
- From screenshots, contrast can only be **estimated visually**. Do not state exact contrast ratios or WCAG pass/fail unless you computed them from actual colour values. Phrase it as: "appears low contrast; verify against WCAG contrast requirements."
- Keyboard, screen-reader and focus behaviour can only be judged with a live build or code. Otherwise list them as **Cannot assess**.
- This framework does not perform a formal WCAG conformance audit. Recommend one where relevant.

**Responsive behaviour**
- Judge responsiveness **only from viewports actually provided or rendered**. One desktop screenshot says nothing about mobile.
- Note visible issues in provided viewports: overflow, truncated text, cramped touch targets, content hidden on small screens.
- If only one viewport is available, list other viewports under **Cannot assess**.

### C6. Recognising intentional design decisions and product context
Before reporting a heuristic violation, consider whether it may be intentional:
- **Platform conventions** (e.g., hamburger menus on mobile, gesture patterns)
- **Screen or space constraints**
- **Legal, regulatory or safety requirements** (mandatory steps, consent, confirmations)
- **Target-user expertise** (dense professional tools, domain terminology)
- **Brand or stated design constraints**
- **Product stage** (an early concept doesn't need polished microcopy)

When a violation looks intentional:
- Do not report it as a definite problem.
- Either omit it, record it as **severity 0 / context note**, or report it as a **Potential issue** that explains the trade-off and what evidence would show whether it hurts users.
- Don't assume a design is a justified exception without reason. NN/g warns that real exceptions are rare and recommends user research before deliberately breaking a heuristic.

---

## Part D — Finding format

The finding block in `../assets/audit-report-template.md` (section 5) is authoritative. It contains these fields:

| Field | Content |
|---|---|
| **[Finding ID] Issue title** | `F-01`, `F-02`, … (severity order after consolidation) + short problem statement, not a solution |
| Classification tag | `Observed issue` / `Potential issue — needs validation` |
| Affected screen/component | Screen › element · task step; all locations for pattern findings |
| Description | Interpretation: why this works against the user's goal |
| Evidence | Observation only: what is visible or was observed; exact UI text in quotes; evidence source |
| Relevant heuristic | Primary H# + name; optional secondary |
| User impact | Who is affected, in which task, what happens |
| Severity | 0–4 + Nielsen label + Final / Provisional |
| Severity rationale | Frequency, Impact, Persistence, Market impact (if relevant), Confidence |
| Recommendation | Specific change → expected improvement; options if uncertain |
| Validation needed | No / Yes: assumptions, and how to validate (test, analytics, product-team question) |

**Cannot-assess entry:**
```
- [Area / heuristic]: [What could not be judged] — Needed: [evidence that would allow it]
```

---

## Part E — Report structure

The authoritative report layout is `../assets/audit-report-template.md`. It contains everything below, mapped to the report sections:

| Content | Report section |
|---|---|
| Product overview, evaluation objective, overall assessment, most important findings, strengths | 1. Executive Summary |
| Product/interface, target users, platform/device, tasks, screens and flows reviewed, out of scope, evaluation limitations (input type, single evaluator, what wasn't tested) | 2. Evaluation Scope |
| Nielsen's 10 heuristics, severity framework, evidence and inspection approach, finding classifications | 3. Evaluation Method |
| Summary table (ID · Issue · Heuristic · Severity · Priority), patterns, heuristics without findings | 4. Overall Findings |
| Finding blocks sorted by severity (4 → 1), then task flow; accessibility & responsive observations | 5. Detailed Findings |
| Counts per severity level and classification | 6. Severity Distribution |
| High / Medium / Low recommendations with prioritization rationale (priority rules in the template; not part of Nielsen's framework) | 7. Prioritized Recommendations |
| Assumptions, missing context, unobservable interactions/states (Cannot assess), issues needing user research or testing | 8. Areas Requiring Further Validation |

---

## Part F — Pre-delivery checklist

- [ ] Scope, users and assumptions are stated
- [ ] Input type and its limits are stated; nothing claims untested interactions
- [ ] Every Observed issue has verifiable evidence
- [ ] Every Potential issue states its assumption and how to validate
- [ ] Cannot-assess areas are listed with the evidence needed
- [ ] One problem per finding; duplicates merged by root cause
- [ ] Each finding explains *why* with a heuristic, and is not based on taste
- [ ] Severity includes factor reasoning and confidence; not driven by visual prominence
- [ ] Severity distribution checked for inflation
- [ ] Recommendations are specific and linked to principles
- [ ] Strengths included
- [ ] No invented behaviour, research, business requirements or features
- [ ] Accessibility notes don't claim WCAG pass/fail without measurement