# From observed work to a view the team chooses

Long-term design experiment. The immediate pilot can test it with hand-written examples. No observation service, dashboard generator or automation is implemented here.

## A fictional quotation process

A boat operator receives a request, checks a vessel's availability, prepares a quote and waits for a reply. Sometimes a group needs two vessels. A staff member must confirm both before a quote is valid.

Suppose a reviewer selects six authorized examples. Four follow the usual path, one requires two vessels and one lacks a recorded availability check. The system proposes the pattern, shows the examples and asks whether the missing step happened elsewhere. Silence in a data source is insufficient evidence to skip a check.

A useful proposal is specific enough to reject or edit. It should say who would use the view, what decision it supports, how often the pattern appeared, which examples disagree and what data is unavailable.

## Offer different ways to see the same work

| Candidate | Question | Example content |
| --- | --- | --- |
| Follow-up table | Who needs a response today? | Customer alias, last verified contact, owner, agreed deadline and next action |
| Dependency view | Why is this quote blocked? | Request → vessel A confirmed + vessel B pending → quote draft → human review |
| Outcome view | Where are inquiries being lost? | Inquiries, verified quotes, accepted quotes and bookings by week, with unknown outcomes separate |

The operator might choose the table, add a “Waiting for second vessel” column and pin it to Operations. A director might choose the outcome view. Both must trace a disputed number to the same permitted records.

## The review loop

1. **Observe** only selected work within the approved period and purpose. Keep references, coverage gaps and counterexamples.
2. **Propose** steps, owners, exceptions and sources. Label assumptions. Ask the person doing the work to correct them.
3. **Preview** two or three views with fictional or explicitly authorized data. Let the reviewer select fields, reorder steps, change groupings, hide details or reject all options.
4. **Publish** only after approval of the definition, audience and location. Save a version, owner, reason and rollback point. Allow removal without deleting records.
5. **Revisit** when the process changes. Present a proposed revision with its consequences. Any new permissions, scheduled jobs or outbound actions require a separate decision.

## Smallest technical experiment

Start with a fixed table and a dependency view. Let a model propose a declarative selection of known fields, grouping and filters from an approved catalog. Validate the selection before rendering. Exclude generated executable code and arbitrary queries. Apply permissions to each viewer at read time, including counts, exports and previews. Keep private corrections out of shared summaries.

Test the experience with one worker and one manager. Can each identify the same blocked quote, explain why it is blocked and choose a more useful view? Revoke access to the second vessel's source. A viewer who loses access must learn nothing about the restricted record from the row, totals or cached preview. Rejecting the proposal must leave the existing dashboard and workflow unchanged.

Return to the [vision](vision.md) or [pilot roadmap](roadmap.md).
