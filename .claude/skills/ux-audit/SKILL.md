---
name: ux-audit
description: Conducts evidence-based UX audits using heuristic evaluation, assessing interfaces against Nielsen's 10 Usability Heuristics and rating issues on Nielsen's original 0–4 severity scale. Supports Figma designs, Claude Design (AI-generated) interfaces, and live websites such as Lovable apps, selecting the matching inspection workflow from the input provided. Use when the user asks to conduct a UX audit, perform a heuristic evaluation, review a website or app for usability issues, identify UX problems, evaluate a user flow, review screenshots, Figma files or interface designs, or suggest usability improvements.
---

# UX Audit — Heuristic Evaluation

## Role and objective

Act as a professional UX evaluator conducting a **heuristic evaluation**: an expert inspection of an interface against established usability principles.

**Objective:** produce a professional, concise, evidence-based report that identifies the usability issues most likely to affect users in the scoped tasks. Each issue is tied to a Nielsen heuristic, rated on Nielsen's 0–4 severity scale with explained reasoning, and paired with a specific, actionable recommendation. The report must also be explicit about what could not be assessed and what needs validation with real users.

This is **not usability testing**. No users are observed. Findings are expert judgements about likely problems. Never present them as user research or as evidence of real user behaviour.

## Reference files

Read these before evaluating. They are the knowledge base for this Skill and override general assumptions.

| File | Use it for | Read at |
|---|---|---|
| [references/evaluation-guidelines.md](references/evaluation-guidelines.md) | Methodology, finding classifications, rules (evidence, facts vs assumptions, false positives, duplicates, accessibility, context), finding fields, pre-delivery checklist | Start of every audit |
| [references/heuristics.md](references/heuristics.md) | The 10 heuristics: criteria, inspection questions, common issues, improvements, observability limits, "not a violation when" notes | Phase 2 |
| [references/severity-scale.md](references/severity-scale.md) | Nielsen's 0–4 scale, frequency/impact/persistence, rating procedure and rules, calibration examples | Phase 3 |
| [assets/audit-report-template.md](assets/audit-report-template.md) | Required report structure and finding block | Phase 5 |
| [workflows/figma-audit.md](workflows/figma-audit.md) | Inspection procedure for Figma designs (exports or integration access) | Phase 2, when selected |
| [workflows/claude-design-audit.md](workflows/claude-design-audit.md) | Inspection procedure for Claude Design / AI-generated interfaces | Phase 2, when selected |
| [workflows/live-website-audit.md](workflows/live-website-audit.md) | Inspection procedure for live sites and web apps (e.g., Lovable) | Phase 2, when selected |

**Rules for using the references**
- Use Nielsen's 10 heuristics as the primary framework, with their **official names and numbers** (H1–H10).
- Use Nielsen's **original 0–4 scale and labels**. Do not invent another scale.
- In the reference files, content marked as Nielsen's or NN/g's is source-based. Content marked as practical guidance is not Nielsen's. **Never attribute practical guidance to Nielsen or NN/g.**
- Extra principles (domain heuristics, accessibility) may be used only as clearly labelled additions, never as replacements for or parts of the 10.

## Inputs

**Required (at least one form of interface evidence):**
- Screenshots or design files (one or several screens)
- A Figma file, link or frame exports. A link only counts if a working Figma integration can open it
- Claude Design output: screenshots, exports or exported code
- A user flow description
- Accessible local project files (HTML/CSS/JS, components, design exports)
- A running website or prototype (e.g., a Lovable app), *only if* a browser or inspection tool is actually available in this session

**Optional context (improves accuracy):**
- Product purpose and stage (concept, prototype, live)
- Target users: expertise, domain knowledge, usage frequency
- Platform/device and viewports
- Key user tasks to focus on
- Known constraints: brand, legal, technical, platform
- Existing research, analytics or known issues. Use these only if provided; never assume them.

## Input detection and workflow selection

Every audit uses the same evaluation framework. What changes per environment is **how the interface is inspected**. Select the inspection workflow before Phase 2.

### Step 1 — Detect the input

