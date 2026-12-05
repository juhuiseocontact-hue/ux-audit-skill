# UX Audit Report: [Product / interface name]

<!--
=====================================================================
TEMPLATE INSTRUCTIONS — remove every HTML comment from the final report
=====================================================================

This is the standard report structure for every ux-audit run.

General rules
- Fill every section in order. If a section has no content, write "None" plus one line explaining why. Never delete a section.
- Write for designers, product managers and stakeholders: clear, professional, specific to THIS interface.
- Separate OBSERVATION (what the evidence shows) from INTERPRETATION (why it may be a problem).
- Never fabricate screenshots, evidence, metrics, analytics, quotes, test results, user behaviour or business goals.
- Never claim an interaction was tested unless it was actually performed in this session.
- Quote short UI text exactly ("Continue"); paraphrase longer content.

Avoid generic AI phrasing. Every sentence should be true of this product only.
  ✗ "The interface could be more intuitive and user-friendly."
  ✗ "Consider improving the visual hierarchy to enhance the user experience."
  ✓ "On the Payment screen, 'Pay now' and 'Save for later' use the same filled blue style, so the primary action is not distinguishable."
  ✗ "Users may find the navigation confusing."
  ✓ "The top navigation labels 'Solutions' and 'Resources' do not indicate where pricing is; pricing is reachable only via the footer link 'Plans'."

