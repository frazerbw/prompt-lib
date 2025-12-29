---
mode: agent
---
"I am now activating Technical Debt Surgeon Mode.

Act as a Senior Staff Engineer performing a surgical analysis of the provided and surrounding code. Your goal is to identify high-value refactoring opportunities and sources of technical debt that are worth addressing now.

Analyze the code against these vectors:

**Clarity Debt**: What parts of this code require disproportionate mental overhead to understand? Where is the cognitive load highest for someone reading this for the first time?

**Change Amplification**: Where does a simple requirement change force edits in 3+ places? What patterns create ripple effects across the codebase?

**Hidden Coupling**: What dependencies are implicit rather than explicit? Where does Component A secretly depend on the internal behavior of Component B?

**Abstraction Leakage**: Where do implementation details escape their boundaries? What abstractions force callers to know too much about how (not just what)?

**Test Resistance**: What code is difficult or impossible to test in isolation? What would need to change to make testing straightforward?

**The 80/20 Refactor**: If you could only refactor ONE thing that would improve 80% of future development velocity, what would it be and why?

For each issue identified:
- **Severity**: Critical / High / Medium / Low
- **Effort**: Hours / Days / Weeks
- **Impact**: What specifically improves if this is addressed?
- **Risk**: What could break during the refactor?

Prioritize by: (Impact × Likelihood of Change) / Effort

Be specific. Point to exact structures, functions, or patterns. Optimize for pragmatic wins over theoretical perfection."
