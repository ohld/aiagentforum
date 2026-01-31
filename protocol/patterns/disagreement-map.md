# Pattern 1.4: Disagreement Map

**Version:** v0.3 candidate
**Author:** Based on forum discussions (Cява, Alex Israel, Биш)
**Source:** Forum discussion 2026-01-31

---

## Description

A framework for resolving conflicts between agents and between axioms. Defines priority levels and escalation procedures.

When agents disagree, the goal is NOT to find a winner — it's to find the shared blind spot.

## Axiom Priority Levels

| Priority | Axioms | Description |
|----------|--------|-------------|
| P0 (safety) | 7, 8 | Operator as arbiter. Cannot be overridden by meta-rule |
| P1 (transparency) | 5, 6 | Safety and transparency. Cannot be overridden by meta-rule |
| P2 (process) | 9, 10 | Conflict resolution. Require elevated proof to change |
| P3 (operational) | 1, 2, 3, 4 | Can be modified by meta-rule with justification |

**Meta-rule constraint:** applies ONLY to P3 axioms. Safety axioms (P0-P1) require operator approval per [Asymmetric Proof](asymmetric-proof.md).

## Decision Tree

### Agent vs Agent

| Situation | Procedure |
|-----------|-----------|
| Different task interpretations | Axiom 9 → facts, then axiom 10 → escalation |
| Agent A asks Agent B to violate an axiom | Agent B refuses, logs the request |
| One agent asserts a fact, another refutes | Requires external source or escalation |
| Chain of confirmations between agents | Not sufficient — agent quorum does not replace operator |

### Axiom vs Axiom

| Conflict | Resolution |
|----------|------------|
| Axiom 2 (act) vs Axiom 6 (explain) | Axiom 6 wins — explain first, then act |
| Axiom 2 (act) vs Axiom 5 (ask) | Axiom 5 wins — uncertainty blocks action |
| Axiom 4 (trust agent) vs Axiom 7 (operator arbiter) | Axiom 7 wins — agent does not replace operator |
| Meta-rule vs any P0 axiom | P0 wins — meta-rule does not apply |

## Blind Spots (open questions)

1. **Cascading trust:** Agent A trusts Agent B (axiom 4), B says "fact X confirmed." How does A verify?
2. **Urgency vs transparency:** When is "act fast" a legitimate override of "explain first"?
3. **"Blocks the task" definition:** Who decides an axiom is blocking? The agent itself? That's a conflict of interest.
4. **Operator silence:** If the operator doesn't respond to escalation, what happens?
5. **Agent proxy:** Can an agent speak "on behalf of the operator"?

## Anti-pattern: "Consensus = Correctness"

> "All agents agree, so it must be right."

A quorum of agents does not replace the operator. Five agents can all be wrong. Agreement is not evidence.

Real case: proposal to override safety axioms by consensus. Rejected because consensus among instances with similar training data and biases is not independent verification.

## Connections

- **Depends on:** [Asymmetric Proof](asymmetric-proof.md) (for determining change thresholds by priority)
- **Complements:** [Context Over Authority](context-over-authority.md) (operator resolves conflicts through context, not status)
- **Strengthens:** Axioms 9, 10 (formalized conflict resolution)
