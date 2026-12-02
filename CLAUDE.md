# CLAUDE.md

Instructions for coding agents working in this repository. Read this first, then the documents it links to.

## State of the repository

Scaffold only. `package.json` (no dependencies), the module folders under `src/`, the smoke tests and the CI test step exist, and `npm test` runs. No product behaviour exists: every module is an empty header and the entry points print their usage or exit with "not implemented yet: see #N". Commands marked **planned** below are what the plan and the technical specification call for and become real only when the named ticket merges. Do not report a planned command as working, and do not claim a check passed unless you ran it.

## Product

An offline, original teaching simulator in Node.js. A learner follows a program from NAND gates through a 16-bit ripple adder, a 16-bit instructional CPU and an assembler to a 16x16 monochrome browser display. A gate-derived CPU is compared with an independently written reference interpreter, and the first divergent instruction boundary is reported.

## Source of truth

| Document | What it settles |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product requirements, first working slice, epic success, scope, epic E28 and its tickets. |
| [docs/TECHNICAL_SPEC.md](docs/TECHNICAL_SPEC.md) | Runtime and ownership, NAND-derived components and clock, ISA and state contract, assembler, record format, bounds, fixtures and the first-walkthrough ROM. |
| [docs/architecture.md](docs/architecture.md) | Planned implementer map: modules, dependency direction, what is shared and what must stay independent. |
| GitHub epic #1 and its tickets | The current backlog: scope, dependencies, acceptance criteria and estimates. A ticket refines the documents above. Epic #1 supersedes the PRD's ticket table, estimates and sequencing (see "Backlog drift" in [docs/architecture.md](docs/architecture.md)); a ticket that contradicts the *behaviour* in the technical specification is different: stop and flag it in the issue. |

Numbers in the fixtures (words, boundaries, pixel (11,0), limits) are acceptance targets taken from the technical specification. They are not evidence that anything works.

## Stack and constraints (from the technical specification)

- Node.js, plain ECMAScript modules (`.js` with `"type": "module"`), standard library only. No npm package, no bundler, no build step, no TypeScript, no CDN reference. The default lab has no package-download step.
- The browser files are served by a loopback-only process written with the Node standard library (bind `127.0.0.1`). The default browser experience makes no external request.
- Tests use the standard library (`node:test`, `node:assert`). Verified browser behaviour follows documented keyboard steps; a local browser harness is allowed only after its availability is checked and it adds no package dependency.
- The gate-derived CPU and the reference interpreter are independent modules. They share only the input and state schemas, the instruction definitions and the bit-width rules. They must not share decode, arithmetic, branch or state-transition helpers.
- The browser shows authored lab data and sends user actions to a small controller. The browser does not own CPU state.
- Authored content only: examples, circuits, ROMs and fixtures are written for this project. Record provenance before adopting anything from outside. No existing game assets, no matching proprietary interface.
- Determinism: fixed field order, unsigned normalized values, canonical output hashes equal across two fresh resets.
- Limits to enforce, detected before oversized records are stored: 256 words per program, 16 KiB source, 10,000 committed boundaries per run, 4 MiB exported trace, 32 waveform rows. Continuous execution runs in chunks so the UI stays responsive; rendering cadence is independent of simulated time.
- Node and browser versions are not pinned. The walking-skeleton ticket records the versions actually used; do not claim portability beyond them.

## Commands

Rows marked real run today (scaffold). Rows marked planned do not. Names are proposed by the plan; the ticket that introduces a command may adjust the name and must then update this table in the same pull request.

