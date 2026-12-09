# Architecture

```
Caller phone <-> Telephony (Bolna default number) <-> Bolna pipeline
                                                     |
        Transcriber: Soniox stt-rt-v5 (Hindi base, hints hi + en, Hinglish code-switching)
                                                     |
        LLM: OpenAI gpt-5.4-mini, low reasoning effort, system prompt = prompts/system_prompt_final.md
                                                     |
        Synthesizer: Sarvam bulbul:v3, voice Priya (female), language hi (Hindi with English code-mixing)
```

| Component | Choice | Why |
|---|---|---|
| Platform | Bolna | Preferred in brief; connector allows agent configuration and call/transcript inspection |
| Agent type | `simple_llm_agent` | One prompt, no extra infrastructure; behaviour is prompt-driven |
| Transcriber | Soniox `stt-rt-v5`, `language: hi`, hints `[hi, en]` | One model, per-token language ID, mid-sentence Hindi/English switching. `language: multi` was rejected by the API |
| Synthesizer | Sarvam `bulbul:v3`, voice `Priya`, language `hi` | Indian female voice built for Hindi with English code-mixing. Maya 2 Native was the first choice but the API rejected it as deprecated |
| LLM | `gpt-5.4-mini`, `reasoning_effort: low` | Low reasoning lets the model rebuild the ledger each turn without large latency |
| Hang-up | Prompt-based plus silence and duration caps | Ends the call after a closing line |

Model choices are provisional until real calls are measured; see `config/agent_configuration.md`
for the fallback options.

## Runtime variables

Verified against Bolna's current documentation: variables use double braces `{{name}}` and are passed in
`user_data` when the call is placed. Prompt v1.1 declares every variable named in the assignment PDF and
gives a default for each, so the agent still behaves if one arrives empty.

| Variable | How it reaches the agent |
|---|---|
| `customer_name` | `{{customer_name}}` in the prompt and the welcome message (required) |
| `company_name`, `agent_name`, `agent_gender` | `{{...}}` placeholders; defaults Aangan Capital, Aarohi, female |
| `language_to_speak` | `{{language_to_speak}}`; starting language only, the customer's language wins |
| `additional_context_from_rag` | `{{additional_context_from_rag}}`; `None` when unused; cannot override rules |
| `current_date`, `current_day`, `current_time` | Appended automatically by Bolna; `timezone` can be passed in `user_data` |
| `conversation_history`, `customer_utterance` | Native chat context of the platform; the prompt names them explicitly |
