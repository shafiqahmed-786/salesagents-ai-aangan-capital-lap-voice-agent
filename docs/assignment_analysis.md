# Assignment analysis

## Source material

This analysis is based on the master execution brief supplied with the assignment.
**Open item:** the original assignment PDF
(`prompt-engineer-voice-agent-design-aangan-capital-lap.pdf`) had not been supplied to the
engineering session when this document was written. Every rule below must be cross-checked against
the PDF before final submission. Any difference is recorded in `prompts/prompt_change_log.md`.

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
