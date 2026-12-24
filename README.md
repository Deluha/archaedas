# Archaedas

An automation backend for AI agents that always knows what happened. Archaedas will be a generic Python
library and CLI on PostgreSQL that runs long agent jobs, records every action they take on the outside world,
and never blindly repeats one whose outcome is unclear: it looks it up, repeats it only where that is safe, or asks
you.

**Status: planning. No code yet.** `ROADMAP.md` holds the plan, the decisions and the evidence behind them.

## The problem

An agent asks a payment service for a refund. The connection drops before the answer arrives. Was the money
sent? Most of the tools we looked at either run the step again and leave it to you to prevent a duplicate, or stop
and leave you to find out by hand.

## What Archaedas will do

| Promise | Meaning |
|---|---|
| **Every action has a known outcome** | An action is recorded before it is attempted and ends as `done` or `not_done`. In between it can be `unclear`: Archaedas then looks it up in the other service, repeats it only where that is declared safe, or asks a person. |
| **No job goes live until it passes a trial** | The trial kills the job at every step, lets it recover, and lists every action that was lost or done twice. |
| **Every missed run has a reason** | A job that did not run leaves a record saying why: paused, limit reached, duplicate event, or the backend was down. |
| **Current state can be rebuilt** | It is derived from an append-only record, and can be rebuilt and compared at any time. |

It will not promise "exactly once" for any outside service: a request that arrives very late can still be performed
twice. The documentation will state such limits for each action.

## Name

Archaedas is the stone keeper who guards the vault of Uldaman in Warcraft lore, and one of the two builders of the
Forge of Wills and the Forge of Origination. The name is a homage. This project is not affiliated with, endorsed by or sponsored by
Blizzard Entertainment; Warcraft is a trademark of Blizzard Entertainment, Inc.

## Licence

MIT (`LICENSE`).
