# Horaizen Brain

Horaizen Brain is a project to give small teams a shared record of decisions, commitments and responsibilities that travels with them when they change AI assistants.

**Status** · Design stage. The Chief of Staff exercise can be run with Hermes and fictional inputs. The shared commitment service is still proposed. Implementation starts with a single organization and a single workflow.

## What should it remember?

Imagine you tell a customer, “I'll let you know when deposits are available for your account.” Weeks later, an engineer merges the feature. You switch assistants.

Your new assistant should be able to tell you who is waiting, what you promised, and why the follow-up is still open. A merged change alone doesn't tell you whether the feature is available to that customer.

Once someone verifies availability, the assistant can prepare a reply. The commitment stays open until someone confirms the customer was contacted. Each step links back to the evidence behind it.

## How it should work

- People and authorized agents record commitments, ownership and changes in one place.
- An assistant can retrieve the current state and its history through the Model Context Protocol (MCP).
- The company keeps its records independently of any model, agent runtime or chat history.

The first milestone is a handoff between two clients. The second client must identify the next action from the shared record alone.

## Start here

For a first session, [set up a Hermes Chief of Staff](docs/hermes-chief-of-staff.md) and grade its answer to a fictional promise. For the first implementation, follow the [handoff test](docs/first-milestone.md). These are separate checks.

| Document | What it covers |
| --- | --- |
| [Founding vision](docs/vision.md) | The founder’s working day, delegation and boundaries between company and assistant |
| [90-day roadmap](docs/roadmap.md) | Learning plan, experiments and criteria for moving forward |
| [Process discovery and generated views](docs/process-views.md) | How a team could review, customize and publish a proposed view |
| [Product brief](docs/product.md) | First user, scope and success criteria |
| [Architecture](docs/architecture.md) | Storage, access and the boundary between the service and its clients |
| [First milestone](docs/first-milestone.md) | A fictional customer handoff and checks for completion |
| [Contributor guidance](AGENTS.md) | Working conventions for people and coding agents |

## Data handling

This repository is public. Use fictional examples in documentation, tests, issues and pull requests. Keep customer records, credentials, conversation exports and company knowledge in private storage.

## License

Horaizen Brain is licensed under the [Apache License, Version 2.0](LICENSE).
