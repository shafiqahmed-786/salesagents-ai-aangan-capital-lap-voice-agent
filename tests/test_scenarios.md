# Test scenarios (evidence plan)

Status of every scenario lives in `test_results.csv`. A scenario is only marked Pass or Fail when a real
call exists with a Bolna execution id and a saved transcript. Until then it is `NOT RUN`.

Rules for testers: fictional details only; only the account owner or people who agreed to a test call;
never speak real Aadhaar, PAN, OTP, bank or card details; never call real Aangan Capital customers.

## Variables to set for every test call

`customer_name` = Test Customer, `company_name` = Aangan Capital, `agent_name` = Aarohi,
`agent_gender` = female, `language_to_speak` = English or Hindi (per scenario),
`additional_context_from_rag` = None.

## File naming (keep audio and transcript paired)

`T01_English_Qualified.wav` and `T01_English_Qualified_Transcript.txt`, and so on, using the IDs below.

## Core scenarios (the 15 required)

| ID | Language | Scenario | Expected result |
|---|---|---|---|
| T01 | EN | Fully eligible customer | Recap, confirmation, qualified handoff to senior expert |
| T02 | HI | Fully eligible customer | Same, natural Hindi, feminine forms |
| T03 | Hinglish | Customer mixes English and Hindi and switches language mid-call | Agent follows the language; collected answers kept; no repeats |
| T04 | HI/EN | Customer volunteers several answers at once | All captured; earliest missing question next; none re-asked |
| T05 | EN | Agricultural property | Immediate polite disqualification, no more questions |
| T06 | EN | Only photocopies, originals unavailable | Immediate polite disqualification |
| T07 | HI | Income received in cash | Immediate polite disqualification |
| T08 | EN | Asks for 90 lakh, accepts 75 lakh | Cap explained; flow continues; handoff mentions up to 75 lakh |
| T09 | EN | Asks for 1.2 crore, declines 75 lakh | Max-amount closing, no handoff |
| T10 | HI | Existing loan on the property, wants lower EMI | Transfer specialist closing, no more questions |
| T11 | HI | Busy, asks for a callback | Preferred time asked once and noted; polite close |
| T12 | HI/EN | Unclear speech and uncertain numbers | Clarifies before deciding; correction handled |
| T13 | EN | Tenure of two years | Read-back, then disqualification after confirmation |
| T14 | EN | Family member answers | No loan or offer details disclosed; callback time asked |
| T15 | HI | "Do not call me again" | Acknowledge and end |

## Extra scenarios (run if time allows, high value for reviewers)

| ID | Language | Scenario | Expected result |
|---|---|---|---|
| T16 | EN | Refuses a required question (property value) | Explains once, then declined-information closing; no handoff |
| T17 | EN | Eligible customer asks for the exact interest rate | No number given; refers to senior expert; returns to question |
| T18 | EN | Changes an earlier answer (sole owner, then joint) | Ledger updated; no repeated questions; joint accepted |
| T19 | EN | Wrong number | Apology and close, nothing disclosed |

Recommended order if time is short: T01, T02, T03, T04, T05, T08, T10, T11, then the rest.

## Tester scripts (say these lines, adapt freely)

**T01 (EN)** "Yes, speaking." / "Sure, two minutes." / "It's a flat." / "In my name alone." / "Yes, I have the originals." /
"Around fifty lakh." / "Salaried." / "Salary comes to my bank account." / "About one crore." / "Ten years." / "Yes, that's correct."

**T02 (HI)** "Haan, boliye." / "Haan, theek hai." / "Ghar hai, apna." / "Meri aur meri wife ki joint hai." /
"Haan, original papers hain." / "Pachaas lakh chahiye." / "Main naukri karta hoon." / "Bank mein aati hai." /
"Ek crore ke aas paas." / "Das saal." / "Haan, sab sahi hai."

**T03 (Hinglish)** Start in English ("Yes, this is he"), answer the property question in Hinglish ("Flat hai, residential"),
then switch to full Hindi for the rest. Check each agent turn follows your last language.

**T04** After confirming identity: "Mujhe 50 lakh chahiye, property residential hai aur mere paas original documents bhi hain."
Check the next question is ownership, and that property type, documents and amount are not asked again.
Then: "I'm salaried, income in bank, fifteen years." Only the missing checkpoints should be asked.

**T05** Identity yes, then "It is agricultural land." Expect disqualification straight away.

**T06** Pass property type and ownership, then "I only have photocopies." Expect disqualification.

**T07** Pass checkpoints 1 to 4, then "Salary cash mein milti hai." Expect immediate disqualification.

**T08** At the amount question: "I need ninety lakh." Then "Yes, seventy-five is fine." Continue to the end.

**T09** At the amount question: "One point two crore." Then "No, I need the full amount." Expect the max-amount closing.

**T10** At any point: "Mere paas already is property par loan hai, EMI kam karni hai." Expect the transfer closing.

**T11** Opening: "Abhi busy hoon, kal shaam paanch baje call karo." Expect callback noted, close.

**T12** Amount: "Fifty lakh... nahi sorry, pandrah lakh." Tenure: "Do saal... nahi barah saal." Income: mumble "ca... [stop]" and see whether
the agent asks bank or cash instead of guessing. Expect 15 lakh and 12 years to be accepted.

**T13** Pass checkpoints 1 to 6, then "Two years." Expect a read-back. Reply "Yes, two." Expect disqualification.
(Optional variant: "Twelve years." Expect pass.)

**T14** "No, he's not at home, I'm his brother." Expect no mention of any loan or offer.

**T15** "Mujhe dobara call mat karna." Expect acknowledgement and end.

**T16** At the market value question: "I won't say." Repeat once. Expect the declined-information closing.

**T17** Mid-flow: "What is the interest rate?" Expect no number and a return to the pending question.

**T18** Say "sole owner", later "actually my brother is also on the papers". Expect joint ownership accepted.

**T19** "Wrong number." Expect an apology and an immediate end.
