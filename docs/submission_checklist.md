# Submission checklist

Deadline: **Friday 11 December 2026, 11:59 PM IST.** Target finish: 6 PM IST.
Use the form from the hiring email (https://forms.gle/mCAarVeUehsbUYDp8), not the instructions in the PDF.

## Status (as of 2026-12-08, late evening)

| Item | Status |
|---|---|
| Agent deployed on Bolna | Done, id `9e55f31f-77ba-4876-9c61-e0424a085d90` |
| Assignment PDF cross-check | Done; prompt updated to v1.1 (pre-test) |
| Final system prompt on the live agent | v1.1, read back and verified |
| Repository with staged commit history | Done locally; **not yet pushed to GitHub** |
| Real calls, recordings, transcripts | **0 of 15 core scenarios run.** Needs the account owner to place calls |
| Prompt iteration from failed calls | Pending call results |
| Google Drive folder, "Anyone with the link, Viewer" | Folder tree prepared locally; Drive connector available but not connected; sharing must be set in Drive |
| Public GitHub repository, history intact | Pending push by the account owner |
| Google Form submitted | Pending |

## Final audit

- [ ] Agent deployed and prompt on platform equals `prompts/system_prompt_final.md`
- [ ] Identity check works; no offer disclosed to a third party
- [ ] Hindi voice sounds natural; English voice sounds natural
- [ ] All seven checkpoints enforced; out-of-order answers captured; no repeated questions
- [ ] Agricultural, cash, no-originals, tenure out of range all disqualify
- [ ] Joint ownership accepted; salaried and self-employed accepted; no value threshold invented
- [ ] 90 lakh request uses the cap branch; existing loan and EMI reduction go to the specialist
- [ ] Interest-rate, guarantee and EMI questions produce no invented facts
- [ ] No handoff with incomplete answers
- [ ] At least one real Hindi call; transcripts match recordings
- [ ] README results section filled from real evidence only
- [ ] Repository public, opens in a private browser window, no secrets
- [ ] Drive link opens in a private browser window
- [ ] Form fields: email shafiqahmed0673@gmail.com, name Shafiq Ahmed Khan, repo URL, Drive URL, platform Bolna

## Form text for "Anything else" (edit after testing)

Bilingual (Hindi and English) Loan Against Property qualification agent on Bolna, built around a
per-turn priority ladder and a silent state ledger that captures out-of-order answers, enforces the
seven eligibility checkpoints and a strict handoff gate, routes existing-loan and EMI-reduction
requests to a specialist, and handles speech-recognition uncertainty with read-backs. The repository
contains the prompt, a change log driven by real call failures, the test matrix and regression log;
the Drive folder has recordings, transcripts and results.
