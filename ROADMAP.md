# Archaedas — Roadmap

The planned scope of the coming releases. `RELEASE_NOTES.md` (from Phase 0 on) records what shipped; this file
records what is planned. A release's section leaves this file when the release is tagged. Owner decisions are
dated.

The owner approved the concept and the decisions D1–D5 on 2026-12-24. Everything else in this file is a proposal,
confirmed or changed at the sign-off of the phase that needs it.

## Why

AI agents now act on real systems, and the worst failures are silent. Surveyed on 2026-12-24:

| Gap | Today | Addressed in |
|---|---|---|
| Unclear outcomes | When a call succeeds but the reply is lost, the well-known durable engines by default run the step again and leave safety to the developer. Two young projects look the action up instead (see Prior art). | Phases 2a, 2b |
| Runs that never start | A schedule can stop firing with no error anywhere; tools record what ran, rarely what did not. | Phase 4 |
| Untested recovery | Engines test their own recovery. One small tool, crashresume, crashes the user's own agent at every effect, but only by raising an exception inside one process. None was found that also kills the real process, loses replies and repeats events. | Phase 6 |
| Changing a model or prompt | Several test tools replay a recorded agent run against another model and compare its tool calls. None was found inside a job engine, working from the runs it already records. | v0.2 |

"None was found" means a search on 2026-12-24, not proof that none exists; small new projects are the likeliest to
be missed. Search again at each phase's sign-off.

### Prior art

Each part has relatives; the search found no tool that combines them.

