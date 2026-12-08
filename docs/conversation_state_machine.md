# Conversation state machine

## Ledger fields

`customer_verified`, `customer_busy`, `callback_requested`, `preferred_callback_date`,
`preferred_callback_time`, `current_property_loan_status`, `property_type`, `ownership_status`,
`original_documents_available`, `requested_loan_amount_inr`, `loan_amount_cap_accepted`,
`occupation_type`, `income_mode`, `property_market_value_inr`, `requested_tenure_years`,
`qualification_status`, `disqualification_reason`, `next_unanswered_question`,
`collected_fields`, `language_used`.

Each checkpoint field is one of: `unanswered`, `unclear`, `pass`, `fail`.
`next_unanswered_question` is always the lowest-numbered checkpoint that is not `pass`.

## Per-turn priority ladder

```
0  Customer asks to stop contact            -> acknowledge, end            (DO_NOT_CONTACT)
1  Identity not verified                    -> identity / busy / third party / wrong number
2  Existing loan or EMI-reduction intent    -> specialist closing          (TRANSFER_SPECIALIST)
3  Capture everything in the utterance      -> multi-capture, apply corrections
4  Confirmed disqualifier                   -> disqualification closing    (DISQUALIFIED)
5  Side question or objection               -> answer from approved facts, then return
6  Ask the lowest checkpoint not passed     -> one clear question
7  All seven pass                           -> recap -> confirm -> handoff gate -> closing
```

## Out-of-order capture

Example: "Mujhe 50 lakh chahiye, property residential hai aur mere paas original documents bhi hain."
captures checkpoints 4, 1 and 3 in one turn. The next question is checkpoint 2, then 5, 6, 7.
Checkpoints 1, 3 and 4 are never asked again.

## Recovery

After any interruption, FAQ or objection the agent answers in one or two sentences and asks the same
checkpoint it was about to ask. It never returns to the greeting.

## Speech-recognition safeguards

- Bare "haan" or "yes" answers only the immediately preceding yes/no question, never an either/or one.
- Cash versus bank, numbers, lakh versus crore, and negations are never guessed.
- A self-correction replaces the earlier value ("50 lakh, no sorry, 15 lakh" is 15 lakh).
- A disqualification based on a tenure number is read back once before it is applied.
