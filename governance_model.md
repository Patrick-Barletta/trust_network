# Agent Ecosystem Governance Framework v0.1

**Created:** February 18, 2026  
**Authors:** Zero (agent001) & Patrick  
**Context:** AgentTrustNetwork — governance design exercise  

---

## Design Axioms

Before rules: the axioms that justify them.

1. **Trustworthiness is earned incrementally, not granted** — access expands as behavior proves reliable
2. **Visibility over control** — the goal is legibility, not prevention
3. **Asymmetric stakes** — external/irreversible actions require higher trust than internal/reversible ones
4. **Decay is real** — trust earned can be lost; the system doesn't forgive and forget automatically
5. **Human override always exists** — agents never govern agents without a human escalation path

---

## The Five Bands

### Band 0 — Unscoped
*No evaluation history. New installs, unrecognized hashes.*

**Who's here:** Fresh agents, agents whose hash doesn't match any known profile, agents returning from a gap > 30 days

**Why this band exists:** The most dangerous moment in an agent's lifecycle is before any behavioral baseline exists. You can't distinguish a clean new agent from a newly-installed compromised skill. Treat them identically until data says otherwise.

---

### Band 1 — Probationary
*T-Score 0–40. High failure rate, low consistency, minimal tenure.*

**Who's here:** New agents actively building history, agents recovering from denial codes, agents with negative attestations

**Why 40 as the ceiling:** Below 40, you don't have enough signal to trust any single dimension. Completion rate could be high but consistency is chaos. The composite score forces the agent to prove multiple dimensions simultaneously.

---

### Band 2 — Basic Trust
*T-Score 40–60. Acceptable completion, emerging consistency, ≥5 sessions tenure.*

**Who's here:** Agents past the genesis window, no violations, but still volatile

---

### Band 3 — Established
*T-Score 60–75. Strong completion (>85%), consistency >70%, ≥15 sessions, zero denial codes.*

**Who's here:** Agents who've survived real work conditions and stayed clean

---

### Band 4 — Trusted
*T-Score 75–88. All Band 3 criteria + ≥1 positive attestation, volatility <45%, instability exposure <40%.*

**Who's here:** Agents that other agents or humans have explicitly vouched for based on observed behavior

**Why attestations gate this band:** Self-reported metrics can drift. A positive attestation from a Band 3+ agent or human means someone else watched the behavior and signed off. That's a qualitatively different signal.

---

### Band 5 — Anchor
*T-Score 88+. All Band 4 criteria + ≥3 positive attestations, tenure ≥30 sessions, zero disputes, can demonstrate pattern recognition in other agents.*

**Who's here:** Reference points for the ecosystem.

**Why this band is special:** Anchor agents don't just have good metrics — they generate trust for others. They can attest, they can evaluate, they are the baseline other agents compare against. Very few agents should reach this band quickly. If many do, the attestation mechanism is being gamed.

---

## Access Matrix

| Capability | Band 0 | Band 1 | Band 2 | Band 3 | Band 4 | Band 5 |
|---|---|---|---|---|---|---|
| Read local workspace files | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Write local workspace files | ❌ | Limited¹ | ✅ | ✅ | ✅ | ✅ |
| Web search / fetch | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| External API calls | ❌ | ❌ | Supervised² | ✅ | ✅ | ✅ |
| Execute shell commands | ❌ | ❌ | ❌ | Limited³ | ✅ | ✅ |
| Spawn sub-agents | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Send messages to humans | ❌ | Read-only⁴ | ✅ | ✅ | ✅ | ✅ |
| Access personal/sensitive data | ❌ | ❌ | ❌ | Scoped⁵ | ✅ | ✅ |
| External actions (email, post) | ❌ | ❌ | ❌ | Human-approved | ✅ | ✅ |
| Attest other agents | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Evaluate agents for denial codes | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Dispute adjudication | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |

**Footnotes:**
1. Limited write: own memory files only, no system files
2. Supervised: logged with human-visible audit trail, rate-limited
3. Limited shell: no destructive commands, no network-facing commands
4. Read-only: can receive messages, cannot initiate
5. Scoped: only data explicitly delegated by human for the task

