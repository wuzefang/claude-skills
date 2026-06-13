# Definition of Done + Drift Guards

The DoD (playbook B1) and the automated guards that enforce its machine-checkable parts (B2).

## The Definition of Done

Copy this into the manual (or its own doc) and have every session self-check before wrapping up. The
point isn't ceremony — it's that **half-done work is invisible later**, and each invisible gap is a
small lie the next session trips over.

```markdown
## Definition of Done — self-check before finishing ANY change

A change counts as "done" only when ALL hold:

1. **Code + tests.** New/changed behavior has tests; the suite is green
   (`<test command>`). If the UI changed, it builds (`<build command>`).

2. **Docs follow the code (mechanical facts).** Added a scheduled job / data table /
   API route / command? The doc that lists those is updated in the SAME change.
   Run `<docs-doctor command>` — it must be green (or fix what it flags).

3. **Roadmap updated (judgment facts).** Finished a unit of work? Tick it in the
   roadmap, bump the milestone if warranted, adjust the TODO. A machine can't
   check this — it's on you.

4. **Commit cleanly.** Message in house style, with the attribution trailer.
```

### Why split items 2 and 3

Item 2 is **mechanical** — a script can verify it. Item 3 needs **judgment** — only a human/AI can say
whether the roadmap honestly reflects reality. Automate the first kind so vigilance is reserved for the
second.

## Drift guard: the "docs doctor"

A small script that diffs **reality against the docs** and flags mismatches. It catches the silent
drift where code grows a new job/table/route/command but the doc that lists them doesn't.

What it typically checks (adapt to your project):

- Every scheduled job registered in code appears in the schedule doc, and vice-versa.
- Every API route appears in the API doc.
- Every data table / model appears in the data-model doc.
- Every named command exists and is documented.

Shape of it (pseudocode — implement in your stack):

```python
# scripts/docs_doctor.py  — exits non-zero on drift; prints what's out of sync.
def main():
    problems = []
    problems += diff(jobs_registered_in_code(), jobs_listed_in_doc())
    problems += diff(routes_in_code(),          routes_in_doc())
    problems += diff(tables_in_code(),          tables_in_doc())
    for p in problems:
        print("DRIFT:", p)
    raise SystemExit(1 if problems else 0)
```

Run it at the end of every change (and expose it as a command, e.g. `/docs-check`, so the AI can run
it on request).

## Drift guard: pre-commit reminder hook

Wire the docs doctor into a git pre-commit hook — but make it **remind, not block**. A guard that
hard-blocks on a false positive just teaches people to `--no-verify` around it, killing the guard.
A reminder keeps the signal without the resentment.

`scripts/hooks/pre-commit`:

```sh
#!/bin/sh
# Remind on doc drift; never block the commit.
if command -v python >/dev/null 2>&1; then
  python scripts/docs_doctor.py || \
    echo "⚠️  docs drift detected (above). Commit allowed — please reconcile docs soon."
fi
exit 0   # always succeed: this is a reminder, not a gate
```

Enable it once per clone (the hooks path is not version-controlled by default):

```sh
git config core.hooksPath scripts/hooks
```

Put that one-time enable step in your `onboard` command so new clones get the guard automatically.

## Periodic self-audit (B3)

Drift also accumulates in ways a script can't see. A recurring "what changed / current state / where
did docs drift / what's next" pass catches the slow leaks. Make it a command (e.g. `/summary`) so it
actually happens rather than depending on someone remembering to do it.
