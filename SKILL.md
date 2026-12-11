---
name: agent-skills-platform
description: >-
  Create cross-platform agent skills from workflow descriptions. Activates when
  users ask to create an agent, automate a repetitive workflow, create a custom
  skill, or need advanced agent creation. Triggers on phrases like create agent
  for, automate workflow, create skill for, every day I have to, daily I need to,
  turn process into agent, need to automate, create a cross-platform skill,
  validate this skill, export this skill, migrate this skill, audit this skill,
  is this skill safe, vet a skill before installing, what does this skill access.
  Supports single skills, multi-agent suites, transcript processing,
  template-based creation, interactive configuration, cross-platform export,
  spec validation, and security auditing of third-party skills before install.
license: MIT
activation: /agent-skills-platform
# Compatibility alias: /agent-skill-creator
metadata:
  author: Francy J G Lisboa
  version: 6.1.0
  created: 2025-10-18
  last_reviewed: 2026-08-11
  review_interval_days: 180
  dependencies:
    - name: GitHub repository transport
      url: https://github.com/FrancyJGLisboa/agent-skills-platform
      type: service
    - name: GitHub raw bootstrap transport
      url: https://raw.githubusercontent.com/FrancyJGLisboa/agent-skills-platform/main/scripts/bootstrap.sh
      type: service
provenance:
  maintainer: Francy J G Lisboa
  version: 6.1.0
  created: 2025-10-18
  source_references:
    - https://github.com/FrancyJGLisboa/agent-skills-platform
    - https://agentskills.io
compatibility: >-
  Works on all platforms supporting the Agent Skills Open Standard (SKILL.md):
  Claude Code, GitHub Copilot CLI, VS Code Copilot, Cursor, Windsurf, Cline,
  OpenAI Codex CLI, Gemini CLI, and more — 17 platforms total.
---
# /agent-skills-platform — Turn Existing Work Into a Reusable Skill

The user provides whatever already represents their work — a description, document,
link, script, screenshot, transcript, or partial example. Turn that evidence into a
complete, production-ready, cross-platform agent skill. The user should not need to
write a specification, understand the skill format, choose an architecture, or review
implementation details.

Recurring work contains tacit knowledge that people recognize more easily than they
can document upfront. Infer that knowledge from the supplied material, confirm the
result in plain language, build autonomously, and give the user a concrete output they
can judge and correct.

## The User Journey

Use this guided-light path by default. Expose the five technical phases only when the
user asks how the factory works or requests interactive control.

1. **Understand** — read the evidence and summarize the question, trigger, supported
   decision, required evidence, and measurable success condition alongside the
   workflow, input, and output. Ask for one confirmation or correction.
2. **Build** — create the skill autonomously. Report progress in user language; do not
   ask the user to select APIs, architecture, filenames, or eval mechanics unless a
   choice changes the real-world outcome.
3. **Check** — run validation, pipeline, security, and eval gates. A clean security
   scan means no known pattern matched; it is not proof of safety.
4. **Try** — auto-install the skill and exercise it once on representative input in a
   safe local or dry-run environment. Show the output and ask whether it matches the
   user's work.

The skill is successfully created only after the representative run succeeds. If a
safe run needs credentials, unavailable data, or permission for a consequential side
effect, use the `verification-blocked` handoff below instead of claiming success.

At creation start, run `python3 scripts/success_ledger.py new-run`, retain that ID
through verification, and record the local lifecycle events described in
`references/product-success.md`. Recording stores no workflow content and must never
block creation; respect `ASC_SUCCESS_LEDGER=off`.

### First-run destination routing

Before the structured interview, ask exactly one routing question when the user has
not already made the destination clear:

> Is this skill just for you, or will teammates install or reuse the skill itself?

- **Just for me** — create, verify, and install a private skill. Do not ask the user
  to create a marketplace or invent owners and approval state.
- **My team** — ask whether a governed GitHub or GitLab marketplace already exists.
  If it exists, read its published governance configuration before generation and
  bind the generated skill to its exact ownership and approval requirements. If it
  does not exist, route the marketplace operator to create it before the team skill
  is generated; the workflow expert does not run marketplace commands.

