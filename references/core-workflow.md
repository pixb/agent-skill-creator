# Core Workflow

## Structured interview gate (required before Phase 2)

Do not require the user to invent a complete prompt or semantic contract. Start a
resumable `interview.json` from the problem they can describe. Inspect their supplied
materials and environment first; record evidence-backed agent conclusions as
`proposed`, competing meanings as `conflicting`, and ask only the single highest-value
question returned by the interview state. The agent discovers, compares, structures,
remembers, proposes, and tests. Identified humans confirm business meaning, authority,
consequences, and risk.

Run `python3 scripts/structured_interview.py gate interview.json` before Phase 2.
`BLOCKED` means continue discovery or ask one bounded decision question; never fill
the field with invented certainty. `READY` permits design and generation. Read
`references/structured-interview.md` for commands, states, and authority rules.

## Phase 0: Spec Ideation (only when input is too vague to spec)

Most input names a workflow — skip straight to Phase 1. But when the user arrives
**without a skill in mind** — one word ("freight"), a shrug ("there has to be a
better way"), an explicit "give me a skill idea / what should I automate", or a
dumped transcript with no goal — you cannot spec what does not yet exist. Do not
guess a skill and build it. First help them find one: harvest their *real
recurring work* (never invent chores), filter to what a skill factory can actually
ship (repeatable + markdown/scripts + data-centric + binary-checkable — drop
apps/games/firmware), and shape the chosen chore into the workflow Phase 1 needs.
The counterintuitive rule: the best skill is the *boring, repeated, obvious* chore,
not the clever one.

See `references/spec-ideation.md` for the harvest → filter → shape procedure and
its held-out bellwether.

## MCP Capability Audit (`--mcp-audit` — feasibility map instead of a build)

When the user points at a **vendor's MCP server** and asks what can be built on
it ("we pay for data from vendor X, exposed via their MCP — what skills can we
create on top?"), the deliverable is a *feasibility map*, not code. Enumerate the
server's real tool inventory (live `tools/list`, or file/line citations from the
repo — never prose docs alone), map the data surface, and split candidate skills
into **ranked buildable** (every step mapped to a named tool, orchestration
classified `agent` vs `script`) and **not buildable** (exact missing primitive
named, closest existing tool cited). The architectural line: generated pipeline
scripts cannot call MCP tools at runtime, so `script`-orchestrated candidates
must declare a non-MCP data path (`rest` / `export` / `agent-handoff`).

Outputs: `MCP_AUDIT.md` (human) + `mcp_audit.json` (machine), gated by
`python3 scripts/mcp_audit_validate.py mcp_audit.json` — fix findings until
exit 0. A chosen buildable candidate then enters Phase 1 as a normal build.

See `references/mcp-audit.md` for the full procedure, report schema, and the
held-out human spot-check.

## Skill Audit (`--audit` — vet a skill you did not write)

When the user points at a skill **they did not create** — a download, a colleague's folder, a registry entry — the deliverable is a verdict on whether it is safe to install, not a build.

A skill is not a document. It ships executable scripts that run with the user's filesystem access and whatever API keys are in their environment, and its instruction body is read by the agent at load time, before any code runs. Installing one is taking a dependency on a stranger's software.

Run both gates, then answer in plain language: what does it reach, what can it read or write, does the instruction body try to steer the agent, and does the code match what the frontmatter claims?

```bash
python3 scripts/validate.py <path>
python3 scripts/security_scan.py <path>
```

Any **high-severity** finding → report as unsafe, name the finding and its file:line, and stop. Never install it and never offer a workaround. A clean scan is **not** proof of safety — it means no known pattern matched; say so, and say which files you actually read.

Read `references/skill-audit.md` for the four audit questions in full, the verdict rules, and how to report partial coverage.

## Phase 1: Discovery

Research available APIs and data sources for the user's domain. Compare options by
cost, rate limits, data quality, and documentation. Propose the best technical option
with evidence. The agent may decide reversible implementation details; a human owner
must confirm choices that establish organizational meaning or accept consequential
risk. Update `interview.json` throughout discovery and ask no question whose answer
can be obtained from the supplied environment.

After recording the structured data interface and risk tier, run
`python3 scripts/run_phase1_semantic_recon.py <skill-dir>`. This deterministically
emits `semantic_recon.sources` from the discovered interface types, authoritative
sources, recurrence trigger, and declared risk; then it invokes the gate and
orchestrator. Do not hand-write this list. When a required source has a configured
Semantic Recon runner, it creates/contracts the source, records its resolved identity,
and resumes only after the contract gate passes.

### Semantic Recon path (default for declared sources)

Before designing a skill that uses any declared live or structured source, run
Semantic Recon by default. This applies to:

1. A source is a `DATA_API`, `DATABASE`, `MCP_SERVER`, `CODEBASE`, or remotely
   served `DATA_FILE`.
2. The source is required by the workflow, regardless of whether reuse or blast
   radius has already been proven.

`--semantic-recon` is retained as a compatibility flag; it no longer opts into the
gate because the gate is automatic. Only a workflow with no external or structured
source may omit Semantic Recon.
Never silently skip the path because probing is inconvenient: if the target qualifies
but access, the blast-radius decision, or the out-of-scope boundary is unavailable,
record `verification-blocked` and do not generate a direct source client.

When this path applies, invoke `/semantic-recon` before Phase 2. Its target profile
must name the blast radius and out-of-scope boundary; freeze holdout questions before
discovery; then use the completed contract rather than re-deriving source behavior.
The generated skill must load exactly one registered `data_contract_<id>`, run its
health check, route requests through `validate_query()`, preserve its provenance
formatter, and treat a refusal or drift report as a safe stop. Add both success and
refusal cases to the generated evals. Record the contract id, resolved path, target
type, required operations, and freshness check in `discovery.json` as a
`semantic_recon` dependency block. Semantic Recon establishes what the source does;
the authorized domain owner still establishes organizational meaning.

See `references/pipeline-phases.md` for detailed Phase 1 instructions.

## Phase 2: Design

Define 4-6 priority analyses covering 80% of use cases. For each: name, objective, inputs, outputs, methodology. Always include a comprehensive report function.

See `references/pipeline-phases.md` for detailed Phase 2 instructions.

**Phase 2 includes an Artifact Opportunity Assessment step.** After the
domain is identified, the creator runs `scripts/artifact_detector.py` on
the description. If the output is visualizable (time series, comparison,
KPIs, or structured rows), one of four bundled React templates is inlined
into the generated SKILL.md along with Claude's artifact emission
protocol. The artifact renders in Claude environments; in other hosts the
component source appears as fenced code and the markdown analysis is
unchanged. See `references/phase2-artifact-assessment.md` for details.

**Override flags** — parse the user's prompt for these tokens BEFORE calling the detector:
- `--no-artifact` anywhere in the user's prompt: skip the assessment entirely and generate the skill without any artifact template, exactly as v4 did. Strip the token from the prompt before passing it to Phase 1.
- `--artifact <name>` (where `<name>` is `line-chart`, `bar-chart`, `kpi-cards`, or `data-table`): skip the detector and inline the named template directly. If `<name>` is not one of the four valid names, reject with an error listing the four valid values and stop. Strip the flag and value from the prompt before passing it to Phase 1.
- `--no-eval` anywhere in the user's prompt: skip the Eval Criteria Definition step (below); the generated skill carries no `evals/` directory and no `run_evals.py`. Strip the token from the prompt before passing it to Phase 1.

When neither flag is present, call the detector and let it decide.

**Phase 2 also includes an Eval Criteria Definition step.** After the use
cases are defined, derive the skill's loss function: 3–6 binary checks (each
graded by a shell `command` or flagged `llm-judge`) plus at least 3 golden
cases — seeded from the user's artifacts when available, otherwise synthesized
as input-only `pending-first-green` cases. Present them for a one-word
thumbs-up. The spec is written in Phase 5 to `evals/<name>.eval.md` and ships
with the skill as an instant regression test, formatted so
`autoresearch-universal` consumes it directly (its rule 18). Eval generation is
**on by default**; `--no-eval` opts out. See
`references/phase2-eval-assessment.md` for criteria rules, the golden-case
strategy, the JSON spec format, and the optimize handoff.

