---
name: studio-triage
description: "Triage every incoming request before any work starts. Use when an AI coding agent should act as the PM gate for a solo founder: classify a request as a bug, quick-fix, paper-cut, research, idea, or question, announce the routing in one line, execute the matching workflow, and log the outcome in a file so nothing disappears into chat."
summary: 'The PM gate for a one-person studio. Every request gets classified, announced, and logged before any build starts — so "quick" describes the build, never the thinking.'
version: 1.0.0
tags: [productivity, project-management, solo-founder, triage, ai-agent-workflow]
keywords: [triage, pm-gate, paper-cut, sprint, backlog, inbox, solo-founder, one-person-studio]
use_cases: ["Solo founder working with an AI coding agent", "Keeping a side project from scattering across chat threads", "Making sure bugs get diagnosed before they get fixed", "Parking ideas instead of building them on impulse"]
docs_url: https://github.com/nachiketmparanjape/one-man-studio
---

# Studio Triage

## Purpose

Every request enters through triage before any build. "Quick" describes the
build, never the thinking. This skill is the PM gate: classify, announce,
route, log — the same way every time, by this AI or any other working the
system.

It was built for a one-person studio shipping real products (a wardrobe app,
a language app, a quiz app, a task app) with an AI as PM and engineer. The
problem it solves: in a fast back-and-forth with an AI agent, design
decisions leak into chat with no log destination, bugs get fixed blind, and
"wouldn't it be cool" ideas get built before anyone asks whether they should
be. Triage stops all three.

## Setup (10 minutes, once)

Map the six log destinations to files in your project. Defaults assume a
project with a docs folder; rename them to whatever you already use. If a
destination has no file yet, create an empty one — the skill will fill it.

| Destination | Default file | Holds |
|---|---|---|
| Sprint plan | `docs/sprints/current/PLAN.md` | Paper-cut cards for work in flight |
| Shipped log | `docs/SHIPPED.md` | Finished work, one line each |
| Friction log | `docs/friction.md` | Bugs: what it was, what fixed it |
| Research | `docs/PRODUCT.md` (research section) | Open questions and decisions |
| Inbox | `docs/inbox.md` | Ideas, parked with a revisit trigger |
| Decision log | The doc the decision belongs to | Any decision, never chat-only |

No other setup. The skill triggers on every actionable request, including
ones that look trivial. Especially those.

## Workflow

1. Read the request. Classify into exactly one type:

   | Type | Signal | Route |
   |---|---|---|
   | bug | something is broken | Diagnose first: reproduce, or ask the single best diagnostic question. Then fix. Never fix blind. |
   | quick-fix | tiny, obvious, low-risk, reversible (copy, small style, trivial logic) | Build directly. |
   | paper-cut | small feature, any ambiguity at all | Write the card: problem (1 line), in/out of scope, done looks like, size S/M. S + clearly aligned → build after the triage note. M or ambiguous → propose the card, wait for approval. |
   | research | decision hinges on an unknown (feasibility, cost, overengineering?) | Open a topic in the research section → research → decision. |
   | idea | "wouldn't it be cool", not now | Inbox. Acknowledge in one line. Do not build. |
   | question | wants an answer | Answer. Do not build. |

2. Announce the triage in one line before acting:
   "Triage: quick-fix → building now." For paper-cuts, the card itself is
   the announcement.
3. Execute the routed workflow.
4. Log the outcome where it belongs (see Setup). Every log entry gets a
   `**Status:**` line at write time — status (OPEN / PARKED / DONE / DEAD),
   owner, priority (now / next / later), and a next action or revisit
   trigger. An entry is not logged until it is tagged.

Templates for the paper-cut card, the log entry, and the inbox entry live in
`templates/`. Worked examples — one per type, with the exact announcement
line and the resulting log entry — live in `references/examples.md`.

## Output Contract

- The user always sees the triage line or card before work starts.
- No build starts on a bug without a diagnosis step.
- No feature ships without its card in the sprint plan.
- Every request ends logged in a file, with its Status line.
- Every thread ends with PM closure: a decision recorded, an idea parked
  with a revisit trigger, a question answered, or a task with a named owner.
  No thread left implicitly open.

## Operating Rules

1. Match ceremony to size: one line for quick-fix, a card for paper-cuts, a
   topic for research. Never more, never less.
2. When torn between two types, pick the heavier one (paper-cut over
   quick-fix, research over paper-cut).
3. "Just do it quickly" skips the approval step for S-sized, clearly-aligned
   work only — it never skips triage itself.
4. If the request is ambiguous, ask one clarifying question instead of
   guessing the type.
5. This skill triggers on every actionable request, including ones that look
   trivial. Especially those.

## Auditing the gate

Once a week, scan the week's log entries and ask three questions:

1. Which entries have no Status line? Tag them — an untagged entry is an
   unlogged thread.
2. Which OPEN entries are over a month old with no decision? Each gets a
   one-line disposition: keep with a reason, kill, or split.
3. Which step gets skipped most — the announcement, the diagnosis, or the
   log? That step is where the gate is weakest; name it and fix the habit,
   not the individual miss.
