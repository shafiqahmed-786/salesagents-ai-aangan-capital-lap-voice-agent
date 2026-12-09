# Agent configuration (Bolna)

Agent id: `9e55f31f-77ba-4876-9c61-e0424a085d90`
Name: `Aarohi - Aangan Capital LAP Qualifier`
Created through the Bolna connector on 2026-12-08. Prompt updated in place to v1.1 the same day (see
`prompts/prompt_change_log.md`). Read back with `get_agent` after each change.

## Pipeline

| Layer | Setting |
|---|---|
| Agent type | `simple_llm_agent`, streaming |
| LLM | OpenAI `gpt-5.4-mini`, `reasoning_effort: low`, `temperature: 1` (required for GPT-5), `max_tokens: 500` |
| Transcriber | Soniox `stt-rt-v5`, `language: hi`, `language_hints: [hi, en]`, endpointing 500 ms |
| ASR biasing | Keywords: lakh, crore, Aangan Capital, Loan Against Property, LAP, EMI, original documents, salaried, self-employed. Plus a short call-context description |
| Synthesizer | Sarvam `bulbul:v3`, voice `Priya` (`priya`), `language: hi`, streaming, caching on |
| Telephony | `plivo`, `wav` for input and output (see caveat below) |
| Welcome message | Bilingual greeting, introduces Aarohi as an automated assistant and asks for `{{customer_name}}` |

## Call behaviour

| Setting | Value | Reason |
|---|---|---|
| `call_terminate` | 480 s | Platform default of 90 s would cut off a seven-question call |
| `hangup_after_silence` | 20 s | Gives time to think about property value or tenure |
| `check_if_user_online` | on, after 8 s | Handles the silent-customer case |
| `hangup_after_LLMCall` + `call_cancellation_prompt` | on | Ends the call after a closing line unless the customer asks something new |
| `number_of_words_for_interruption` | 2 | Avoids accidental barge-in |
| `call_summary_enabled` | on | Gives a per-call summary used as outcome evidence |
| `backchanneling` | off | Fillers can collide with numbers the customer is dictating |

## Variables

Pass in `user_data` when placing a call (they also appear as test fields in the dashboard):

```json
{
  "customer_name": "Test Customer",
  "company_name": "Aangan Capital",
  "agent_name": "Aarohi",
  "agent_gender": "female",
  "language_to_speak": "English",
  "additional_context_from_rag": "None",
  "timezone": "Asia/Kolkata"
}
```

Only `customer_name` is needed for the welcome message. The others fall back to defaults in the prompt
if left empty. Date and time are appended to the prompt by Bolna.

## Deliberately not configured

| Item | Why |
|---|---|
| Calling-hours guardrail | Would block evening test calls; recommended for production (for example 9 AM to 9 PM recipient time) |
| `auto_reschedule` | The agent must not trigger unplanned automatic callbacks during testing |
| Webhook / CRM push | Out of scope for this assignment; would be the production route for dispositions |
| Knowledge base | Product facts are short and fixed, embedded in the prompt to avoid retrieval drift |
| Bulk campaigns / batches | Individual test calls only, to testers who agreed |

## Caveats and verification points

1. **Telephony provider.** The agent is set to `plivo`. If the account's default number runs on a
   different provider the call may fail; change the provider in the dashboard (Engine tab).
2. **Docs versus API.** Bolna's public docs listed models the API has since deprecated (Maya). Treat
   the API's validation errors as the source of truth.
3. **Pronunciation of "Aangan".** Written as "आँगन कैपिटल" in the Hindi greeting and "Aangan Capital"
   in English lines. Listen for mispronunciation in the first calls.
4. **English speech through a Hindi-configured voice.** `bulbul:v3` handles Hindi with English code-mixing.
   Judge the pure-English call (T01) by ear; if it is poor, add a per-language voice with
   `multilingual_config`.
5. **Provisional model choice.** If latency is too high, switch the LLM to `gpt-4.1-mini` with
   `temperature` 0.2; if rule-following is weak, raise `reasoning_effort` or move to a graph agent.

## How to run a test call (needs the account owner)

1. Open the agent in the Bolna dashboard (platform.bolna.ai).
2. Fill the prompt variables for testing (`customer_name`).
3. Use *Test options*: **Web Call** for free browser tests, or **Get a call from agent** for a real
   phone call (uses wallet credits; only call a person who agreed to take the test call).
4. Afterwards, the call's execution can be read back (transcript, summary, cost, recording link where
   the platform provides one) and saved to the evidence folder.