**Phase 2 also classifies software mutation.** If the generated skill creates or
modifies application code, schemas, models, persistence, serialization, caches,
synchronization, migrations, or stateful features, review the affected representation
before designing the implementation. Name the affected structures, invariants, single
sources of truth, invalid states that must be unrepresentable, and allowed state
transitions. Unknown invariants block implementation; do not substitute a generic
checklist. Non-software skills declare that this conditional review does not apply.
Read `references/discovery-metadata.md` for the schema, then record the result in
`discovery.json`.

**Phase 2 also classifies structured data interfaces.** If the generated skill reads
an API, MCP tool/resource, database, structured file, event stream, or schema
registry, establish the data contract before designing its processing logic. Inspect
authoritative documentation and, when safely accessible, one representative sample;
record entities, identifiers, relationships, field semantics, invariants, freshness
and pagination, nullability, and blocking readiness checks. Do not infer undocumented
semantics from field names or treat a successful connection as schema proof. Missing
authority or unresolved ambiguity blocks useful execution. Non-structured workflows
declare that this conditional contract does not apply. Read
`references/discovery-metadata.md` for the schema.

For a source that qualified for the Phase 1 Semantic Recon path, the completed
Semantic Recon contract is the data contract. Do not replace it with a one-sample
inventory or duplicate its rules in prose; reference its identity and enforce its
validator at runtime.

