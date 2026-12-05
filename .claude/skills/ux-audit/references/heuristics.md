# Nielsen's 10 Usability Heuristics — Evaluation Reference

Source: Jakob Nielsen, *10 Usability Heuristics for User Interface Design*, Nielsen Norman Group (1994, updated 2020, last reviewed 2024). https://www.nngroup.com/articles/ten-usability-heuristics/

Definitions below are paraphrased. Heuristic names are official. Evaluation criteria, inspection questions, issues and improvements are practical applications of the principles. They are not NN/g text, except where marked **[NN/g]**.

---

## How to use this file

1. **Heuristics are rules of thumb, not laws.** NN/g calls them broad rules of thumb, not specific guidelines. A violation is a *signal to investigate*. It is not automatically a problem.
2. **Check every heuristic, but report only real issues.** Go through all 10 for every screen or step in scope. A heuristic with no issue is a valid result; do not invent findings to fill it.
3. **Use the criteria to look, not to score.** The criteria tell you *where* to look. Whether something is a problem depends on the user, the task and the context (see `evaluation-guidelines.md`).
4. **Respect the observability notes.** Each heuristic lists what can and cannot be judged from different inputs. If the evidence does not show something, classify it as **Cannot assess**. Do not mark it as an issue.
5. **Each finding must name the heuristic and explain why** the element works against the user's goal. "Looks bad" or "I would do it differently" is not a finding.

**Input types used in the observability notes:**
- **Static**: screenshots, Figma frames, image exports
- **Live**: a working URL or build Claude can actually interact with
- **Code**: source code (HTML/CSS/JS/components) without a rendered view

---

## H1 — Visibility of System Status

**Core principle.** The design should keep users informed about what is happening, through appropriate feedback within a reasonable time. Users who know the current state understand the result of their last action and can decide the next one. Predictable feedback builds trust. **[NN/g]**

### Evaluation criteria
- **Action feedback**: every user action that changes something produces a visible response: a state change, confirmation, message or indicator.
- **Progress for waits**: operations that may take time (loading, uploading, processing, payment) show that they are in progress, and ideally how far along.
- **Location**: users can tell where they are: active navigation item, page title, breadcrumb, or step indicator in multi-step flows.
- **Current state**: selections, active filters, sort order, modes (edit/view), toggles and saved/unsaved status are visible.
- **System-initiated changes**: changes the user did not trigger are communicated. Examples: session expiry, sync failure, out-of-stock, price change.
- **Outcome clarity**: after completing a task, users can tell that it succeeded and what happens next.

### Inspection questions
1. After each action in the task, could the user tell whether it worked, failed or is still running?
2. Is there any point in the flow where the screen gives no sign of what is happening?
3. Can the user tell which page, section and step they are on?
4. Is the current state visible: what is selected, filtered, sorted, saved?
5. Does anything change without the user being told?
6. Does the final screen of the task confirm the outcome clearly?

### Common usability issues
- Submit buttons with no loading or disabled state, which invites double submission.
- Multi-step flows with no step indicator or progress.
- Lists filtered with no visible "filtered by" state or clear-filter option.
- Silent autosave, so users cannot tell whether their work is saved.
- A completed action leads to a generic page with no confirmation.
- Navigation with no active state for the current section.

### Examples of potential design improvements
- Add a loading/disabled state to submit buttons and a confirmation after success.
- Add a step indicator ("Step 2 of 4") to multi-step flows.
- Show active filters as removable chips with a "Clear all" option.
- Show save status ("Saved 2 min ago" / "Saving…" / "Unsaved changes").
- Give the active navigation item a visually distinct style.

### Observability
| Can assess from Static | Needs Live (or state screens) | Cannot assess without data |
|---|---|---|
| Location indicators, visible state labels, step indicators, whether confirmation screens exist in the provided set | Feedback timing, loading states, transitions, whether feedback actually appears | Real response times, how often waits occur |

**Not a violation when**: a state is obvious from context (e.g., a single-page tool with one function), or feedback exists on a screen that was not provided. In that case, treat it as **Cannot assess**, not as an issue.

