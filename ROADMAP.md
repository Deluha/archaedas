# Archaedas — Roadmap

The planned scope of the coming releases. `RELEASE_NOTES.md` (from Phase 0 on) records what shipped; this file
records what is planned. A release's section leaves this file when the release is tagged. Owner decisions are
dated.

The owner approved the concept and the decisions D1–D6 on 2026-12-25. They replace an earlier plan for an automation
backend, which stays in the git history. Everything else in this file is a proposal, confirmed or changed at the
sign-off of the phase that needs it.

## Why

Backup tools check that the data came back. They rarely check that the database still *behaves*: that it refuses
what it refused before. Tried on 2026-12-25 with a small PostgreSQL 16 database that has eight protections:

| Copy | Data | Forbidden acts refused for the right reason | Permitted acts that work |
|---|---|---|---|
| Original | — | 8 of 8 | 4 of 4 |
| Restored with owners and permissions | identical | 8 of 8 | 4 of 4 |
| Restored with `--no-owner --no-acl`, a common shortcut | identical | 2 of 8 | 0 of 4 |
| Restored in full, then one role setting changed | identical | 7 of 8; a protected record could be deleted | 4 of 4 |

In the last case the output of `pg_dump --schema-only` was also identical to the original's, because without `--create`
it leaves out settings of a role in a database. In the third, the two refusals held only because nobody had any
permission left. And in a first version of this trial one of the eight tests passed for a reason
that had nothing to do with its protection. Its replacement, and the other seven, were each shown to fail once their
protection was removed. Hence three of the rules below: test by trying, pair every refusal with an
act that must succeed, and show that each test can fail.

A second trial measured waking, on a 600 MB database:

| Sleeping replica | Result |
|---|---|
| Already caught up | accepts connections in 0.1 seconds |
| 1.7 GB of logs to replay | accepts writes in about 4 seconds |
| The original crashed before its last log was archived | woke without an error, one million updated rows missing |
| The original crashed while a log was being copied | a plain restore refused to start: the archive held half a file. A replica that follows logs just waits, without saying why |

Waking is quick. Knowing whether what woke is complete and correct is the work.

### Prior art

Searched on 2026-12-25. Every part has relatives, some very close; the search found no tool that combines them. That
is not proof that none exists. Most of the close ones are months old, so search again at the sign-off of Phases 2, 3
and 8.