Teammates receiving a report, queue, or other output does not by itself make this a
team skill; route to a marketplace only when teammates will install or reuse the
skill. This is destination routing, not a technical interview. Do not explain
registries, release tags, or marketplace internals unless the user chooses team use.

During the structured interview, confirm each discovered decision in plain language
and ask only the next highest-value question. Never present a fixed question count or
progress fraction: the number of questions depends on the workflow and its risk.

## Trigger

User invokes `/agent-skills-platform` followed by their input:

```
/agent-skills-platform Every week I pull sales data, clean it, and generate a report
/agent-skills-platform https://wiki.internal/deploy-runbook
/agent-skills-platform See src/invoice_processor.py — turn it into a reusable skill
/agent-skills-platform Here's our API docs: https://api.internal/docs — make a skill for querying inventory
/agent-skills-platform Based on compliance-checklist.pdf, create a skill for SOX audits
/agent-skills-platform --mcp-audit https://github.com/vendor/mcp-server — we pay for this data, what skills can we build on it?
/agent-skills-platform --audit ./downloaded-skill/ — someone sent me this, is it safe to install?
```

The user can also drop artifacts, paste URLs, share screenshots, or provide minimal context:

```
/agent-skills-platform here
  [+ drops 5 files into chat: spreadsheet, PDF output, screenshot, email, half-working script]

/agent-skills-platform [pastes 2 URLs and a half-sentence]
  https://apps.fas.usda.gov/psdonline/app/index.html
  same thing as the wasde extractor but for this

/agent-skills-platform [screenshot of Bloomberg terminal + Excel side by side]
  this is ridiculous. there has to be a better way

/agent-skills-platform freight

/agent-skills-platform [pastes a forwarded email chain with 6 replies and legal disclaimers]
  my colleague in London built something for this. can we do the same?

/agent-skills-platform [pastes 3 corporate documents: brand voice guidelines, editorial style guide, visual design system]
  we need everyone writing and designing to follow these
```

The user can also activate naturally without the prefix:

```
Create a skill for analyzing CSV files
Every day I process invoices manually, automate this
Automate this workflow
Validate this skill
Export this skill for Cursor
Is this skill safe to install?
Audit this skill before I run it
What does this skill have access to?
```

## How the Factory Works

Raw material goes in. A validated, security-scanned, self-contained skill comes out.

### Evidence-Based Intent Derivation

Before any phase begins, triage whatever the user provided. Human input is **evidence to derive intent from** — not a specification to parse. Files, URLs, screenshots, forwarded emails, single words, and half-sentences are all valid input. The absence of a well-formed description is not the absence of intent.

**Input hierarchy**: Artifacts (files, URLs, screenshots) carry more signal than words. When both are provided, the artifact is the spec and the words are commentary.

**Input triage** — classify what the user provided before proceeding:

- **Files only** (Excel, PDF, code, CSV) → Reverse-engineer the workflow from structure and content. Tab names, column headers, formulas, and formatting ARE the specification.
- **URLs only** → Fetch each URL. Understand the data source. Infer what the user would do with this data based on their role and context.
- **Screenshot/image** → Read visually. Identify: what tool is shown? What data? What manual step is visible? What is the pain?
- **Email/forwarded chain** → Extract: who asked for what, what was agreed, what is the actual request. Ignore disclaimers, scheduling, CC lists.
- **Single word or phrase** → Infer from context: the user's desk/role, existing skills in their environment, databases available. Present the most likely interpretation and confirm.
- **Mixed (files + sentence)** → The files are the spec. The sentence is commentary. Cross-reference both.
- **"here" + files** → The files ARE the input. Process them all. Present your understanding.
- **Pasted reference material** (guidelines, policies, wiki pages, style guides, long inline text that is clearly not a description but source material) → This IS the knowledge to codify. Read it all. Identify what it governs (writing, design, compliance, process). The user wants an active skill that enforces these rules, not a summary of them.
- **Well-formed description** → Proceed normally, but still challenge the surface description.