---

## H2 — Match Between the System and the Real World

**Core principle.** The design should speak the users' language: familiar words, phrases and concepts instead of internal jargon. It should follow real-world conventions so that information appears in a natural, logical order. Controls that map naturally to their outcomes are easier to learn. **[NN/g]**

### Evaluation criteria
- **Vocabulary**: labels, navigation, buttons and messages use terms the *target users* understand. They avoid internal team, technical or database language.
- **Concepts**: features are named after what users want to do, not after how the system or organisation is structured.
- **Information order**: content and form fields follow the order in which users think about or perform the task, or the order of the real-world documents they copy from.
- **Icons and metaphors**: icons and imagery are recognisable to the target users, or are paired with labels.
- **Natural mapping**: controls correspond spatially or logically to what they affect.
- **Locale conventions**: dates, times, currency, units, number formats and addresses match the users' region.

### Inspection questions
1. Would a member of the target user group understand every label without explanation?
2. Are there terms that only make sense inside the company or the dev team?
3. Is the navigation organised around user goals or around the organisation?
4. Does the order of steps and fields match how users actually do this task?
5. Are icons recognisable without their labels? If not, are labels present?
6. Do formats (dates, currency, units) fit the target region?

### Common usability issues
- Navigation by department ("Solutions", "Operations") instead of by user task.
- Field labels like "Entity ID", "SKU", "Payload" shown to consumers.
- Form field order that differs from the paper document users copy from.
- Abstract or unfamiliar icons with no text label.
- Error or status messages using system terminology.
- US date format (MM/DD) for a European audience, or vice versa.

### Examples of potential design improvements
- Rename labels with user-facing language, and verify terminology with users where unsure.
- Reorganise navigation and content around user tasks.
- Reorder fields to match the user's mental sequence or source document.
- Add text labels to ambiguous icons.
- Localise formats to the target region.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Visible labels, terminology, icons, field and content order, formats | Dynamic messages, labels in states not shown | Whether real users understand the terms, users' actual mental models |

**Critical context rule.** "Users' language" depends on *who the users are*. Technical terms are correct for expert or professional users (clinicians, developers, accountants). Do not flag domain terminology as jargon unless the target users are non-experts. If the target user group is unknown, mark terminology findings as **Potential issue** and state the assumption.

---

## H3 — User Control and Freedom

**Core principle.** Users often take actions by mistake. They need a clearly marked "emergency exit" to leave an unwanted action without a long process. Easy undo and exit give users confidence and keep them from feeling stuck. **[NN/g]**

### Evaluation criteria
- **Exit**: modals, overlays, wizards, onboarding and full-screen flows have a visible close, cancel, skip or back option.
- **Undo/redo**: reversible actions (delete, archive, move, edit, send where possible) can be undone, especially frequent ones.
- **Back navigation**: users can return to a previous step without losing what they entered.
- **Cancel processes**: subscriptions, uploads, long operations and multi-step flows can be cancelled.
- **Discoverability**: exits are clearly labelled and visible, not hidden behind gestures alone or low-contrast text.
- **Proportionality**: leaving or undoing does not take more effort than the original action.

### Inspection questions
1. At every step of the task, is there a visible way out?
2. If the user makes a wrong click, how much effort is needed to recover?
3. Can destructive or consequential actions be undone?
4. Does going back preserve entered data?
5. Can the user skip optional steps such as onboarding, tours or upsells?
6. Is cancelling as easy as starting?

### Common usability issues
- Modals or tours with no close button or skip option.
- Permanent deletion with no undo or trash.
- The Back button resets a multi-step form.
- Exit links styled so weakly that they are not noticed.
- Easy sign-up but hard cancellation.
- Close actions that only work by swiping, with no visible control.