| Project | What it already does | What is left |
|---|---|---|
| [Algen Agent Runtime](https://github.com/AlgenAI/algen-agent-runtime) (Apache-2.0, beta) | **The closest neighbour.** Python, PostgreSQL, agents. Records an unclear call, never repeats it by itself, and settles it through a lookup the tool declares or through a person. Approvals, budgets and crash recovery. | Source read 2026-12-24: the lookup's author must decide when "not found" is final; one process per database is supported, more is experimental; no recurring schedules, no trial of the user's own job and no record of missed runs were found. A broad framework, about 70,000 lines of Python. |
| [LEDGER](https://github.com/aabhimittal/ledger) (MIT) | A tool can declare a lookup that settles an unclear call after a crash. | A small library, not a job engine. |
| [crashresume](https://pypi.org/project/crashresume/) (MIT) | Crashes the user's own agent before and after every declared effect; reports lost and repeated ones. | Kills no real process and loses no replies. |
| [ReplayGate](https://github.com/bessavagner/replaygate) (MIT), [EvalShift](https://github.com/evalshift/evalshift-cli) (Apache-2.0) | Replay a recorded agent run against another model and compare. | Test tools beside an engine, not part of one. |
| [Kezar](https://github.com/Kezar-dev/Kezar) (Apache-2.0) | Agents stage writes, a person approves them as one "Action PR", placeholders resolve on commit. | Source read 2026-12-24: a call that errors is marked failed even if it may have happened; after a crash the operator is told to check by hand. |
| [GitHub Agentic Workflows](https://github.github.com/gh-aw/) (MIT) | The agent cannot write; a separate job applies its requested writes. | Mostly GitHub-shaped; runs on Actions. |
| [Temporal](https://docs.temporal.io/), [DBOS](https://docs.dbos.dev/), [Restate](https://docs.restate.dev/) | Resume after a crash. | An unrecorded step runs again; preventing the duplicate is the developer's job. |
| [AWS Lambda durable functions](https://docs.aws.amazon.com/durable-execution/) | A step can be marked at-most-once; an interrupted one raises an error. | Finding out what happened is left to the developer. |
| [ActiveGraph](https://docs.activegraph.ai/) (Apache-2.0) | Rebuilds, forks and compares agent runs from a log. | Works on its own graph, not on outside actions. |
| [Cordon](https://arxiv.org/abs/2606.17573), [Resume Means Resume](https://arxiv.org/abs/2608.03836) (papers) | Do not resend without evidence; test frameworks by killing processes. | Research, not a tool for one's own jobs. |

What Archaedas will add, and must keep adding to be worth building: settlement rules the engine enforces instead of
each tool's author, trials with real kills and lost replies as the condition for going live, a reason for every run
that did not happen, several workers on one database, and a core small enough to check exhaustively.

Rehearsing a whole job and approving it as one list was considered as the leading idea and dropped, because Kezar
already offers it. It returns in v0.2 as a feature.

## Components

Named after the Titan vault of Uldaman and the two forges its keeper helped build. The codenames are *proposed*.

| Name | Lore | Role |
|---|---|---|
| **Tablets** | The Discs of Norgannon, the record of the world kept in the vault | The append-only record in PostgreSQL: runs, steps, actions, outcomes, decisions; and rebuilding the current state from it. |
| **Ironaya** | The guardian behind the sealed door | The gate: the only way a job acts on the outside world. Records, performs and settles actions. |
| **Wills** | The Forge of Wills, which gives constructs a will | Jobs: definitions, queue, workers, schedules, limits and the agent loop. |
| **Origination** | The Forge of Origination, which rebuilds a world from its blueprint | Trials and, in v0.2, reruns. |

`archaedas` is the CLI.

## How an action is settled

The core of the project. Once confirmed at the Phase 2a sign-off, this section binds Phases 2a, 2b, 3 and 6; the
table layout is not decided here.

A process works on an action under a **claim**, which expires if it is not renewed. An action has one or more
**attempts**; all carry the same key and reference, and their number has a declared limit.

| State | Meaning |
|---|---|
| `intended` | Recorded, no attempt open. |
| `started` | An attempt is recorded as about to happen. Committed before the call leaves. |
| `unclear` | An attempt started and no trustworthy answer was recorded: timeout, dropped connection, ambiguous error, crash. |
| `done` | The service confirmed it, a lookup found it, or a person said so. Final. |
| `not_done` | The service refused it, it was found absent or not sent with no attempts left, or it will no longer be attempted (run cancelled, approval refused). Final. |

An action found absent or not sent, with attempts left, goes back to `intended`. Trying again after `not_done` is a new action.

Every action declares how an unclear attempt is settled:

| Kind | Settled by |
|---|---|
| `transactional` | It writes to the same PostgreSQL database, in the same transaction as its outcome, and cannot become unclear. |
| `repeatable` | Sent again with the same key, only while attempts are left and more than one quiet period is left of the time the service promises to remember the key. That time counts from the first `started` and is checked in the transaction that records the new one. After that: `lookup` if one is declared, otherwise `ask`. |
| `lookup` | A function asks the service whether the action happened, using the reference sent with it. With no clear answer within a declared time: `ask`. |
| `ask` | A person answers. |

Rules:

1. **Never guess.** An error is a refusal only if the action's definition names it. A refusal settles only the
   attempt it answers. The action becomes `not_done`, also by cancelling, only when no attempt is still open: every
   one was refused, found absent or not sent.
2. **Never repeat blindly.** An unclear action is not sent again until it is settled, except a `repeatable` one
   with its original key.
3. **Absence needs time.** "Not found", or a person's "it did not happen", counts only if checked after the
   declared quiet period, counted from the latest `started`. So a question is opened only after the quiet period,
   and while it is open no attempt is started and no lookup records "not found". The quiet period is longer than
   the call's time limit, the service's longest delay and its lookup's lag added together. The time limit also runs
   from `started`: it is checked right before sending, and once it has passed the attempt is recorded as not sent.
4. **Only the holder of the claim moves an action forward.** Starting an attempt, recording "not found", opening a
   question and committing a `transactional` action each check, in the same transaction and with the action's row
   locked, that the claim still holds and the action is not settled. Without the claim, only these may be recorded:
   the reply to a process's own attempt, or that it was not sent; that a lookup found the action; a person's answer
   to an open question; and a cancellation. None of them replaces `done`. A late answer that contradicts a settled
   outcome is recorded beside it and brought to a person.
5. **Three limits remain** for every kind except `transactional`: a request the service performs after the quiet
   period, a process frozen between its last check and the send, and a person who answers wrongly. Each can cause a
   duplicate or a wrong record. They are documented for every action, not hidden.

The rules assume that the action is declared correctly (a lookup that misses or a key forgotten early breaks them)
and that the database keeps what it committed (restoring an older backup does not).

Checked on 2026-12-24 with a throwaway model that tries every order of events for two workers, with crashes,
pauses, lost replies, cancelling and a person who answers late. Two earlier wordings failed. This one had no failure
in two runs of about 700,000 states: two crashes or pauses with three attempts, and three with two. The limits of
rule 5 were left out, and with them it fails, as the rule says. Removing any one of rules 1–4 brought failures back.
The model covers one action at a time with small time values; Phase 2a builds the lasting version.

## Decisions and scope rules

The permanent section: decisions stay here, in number order, when a release's section leaves this file. Before that,
every sign-off decision recorded under a phase that still applies is moved here with its date. A dated note amends a
decision; its original text is kept.

### Owner decisions (2026-12-24)

- **An automation backend for AI agents (D1).** Long-running agent jobs come first; ordinary jobs use the same
  engine.
- **It always knows what happened (D2).** Every outside action ends as done or not done; an unclear one is looked
  up or brought to a person; no job goes live until it survives being killed at every step.
- **Python and PostgreSQL (D3).** A library and a CLI, not a hosted service.
- **Its own small engine (D4).** Queue, schedules and recovery are built on PostgreSQL directly, on no other
  workflow engine. Dependencies are kept low.
- **The owner's own projects first (D5).** The first adoption is one of the owner's projects. Public polish comes
  after it.

### Scope rules (*proposed*, confirmed in Phase 0)

- **Generic and standalone (D6).** No name, table or convention of a project that uses Archaedas (a *consumer*)
  enters the package, and no other project of the owner is named in the repository or depended on.
- **The record is append-only, enforced by the database (D7).** History is corrected by a new record, never by an
  edit. The roles jobs run with cannot update or delete it. In v0.1 nothing leaves it; private content is erased
  from the content store instead (D11).
- **State is derived (D8).** The state of runs and actions is written in the same transaction as its entry and can be
  rebuilt from the record alone, never from erasable content. A rebuild touches neither content nor claims.
- **Ironaya is the only door (D9).** A job acts on the outside world only through a declared action. Reads and model
  calls change nothing outside, so they are recorded steps that may be repeated. In v0.1 this is a rule for the job's author, checked by the trial where it can be, not a security boundary: Python code can
  still open its own connection. Containing untrusted agents needs an isolated machine and is not promised.
- **No secrets in the record (D10).** Credentials are read from the environment inside an action's function and are
  never arguments. A declared redaction is applied when a value enters, and the running job uses the redacted form
  too, so what is sent again equals what was sent first. A private value the action needs is stored as erasable
  content instead.
- **Private content can be forgotten (D11).** Prompts, answers and arguments are stored apart from the facts about
  them, so content can be erased and the record still adds up. Content is erased only once its run has ended and its actions
  are settled.
- **Real services in tests (D12).** Database behaviour is tested on a real PostgreSQL 18, never a mock. Outside
  services are tested against local stand-ins. No test calls a paid model or a live service.
- **Never a live system (D13).** No test, workflow or development session connects to a consumer's systems.
- **Own schema through its own ledger (D14).** Tables change only through versioned SQL steps the library applies
  and records.
- **Neutral towards models (D15).** The core depends on no model vendor; a vendor's client is an optional extra.
- **Honest words (D16).** Documentation never says "exactly once", "proves" or "first" without the limits beside it.

## Status

| Phase | Release | Status | Pull request |
|---|---|---|---|
| 0 — Development process | v0.1 | Not started | |
| 1 — Tablets | v0.1 | Not started | |
| 2a — Ironaya: the settlement core | v0.1 | Not started | |
| 2b — Ironaya: ready to use | v0.1 | Not started | |
| 3 — Wills: runs and recovery | v0.1 | Not started | |
| 4 — Wills: schedules, events and missed runs | v0.1 | Not started | |
| 5 — Wills: the agent loop | v0.1 | Not started | |
| 6 — Origination: trials | v0.1 | Not started | |
| 7 — First adoption and release | v0.1 | Not started | |
| 8 — Reruns | v0.2 | Not started | |
| 9 — Rehearsal and approval | v0.2 | Not started | |
| 10 — A gate for outside agents | v0.2 | Not started | |

## Running a phase

One development session per phase, in order; 2a and 2b count as two. A phase starts only when
the previous phase's pull request is merged; Phase 3 also needs the owner's dated "go" after Phase 2b.
Kick-off prompt: "Implement Phase N of `ROADMAP.md` following its Running a phase section."

1. **Read.** This file, then `CLAUDE.md` and the development skill (both exist from Phase 0 on).
2. **Sign-off first.** Present the phase's sign-off items to the owner as concrete proposals (table layouts,
   signatures, CLI output samples) and wait for confirmation before writing code. Record each confirmed decision
   under the phase, dated, in the phase's first commit. Name every runtime dependency the phase adds.
3. **Implement.** One commit per table row, in order, each passing the verify command (in Phase 0,
   from commit 3 on).
4. **Review.** A reviewer reads the whole phase diff before the pull request opens; its findings are fixed and
   reviewed again.
5. **Deliver.** One pull request per phase; the Status row names it ("In review"). The next phase's first commit
   sets the previous row to "Merged". Each phase adds its entry to `RELEASE_NOTES.md`.
6. **Stay in scope.** A phase that finds an agreed item infeasible, or needs something not listed, stops and asks
   the owner.
7. **Done.** Every row is committed, the phase's *Done when* holds, the verify command passes with PostgreSQL up,
   the review findings are closed and the docs are in.

## v0.1 — It always knows what happened

Goal: run a real agent job from one of the owner's projects, kill it at any moment, and have it finish with every
outside action accounted for.

### Phase 0 — Development process

Guidance, checks and CI. No product code.

| Commit | Content |
|---|---|
| 1 | `CLAUDE.md`: operating principles, hard rules, ask-first list. |
| 2 | Agents, hooks, settings and the development skill. |
| 3 | Package skeleton, the verify command and the repository's checkers with their tests. |
| 4 | Pre-commit, secret scanning and CI with a PostgreSQL 18 service. |
| 5 | Local test service: starts PostgreSQL 18 from the session-start hook and the dev container. |
| 6 | `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `RELEASE_NOTES.md`, pull request template. |

Done when: in a fresh clone, the session-start hook and then the verify command pass with no other step, and CI
passes.

Sign-off: scope rules D6–D16 and the codenames; whether the process is ported from an existing repository of the
owner; hard rules and ask-first list; distribution and import name (*proposed*: `archaedas`, free on PyPI on
2026-12-24); Python versions (*proposed*: 3.11 or newer).

### Phase 1 — Tablets

| Commit | Content |
|---|---|
| 1 | Schema ledger: versioned SQL steps, applied under a lock by one install and upgrade command; an unsupported schema version is refused. |
| 2 | The record: append-only entries with order, time, run and type; roles that cannot update or delete it. |
| 3 | Content store: large or private content kept apart from entries, one row per use with a salted fingerprint, erasable. |
| 4 | Redaction when a value enters. |
| 5 | Derived state; `rebuild()` rebuilds it beside the current state, reports the first difference, then replaces it. |
| 6 | Docs and release-notes entry. |

Done when: two processes appending at once never lose or reorder an entry within a run, an `UPDATE` or `DELETE` by
the job role is refused by the database, a deliberately damaged state table is reported and repaired, and a rebuild
after an erasure reports no difference.

Sign-off: table layouts and entry types; how entries are ordered between concurrent writers; the roles; what a
fingerprint covers after content is erased; connection settings and the install and upgrade command; that Archaedas
is a schema inside the consumer's own database, which `transactional` needs; that it turns `synchronous_commit` on
for its own writes, because without it a database crash can lose a `started` entry.

### Phase 2a — Ironaya: the settlement core

The heart of the project, usable alone from any Python program.

| Commit | Content |
|---|---|
| 1 | A small program that tries every order of events the settlement rules allow and checks that none breaks a rule; it runs in CI. |
| 2 | Declaring an action: name, function, kind, refusals, time limit, quiet period, key lifetime, attempts. Every time rule reads one clock, which tests can move. |
| 3 | A stand-in service that can lose replies, delay requests, remember keys and be asked what it received. Shipped in the package: trials use it too. |
| 4 | Performing an action: a stable key, attempts, and a claim checked in the same transaction that records `started`. |
| 5 | Settling: repeat, look up or ask; `settle()`, which any later process calls to pick up actions whose process died; questions answered from Python, each answer recorded. |
| 6 | Kill test: for every kind, a real process is killed before and after every database write, before sending, after the service acted but before the reply is read, and after it is read. A second pass pauses the process until its claim has expired and wakes it. Docs and release-notes entry. |

Done when: across every kill and pause point and kind, the stand-in shows no lost and no doubled action, except the
limits named in rule 5.

Sign-off: the states, kinds and rules in How an action is settled; the declaration's Python shape; default time
limits, quiet periods and attempts. Read Algen's source again first.

### Phase 2b — Ironaya: ready to use

| Commit | Content |
|---|---|
| 1 | The CLI: `archaedas settle` and the inbox of open questions. |
| 2 | Two real actions, tested on local stand-ins. |
| 3 | A one-command demo that kills a refund mid-call and settles it. Docs and release-notes entry. |

Done when: the demo runs from a fresh checkout and ends with one refund.

**Go or no-go.** The owner tries Ironaya on one real action in one of their own projects, compares it with doing the
same in Algen, and decides whether to continue.

Sign-off: which project and action the go or no-go is judged on (recorded here by role only, D6), and so which two
real actions are built (*proposed*: a generic HTTP call and an email over SMTP); the inbox commands.

### Phase 3 — Wills: runs and recovery

| Commit | Content |
|---|---|
| 1 | Job definitions and versions; a run is pinned to the version that started it. |
| 2 | The queue: claim, renew and expire runs, reusing Phase 2a's claim; several workers on one database. |
| 3 | Steps, including reads declared by name so that a trial can replace them: a finished step returns its recorded result on resume; a step that no longer matches stops the run. |
| 4 | Retries with backoff for steps, never for unclear actions; waiting for a time or an inbox answer. |
| 5 | Limits per run: duration, attempts, number of actions. Cancel and pause. Erasing a run's content, refused until the run has ended and its actions are settled (D11). |
| 6 | `archaedas worker`, `runs start`, `list`, `show`, `pause`, `resume`, `cancel`, and `rebuild --check`. Docs and release-notes entry. |

Done when: with four workers and random kills, 1,000 runs all finish and the stand-in shows no lost and no doubled
action, with the random seed printed; on a test clock, a run that waits for a day finishes on its own version while
a newer one is registered beside it, and stops with a stated reason if its version's code is gone.

Sign-off: the job's Python shape; what counts as the same job version; how steps are matched on resume; claim and
retry defaults.

### Phase 4 — Wills: schedules, events and missed runs

| Commit | Content |
|---|---|
| 1 | Schedules with time zones; each due time creates at most one run. |
| 2 | Events: accepted once per event id, from Python and the CLI. |
| 3 | Expected runs: each due time and event ends as `ran` or `did not run`, with a reason. Pausing a job and a limit on its concurrent runs are added here. |
| 4 | Catching up after downtime: missed due times are recorded, then run or skipped by a declared rule. |
| 5 | `archaedas why <job> [time]`: why it ran, or why it did not. It works out due times itself, so it also answers while no worker is running. |
| 6 | Docs and release-notes entry. |

Done when: stopping the backend across several due times leaves none unexplained, and `why` gives the right reason
for each cause in the list.

Sign-off: the list of reasons (Phase 6 adds "trial not passed"); the default catch-up rule; clock-change behaviour; whether a small HTTP receiver for
webhooks belongs in v0.1 (*proposed*: no).

### Phase 5 — Wills: the agent loop

Archaedas runs the loop itself, so the author of an agent writes no recovery code
beyond declaring how each action is settled.

| Commit | Content |
|---|---|
| 1 | Agent definition: instructions, model, allowed actions, allowed reads (calls that change nothing), limits. |
| 2 | The loop: ask the model, record the answer, perform the requested action through Ironaya or do the read, record the result, repeat. |
| 3 | Model interface, a scripted model for tests, and one real vendor as an extra. |
| 4 | Limits on tokens and money, checked before each model call; a call whose answer was lost counts at its maximum cost. |
| 5 | Actions that need approval before they start, using the same inbox. |
| 6 | Docs, an example agent and release-notes entry. |

Done when: an agent killed at any step resumes without asking the model again for an answer already recorded, and
stops before a call that could exceed its limit.

Sign-off: the agent's Python shape; the first vendor (*proposed*: Anthropic); how prices are supplied; what the
agent is told when an action is unclear or refused.

### Phase 6 — Origination: trials

| Commit | Content |
|---|---|
| 1 | Trial: run a job in a throwaway database on the test clock with scripted model answers, once without faults. Every action and read is replaced by the shipped stand-in, which behaves as the declared kind and gives the answers the author supplies; a missing one stops the trial, and so does a network connection opened outside a declared action or read, where Python can detect it. |
| 2 | Kill it at every step, lose every reply, deliver every event twice; recover; compare with the clean run. |
| 3 | The report: each loss or duplicate as one short story, and what was not covered. |
| 4 | The go-live rule: a job version that has not passed its trial cannot run against real services, whether started by a schedule, an event or by hand. |
| 5 | Checks an action's author runs against the service's own sandbox: does the lookup find what was sent, does the key prevent a duplicate? This repository tests them on stand-ins only. |
| 6 | `archaedas trial`. Docs and release-notes entry. |

Done when: a set of deliberately broken jobs is caught, each with a story naming the right step; a correct job
passes; and a trial of 20 steps finishes within a minute.

Sign-off: the fault list; the report's layout; exit codes.

### Phase 7 — First adoption and release

| Commit | Content |
|---|---|
| 1 | Adoption guide: database, roles, credentials, running a worker, backups, and that restoring an older backup forgets actions already sent. |
| 2 | End-to-end test: a sample project adopting Archaedas through its own code alone. |
| 3 | Release workflow and the release candidate v0.1.0rc1. |

Done when: the sample project installs the v0.1.0rc1 wheel built by the release workflow into a clean environment,
without publishing it, and its end-to-end test passes.

**Release gate (the owner's, not a session's).** The owner adopts the candidate through a separate pull request in
the consumer's repository. v0.1.0 is tagged once one real job has run for two weeks with no unexplained action or
missed run.

Sign-off: where PostgreSQL and the worker run; the tag policy and package index.

## v0.2 — Try before you change (*proposed*)

| Phase | Content |
|---|---|
| 8 — Reruns | Run past jobs again with another model or prompt, answering reads from the record and performing nothing; compare the actions each would take. A question the record cannot answer is shown as unknown, never invented. |
| 9 — Rehearsal and approval | Hold a whole job's actions, approve them as one list, check again what the agent relied on, then perform them. |
| 10 — A gate for outside agents | Offer Ironaya's actions over MCP, so agents such as Claude Code can use them. What bypasses the gate is documented. |

Each gets its commits, *Done when* and sign-off in a planning session after v0.1.

## Risks

| Risk | Response |
|---|---|
| Neighbours already settle unclear outcomes, and Algen is well ahead in features. | Phases 2a and 2b come early and are useful alone. The go or no-go compares with Algen directly. Read Algen again before Phase 2a and Kezar before Phase 9. |
| Many services offer no lookup and no key. | `ask` is a first-class answer; the documentation lists what each real action can and cannot promise. |
| The engine grows into a general workflow platform. | D4 says small. Fan-out, sub-jobs and a visual editor are not planned. |
| A trial gives false confidence. | It states what it covered and never says "bug-free". |
| The process weighs more than the product. | The go or no-go after Phase 2b. |

## Later

A read-only web view, an HTTP API, webhooks, more ready-made actions, rebuilding a run with one cause removed,
alerts, retention of the record.
