# Workflow: Claude Design Audit

Use this workflow when the evidence is an **interface design generated with Claude Design** (or a similar AI design tool), such as screens, prototypes, or exported code for an interface produced by AI.

This workflow changes **how you inspect** (Phase 2 of `SKILL.md`). It does **not** change the evaluation framework:
- Heuristics: `references/heuristics.md`
- Severity: `references/severity-scale.md`
- Evidence standards, classifications, finding structure: `references/evaluation-guidelines.md`
- Report: `assets/audit-report-template.md`

---

## 1. Do not assume access to Claude Design

**Never assume you can open a Claude Design project.** A project name, description or link is not evidence. Evaluate only what the user actually provides in this session, or what a tool available in this session can verifiably retrieve.

### Supported input methods

| Level | Input | Typical source |
|---|---|---|
| **C1 — Images** | Screenshots or image/PDF exports of the generated screens | User exports or captures the screens |
| **C2 — Exported code** | HTML/CSS/JS or component code of the generated design, provided as files | User exports or hands off the code into the project |
| **C3 — Rendered code** | C2 code that you actually render or run in this session with a browser or headless tool | Only if such a tool exists here and the code runs |
| **C4 — Design system reference** *(optional, combines with C1–C3)* | The design system the output should follow: tokens, colours, type scale, components, brand guidelines | Provided by the user as files or text |
| **C0 — Link or description only** | A share link or a verbal description, with no tool here that can open it | Not inspectable as a design |

**Rules**
- **C0:** say you cannot open the design from here. Ask for screenshots/exports (C1) or exported code (C2). If the user only wants feedback on a described concept, evaluate the description and label every finding as based on the description.
- If a tool in this session **can** read the shared design (it is listed and a test call succeeds), treat what it returns as C1 or C2 evidence, depending on its content. Cite the tool as the source.
- Use the richest available level for each check, and cite the source of each finding.

---

## 2. Inspection capability by input

| Aspect | C1 Images | C2 Code (unrendered) | C3 Rendered code | Cannot verify from any |
|---|---|---|---|---|
| **Visual hierarchy** | Yes, visually estimated | Partly: inferred from styles, not seen | Yes, as rendered | Real user attention |
| **Information architecture** | Visible navigation, labels, grouping, content order on the screens provided | Navigation structure, routes and pages in code | Navigation actually clickable | Users' mental models; findability for real users |
| **Component consistency** | Visual similarity | Component reuse vs one-off markup, shared classes/tokens | Same, plus rendered differences | Consistency with screens not provided |
| **Typography and colour** | Visual consistency; contrast **estimated** | Exact values; contrast **calculable** from declared colours | Exact computed values | Rendering on all devices |
| **Design system application** | Visual match to C4, if provided | Token, class and component use vs C4 | Same | Without C4: compliance cannot be judged, only internal consistency |
| **Screen-to-screen consistency** | Across provided screens | Across provided files | Across rendered screens | Screens not provided |
| **Interactions and states** | **None**: only states captured in images | Designed logic in code (what *should* happen), not observed | Observed behaviour of the prototype only | Real backend, data, performance, production behaviour |
| **Responsive behaviour** | Only captured viewports | Breakpoints and layout rules in code | Observed at viewports you actually set | Devices not tested |
| **Accessibility** | Visual signals only | Semantics, labels, alt text, ARIA, focus styles **in code** | Plus keyboard and focus order, if testable | Screen-reader experience, unless tested with one |

**Key principle.** An AI-generated design is a **design artefact**, even when it is clickable or built from code. Its data, content and behaviour may be placeholders. Do not evaluate it as a finished, working product, and do not assume generated features actually exist or function.

---

## 3. Inspection procedure

Run within `SKILL.md` Phase 2, after Phase 1 has defined users, tasks and scope.

### Step 1 — Inventory and map to tasks
- List each screen or file: name, viewport, which task step it represents.
- Build the task flow, and flag missing screens and states. AI-generated sets often show only the "happy path", so missing error, empty, loading and edge states are common gaps.
- If C4 is provided, note which design system the output is expected to follow.

### Step 2 — First pass: understand
Walk each task across the screens. Note what is **real content** versus **placeholder** (lorem ipsum, generic names, invented numbers, stock imagery).