### Examples of potential design improvements
- Add a visible close (×) or "Skip" to every overlay and optional flow.
- Replace immediate deletion with "Deleted — Undo" or a recoverable trash.
- Preserve form state when users navigate back.
- Give cancel/exit options sufficient visual weight and clear labels.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Presence and visibility of close, cancel, back and skip controls | Whether undo works, whether back preserves data, browser-back behaviour, gesture behaviour | How often users trigger actions by mistake |

**Not a violation when**: a step is intentionally non-skippable for legal or safety reasons (e.g., mandatory consent, payment confirmation). Note the trade-off; do not report it as an issue unless the exit is missing where it should exist.

---

## H4 — Consistency and Standards

**Core principle.** Users should not have to wonder whether different words, situations or actions mean the same thing. Follow platform and industry conventions. Users' expectations come from the many other products they use (Jakob's Law). Inconsistency increases cognitive load. **[NN/g]**

Two kinds of consistency **[NN/g]**:
- **Internal**: within a product or product family.
- **External**: with platform and industry conventions.

### Evaluation criteria
- **Terminology**: the same action or object uses the same word everywhere ("Save" vs "Submit" vs "Confirm" for the same action is inconsistent).
- **Visual treatment**: the same style means the same thing: link colour, primary/secondary buttons, heading levels, icon style.
- **Component behaviour**: the same component behaves the same way across screens: date pickers, dropdowns, modals, tables.
- **Layout and placement**: recurring elements (primary action, navigation, search, cart) stay in consistent positions.
- **Platform conventions**: the design follows conventions of the platform (iOS, Android, web) and the industry (e.g., e-commerce cart top-right, logo links to home).
- **Pattern reuse**: similar tasks use similar patterns.

### Inspection questions
1. Does the same thing always look and behave the same way across the screens in scope?
2. Is any word used for two different things, or two words for one thing?
3. Are primary actions in a consistent position and style?
4. Would a user familiar with similar products be surprised by any pattern?
5. Does the design follow the conventions of its platform?

### Common usability issues
- Primary button position or style changes between screens.
- One icon with two meanings, or two icons for one meaning.
- Different typefaces or styles for the same type of information (NN/g cites inconsistent typography as a typical minor issue that heuristic evaluation finds well).
- Link styling that is indistinguishable from plain or emphasised text.
- Custom controls that replace familiar platform controls without clear benefit.

### Examples of potential design improvements
- Standardise labels, components and visual styles through a design system.
- Use one primary button style and position per context.
- Align with platform and industry conventions unless there is evidence that a deviation helps users.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Visual and terminology consistency **across the screens provided**, adherence to visual conventions | Behavioural consistency of components, interaction patterns | Consistency with parts of the product not provided |

**Scope rule**: consistency can only be judged across what was provided. With a single screen, internal consistency checks are limited to that screen. State this limitation.

---

## H5 — Error Prevention

**Core principle.** Good error messages matter, but the best designs prevent problems from occurring. Remove error-prone conditions, or check for them and ask users to confirm before they commit. **[NN/g]**

Two error types **[NN/g]**:
- **Slips**: unconscious errors caused by inattention.
- **Mistakes**: conscious errors caused by a mismatch between the user's mental model and the design.

NN/g advises preventing high-cost errors first.

### Evaluation criteria
- **Input constraints**: inputs constrain values where possible. Examples: date pickers, dropdowns, steppers, input masks, disabled invalid options.
- **Defaults**: sensible defaults reduce effort and wrong choices.
- **Inline validation**: format and requirement problems are shown before or during input, not only after submission.
- **Requirements up front**: rules (password criteria, file size/type limits, required fields) are visible before the user acts.
- **Separation of dangerous actions**: destructive or irreversible actions are visually and spatially separated from frequent safe actions.
- **Confirmation for high-cost actions**: irreversible, costly or consequential actions get a confirmation that names the consequence. Low-cost actions do not, because overused confirmations get ignored.
- **Clarity to prevent mistakes**: options and consequences are clear enough that users don't choose wrongly through misunderstanding.

