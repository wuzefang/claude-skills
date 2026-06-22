---
name: xquik-product-signal-research
description: >-
  Use when a product, growth, research, or go-to-market team wants disciplined,
  source-checked public X research with Xquik for audience discovery, topic
  monitoring, campaign review, competitor observation, or evidence-backed product
  decisions. Use only for authorized public data and read-only analysis unless
  the user explicitly asks for a documented write workflow. Skip private account
  access, data behind login, credentials, cookie handling, unsupported endpoints,
  pricing claims, capacity claims, or implementation details not present in public
  Xquik docs.
---

# Xquik Product Signal Research

Use this skill to turn public X activity into product evidence without inflating
claims or crossing data boundaries.

## Source Truth

Check public sources before suggesting commands, install steps, or integration
surfaces:

- API overview: `https://docs.xquik.com/api-reference/overview`
- OpenAPI schema: `https://xquik.com/openapi.json`
- MCP overview: `https://docs.xquik.com/mcp/overview`
- Package and source: `https://github.com/Xquik-dev/x-twitter-scraper`
- Validated package snippet: `npm install x-twitter-scraper@0.3.3`

If a requested tool, endpoint, field, limit, or workflow is not documented in
those sources, state the boundary and offer the closest documented path.

## Guardrails

- Work only with authorized public X data.
- Keep workflows read-only by default.
- Do not ask for cookies, session exports, private account data, or secrets.
- Do not describe implementation details, source names, costs, or capacity.
- Do not claim completeness, freshness, ranking quality, or business impact
  without source-backed evidence.
- Keep write or automation requests separate and verify public docs first.

## Workflow

1. Define the decision.
   Write the product, audience, competitor, campaign, or content decision the
   research must inform.

2. Define the public signal.
   Name the public profiles, keywords, posts, trends, or time window. Reject
   vague "scrape everything" requests and narrow them to useful questions.

3. Pick the documented surface.
   Use REST or OpenAPI for repeatable integrations, the SDK package for code
   examples, MCP for agent workflows, and webhooks only when event delivery is
   part of the documented path.

4. Plan the extraction.
   Specify inputs, expected fields, pagination, filters, and a small validation
   sample. Keep unsupported fields out of the plan.

5. Normalize evidence.
   Convert raw results into decision-ready notes: observed pattern, source item,
   timestamp or retrieval window, uncertainty, and next action.

6. Report boundaries.
   Separate facts from interpretation. Include missing data, sampling limits,
   and any request that stayed outside documented Xquik support.

## Useful Outputs

Prefer concise artifacts:

- Research brief with question, source, method, observations, and decision.
- Competitor or topic matrix with evidence links and uncertainty.
- Campaign review with public engagement observations and next experiments.
- Integration note with documented endpoint or SDK path and validation steps.

Avoid marketing copy, unsupported rankings, broad market claims, or private-data
instructions.
