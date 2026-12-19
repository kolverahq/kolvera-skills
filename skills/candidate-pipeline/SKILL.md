---
name: candidate-pipeline
description: Maintain Kolvera candidate stages, evidence-based screening notes and next actions; keep client-job outcomes separate.
metadata:
  last_verified: "2026-12-19"
  compatible_tools: "Kolvera MCP; inspect live capabilities"
---

# Candidate Pipeline

Read [Operations contract](references/operations.md) before acting.

Manage candidates through the recruitment pipeline in Kolvera. Update stages, grades, notes, and next actions from chat.

**Credit cost:** Free.

## Candidate stages

`candidate_stage` (set via `update_contact`) is validated against this vocab — an unknown value is rejected:

`role_defined` → `target_companies_mapped` → `candidates_sourced` → `shortlisted` → `connection_sent` → `accepted` → `first_message_sent` → `reply_received` → `qualified_in_chat` → `call_requested` → `call_booked` → `call_completed` → `active` → `nurture` → `closed_rejected`

**Client-job stages are separate.** `submitted`, `client_interview`, `client_interview_2`, `offer_presented`, `accepted` and `placed` are NOT `candidate_stage` values. They live on the client job: `list_client_jobs` shows counts per stage, and `get_today_candidate_pipeline` shows the user's own board. Do not try to set these as `candidate_stage` via `update_contact`.

## Screen and assess

For Kolvera-linked screening, read [Evidence-based screening](references/screening.md). Keep client-job shortlist and disclosure consent separate from candidate lifecycle.

## Update a candidate

→ `search_contacts` with the full name in double quotes to find the contact
→ `get_contact` for the full record
→ `update_contact` with any combination of:
  - `candidate_stage` — pipeline position
  - `candidate_grade` — A (top), B (solid), C (backup)
  - `candidate_notes` — screening notes, call summaries, observations
  - `salary_zone` — comp expectations
  - `notice_period` — availability timeline
  - `work_rights` — visa status, work authorisation
  - `candidate_next_action` — what to do next
  - `candidate_next_action_date` — when to do it (ISO date, e.g. "2026-06-15")

**Confirmed facts:** when the candidate has confirmed pay, availability or work conditions, record them with `record_candidate_pay`, `record_candidate_readiness` and `record_candidate_conditions`. Read the matching get tool first for expected_event_id. Never infer desired pay from current salary. Readiness confirmations expire after 30 days and conditions after 90.

**Important:** Three separate notes fields exist:
→ `notes` — general notes
→ `candidate_notes` — recruitment-specific notes
→ `prospect_notes` — sales/BD-specific notes

Do not mix them. Use `candidate_notes` for screening data, call summaries, and placement-related observations.

## Batch operations

→ `list_reverse_market_profile_candidates` — see everyone in an RMP pool
→ `list_icp_candidates` — see everyone in a desk's Talent Pool
→ `link_entity` with entity_type="candidate" — add to a desk (target_type="icp") or an RMP (target_type="reverse_market_profile"). Up to 200 IDs per call. A candidate belongs to one RMP at a time
→ `unlink_entity` — remove from a desk or RMP
→ `list_stale_candidates` — candidates with no recent touch

## Client-side tracking

→ `list_client_jobs` — shows client jobs with fee terms, status, shortlist counts per stage, and placement revenue
→ Filter by company or view all

## Common workflows

**After a screening call:**
→ Update `candidate_stage` to `active` or `nurture`
→ Set `candidate_grade`
→ Add call summary to `candidate_notes`
→ Set `candidate_next_action` and `candidate_next_action_date`, or `create_follow_up` for a dated task on the user's Follow-ups page

**Candidate has a competing process:**
→ Note the competing company and timeline in `candidate_notes`
→ Set `candidate_next_action_date` to the decision deadline
→ Flag urgency — speed may be critical

**Client-job outcomes:**

Use the client-job shortlist tools for submission, interview, offer and placement; see the candidate-submission workflow. Do not record transmission or financial outcomes from intention alone.

**Candidate placed:**
→ Move the client-job shortlist row to `placed` with a confirmed start_date (not a `candidate_stage`)
→ Update `candidate_notes` with start date, final comp, and any conditions
