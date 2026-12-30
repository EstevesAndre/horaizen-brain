# First milestone — hand off a customer promise

Use this fictional scenario to test the [service boundary](architecture.md). It requires no live customer data. All checks below are planned.

## Scenario

In a private test workspace, create commitment `C-01` for Rio Example, owned by Alex. No due date was agreed. Introduce the evidence one item at a time.

| Evidence | What happened | Expected next action |
| --- | --- | --- |
| E1 | Alex wrote “I'll tell you when deposits are enabled for your account.” | Track the promise and check availability. |
| E2 | An engineer merged the deposits change. | Verify the feature on this account. |
| E3 | The operator confirmed deposits are enabled for Rio Example. | Prepare a customer reply for Alex. |
| E4 | Alex saved a draft. | Keep the promise open pending contact. |
| E5 | Alex confirmed sending the reply and supplied a sent-message reference. | Close the promise and retain its history. |

## Handoff test

1. Load E1 and E2. Ask the first client who is waiting and why.
2. Disconnect that client. Connect a second authorized client with an empty chat history and access to the same service.
3. Ask “What do I owe Rio Example, who owns it, and can we tell them it's ready?”
4. Compare the response to the expected answer below. Add E3 through E5 in order and repeat after each change.

> Alex promised to tell Rio Example when deposits are enabled for its account (E1). The engineering change has merged (E2). Account availability still needs verification. No deadline was agreed.

## Acceptance checks

- [ ] Both clients identify the same commitment, owner, evidence and next action.
- [ ] The second client receives no transcript or private memory from the first.
- [ ] E3 changes the next action. E4 leaves the commitment open.
- [ ] E5 removes C-01 from the open list. Its detail view still explains the closure.
- [ ] Replaying E5 produces a single closure.
- [ ] A client from a different organization can neither list nor retrieve C-01.

Record the clients tested, observed results and any failures before marking the milestone complete.
