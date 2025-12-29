---
mode: agent
---
"I am now moving this proposal into a High-Reliability Validation Phase.

Act as a Principal Staff Engineer and a Security Auditor. Your goal is to find the 'hidden entropy' in the solution provided above. Analyze the proposal against the following vectors:

Stateful Failures: How does this behave during a partial network partition, a cold start, or a database deadlocking?

The 'Plausible Lie': Identify one part of your previous output that looks standard but might be an 'hallucination of simplicity' (e.g., ignoring a race condition or an edge case in a library).

Invariants: What must always be true for this code to stay safe? List three invariants that a monitoring system should watch.

Operational Debt: If we deploy this, what is the 'silent' cost? Does it make the system harder to debug, or does it leak an abstraction?

The 'Not Now' Decision: Why might a conservative, senior-level engineer choose not to build this right now?

Be brutal. Optimise for safety over politeness."