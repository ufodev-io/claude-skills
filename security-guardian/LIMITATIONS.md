# Security Guardian - Limitations

This document describes what this skill **cannot** do. Read this before relying
on it as your only security measure.

---

## 1. Not a Runtime Security Tool

This skill is a set of instructions that Claude follows. It is **not** a firewall,
sandbox, antivirus, or real-time monitor. There is no binary running in the
background enforcing rules. If Claude's context window is saturated or the model
doesn't load the skill, the checks won't happen.

## 2. No Access to CVE Databases in Real Time

Claude's knowledge has a training cutoff. It cannot query NVD, Snyk, or OSV
databases live. A package that became vulnerable last week may not be flagged.

**Mitigation:** Pair this skill with tools like `npm audit`, `pip-audit`,
`cargo audit`, Snyk, or Dependabot for real-time vulnerability data.

## 3. Cannot Block Actions at the System Level

If the IDE or another tool executes a command outside of Claude's control, this
skill has no way to intercept or prevent it. It only guards actions that Claude
itself performs or reviews.

## 4. Obfuscated Code May Evade Detection

Sufficiently obfuscated or multi-stage payloads (e.g., code that downloads a
second stage at runtime) may not be caught by pattern-based review. Advanced
supply chain attacks designed to bypass human reviewers may also bypass this skill.

## 5. Not a Substitute for Professional Security Audits

This skill provides a first-pass review based on Claude's training data. It does
not replace:

- Penetration testing.
- Static analysis tools (Semgrep, CodeQL, Bandit, ESLint security plugins).
- Dynamic analysis / fuzzing.
- Manual expert security review.
- Compliance audits (SOC2, PCI-DSS, HIPAA, etc.).

## 6. False Sense of Security

The biggest risk is assuming everything is safe because Claude didn't flag it.
Absence of findings does not guarantee absence of vulnerabilities.

## 7. Language and Framework Coverage

The checklists in the skill cover common languages (JS/TS, Python, Shell, Go,
Rust). Less common languages or niche frameworks may have gaps in coverage.

## 8. Prompt Injection Detection Is Not Perfect

Claude can detect common prompt injection patterns, but novel or creative
techniques (zero-width characters, steganographic embedding, multi-turn attacks)
may slip through. Do not rely on this as your only defense against prompt
injection in production systems.

## 9. Social Engineering Context

Claude cannot verify the true intent behind a request. It flags patterns that
resemble phishing or pretexting, but legitimate security researchers or awareness
trainers may be flagged too. The skill asks for confirmation in ambiguous cases
rather than blocking outright.

## 10. Sensitive Data in Transit

When Claude reviews files containing secrets, the file content is sent to the
model's API for processing. This skill instructs Claude not to echo secrets back,
but the data still travels through Anthropic's infrastructure. For highly
sensitive reviews, use local-only tools instead.

---

## Recommended Complementary Tools

| Tool | What it covers |
|------|----------------|
| `npm audit` / `pip-audit` / `cargo audit` | Known CVEs in dependencies |
| Snyk / Dependabot | Continuous dependency monitoring |
| Semgrep / CodeQL | Static analysis with custom rules |
| Bandit (Python) / ESLint security plugins | Language-specific static analysis |
| OWASP ZAP / Burp Suite | Dynamic web app scanning |
| Trivy | Container and filesystem vulnerability scanning |
| `gitleaks` / `trufflehog` | Secret detection in repos |
| OWASP Prompt Injection resources | Prompt injection defense patterns |

---

Use this skill as **one layer** in a defense-in-depth strategy, not as the only one.
