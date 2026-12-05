# Workflow: Figma Design File Audit

Use this workflow when the evidence is a **Figma design**: frames or screenshots exported from Figma, a Figma link, or a Figma file reached through a connected integration.

This workflow changes **how you inspect** (Phase 2 of `SKILL.md`). It does **not** change the evaluation framework:
- Heuristics: `references/heuristics.md`
- Severity: `references/severity-scale.md`
- Evidence standards, classifications, finding structure: `references/evaluation-guidelines.md`
- Report: `assets/audit-report-template.md`

---

## 1. Determine the access level

Figma content can reach you in very different forms. Identify which one you **actually** have before inspecting. **Never assume direct Figma access.** A Figma URL by itself is only a link. Unless a connected Figma integration can open it in this session, you cannot see the file.

| Level | What you have | How to confirm |
|---|---|---|
| **F1 — Static exports** | PNG/JPG/PDF exports or screenshots of frames | Files are attached or in the project |
| **F2 — Figma link, no integration** | A `figma.com/...` URL, but no tool that can read Figma files | No Figma tool is available in this session, or a call to it fails |
| **F3 — Direct file access** | A connected Figma integration (e.g., a Figma MCP server) that returns frame data, layers, components, styles/variables, and/or rendered images | A Figma tool is listed in this session **and** a test call on the provided link succeeds |

**Rules**
- **F2 = no evidence yet.** Say that you cannot open the file in this session. Ask for exports of the relevant frames, or for a Figma integration to be connected. Do not evaluate from the file name or URL.
- At **F3**, use only data the integration actually returns. Tools differ in what they expose (for example, some return layout and component data but not prototype connections). Whatever a call does not return is **Cannot assess**.
- If several levels apply (e.g., exports plus integration), use the richest source for each check and cite which source each finding comes from.

---

## 2. Inspection capability by access level

| Aspect | F1 Static exports | F3 Direct file access | Cannot verify from either |
|---|---|---|---|
| **Screens and frames** | Visible content of each exported frame | Full frame list, names, page structure, frame sizes and devices | Screens that weren't designed or provided |
| **Visual hierarchy** | Relative size, weight, colour, position, grouping (visual estimate) | The same, plus exact type styles, sizes and weights | How users actually scan the page |
| **Layout and spacing** | Visual alignment and spacing, estimated | Exact spacing, padding, auto layout, constraints, grids | How the layout renders in code; real responsive behaviour |
| **Components and design system** | Visual similarity between elements (looks consistent or not) | Component vs detached instance, variants used, applied text/colour styles or variables, hard-coded values | Whether the coded product uses the same components |
| **Typography and colour** | Visual consistency; contrast estimated only | Exact font specs and colour values; contrast **can be calculated** from actual values | Rendering differences across browsers and devices |
| **Prototype connections** | **None**: exports carry no interactions | Only if the integration returns prototype data; otherwise Cannot assess | Real transition behaviour, timing, system feedback, data, validation |
| **States** | Only states that were exported | States that exist as frames or variants in the file | States that were never designed |
| **Multiple screens / flows** | Flow inferred from the order and content of exports, labelled as inferred | Flow from page structure, frame names and (if available) prototype links | Actual navigation behaviour in the built product |
| **Accessibility** | Visual signals only: apparent low contrast, colour-only meaning, small text or targets (estimated) | Exact contrast from colour values; text sizes; target sizes from frame dimensions | Screen-reader behaviour, keyboard and focus behaviour, semantics: these live in code, not in Figma |
| **Responsive behaviour** | Only viewports that were exported | Frames per breakpoint; constraints and auto layout settings | How the real build adapts between breakpoints |

**Key principle.** A Figma file shows the **intended design**, not the shipped product. Even with full file access, interactions are *designed*, not *tested*. Write "the prototype connects A → B", never "the button works".

---

## 3. Inspection procedure

Run this procedure within `SKILL.md` Phase 2, after Phase 1 has defined users, tasks and scope.

### Step 1 — Inventory frames and map them to tasks
- List every frame or export: name, device size, which task step it represents.
- Build the **task flow** from the frames: key screen → next screen → … → outcome.
- Flag **gaps** in the flow: missing steps, states (loading, empty, error, success, disabled) and breakpoints. With static designs, look especially hard for missing elements; Nielsen found these are much harder to notice in non-running designs.
- At F1, the order of exports is an **inference**. State it as such ("Flow inferred from file names 01–06").