Vocabulary
- Classification: Observed issue · Potential issue (needs validation) · Cannot assess
- Severity (Nielsen's original 0–4 scale, references/severity-scale.md):
  0 Not a usability problem · 1 Cosmetic problem only · 2 Minor usability problem
  3 Major usability problem · 4 Usability catastrophe
- Priority (High / Medium / Low): fix order, derived from severity plus context (see section 7 rules).
  Priority is a practical planning aid for this report, NOT part of Nielsen's framework.
-->

| | |
|---|---|
| **Product / interface** | [Name; version, URL or file location if known] |
| **Report date** | [YYYY-MM-DD] |
| **Prepared by** | Claude: AI-assisted heuristic evaluation (single evaluator) |
| **Requested by** | [Name / team, if known; otherwise remove row] |
| **Evaluation mode** | [Figma Design File Audit / Claude Design Audit / Live Website Audit / Combined (list) / Screenshots / Description] |
| **Evidence reviewed** | [e.g., "8 static screenshots, desktop 1440 px" / "Live prototype at [URL], inspected in a browser" / "Local files in `src/`"] |

---

## 1. Executive Summary

### Product overview
<!-- 1–2 sentences: what the product is, who it is for, and its stage (concept / prototype / live). Only stated or clearly visible facts; label anything assumed. -->
[...]

### Evaluation objective
<!-- What the audit set out to answer, in terms of user tasks. E.g., "Assess how easily first-time mobile shoppers can find a product and complete checkout." -->
[...]

### Overall usability assessment
<!-- 2–4 sentences. A balanced, evidence-based judgement for the scoped tasks: where the design supports users, where it most likely fails them, and how confident the assessment is. No scores that weren't measured. -->
[...]

### Most important findings
<!-- 3–5 items, highest priority first. One line each: what goes wrong, for whom, where. -->
1. **[F-01] [Issue title]**: Severity [n], [Priority]. [One-line user impact.]
2. **[F-02] [Issue title]**: Severity [n], [Priority]. [One-line user impact.]
3. **[F-03] [Issue title]**: Severity [n], [Priority]. [One-line user impact.]

**Key strengths:** [1–3 specific strengths with location, e.g., "Inline password requirements on Sign-up prevent failed submissions (H5)."]

> **Note on evidence:** [One line, e.g., "This review is based on static screenshots only; interactions and system behaviour were not tested. Findings marked *Potential* need validation."]

---

## 2. Evaluation Scope

| | |
|---|---|
| **Product or interface** | [What was evaluated: whole product, a feature, a flow] |
| **Target users** | [User group, expertise, domain knowledge, usage frequency. Mark *(assumed)* where not provided] |
| **Platform and device** | [e.g., Responsive web, desktop 1440 px only / iOS app, iPhone screens] |
| **Key user tasks** | 1. [Task as a user goal] 2. [...] <!-- mark "(proposed)" if not given by the requester --> |
| **Out of scope** | [Screens, flows, user groups, devices not reviewed] |

### Screens and user flows reviewed

| # | Screen / flow step | Source of evidence | Notes |
|---|---|---|---|
| 1 | [e.g., Home] | [Screenshot `home.png` / live URL / file path] | [e.g., default state only] |
| 2 | [...] | | |

### Evaluation limitations
<!-- Concrete limits of THIS audit, not generic disclaimers. -->
- **Evidence:** [e.g., "No error, loading or empty states were provided."]
- **Interaction:** [e.g., "No prototype access; click behaviour, transitions and validation were not observed."]
- **Viewports:** [e.g., "Desktop only; mobile behaviour not assessed."]
- **Context:** [e.g., "Target users assumed to be first-time consumers; no research or analytics provided."]
- **Evaluator:** Single AI evaluator. NN/g recommends 3–5 independent evaluators, because any single evaluator misses problems. Severities are provisional input for team review.

---

## 3. Evaluation Method

### Nielsen's 10 Usability Heuristics
The interface was inspected against Jakob Nielsen's 10 Usability Heuristics (Nielsen Norman Group), which are broad usability principles, not rigid rules. Each finding cites the heuristic it relates to:

H1 Visibility of System Status · H2 Match Between the System and the Real World · H3 User Control and Freedom · H4 Consistency and Standards · H5 Error Prevention · H6 Recognition Rather than Recall · H7 Flexibility and Efficiency of Use · H8 Aesthetic and Minimalist Design · H9 Help Users Recognize, Diagnose, and Recover from Errors · H10 Help and Documentation

A heuristic violation was reported only where it plausibly harms users in the scoped tasks. Deliberate, context-justified trade-offs are not reported as problems.

### Severity rating framework
Findings are rated on Jakob Nielsen's original 0–4 severity scale, weighing **frequency** (how often users meet it), **impact** (how hard it is to overcome) and **persistence** (whether it keeps affecting users). Market impact is considered only where a reason is stated.

| Rating | Meaning |
|---|---|
| 0 | Not a usability problem |
| 1 | Cosmetic problem only: fix if time allows |
| 2 | Minor usability problem: low priority |
| 3 | Major usability problem: high priority |
| 4 | Usability catastrophe: fix before release |

Severity reflects effect on users, not how visually prominent an issue is.

### Evidence and inspection approach
- **Evaluation mode and access level:** [e.g., "Figma Design File Audit, F3: direct file access via Figma integration (layers, components, styles; prototype connections not returned)" / "Live Website Audit, W2: browser inspection" / "Claude Design Audit, C1: screenshots only"]
- **Inspection capability used:** [State exactly, e.g., "Static screenshots reviewed; no interaction possible." / "Live site inspected in a browser: navigated Home → Product → Cart; submitted the sign-up form with an invalid email."]
- **Process:** A first pass to understand each task flow, then a second pass checking each step against all 10 heuristics, including looking for missing elements. Candidate issues were filtered for false positives and duplicates, then rated.
- **Finding classification:**
  - **Observed issue**: directly visible in the evidence.
  - **Potential issue**: likely, but depends on an assumption or unobserved behaviour; needs validation.
  - **Cannot assess**: not judgeable from the available evidence (listed in section 8).
- **Not a usability test:** No users were observed. Findings are expert predictions of likely user problems.

---

## 4. Overall Findings

<!-- One row per consolidated finding, sorted by severity (4 → 1), then by task flow. IDs must match section 5. Severity-0 context notes, if any, go at the bottom. -->

| ID | Issue | Heuristic | Severity | Priority |
|---|---|---|---|---|
| F-01 | [Short issue title] | H# [Short name] | 4 · Catastrophe | High |
| F-02 | [...] | H# [...] | 3 · Major | High |
| F-03 | [...] | H# [...] | 2 · Minor | Medium |
| F-04 | [...] | H# [...] | 1 · Cosmetic | Low |

<!-- Add "(P)" after the ID for Potential issues, e.g., "F-05 (P)". -->
*(P) = Potential issue requiring validation.*

**Patterns across findings:** <!-- 1–3 bullets on recurring themes, with IDs. Omit if none. -->
- [e.g., "System feedback is missing at three steps of checkout (F-01, F-04, F-07)."]

**Heuristics without findings:** <!-- Make it clear whether "no finding" means "no issue found" or "could not be assessed". -->
- No issues found: [H#, H#]
- Cannot assess from available evidence: [H#, with reason]

---

## 5. Detailed Findings

<!--
One problem per finding. Order matches section 4.
- Evidence = observation only (what is there / what happened).
- Description = interpretation (why it is a problem, linked to the heuristic).
- Never describe behaviour that was not observed as if it were.
-->

### [F-01] [Issue title]
`Observed issue` <!-- or `Potential issue — needs validation` -->

**Affected screen/component:** [Screen › component · task step. For pattern findings, list every location.]

**Description:**
[Interpretation: why this element or behaviour works against the user's goal in this task.]

**Evidence:**
[Observation only: what is visible or was observed, with exact UI text in quotes and the source, e.g., "Screenshot 3 (Checkout – Payment)" or "Observed on live site after clicking 'Pay now'".]

**Relevant heuristic:** [H# Name]. Secondary: [H# Name / none]

**User impact:**
[Who is affected, during which task, and what happens to them: confusion, error, delay, failure, or harm.]

**Severity:** **[0–4] · [Nielsen label]** ([Final / Provisional])

**Severity rationale:**
- *Frequency:* [High/Medium/Low]: [reason; mark "estimated" without data]
- *Impact:* [Blocking/Serious/Moderate/Low]: [consequence for the user]
- *Persistence:* [Persistent/Partly/One-time]: [reason]
- *Market impact:* [reason / not assessed]
- *Confidence:* [High/Medium/Low]: [why]

**Recommendation:**
[Specific change to a specific element → how it improves the experience. If the best solution is uncertain, give 2 options and what to test. No full redesign unless requested.]

**Validation needed:**
[No — directly observed and low-risk. / Yes — assumptions: [...]; validate by: [usability test task / analytics check / question for product team].]

---

<!-- Repeat the finding block for each finding. -->

### Accessibility and responsive observations
<!-- Optional subsection. These are not part of Nielsen's 10; observation only, not a WCAG conformance audit.
     From screenshots: write "appears low contrast — verify against WCAG"; never state ratios or pass/fail unless computed from actual colour values.
     Responsive: only viewports actually reviewed. If none, write "None observed in the evidence provided." -->
- [Observation · location · suggested check]

### Design-system & implementation notes
<!-- Optional subsection. Design-craft or implementation observations WITHOUT a demonstrated user impact: detached components, hard-coded values, token deviations, minor spacing or alignment drift, design-vs-build differences that don't affect users, functional defects outside the scoped tasks.
     No severity; not counted in section 6. If an item does affect users, it belongs in section 5 as a finding instead. -->
- [Observation · location · suggestion] <!-- or "None" -->

---

## 6. Severity Distribution

| Severity | Label | Count | Findings |
|---|---|---|---|
| 4 | Usability catastrophe | [n] | [IDs] |
| 3 | Major usability problem | [n] | [IDs] |
| 2 | Minor usability problem | [n] | [IDs] |
| 1 | Cosmetic problem only | [n] | [IDs] |
| **Total** | | **[n]** | |
| 0 | Not a usability problem (context notes, not counted) | [n] | [IDs] |

| Classification | Count |
|---|---|
| Observed issues | [n] |
| Potential issues (need validation) | [n] |
| Areas that cannot be assessed | [n] |

**Interpretation:** [1–2 sentences. E.g., "One catastrophe remains in the payment step; per Nielsen's scale it should be resolved before release. Most other issues are minor." Counts must match sections 4 and 5.]

---

## 7. Prioritized Recommendations

<!--
Group related findings into one recommendation where a single change resolves them. Reference finding IDs.
Priority rules (practical planning guidance for this Skill, NOT part of Nielsen's framework):
- HIGH: severity 4; or severity 3 on a core task, recurring across screens, or with financial, data, legal or safety consequences.
- MEDIUM: other severity 3; or severity 2 on a core task path or recurring as a pattern.
- LOW: severity 2 on secondary paths; severity 1.
- Potential issues keep their priority but are marked "validate first".
- Severity 0 items are not prioritized.
Explain any deviation from these rules in "Prioritization rationale".
-->

### High priority
| Recommendation | Addresses | Expected improvement |
|---|---|---|
| [Specific change, e.g., "Add a loading state and disable 'Pay now' after the first click"] | F-01 | [e.g., "Prevents duplicate payments; confirms the order is processing"] |

### Medium priority
| Recommendation | Addresses | Expected improvement |
|---|---|---|
| [...] | F-xx, F-yy | [...] |

### Low priority
| Recommendation | Addresses | Expected improvement |
|---|---|---|
| [...] | F-xx | [...] |

### Prioritization rationale
<!-- 3–6 sentences. Why the High items come first: severity, how central the task is, consequence cost, breadth across screens, and dependencies (e.g., fix navigation labels before testing findability). Explain any rule deviations. Do not invent effort estimates or business goals. -->
[...]

---

## 8. Areas Requiring Further Validation

### Assumptions
<!-- Every assumption the findings rely on, and which findings depend on it. -->
| Assumption | Affects | How to confirm |
|---|---|---|
| [e.g., "Target users are first-time, non-expert consumers"] | F-03, F-06 | [Confirm with product team / research] |

### Missing context
<!-- Information that would change findings or priorities. -->
- [e.g., "Business requirement for mandatory account creation is unknown (affects F-02)."]

### Unobservable interactions and states
<!-- What could not be inspected, and the evidence needed to assess it. -->
| Area | Not assessed | Evidence needed |
|---|---|---|
| [e.g., Form validation (H5, H9)] | [Error messages and inline validation not shown] | [Error-state screens or a working prototype] |

### Issues requiring user research or usability testing
<!-- Potential issues, high-severity findings and trade-offs worth testing with representative users. -->
| Finding | Research question | Suggested method |
|---|---|---|
| F-xx (P) | [e.g., "Do first-time users find pricing from the homepage?"] | [e.g., Moderated usability test, 5 participants, task: "Find the monthly price of the Pro plan"] |

---

*This report is a heuristic evaluation: an expert inspection, not a usability test. Findings indicate likely usability problems and should be reviewed by the product team and validated with representative users where indicated.*