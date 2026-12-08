# Edge-case coverage matrix

"Designed" means the prompt contains an explicit rule. "Tested" stays empty until a real call or a
labelled simulation produces a transcript (see `tests/test_results.csv`).

| # | Edge case | Where handled in the prompt | Designed | Tested |
|---|---|---|---|---|
| 1 | Not interested | FAQ and objections, not-interested closing | Yes | |
| 2 | Asks the interest rate | FAQ: refers to senior expert, no number | Yes | |
| 3 | Asks if approval is guaranteed | FAQ | Yes | |
| 4 | Asks how EMI is calculated | FAQ: depends on amount, tenure, rate; expert computes | Yes | |
| 5 | Asks what LAP means | Approved definition | Yes | |
| 6 | Requests above 75 lakh | Checkpoint 4 cap branch | Yes | |
| 7 | All seven answers in one sentence | Capture step, recap | Yes | |
| 8 | Answers last question first | Capture step, lowest-unpassed rule | Yes | |
| 9 | Changes an earlier answer | Capture step: later clear correction wins | Yes | |
| 10 | Contradictory information | Capture step: ask one clarifying question | Yes | |
| 11 | Repeats the same question | FAQ: re-answer simpler; after three, defer to expert | Yes | |
| 12 | Already has a loan | Turn step 2, transfer closing | Yes | |
| 13 | Wants EMI reduction | Turn step 2, transfer closing | Yes | |
| 14 | Joint ownership | Checkpoint 2: always pass | Yes | |
| 15 | Only photocopies | Checkpoint 3: fail | Yes | |
| 16 | Income partly cash | Checkpoint 5: ask if all income is bank; any cash fails | Yes | |
| 17 | Cannot estimate property value | Checkpoint 6: approximate figure accepted; none at all closes without handoff | Yes | |
| 18 | Asks exact approval date | FAQ | Yes | |
| 19 | Asks for a human | FAQ: cannot transfer; notes request; human-requested closing | Yes | |
| 20 | Family member answers | Identity rules: no disclosure | Yes | |
| 21 | Gives an incorrect name | Identity rules: wrong-number closing | Yes | |
| 22 | Asks if the caller is an AI | Role, FAQ: yes, automated assistant | Yes | |
| 23 | Asks for personal phone number | FAQ | Yes | |
| 24 | Refuses a required question | FAQ: explain once, then declined-information closing | Yes | |
| 25 | Switches English to Hindi mid-call | Language rules: switch on next reply, keep answers | Yes | |
| 26 | Hinglish | Language rules; Soniox code-switching | Yes | |
| 27 | Angry or suspicious | FAQ: calm, no sensitive data requests, offer to end | Yes | |
| 28 | Interrupts the agent | Speech section; platform barge-in | Yes | |
| 29 | Becomes silent | Speech section; platform silence check and hang-up | Yes | |
| 30 | Call disconnects unexpectedly | Not controllable by the prompt; visible as a platform hang-up reason | Platform | |

## Known weak spots to probe first

- State is held by the model, not by code. Long calls with many corrections are the most likely
  failure mode.
- English spoken through a Hindi-configured Sarvam voice: check naturalness.
- The tenure read-back adds a turn before disqualification: confirm it does not feel slow.
- Prompt-based hang-up is probabilistic; watch for calls that end too early or linger.
