# Aangan Capital LAP Voice Agent

A bilingual (Hindi and English) outbound voice agent, **Aarohi**, that runs a preliminary Loan Against
Property (LAP) eligibility check for Aangan Capital and qualifies suitable customers for a senior loan
expert's callback. Built for the SalesAgents AI assignment on the Bolna voice platform.

> **Status (2026-12-08):** agent deployed and configured; prompt v1.1 live (cross-checked against the
> assignment PDF). Real-call testing has **not** been done yet, so the results section below is
> intentionally empty. See `tests/test_summary.md` and `docs/submission_checklist.md`.

## Problem and objective

Aangan Capital wants to contact existing customers about a Loan Against Property of up to
Rs 75,00,000, check seven eligibility criteria, and pass only fully qualified customers to a senior
loan expert. The agent is not an approval authority: it never guarantees approval, quotes a rate, or
invents policy.

## Platform and technology

| Layer | Choice |
|---|---|
| Platform | Bolna (`simple_llm_agent`) |
| Speech-to-text | Soniox `stt-rt-v5`, Hindi base with Hindi and English hints (Hinglish code-switching) |
| LLM | OpenAI `gpt-5.4-mini`, low reasoning effort |
| Voice | Sarvam `bulbul:v3`, female voice Priya |
| Details | `config/agent_configuration.md`, `docs/architecture.md` |

## Conversation lifecycle

Greeting and identity check (agent introduces itself as automated) → recording notice and permission →
seven checkpoints → recap and confirmation → handoff gate → closing. Side exits: busy callback, third
party, wrong number, not interested, do-not-contact, existing loan transfer, disqualification.

## Eligibility logic

| # | Checkpoint | Eligible | Disqualifying |
|---|---|---|---|
| 1 | Property type | Residential, commercial, industrial | Agricultural |
| 2 | Ownership | Sole or joint | Not an owner |
| 3 | Original documents | Available | Unavailable, photocopies only |
| 4 | Loan amount | Up to 75 lakh; above 75 lakh only if the customer accepts 75 lakh | Declines the 75 lakh maximum |
| 5 | Occupation and income | Salaried or self-employed, bank income | Cash income |
| 6 | Market value | Any reasonable estimate | none (no threshold) |
| 7 | Tenure | 3 to 15 years inclusive | Below 3 or above 15 |

Full rules and interpretation choices: `docs/eligibility_rules.md`, `docs/assignment_analysis.md`.

## State management and out-of-order capture

The prompt defines a silent ledger (the 20 fields in `docs/conversation_state_machine.md`) that the
model rebuilds from the whole conversation each turn, plus a fixed priority ladder: stop request,
identity, existing loan, capture, disqualifier, side question, next question, finish. Every answer in
the latest utterance is captured; the next question is always the lowest checkpoint not yet passed, so
a customer who volunteers three answers at once is never asked those questions again. After any side
question or interruption the agent returns to the exact pending checkpoint.

**Limit to be aware of:** the ledger lives in the model's reading of the transcript, not in server-side
code. Testing is therefore essential, and the weak spots are listed in `docs/edge_cases.md`.

## Language support

One bilingual prompt that mirrors the customer's language every turn (English, Hindi in Devanagari,
Hinglish), switches immediately if the customer switches, uses feminine Hindi forms for the agent, and
speaks all numbers as words.

## Speech-recognition error handling

Never guesses on cash versus bank, numbers, lakh versus crore or negations; asks a short either/or
clarification; a bare "haan" only answers the question just asked; the last clear statement wins
on self-correction; tenure is read back in words before a disqualification is applied.

## Edge cases

Thirty edge cases are mapped to prompt rules in `docs/edge_cases.md`.

## Testing methodology

Fifteen core scenarios plus four extras (`tests/test_scenarios.md`) with tester scripts, each run as a real
call with a saved recording and transcript. Every failure is
logged in `tests/regression_log.md`, the prompt is revised, the scenario re-run, and the change recorded
in `prompts/prompt_change_log.md`.

## Actual testing results

**None yet.** `tests/test_results.csv` lists every scenario as NOT RUN and `tests/test_summary.md` gives the counts (0 executed). This section will be filled
only from real recordings and transcripts.

## Deployment

Bolna agent id `9e55f31f-77ba-4876-9c61-e0424a085d90` (verified by reading the configuration back).
Run a test through the Bolna dashboard (Web Call or phone call) with `customer_name` set.

## Recordings and transcripts

See `assets/demo_recordings_drive_link.md` (link added once the Drive folder exists).

## Repository layout

```
prompts/   system_prompt_final.md, prompt_change_log.md
config/    agent_configuration.md, agent_variables.example.json
docs/      assignment_analysis, architecture, conversation_state_machine, eligibility_rules, edge_cases, submission_checklist
tests/     test_scenarios.md, test_results.csv, regression_log.md
assets/    demo_recordings_drive_link.md
```

The deployed agent uses one bilingual prompt, so there are no separate English and Hindi prompt files.