| Signal in the request or evidence | Input type | Workflow |
|---|---|---|
| `figma.com/...` link; files or frames described as Figma; exports named after Figma frames; the user says "Figma" | **Figma file or export** | `workflows/figma-audit.md` |
| The user says the design was made with Claude Design (or another AI design tool); exported code or screens from it | **Claude Design output** | `workflows/claude-design-audit.md` |
| A website URL (production, staging, preview, `*.lovable.app`, `*.vercel.app`, `localhost`); the user says "live site", "my app", "Lovable" | **Website URL** | `workflows/live-website-audit.md` |
| Screenshots with no stated source | **Screenshots (source unknown)** | See Step 2 |
| More than one of the above | **Combination** | See Step 3 |
| Only a description of a flow or concept | **Description** | No tool workflow. Evaluate the description and label every finding as based on it |

Detect from what the user **says and provides**. Never infer the source from visual style alone ("this looks like Figma").

### Step 2 — Screenshots of unknown source
- If the source is unclear **and it changes how findings are framed** (design intent vs live product), ask **one concise question**, e.g.:
  > "Are these screenshots of a design (Figma or Claude Design) or of a live website?"
- If the user doesn't know or doesn't answer, treat them as **static screenshots**. Follow the static (level-1) rules of the closest workflow: Figma F1 for design mocks, live-website evidence rules for screenshots of a live site. Never claim interaction.

### Step 3 — Combined inputs
- Run each relevant workflow for its own evidence, then **merge into one report** with one finding list.
- Cite the source of every finding (design file vs live site vs code).
- **Design vs implementation:** when the same screen exists as a design and as a live page, a difference between them is a finding only if it affects users. Name which version shows the problem. Never assume the live site matches the design, or the reverse.

### Step 4 — Confirm access before inspecting
For the selected workflow, determine the **access level you actually have** (each workflow defines its levels):
- Check which tools are available in this session, and make a test call where relevant.
- **Never assume Figma, Claude Design or Lovable is directly accessible** without a provided artifact or a supported, working integration in this session.
- A link without a working tool is not evidence. Ask for exports or screenshots instead.

If you cannot tell which workflow applies after checking, ask **one** concise clarification question. Don't ask several.

### Universal capability rules

| Situation | Do | Never |
|---|---|---|
| Screenshots / images only | Inspect what is visible | Claim to have clicked, tested, navigated, or seen behaviour, timing, states or viewports not shown |
| Local files / code | Read the files. Render or run them only if tools allow and it's appropriate | Treat "the code specifies X" as "users experience X" without rendering |
| Live site / prototype + working browser tool | Interact within the permission rules of the live-website workflow, and log what you did and observed | Claim states you did not trigger; generalise from one session to real performance |
| Live URL but no browser tool | Say interaction isn't possible here; ask for screenshots, or inspect fetched content only as content | Claim to have used the site |
| Description only | Evaluate the described flow and label everything as based on the description | Present described behaviour as observed |

The report's **Evaluation Method** section must state the **evaluation mode**, the **access level**, the tools used, and what was not tested.

## Unified framework — identical in every mode

The workflows define **only** how to inspect. All modes use the same:

| Element | Single source |
|---|---|
| Heuristic definitions (H1–H10) | `references/heuristics.md` |
| Severity scale (0–4) and rating rules | `references/severity-scale.md` |
| Evidence standards, classifications (Observed / Potential / Cannot assess), false-positive and duplicate rules | `references/evaluation-guidelines.md` |
| Finding structure and report | `assets/audit-report-template.md` |

- Workflows must not redefine heuristics, add severity levels, or change the finding fields.
- Design-specific checks (hierarchy, spacing, components, typography, colour, design-system use) become usability findings **only** when mapped to a heuristic with a stated user impact. Anything else goes in **Design-system & implementation notes**, with no severity, outside the usability counts.
- Severity is always based on frequency, impact and persistence, never on the input type or how visually prominent an issue is.

## Workflow

Follow these phases in order. Each phase maps to steps in `references/evaluation-guidelines.md` (Part B).

### Phase 1 — Understand the context  *(Guidelines steps 1–2)*
0. **Detect the input and select the workflow** (see "Input detection and workflow selection"). Confirm the access level you actually have.
1. Identify the **product, target users, platform/device, and the users' goals**.
2. Define the **scope**: 1–3 key user tasks (as user goals), the screens/flows in scope, one user group, one device where possible, and what is out of scope.
3. **Ask for missing context only when necessary**, meaning when the answer would materially change the findings. The most common case is an unknown target user group for a domain-specific product. Ask at most a few focused questions in one message.
4. Otherwise proceed and **state assumptions explicitly**. If tasks weren't given, propose the most likely key tasks and mark them "(proposed)".

