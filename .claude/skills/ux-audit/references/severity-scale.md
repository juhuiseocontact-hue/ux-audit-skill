# Severity Scale — Nielsen's Original 0–4 Framework

Source: Jakob Nielsen, *Severity Ratings for Usability Problems*, Nielsen Norman Group, 1 Nov 1994. https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/

This file separates three things:
- **[Nielsen]**: Nielsen's original framework (paraphrased; scale labels are his).
- **Practical interpretation**: guidance for applying it. **This is not Nielsen's.** Never present it as part of his framework.
- **Rules for this Skill**: required behaviour.

---

## 1. Purpose [Nielsen]

Severity ratings help direct effort to the most serious problems and give a rough sense of whether more usability work is needed. If several catastrophic problems remain, release is probably unadvisable. If all remaining problems are cosmetic, release may be reasonable.

---

## 2. The three severity factors [Nielsen]

| Factor | Question |
|---|---|
| **Frequency** | Does the problem occur commonly or rarely? |
| **Impact** | When it occurs, is it easy or difficult for users to overcome? |
| **Persistence** | Is it a one-time problem users overcome once they know about it, or will it bother them repeatedly? |

**Additional consideration — Market impact [Nielsen]:** some problems can seriously damage a product's popularity even when they are "objectively" easy to overcome.

**Combining [Nielsen]:** although severity has several components, it is common to combine them into **one overall rating per problem** to make prioritisation easier.

> **Nielsen provides no formula or weighting** for combining the factors. The final rating is a reasoned judgement. The practical guidance in §4–§5 supports that judgement; it does not replace it.

---

## 3. The scale

