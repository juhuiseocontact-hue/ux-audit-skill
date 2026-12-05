# UX Audit Skill

An evidence-led heuristic-evaluation playbook for reviewing interface designs and websites. It helps an AI assistant structure an inspection, identify potential usability problems, explain user impact, and recommend practical improvements.

## Supported workflows
- Figma design files and static exports
- Claude Design and other AI-generated interface designs
- Live websites and web apps, including Lovable prototypes

All workflows share one evaluation framework: the 10 usability heuristics, a 0–4 severity-rating approach, evidence classifications, and a consistent report format.

> **Important:** This is an AI-assisted heuristic evaluation, not usability testing. Findings are hypotheses about likely usability problems; they do not establish how real users behave and should be validated where appropriate.

## Repository contents
The Claude Code Skill lives in `.claude/skills/ux-audit/`:
- `SKILL.md` — entry point and audit process
- `references/` — heuristics, severity scale, and evaluation guidance
- `workflows/` — Figma, Claude Design, and live-website procedures
- `assets/` — reusable audit report template

See [Installation](docs/installation.md), [How to use](docs/how-to-use.md), and [Example prompts](docs/examples.md). Sources and attribution are documented in [research/references.md](research/references.md).

## Evaluation principles
- Report only issues supported by evidence and user impact.
- Separate **Observed issue**, **Potential issue (needs validation)**, and **Cannot assess**.
- Never claim interactions were tested unless they were actually performed.
- Treat screenshots as static evidence; do not infer click behaviour, validation, responsiveness, or backend behaviour.
- Rate severity based on frequency, impact, and persistence—not visual prominence.
- Keep heuristic evaluation distinct from usability testing.

## Attribution and independence
This project references Jakob Nielsen's 10 Usability Heuristics and his original 0–4 severity-rating framework. Explanations are paraphrased; the project does not reproduce NN/g article text, illustrations, screenshots, or proprietary training material. See [Sources and attribution](research/references.md).

This is an independent project. It is not affiliated with, endorsed by, sponsored by, or certified by Nielsen Norman Group, Anthropic, Figma, or Lovable.

## License and reuse
No open-source or content license is granted by this repository at this time. Unless a separate license is added, original repository content remains subject to applicable copyright. Public visibility on GitHub does not by itself grant permission to redistribute, modify, or commercially reuse the materials. See [NOTICE.md](NOTICE.md).

## Contributions
Issues and suggestions are welcome. Please submit original wording and link to source material rather than reproducing third-party text or graphics.
