# Claude Skills by UFO Devs

A collection of reusable skills for Claude, built and maintained by **UFO Devs**.

These skills teach Claude how to perform specialized tasks consistently across
different environments: Cursor, Claude Code, claude.ai, and the Claude API.

---

## Available Skills

| Skill | Description |
|-------|-------------|
| [create-skill](create-skill/SKILL.md) | Creates new skills and instruction files for Claude in any environment. The "meta" skill that generates all others. |
| [security-guardian](security-guardian/SKILL.md) | Comprehensive security layer: audits code, dependencies, configs, detects prompt injection, protects sensitive data, and prevents unsafe advice. |
| [react-conventions](react-conventions/SKILL.md) | Coding conventions for React + Vite + TypeScript projects: project structure, i18n with react-i18next, component architecture, form patterns (React Hook Form + Zod), and SCSS modules. |
| [create-react-component](create-react-component/SKILL.md) | Creates a new reusable React component with its folder, index.tsx, styles.module.scss, TypeScript props interface, and i18n support. |
| [create-react-screen](create-react-screen/SKILL.md) | Creates a new React screen/page with its folder, index.tsx, styles.module.scss, optional form.ts (React Hook Form + Zod), and registers the route in App.tsx. |

---

## How to Use

### In Cursor

1. Copy the skill folder into your project:

```
your-project/
  .cursor/
    skills/
      security-guardian/
        SKILL.md
        LIMITATIONS.md
```

2. Cursor's agent will detect and load the skill automatically based on
   the description in the frontmatter.

3. You can also install skills globally (available in all projects):

```
~/.cursor/skills/
  security-guardian/
    SKILL.md
    LIMITATIONS.md
```

### In Claude Code

1. Reference the skill content in a `CLAUDE.md` file at your project root:

```markdown
# Project Instructions

## Security
Follow the security protocol described in:
https://github.com/your-org/claude-skills/blob/main/security-guardian/SKILL.md
```

2. Or copy the relevant sections directly into your `CLAUDE.md`. Claude Code
   reads this file automatically when working in the directory.

### In claude.ai (Projects)

1. Open your project in claude.ai.
2. Go to **Project Knowledge** or **Custom Instructions**.
3. Paste the content of the `SKILL.md` file (without the YAML frontmatter).
4. Claude will follow those instructions for every conversation in the project.

### In the Claude API

Pass the skill content as part of the `system` parameter:

```json
{
  "model": "claude-sonnet-4-20250514",
  "system": "Follow this security protocol in all responses: [paste SKILL.md content here]",
  "messages": [...]
}
```

For long skills, include only the sections relevant to your use case to save
tokens.

---

## Creating New Skills

Use the [create-skill](create-skill/SKILL.md) skill to generate new ones.
In Cursor, just ask: *"Create a skill for [your use case]"* and the agent
will follow the creation workflow automatically.

For manual creation, each skill needs:

```
skill-name/
  SKILL.md          # required
  reference.md      # optional
  examples.md       # optional
  scripts/          # optional
```

See [create-skill/SKILL.md](create-skill/SKILL.md) for the full authoring guide.

---

## About

Built by **UFO Devs** — a software company focused on building tools that make
AI-assisted development safer and more productive.

These skills are open for use, modification, and contribution.
