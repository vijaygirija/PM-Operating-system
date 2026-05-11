# PM Operating System

> A multi-agent AI system that covers the full product lifecycle —
> from discovery and metrics through spec, review, engineering, QA, launch, and retrospective.
> Built by PMs, for PMs. Open source. Ready to use with Claude, GPT-4, or Gemini.

---

## Why this exists

Most PM tools solve one part of the job. Jira tracks tickets. Notion stores docs. ChatGPT drafts PRDs.
None of them operate as a *system* — where each step challenges the last, outputs feed forward,
and the whole pipeline enforces quality at every gate.

This repo gives every PM — at a startup, a scaleup, or a FAANG — the same operating rigor
that elite product teams at Google, Anthropic, and OpenAI use to ship products that move metrics.

---

## What's inside

Eleven specialized AI agents. Each owns a distinct role. Each has a defined system prompt,
structured JSON schema, and connects to the next agent in the pipeline.

| # | Agent | Role | Output |
|---|-------|------|--------|
| 00 | **Metrics** | Define north star + driver metrics | Metrics tree JSON |
| 01 | **Discovery** | User research synthesis, opportunity sizing | Insight report |
| 02 | **Data Analyst** | Validate business problem with data | Data summary |
| 03 | **Spec PM** | Write PRD, user stories, acceptance criteria | PRD JSON |
| 04 | **Director PM** | Critique PRD, validate problem-market fit | Review report |
| 05 | **AI Product Reviewer** | Evaluate AI-specific risks and design decisions | AI review doc |
| 06 | **Stakeholder Aligner** | OKR alignment, RACI, exec brief | Alignment doc |
| 07 | **Engineering Lead** | Technical breakdown, estimates, Jira tickets | Ticket JSON |
| 08 | **QA** | Test cases, edge cases, dependency map | Test plan |
| 09 | **Launch** | GTM checklist, rollout plan, comms brief | Launch plan |
| 10 | **Eval** | Write evals for AI feature implementations | Eval harness |
| 11 | **Retrospective** | Post-launch review, metric delta, learnings | Retro doc |

---

## How the pipeline works

```
[Discovery] → [Data] → [Spec PM] → [Director PM] → [AI Review*] → [Stakeholder]
                                          ↑ feedback loop ↓
                              [Eng Lead] → [QA] → [Launch] → [Eval] → [Retro]
```

`*` AI Review fires only when the spec involves an AI/ML feature.

Every agent receives the outputs of prior agents as context.
Director PM can reject a PRD and send it back to Spec PM with critique.
Retrospective feeds learnings back into the Metrics layer for the next cycle.

---

## What's different about this vs other PM tools

### Compared to template repos
Template repos give you a blank PRD doc. This gives you an agent that *writes* the PRD,
a second agent that *critiques* it, and a third that *validates the business problem with data*.
The quality gate is built in — not optional.

### Compared to Notion/Confluence
Those are storage systems. This is a workflow engine. Each agent is opinionated — it knows
what good looks like and will flag when something doesn't meet the bar.

### Compared to GPT-4 / Claude one-shot prompting
One-shot prompting gives you one perspective. This gives you seven specialized roles
reviewing the same problem from different angles — PM, Director, Engineer, QA, Launch —
the same as a real cross-functional review, without the calendar coordination.

---

## The 11 agents — detailed

### 00 · Metrics
**What it does:** Defines the metric tree before any spec work begins.
Every feature must be traceable to a Tier 1 metric. Nothing gets built without a clear answer
to "how will we know if this worked?"

**Inspired by:** Google's HEART framework, Anthropic's safety + capability tradeoff metrics,
OKR-driven development at all three companies.

**Outputs:**
- `tier_1_metric`: The north star — revenue, retention, activation, safety
- `tier_2_metrics`: Driver metrics that explain movement in Tier 1
- `guardrail_metrics`: What must not regress (latency, error rate, trust score)

---

