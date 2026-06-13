# Deploy Runbook Template

A skeleton for the deploy runbook (playbook D4). Shipping is where tacit knowledge hides and bites —
write the steps down, but especially write down the **footguns**: the timing windows that silently
drop work and the secrets rules that must never be violated.

Fill in, drop into your docs, and link it from the manual's navigation table.

---

```markdown
# Deploy Runbook — <Product Name>

## Environment
<!-- Where it runs, how you reach it, how code gets there. Note if the server is NOT a git
     checkout (e.g., you ship a tarball) — that changes everything downstream. -->
- Target: <host / service / URL>
- Access: <SSH key path / credential location — NOT the secret itself>
- Transport: <git push? tarball + copy? CI pipeline?>

## Secrets — read on the server, never in chat
<!-- State this as a hard rule. Every session inherits it from here. -->
- **Never paste passwords, API keys, or root credentials into the conversation.**
- Secrets live at `<server path, e.g. /path/.env>`. To use one, read it on the server; don't print it.
- <login/credentials location for ops>.

## Timing windows to AVOID
<!-- THE most easily-forgotten footgun. If a scheduled job fires at a set time and the scheduler
     does NOT back-fill missed runs, redeploying across that window silently drops that day's run.
     List every such window. See playbook D4. -->
- Don't redeploy during `<window>` — job `<name>` fires then and won't back-fill; you'd lose that run.
- Don't redeploy during `<window>` — <reason>.
- Safe windows: <when it's fine to ship>.

## Deploy steps
<!-- The exact, copy-pasteable sequence. No "and then deploy" hand-waving. -->
1. Build:    `<build command>`
2. Transfer: `<copy/push command>`
3. Restart:  `<restart command>`
4. <any migration / cache-bust step>

## Verify it actually worked
<!-- The one (or few) command(s) that PROVE the deploy succeeded. A deploy isn't done until verified. -->
- `<health-check command>` → expect `<expected output>`
- <smoke check of the thing you just changed>

## Rollback
<!-- How to get back to the last good state if verification fails. -->
- <rollback steps>
```

---

## Why the footgun sections matter most

Anyone can write "build, copy, restart." The parts that actually save you are:

- **Timing windows** — the failure is *silent*. Nothing errors; a scheduled run just never happens,
  and you find out when the data is missing. The only defense is writing the windows down so no
  session redeploys into one.
- **Secrets discipline** — the rule "read on the server, never print" has to live somewhere every
  session reads, because the helpful default is to fetch and show. State it here and in the manual.
- **Verification** — "it deployed" and "it works" are different claims. The runbook should make the
  second one a required, explicit step, not an assumption.
