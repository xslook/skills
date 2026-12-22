---
name: wayfinder
description: Plan multi-session work as a shared map of decision tickets on your issue tracker, resolving tickets one at a time until the route to the destination is clear.
disable-model-invocation: true
---

# Wayfinder

Chart work too big for one session as a **shared map** of decision tickets on the repo's issue tracker (falling back to the local-markdown tracker if none is configured).

## Core Model

- **Plan, don't execute**: Resolve decisions, not build deliverables—unless the map's `Notes` explicitly overrides this. When you feel pulled to do the work, hand off.
- **Refer by name**: Always refer to maps and tickets by their title (wrapping the link), never bare issue IDs or numbers.
- **Map (`wayfinder:map` issue)**: An index, never a duplicate store. Sections:
  - `## Destination` (1–2 lines fixing scope)
  - `## Notes` (domain, skills to consult, standing preferences)
  - `## Decisions so far` (one-line gist + link per closed ticket)
  - `## Not yet specified` (coarse in-scope **fog of war** you can't phrase sharply as a ticket yet)
  - `## Out of scope` (work ruled past the destination; close and never graduate)
- **Child tickets**: Hold `## Question` (sized to one session), carry `wayfinder:<type>`, are **claimed** by assigning before starting, and use native blocking edges (body fallback only if the tracker lacks them). Open unblocked unassigned children form the **frontier**.

## Ticket Types

- **Research** (AFK): Gather external/KB facts via a subagent; link findings (e.g. a throwaway `research/<name>` branch) from the ticket.
- **Prototype** (HITL): Build a cheap, rough concrete artifact (outline, stub, UI/code sketch) to react to and link it from the ticket.
- **Grilling** (HITL, default): Conversation consulting [`grill`](../grill/SKILL.md) and [`architecture`](../architecture/SKILL.md).
- **Task** (HITL or AFK): Manual setup strictly required to unblock a decision (never to deliver the destination). Record resulting facts for downstream tickets.

On HITL tickets, never answer on the human's behalf.

## Modes

### Chart the map
1. Settle **Destination** using [`grill`](../grill/SKILL.md) and [`architecture`](../architecture/SKILL.md).
2. Grill breadth-first across the frontier; if no fog exists (fits in one session), stop and ask how to proceed without creating a map.
3. Create the `wayfinder:map` issue with Destination, Notes, empty Decisions so far, and coarse fog under Not yet specified.
4. Create sharp tickets now, then wire blocking edges in a second pass (once IDs exist).
5. Dispatch parallel subagents for any `research` tickets, then stop—charting resolves nothing by hand.

### Work through the map
1. Load the map at low resolution; take the named ticket or first frontier ticket and **claim it** first.
2. Focus on one decision ticket per session (research tickets may run in parallel). Zoom related/closed tickets on demand and consult skills listed in `## Notes`.
3. Post the answer as a resolution comment, close the ticket, and append a one-line gist + link to `Decisions so far`.
4. Create/wire newly surfaced tickets, graduate sharpened fog out of `Not yet specified`, rule out-of-scope items closed under `Out of scope`, and update/delete invalidated tickets. Expect concurrent sessions editing the tracker.
