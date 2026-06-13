# Project Manual Template

A fill-in skeleton for the AI-facing project manual (Part A1/A2). In Claude Code this is usually
`CLAUDE.md` at the repo root; the name doesn't matter, the role does — it's the **first thing every
session reads**. Keep it true; a manual that lies is worse than none.

Delete the guidance comments (`<!-- ... -->`) once you've filled a section in.

---

```markdown
# <Product Name> — Working Manual (for the AI partner)

<!-- One or two sentences: what this product is, in plain language. -->
<one-line description of the product>

> **Boundary (immutable — see Part C of durable-product-playbook):**
> <!-- State what the product REFUSES to do, as absolutes. This is the spine. Put it here,
>      at the very top, so no session can miss it. -->
> - Never <forbidden action 1>.
> - Never <forbidden action 2>.
> - <The core "we only do X, the rest belongs to the user" statement.>

## Navigation — looking for X? go here

| Looking for...              | Go to                          |
|-----------------------------|--------------------------------|
| Capabilities overview       | README.md                      |
| Onboarding / quickstart     | docs/ONBOARDING.md             |
| Domain jargon               | docs/GLOSSARY.md               |
| Architecture / data flow    | docs/architecture.md           |
| Progress & TODO             | docs/ROADMAP.md                |
| <project-specific>          | <path>                         |

## Commands

<!-- Named workflows (slash commands / scripts / make targets). See playbook A4. -->
- `/onboard` — environment self-check + tour
- `/test [keyword]` — run the suite
- `/deploy` — deploy with preflight checks
- `/recap` — restate current progress
- `/summary` — periodic state-of-the-project summary

## Definition of Done

<!-- Inline the short version; full version can live in its own doc. See playbook B1. -->
A change is done only when: tests pass (and UI builds if touched); docs that list jobs/tables/APIs/
commands are updated in the same change; the roadmap is ticked; the commit follows house style.
Run `<your docs-doctor command>` before wrapping up.

## Tech stack

<!-- Just enough for a session to orient: languages, frameworks, data stores, where it deploys. -->

## Local development

<!-- The exact commands to run the thing and the tests locally. Include any environment gotchas. -->

## Code map — "want to change X? touch these files"

<!-- THE highest-value section. For each subsystem, name the files and their one-line responsibility.
     This is what lets a session edit the right 3 files instead of flailing through the repo. -->
- `<path/>` — <responsibility>
- `<path/>` — <responsibility>

## Conventions (the decisions already made)

<!-- Naming, colors, layout idioms, commit style, API shapes. So the AI matches the house style
     instead of inventing a new one each session. Be specific. See playbook E. -->
- **Colors / semantics:** <domain convention + which framework defaults NOT to entangle>
- **Layout idiom(s):** <named reusable pattern(s)>
- **Commit messages:** <format + attribution trailer>
- **<other>:** <...>

## Known traps (gotchas that already bit us)

<!-- Each non-obvious footgun, written once, saves every future session from rediscovering it.
     See playbook A1/D4. -->
- <e.g., "Data source publishes EOD late — don't pull before <time> or you get empty results.">
- <e.g., "Don't redeploy during <window> — scheduled job <name> won't back-fill.">
- <e.g., "Never paste secrets into chat; read them on the server, don't print them.">

## Current state & hard truths

<!-- Pointer to memory / roadmap for the invisible facts: what was tried and failed, why rules
     exist, what's validated vs. unproven. See playbook A3/C4. -->
- <strategy/approach> — <validated? or "tried, failed, here's why">. See <memory link>.
```

---

## Notes on keeping it alive

- **The code map earns its keep most.** Invest there; it's the section that most changes a session's
  behavior.
- **Traps are append-only wisdom.** Every time something non-obvious bites you, add a line. That line
  is a gift to every future session.
- **Update the manual as part of finishing work**, not as a separate task — otherwise it rots. The
  Definition of Done (B1) should name the manual explicitly.
