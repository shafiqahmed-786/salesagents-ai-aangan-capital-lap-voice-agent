# Aangan Capital — AI Voice Agent for Loan Against Property (LAP)

**Aarohi** is a bilingual AI voice agent built on the Bolna platform for Aangan Capital. It conducts preliminary Loan Against Property (LAP) eligibility conversations with existing customers, captures required information, handles common customer queries, and routes eligible customers to a senior loan expert for further assistance.

The project was developed as part of the SalesAgents AI Engineer assignment.

<p align="center">
  **Languages:** English | Hindi | Hinglish  
  **Platform:** Bolna  
  **Agent:** Aarohi — Aangan Capital LAP Qualifier
</p>

---

## Project Overview

Aangan Capital offers eligible customers a Loan Against Property of up to **₹75,00,000**.

The objective of Aarohi is to automate the first stage of customer qualification through natural voice conversations.

The agent:

- Introduces itself and verifies the customer.
- Explains the LAP offer.
- Collects seven preliminary eligibility checkpoints.
- Handles answers volunteered out of order.
- Clarifies ambiguous or incorrectly recognised information.
- Identifies disqualifying conditions.
- Routes existing-loan transfer enquiries to the appropriate specialist.
- Hands qualified customers over to a senior loan expert.

**Important:** Aarohi performs preliminary qualification only. It does not approve loans, guarantee eligibility for final sanction, or quote unverified interest rates.

## Technology Stack

| Component | Technology |
|---|---|
| Voice AI platform | Bolna |
| Speech-to-text | Soniox |
| Large Language Model | OpenAI GPT-5.4-mini |
| Text-to-speech | Sarvam Bulbul v3 |
| Voice | Priya |
| Telephony | Plivo |
| Conversation orchestration | Bolna Simple LLM Agent |
| Prompt engineering | Structured bilingual system prompt |

Configuration details are maintained in `config/agent_configuration.md`.

## Supported Languages

Aarohi is designed for conversations in:

- **English:** Natural English conversations.
- **Hindi:** Hindi conversations with appropriate feminine language forms for the agent.
- **Hinglish:** Natural mixing of Hindi and English.

The intended conversation behaviour is to follow the customer's preferred language and switch when the customer switches languages.

## Customer Qualification Workflow

The agent follows seven eligibility checkpoints.

| # | Eligibility checkpoint | Preliminary eligibility rule |
|---|---|---|
| 1 | Property type | Residential, commercial and industrial properties are eligible. Agricultural properties are not eligible. |
| 2 | Property ownership | Sole or joint ownership is eligible. |
| 3 | Original property documents | Original property documents must be available. |
| 4 | Loan amount | Maximum offer is ₹75 lakh. Customers requesting more must agree to proceed with the ₹75 lakh limit. |
| 5 | Occupation and income | Salaried and self-employed customers are eligible when income is received through a bank. Cash income is not eligible. |
| 6 | Property market value | Approximate current market value is collected. No minimum or maximum valuation threshold is specified in the assignment. |
| 7 | Loan tenure | The requested tenure must be between 3 and 15 years, inclusive. |

### Conversation and Decision Logic

The conversation follows this sequence:

1. Greeting and customer identification.
2. Availability confirmation.
3. LAP offer explanation.
4. Seven eligibility checkpoints.
5. Clarification of ambiguous answers.
6. Eligibility recap and customer confirmation.
7. Final handoff or appropriate exit.

### Important Conversation Branches

- **Existing property loan:** Route the customer to the loan-transfer specialist instead of continuing fresh-loan qualification.
- **Customer is busy:** Ask for a preferred callback time.
- **Agricultural property:** Explain that the property type is not eligible for this offer.
- **Original documents unavailable:** Explain the relevant eligibility requirement.
- **Cash income:** Explain the bank-income requirement.
- **Loan amount above ₹75 lakh:** Explain the maximum offer and ask whether the customer is willing to proceed at the cap.
- **Customer declines the cap:** End the qualification appropriately.
- **Customer requests no further contact:** Respect the request and end the conversation.

A qualified handoff is permitted only after all seven checkpoints have been answered, eligibility conditions are satisfied, and the customer confirms the captured information.

## Conversation State Management

Aarohi uses a structured conversational state-management approach.

Key behaviours include:

- Capturing multiple answers from a single customer response.
- Remembering previously answered eligibility checkpoints.
- Avoiding repeated questions.
- Returning to unanswered checkpoints after interruptions.
- Prioritising explicit customer corrections over earlier unclear answers.
- Asking for clarification when speech recognition produces uncertain numbers, amounts or negations.
- Preventing premature qualification or handoff.

The detailed state model is documented in `docs/conversation_state_machine.md`.

## Testing and Validation

Real outbound test calls have been completed in both English and Hindi using the deployed Bolna agent.

### Completed language tests

| Test | Language | Status |
|---|---|---|
| T01 | English | Completed — real test call |
| T02 | Hindi | Completed — real test call |

### Hindi call evidence

The completed Hindi test involved a residential property, sole ownership, a ₹40 lakh loan requirement, salaried income, an approximate property value of ₹80 lakh, and a requested tenure of 10 years.

The conversation demonstrated:

- Hindi-English conversational interaction.
- Capture of information volunteered during the conversation.
- Handling of a customer correction to the property valuation.
- Eligibility recap and senior-expert handoff.

**Improvements identified during testing:**

1. The agent should explicitly confirm that the customer possesses original property documents, rather than accepting a general statement that documents are available.
2. The customer-name variable should not appear as an unresolved placeholder in the spoken greeting or closing.

These findings are documented for prompt improvement and regression testing.

### Remaining test scenarios

Additional planned scenarios include:

- Hinglish language switching.
- Out-of-order answer capture.
- Agricultural-property disqualification.
- Missing original documents.
- Cash-income disqualification.
- Loan amount above the offer limit.
- Existing-loan transfer enquiries.
- Busy-customer callback handling.
- Unclear speech and numeric clarification.
- Tenure boundary validation.
- Wrong-number and third-party handling.
- Customer refusal and do-not-contact requests.

Only tests supported by actual execution evidence should be marked as passed.

See `tests/test_scenarios.md`, `tests/test_results.csv`, and `tests/regression_log.md`.

## Deployment

**Platform:** Bolna Agent Studio

**Agent name:** Aarohi - Aangan Capital LAP Qualifier

**Agent ID:** `9e55f31f-77ba-4876-9c61-e0424a085d90`

The agent is configured and deployed on Bolna. Test executions are initiated through the Bolna dashboard.

## Repository Structure

```text
salesagents-ai-aangan-capital-lap-voice-agent/
│
├── assets/
│   └── demo_recordings_drive_link.md
│
├── config/
│   ├── agent_configuration.md
│   └── agent_variables.example.json
│
├── docs/
│   ├── assignment_analysis.md
│   ├── architecture.md
│   ├── conversation_state_machine.md
│   ├── eligibility_rules.md
│   ├── edge_cases.md
│   └── submission_checklist.md
│
├── prompts/
│   ├── system_prompt_final.md
│   └── prompt_change_log.md
│
├── tests/
│   ├── test_scenarios.md
│   ├── test_results.csv
│   ├── test_summary.md
│   └── regression_log.md
│
├── .gitignore
├── LICENSE
└── README.md
```

## Call Recordings and Transcripts

Actual call recordings, transcripts and final prompt evidence are maintained separately in the Google Drive submission folder.

**Google Drive evidence folder:** Add the final shared Google Drive URL here once uploaded and verified.

The folder should contain:

- Final system prompt.
- Prompt change log.
- English call recording and transcript.
- Hindi call recording and transcript.
- Additional completed test recordings and transcripts.
- Test results and testing summary.

## Security and Privacy

- API keys and credentials must be stored outside the public repository.
- Environment files and sensitive configuration must not be committed.
- Private call recordings and personal customer information must not be published in this repository.
- Test calls should use the developer's own number or consenting participants.
- No real customer information should be included in public test evidence.

## Future Improvements

- Strengthen multilingual speech recognition and natural language switching.
- Improve original-document verification and customer-name variable handling.
- Expand regression testing across edge cases.
- Improve structured extraction and call outcome reporting.
- Integrate reliable callback scheduling and specialist notification workflows.
- Validate voice quality across English, Hindi and Hinglish.

## Author

**Shafiq Ahmed Khan**

GitHub: [@shafiqahmed-786](https://github.com/shafiqahmed-786)

**Project Repository:**  
[SalesAgents AI — Aangan Capital LAP Voice Agent](https://github.com/shafiqahmed-786/salesagents-ai-aangan-capital-lap-voice-agent)

---

*Built as part of the SalesAgents AI Engineer assignment.*