---
name: morning-briefing
description: Read Kolvera's daily brief, review supported meeting and follow-up evidence, and prioritise the day.
metadata:
  last_verified: "2026-12-19"
  compatible_tools: "Kolvera MCP; inspect live capabilities"
---

# Morning Briefing

Read [Operations contract](references/operations.md) before acting.

A scannable daily digest. Everything the user needs to know before the day starts.

**Credit cost:** Free.

## Fastest path — `get_morning_brief`

Lead with the purpose-built tool. `get_morning_brief` returns today's prioritised digest in one call: calendar, the replies and people that need a response, pipeline movement, campaign flags and tracked desks. It composes the brief if today's does not exist yet. Use `refresh_morning_brief` only when the user wants a mid-day rebuild.

`get_today` is the quick card: follow-ups due, drafts waiting for review, the candidate board, and whether the brief is ready.

Use this first. The manual tools below are a fallback or supplement — pull them only to fill a gap the brief doesn't cover (e.g. deeper campaign-health drill-down or a specific calendar the brief didn't surface).

## What to pull (manual fallback / supplement)

### 1. Today's calendar
→ Use the calendar tool (if connected) to pull today's events
→ Deduplicate across calendars
→ Flag any meetings that need prep (new prospect, candidate call)

### 2. Campaign activity (last 24 hours)
→ `list_campaigns` — filter for active campaigns
`get_campaign_stats` gives lifetime totals. For replies since yesterday use supported timestamped activity or a validated prior snapshot; otherwise label period coverage unavailable.
→ Flag any replies that need immediate response
→ Flag any bounce spikes or health issues (run the campaign-health checks)

### 3. Pipeline activity
→ `search_pipeline_jobs` — any new jobs posted matching the ICP since yesterday?
→ Flag high-priority new listings (exact role match, high-intent company)

### 4. Follow-ups due today
→ `list_follow_ups` — open tasks grouped as overdue, today, tomorrow and later
→ To work through them, follow `get_guide` (name="work-my-follow-ups"). Use `update_follow_up` for one task, or `bulk_update_follow_ups` for up to 25 after the user confirms the rows
→ `create_follow_up` adds a new one
→ `list_meetings` — any meetings with follow-up tasks due
→ Flag overdue follow-ups from previous days

### 5. Upcoming deadlines
→ Candidates with competing processes or notice period deadlines
→ Campaign enrolments completing their sequence (last step sent)
→ Scrape configs due for a re-run

## Output format

Keep it short and scannable. Structure as:

**Today's Meetings** (count)
→ [Time] — [Meeting] with [Who]

**Replies Needing Action** (count)
→ [Contact] at [Company] replied to [Campaign] — [summary]

**Follow-ups Due** (count)
→ [Contact] — [Action needed]

**Pipeline Alerts** (count)
→ [New job] at [Company] — [relevance]

**Campaign Health**
→ All green / [Specific issues]

**Priority Actions** (top 3)
→ 1. [Most urgent thing]
→ 2. [Second most urgent]
→ 3. [Third]
