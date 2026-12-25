# Archaedas

*Forged to endure. Ready to wake.*

A vault for PostgreSQL that sleeps until you need it. Archaedas will keep sealed copies of your database and
sleeping replicas. When something goes wrong, it wakes one, proves it, and asks you to open it.

**Status: planning. No code yet.** `ROADMAP.md` holds the plan, the decisions and the evidence behind them.

## The problem

A restore can bring back every row and still lose what protected them: a permission, a rule that hides one
customer from another, a guard that stops records from being deleted. Row counts and checksums look perfect. Then
the nightly clean-up runs.

## What Archaedas will do

| Part | What it does |
|---|---|
| **The Discs** | Sealed, versioned copies of a database: data, schema, roles, settings and the Oath. Never rewritten; damage is detected and repaired from a second copy. |
| **The Oath** | A list inside each Disc of what the database must refuse and what it must still allow, worked out from its own rules and tested. A woken database stays shut until it keeps its Oath or a person accepts each exception by name. |
| **The Earthen** | Sleeping replicas. They wake in waves when the original stops answering, catch up and prove themselves. A person decides when they take over. |
| **Ground Tremor** | Regular drills that restore copies, damage some of them on purpose, and check that the damage is caught. |
| **Khaz'goroth's Seat** | One console: age of the last Disc, last verified checksum, state of the Oath, readiness, how much recent work would be lost, and how long recovery last took. |

## What it will not promise

- **"Identical":** a Disc is kept byte for byte. A database woken from it has the same contents and keeps the same
  Oath, but its files on disk are not the same bytes.
- **"Everything is protected":** the Oath covers the rules Archaedas can test. The rest are listed by name.
- **"Nothing is lost":** a sleeping replica is only as fresh as the last log that reached it. The Seat shows the gap.

## Name

Archaedas is the stone keeper who guards the vault of Uldaman in Warcraft lore, where the earthen sleep and the
Discs of Norgannon are kept. The name is a homage. This project is not affiliated with, endorsed by or sponsored by
Blizzard Entertainment; Warcraft is a trademark of Blizzard Entertainment, Inc.

## Licence

MIT (`LICENSE`).
