# Agent Code Craftsmanship

> **Structured skills to make AI coding agents write code that humans actually want to maintain.**

---

## The Problem

"Vibe coding"—letting an AI agent generate code without engineering discipline—feels fast until you have to:

- **Review** a 500-line function with zero tests and cryptic variable names.
- **Debug** a regression introduced by an agent that rewrote your entire module to "clean it up."
- **Extend** a codebase where every file follows a different pattern, convention, and architectural philosophy.
- **Onboard** a junior engineer who has to reverse-engineer AI-generated spaghetti.

The speed is an illusion. The debt is real.

This repository exists to fix that.

---

## What This Is

A collection of **agent skills** — structured instruction sets consumed by LLM-based coding agents (Claude Code, OpenCode, Codex, Cursor, etc.).

Each skill encodes battle-tested software engineering principles into enforceable behavioral rules. Think of them as:

- **A senior engineer's voice** in your agent's ear.
- **A code review checklist** baked into the prompt layer.
- **A defense against vibe coding** through structured constraints.

---

## Quick Start

### Option 1: System Prompt

Copy the skill into your agent's system prompt or custom instructions:

```
You are a senior staff engineer. Follow the code-craftsmanship skill:
[ paste skills/code-craftsmanship/SKILL.md content here ]
```

### Option 2: Agent Framework Skill File

If your framework supports skill files (e.g., MaxAgent, `.claude/skills`), drop the `SKILL.md` into your skills directory:

```bash
# Example structure
mkdir -p ~/.agent/skills/code-craftsmanship
cp skills/code-craftsmanship/SKILL.md ~/.agent/skills/code-craftsmanship/
```

### Option 3: Pre-Commit Guard

Reference the skill in your PR template to remind human reviewers that AI-generated code must still pass human standards:

```markdown
## AI-Generated Code Checklist
- [ ] Follows [code-craftsmanship](skills/code-craftsmanship/SKILL.md) principles
- [ ] Includes tests for all new logic
- [ ] Minimal diff — no unnecessary rewrites
- [ ] Verified before submission
```

## Why Skills, Not Just Prompts?

A prompt is a one-time instruction. A **skill** is:

- **Reusable** across projects and agents.
- **Version-controlled** so your team's coding standards evolve deliberately.
- **Composable** — combine `code-craftsmanship` + `security-review` + `performance-budget` as needed.
- **Auditable** — when an agent produces bad code, you can trace it to a missing or weak skill, not a vague prompt.

---

## Contributing

We welcome skills that solve real engineering pain points. Before submitting:

1. **Dogfood it.** Run the skill through at least 5 real coding tasks with your agent.
2. **Measure the delta.** Does the output actually improve? Share before/after diffs in `examples/`.
3. **Keep it actionable.** A good skill tells the agent *what to do*, not just *what to value*.

> *"The only way to go fast is to go well."* — Robert C. Martin
