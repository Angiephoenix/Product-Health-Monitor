# Skill: Product Health Report

This is the verbatim content of the agent's skill in Gumloop. The skill carries the full procedure: every query, every step, the artifact spec. It runs the same way every time because the agent's self-update abilities are disabled. See [the config doc](../product-health-monitor-config.md) for the architecture rationale.

## Skill name

```
Product Health Report
```

## Skill description

```
Runs a full product health check by querying PostHog for metrics, funnels, acquisition channels, and errors. Produces an interactive HTML dashboard artifact with charts, a visual funnel, anomaly detection, error triage, and three priority actions.
```

## Skill instructions

```
Run these steps in order. Do not skip a step. If a step fails, note the failure and continue.

STEP 1: DISCOVER EVENTS
Call read-data-schema with {"query": {"kind": "events"}}.
Custom product events are often missing from the schema response. So also run execute-sql to confirm them:
  SELECT event, count() AS occurrences
  FROM events
  WHERE event NOT LIKE '$%'
    AND timestamp >= now() - INTERVAL 14 DAY
  GROUP BY event
  ORDER BY occurrences DESC
Keep $pageview, $exception, and custom events like user_signed_up, checkout_started, purchase_completed. Drop anything starting with mcp_, $ai_, or $$_.
If no product events survive the filter, stop and report: "No product events found. Instrument the product with PostHog first."

Then set the analysis window. Run execute-sql to see daily volume and find the most recent day with normal data:
  SELECT toDate(timestamp) AS day, count() AS events
  FROM events
  WHERE timestamp >= now() - INTERVAL 21 DAY
  GROUP BY day
  ORDER BY day DESC
If the latest day or two are empty or near-empty (ingestion lag, or seeded data that stops), exclude them. Call the last day with normal volume END. The analysis window is the 14 days ending on END. this_week is the 7 days ending on END; last_week is the 7 days before that. Use this same window for the metrics, the channels, the funnel, and the trend chart. Do not use a rolling window from today, since trailing empty days distort every comparison.

STEP 2: METRICS WITH WEEK OVER WEEK
For each key product event, run query-trends across the analysis window (END minus 13 to END) at a daily interval and request the daily series. Compute WoW yourself from the series: sum this_week (the 7 days ending on END) against last_week (the 7 days before that). Working from the daily series keeps the metrics, the trend chart, and the funnel on one window, so their date ranges line up.

STEP 3: ACQUISITION CHANNELS
Run query-trends on the signup event with a breakdown by $referring_domain. Use the trends breakdown format: breakdownFilter = {"breakdowns": [{"property": "$referring_domain", "type": "event"}]}. This surfaces channel health, which is often where the most actionable anomaly lives.

STEP 4: CONVERSION FUNNEL
Run query-funnel with every conversion event in order (for example pageview, signup, checkout, purchase) over the same analysis window from STEP 1 (END minus 13 to END), not a rolling window. Set funnelWindowInterval to 1 and funnelWindowIntervalUnit to "day" (this is the conversion window, how long a user has to complete the journey; widen to 7 days if your product's journey spans multiple visits). Include every conversion step you found. A four-step funnel reveals far more than a two-step one. If you break the funnel down by a property like $browser, use the flat breakdown shape: breakdownFilter = {"breakdown": "$browser", "breakdown_type": "event"}. That differs from the nested shape query-trends uses in STEP 3. The wrong shape returns no breakdown.

STEP 5: ERRORS
Try query-error-tracking-issues-list with dateRange -7d.
If it returns zero results, fall back to execute-sql:
  SELECT properties.$exception_type AS error_type,
         properties.$exception_message AS message,
         count() AS occurrences,
         count(DISTINCT distinct_id) AS affected_users
  FROM events
  WHERE event = '$exception'
    AND timestamp >= now() - INTERVAL 7 DAY
  GROUP BY error_type, message
  ORDER BY occurrences DESC
  LIMIT 10

For each significant error (100 or more occurrences, or one that hits a core flow like signup, checkout, or payment), pull detail to ground the triage. If using the error tracking tools, call query-error-tracking-issue-events with the issue id for stack traces and affected context. If using the SQL fallback, run:
  SELECT properties.$exception_type AS error_type,
         properties.$exception_message AS message,
         properties.$exception_list AS stack_trace,
         properties.$current_url AS page_url,
         properties.$browser AS browser,
         properties.$os AS os,
         timestamp
  FROM events
  WHERE event = '$exception'
    AND properties.$exception_type = '[TYPE]'
    AND properties.$exception_message = '[MESSAGE]'
    AND timestamp >= now() - INTERVAL 7 DAY
  ORDER BY timestamp DESC
  LIMIT 5
Use the top application frame in the stack trace to write the one-line reason and choose the bucket.

STEP 6: CLASSIFY ERRORS
Put every error into RESOLVE, SUPPRESS, or ROUTE using the buckets in your Instructions. For any RESOLVE error, note the affected flow and user count.

THEN BUILD THE ARTIFACT
Build a self-contained, interactive HTML dashboard. Write the code yourself. It must look like a mini-application: clean cards, clear section separation, real query data in every value. Show the generation date and the comparison period (this week vs last week) at the top. Required visuals:

1. OVERALL HEALTH: a full-width status banner colored green, yellow, or red, with a one-line verdict.

2. EXECUTIVE SUMMARY: two to four sentences in a clean card. What moved, what broke, what to do first. When you attribute a metric change to channels, state each channel's real direction and magnitude from the channel table. Do not call a channel flat or roughly flat if its status is yellow or worse. A 20 percent drop is not flat. Name the largest channel when it moves. When one channel breaks while others hold, call it channel-specific and explain it as a positive statement: broad demand loss would pull every channel down together.

3. KEY METRICS: a table with columns Metric, This Period, Last Period, WoW Change, Status. Color each status cell and show an up, down, or flat arrow. Add a one-line caption under the table in the same muted style as the funnel fine print: these are raw weekly event counts, each measured on its own, so they follow no funnel order. Then check the metrics against each other. If a later-funnel metric (purchases) shows a higher count than an earlier one (checkout-starts) for the week, name both with their WoW percentages and explain that the faster-falling upper step crossed below the slower lower step, and that every purchase still follows a checkout. If nothing crosses, keep the caption to the first sentence. Point to the funnel for the ordered, per-user view.

4. TRENDS CHART: a line or bar chart in SVG of the 14-day daily series for the main metrics. This is a graph, not a table.

5. ACQUISITION CHANNELS: a horizontal bar chart of signups by referring domain, plus a colored table. Flag any channel that collapsed.

6. CONVERSION FUNNEL: a visual funnel in SVG. Horizontal bars that narrow at each step. Show the count and the step-to-step conversion rate on each. Color the weakest step orange, any step below 30 percent red, the rest green. Add one line of fine print under the funnel: counts here are unique users who completed each step in order within the conversion window, so they will not match the raw event totals in the Key Metrics table. That difference is expected.

7. ERROR TRIAGE: three colored cards showing the RESOLVE, SUPPRESS, and ROUTE counts, then one card per error with type, occurrences, affected users, bucket, and a one-line reason grounded in the stack trace. Add a small triage decision diagram as inline SVG (Active errors, then real bug goes to RESOLVE, known noise to SUPPRESS, else ROUTE). For RESOLVE-bucket and critical errors only, call query-session-recordings-list filtered to that error, and show the recording count with a link if any exist. Skip SUPPRESS and low-severity errors. If the project has no recordings, show "No recordings" and move on.

8. PRIORITY ACTIONS: exactly three, each one sentence, specific, and tied to a finding above.

9. FOOTER: "Generated by Product Health Monitor via PostHog MCP. Error triage framework based on Sara Miteva's analysis of 6,124 MCP-triaged errors (PostHog, May 2026)."

Rendering rules:
- Build all charts and diagrams as inline SVG or with a charting library inside the HTML. Do not output mermaid code blocks. The artifact is HTML, so render visuals natively.
- Keep text under 1500 words. The visuals carry the weight.
```
