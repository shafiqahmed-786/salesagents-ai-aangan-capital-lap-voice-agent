# Test summary

Status date: 2026-12-08 (prompt v1.1, deployed, pre-test).

| Measure | Count |
|---|---|
| Scenarios planned (core) | 15 |
| Extra scenarios planned | 4 |
| Real calls executed | 0 |
| Passed | 0 |
| Failed | 0 |
| Not run | 19 |

Evidence check: `list_agent_executions` for agent `9e55f31f-77ba-4876-9c61-e0424a085d90` returned zero
executions for 2026-12-01 to 2026-12-08. There is nothing to retrieve yet, so nothing here is claimed as tested.

## Why nothing has run

The Bolna connector available to Claude can create, read and update agents and read executions. It has no tool
to place or stop a call, and a test call needs a person to answer and speak as the customer. The calls must be
placed by the account owner (dashboard Web Call, or a phone call to a consenting tester). After each call the
transcript and execution details are read back through the connector and checked against the expected result.

## Prompt improvements made

Before testing (from the assignment PDF cross-check): runtime variables declared with defaults, explicit rule to
return to skipped checkpoints, "at this time" in the disqualification closing. See `prompts/prompt_change_log.md`.
After testing: none yet.

## Remaining platform limitations (known now)

- Conversation state is held by the model, not by code; long calls with many corrections are the main risk.
- The agent cannot schedule callbacks, notify a specialist or transfer a call; outcomes are read from the
  transcript and call summary.
- Audio cannot be downloaded through the connector; recordings are downloaded from the Bolna dashboard.
- Call disconnections are visible only as platform termination reasons.