### Step 3 — Second pass: evaluate
Check all 10 heuristics per screen using `references/heuristics.md`, with these lenses. Every observation must be mapped to a heuristic and a user impact before it becomes a finding.

#### Visual hierarchy → H8, H1
- Is one primary action clearly dominant per screen?
- Does emphasis (size, colour, weight) follow task importance, or is it spread evenly? Generated layouts often give many cards, badges and gradients equal weight.
- Are location and state visible? → H1

#### Information architecture → H2, H6, H4
- Do navigation labels and groupings reflect user tasks and the target users' language (H2), or generic SaaS patterns that don't fit this product?
- Can users see where they are and where they can go (H6)?
- Is the same content reachable and named consistently (H4)?
- Is anything presented as navigable that leads nowhere in the provided screens? Report it as an **evidence gap** (Cannot assess), unless the design itself shows a dead end.

#### Component consistency → H4
- Do buttons, inputs, cards, icons and tags of the same role look and behave the same across screens?
- Generated screens can drift: the same element is styled differently on each screen. Report the drift when it can confuse meaning (e.g., two different primary button styles), not when it is only cosmetic.

#### Typography and colour usage → H8, H4 (+ accessibility notes)
- Is the type scale used consistently for the same levels of information?
- Is colour used with consistent meaning (e.g., red only for errors or destructive actions)?
- Is meaning conveyed by colour alone? → accessibility note (and H9 if errors are affected)
- Contrast: **estimate** at C1; **calculate** at C2/C3 from actual values.

#### Design system application → H4
- **With C4:** compare tokens, components and patterns. A deviation is a usability finding only when it affects users (inconsistent meaning, recognisability, legibility). Otherwise, record it under **Design-system & implementation notes**.
- **Without C4:** assess internal consistency only, and state that design-system compliance cannot be judged.

#### Screen-to-screen consistency → H4, H6
- Do headers, navigation, layouts and terminology stay stable between screens?
- Is information users need later carried forward (summaries, selections)? → H6

#### AI-generation risks (inspect explicitly)
These are **places to look**, not findings in themselves. Each one needs evidence and a user impact.
- **Placeholder or invented content** (fake data, generic copy) that hides real content problems. Note it as a limitation. Evaluate the content structure, not the placeholder wording.
- **Plausible-looking but meaningless elements**: badges, metrics, icons or labels with no clear meaning for the user. → H2, H8
- **Generic patterns that don't fit the target users or domain.** → H2
- **Happy-path-only designs**: missing error, empty and loading states. → Cannot assess, or Potential issue (H1, H9)
- **Low-contrast "aesthetic" text**, such as light grey on white. → accessibility note, H8

### Step 4 — Hand over to the shared workflow
Continue with `SKILL.md` Phases 3–5.

---

## 4. Mode-specific rules

1. **"Looks AI-generated" is never a finding.** Report concrete usability effects only.
2. **Placeholders are not product content.** Do not report lorem ipsum or fake numbers as content errors in a design draft. Note them as a limitation, and evaluate structure, labels and hierarchy.
3. **Rendered ≠ working.** At C3, observed behaviour describes the generated prototype, not a production product. Name it "observed in the rendered prototype".
4. **Code ≠ experience.** At C2, write "the code specifies…", never "users see…", unless you rendered it.
5. **No design-system verdicts without a reference.** Without C4, assess internal consistency only.

---

## 5. Evidence citation format

| Input | Cite as |
|---|---|
| C1 | `Screenshot "dashboard.png"` / `Export p. 3 (Settings)` |
| C2 | `File src/components/Header.tsx, line 42` / `styles.css: .btn-primary { color: #9CA3AF }` |
| C3 | `Rendered prototype, viewport 390 px: after clicking "Save", no change visible` |
| C4 | `Design system: colour token "primary-600"` |

---

## 6. Report notes for this mode

- **Evaluation Method › Inspection capability used:** state the mode (*Claude Design Audit*), the input levels (C1–C4), and whether a design-system reference was available.
- **Evaluation Scope › Limitations:** mention placeholder content and generated-only states, if relevant.
- **Section 8:** list missing states, interactions not observed, design-system questions, and recommend testing with real content and users before implementation.