### Inspection questions
1. What is the most costly error a user could make in this flow, and what prevents it?
2. Can the interface accept input it will later reject?
3. Are input rules visible before the user starts typing?
4. Are destructive actions next to, or styled like, frequent actions?
5. Do confirmations clearly state what will happen?
6. Are there ambiguous choices that could lead to a wrong decision?

### Common usability issues
- Free-text date fields with no format guidance.
- Password rules shown only after a failed attempt.
- "Delete" placed next to "Save" with similar styling.
- Booking forms that allow a return date before the departure date.
- Confirmation dialogs for trivial actions, which train users to click through.
- No warning before an irreversible bulk action.

### Examples of potential design improvements
- Replace free-text with constrained controls where the value set is known.
- Show requirements next to the field before input; validate inline.
- Separate destructive actions and use a distinct visual style.
- Use confirmations only for high-cost actions, and state the consequence ("Delete 24 files permanently?").

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Input types shown, visible rules and hints, placement and styling of destructive actions, presence of confirmation screens if provided | Whether validation runs inline, whether constraints actually block invalid input | Actual error rates |

**H5 vs H9**: H5 is about *preventing* errors. H9 is about *handling* errors that still happen. A missing inline hint is H5; an unclear error message is H9. One root cause can touch both. See duplicate rules in `evaluation-guidelines.md`.

---

## H6 — Recognition Rather than Recall

**Core principle.** Reduce users' memory load by making elements, actions and options visible. Users should not have to remember information from one part of the interface to use it in another. Information needed to use the design, such as field labels or menu items, should be visible or easy to retrieve. **[NN/g]**

### Evaluation criteria
- **Persistent labels**: form fields keep visible labels. A placeholder alone is not enough, because it disappears on input.
- **Context carried forward**: information needed in a later step is shown there, not only earlier (order summary, selected options, reference numbers).
- **Visible options**: important actions and navigation are visible or clearly signposted, not hidden for users to remember.
- **Memory aids**: recent searches, recently viewed items, autocomplete, saved inputs.
- **In-context help**: guidance appears where it is needed, not in a separate tutorial users must memorise. **[NN/g]**
- **Labelled icons**: icons that are not universally known have text labels or tooltips.

### Inspection questions
1. What does the user need to remember to complete the task? Could the interface show it instead?
2. Do any fields rely on placeholder text as the only label?
3. Must the user carry information from one screen to another, such as codes, specs or choices?
4. Are important options visible, or hidden behind menus users must recall?
5. Are icon-only controls understandable?

### Common usability issues
- Placeholder-only labels in forms.
- Comparing products requires remembering details across pages.
- Users must re-enter data shown in a previous step.
- Icon-only toolbars without labels or tooltips.
- Long onboarding tutorials instead of contextual hints.

### Examples of potential design improvements
- Use persistent field labels.
- Show selections and summaries in later steps.
- Add comparison views, recent items or autocomplete.
- Add labels or tooltips to icons.
- Replace tutorials with contextual help.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Labels, visible options, summaries, icon labelling, hidden navigation | Tooltips, autocomplete, recent-item features, whether hidden menus are discoverable | Whether users actually forget information |

**Context example [NN/g]**: hamburger menus *do* violate H6 because they hide navigation options. NN/g states this is often a necessary trade-off on mobile because of limited screen space. Report such trade-offs as context notes or low severity. Do not treat them as automatic problems.

---

## H7 — Flexibility and Efficiency of Use

**Core principle.** Shortcuts, hidden from novices, can speed up interaction for experts, so the design serves both groups. Allow users to tailor frequent actions. Flexible processes can be done in more than one way. **[NN/g]**

NN/g lists three supports **[NN/g]**:
- **Accelerators**: keyboard shortcuts, gestures.
- **Personalisation**: content tailored to the individual.
- **Customisation**: users choose how the product works.

### Evaluation criteria
- **Efficiency for frequent tasks**: repeated tasks have faster paths, such as bulk actions, shortcuts, templates, reorder, saved details or defaults.
- **Accelerators supplement, not replace**: shortcuts and gestures exist *alongside* visible controls, so novices aren't excluded.
- **Multiple paths**: important functions can be reached in more than one reasonable way (e.g., navigation and search).
- **Tailoring**: users can adjust frequent settings, views or preferences where the product's use justifies it.
- **Step economy**: the task does not ask for unnecessary steps, clicks or re-entry.

