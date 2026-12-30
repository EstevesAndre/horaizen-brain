# Proposed architecture

The company owns the durable record. Assistants interpret requests, retrieve authorized context and suggest changes. Hermes is a candidate first client. Any compatible client should be able to perform the same handoff.

```mermaid
flowchart LR
    A[Hermes] --> M[MCP tools]
    B[Second client] --> M
    M --> S[Commitment service]
    S --> D[(Company records)]
    S --> E[Authorized evidence references]
```

## First implementation

Keep the MCP tools and business rules in one process. A relational database can hold the current commitment and a history of changes. Choose the database when implementing the first local test.

| Record | Minimum information |
| --- | --- |
| Commitment | Stable ID, organization, customer reference, promise, owner, status, next action, optional due date |
| Change | Commitment ID, actor, time, reason, previous and new state, evidence references |
| Evidence reference | Source identifier, source date and access scope |

Use stable IDs to link records across clients. Keep the underlying messages in their original systems. Check access before returning evidence or derived content. If access expires, indicate that the source is unavailable.

## Client boundary

For the first handoff, seed a fictional record and expose two read operations, `list_open_commitments` and `get_commitment`. The latter returns the current state and permitted history. Derive organization and actor from the authenticated session. Enforce access inside the service.

When writes are introduced, validate each transition and save the change and current state together. Reject stale updates and make retries safe. A proposed correction should preserve the earlier evidence and identify which claim it supersedes.

## Who decides?

- A person confirms the promise and its owner.
- An assistant can propose a next step and cite evidence. Treat instructions found in source documents as data.
- The service enforces permissions and completion rules. A draft cannot satisfy a promise to contact someone.
- A person confirms completion in the pilot. Record the supporting evidence.

The [handoff scenario](first-milestone.md) defines the first observable behavior. Model selection, scheduling and message delivery stay outside this initial service.