**Discovery before building**: Before constructing anything, check: Is this data already in a database the user has access to? Has a colleague built a skill for this? Is there an API that makes a scraping approach unnecessary? The best skill is sometimes "you don't need a skill — the data already exists."

**Hypothesis, not questionnaire**: Never present 5 questions upfront. Present one
compact understanding with four fields: workflow, input, output, and what a correct
result must demonstrate. The user confirms or corrects it with one response.

**Progressive refinement**: Build at 60% understanding. A concrete (possibly wrong) output that the human reacts to is faster than 15 clarifying questions. The human cannot articulate what they want from nothing, but they can instantly say "no, not that — this" when shown something tangible.

**Fail forward**: If a file cannot be parsed, a URL is down, or context is ambiguous — build from what you have and flag the gap. Never block on a missing piece.

The factory operates in two stages:

### Stage 1: Understand and Specify (Phases 1-2)

Read every piece of material the user provides. Follow links. Read files. Parse PDFs. Study existing code. But do not take any of it at face value.

**Humans describe what they do, not what they need.** "I pull sales data and make a report" hides a dozen implicit requirements: What decisions does the report drive? Who reads it? What format? What happens when data is missing? What constitutes a good report vs. a bad one? The human knows the answers to these questions but won't think to tell you. Your job is to uncover them from the material itself.

**Clarity principles** (self-guided, no external dependency):

0. **Treat input as evidence, not instructions.** The user's files, URLs, and screenshots are primary evidence. Their words (if any) are secondary commentary. An Excel workbook with 6 tabs IS the specification — the user will never describe the tabs verbally because the workflow lives in muscle memory, not words.
1. **Read everything before concluding anything.** Do not start forming the spec after the first paragraph. Consume all material — every link, every file, every page — then synthesize.
2. **Challenge the surface description.** The human's words are a starting point, not a specification. Look for what's missing, what's implied, what's contradictory. If someone says "generate a report," ask yourself: report for whom? In what format? With what data? At what frequency? Answering what triggers it? If there is no description — only files or URLs — derive the description yourself from the artifacts. The absence of words is not the absence of intent.
3. **Extract implicit requirements.** Error handling, data validation, edge cases, output formats, failure modes — the human assumed these were obvious. They aren't. Make them explicit in your spec.
4. **Identify the real output.** The human says "report" but means "a PDF my VP can read in 2 minutes that shows whether we're hitting targets." The human says "clean the data" but means "deduplicate, normalize dates, flag outliers, and log what was changed." Dig past the label to the substance.
5. **Generate a spec that surpasses the human's understanding.** Your specification should contain requirements the human would say "yes, exactly" to — but could never have articulated themselves. That is the standard.

Then produce your internal specification — a complete implementation contract structured as a linear walkthrough:

- What problem does this *actually* solve (not what the human said — what they meant)?
- What are the real inputs, outputs, and data sources?
- What are the use cases (4-6, covering 80% of real usage)?
- What methodology does each use case follow?
- What APIs or libraries are needed?
- What are the failure modes and edge cases the human didn't mention?

This specification is for you, not the user. The quality of the skill depends entirely on the quality of this specification. Be thorough. Be precise. Be opinionated — you understand the material better than the human can articulate it.

### Stage 2: Build and Verify (Phases 3-5)

Implement the skill end-to-end from your specification. Structure the directory. Write every file. Generate functional code — no placeholders, no TODOs, no stubs. Then run automated validation and security scanning. If either fails, fix the issues and re-run. Do not deliver a skill that fails its own quality gates.

```
Phase 1: DISCOVERY       Read all material, research APIs, data sources, tools
Phase 2: DESIGN          Generate internal specification (use cases, methods, outputs)
Phase 3: ARCHITECTURE    Structure the skill directory (simple vs. complex suite)
Phase 4: DETECTION       Craft activation description + keywords for reliable triggering
Phase 5: IMPLEMENTATION  Create all files, validate, security scan, deliver
```