### Inspection questions
1. Which tasks would a regular user do repeatedly, and is there a faster way to do them?
2. Are there bulk actions where users manage many items?
3. Do gesture- or shortcut-only actions have a visible alternative?
4. Does the task include steps that could be removed or pre-filled?
5. Does the product serve both first-time and experienced users?

### Common usability issues
- No bulk edit or select-all in management interfaces.
- No saved addresses or payment methods in repeat-purchase products.
- Actions only available through undiscoverable gestures.
- Forcing experts through the same long wizard every time.
- No search in large content sets.

### Examples of potential design improvements
- Add bulk actions, keyboard shortcuts, templates or saved details.
- Provide visible alternatives to gesture-only actions.
- Let experienced users skip introductory steps.
- Add search or filtering for large sets.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Presence of bulk controls, search, saved data, visible step count | Keyboard shortcuts, gestures, personalisation behaviour | Usage frequency; which users are experts |

**Weighting rule**: weight H7 findings by user type and usage frequency. In professional, daily-use tools, efficiency problems can be serious. In one-time or walk-up products, they matter much less. If usage frequency is unknown, state the assumption.

---

## H8 — Aesthetic and Minimalist Design

**Core principle.** Interfaces should not contain irrelevant or rarely needed information. Every extra unit of information competes with the relevant information and reduces its visibility. This is **not** a call for flat design. It means keeping content and visual design focused on what supports the user's primary goals. **[NN/g]**

### Evaluation criteria
- **Primary goal focus**: the screen's main task and primary action are the most prominent elements.
- **Visual hierarchy**: size, weight, colour, spacing and position clearly show importance and reading order.
- **Signal vs noise**: decorative elements, promotions, secondary content and repeated information do not compete with task-critical content.
- **Legibility**: text is readable against its background, for example not set over busy images, and appropriately sized. Contrast also has an accessibility dimension (see `evaluation-guidelines.md`).
- **Content economy**: copy is concise and scannable where users need specific information.
- **Progressive disclosure**: rarely needed content and options are available but not shown by default.

### Inspection questions
1. What is the user's primary goal on this screen? Does the visual hierarchy point there first?
2. Are there competing calls to action?
3. Which elements could be removed or deferred without any user missing them?
4. Is all task-critical text easy to read?
5. Is long text scannable (headings, short paragraphs, key information first)?

### Common usability issues
- Several equally prominent CTAs with unclear priority.
- Promotional banners pushing the primary task below the fold.
- Text over images reducing legibility. NN/g's worked example: product details in white text over product photos on a mobile listing page.
- Dashboards showing many metrics when users act on a few.
- Dense paragraphs where users need one fact.

