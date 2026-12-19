---
name: work-the-desk
description: Review Kolvera desk health, triage authorised New Leads, inspect pending actions and propose relevant outreach.
metadata:
  last_verified: "2026-12-19"
  compatible_tools: "Kolvera MCP; inspect live capabilities"
---

# Work the Desk

Read [Operations contract](references/operations.md) before acting.

An activated Desk produces work every day: New Leads from discovery, auto-routed companies from the router, BD nudges in the Action Inbox. This skill is the loop that turns that output into pipeline — in one pass, most mornings under 15 minutes.

**Target time:** 10-15 minutes daily.
**Credit cost at 19 December 2026:** the loop itself is free. Optional extras are paid: AI triage 2 credits, company research 16, contacts 20 per verified email found. Confirm first.

## The shape of the loop

Since the auto-router shipped, discovery is hub-and-spoke: a master intake desk scrapes, the router files single-vertical matches onto the right Desk automatically, and what's left in the intake queue is the residue — ambiguous, unclassified, or genuinely new companies. The daily loop is therefore: **check what the router did → triage the residue → clear the Action Inbox → act on the hottest signal.**

## Step 0 — What happened overnight

→ `get_morning_brief` — the pipeline section includes an "N leads auto-routed to your desks overnight (…)" line when the router acted. That is your receipt: those companies are already filed, do not re-triage them.
→ If the user wants the audit trail, routed companies carry `method: "auto_router"` on the desk's company map.

## Step 1 — Desk health at a glance

→ `list_icp_profiles` — identify the live Desks (desk_activated).
→ `diagnose_desk` on any desk the user calls noisy — it reports the discovery queue AND the company map by sub-sector, with plain-English flags and fixes. If flags fire, offer the `icp-review` skill rather than fixing ad hoc.
→ `get_icp_readiness` if a desk seems inert (no leads at all) — checks the wiring, not the noise.

## Step 2 — Triage the New Leads residue

→ `list_new_leads` on the intake desk (and any vertical desk with a queue). Each lead carries company, role, location, employee_count, ai_sector, ai_subsector.
→ For each lead, one of four moves:
   - **Belongs on a vertical Desk** → `action_new_leads` with `add` on THAT desk's profile_id. Then `hide_leads` on the intake desk so it stops resurfacing there. Do not use dismiss for this: dismiss is global and kills the lead on the desk you just added it to.
   - **Genuine pool resident** (fits the selected intake market, no dedicated desk) → leave it. The pool is a monitor, not a to-do list.
   - **Wrong for this desk only** → `hide_leads`. Sibling desks keep the lead.
   - **Wrong for every desk** (assess this customer's industry, company type, size, geography and source quality) → `action_new_leads` with `dismiss`. This is global, so get the user's agreement.
→ Batch the calls: one add, one hide and one dismiss list per desk, not per-lead calls.
→ `dismiss_all_new_leads` takes no filters. It clears the whole queue except the keep list, on every desk. Never use it for a partial request.
→ For a deep queue, offer `triage_discovery_queue` (2 credits). It proposes drops and keeps with reasons and changes nothing.
→ Unclassified companies (ai_subsector null) resolve themselves as the background classifier catches up; do not research them just to triage.

## Step 3 — Clear the Action Inbox

→ `list_pending_actions` — review-gated drafts and nudges queued by automations (re-engagement, reference nudges, post-call).
Read each item and show recipients/content/effects. Use `approve_pending_action` only with explicit send authority covering that item; approval sends. An offer_approval item can email and text the candidate. Desk triage is not blanket sending authority. Dismiss only within authorised scope.
→ If the inbox is empty and the user wants re-engagement volume, offer `run_reengagement_sweep` (queues drafts for stale candidates — they land back in this inbox for review, nothing sends directly).

## Step 4 — Act on the hottest signal

→ `get_bd_brief` — the desk's BD nudges: which mapped companies are hiring your roles right now, with the angle.
→ Pick the top 1-3 and offer the concrete next move:
   - Candidate on the bench who fits the open role → the `rmp-campaign` skill (candidate-led outreach is the strongest opener).
   - No bench fit but strong signal → `find_company_contacts` for the buyer (20 credits per verified contact; confirm), then a campaign or a one-off approach.
   - Interesting but not now → `add_to_hot_list` so it is queued, not lost.

## Step 5 — Close the loop

One-line summary per desk: routed N / triaged N (added X, hidden Y, dismissed Z) / inbox cleared N / actioned [company]. Flag anything that needs a human call — a lead at a company with a live reply thread, a desk whose flags keep firing, a signal too good to sit on.

## Cadence

Daily: Steps 0, 2, 3 (minutes each). Step 4 whenever there is BD time. Step 1 weekly, or whenever a queue feels off — persistent noise means the desk definition needs the `icp-review` skill, not more triage.

## Known issues

→ Routed leads can linger on the intake desk's queue if they were added manually (the router clears its own; manual adds do not). `hide_leads` in Step 2 is the fix.
→ `action_new_leads` dismiss is global: the lead dies on every desk. Earlier versions of this skill said it was per desk. Use `hide_leads` unless the user wants the lead gone everywhere.