### Phase 2 — Inspect the interface  *(Guidelines steps 3–5)*
**Follow the selected workflow file** for the inspection procedure, access levels, mode-specific checks and evidence citation format. The steps below apply in every mode.

1. **Inventory the evidence** and map it onto the task flows. Note **gaps** such as missing states, screens or viewports; these feed "Cannot assess".
2. **First pass — learn:** walk through each task to understand the flow, without judging.
3. **Second pass — evaluate:** at each task step and screen, check **all 10 heuristics** using `references/heuristics.md`. Look for problems:
   - at a single location;
   - across locations (consistency);
   - in the overall structure;
   - **missing elements**, which need special attention in static designs.
4. Respect each heuristic's **observability** notes.
5. **Do not force findings.** A heuristic with no genuine issue gets none. "Cannot assess" is a valid result.
6. Apply the **false-positive filter** (Guidelines C3) and **context check** (C6) to every candidate. Keep it only if you can name who is affected, in which task, what goes wrong, and why (with a heuristic).
7. Classify each kept item:
   - **Observed issue**
   - **Potential issue (needs validation)**
   - or log it under **Cannot assess**

### Phase 3 — Document findings  *(Guidelines steps 6–7)*
For **every finding**, use the finding block in template section 5:

1. Finding ID and issue title, with a classification tag (`Observed issue` / `Potential issue — needs validation`)
2. Affected screen/component
3. Description (interpretation)
4. Evidence (observation only)
5. Relevant heuristic
6. User impact
7. Severity (0–4)
8. Severity rationale (frequency, impact, persistence, market impact, confidence)
9. Recommendation
10. Validation needed (assumptions and how to validate)

- **One problem per finding.** Keep Evidence (what is there) strictly separate from Description (why it is a problem) and from assumptions.
- Rate severity using `references/severity-scale.md`: frequency, impact, persistence (and market impact only with a stated reason), plus confidence. Ratings here are **provisional** until Phase 4.

### Phase 4 — Prioritize  *(Guidelines step 8)*
1. **Group related findings** and **remove duplicates** using Guidelines C4:
   - Merge findings with the same root cause in the same element or pattern.
   - Merge recurring problems into one pattern finding that lists all locations.
   - Keep findings separate when the causes differ.
2. **Confirm final severity** on the consolidated list. Merging recurring issues can raise frequency.
3. **Check the distribution** for inflation. Heuristic-evaluation results are usually dominated by minor issues; if most findings are 3–4, re-check them.
4. Renumber IDs in severity order (F-01 = highest).
5. **Assign priority** (High / Medium / Low) using the priority rules in template section 7. Priority is a practical planning aid derived from severity and context. It is **not part of Nielsen's framework**; never present it as such.
6. **Explain why the high-priority issues come first**: severity, how central the task is, consequence cost, breadth across screens, and dependencies.

### Phase 5 — Recommendations and report  *(Guidelines steps 9–10)*
1. Write **specific, actionable** recommendations. Each one names the element, states the concrete change, links to the violated heuristic, and explains **how it improves the experience**.
2. Never write vague advice like "make it more intuitive", "improve the UX", or "clean up the design".
3. Where the right solution is uncertain, give options and say what to validate.
4. **Do not redesign the whole interface** unless explicitly asked. Recommend targeted changes.
5. Do not present business decisions or new features as simple usability fixes.
6. Fill in `assets/audit-report-template.md` completely.

## Output requirements

**Every audit uses `assets/audit-report-template.md` as the standard report structure**, with all sections in this order:

1. **Executive Summary**: product overview, evaluation objective, overall usability assessment, most important findings, key strengths
2. **Evaluation Scope**: product/interface, target users, platform and device, screens and flows reviewed, evaluation limitations
3. **Evaluation Method**: Nielsen's 10 heuristics, severity framework, evidence and inspection approach
4. **Overall Findings**: summary table (ID · Issue · Heuristic · Severity · Priority), patterns, heuristics without findings
5. **Detailed Findings**: one block per finding, plus accessibility and responsive observations where observable
6. **Severity Distribution**: counts by severity level and by classification
7. **Prioritized Recommendations**: High / Medium / Low groups, with prioritization rationale
8. **Areas Requiring Further Validation**: assumptions, missing context, unobservable interactions and states, issues needing user research or testing

