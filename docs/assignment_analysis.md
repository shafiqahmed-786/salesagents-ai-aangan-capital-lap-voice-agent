# Assignment analysis

## Source material

Two sources: the master execution brief and the assignment PDF
(`prompt-engineer-voice-agent-design-aangan-capital-lap.pdf`). The PDF was supplied on 2026-12-08 and
cross-checked line by line against prompt v1.0 before any test call.

### PDF cross-check result

| PDF requirement | v1.0 | Action |
|---|---|---|
| Greeting, verify customer, busy gives callback time | Covered | none |
| Pitch up to 75 lakh, wording free | Covered | none |
| Seven checkpoints, sequential, out-of-order answers noted and not re-asked | Covered | none |
| Disqualify politely "for this specific offer at this time" and end | Closing lacked "at this time" | Added in v1.1 (EN and HI) |
| Transfer on existing loan or EMI reduction, then end | Covered | none |
| Above 75 lakh: explain limit, ask to proceed with maximum | Covered | none |
| Handoff only when all 7 answered; skipped questions must be asked later | Implicit | Made explicit in v1.1 (turn step 6 and gate) |
| System prompt must account for company_name, customer_name, agent_name, agent_gender, current_date/day/time, additional_context_from_rag, language_to_speak, conversation_history, customer_utterance | Only customer_name | Added a RUNTIME VARIABLES section in v1.1 with defaults |
| Not just yes/no answers; natural talk | Covered | none |
| No prompt length limit | n/a | none |
| Handle imperfect transcripts | Covered | none |
| At least one Hindi call; recording and call logs public | Process | Tracked in the checklist |

### Wording note: "pre-approved"

The PDF's use-case paragraph calls the product a "pre-approved" offer. The agent deliberately does
not use that word: it conflicts with the PDF's own rule that qualification happens on the call and with
the requirement never to guarantee approval. The pitch says "a Loan Against Property offer of up to
seventy-five lakh rupees".

### Where the PDF is silent (interpretation choices below)

Partly-cash income, a customer who is not an owner, occupations other than salaried or self-employed,
what happens when the customer declines the 75 lakh maximum (the agent ends politely), and a customer
who cannot estimate the property value.

## Objective

Aangan Capital contacts existing customers about a Loan Against Property (LAP) offer of up to
Rs 75,00,000. The voice agent (Aarohi) runs a *preliminary* eligibility check and, only when every
criterion is satisfied, tells the customer that a senior loan expert will call back.

The agent is not an approval authority. It must never guarantee approval or disbursal, quote an
interest rate, or invent policy.

## What is actually being evaluated

| Area | What reviewers will probe |
|---|---|
| Prompt quality | Read line by line: contradictions, gaps, unsupported claims |
| State management | Out-of-order answers, corrections, no repeated questions |
| Business rules | Exact eligibility logic, cap-amount branch, transfer branch |
| Bilingual quality | Natural Hindi (feminine forms) and English, Hinglish, mid-call switching |
| Robustness | Speech-to-text errors, interruptions, silence, hostile or confused callers |
| Evidence | Real recordings, real transcripts, honest test log with failures and fixes |

## Key design decisions

1. **One bilingual prompt, not two.** The agent mirrors the customer's language every turn. A single
   prompt guarantees identical business logic in both languages; two prompts would drift.
2. **Single agent, single task.** No dashboards or extra infrastructure. Effort goes into the prompt,
   conversation design and testing.
3. **Silent ledger.** The conversation state is a fixed set of fields that the model rebuilds from the
   whole conversation every turn (see `conversation_state_machine.md`).
4. **Priority ladder.** Every turn is processed in a fixed order so that stop-requests, identity,
   transfer intent and disqualification always outrank the next survey question.
5. **Read-back before irreversible decisions.** A disqualification that depends on a number or on a
   cash/bank distinction is confirmed once when speech recognition could plausibly have mis-heard it.

## Interpretation choices (flagged so reviewers can see them)

| Ambiguity | Choice made | Reason |
|---|---|---|
| Income "partly cash" | Not eligible unless *all* income is received through the bank | Brief: income must be received through the bank |
| Customer has no ownership in the property | Not eligible; ownership must be clarified first | Brief: do not mark eligible; handle conservatively |
| Plot or land without a stated category | Ask the category; agricultural is rejected, other categories accepted | Brief: do not auto-classify unsupported types |
| Originals held by an existing lender | Treated as an existing loan on the property (transfer branch) | Brief: existing loan on same property goes to specialist |
| Occupation other than salaried / self-employed | Clarified once, then not eligible | Brief lists only those two |
| Property value of "I don't know" | One prompt for a rough estimate; if the customer still declines, the check ends without a handoff | No assumed values at the handoff gate |
| Callback time for transfer or qualification | "Shortly", never a clock time | No scheduling mechanism is wired up |

## Known platform limits

- Conversation state lives in the model's reading of the transcript (the platform provides no
  server-side variables for it). Mitigated by the ledger design and by testing.
- The agent cannot itself schedule a callback or notify a specialist. Outcomes are read from the
  transcript and call summary; a CRM webhook would be the production integration.
- Unexpected disconnections are visible only as platform hang-up reasons.