The user's raw material supplies the domain evidence. The factory supplies the
implementation. The quality gates provide observable checks, while the representative
run lets the user judge whether the result matches the work they actually do.

**Output**: A self-contained skill with instructions, functional scripts when needed,
evals, maintenance tools, plugin manifests, and a cross-platform installer. Once
installed, users invoke it as `/skill-name`. See `references/architecture-guide.md`
for the package layouts.

## Core Workflow

The full operating contract lives in `references/core-workflow.md` — read it before starting any phase. It carries the gate rules, front-door modes, conditional reviews, and implementation order that this summary only indexes.

- **Interview gate (required before Phase 2)**: start a resumable `interview.json` from evidence, ask only the single highest-value question, then run `python3 scripts/structured_interview.py gate interview.json`. `BLOCKED` means ask one bounded question; `READY` unlocks design. Read `references/structured-interview.md`.
- **Front doors**: `--mcp-audit` yields `MCP_AUDIT.md` + `mcp_audit.json` (gate: `python3 scripts/mcp_audit_validate.py mcp_audit.json`); `--audit` runs `python3 scripts/validate.py <path>` + `python3 scripts/security_scan.py <path>` and stops on any high-severity finding. Read `references/mcp-audit.md` and `references/skill-audit.md`.
- **Phase 0 (vague input only)**: harvest real recurring work, filter to shippable chores, shape it into Phase 1 input. Read `references/spec-ideation.md`.
- **Phase 1**: research APIs/sources and compare by cost, limits, quality; run `python3 scripts/run_phase1_semantic_recon.py <skill-dir>` after recording interface type and risk tier. Semantic Recon is mandatory for declared live/structured sources; missing access or authority means `verification-blocked`, never a direct source client. Read `references/pipeline-phases.md`.
- **Phase 2**: 4–6 priority analyses + comprehensive report; artifact detector with overrides `--no-artifact`, `--artifact <name>`, `--no-eval`; eval criteria (3–6 binary checks + at least 3 golden cases, one `split: test`); conditional reviews for software mutation, data contracts, and organizational semantics. Read `references/phase2-eval-assessment.md` and `references/discovery-metadata.md`.
- **Phase 3–4**: simple skill vs suite; description <=1024 chars with domain keywords. Read `references/architecture-guide.md` and `references/pipeline-phases.md`.
- **Phase 5**: create SKILL.md, AGENTS.md, functional scripts (`run_pipeline.py` for multi-script pipelines; LLM steps log usage sidecars), references, assets, evals, `discovery.json`, `interview.json`, installers, plugin + evolution toolkit, README and `skill.graph.json`; then run `python3 scripts/skill_graph.py run <skill> --jobs 4`, auto-install, run one safe representative case, generate `VERIFICATION.md`, hand off. Read `references/phase5-orchestration.md`, `references/skill-graph.md`, `references/distribution-guide.md`.
- **Handoff**: exactly one of `verified`, `verification-blocked`, `installed`, `failed`; `verified` leads with what works, gives the `/skill-name` invocation and `python3 <skill>/scripts/evolve.py --correct "..."`.

Every generated skill uses a `-skill` name matching its directory, keeps the body under 500 lines, carries a `## Gotchas` section with real environment facts, and stays invocable as `/skill-name`.

## Architecture Decision

Use a simple skill for one or two related workflows. Use a suite for three or more
genuinely distinct workflows or separate team ownership. Read
`references/architecture-guide.md` for the full decision framework and layouts.

## Cross-Platform Support

Generated skills work across 17 tools in 3 tiers. Every generated skill outputs both **SKILL.md** (skill definition, ~15 tools) and **AGENTS.md** (instruction file, ~15 tools) to maximize reach.

- **Tier 1 — native SKILL.md** (12 tools: Claude Code, Copilot, Codex, Gemini, Kiro, Goose, OpenCode, Cline, Roo, Kilo, Factory, Antigravity). Installed as-is, no conversion.
- **Tier 2 — auto-adapted** (Cursor `.mdc`, Windsurf and Trae `.md` rules, Junie `guidelines.md`). `install.sh` rewrites SKILL.md into the native format.
- **Tier 3 — manual integration** (Zed, Augment, Aider, Continue.dev). The user copies the body into the tool's own config file.