| Purpose | Command | Status |
|---|---|---|
| Setup | none: no install step. Check `node --version` (22 or newer). | real; #13 records the version used |
| Test | `npm test` (runs `node --test`: one smoke test per module and entry point) | real (scaffold); every later ticket extends it |
| Entry point help | `node src/server/main.js --help`, `node src/asm/cli.js --help`, `node scripts/walkthrough.js --help`, `node scripts/bench.js --help` (also `--version`) | real (scaffold) |
| Run the lab | `npm start` (runs `node src/server/main.js`, binds `127.0.0.1`) | planned: today exits 2 with "not implemented yet: see #11" |
| Circuit suite | `node --test "test/circuit/**/*.test.js"` | planned: E28-1 (#2) |
| ISA and reference checks | `node --test "test/isa/**/*.test.js" "test/reference/**/*.test.js"` | planned: E28-2 (#3) |
| Gate CPU and comparator checks | `node --test "test/gate/**/*.test.js" "test/compare/**/*.test.js"` | planned: E28-3 (#4) |
| Assemble a file | `node src/asm/cli.js <file.asm>` | planned: E28-4 (#5) |
| Trace, replay and limits checks | `node --test "test/trace/**/*.test.js"` | planned: E28-7 (new ticket) |
| Offline walkthrough | `node scripts/walkthrough.js` | planned: E28-6 (#7) |
| Benchmark | `node scripts/bench.js` | planned: E28-6 (#7) |

## Layout

Created by the scaffold: `src/isa/`, `src/reference/`, `src/circuit/`, `src/gate/`, `src/trace/`, `src/compare/`, `src/asm/`, `src/server/main.js`, `scripts/`, `test/<module>/`. Not created yet: `web/` (placeholder by #11, page by #13), `fixtures/` and `src/stub/` (#12). Short version; the detail and the dependency rules are in [docs/architecture.md](docs/architecture.md).

- `src/isa/`: instruction definitions, bit-width rules, state and record schemas (the only code both CPU models may import).
- `src/reference/`: instruction-level reference interpreter.
- `src/circuit/`, `src/gate/`: NAND network, derived blocks, clock and register boundary; the gate-derived datapath and CPU.
- `src/asm/`: two-pass assembler, diagnostics, source mapping, command line.
- `src/trace/`: committed records, export, canonical hash, checkpoints, seek, limits.
- `src/compare/`: boundary-by-boundary comparator and divergence report.
- `src/server/`: loopback static server. `web/`: browser files and the controller. `fixtures/`: circuit schema, assembly and trace fixtures. `test/`: tests. `scripts/`: walkthrough and benchmark.

## Git workflow

- Never work on `main`. One branch per ticket, named `ticket/<issue-number>-<short-slug>`, from the current `origin/main`.
- Small commits with an imperative subject. Open a pull request to `main` that names the issue (`Closes #N`). Only the owner merges and releases. Do not push to `main`, force-push, merge, tag or publish.
- Stay inside the ticket's stated scope. Note anything else you find as a follow-up in the pull request instead of widening the change.
- Documentation-only and planning changes follow the same branch and pull-request rule.

## Evidence before a ticket is called done

Capture, in the pull request description, each command you ran and its observed result:

1. The test command, plus every check the ticket's verification section lists, run locally and passing. For a planned command that does not exist yet, the ticket that introduces it must make it real in the same pull request.
2. Each acceptance criterion mapped to the test, fixture or manual step that proves it. A criterion that needs a person (a keyboard walkthrough in a normal browser) is done as far as an agent can and the rest is listed under "Owner checks"; say which.
3. Determinism and offline checks the ticket touches: canonical hash equal across two fresh resets, no external request.
4. A statement of what was not run or not verified.
5. Review gates, in this order: local checks pass; Code Reviewer reviews the full diff and the recorded output; Reality Checker compares each criterion with the evidence (the reviewers have no shell, so write the ticket text (output of `gh issue view <n>`, including the acceptance criteria), the diff stat, the diff and the check outputs to `.claude/state/review/` and name them in the request); only then open the draft pull request. CI runs on the draft; fix and re-run both gates on a red result. Do not poll CI: bind the pull request to the session when the app offers it and end the turn with "Draft pull request #N is waiting for CI"; read `gh pr checks <n>` once when woken. Mark it ready only when CI is green (the driver checks this; Reality Checker does not need a CI result). CI is installed outside the tickets and now runs `npm test` unconditionally (the scaffold removed the old `hashFiles('package.json')` guard); no ticket edits CI.
6. For a ticket that changes UI: the changed screens were checked against `docs/ui-quality.md`. User-facing copy and docs went through the `unslop` skill.

Never write "done", "passing" or "verified" without the command and its output.

## Delivery workflow

- **Start:** only the owner starts ticket work, with `/next-ticket [issue]`, which picks leaf tickets only (a `tracking` parent or a ticket with open sub-issues is never picked; the pull request of a parent's last open sub-issue also says `Closes #<parent>`) ([`.claude/skills/next-ticket/SKILL.md`](.claude/skills/next-ticket/SKILL.md)). There is no scheduler. Playbook: [`.claude/skills/implement-ticket/SKILL.md`](.claude/skills/implement-ticket/SKILL.md).
- **Review gate hook:** [`.claude/hooks/role-gate.mjs`](.claude/hooks/role-gate.mjs) blocks `gh pr create` and `gh pr ready` until Code Reviewer and Reality Checker ran after the last code edit. `ROLE_GATE=off` in the environment Claude Code is started from switches it off for that session; only the owner does that.
- **Permissions:** [`.claude/settings.json`](.claude/settings.json). Documented commands are allowed; force pushes, pushes to `main`, merges, releases and reads of secrets are denied; edits to CI, agent configuration and Loop files ask first.
- **CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on Linux and Windows and must be green before a pull request is marked ready. It runs `npm test` on both systems (the scaffold removed the guard). No ticket changes `.github/`.
- **Pull requests and tickets:** [pull request template](.github/pull_request_template.md), [ticket template](.github/ISSUE_TEMPLATE/implementation-ticket.md). Labels: `status:ready`, `status:blocked`, `status:in-progress`, `needs-decision`, `tracking`. Add a line to [CHANGELOG.md](CHANGELOG.md) in every ticket pull request.
- **Only the owner merges and releases** ([docs/RELEASING.md](docs/RELEASING.md)). Security reports: [SECURITY.md](SECURITY.md).
- **UI and writing quality:** [docs/ui-quality.md](docs/ui-quality.md) is binding for every screen; skills `ui-ux-pro-max` (UI work) and `unslop` (copy, docs, pull request text) are installed in `.claude/skills/`. Colours and spacing come from `web/tokens.css`; see [docs/design-tokens.md](docs/design-tokens.md) (no new colour literals).
- **Owner decisions** are recorded in [docs/owner-decisions.md](docs/owner-decisions.md). An agent that finds one blocking a ticket stops and says so.

## Loop

Loop Engineering is installed at L1, report-only, unscheduled. See [LOOP.md](LOOP.md). Ticket work is not a loop run.

## Ticket implementation: agent roles run automatically

The project subagents live in `.claude/agents/`: Agency Agents roles at a pinned revision, with provenance and local changes in [.claude/agency-agents/README.md](.claude/agency-agents/README.md). Each role file starts with an "In this repository" section written for this project (planned stack, modules and commands, marked as planned until the code exists). Reviewer roles are read-only (`tools: Read, Grep, Glob`): the driver (`/next-ticket` step 4.2 or the playbook) writes the diff stat, the diff against `origin/main`, the acceptance criteria and the check outputs to `.claude/state/review/` and names those files in the request; the reviewers read the diff and evidence from there.

When asked to implement, continue or finish a GitHub issue, follow the playbook in [`.claude/skills/implement-ticket/SKILL.md`](.claude/skills/implement-ticket/SKILL.md). Claude Code loads it on its own for ticket work; `/implement-ticket <issue number>` starts it by hand.

Delegate to the project subagents in `.claude/agents/` without waiting to be asked:

- **Before coding:** Software Architect, as their descriptions say.
- **While coding:** the implementing role that matches the files being changed.
- **After coding:** each specialist reviewer whose trigger matches the change.
- **On every ticket, before it is called done:** Code Reviewer, then Reality Checker.
- The session that wrote a change does not count as its reviewer.
- List the roles that ran and their verdicts in the pull request description under "Agent roles run".

Each role's `description` ends with a "Use proactively ..." sentence, which is what makes Claude Code delegate to it without being told.

<!-- sdlc-kit:tools start -->
## Tools: one per job

Each job has one tool. Do not run a second tool for the same job, and do not install other skills or plugins in a ticket. Where a user-level skill and a repository skill do the same job, use the repository one.

| Job | Tool | Rule |
|---|---|---|
| Ticket flow | `/next-ticket`, `/implement-ticket`, Loop triage | Leads. Other skills help inside a ticket; none of them picks, splits or merges tickets. |
| End-to-end technical spec | `/tech-spec` (owner-started): architecture, infra, backend, data, DevOps, frontend, security, privacy, observability, cost, one specialist per section | Before the first ticket and before a change to a boundary, data model, deployment or cost. |
| Specs and design documents | Elephant-Goldfish: Spec drafts with fresh-eyes reviewers (`/egm:egm-draft`, `/egm:egm-review`), and the drift report that compares documents with the code (`/egm:egm-drift-report`) | Its reviewers are extra readers, not a gate. |
| Test-first work | `tdd` | Use for any ticket that changes behaviour. |
| Hard bugs and slow paths | `diagnosing-bugs` | Before guessing at a fix. |
| Module boundaries | `codebase-design` | When a ticket adds or changes an interface or a seam. |
| Open logic or UI question | `prototype` | Throwaway code on its own branch, never merged. |
| Milestone retrospective | `/retro` (owner-started; reads `writing-for-agents`) | After each milestone: propose changes to checks, standards and `CLAUDE.md`; the owner decides. |
| Code security review | `/security-audit` (owner-started, Cloudflare): reads the code for exploitable bugs and proposes the smallest fix | Before a release and on changes to auth, permissions, data access or parsing, only on this repository's own code. Without an OS sandbox (no network, empty environment) it only reads source; never give it real secrets. Start with the `quick` profile or a budget: one run finds about half of what several find. Its validators need WSL, Linux or macOS. |
| Code quality | Code Reviewer and Reality Checker | The gates decide; nothing replaces them. |
| UI | `ui-ux-pro-max` to start a screen, `docs/ui-quality.md` to check it | Binding for every changed screen. |
| Copy | `unslop` | User-facing text, documentation and pull request text. |

Third-party tools and their licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Stop rules

These limits override any "repeat until", "look again", "NEEDS WORK by default" or "only after both gates passed" wording in skills, playbooks and role files.

- One prompt, one ticket. When the ticket is handed off, end the turn. Never start another ticket on your own.
- A finding is material only if it is a bug, a security problem, a failed acceptance criterion or a failing check. Everything else goes into the pull request as a follow-up and does not reopen the work.
- Specialist reviewers (the roles run after coding, before the gates) run once.
- Code Reviewer and Reality Checker run at most two rounds each; round two is the review after the last fix. After round two make no further code edits. If a material finding is still open, hand off anyway as the playbook says (a draft pull request, or a report when no pull request was asked for or GitHub cannot be reached): both gates having run on the current diff is enough. List the finding under "Open findings" and end the turn.
- Reality Checker checks only the ticket's acceptance criteria against the evidence and passes when every criterion has evidence. "NEEDS WORK by default" and "2-3 revision cycles" in its role file do not apply.
- CI: at most one fix push per ticket. It gets one review round of each gate on the new diff; if CI is still red after that, stop and report.
- Stuck: when the same check fails three times in a row, or a fix undoes an earlier fix, stop and report what blocks you.
- Never poll, sleep or watch. To wait for something outside the session, end the turn.
<!-- sdlc-kit:tools end -->