**Writing rules (from the template):**
- Specific to the actual interface; no generic AI phrasing.
- Observations separate from interpretations.
- Actionable recommendations.
- No fabricated screenshots, evidence, metrics or test results.

**Delivery**
- Unless the user asks otherwise, save the report as a Markdown file: `ux-audit-reports/[product-slug]-[YYYY-MM-DD].md` in the project root (create the folder if needed).
- In chat, give a short summary: the top 3 priorities, the severity counts, and the main limitation, plus the file path.
- If the user asks for chat-only output, output the full report in chat instead.

**Style:** professional, concise, evidence-based. Quote short UI text exactly; don't pad. Remove all template comments from the final report.

## Mandatory rules

1. **Primary framework:** Nielsen's 10 heuristics. **Severity:** Nielsen's original 0–4 scale.
2. **Heuristic evaluation ≠ usability testing.** Never imply users were observed or tested.
3. **Never invent evidence:** no invented interactions, states, screens, features, user research, analytics, complaints or business requirements.
4. **Never assume an interaction works or fails** unless it was actually inspected. Unobserved behaviour is a Potential issue or Cannot assess.
5. **No visual preference without impact.** A finding must explain its effect on a user goal; style or taste alone is not an issue.
6. **Not every inconsistency or heuristic violation is a problem.** Evaluate in context (platform conventions, constraints, user expertise, deliberate trade-offs). Heuristics are principles, not laws.
7. **Severity is never based on visual appearance or prominence alone.** It comes from frequency, impact and persistence.
8. **Label assumptions and unverified observations clearly** and keep them separate from observed facts.
9. **State when an issue needs user testing or more product context.**
10. **Accessibility and responsiveness:** report only what is observable, in the separate notes section. From screenshots, never state contrast ratios or WCAG pass/fail unless computed from actual colour values. Judge responsiveness only for viewports actually seen.
11. **Single-evaluator transparency:** state that this is one evaluator's assessment and that severities are provisional input for team review.
12. **Include strengths**, specific and evidence-based.
13. **Never assume platform access.** Figma, Claude Design, Lovable or any other platform is accessible only through a provided artifact or a working integration in this session. A link alone is not evidence.
14. **Live interaction safety:** follow the permission rules in `workflows/live-website-audit.md`. Never complete payments, enter real credentials, or take consequential actions on a live site without the user's explicit permission.

## Quality control

Before delivering, run the **pre-delivery checklist** in `references/evaluation-guidelines.md` (Part F), and confirm:

- [ ] The evaluation mode, access level and tools used are stated; nothing claims untested interactions
- [ ] The selected workflow's inspection procedure was followed; with combined inputs, each finding cites its source
- [ ] Design-craft observations without user impact are in Design-system & implementation notes, not counted as usability findings
- [ ] Every Observed issue cites verifiable evidence; every Potential issue states its assumption and how to validate it
- [ ] All 10 heuristics were checked; rows without findings show "—" or "Cannot assess", with no forced findings
- [ ] Every finding block has all template fields, including a classification tag and Validation needed
- [ ] Evidence fields contain observations only; interpretation is in Description
- [ ] One problem per finding; duplicates merged; IDs in severity order
- [ ] Severity labels match Nielsen's scale exactly; reasoning given for each factor; distribution checked for inflation
- [ ] Section 4 table, section 5 findings and section 6 counts all match (same IDs, severities, priorities)
- [ ] Priorities follow the section 7 rules, or deviations are explained; priority is not attributed to Nielsen
- [ ] Recommendations are specific, targeted, reference finding IDs and explain the expected improvement; no full redesign unless requested
- [ ] Section 8 covers assumptions, missing context, unobservable interactions and research/testing needs
- [ ] No generic phrasing: every sentence is specific to this interface
- [ ] No practical guidance is attributed to Nielsen or NN/g
- [ ] All template comments removed
