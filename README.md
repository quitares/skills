# QA Skills for Claude Code

Two Claude Code skills for software quality assurance.

## Skills

### qa-request

Generates a structured, enterprise-grade QA audit request document for any software product. Produces a comprehensive Markdown document with user stories, acceptance criteria, and test scenario checklists that a QA engineer or AI agent can execute directly.

**Trigger phrases:** "write a QA doc", "create a testing checklist", "what should we test", "help me QA this", "prepare for a quality audit", "I need a test plan for my app"

### qa-audit

Executes a comprehensive QA audit on a codebase by scanning its architecture, identifying feature areas, and producing a structured findings report with severity ratings, reproduction steps, and coverage analysis.

**Trigger phrases:** "audit this repo", "check my code for issues", "QA this project", "find problems in my app", "run a quality check", "is this production ready"

## Install

```bash
claude install-skill qa-request.skill
claude install-skill qa-audit.skill
```

## Workflow

1. Use **qa-request** to generate a QA plan for your product
2. Use **qa-audit** to execute the audit against your codebase
3. For best results, use a different AI agent to audit than the one that built the code

## License

MIT
