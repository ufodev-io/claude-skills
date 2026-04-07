---
name: create-skill
description: >-
  Creates skills and instruction files for Claude across all environments:
  Cursor (SKILL.md), Claude Code (CLAUDE.md), claude.ai Projects, and Claude API
  system prompts. Use when the user wants to create, write, or author a new skill,
  custom instructions, or agent configuration for any Claude-powered tool.
---

# Create Skill

Guides the agent through creating effective instructions for Claude in any environment.

## Before You Begin

Gather from the user:

1. **Target environment**: Cursor, Claude Code, claude.ai, Claude API, or multiple.
2. **Purpose**: What task or workflow the skill addresses.
3. **Trigger scenarios**: When should Claude apply this skill.
4. **Domain knowledge**: Specialized info Claude wouldn't already have.
5. **Output format**: Templates, styles, or conventions required.

If context from a prior conversation makes the answers obvious, infer them and proceed.

---

## Formats by Environment

### Cursor (`SKILL.md`)

Directory-based. One folder per skill with a `SKILL.md` inside.

```
skill-name/
├── SKILL.md              # required
├── reference.md          # optional - detailed docs
├── examples.md           # optional - usage examples
└── scripts/              # optional - utility scripts
```

**Storage locations:**

| Type | Path | Scope |
|------|------|-------|
| Personal | `~/.cursor/skills/skill-name/` | All your projects |
| Project | `.cursor/skills/skill-name/` | Anyone using the repo |

Never create skills in `~/.cursor/skills-cursor/` (reserved for Cursor internals).

**Required frontmatter:**

```yaml
---
name: kebab-case-name    # max 64 chars, lowercase letters/numbers/hyphens
description: >-          # max 1024 chars
  Third-person description of WHAT it does and WHEN to use it.
---
```

### Claude Code (`CLAUDE.md`)

Single markdown file at the repo root (or in subdirectories for scoped instructions).

```
project/
├── CLAUDE.md             # root-level instructions
├── src/
│   ├── CLAUDE.md         # scoped to src/
│   └── ...
```

No frontmatter needed. Write direct instructions that Claude Code reads automatically when working in the directory.

**Structure:**

```markdown
# Project Instructions

## Conventions
- Language, style, and tooling rules.

## Commands
- How to build, test, lint, deploy.

## Architecture
- Key decisions and patterns to follow.
```

### claude.ai Projects (Custom Instructions)

Plain text or markdown pasted into the project's "Custom Instructions" field. No frontmatter, no file structure. Max ~8000 characters depending on the plan.

**Structure:**

```markdown
## Role
Define who Claude should act as.

## Rules
Specific constraints and conventions.

## Output Format
How responses should be structured.

## Context
Domain knowledge Claude needs.
```

### Claude API (System Prompt)

A string passed as the `system` parameter. Same principles as custom instructions but delivered programmatically.

```json
{
  "model": "claude-sonnet-4-20250514",
  "system": "You are a ... [instructions here]",
  "messages": [...]
}
```

Keep system prompts focused. Move variable context to user messages when possible.

---

## Writing Descriptions (Cursor)

The description determines when the agent loads the skill. Get it right.

1. **Third person**: "Generates commit messages..." not "I help you..."
2. **Specific trigger terms**: include keywords the user would say.
3. **WHAT + WHEN**: what the skill does and when to apply it.

```yaml
# Good
description: >-
  Extract text and tables from PDF files, fill forms, merge documents.
  Use when working with PDF files or when the user mentions PDFs or document extraction.

# Bad
description: Helps with documents.
```

---

## Authoring Principles

These apply to **all** formats.

### Be Concise

Claude is already smart. Only add context it doesn't have. Every token competes for context window space.

Challenge each line:
- Does Claude need this explanation?
- Does this paragraph justify its token cost?

### Progressive Disclosure (Cursor)

Essential info in `SKILL.md`; details in linked files one level deep.

```markdown
## Quick start
[Core instructions]

## Additional resources
- API details: [reference.md](reference.md)
- Examples: [examples.md](examples.md)
```

### Match Specificity to Fragility

| Freedom | When | Example |
|---------|------|---------|
| High (text) | Multiple valid approaches | Code review guidelines |
| Medium (templates) | Preferred pattern, some variation ok | Report generation |
| Low (scripts) | Consistency critical, fragile ops | Database migrations |

### Keep it Under 500 Lines

For Cursor `SKILL.md`. For `CLAUDE.md` and system prompts, shorter is better too.

---

## Common Patterns

### Template

```markdown
## Output format

\`\`\`markdown
# [Title]
## Summary
[One paragraph]
## Findings
- Finding 1
## Recommendations
1. Action item
\`\`\`
```

### Examples

```markdown
## Commit messages

**Input:** Added JWT authentication
**Output:**
\`\`\`
feat(auth): implement JWT-based authentication
\`\`\`

**Input:** Fixed date display bug
**Output:**
\`\`\`
fix(reports): correct date formatting in timezone conversion
\`\`\`
```

### Workflow

```markdown
## Steps

- [ ] Step 1: Analyze input
- [ ] Step 2: Process data
- [ ] Step 3: Validate output
- [ ] Step 4: Deliver result

**Step 1:** ...
```

### Conditional

```markdown
## Choose your path

**Creating new?** -> Follow "Creation workflow"
**Editing existing?** -> Follow "Editing workflow"
```

---

## Anti-Patterns

- **Verbose explanations** of things Claude already knows.
- **Multiple equivalent options** without a clear default ("use X, or Y, or Z...").
- **Time-sensitive info** ("before August 2025, use the old API").
- **Inconsistent terminology** (mixing "endpoint" / "route" / "URL" for the same thing).
- **Vague names**: `helper`, `utils` -> use `processing-pdfs`, `reviewing-code`.
- **Windows paths**: use `scripts/helper.py`, not `scripts\helper.py`.

---

## Creation Workflow

### Phase 1: Discovery

1. Identify purpose and target environment(s).
2. Determine storage location (for Cursor skills).
3. List trigger scenarios.
4. Note constraints and existing patterns.

Use the AskQuestion tool for structured gathering when available.

### Phase 2: Design

1. Draft skill name (kebab-case, max 64 chars).
2. Write description (third person, WHAT + WHEN).
3. Outline sections.
4. Decide if supporting files or scripts are needed.

### Phase 3: Write

1. Create directory structure (Cursor) or file (`CLAUDE.md` / system prompt).
2. Write the content following the principles above.
3. Create supporting files if needed.

### Phase 4: Verify

- [ ] Description is specific with trigger terms (Cursor).
- [ ] Written in third person (Cursor).
- [ ] Under 500 lines.
- [ ] Consistent terminology.
- [ ] Examples are concrete.
- [ ] File references one level deep (Cursor).
- [ ] No time-sensitive information.