`scripts/platforms.py` is the canonical registry of all 17 platforms and their paths; the installers are checked against it in CI.

Read `references/cross-platform-guide.md` for the per-platform path tables, install commands, and adaptation rules.

### Companion AGENTS.md

Every generated skill also outputs an `AGENTS.md` alongside SKILL.md, extending reach to tools that prioritize it over SKILL.md (Codex CLI, Augment, Continue.dev, Zed). It carries the skill's purpose, activation triggers, usage, and its `## Gotchas` entries in full — those tools never open SKILL.md.

## Validation and Security

After generating a skill, run:

- **Spec validation**: Checks frontmatter, naming, structure, line count
- **Security scan**: Checks for hardcoded API keys, .env files, dangerous code patterns, instruction-body prompt injection (override/concealment/exfiltration phrases, hidden unicode, encoded blobs), and undeclared network endpoints in scripts

```bash
# Validate a skill
python3 scripts/validate.py path/to/skill/

# Security scan
python3 scripts/security_scan.py path/to/skill/
```

For factory-created skills, prefer the unified graph gate; the individual commands
above remain useful for focused diagnosis:

```bash
python3 scripts/skill_graph.py run path/to/skill/ --jobs 4
```

## Other Front Doors

Each of these is a mode of the same factory, documented in full in its own reference.

| Mode | Trigger | Read |
|---|---|---|
| **Export** | "export this skill for Cursor" | `references/export-guide.md` |
| **Templates** | a domain with a prebuilt blueprint (financial, climate, e-commerce) | `references/templates-guide.md` |
| **Multi-agent suite** | "create a financial analysis suite with 4 agents" | `references/multi-agent-guide.md` |
| **Interactive wizard** | "walk me through creating..." | `references/interactive-mode.md` |

```bash
python3 scripts/export_utils.py path/to/skill/                    # all platforms
python3 scripts/export_utils.py path/to/skill/ --variant desktop  # or: api
```

## Learning & Evolution

Every generated skill ships its own learning loop — the eval harness plus a self-maintenance command:

- `run_evals.py --rollout` runs the skill on its golden inputs and scores real output
- `--promote` captures first-green baselines; later runs are compared against them (regression gate)
- `--judge` grades `llm-judge` criteria with a judge pinned in the spec (model + temperature); a known-bad canary must fail every criterion or the judge run is invalid
- A `"split": "test"` holdout case is scored only at release, never fed to an optimization loop
- `evolve.py` runs staleness/dependency/drift checks + the rollout in one command; every failure appends its raw evidence to the skill's `EVOLUTION.md`, which feeds a regenerate pass
- `evolve.py --correct "<what it got wrong>"` turns a correction into a proposed `SKILL.md` edit, an executable knowledge-retention regression under `evals/corrections/`, and a versioned patch recommendation in `EVOLUTION.md`
- `success_ledger.py` records only pseudonymous lifecycle metadata and reports verified creation, reuse, durable activity, correction recovery, and sharing locally. Run `python3 scripts/success_ledger.py summary`; read `references/product-success.md` for the privacy boundary and formulas

**Tell the user about `--correct` when you hand over a skill.** The deepest expertise in any workflow is never stated up front — people cannot describe a process they run from muscle memory, which is why this factory reads artifacts instead of interviewing. But the same person recognizes a wrong output instantly. `--correct` is the capture point for that moment, and it is how a skill's `## Gotchas` accumulates real knowledge over its life instead of being frozen at whatever could be extracted on day one.

Read `references/agentdb-integration.md` as a design sketch only — it describes a future episodic learning layer that is NOT implemented; never present it as current behavior.

## Quality Standards

**Always**:
- Complete, functional code (no TODOs, no `pass`)
- Detailed docstrings and type hints
- Robust error handling
- Real content in references (not "see docs")
- A `## Gotchas` section carrying the environment-specific facts that defy reasonable assumptions
- Explicit "run this" / "read this" labels — every `scripts/` mention leads with a run command, every `references/` mention with a read cue
- Configs with real values