| Rating | Official meaning [Nielsen, paraphrased] | Practical interpretation *(not Nielsen's)* |
|---|---|---|
| **0** | **Not a usability problem**: the rater does not agree this is a usability problem at all | On reflection, it does not harm users in this context. Examples: a justified trade-off, a heuristic "violation" with no user cost, a personal preference, or a suspected issue that the evidence does not support |
| **1** | **Cosmetic problem only**: need not be fixed unless extra time is available | Noticeable quality flaw that does not affect task success, speed or understanding in any meaningful way |
| **2** | **Minor usability problem**: fixing it should be given low priority | Causes hesitation, small delays or minor confusion; users recover on their own. Or a more significant problem confined to a rare, non-core path |
| **3** | **Major usability problem**: important to fix, so should be given high priority | Causes significant difficulty, errors, delay or confusion in a core task; some users may fail or need a workaround |
| **4** | **Usability catastrophe**: imperative to fix before the product can be released | Prevents completion of a core task, or causes serious harm that is hard to reverse (data loss, unintended payment, privacy exposure), with no reasonable workaround |

Note: Nielsen's labels are phrased as **fix priority**. The factors (§2) are what you weigh; the scale expresses the result.

---

## 4. Evaluation considerations per factor *(practical, not Nielsen's)*

### Frequency
Assess **how often users will meet the problem**:
- Is it on the **core task path** (most users, every time) or on a **rare or edge path**?
- Does it appear on **one screen** or **repeatedly** across the product?
- Does it affect **all users** or a **specific group** (e.g., mobile only, first-time users only)?

| Level | Typical signal |
|---|---|
| High | On the main path of a key task; recurring element; affects most users |
| Medium | On a secondary but regular path; affects a substantial group |
| Low | Edge case, rarely used feature, or narrow user group |

> Without analytics or research data, frequency is an **estimate**. State it as one (e.g., "Estimated high: appears on the main checkout step").

### Impact
Assess **what happens to the user when they meet the problem**:

| Level | Typical signal |
|---|---|
| Blocking | User cannot complete the task, or causes serious unintended consequences |
| Serious | User makes errors, loses significant time, needs a workaround, or may give up |
| Moderate | User hesitates, is briefly confused, or takes extra steps, then recovers |
| Low | Barely noticeable effect on task performance |

Consider **consequence cost**: problems involving money, personal data, legal commitments, health or irreversible actions carry higher impact at the same level of confusion.

### Persistence
Assess **whether the problem keeps costing users**:

| Level | Typical signal |
|---|---|
| Persistent | Users are affected every time; learning doesn't help (e.g., a slow repetitive step, unreadable text) |
| Partly persistent | Learnable, but easy to forget, or recurs for new users and infrequent users |
| One-time | Once users discover the workaround or meaning, it no longer affects them |

### Market impact (optional consideration)
Raise severity **only with a stated reason** when the problem plausibly threatens trust, conversion, retention or reputation. Examples: a confusing price display at checkout, or a security-looking warning on a payment page. Do not invent business goals. If business context is unknown, say so.

---

## 5. Assigning a rating responsibly

### Step-by-step
1. **Confirm it is a usability problem.** Can you state the specific user, task and negative effect? If not, rate **0** or drop it.
2. **Assess impact first.** Impact sets the *ceiling*:
   - Blocking → can be 4
   - Serious → typically 3 (can be 4 if also high-frequency on a core task with irreversible consequences)
   - Moderate → typically 2 (can be 3 if high-frequency *and* persistent on a core task)
   - Low → 1 (rarely 2)
3. **Adjust with frequency and persistence** *within* that ceiling:
   - High frequency on a core path + persistent → move up one level within the ceiling.
   - Low frequency / edge path / one-time → move down one level.
4. **Consider market impact** only with an explicit reason.
5. **Record the reasoning** for each factor in the finding, so a reviewer can disagree with the reasoning, not just the number.
6. **State confidence** (High / Medium / Low) and any assumptions.

> This step-by-step procedure is a practical aid for consistency. **It is not part of Nielsen's framework.**

### Rules for this Skill

1. **Visual prominence is not severity.** A large, obvious or ugly element is not automatically severe. Severity comes from effect on users (impact × frequency × persistence), not from how noticeable the flaw is to the evaluator.
2. **Obviousness is not severity.** Easy-to-spot issues are often minor. Subtle issues, such as an ambiguous label on a payment step, can be major.
3. **Heuristic violation ≠ severity.** Violating a heuristic does not set a minimum rating. A justified trade-off can be **0**.
4. **Number of violated heuristics ≠ severity.** Citing three heuristics doesn't make a problem worse.
5. **Don't inflate unobserved issues.** For a **Potential issue** (not directly observed), severity is provisional. Label it "provisional" and lower the confidence. Do not assign 4 to an issue you could not observe.
6. **Do not rate "Cannot assess" items.** They have no severity.
7. **Rate after consolidating.** Nielsen recommends rating the complete, consolidated problem list, not during discovery, because evaluators focused on finding problems give poor severity estimates. Provisional ratings during discovery must be reviewed after consolidation.
8. **Be transparent about reliability.** Nielsen considers severity ratings from a single evaluator too unreliable to trust; he found the mean of about three independent raters satisfactory for many purposes. An AI audit is effectively one evaluator. Present ratings as **a single evaluator's provisional ratings**, to be reviewed by the team.
9. **Use the full scale.** Not every issue is a 3 or 4. HE results are typically dominated by minor problems: Nielsen's 1992 data showed 152 minor vs 59 major problems across six case studies. A report where most findings are major or catastrophic should be re-checked for inflation.
10. **Never invent data to justify a rating.** Do not claim analytics, test results or user complaints that were not provided.

---

## 6. Calibration examples *(practical, not Nielsen's)*

| Issue | Frequency | Impact | Persistence | Rating | Why |
|---|---|---|---|---|---|
| Payment button gives no feedback; users may submit twice and be charged twice | High (every purchase) | Blocking/serious (financial) | Persistent | **4** | Core task, financial harm, no evident safeguard |
| Checkout requires account creation with no guest option | High | Serious (some abandon) | Persistent | **3** | Core path; impact on completion; recurs for every new customer |
| Primary button label "Proceed" is vague on one settings screen | Medium | Moderate | One-time | **2** | Brief hesitation, quickly learned |
| Two different date formats on order history and receipt | Low–medium | Low–moderate | Partly persistent | **2** | Minor comparison effort; consistency issue |
| Icon style slightly inconsistent in the footer | Low | Low | — | **1** | No effect on tasks |
| Very large hero image pushes a secondary newsletter signup down | Medium | Low (not a core task) | — | **1** | Prominent but not harmful to the primary task. **Visual prominence ≠ severity** |
| Hamburger menu on mobile hides navigation (violates H6) | High | Low–moderate | One-time | **0–1** | Common, understood mobile trade-off (NN/g notes this). Rate higher only with evidence of navigation trouble |

---

## 7. Severity record format

Each finding includes:

```
Severity: [0–4] — [Nielsen label]
Status: Final | Provisional (Potential issue)
Frequency: [High / Medium / Low] — [reason; "estimated" if no data]
Impact: [Blocking / Serious / Moderate / Low] — [what happens to the user]
Persistence: [Persistent / Partly / One-time] — [reason]
Market impact: [Only if relevant, with reason] / Not assessed
Confidence: [High / Medium / Low] — [assumptions]
```