| Project | What it already does | What is left |
|---|---|---|
| [verification-instruments](https://github.com/Spundu/verification-instruments) (MIT) | **The closest neighbour.** Tries forbidden acts on a real PostgreSQL, checks the reason for the refusal, pairs them with permitted acts, and breaks guards to test the tests. | The acts are written by hand; no backup, no sealed list, no gate. Its author tried deriving them from migration text and dropped it, because missed guards went unnoticed. |
| [Supabase continuity suite](https://github.com/supabase/postgres/pull/2797) (draft) | Checks behaviour as real roles across upgrades, restores and recovery. | Its own fixed test objects, not the user's database. |
| [rlsautotest](https://github.com/unitautogen/rlsautotest) (Apache-2.0), [RLS Saboteur](https://github.com/mattmuller/rls-saboteur) (MIT) | Derive tests for row-level security from the catalogue; break each policy to see whether tests notice. | Row-level security only; no backup or restore. |
| [backup-verify](https://github.com/DannyRuizB/backup-verify) (MIT) | Restores a backup and compares every row and the definitions of constraints, indexes, views, functions and triggers. | No permissions or row-level security; attempts no forbidden act. |
| [Databasus](https://github.com/databasus/databasus) (Apache-2.0), [restoredrill](https://github.com/ahmadpiran/restoredrill) (MIT), [FireDrill](https://pkg.go.dev/github.com/kirilurbonas/FireDrill) (Apache-2.0) | Restore drills: row counts, freshness, hand-written checks, measured recovery time. | No derived refusals. |
| [pgBackRest](https://github.com/pgbackrest/pgbackrest) (MIT) | Mature physical backup, log archiving and restore. | Checks bytes, not behaviour. A tool to build on, not to replace. |
| [CloudNativePG hibernation](https://cloudnative-pg.io/docs/1.30/declarative_hibernation) | Puts a cluster to sleep and wakes it, primary first. | Kubernetes only; no proof on waking. |

What Archaedas will add, and must keep adding to be worth building: refusals worked out from the database's own rules,
each shown to be able to fail, sealed inside the backup, and a gate that stays shut until each is kept or accepted by
name.

## Components

The names are the owner's (2026-12-25), except **Oath**, which is *proposed*.

| Name | Role |
|---|---|
| **The Discs** | Sealed copies: data, schema, roles, settings, a list of extensions, the Oath and a manifest of checksums. |
| **The Oath** | What the database must refuse and must still allow, and a few questions with recorded answers. |
| **The Earthen** | Sleeping replicas, the watcher that wakes them, and the gate. |
| **Ground Tremor** | Drills. |
| **Khaz'goroth's Seat** | The console. |

A **twin** is a disposable copy of a database with no way to reach the outside. Every test runs on a twin.
`archaedas` is the CLI.

Discs and Earthen use different kinds of copy, on purpose:

| | Disc | Earthen |
|---|---|---|
| Made for | Years | The next failure |
| Form | Logical: stock `pg_dump` and `pg_dumpall` output | Physical: a base copy plus archived logs |
| Opens on | Newer PostgreSQL versions | The same major version, processor type and text-sorting library |
| Loses | Everything after it was sealed | What had not reached the archive |

### Look

The owner's direction (2026-12-25), used in the Seat, the documentation and the logo:

- **Colours:** warm sandstone ochre, weathered bronze and dark basalt. Titan gold or ancient cyan lights up only when
  an integrity check or a recovery is running.
- **Mark:** a heavy geometric pillar, concentric vault rings, or a disc split like a seal.
- **Type:** a wide geometric sans-serif, with a tabular monospace for checksums, times and hashes.
- **Tagline:** Forged to endure. Ready to wake.

## How the Oath works

The core of the project. Once confirmed at the Phase 2 sign-off, this section binds every later phase; the file format
is not decided here.

1. **Derive.** Read the catalogue of a twin. For every protection found, work out one forbidden act and one similar act
   that must succeed.
2. **Prove.** Run both on the twin. Then, on another twin, remove that protection, with anything that depends on it,
   and repeat: the forbidden act must now succeed. If it is still refused, the test proves nothing. (A row-security
   policy is opened to every row, not dropped.)
3. **Approve.** A person sees what changed since the last Disc and accepts it.
4. **Seal.** The approved Oath goes into the Disc.
5. **Keep.** After every restore, wake and drill, the acts run again on a twin of the result.

Each protection has one state:

| State | Meaning |
|---|---|
| `proven` | Refused with the recorded reason, its permitted act succeeds, and removing the protection lets the forbidden act through. |
| `unproven` | Found, but not tested or not shown to be able to fail. Always listed by name with the reason. |
| `broken` | Was proven when sealed and is now missing, accepted, or refused for another reason. |

Rules:

1. **Try it, never assume it.** Definitions are compared as well, because that is cheap and finds most losses, but a
   matching definition never counts as proven.
2. **The right reason.** A refusal counts only with the recorded error code and, where PostgreSQL gives one, the
   recorded constraint. Row-level security often hides rows instead of raising an error; there the recorded result is
   which rows are visible or changed.
3. **As the real role.** Acts run in a session that logged in as the role they concern, or as a member of it if it
   cannot log in. A superuser skips many protections, and settings of a role apply only at login.
4. **Never on the original.** A forbidden act succeeds if its protection is gone. Acts run only on twins, which are
   thrown away.
5. **No silent gaps.** What cannot be derived is `unproven`, never left out. Every report says "N of M proven".
6. **A sick database cannot vouch for itself.** A protection that vanished since the last Disc is shown to a person
   before the new Disc is sealed. The first Oath has nothing to compare with, so the owner reads it in full.
7. **No private data in the Oath.** It records how to choose a row, not the row's values.
8. **The gate.** A woken database opens only when every act passes, or a person accepts each broken one by name. The
   exception is recorded.

Limits, documented wherever the Oath is reported: it says nothing about rules that live only in application code,
nothing about protections it lists as `unproven`, and nothing about one that was already missing when the first Oath
was sealed.

## How a wake works

1. The watcher runs on another machine than the original. After several failed checks it wakes the first wave.
2. The replica replays every archived log but stays read-only.
3. A twin made by copying the replica's files is opened for writing, and the last Disc's Oath runs there. Protections
   added since are listed as `unproven`. The replica itself cannot run it: while it follows logs it refuses every
   write, which would look like a kept Oath.
4. Archaedas asks a person to open it, and shows the Oath, the last change held and whether the original still
   answers from anywhere it can check. The person confirms that the original is cut off and cannot come back by itself.
5. On yes, logs that arrived since the twin was made are replayed; if there were any, steps 3 and 4 run again. Then the
   replica is opened to Archaedas alone and its definitions are compared once more with the twin's. If the owner named a
   command to run before opening, it runs now and must succeed, and the Oath is checked again on a new twin of the
   replica; if either fails, the gate stays shut. Only then are application roles let in.
6. Scheduled jobs inside the database stay off until a person switches them on. Jobs outside it are the owner's to
   stop; Archaedas lists the ones it was told about.
7. The next wave starts only after the previous one is open. If a replica fails to wake or prove itself, another of the
   same database is woken in its place; only one is ever opened.

If the original comes back by itself before step 5, the replica goes back to sleep and nothing has changed.

## Decisions and scope rules

The permanent section: decisions stay here, in number order, when a release's section leaves this file. Before that,
every sign-off decision recorded under a phase that still applies is moved here with its date. A dated note amends a
decision; its original text is kept.

### Owner decisions (2026-12-25)

- **A vault that wakes (D1).** A deep archive and recovery engine: Discs, Earthen, Ground Tremor and the Seat.
- **The Oath is the core (D2).** A woken database opens only once it refuses, and answers, as the original did.
- **Wake alone, ask to open (D3).** Archaedas wakes, catches up and proves a replica by itself. Taking over needs a
  person's yes.
- **Proven tools copy the bytes (D4).** Archaedas uses PostgreSQL's own tools and established backup tools instead
  of a new backup engine.
- **Exact words (D5).** A Disc is kept byte for byte. A woken database holds the same contents and keeps its Oath.
- **Something new (D6).** The core must not already exist as an open source project. If a search at a sign-off finds
  one that does the same, the session stops and asks the owner.

### Scope rules (*proposed*, confirmed in Phase 0)

- **Python and PostgreSQL 18 first (D7).** A library and a CLI, not a hosted service. Dependencies are kept low.
- **Generic and standalone (D8).** No name, table or convention of a project that uses Archaedas (a *consumer*)
  enters the package, and no other project of the owner is named in the repository or depended on.
- **Readable without Archaedas (D9).** A Disc can be opened with stock PostgreSQL tools and a text editor. Every Disc
  carries short instructions for doing so.
- **Archaedas never rewrites or deletes a Disc (D10).** Real protection against an administrator or an attacker comes
  from the storage: at least one copy is in locked storage or offline, under credentials the original does not hold.
- **Two copies or a warning (D11).** Checksums find damage; only a second good copy repairs it. With one copy, the
  Seat says so.
- **Any error fails a restore (D12).** PostgreSQL's restore tool carries on after errors by default. Archaedas does not.
- **Copies are dangerous (D13).** Restoring runs code chosen by the original's superusers. Twins have no network and
  no production credentials.
- **Secrets stay out (D14).** Archaedas never writes its own connection strings and keys to a Disc, a log or a report.
  A Disc does contain any secret stored in the database itself, so it is as sensitive as the database. Whether role
  password hashes are kept is a Phase 1 sign-off item.
- **Real PostgreSQL in tests (D15).** Never a mock. No test connects to a consumer's systems.
- **Honest words (D16).** Never "bit-rot-proof", "identical", "zero cost", "compliant" or "first" without the limits
  beside them. A recovery time is a measured one, with its date.

## Status

| Phase | Release | Status | Pull request |
|---|---|---|---|
| 0 — Development process | v0.1 | Not started | |
| 1 — Twins | v0.1 | Not started | |
| 2 — The Oath: regular protections | v0.1 | Not started | |
| 3 — The Oath: row security, triggers and answers | v0.1 | Not started | |
| 4 — The Discs | v0.1 | Not started | |
| 5 — Ground Tremor | v0.1 | Not started | |
| 6 — The Earthen: sleep and catch up | v0.1 | Not started | |
| 7 — The Earthen: watch, prove, open | v0.1 | Not started | |
| 8 — The Seat, first adoption and release | v0.1 | Not started | |
| 9 — The First Night | v0.2 | Not started | |
| 10 — Discs across versions | v0.2 | Not started | |
| 11 — Takeover without a person | v0.2 | Not started | |

## Running a phase

One development session per phase, in order. A phase starts only when the previous phase's pull request is merged;
Phase 4 also needs the owner's dated "go" after Phase 3.
Kick-off prompt: "Implement Phase N of `ROADMAP.md` following its Running a phase section."

1. **Read.** This file, then `CLAUDE.md` and the development skill (both exist from Phase 0 on).
2. **Sign-off first.** Present the phase's sign-off items to the owner as concrete proposals (file layouts,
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

## v0.1 — A vault you can trust

Goal: seal one of the owner's databases, lose the original in a rehearsal, and open a replica that has kept its Oath.

### Phase 0 — Development process

Guidance, checks and CI. No product code.

| Commit | Content |
|---|---|
| 1 | `CLAUDE.md`: operating principles, hard rules, ask-first list. |
| 2 | Agents, hooks, settings and the development skill. |
| 3 | Package skeleton, the verify command and the repository's checkers with their tests. |
| 4 | Pre-commit, secret scanning and CI with PostgreSQL 18. |
| 5 | Local test service: starts PostgreSQL 18 from the session-start hook and the dev container. |
| 6 | `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `RELEASE_NOTES.md`, pull request template. |

Done when: in a fresh clone, the session-start hook and then the verify command pass with no other step, and CI
passes.

Sign-off: scope rules D7–D16 and the name Oath; whether the process is ported from an existing repository of the
owner; hard rules and ask-first list; distribution and import name (*proposed*: `archaedas`, free on PyPI on
2026-12-24); Python versions (*proposed*: 3.11 or newer).

### Phase 1 — Twins

A faithful, isolated copy of a database. Everything later depends on it.

| Commit | Content |
|---|---|
| 1 | Starting and removing an isolated PostgreSQL, with no network; leftovers of a killed run are found and removed. |
| 2 | Capture: database, roles, memberships, settings of the database and of its roles, extensions and versions. Read-only on the original. |
| 3 | Restore into a twin; any error fails it (D12). |
| 4 | Compare: contents, definitions, owners, permissions and settings, original against twin, from one consistent snapshot. |
| 5 | What was not captured, listed by name (server configuration files, jobs outside the database, secrets). |
| 6 | `archaedas twin`. Docs and release-notes entry. |

Done when: a test database using every object type on the supported list gives a twin with no difference; each of the
two failed copies in Why is reported with the right names; and a missing extension fails with its name.

Sign-off: how twins are isolated (*proposed*: Docker containers without a network); the role Archaedas connects as, and
what it cannot capture without superuser rights; role password hashes; the supported list; how contents are compared
on large tables.

### Phase 2 — The Oath: regular protections

| Commit | Content |
|---|---|
| 1 | The Oath's format: protections, acts, expected results, states. Readable as text. |
| 2 | Derive and run acts for `NOT NULL`, `CHECK`, unique, primary-key and foreign-key rules. |
| 3 | The same for permissions on tables, columns, schemas and functions, and for append-only tables (`UPDATE`, `DELETE`, `TRUNCATE`). |
| 4 | Prove: remove each protection on a twin and run its acts again. |
| 5 | Inventory: every protection in the catalogue, so that anything not derived is listed as `unproven`. |
| 6 | `archaedas oath derive`, `check` and `show`. Docs and release-notes entry. |

Done when: on a test database whose protections are written down by hand, every one is listed as `proven` or
`unproven` and none is missing; removing any `proven` one makes `check` name exactly what
was removed; and a role that has lost all its permissions is reported as `broken`, not as kept.

Sign-off: How the Oath works; the format; what counts as a protection; how a valid row is made for a forbidden act
(*proposed*: copy an existing row and change one thing; an empty table is `unproven`). Search the prior art again
first.

### Phase 3 — The Oath: row security, triggers and answers

| Commit | Content |
|---|---|
| 1 | Row-level security: which rows each role sees and may change. |
| 2 | Triggers that guard: attempted automatically only where an ordinary act is refused by the trigger; otherwise `unproven`. |
| 3 | Acts written by the owner, for custom triggers and rules, proved like the derived ones. |
| 4 | Role settings and attributes that switch protections off, such as superuser, `BYPASSRLS` and `session_replication_role`. |
| 5 | Questions with recorded answers that new data does not change, written by the owner; one that gives two different answers on the same twin is refused. |
| 6 | Changes since the last Oath, and a person's approval of them. |
| 7 | The Oath as a restore check for backups made by another tool: `archaedas oath check` compares an approved Oath with a twin built from a stock `pg_dump` file, read from a path or from standard input, or with a twin of a database that has already been restored. No Disc is needed. A decrypted dump read from standard input is never written to disk outside the twin. Roles, and settings of a role in a database, come from a separate file the owner names; without it a missing role fails the restore by name (D12), and the settings are listed as not captured. |
| 8 | A one-command demo of the four copies in Why. Docs and release-notes entry. |

Done when: the demo runs from a fresh checkout and reports the counts in Why, or states why they differ; a role
setting that disables a trigger is caught although every definition matches; and a dump restored without owners and
permissions, by Archaedas or by hand, is reported with the same broken protections in both cases, although every row is
present.

**Go or no-go.** The owner runs the Oath on a copy of one of their own databases and decides whether to continue.
*Proposed* measures: at least 80% of protections proven without hand-written acts, no false `broken`, and at least one
finding or gap the owner considers worth knowing. If it stops here, the Oath is useful alone as a restore check.

Sign-off: which database the go or no-go is judged on (recorded here by role only, D8); the measures; how row
security is tried with the owner's own way of naming the current user or tenant. Search the prior art again first.

### Phase 4 — The Discs

| Commit | Content |
|---|---|
| 1 | The Disc's layout: PostgreSQL's own dump files, roles, settings, extensions, Oath, instructions, and a manifest with checksums of the files and of each table's contents. |
| 2 | Seal: capture, restore into a twin, derive or check the Oath, get approval, then write. A Disc appears complete or not at all. |
| 3 | A chain: each manifest names the previous Disc's fingerprint. The latest fingerprint can be printed or sent elsewhere, because one kept only beside the Disc can be forged with it. |
| 4 | Storage: a local folder and an S3-compatible bucket with object lock; two or more places per vault. |
| 5 | Verify and repair: re-read every copy, replace a damaged one from a good one, never the reverse. The damaged file is kept aside. |
| 6 | Encryption, and a check that the key opens the Disc before it counts as sealed. |
| 7 | `archaedas seal`, `list`, `verify` and `restore`. Docs and release-notes entry. |

Done when: a kill at any point of sealing leaves no half Disc that counts; one changed byte in any file is found and
repaired from the other copy; damage in both copies is reported and not "repaired"; a Disc is restored with
stock tools by following only its own instructions; and after an attempt to
overwrite or delete one in the locked bucket, the sealed version is still restored.

Sign-off: the layout; the lock's mode and length (a strict lock cannot be shortened, and storage is paid until it
ends); encryption and who keeps the key; whether approval can wait, so that a scheduled seal is stored as "awaiting
approval"; and how a Disc relates to legal duties to erase personal data (*proposed* for v0.1: documented as the
owner's responsibility, with a command before opening in Phase 7).

### Phase 5 — Ground Tremor

| Commit | Content |
|---|---|
| 1 | A drill: restore a Disc into a twin, compare its contents with the manifest, run the Oath, time each stage. |
| 2 | Planted damage: a changed byte, a missing role, a dropped permission, a disabled trigger. Each must be caught by the right check. |
| 3 | The drill record: what was tested, what was not, how long it took, on which version. Kept beside the Disc, never inside it. |
| 4 | Running drills on a schedule from the system's own scheduler, and an alert command when one fails or did not run. |
| 5 | Many databases with one schema, such as a service with one database per customer: one approved Oath is checked against each of them, with a result per database. Where role names differ between them, the owner maps each role to a neutral name the Oath uses. A protection that one database lacks, or has in addition, is named for that database and never averaged away. A drill can take a different database each time, and lists those not drilled within the period the owner sets. |
| 6 | `archaedas tremor`. Docs and release-notes entry. |

Done when: every planted damage is reported under its own name; a check switched off on purpose makes the drill fail; a
drill that did not run is reported as missing; and among several databases checked against one Oath, with different role
names, a protection missing from one or added to one is reported for that database only, and the others are reported as
kept.

Sign-off: the damage list; which Discs are drilled and how often; the alert's form (*proposed*: a command the owner
supplies).

### Phase 6 — The Earthen: sleep and catch up

| Commit | Content |
|---|---|
| 1 | The base copy and the log archive, through the chosen tool. |
| 2 | A sleeping replica: files and settings ready, nothing running. |
| 3 | Stirring: it wakes at set times to replay new logs and sleeps again, so a real wake has little to replay. |
| 4 | Freshness: the time of the last change held, missing or incomplete logs, and logs still waiting on the original. |
| 5 | Refreshing the base copy without a moment in which no replica could wake. |
| 6 | `archaedas earthen create`, `stir` and `status`. Docs and release-notes entry. |

Done when: both failures in Why are reported in plain words, before a wake where the original can still be asked;
a replica that stirred hourly wakes with only the last hour to replay; and the original's disk never fills
unnoticed because logs cannot be archived.

Sign-off: the tool for base copies and logs (*proposed*: pgBackRest, called as a program; the alternative is
PostgreSQL's own tools); where replicas live; stirring and refresh times.

### Phase 7 — The Earthen: watch, prove, open

| Commit | Content |
|---|---|
| 1 | The states of a wake as a small program that tries every order of events, including an original that comes back, a watcher that restarts, and a stir or refresh under way; it runs in CI. |
| 2 | The watcher: health checks, how many failures count, and its own sign of life. |
| 3 | Wake and catch up; prove on a twin of the replica. |
| 4 | The gate: application roles shut out, a person's yes, a last comparison, then open. Exceptions are named and recorded. |
| 5 | A command before opening: the owner may name one command that must succeed after the person's yes and before any application is let in, for example one that repeats the erasures of personal data made since the copy. It writes to the database, so it never runs before the yes, while the replica can still go back to sleep. The Oath is checked again after it, on a new twin of the result. The same command can be named for a restored Disc and for a drill. If it is declared and fails, or did not run, the database stays closed. Archaedas records that it ran, when and with what result, never its output. |
| 6 | Jobs inside the database stay off until switched on. |
| 7 | Waves: the database first, then further replicas or commands the owner lists. |
| 8 | `archaedas watch`, `wake` and `open`. Docs and release-notes entry, with how to go back to the original site afterwards. |

Done when: in the model and in tests with real processes, no order of events opens a replica without a person's yes
or lets an application in before the Oath is kept or its exceptions accepted; a watcher killed at any step resumes or
stops safely; an original that returns before the yes sends the replica back to sleep; a replica older than an erasure
is not opened until the declared command has succeeded; and a command that fails or is killed halfway leaves the gate
shut.

Sign-off: How a wake works; how the gate shuts applications out; how the person is asked and identified; what the
owner must do to cut off the original, written as a checklist; whether the command before opening may change data the
Oath's recorded answers depend on, and how those answers are then judged.

### Phase 8 — The Seat, first adoption and release

| Commit | Content |
|---|---|
| 1 | `archaedas seat`: age of the last Disc, last verified checksum, Oath, readiness, possible loss, last measured recovery time. One screen, in the project's look; also as JSON. |
| 2 | A recovery estimate from past drills and wakes, with their dates; "not measured" when there are none. |
| 3 | Adoption guide: roles, storage, keys, the watcher's machine, cutting off the original. |
| 4 | End-to-end test: a sample project is sealed, lost, woken, proven and opened. |
| 5 | Release workflow and the release candidate v0.1.0rc1. |

Done when: the end-to-end test passes from the v0.1.0rc1 wheel in a clean environment, without publishing it, and the
Seat never shows a good state while a check behind it is overdue.

**Release gate (the owner's, not a session's).** The owner adopts the candidate through a separate pull request in
the consumer's repository. v0.1.0 is tagged after one real database has been sealed and drilled for two weeks, and a
rehearsed loss has ended in an opened replica on a separate machine.

Sign-off: the Seat's layout (*proposed*: the terminal in v0.1, a web page later); the logo; the tag policy and package
index.

## v0.2 — Endure (*proposed*)

| Phase | Content |
|---|---|
| 9 — The First Night | Before clean-up jobs are switched on again, run them on a twin and show what each would delete, now and at chosen later dates. Hold any that would break a stated promise or delete far more than usual. |
| 10 — Discs across versions | Open old Discs on each new PostgreSQL version and check the Oath there. The Disc carries what it needs to run its original version, and shows the version and date it was last proven on. |
| 11 — Takeover without a person | Only where the original can be shut out for certain, for example by stopping its server. Otherwise it still asks. Amends D3, so it needs the owner's decision. |

Each gets its commits, *Done when* and sign-off in a planning session after v0.1.

## Risks

| Risk | Response |
|---|---|
| The Oath cannot be worked out for enough protections. | It comes before the vault. The go or no-go after Phase 3 decides with numbers from a real database. |
| A neighbour adds the same idea. | D6: search again before Phases 2, 3 and 8. |
| Two live databases after a takeover. | D3: a person decides, with a checklist. The states of a wake are tried in every order. |
| False confidence. | "N of M proven", `unproven` listed by name, planted damage in every drill. |
| A Disc sealed after a break-in brings the intruder back. | Older Discs are kept, twins are isolated, and a person sees what changed. Archaedas does not claim to detect intrusions. |
| Large databases make twins slow or costly. | Sizes and times are measured from Phase 1 on. Sampling is possible only if the report says so. |
| pgBackRest nearly stopped in 2026 for lack of funding. | Discs need only PostgreSQL's own tools (D9). |

## Later

Finding the newest Disc that still keeps its Oath after slow damage, a web version of the Seat, other databases,
restoring to a chosen moment, whole-environment recovery beyond the database.
