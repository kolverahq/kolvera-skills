---
name: candidate-submission
description: Review Kolvera client-job shortlists, candidate evidence and submission consent, then prepare reviewed submission emails and interview bookings and record outcomes.
metadata:
  last_verified: "2026-12-19"
  compatible_tools: "Kolvera MCP; inspect live capabilities"
---

# Kolvera shortlist and submission

Read [Operations contract](references/operations.md). Use [Audience-safe documents](references/documents.md) only when preparing material derived from this Kolvera shortlist. Sending and e-signing need separate explicit authority.

## Shortlist and evidence
Read `get_client_job`, approved role brief, `get_contact` and `list_client_job_shortlist`. Confirm exact company/job and contact identity; a candidate ID returned by shortlist tools may differ from contact_id; retain each correctly.
Assess all candidates against the same job-related criteria. Separate verified evidence, candidate statements, recruiter inference and unanswered questions. Screening notes remain private.
Add through `add_client_job_shortlist_candidate` only as authorised. This puts the person on the job's long list at New; nothing goes to the client. Update notes with `update_client_job_shortlist_notes`, preserving prior evidence; inspect history/events for duplicate submission or previous withdrawal.

## Consent and material
Confirm named employer/role, recipient/channel, exact CV/profile/material version, date, expiry/withdrawal scope and previous applications/representation. Generic interest or anonymous Float authority is not named submission consent. Recording consent is separate.
If e-sign is appropriate, use the agency's approved jurisdiction-specific template: `list_esign_templates`, `create_esign_document`, `preview_esign_document`. Verify signers, fields, linked records and exact document revision. `send_esign_document` requires expected_revision, review_hash and idempotency_key plus explicit send approval. Draft creation is not a send. Do not draft universal legal terms or substitute an unapproved master.
Read signed/current status with `get_esign_document`; delivery/open status alone is not acceptance.

## Submit and record
Send from Kolvera in this order:
1. `get_submission_readiness` says whether this person can go to this job, and why not. Fix the reason; do not work around it.
2. `prepare_candidate_submission` creates a private preparation. Nothing is sent.
3. `generate_client_submission_email_draft` can draft the email. Check every claim against the evidence.
4. `preview_submission_send` takes the subject, body, recipients, sending inbox, CV and profile PDF choices. It never sends.
5. `get_submission_send_review` shows the review card. Pass the selection from step 4 unchanged.
6. The user presses Send on the card. Call `confirm_submission_send` with review_hash only after the user approves those recipients and that email. The send moves the candidate to Submitted.

For a submission made outside Kolvera, use `update_client_job_shortlist_status` with status submitted, record_manually=true and occurred_at. Never mark submitted from intention alone.

Job stages, in order: new, applied, screening, shortlisted (long list, before sending), then submitted, client_interview, client_interview_2, offer_presented, accepted, placed. declined and withdrawn close the application; pass close_reason.
offer_presented needs offer_amount. It queues an offer approval card in the Action Inbox; approving that card can email and text the candidate. placed needs a real start_date. Backward corrections need correction_reason. Do not equate accepted with placed or invent financial values to satisfy gates.

## Interview and follow-through
Read the job/shortlist before preparation. Confirm stage, participants, timezone and existing meeting link. Prepare truthful candidate examples and a separate private interviewer scorecard.
To book through Kolvera, move the row to client_interview (or client_interview_2), then call `preview_interview_booking` with the returned automation_id, start time and timezone. Show `get_interview_booking_review`. Call `confirm_interview_booking` only after the user approves the time and recipients: it sends the client invite and a separate candidate invite.
Capture client and candidate feedback separately, unresolved decisions, next owner/date and evidence source. Update client-job shortlist stage rather than candidate_stage for client interview/offer/placement outcomes. Read back all changes and report pending external steps.
