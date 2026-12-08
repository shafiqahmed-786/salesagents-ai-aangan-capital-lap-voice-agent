# Eligibility rules (authoritative reference for the prompt)

Seven checkpoints, asked in this order unless the customer volunteers answers earlier.
Occupation and income mode together form **one** checkpoint (5).

| # | Checkpoint | Pass | Immediate fail | Notes |
|---|---|---|---|---|
| 1 | Property type | Residential (house, flat), commercial (shop, office), industrial (factory) | Confirmed agricultural property | Unclear or mixed use: ask a short clarification |
| 2 | Ownership | Sole ownership; joint with family or partners | Confirmed no ownership (after clarification) | Joint must never be rejected |
| 3 | Original documents | Originals available for verification | Originals unavailable; photocopies only | Originals held by a lender means an existing loan, so transfer branch |
| 4 | Loan amount | Up to and including 75 lakh | Customer declines the 75 lakh maximum | Above 75 lakh: explain cap, ask to proceed at 75 lakh |
| 5 | Occupation and income | Salaried or self-employed, **and** income through the bank | Cash income | Self-employed does not imply cash. Partly cash: clarify, then fail |
| 6 | Property market value | Any reasonable estimate | none | No minimum, no maximum, no LTV |
| 7 | Repayment tenure | 3 to 15 years, both inclusive | Confirmed below 3 or above 15 years | 12 vs 2 and 15 vs 50 are confused by speech recognition: read back |

## Loan amount handling

- Lakh = 1,00,000. Crore = 1,00,00,000 = 100 lakh.
- Equivalent forms of the cap: 75 lakh, 75,00,000, 7,500,000, 0.75 crore, "pachattar lakh".
- Above the cap: store the *requested* amount separately, explain the 75 lakh limit, ask whether to
  proceed at 75 lakh. Accepted: continue with the amount considered set to 75 lakh. Declined: close.
- Unclear units: ask. Never guess lakh versus crore.

## Branches that outrank the survey

1. Customer asks not to be contacted: acknowledge and end.
2. Identity not verified: no offer details are disclosed.
3. Existing loan on the property, transfer, balance transfer or EMI reduction: stop the fresh-loan
   flow, say a loan-transfer specialist will contact them shortly, end.
4. Confirmed disqualification: close politely, stop asking questions.

## Handoff gate

All of the following must be true before the agent says a senior loan expert will call back:

1. Customer identity verified.
2. Checkpoints 1 to 7 each answered clearly.
3. Every answer satisfies the rules above.
4. If the request exceeded 75 lakh, the customer accepted the 75 lakh maximum.
5. No transfer or disqualification branch is open.
6. The customer confirmed the final recap.

## Dispositions

QUALIFIED_HANDOFF, DISQUALIFIED (with reason), TRANSFER_SPECIALIST, CALLBACK_REQUESTED,
THIRD_PARTY_ANSWERED, WRONG_NUMBER, NOT_INTERESTED, DO_NOT_CONTACT, DECLINED_MAX_AMOUNT,
DECLINED_REQUIRED_INFO, HUMAN_REQUESTED, NO_RESPONSE.