### Step 2 — First pass: understand
Walk through each task across the frames without judging. Understand the content, structure and intent.

### Step 3 — Second pass: evaluate each frame and transition
For each frame in task order, check all 10 heuristics using `references/heuristics.md`. Use the design-specific lenses below to know where to look. **Every observation must be mapped to a heuristic and a user impact before it becomes a finding.**

#### Visual hierarchy → mainly H8, also H6, H1
- Is the primary action the most prominent interactive element on each screen?
- Does the reading order (size, weight, contrast, position) match the task order?
- Do competing elements (banners, secondary CTAs, decoration) draw attention away from the task?
- Is current state and location visible (active tab, selected item, step indicator)? → H1

#### Layout and spacing → H8, H4
- Does spacing group related items together and separate unrelated ones (proximity)?
- Are alignment and grid use consistent across frames? Inconsistency only becomes a finding if it affects scanning, grouping or comprehension.
- Does content fit the frame without crowding or truncation at the given size?

#### Components and design-system consistency → H4
- Do the same actions and objects use the same component, style and label across frames?
- Are there several variants of one pattern (e.g., three button styles for primary actions) with no apparent meaning?
- At F3: detached instances, hard-coded colours or text styles, near-duplicate components.

#### Content and labels → H2, H6, H10
- User language vs internal terms; persistent field labels; help at complex fields.

#### Prototype connections and interactions → H1, H3, H5, H9 (only with evidence)
- **F1:** do not evaluate interactions. List interaction-dependent checks as **Cannot assess**.
- **F3 with prototype data:**
  - Is each step in the task flow connected?
  - Do dead ends exist?
  - Are there back and close paths (H3)?
  - Are feedback, confirmation and error screens designed (H1, H9)?
  - Report these as *designed* behaviour, not tested behaviour.
- Missing designed states (no error frame for a form) are usually a **Potential issue** or a **Cannot assess** item, depending on whether the omission is evident. A designer may simply not have exported them.

#### Multiple screens and user flows → H4, H6, H3
- Is information needed later visible where it's needed (summaries, selections)? → H6
- Are patterns consistent from screen to screen? → H4
- Can users go back or leave at each step, according to the designed controls? → H3

### Step 4 — Hand over to the shared workflow
Continue with `SKILL.md` Phases 3–5: document, rate, consolidate, recommend, report.

---

## 4. Mode-specific rules

1. **Design craft is not automatically usability.** Misaligned pixels, slightly different spacing, or a detached instance are only usability findings if they plausibly affect users (scanning, grouping, comprehension, trust). Otherwise, record them under **Design-system & implementation notes** (template section 5): no severity, outside the usability count.
2. **No interaction claims from exports.** Never write that something "works", "responds", "loads" or "validates" based on a static frame.
3. **Calculated vs estimated.** At F3, contrast and sizes can be calculated from actual values; say "calculated". At F1, say "appears" and recommend verification.
4. **Work-in-progress context.** Figma files often contain explorations, old versions and unfinished pages. Evaluate only the frames in scope. Ask which ones are final if unclear, and don't penalise exploration pages.
5. **Intended vs shipped.** If a live product also exists, findings from the Figma file describe the design intent. Do not claim the live product has the same issue unless it was inspected (see "Combined inputs" in `SKILL.md`).

---

## 5. Evidence citation format

| Access | Cite as |
|---|---|
| F1 | `Export "checkout-02.png"` / `Screenshot 3 (Checkout – Payment)` |
| F3 | `Figma › [Page] › [Frame name] › [Layer/component name]`, plus the value if relevant (e.g., `text style "Body/S", 12 px`) |
| Prototype data (F3) | `Prototype: [Frame A] → [Frame B] on tap "[Button label]"` |

---

## 6. Report notes for this mode

- **Evaluation Method › Inspection capability used:** state the mode (*Figma Design File Audit*), the access level (F1/F2/F3), and what the integration did and did not return.
- **Section 8 › Unobservable interactions:** list prototype behaviour (if not available), transitions, real data, validation logic, system feedback timing, coded accessibility, and real responsive behaviour.
- **Section 8 › Issues requiring testing:** recommend prototype-based usability testing for high-severity and Potential findings.