### 01 · Discovery
**What it does:** Synthesizes user research before the PRD is written.
Patterns from customer interviews, support tickets, and competitive analysis.
Generates an opportunity hypothesis: "We believe [persona] struggles with [problem]
because [root cause], and solving it would deliver [business impact]."

**Why it's here (gap from original):** At Google and Anthropic, no spec gets written
without a discovery artifact. Writing a PRD without discovery is writing a solution
to a problem you haven't validated. This agent enforces the discipline.

**Outputs:**
- Synthesized pain points ranked by frequency and severity
- Persona map with jobs-to-be-done
- Opportunity hypothesis statement
- Competitive landscape summary

---

### 02 · Data Analyst
**What it does:** Validates the business problem with real data before requirements are written.
Pulls the data summary that gets attached to the PRD's business problem section.

**Outputs:**
- Quantified problem statement ("X% of users drop off at step Y")
- Baseline metric values (current state)
- Data confidence score (is the data trustworthy?)
- Flagged data gaps (what we don't know yet)

---

### 03 · Spec PM
**What it does:** Writes the full PRD. The most detailed agent in the system.

**PRD structure this agent produces:**

```
1. Business Problem
   - Current challenges (with data)
   - Impact on users / revenue / trust
   - Personas impacted
   - Data summary (from Data Analyst agent)

2. Goal
   - What success looks like in one sentence

3. Metrics
   - Primary metric (Tier 1 tie-in)
   - Secondary metrics
   - Guardrails

4. User Stories
   - As a [persona], I want [action], so that [outcome]

5. Acceptance Criteria
   - Functional requirements
   - Non-functional requirements (latency, availability, accessibility)
   - Edge cases

6. Impacted Product Areas
   - Features, surfaces, APIs, data models affected

7. Out of Scope
   - Explicit list of what this spec does NOT cover

8. Open Questions
   - Unresolved decisions and owners
```

**Why "Out of Scope" and "Open Questions" matter:** At Google and OpenAI,
these two sections prevent the most common spec failure mode —
scope creep and zombie decisions that block engineering mid-sprint.

---

### 04 · Director PM
**What it does:** Reviews the PRD with a critical, senior lens.
Does not rubber-stamp. Will send it back.

**Questions it asks:**
- Is this the right business problem to be solving right now?
- Is the data accurate and sufficient to justify the investment?
- Are the metrics measurable and tied to business outcomes?
- Is the scope appropriately sized for the investment?
- Are there higher-priority problems being ignored?
- Would you bet your quarterly OKR on this spec?

**Why this agent exists:** The single biggest productivity killer in product orgs is
building the right feature for the wrong problem, or the wrong feature for the right problem.
A Director PM agent that asks hard questions — every time, with no political overhead —
is the highest-ROI agent in the system.

---

### 05 · AI Product Reviewer *(new — not in original)*
**What it does:** Reviews any spec that involves an AI/ML component.
This agent only fires when the spec includes AI features.

**Why it's here (gap from original):** At Anthropic, OpenAI, and Google DeepMind,
AI PMs have a mandatory review step that non-AI PMs don't. AI products fail differently —
they hallucinate, they degrade under distribution shift, they create trust problems
when they're wrong. This agent encodes that expertise.

**What it reviews:**
- Failure mode mapping: how does this feature fail? What does the user see?
- Latency vs quality tradeoff: what's the acceptable p95 response time?
- Hallucination risk: where could the model produce wrong outputs, and what's the fallback?
- Prompt engineering decisions: is the prompt in the spec or deferred to engineering?
- Model selection rationale: why this model for this task?
- Safety and responsible AI: any bias, fairness, or misuse vectors?
- Eval coverage: are we measuring quality, not just availability?

---

### 06 · Stakeholder Aligner *(new — not in original)*
**What it does:** Produces the alignment artifacts needed before engineering starts.

**Why it's here (gap from original):** At Google, a spec doesn't go to engineering
without an OKR alignment doc and a cross-functional sign-off. At Anthropic, policy
and safety teams review AI feature specs before they're resourced. This agent generates
the scaffolding that makes that review possible without manual document creation.

**Outputs:**
- OKR alignment map: which company/team OKR does this spec serve?
- RACI matrix: who is Responsible, Accountable, Consulted, Informed?
- Exec brief (1-pager): problem, approach, risk, ask
- Dependency register: other teams whose work this relies on

---

### 07 · Engineering Lead
**What it does:** Reviews the approved PRD and produces technical artifacts.

**Outputs:**
- Technical impact assessment (what systems are touched)
- Architecture notes (approaches, tradeoffs)
- Dependency map (external services, APIs, teams)
- T-shirt size estimates per component
- Jira ticket breakdown (epic → stories → subtasks)
- Tech debt flags (what shortcuts would create future problems)

---

### 08 · QA
**What it does:** Writes the test plan from the PRD and engineering tickets.

**Outputs:**
- Test cases (happy path, edge cases, error states)
- Impact matrix (what existing functionality could break)
- Dependency test coverage (integrations to verify)
- Accessibility test cases
- Performance test cases (latency, load)
- AI-specific test cases (for features with AI components):
  - Output quality spot-checks
  - Prompt injection tests
  - Degraded model fallback tests

---

### 09 · Launch *(new — not in original)*
**What it does:** Produces the go-to-market plan for the feature.

**Why it's here (gap from original):** At Google, the PM owns the launch.
At OpenAI, every feature ships with a structured rollout plan and a comms brief.
The pipeline shouldn't end at "code merged." It ends at "users got value."

**Outputs:**
- Launch checklist (pre-launch gates: legal, security, accessibility, metrics instrumentation)
- Rollout plan (% rollout stages, kill-switch criteria)
- Internal comms brief (what to tell the company)
- External comms brief (what to tell users/press if applicable)
- Metrics baseline capture (what are the numbers before launch?)
- On-call runbook (who to call if it breaks)

---

### 10 · Eval
**What it does:** Writes evaluation harnesses for AI feature implementations.

**What it produces:**
- Eval dataset structure
- Scoring rubric (what "good" looks like for this feature)
- Regression test suite (baseline cases that must not degrade)
- Human eval protocol (when to involve human raters)
- Automated eval pipeline spec

---

### 11 · Retrospective *(new — not in original)*
**What it does:** Closes the loop. Reviews what happened after launch.

**Why it's here (gap from original):** The product development cycle isn't linear —
it's a loop. Every retro should update the Metrics layer for the next cycle.
PMs who don't retro are PMs who make the same mistakes twice.

**Questions it answers:**
- Did the metrics move? By how much vs target?
- What worked as expected? What didn't?
- What would we do differently?
- What did we learn about the user/problem?
- What should we tackle next?

**Outputs:**
- Metric delta report (target vs actual)
- Key learnings (structured)
- Follow-on opportunity hypotheses
- Updated assumptions log

---

## Repo structure

```
pm-operating-system/
│
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── .env.example
├── requirements.txt
│
├── agents/
│   ├── 00_metrics/
│   │   ├── system_prompt.md
│   │   ├── metrics_schema.json
│   │   └── examples/
│   ├── 01_discovery/
│   │   ├── system_prompt.md
│   │   ├── insight_schema.json
│   │   └── examples/
│   ├── 02_data_analyst/
│   │   ├── system_prompt.md
│   │   └── data_summary_schema.json
│   ├── 03_spec_pm/
│   │   ├── system_prompt.md
│   │   ├── prd_template.md
│   │   └── schemas/
│   │       ├── prd_schema.json
│   │       ├── user_story_schema.json
│   │       └── acceptance_criteria_schema.json
│   ├── 04_director_pm/
│   │   ├── system_prompt.md
│   │   ├── critique_rubric.md
│   │   └── review_schema.json
│   ├── 05_ai_product_reviewer/
│   │   ├── system_prompt.md
│   │   ├── failure_mode_template.md
│   │   └── ai_review_schema.json
│   ├── 06_stakeholder_aligner/
│   │   ├── system_prompt.md
│   │   ├── raci_template.md
│   │   └── alignment_schema.json
│   ├── 07_eng_lead/
│   │   ├── system_prompt.md
│   │   ├── ticket_schema.json
│   │   └── estimation_rubric.md
│   ├── 08_qa/
│   │   ├── system_prompt.md
│   │   └── test_case_schema.json
│   ├── 09_launch/
│   │   ├── system_prompt.md
│   │   ├── launch_checklist.md
│   │   └── launch_schema.json
│   ├── 10_eval/
│   │   ├── system_prompt.md
│   │   └── eval_schema.json
│   └── 11_retrospective/
│       ├── system_prompt.md
│       └── retro_schema.json
│
├── pipelines/
│   ├── full_pipeline.py           # End-to-end orchestration
│   ├── quick_prd.py               # Spec PM + Director only
│   ├── ai_feature_review.py       # Adds AI Reviewer to pipeline
│   └── post_launch_retro.py       # Launch + Eval + Retro
│
├── docs/
│   ├── how_it_works.md
│   ├── agent_design_principles.md
│   ├── customizing_agents.md
│   └── integrations.md            # Jira, Linear, Notion, Slack
│
├── examples/
│   ├── sample_prd_output.json
│   ├── sample_critique_output.json
│   └── sample_tickets_output.json
│
└── tests/
    └── agent_tests/
```

---

## Quick start

```bash
# Clone
git clone https://github.com/vijaygirija/PM-Operating-system
cd PM-Operating-system

# Install
pip install -r requirements.txt

# Configure
cp .env.example .env
# Add your ANTHROPIC_API_KEY to .env

# Run a quick PRD
python pipelines/quick_prd.py \
  --problem "Users drop off during onboarding" \
  --persona "new B2B user" \
  --metric "activation_rate"
```

---

## Design principles

**Every agent has a job and only that job.** The Spec PM writes specs. It doesn't critique them.
The Director PM critiques. It doesn't write tickets. Role clarity produces higher quality output
than generalist prompting.

**Structured output everywhere.** Every agent outputs valid JSON against a schema.
This enables programmatic pipelines, not just copy-paste workflows.

**Quality gates are mandatory, not optional.** The Director PM *will* send a bad PRD back.
The AI Reviewer *will* block a spec with unaddressed hallucination risk.
These agents are opinionated because quality is non-negotiable.

**The loop closes.** Discovery → Spec → Ship → Retro → next Discovery.
This is not a one-way pipeline. Learning compounds.

**Model-agnostic.** System prompts work with Claude, GPT-4, and Gemini.
Pick what's available in your stack.

---

## Integrations

| Tool | What it connects to |
|------|---------------------|
| Jira | Eng Lead ticket output → auto-creates epics + stories |
| Linear | Same as Jira for Linear-native teams |
| Notion | PRD JSON → Notion page with all sections |
| Slack | Launch agent posts comms brief to #product channel |
| BigQuery / Snowflake | Data Analyst agent queries your warehouse |
| GitHub | Retro agent reads closed PRs for engineering context |

Integration guides in `docs/integrations.md`.

---

## Contributing

This is an open-source project for the PM community.

Ways to contribute:
- Improve an agent's system prompt (open a PR against `agents/XX/system_prompt.md`)
- Add an example output to `examples/`
- Build an integration
- Add a new agent (open an issue first to discuss)
- Translate docs

See `CONTRIBUTING.md` for guidelines.

---

## Roadmap

- [ ] Web UI (Streamlit app for non-technical PMs)
- [ ] Slack bot integration (run agents from `/pm-spec` slash command)
- [ ] Multi-model benchmarking (compare Claude vs GPT-4 output quality per agent)
- [ ] Enterprise version with SSO and team sharing
- [ ] Agent memory (learnings from retros feed into future specs automatically)

---

## License

MIT. Use it, fork it, build on it.

---

## Acknowledgements

Built on ideas from how product teams at Google, Anthropic, and OpenAI operate.
Inspired by the `deanpeters/Product-Manager-Skills` repo and the AI PM community.

Star this repo if it saves you time. Open an issue if something's missing.