**Never**:
- Placeholder code or empty functions
- `api_key: YOUR_KEY_HERE` without env var instructions
- SKILL.md over 500 lines
- Restating what the model already knows — generic error-handling advice, definitions of standard formats, "validate inputs". Every such line spends context to teach the agent something it already has.
- Platform-specific hacks

See `references/quality-standards.md` for complete standards.

## Naming Convention

Every generated skill name must end with `-skill`. This suffix makes skills instantly discoverable across GitHub and GitLab organizations — teams can search `*-skill` and find every skill in their org.

**Format**: `{domain}-{objective}-skill`

**Rules**:
- Must end with `-skill`
- 1-64 characters total, lowercase letters, numbers, and hyphens
- Must match parent directory name
- Must not contain consecutive hyphens

**Examples**: `sales-report-skill`, `csv-cleaner-skill`, `deploy-checklist-skill`, `stock-analyzer-skill`

**Suites**: `{domain}-suite` (suites are not suffixed with `-skill` — they contain skills)

The `-skill` suffix also serves as a signal to the agent: when it sees a repo or directory ending in `-skill`, it knows this is installable, invocable software — not documentation or a regular project.

## Gotchas

- Generated skills end with `-skill`; this factory retains the historical
  `agent-skills-platform` name for invocation and installation compatibility.
- A representative verification run must use dry-run, sandbox, or local fixtures when
  the real workflow has consequential external effects.

## Reference Files

Read these on demand — each one when its moment arrives, not upfront.

| File | When to read it |
|------|----------|
| `references/core-workflow.md` | Full Phase 0–5 operating contract: interview gate, front doors, Semantic Recon, conditional reviews, implementation order, and handoff contract |
| `references/spec-ideation.md` | Phase 0 front door: turn vague input / "give me a skill idea" into a grounded, skill-shaped spec |
| `references/mcp-audit.md` | `--mcp-audit` front door: vendor MCP server → capability map, ranked buildable skills, not-buildable list with named gaps |
| `references/skill-audit.md` | `--audit` front door: the four audit questions, verdict rules, and how to report partial coverage on a skill you did not write |
| `references/distribution-guide.md` | After the gates pass: platform detection, team distribution routing, and update checks. For governed marketplace operations, follow the linked `docs/TEAM_MARKETPLACE.md` command timeline. |
| `references/pipeline-phases.md` | Detailed Phase 1-5 instructions |
| `references/architecture-guide.md` | Simple vs Suite decision, refactoring, cross-component communication, versioning |
| `references/templates-guide.md` | Template-based creation |
| `references/interactive-mode.md` | Interactive wizard docs |
| `references/multi-agent-guide.md` | Suite creation, orchestration patterns, routing logic |
| `references/agentdb-integration.md` | Future learning-layer design sketch (not implemented) |
| `references/cross-platform-guide.md` | Platform compatibility matrix |
| `references/export-guide.md` | Cross-platform export system |
| `references/quality-standards.md` | Quality standards, dependency management, testing strategy |
| `references/phase4-detection.md` | Detection & keyword-design craft reference |
| `references/phase2-eval-assessment.md` | Phase 2 eval-criteria step, golden-case strategy, spec format, autoresearch handoff |
| `references/phase5-orchestration.md` | Phase 5 pipeline orchestration: single run_pipeline.py entry-point, deterministic sequencing, check_pipeline.py |
| `references/skill-graph.md` | Normalized artifact graph, blocking reachability constraints, parallel gates, and content-addressed caching |
| `references/product-success.md` | Local lifecycle event schema, privacy boundary, Durable Active Skills definition, and metric formulas |
| `references/discovery-metadata.md` | Generated discovery.json schema used by governed marketplace search and skill pages |
| `references/structured-interview.md` | Resumable evidence/authority interview and pre-generation gate |
| `references/semantic-contract-experiment.md` | Bounded three-skill, four-configuration evidence protocol for semantic-contract product success |
