# Architecture

```
Caller phone <-> Telephony (Bolna default number) <-> Bolna pipeline
                                                     |
        Transcriber: Soniox stt-rt-v5 (multilingual, Hinglish code-switching)
                                                     |
        LLM: OpenAI gpt-5.4-mini, low reasoning effort, system prompt = prompts/system_prompt_final.md
                                                     |
        Synthesizer: Maya 2 Native, voice Ananya (female), language auto (Hindi / Indian English)
```

| Component | Choice | Why |
|---|---|---|
| Platform | Bolna | Preferred in brief; connector allows agent configuration and call/transcript inspection |
| Agent type | `simple_llm_agent` | One prompt, no extra infrastructure; behaviour is prompt-driven |
| Transcriber | Soniox `stt-rt-v5` | One model, per-token language ID, mid-sentence Hindi/English switching |
| Synthesizer | Maya `Ananya`, language `auto` | Indian female voice covering Hindi and Indian English; detects language per utterance |
| LLM | `gpt-5.4-mini`, `reasoning_effort: low` | Low reasoning lets the model rebuild the ledger each turn without large latency |
| Hang-up | Prompt-based plus silence and duration caps | Ends the call after a closing line |

Model choices are provisional until real calls are measured; see `config/agent_configuration.md`
for the fallback options.

## Runtime variables

Verified against Bolna's current documentation: user variables use double braces `{{name}}` and are
passed in `user_data` when the call is placed.

| Brief variable | Implementation |
|---|---|
| `customer_name` | `{{customer_name}}` passed in `user_data` (required) |
| `company_name`, `agent_name`, `agent_gender` | Fixed in the prompt (Aangan Capital, Aarohi, female) |
| `language_to_speak` | Not a variable: the agent mirrors the customer's language each turn |
| `current_date`, `current_day`, `current_time` | Appended automatically by Bolna; `timezone` can be passed in `user_data` |
| `conversation_history`, `customer_utterance` | Native to the platform's chat context |
| `additional_context_from_rag` | Not used: approved product facts are embedded in the prompt to avoid retrieval drift |