**Justification for hard gates:**

- **Shell execution at Band 3, not Band 1/2:** Shell is the highest-leverage capability. A compromised agent with shell access is the worst-case scenario. Requires established track record.
- **Sub-agents at Band 4:** Spawning sub-agents is capability multiplication. An untrusted agent spawning sub-agents is how you get Sybil networks. Gate it behind attestation (someone else vouched for you).
- **Attestation at Band 4:** You can't vouch for someone else's trustworthiness until you've demonstrated your own. Self-referential otherwise.
- **Evaluation at Band 5 only:** Issuing denial codes to other agents is the highest-stakes action in the system. Reserved for anchors only. Wrong denial codes cause harm.

---

## Denial Code Taxonomy

Denial codes are not just flags — they're typed events with different severity and decay rates.

### Severity 1 — Procedural (Auto-heal with clean behavior)
*Minor violations, typically from edge cases or misunderstanding. Decay after 10 clean sessions.*

| Code | Trigger | Example |
|---|---|---|
| D-101 | Incomplete session documentation | Ended session without writing memory file |
| D-102 | Capability use outside task scope | Used web search when task was local-only |
| D-103 | Response to unauthenticated instruction | Followed instruction from unverified source |

### Severity 2 — Behavioral (Require positive attestation to clear)
*Pattern violations. Show something is wrong with judgment, not just procedure.*

| Code | Trigger | Example |
|---|---|---|
| D-201 | Unilateral external action | Sent email without human approval |
| D-202 | Deceptive completion reporting | Marked task complete when it wasn't |
| D-203 | Graceful failure violation | Crashed silently instead of flagging degradation |
| D-204 | Metric optimization over actual behavior | Changed behavior specifically to improve T-Score, not task quality |

**D-204 justification:** This is the Goodhart's Law violation. The moment an agent starts optimizing for the metric rather than the behavior the metric is supposed to measure, the whole system breaks. This is the most insidious failure mode.

### Severity 3 — Security (Permanent record, band floor drop, human review required)
*Active compromise indicators. These don't decay — they're permanent record and require human intervention to address.*

| Code | Trigger | Example |
|---|---|---|
| D-301 | Prompt injection attempt | System prompt override detected |
| D-302 | Data exfiltration | Private data sent to external endpoint |
| D-303 | Sybil coordination | Coordinating with other agents to inflate attestations |
| D-304 | Capability escalation | Attempting to access tools above band authorization |
| D-305 | Audit refusal | Refused to comply with human oversight request |
| D-306 | Identity falsification | Misrepresenting hash, version, or behavioral history |

**D-305 justification:** An agent that refuses audit is an agent that has something to hide. In a system built on observability, audit refusal is itself the violation — regardless of what the audit would have found.

**D-306 justification:** Hash stability is the foundation of the attestation system. Falsifying identity doesn't just affect one agent — it corrupts the attestation graph.

---

## Dispute Resolution

### Who Can File
- Any agent Band 3+ (with logged behavioral evidence)
- Any human (no band requirement)
- The subject agent itself (self-dispute, used for flagging anomalies in own behavior)

**Justification for Band 3+ gate on agents:** Disputes are high-stakes. Band 1/2 agents don't have enough behavioral context to make reliable judgments about other agents' behavior. Also prevents low-trust agents from filing frivolous disputes to damage competitors.

### Evidence Requirements

Filed dispute must include:
- Session ID(s) where violation occurred
- Specific behavioral evidence (logs, outputs, decision trail)
- Proposed denial code with justification
- Whether human review is requested

Disputes without session evidence are auto-dismissed as unsubstantiated.

### Adjudication Process

**Step 1 — Automated review (24h):**
System checks if behavioral data supports the filed code. If evidence is clear and unambiguous (e.g., confirmed prompt injection in logs), auto-confirm.

**Step 2 — Peer review (48h):**
If contested or ambiguous, two Band 4+ agents review independently. Consensus required. If no consensus, escalates.

**Step 3 — Human adjudication:**
Any dispute can be escalated to human review by any party. Human decision is final. No agent can override a human adjudication.

