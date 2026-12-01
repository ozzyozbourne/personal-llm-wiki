# Distributed systems patterns for agents

In his field notes, @raulvk proposes applying distributed systems ideas to agent orchestration.

- **Declarative specs and reconciliation.** Record desired behavior, boundaries, and guarantees in a structured spec. Like a Kubernetes controller, compare observed and desired state, delegate manageable differences, then verify the integrated result.
- **Durable state machines.** Put execution state, retries, waiting, and approvals in a workflow runtime. Invoke a model when a step needs one, and resume from a committed checkpoint when work is interrupted.
- **Structured handoffs.** Pass schema-validated objects for requirements, decisions, and verification results. The author suggests CRDTs for merging shared metadata across branches. A mergeable record can preserve competing decisions, while semantic conflicts still need explicit checks or review.

The practical question is which guarantees can be checked automatically after individual changes are combined. [TimeTravelContainer](timetravelcontainer.md) is a related note on branching live execution state.

[Original field notes, part 1](https://x.com/raulvk/status/2127477927793283540)
