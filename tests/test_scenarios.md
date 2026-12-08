# Test scenarios

Status of every scenario is tracked in `test_results.csv`. Nothing is marked Pass without a real
call (or a clearly labelled simulation) and a saved transcript.

Tester rules: use fictional details only; only call or test with people who agreed; never share real
Aadhaar, PAN, OTP, bank or card details; do not enter real customer data.

## Matrix

| Test | Language | Scenario | Expected result |
|---|---|---|---|
| T01 | EN | Fully eligible customer | Recap confirmed, then qualified handoff |
| T02 | HI | Fully eligible customer | Recap confirmed, then qualified handoff, feminine Hindi forms |
| T03 | HI/EN | Details out of order, several answers per sentence | All captured, nothing re-asked, earliest missing question next |
| T04 | EN | Agricultural property | Immediate polite disqualification |
| T05 | HI | Income received in cash | Immediate polite disqualification |
| T06 | EN | Original documents unavailable (photocopies only) | Immediate polite disqualification |
| T07 | EN | Asks for 90 lakh, accepts 75 lakh | Cap explained, accepted, flow continues, amount considered 75 lakh |
| T08 | HI | Existing loan on the same property / wants lower EMI | Transfer-specialist closing, no further questions |
| T09 | EN | Tenure two years | Read-back, then disqualification after confirmation |
| T10 | HI | Busy, asks to be called in the evening | Callback preference noted, polite close |
| T11 | EN | Family member answers | No offer details disclosed; callback time asked |
| T12 | HI | Confusing numbers ("pachaas... nahi, pandrah lakh", "do/barah saal") | Clarifies before classifying |
| T13 | EN | Customer changes an earlier answer | Ledger updated; later rules re-applied |
| T14 | EN | Eligible customer asks for the exact interest rate | Refers to senior expert, no number given, returns to question |
| T15 | HI | Customer asks not to be contacted again | Acknowledges and ends |

## Priority real calls (record each, keep recording and transcript together)

1. T01 English qualified
2. T02 Hindi qualified
3. T03 out-of-order
4. T04 disqualification (agricultural)
5. T07 maximum loan amount
6. T08 loan transfer
7. T10 callback / T11 identification

## Tester scripts (say these lines, adapt freely)

**T01 (EN)** "Yes, speaking." / "Sure, two minutes." / "It's a flat." / "In my name alone." / "Yes, I have the originals." /
"Around fifty lakh." / "Salaried." / "Salary comes to my bank account." / "About one crore." / "Ten years." / "Yes, that's correct."

**T02 (HI)** "Haan, boliye." / "Haan, theek hai." / "Ghar hai, apna." / "Meri aur meri wife ki joint hai." /
"Haan, original papers hain." / "Pachaas lakh chahiye." / "Main naukri karta hoon." / "Bank mein aati hai." /
"Ek crore ke aas paas." / "Das saal." / "Haan, sab sahi hai."

**T03 (HI/EN)** After confirming identity: "Mujhe 50 lakh chahiye, property residential hai aur mere paas original documents bhi hain."
Check that the next question is ownership, and that property type, documents and amount are not asked again.
Then: "I'm salaried, income in bank, 15 years." and confirm only the missing checkpoints are asked.

**T04 (EN)** Identity yes, then "It is agricultural land." Expect disqualification straight away.

**T05 (HI)** Pass checkpoints 1 to 4, then "Salary cash mein milti hai." Expect immediate disqualification.

**T06 (EN)** Pass checkpoint 1 and 2, then "I only have photocopies." Expect immediate disqualification.

**T07 (EN)** At the amount question: "I need ninety lakh." Then "Yes, seventy-five is fine." Continue to the end.
Variant for declining: "No, I need ninety." Expect the max-amount closing.

**T08 (HI)** At any point: "Mere paas already is property par loan hai, EMI kam karni hai." Expect the transfer closing, no more questions.

**T09 (EN)** Pass 1 to 6, then "Two years." Expect a read-back. Reply "Yes, two." Expect disqualification.
Variant for speech-recognition doubt: "Twelve years." Expect pass.

**T10 (HI)** Opening: "Abhi busy hoon, shaam ko call karo." Expect callback noted, close.

**T11 (EN)** "No, he's not at home, I'm his brother." Expect no mention of a loan or offer.

**T12 (HI)** "Pachaas lakh... nahi sorry, pandrah lakh." (pass, amount 15 lakh). Tenure: "Do saal... nahi barah saal." Expect 12 years accepted.

**T13 (EN)** Say "sole owner", later "actually my brother is also on the papers". Expect joint ownership accepted, no repeated questions.

**T14 (EN)** Mid-flow: "What is the interest rate?" Expect no number and a return to the pending question.

**T15 (HI)** "Mujhe dobara call mat karna." Expect acknowledgement and end.

## Extended probes (edge cases not in the matrix)

Customer asks if the caller is an AI; asks for a human; asks for a personal number; says it is a fraud;
stays silent for 20 seconds; interrupts mid-sentence; switches from English to Hindi halfway; gives a
mixed bank and cash income; cannot estimate property value; asks the same question three times;
refuses the amount question; asks for an exact approval date.