**Phase 2 also classifies organizational semantics.** When a correct answer depends
on business definitions, scope, grain, units, time interpretation, or which source
wins, require the human domain owner to approve a versioned semantic contract. Record
ordered source precedence, owner, validity and review dates, exact dependencies, and
the legitimate `answer`, `ask`, and `refuse_unknown` outcomes. The agent may draft and
document this representation but cannot establish authority. Unresolved meaning must
ask the declared clarification or refuse. Skills with no organizational interpretation
declare that this conditional contract does not apply. Read
`references/discovery-metadata.md` for the schema.

## Phase 3: Architecture

Structure the skill using the Agent Skills Open Standard:

- **Simple Skill**: Single SKILL.md + scripts + references + assets
- **Complex Suite**: Multiple component skills with shared resources

**Decision criteria**: Number of workflows, code complexity, maintenance needs.

See `references/architecture-guide.md` for decision logic and directory structures.

## Phase 4: Detection

Generate a description (<=1024 chars) with domain keywords for agent discovery. The description is the primary activation mechanism across all platforms.

See `references/pipeline-phases.md` for detailed Phase 4 instructions.

## Phase 5: Implementation

Create all files in this order:

1. Create directory structure
2. Write **SKILL.md** — starts with `# /skill-name`, includes trigger section with invocation examples, spec-compliant frontmatter
3. Write **AGENTS.md** — companion instruction file for maximum cross-tool reach (~15 tools read AGENTS.md). Contains skill purpose, activation triggers, usage instructions, and a reference to SKILL.md for full details. Follows the AAIF-governed AGENTS.md format
4. Implement Python scripts (functional, no placeholders, no TODOs). **For a multi-script pipeline**, also emit a single `scripts/run_pipeline.py` orchestrator that runs the steps in order and wires output→input **in code** — so the agent runs one command instead of sequencing steps from prose. Skip for genuinely interactive/branching skills. **If any pipeline step invokes an LLM**, follow the LLM-step contract in `references/phase5-orchestration.md`: model id resolved from `--model` argv / `$EVAL_MODEL` env with a pinned default, and runtime-reported usage written to the `{output}.usage.json` sidecar — so `run_evals.py --rollout --model A --model B` can price the task per model. See `references/phase5-orchestration.md`
5. Write references (detailed documentation the skill loads on demand)
6. Write assets (templates, configs)
7. **Emit the eval spec** (skip if `--no-eval`): write `evals/<name>.eval.md` (the binary checks + golden cases derived in Phase 2, one marked `"split": "test"` as the holdout, plus a `judge` block with a pinned model and known-bad canary when any criterion is `llm-judge`) and copy `scripts/run_evals_template.py` → the generated skill's `scripts/run_evals.py`. See `references/phase2-eval-assessment.md`
   Also write `evals/caliper/<name>.eval.yaml` from `references/templates/caliper-eval-template.yaml` (happy path, edge case, silence probe; asserts mirror the criteria above) so the marketplace operator's agent can measure the skill inside a real agent with `team_marketplace.py reliability`. See `docs/CALIPER.md`
