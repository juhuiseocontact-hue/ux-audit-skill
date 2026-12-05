# UX Audit Skill

An evidence-led heuristic-evaluation playbook for reviewing interface designs and websites.

## Supported workflows
- Figma design files and static exports
- Claude Design and other AI-generated interface designs
- Live websites and web apps, including Lovable prototypes

All workflows should share one evaluation framework: Nielsen's 10 Usability Heuristics, a 0–4 severity-rating approach, evidence classifications, and a consistent report format.

> This is an AI-assisted heuristic evaluation, not usability testing. It does not show how real users behave and does not replace research with representative users or independent expert review.

## Repository contents
The Claude Code Skill lives in `.claude/skills/ux-audit/`. See [Installation](docs/installation.md), [How to use](docs/how-to-use.md), and [Example prompts](docs/examples.md).

## Evaluation principles
- Inspect all 10 heuristics, but report only issues supported by evidence and user impact.
- Separate Observed issue, Potential issue (needs validation), and Cannot assess.
- Never claim interactions were tested unless they were actually performed.
- Treat screenshots as static evidence; do not infer click behaviour, validation, responsiveness, or backend behaviour.
- Rate severity based on frequency, impact, and persistence—not visual prominence.
- Keep heuristic evaluation distinct from usability testing.

## Attribution and independence
This project references Jakob Nielsen's 10 Usability Heuristics and his original 0–4 severity-rating framework. Explanations are paraphrased; this project does not reproduce NN/g article text, illustrations, screenshots, or proprietary training material. See [Sources and attribution](research/references.md).

This is an independent project. It is not affiliated with, endorsed by, sponsored by, or certified by Nielsen Norman Group, Anthropic, Figma, or Lovable.

## License and reuse
No open-source or content license is granted by this repository at this time. Unless a separate license is added, original repository content remains subject to applicable copyright. Public visibility on GitHub does not by itself grant permission to redistribute, modify, or commercially reuse the materials. See [NOTICE.md](NOTICE.md).