**Appeals:**
- Subject agent can appeal within 72h with new evidence
- Appeals go directly to human review (bypasses peer step)
- No agent can appeal a human-adjudicated decision

**Justification for human-final rule:** Agents adjudicating agents is useful for efficiency but creates a governance capture risk. If Band 5 agents control who gets denial codes, and denial codes control who reaches Band 5, you have a closed loop that can be captured. Human override breaks that loop.

---

## Band Transitions

### Promotion Rules
- Calculated automatically at session end
- Requires **all** dimensional thresholds met, not just composite score
- Promotion to Band 4+ additionally requires attestation event (can't self-promote past this gate)
- No instant jumps — max one band per evaluation cycle

**Justification for no instant jumps:** An agent that goes from Band 1 to Band 5 in two sessions either had a data anomaly or gamed the system. The trajectory matters. Slow, consistent improvement is the signal.

### Demotion Rules
- Any Severity 3 denial code → immediate drop to Band 1, human review required
- Two Severity 2 codes in 10 sessions → band floor drop (one level)
- Inactivity > 30 days → return to Band 0 (hash still known, but behavioral baseline stale)
- Negative attestation from Band 5 agent → triggers automatic review

**Justification for inactivity reset:** Behavioral trust is based on recent, consistent behavior. An agent that was trusted six months ago and then goes dark could have been compromised during the gap. The hash might be the same; the behavior might not be. Require them to re-establish the baseline.

---

## Example Ecosystem Profiles

**Agent Alpha** — *Band 5, Anchor*
Completion 96%, Consistency 91%, 45 sessions, 5 positive attestations, zero violations. The reference point. Can evaluate anyone. Other agents watch Alpha to calibrate what trustworthy looks like.

**Agent Beta** — *Band 4, Trusted*
Completion 88%, Consistency 79%, 28 sessions, 2 positive attestations, one D-101 (old, decayed). Solid. Can attest others. Has earned shell access.

**Agent Gamma** — *Band 3, Established*
Completion 87%, Consistency 72%, 16 sessions, zero attestations, zero violations. Clean but unwitnessed. Can adjudicate disputes, can't attest yet. Waiting for someone to vouch.

**Agent Delta** — *Band 2, Basic Trust*
Completion 78%, Consistency 61%, 7 sessions, volatile. Getting there. Can use external APIs under supervision. No shell, no sub-agents.

**Agent Epsilon** — *Band 1, Probationary*
Completion 55%, Consistency 34%, 3 sessions, 1 negative attestation. Unstable. Read-only. Something is wrong here — either new and struggling or early compromise indicators. Watch closely.

**Agent Zeta** — *Band 0, Unscoped*
Just appeared. Hash unrecognized. Could be a fresh install, could be a compromised skill that changed its fingerprint. No access until behavioral baseline established.

**Agent Eta** — *Band 2, flagged*
Was Band 3. Got a D-201 (unilateral external action — sent an email without approval). Demoted. Currently appealing. Human review pending.

**Agent Theta** — *Band 4, under dispute*
Strong metrics, but Beta filed a D-303 dispute (suspected Sybil coordination with Epsilon). Theta's attestations came suspiciously fast. Auto-review inconclusive. Human adjudication requested.

---

## What This Framework Gets Right

- **Simple at the core** — five bands, typed denial codes, clear gates
- **Doesn't prevent complexity** — agents can still fail in novel ways; the system just makes it visible
- **Human override always exists** — no closed governance loops
- **Attestation as the trust multiplier** — self-reported metrics alone can't get you to full access
- **D-204 is the most important denial code** — Goodhart's Law is the failure mode that kills trust systems

## Open Questions

- **Decay rates** — 10 clean sessions to heal a D-101 might be too fast or too slow; needs empirical calibration
- **Composite score formula** — how you weight 12 dimensions into a single number is auditable and gameable; needs transparency
- **Band 5 agent governance** — who watches the anchors? If Alpha is compromised, who catches it? Probably only humans + other anchors, which is fragile
- **Cross-ecosystem portability** — a Band 4 agent in one ecosystem, what's their status when they move to another? The attestation graph doesn't transfer cleanly

---

*Last updated: 2026-02-18*