7.5. Write **`discovery.json`** with the required decision contract (`question`,
   `trigger`, `decision`, `evidence`, and `success_measure`), plus the real-world
   outcome, intended users, input types, output artifacts, use cases, invocation
   examples, permissions/systems, typical completion time, declared platform
   compatibility, environment discovery/readiness, risk and mutation boundaries,
   the conditional software-mutation representation review, the conditional structured
   data-interface contract, the conditional governed semantic contract,
   and the conditional Semantic Recon dependency block when that path ran,
   positive/negative routing tests, and support tier. Read
   `references/discovery-metadata.md`. Never
   generate a skill without the five decision-contract fields; do not invent
   compatibility certification during creation.
   If the user has named a target governed marketplace and its published governance
   configuration identifies the responsible owners and required intake state, also
   write those exact values as `metadata.owners` and `metadata.approval_status` in
   `SKILL.md`. Do not guess an owner, approver, department, or approval status when
   no target marketplace is known; leave organizational assignment to intake.
7.6. Copy the ready **`interview.json`** into the generated skill root. Run
   `python3 scripts/structured_interview.py gate <skill>/interview.json` immediately
   before copying it. A blocked state stops generation; never downgrade a confirmed
   field to a proposal or remove conflicts to pass the gate.
8. Generate both installers deterministically with **`python3 scripts/render_installers.py <skill-directory>`**. Never copy the factory's root `install.sh` or `install.ps1`; the renderer binds the generated skill name and version into the canonical templates and marks `install.sh` executable.
8.5. Generate `.claude-plugin/plugin.json` + `marketplace.json` from `scripts/claude-plugin-template/` (placeholders from frontmatter — makes the skill installable via `/plugin marketplace add`), and **ship the evolution toolkit and local success ledger**: copy `scripts/evolve_template.py` → `scripts/evolve.py`, `scripts/success_ledger.py`, plus the staleness/drift/dep-health modules. Also copy `scripts/wiki_maintenance_template.py` → `scripts/wiki_maintenance.py`, then run `python3 <skill>/scripts/wiki_maintenance.py init`. This creates an optional, non-runtime `raw/` + `wiki/` learning layer: evidence is captured before a maintainer drafts a pattern; only an atomic candidate that passes existing evaluation, security, and pipeline gates may change an active skill. The runtime agent must receive approved skill files only—never `wiki/`. See `references/pipeline-phases.md` Steps 6.5–6.6
9. Write `README.md` (multi-platform install instructions showing the `/plugin marketplace add` path for Claude Code and `git clone` to each tool's **native** path)
9.5. Build the normalized IR with **`python3 scripts/skill_graph.py build <skill> --output <skill>/skill.graph.json`**. This typed artifact/dependency graph is the validation source of truth; the five phases remain its user-facing projection. Read `references/skill-graph.md` for its schema and invariants.
10. Run **`python3 scripts/skill_graph.py run <skill> --jobs 4`**. It blocks unreachable expected outputs and missing deterministic orchestrators, then runs spec, security, pipeline, and eval-schema gates concurrently with content-addressed caching. All constraints and gates must pass. Record `gates_passed` with the creation run ID.
11. **Auto-install on the current platform** (see below)
12. **Run one safe representative use case** using a supplied artifact when possible,
    otherwise a local fixture. Never send messages, write production data, purchase,
    publish, or trigger another consequential action merely to verify a skill; use a
    dry run or sandbox. If safe execution needs missing credentials, data, or authority,
    stop with `verification-blocked` and one exact setup action. Set
    `ASC_RUN_EVENT=representative_run_passed` and `ASC_RUN_ID=<creation-run-id>` so
    the instrumented pipeline records the first result without double-counting it as
    an ordinary run.
12.5. **Generate `VERIFICATION.md`** from the completed quality evidence. Run
    `python3 scripts/generate_verification.py <skill> --run-kind representative --environment <current-platform>`;
    use `--run-kind live` only after a real external workflow succeeds. The report
    is an evidence artifact, not marketing prose: it records gate states, eval counts,
    installed environments, the 17-environment compatibility declaration, and a bound
    skill version, Git commit, and content fingerprint. Publication must reject a
    missing, failed, or stale report.
13. Report the result using the handoff contract below, including one invocation and
    one correction command. Put eval/optimization details behind an advanced label.

## Auto-Install After Creation

After the skill passes validation and security scan, install it immediately on the user's current platform. Do not ask the user to run `install.sh` manually — you are already running inside their environment and can detect their platform.

**This path is for skills the factory just built.** A skill that came from anywhere else — a download, a colleague, a registry, a repo — must clear `--audit` first (see above). Auto-install never runs on an unscanned imported skill: the scan is what makes the install safe, and a skill this factory did not produce has not been scanned yet.

Detect the platform by which config directory exists (`~/.claude/`, `~/.copilot/`, `.cursor/`, `~/.gemini/`, and ten more), install to that tool's **native** path, then symlink into `~/.agents/skills/` so tools reading the universal path find it too. Some platforms need the SKILL.md adapted to their own format.

Read `references/distribution-guide.md` for the full detection table, the per-platform paths, the confirmation message to show the user, and the `install.sh` fallback when detection fails.

## Share With Your Team (Post-Creation)

After the representative run succeeds and the user can see the result, ask whether
they want to share the skill with their team. Sharing is a separate next step, not
part of first-skill completion.

Corporate users don't know what a registry is, how to `git push`, or what `skill_registry.py` does. They just want their colleague to have the same skill. If they say yes, you do all of it: `git init`, create the remote with whichever CLI is authenticated (`gh` or `glab`), tag it `agent-skill` for org-wide discoverability, and hand back a one-line `git clone` command they can paste into Slack.

If they say no, that is fine — the skill is installed and working, and they can share later.

After a successful share, record `skill_shared`; do not record an offer, declined
share, failed publication, recipient identity, repository name, or organization.

Read `references/distribution-guide.md` for the git/`gh`/`glab` procedure, the platform-detection fallback, the shareable one-liner template, team-registry setup, and the update-check flow.

For governed GitHub or GitLab organizations whose primary client is VS Code Copilot Agent
Mode, run `python3 scripts/team_marketplace.py` instead of using the legacy flat registry. It
creates department namespaces, bundle manifests, CODEOWNERS, provider-native review/release workflows,
schema-v2 quality evidence, and exact version-pinned installs. Runtime
shell access must never be pre-approved in a marketplace skill. Read the governed
marketplace section of `references/distribution-guide.md` before initializing or
migrating a team repository.

For an organizational readiness decision, run the blind four-role protocol in
`docs/ORGANIZATIONAL_ACCEPTANCE.md`. Keep administrator, creator, operator, and
consumer contexts and workspaces isolated. Give each role only public documentation
and artifacts legitimately published by the prior role. Any implementation hint or
direct assistance makes that run a failure rather than a successful demonstration.

## Completion Handoff Contract

Use exactly one of these states:

- **verified** — gates passed, installation succeeded, and a representative safe run
  produced an inspectable result.
- **verification-blocked** — build and gates passed, but a representative run needs
  missing credentials, data, or user authority. State the blocker and one exact action.
- **installed** — installation succeeded but the user explicitly declined the run.
- **failed** — a build, gate, installation, or representative run failed. State the
  failing check and the next repair action; never use success wording.

For `verified`, lead with what now works. Then show the result location or short
preview, the exact `/skill-name` invocation, a compact list of gates passed, and:

```bash
python3 <skill>/scripts/evolve.py --correct "what the result got wrong"
```

Do not lead with file counts, architecture, or internal phase names. Put those under
`Advanced details` only when useful. After the handoff, ask the user to judge the
result before offering team sharing.

## Generated SKILL.md Format

Generated names must end with `-skill`, match the directory, and use lowercase
kebab-case. Frontmatter carries `name`, an activation-focused `description`, license,
author, version, creation/review dates, and any external dependency or schema
expectations. The body starts with `# /skill-name`, includes trigger examples and a
`## Gotchas` section, and stays under 500 lines. Read `references/pipeline-phases.md`
Phase 5 for the maintained template.

**Every generated skill carries a `## Gotchas` section.** It holds the environment-specific facts that defy reasonable assumptions: the field that is a string with commas, the endpoint that returns 200 on failure, the step that must run twice. Sources are the Phase 1 quirks list and every correction made while verifying the skill in Phase 5. `None known` is a valid value; inventing gotchas to fill the section is not — a fabricated gotcha teaches the agent a false constraint it will then work around. `validate.py` warns when the section is missing. Full guidance in `references/pipeline-phases.md` (Phase 5, Step 2).

**Critical**: Every skill the factory produces must be invocable with `/skill-name` on any platform. The generated skill is software that gets installed and used — not a document to read.