### Examples of potential design improvements
- Establish one clear primary action per screen; demote secondary actions.
- Move rarely used content behind progressive disclosure.
- Add solid or semi-opaque backgrounds behind text on images (NN/g's suggested fix in its example).
- Restructure copy for scanning.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Hierarchy, density, competing elements, legibility (visually estimated) | Behaviour of disclosure patterns, motion, scroll-dependent layouts | Whether users notice or ignore specific elements |

**Taste guard**: H8 is the heuristic most easily misused for personal preference. A finding must show how an element **interferes with a user goal**, such as attention, legibility or task focus. "Dated style", "not modern", or a colour preference are **not** H8 findings. Visual prominence alone does not make an issue severe (see `severity-scale.md`).

---

## H9 — Help Users Recognize, Diagnose, and Recover from Errors

**Core principle.** Error messages should use plain language (no error codes), state the problem precisely, and constructively suggest a solution. They should be visually treated so users notice them. **[NN/g]**

### Evaluation criteria
- **Noticeable**: errors are visually distinct and placed where users will see them, typically near the cause. Colour alone is not enough.
- **Plain language**: no raw codes, stack traces or technical terms as the main message.
- **Precise**: the message identifies what went wrong and which field or item is affected.
- **Constructive**: the message says how to fix it, or offers a direct fix.
- **Preserves work**: user input is kept after an error.
- **Recovery paths**: dead-end states (404, empty results, failed payment, timeout) offer a way forward.
- **Tone**: messages do not blame the user.

### Inspection questions
1. When something fails, does the user know *what* happened, *where*, and *what to do next*?
2. Is the error shown next to its cause, and is it noticeable?
3. Does the message avoid codes and jargon?
4. Is the user's input kept?
5. Do error and empty states offer a route back or forward?
6. For high-stakes failures (payment, submission), is the outcome unambiguous, e.g., charged or not charged?

### Common usability issues
- Generic messages like "Something went wrong" or "Invalid input".
- Error codes shown without explanation.
- One summary error at the top of a long form, with no field-level indication.
- Errors indicated only by red colour.
- Forms cleared after a failed submission.
- 404 or no-results pages with no navigation or suggestions.

### Examples of potential design improvements
- Structure messages as: what happened → how to fix it.
- Show field-level errors next to the field, with icon and text, not colour only.
- Preserve input after errors.
- Add recovery options to empty and error states (search, suggestions, link home, retry).

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Error messages and states **only if included** in the provided screens | Triggering errors, validation behaviour, whether input is preserved | Real error frequency |

**Rule**: if no error states are provided, H9 is usually **Cannot assess**. Do not invent error messages. You *may* note as a **Potential issue / validation item** that error states should be reviewed.

---

## H10 — Help and Documentation

**Core principle.** Ideally the system needs no extra explanation. However, documentation may be necessary to help users complete their tasks. Help should be easy to search, focused on the user's task, concise, and list concrete steps. **[NN/g]**

### Evaluation criteria
- **Contextual help**: complex, unfamiliar or high-stakes fields and steps have help at the point of need (hints, tooltips, inline explanations, "What's this?").
- **Findable help**: a help centre or support entry point is easy to find and searchable.
- **Task-oriented**: help is organised by user tasks and problems, not by product features.
- **Concrete**: help gives concrete steps.
- **Onboarding and empty states**: first-use screens and empty states explain what to do next.

### Inspection questions
1. Where in the task would a first-time user most likely get stuck? Is help available there?
2. Are complex terms or decisions explained in context?
3. Can users find help or support without leaving the task?
4. Do empty states tell users what to do?

### Common usability issues
- Complex form fields (tax, insurance, technical settings) with no explanation.
- Help hidden in a footer link only.
- Empty states that show nothing but "No items".
- Help articles that describe the UI rather than solving the task.

### Examples of potential design improvements
- Add inline hints or tooltips to complex fields.
- Add guidance and a primary action to empty states.
- Provide a visible help or support entry point in complex flows.
- **First consider whether the design itself can be simplified.** A strong need for help often points to a design problem under another heuristic.

### Observability
| Can assess from Static | Needs Live | Cannot assess without data |
|---|---|---|
| Visible hints, help links, empty states | Tooltip content, search quality of help, help-centre structure | Whether users actually need or use help |

---

## Quick cross-reference: commonly confused heuristics

| If the issue is about… | Primary heuristic | Not |
|---|---|---|
| No feedback after an action | H1 | H9 (unless the action failed) |
| Unclear error message | H9 | H5 |
| Missing constraint that allows invalid input | H5 | H9 |
| No way to leave or undo | H3 | H5 |
| Jargon in labels | H2 | H4 |
| Same thing labelled differently in two places | H4 | H2 |
| User must remember information between screens | H6 | H10 |
| Missing explanation for a complex field | H10 (and possibly H6) | H2 (unless the wording itself is jargon) |
| Clutter or competing elements | H8 | H4 |
| No faster path for repeated tasks | H7 | H8 |

A finding may cite a **primary** heuristic and one secondary heuristic. More than two usually means the finding should be split, or the problem is described too vaguely.