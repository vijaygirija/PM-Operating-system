# Contributing to PM Operating System

Thank you for contributing. This repo exists to make every PM better.
Every improvement you make here helps thousands of PMs ship better products.

---

## What you can contribute

### 1. Improve an agent's system prompt
The system prompts in `agents/XX/system_prompt.md` are the heart of this repo.
If you've used an agent and found a better way to prompt it — open a PR.

**Good improvements:**
- Adding few-shot examples that improve output quality
- Making the output schema stricter or more useful
- Adding industry-specific context (B2B, consumer, AI products)
- Fixing prompts that produce vague or generic output

### 2. Add example outputs
Real examples help new users understand what good output looks like.
Add them to `examples/` as JSON files.

### 3. Build an integration
Connect an agent's output to a real tool (Jira, Linear, Notion, Slack).
Add the integration code and docs to `docs/integrations.md`.

### 4. Report a bad output
If an agent produced something wrong, misleading, or unhelpful — open an issue.
Include: the input you gave, the output you got, and what you expected.

### 5. Propose a new agent
Open an issue first. Describe: what the agent does, who needs it, what it outputs.
We'll discuss before you build it.

---

## How to submit a PR

1. Fork the repo
2. Create a branch: `git checkout -b improve-spec-pm-prompt`
3. Make your changes
4. Test the prompt manually with Claude or GPT-4
5. Add a brief note in the PR description: what you changed and why
6. Submit the PR

---

## Ground rules

- One concern per PR (don't mix a prompt improvement with a new integration)
- Test your prompts before submitting — include a sample output in the PR
- Keep system prompts in plain English — no jargon, no over-engineering
- Respect the JSON schema contracts — downstream agents depend on them

---

## Questions?

Open an issue with the label `question`. We'll respond.
