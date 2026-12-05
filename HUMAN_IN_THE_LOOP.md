# Human-in-the-Loop Policy: Balance Sheet Reconciliation Agent

## Purpose

This document says where a person must review or approve work in Balance Sheet Reconciliation Agent, and what the agent must never do on its own.

## Scope

Account Reconciliation, Exception Management and Rec Package agents, covering Bank, AR, Prepaids, Fixed Assets, AP, Accruals, Deferred Revenue, Intercompany and Long-Term Debt.

## Decision authority

| Decision | Agent alone? | Human required |
|---|---|---|
| Tie GL balances to support and list reconciling items | Yes | Preparer review |
| Age and classify exceptions | Yes | Reviewer review |
| Assemble the rec package | Yes | Controller sign-off |
| Propose an adjusting entry | Proposal only | Controller approval |
| Approve or sign off a reconciliation | No | Named preparer and reviewer |
| Change thresholds or account mapping | No | Controller |

## What the agent must never do autonomously

1. Sign off or approve a reconciliation.
2. Post an adjusting journal entry.
3. Clear or write off a reconciling item.
4. Change thresholds in `config/thresholds.yaml` or the account map.

## Human review checkpoints

- [ ] Before any rec is marked complete
- [ ] Before any proposed entry is booked
- [ ] Before the rec package is distributed
- [ ] After any config change

## Data note

All data in this repo is synthetic. Before pointing this agent at real data, review `SECURITY.md` or `PRIVACY.md` where present, and confirm who owns approval for each decision above.

## Review

Review this policy whenever the agent gains a new capability, connects to an external system, or is scheduled to run unattended.
