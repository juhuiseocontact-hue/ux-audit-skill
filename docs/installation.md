# Installation

## Claude Code

1. Clone this repository:
   ```bash
   git clone https://github.com/juhuiseocontact-hue/ux-audit-skill.git
   ```
2. From your project root, copy the Skill folder:
   ```bash
   mkdir -p .claude/skills
   cp -R ux-audit-skill/.claude/skills/ux-audit .claude/skills/
   ```
3. Confirm that `.claude/skills/ux-audit/SKILL.md` exists.
4. Request a UX audit in Claude Code. If it is not picked up automatically, ask Claude Code to inspect the Skill's `SKILL.md` or consult the current Claude Code documentation for discovery behaviour.

## Other AI assistants

The shared methodology can be adapted to other AI tools through their supported project or workspace instruction mechanisms. Installation, automatic activation, file limits, and tool access vary by product. Do not assume a Claude Code Skill installs unchanged in another assistant.
