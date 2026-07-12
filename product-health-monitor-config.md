# Product Health Monitor: Agent Configuration

This is the complete build spec for the agent. Everything needed to reproduce it lives in this repo: the architecture, the connection, the agent settings, the prompts, the governance rule, and the scheduled trigger. The verbatim prompt text is in [`prompts/`](prompts/). Sample output from a live run is in [`examples/`](examples/).

Shipped June 6, 2026. Built in Gumloop on PostHog's official MCP.

## Architecture: where each piece lives

The agent is split into three layers on purpose.

- **Instructions field** defines behavior: data integrity rules, the triage framework, thresholds, output standards. Short by design. See [`prompts/agent-instructions.md`](prompts/agent-instructions.md).
- **Skill ("Product Health Report")** carries the full procedure: every query, every step, the artifact spec. This is where the weight lives. See [`prompts/skill-product-health-report.md`](prompts/skill-product-health-report.md).
- **App Rules** are governance guardrails that block or tag tool calls in real time, before they reach PostHog. They are created by describing the constraint to the agent in chat, and Gumloop compiles it into enforcement logic. See the governance section below.

If the Instructions field looks lean, that is correct. A bloated Instructions field that repeats the whole procedure would fight with the Skill. Keeping behavior and procedure separate keeps both sharp, and it means the procedure can be revised without touching the behavioral contract.

## Connection: PostHog's official MCP

Connection of record: **https://mcp.posthog.com/mcp**, added under the agent's Apps > Custom tab and authorized via OAuth.

This matters. Gumloop also offers a built-in guMCP wrapper for PostHog (mcp.gumloop.com/posthog/mcp), but it is a management-only REST wrapper with no HogQL access. This agent's analysis depends on `execute-sql`, so the official MCP is the only viable connection. If you rebuild this and the SQL steps fail, check which connection you are on first.

## Agent settings

**Model.** Pick the strongest available model. The dashboard is generated HTML with inline SVG charts, so model quality directly drives whether the visuals come out clean or broken. This build ran on Claude Opus.

**Tool scope.** The agent is locked to the six tools the skill uses: `read-data-schema`, `query-trends`, `query-funnel`, `execute-sql`, `query-error-tracking-issues-list`, `query-error-tracking-issue-events`.

**Abilities lockdown.** The agent should only be able to do this one job:

| Ability | Setting | Why |
| --- | --- | --- |
| Tool Discovery | Off (or AUTO if Off is unavailable) | The task is scoped to PostHog. The agent has no reason to touch other connected apps. Verify in the Activity tab after a run that only PostHog tools were called. |
| Image Generation | Off | The dashboard is SVG drawn in code. It never needs a generated image. |
| Search Past Conversations | Off | Not needed for a query-and-build run. |
| Web Search / Web Fetch | Off | The data comes from PostHog. |
| Self-Updates / AI Skill Editing | Off | The output stays the same every run. |
| App Rules Creation | On | Needed to add the read-only guardrail below. |

## Agent name and description

Name:

```
Product Health Monitor
```

Description:

```
Connects to PostHog via MCP to run automated product health checks. Queries trends, funnels, acquisition channels, and errors, then builds an executive-quality interactive HTML dashboard with charts, anomaly detection, and error triage.
```

## Design decisions worth knowing about

These came out of live runs, not theory.

**One fixed analysis window, derived from the data.** The naive approach is a rolling 14-day window from today. On a project with ingestion lag or seeded data that stops, the trailing empty days fake a crash in every metric. So STEP 1 of the skill finds the most recent day with normal volume, calls it END, and anchors one 14-day window on it. Metrics, channels, funnel, and trend chart all use the same window, so their date ranges line up. On the first full run, the agent correctly detected that ingestion effectively ended June 4 and windowed May 22 to June 4 instead of reporting a fake collapse.

**Week-over-week is computed, not queried.** The skill pulls the daily series once and sums the two 7-day halves itself. One query, one window, no drift between the WoW numbers and the trend chart.

**Two different breakdown shapes.** `query-trends` takes the nested shape: `breakdownFilter = {"breakdowns": [{"property": "$referring_domain", "type": "event"}]}`. `query-funnel` takes the flat shape: `breakdownFilter = {"breakdown": "$browser", "breakdown_type": "event"}`. The wrong shape does not error. It silently returns no breakdown, which is worse. The skill hardcodes the correct shape at each step.

**Error tracking with a SQL fallback.** `query-error-tracking-issues-list` returns zero results on some projects. The skill falls back to querying `$exception` events directly, and pulls stack traces per error so the triage reason is grounded in the top application frame instead of guessed from the error name.

**Accuracy rules live in the skill, not in hope.** Two failure modes showed up in early runs and are now encoded. First, the executive summary is required to state each channel's real direction and magnitude, and is forbidden from calling a channel with yellow-or-worse status "flat." A 20 percent drop is not flat. Second, raw weekly event counts follow no funnel order, so when a lower-funnel metric crosses above an upper one (purchases above checkout starts because the upper step fell faster), the dashboard is required to name both numbers and explain the crossing rather than leave a reader confused.

**Triage framework attribution.** The RESOLVE / SUPPRESS / ROUTE buckets extend Sara Miteva's published analysis of 6,124 MCP-triaged errors (PostHog, May 2026). The dashboard footer credits it on every run.

## Governance: read-only guardrail

This agent should only read from PostHog. App Rules enforce that at the tool-call boundary. To add the rule, tell the agent in chat:

> Add an app rule for PostHog: block any tool call that writes, updates, deletes, or modifies data. This agent is read-only.

The wording targets writes specifically, so read-only SELECT queries still pass. Add it after the first clean run, then run the check once more to confirm the SELECT steps are not blocked.

## Trigger: running the check

Manual, in the agent chat:

```
Run a full product health check on my PostHog project. Build it as a self-contained interactive HTML dashboard with charts and a visual funnel.
```

Scheduled: open the agent's Triggers, add one, describe the schedule in plain English ("Every Monday at 9 AM"), and give it this prompt:

> Run the full product health check and build the dashboard as a self-contained interactive HTML artifact. Then email me at [your email] with the subject "Product Health: [status] for the week of [dates]". The body is a short plain-text executive summary: the overall status, the top three metrics with week-over-week change, the single most important error, and the three priority actions. End with a link to the dashboard artifact you just built. Do not paste the HTML into the email.

The email carries a summary plus a link rather than the dashboard itself, because email clients strip scripts and Gmail does not render inline SVG. The full artifact would not survive an inbox. To verify, fire the trigger manually and confirm a dated email lands with the summary and a working link.

## What a run produces

See [`examples/`](examples/) for screenshots of a full run: overall status banner, executive summary, key metrics with WoW and color status, 14-day SVG trend charts, acquisition channel bars, an SVG conversion funnel, error triage with the three buckets and a decision diagram, and three priority actions. Every number traces to a live PostHog query.

The screenshots show a seeded demo project, not production data from any company.
