# Prompt change log

Every change to the deployed prompt is recorded here with the evidence that caused it.
Entries marked "pre-test" were made from design analysis only. Entries marked with a test ID were
made because a real call failed.

## v1.0 (2026-12-08) - initial bilingual prompt, pre-test

Deployed to Bolna agent `9e55f31f-77ba-4876-9c61-e0424a085d90`.
`prompts/system_prompt_final.md` is the text that was submitted; the stored prompt was read back
with `get_agent` and compared by eye on 2026-12-08 (no automated diff was possible through the
connector). Re-verify before submission by exporting the prompt from the dashboard.

Design decisions made before any call:

| Area | Decision |
|---|---|
| Structure | Fixed priority ladder per turn: stop request, identity, existing loan, capture, disqualifier, side question, next question, finish |
| State | Silent ledger rebuilt each turn; `next_unanswered_question` is the lowest checkpoint not passed |
| Checkpoint 5 | One checkpoint with two parts (occupation, income mode); both must be clear |
| Cap amount | Requested amount kept separately; 75 lakh is the amount considered after acceptance |
| Speech recognition | Read-back required before a tenure disqualification; bare "haan" never answers an either/or question |
| Transfer | Includes "top up", "balance transfer", EMI reduction, and originals held by a lender |
| Handoff | Six-condition gate plus a final recap the customer must confirm |
| Language | One bilingual prompt that mirrors the customer; Devanagari for Hindi; numbers spoken as words |

Assumptions to cross-check against the assignment PDF (not yet supplied to this session):
partly-cash income is rejected; non-owner is rejected after clarification; occupation other than
salaried or self-employed is rejected after clarification.

## v1.1 (2026-12-08) - cross-check against the assignment PDF, pre-test

Applied to the live agent with `update_agent` (same agent id; no duplicate created) and read back with
`get_agent`. Made before any test call, so every recording is on v1.1.

| Change | Reason (PDF section) |
|---|---|
| Added RUNTIME VARIABLES section: company_name, agent_name, agent_gender, customer_name, language_to_speak, current_date/day/time, conversation_history, customer_utterance, additional_context_from_rag, each with a default when empty | Section 4 requires the prompt logic to account for these |
| Role line now says name, company and gender come from the variables, with defaults | Same |
| "Start in language_to_speak if given, but the customer's language always wins" | `language_to_speak` plus the need to switch mid-call |
| Turn step 6 and the handoff gate now say to go back and ask any checkpoint skipped because of a diversion | Section 5, Handoff Gates |
| Disqualification closing says "at this time" (Hindi: फ़िलहाल) | Section 3, Immediate Disqualification |

Decision not to change: the PDF's word "pre-approved" is not used in the pitch (see
`docs/assignment_analysis.md`).

Operational consequence: Bolna shows each `{{variable}}` as a test field. For test calls set
`customer_name`, `company_name`, `agent_name`, `agent_gender`, `language_to_speak`, and
`additional_context_from_rag` (value `None`).

## Platform findings recorded during deployment (not prompt changes)

- Bolna's public docs page still listed Maya 2 Native; the API rejected it as deprecated.
  Replaced with Sarvam `bulbul:v3`.
- Soniox rejected `language: multi`. Used `language: hi` with `language_hints: ["hi","en"]`.
- Default `call_terminate` is 90 seconds, which would cut a seven-question call short. Set to 480.
