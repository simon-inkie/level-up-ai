---
name: judge
description: Independently triage the findings in a review report and decide what happens next. Use when judging a review or verification report in fresh context. Decides fix now, ticket, not real or design per finding, then accept, fix, reroute, park, escalate or halt for the unit.
---

# Judge

The reviewer finds and describes problems (see the `review` skill). The judge decides which findings block acceptance and what the unit does next. Block acceptance on defects that real users or normal operators can hit, and ticket other confirmed findings for follow-up.

## Independence

- Use a fresh context for every judgement. The judge is never the builder and never the reviewer.
- Prefer a different model family from the reviewer when available. Disclose it in the output if the judge shares a family with the builder.
- Brief the judge with the artefacts and the question: the reviewed revision or artefact, the review report, the acceptance criteria, the threat model, the risk zones and prior judgements. Never supply the builder's justification, rebuttals, working conversations, the budget spent or pressure to ship. If given any of these, ignore them and say so in one line.
- Record one judgement per revision and pass.

If independence fails, return HALT with the reason `judge_independence_violated` and stop.

## Stage A: each finding

1. Group findings by root cause and keep their original IDs visible. Report merges and splits.
2. Find each trigger in the product and read its path at the reviewed revision or artefact.
3. Rate likelihood and severity yourself, using the scales in the `review` skill, and explain any disagreement with the reviewer.

### Base table

| Likelihood | S1 Critical | S2 Major | S3 Minor |
| --- | --- | --- | --- |
| L1 Routine | FIX | FIX | TICKET |
| L2 Plausible in ordinary use | FIX | FIX | TICKET |
| L3 Rare but plausible | FIX if size S, otherwise TICKET | TICKET | TICKET |

### Modifiers

Apply in order after the table.

1. **Risk zone.** L3 S1 that threatens a risk zone's critical behaviour is FIX at any size.
2. **Regression of an earlier fix.** A confirmed regression introduced by a fix is FIX on any row. If the earlier fix addressed a TICKET-class finding, mark it for revert.
3. **Pre-existing and still outside the change's reach.** TICKET for this unit. Flag an L1 or L2 S1 for a separate, urgent fix.
4. **Design signal.** DESIGN when a resolved finding recurs, the fix is size L, or a targeted fix closes one finding while another from the same mechanism persists. Explain the design change needed.
5. **Claim mismatch.** When code fails a documented claim at L3, prefer narrowing the claim to adding code. Narrowing an owner-approved claim is a stop-list item.
6. **Unconfirmed.** If you can neither reproduce nor trace the reported failure, TICKET and record what would confirm it.

### Dispositions

- **FIX** now, in this change. Keep incomplete fixes, and fixes whose closure could not be verified, open as FIX under their original IDs.
- **TICKET** for separate follow-up.
- **NOT-REAL** only with a guard that prevents the scenario (`file:line`), an absent trigger with where you looked, a misread line, or a quoted threat-model clause excluding it. Unlikely, edge case, theoretical, narrow window or acceptable risk are insufficient alone.
- **DESIGN** when the mechanism needs redesign rather than another patch.

Give every row a reason a second reader can check in five minutes: a location at the reviewed revision, a test or command with its result, or a quoted requirement with its source.

## Stage B: what the unit does next

Apply the first matching rule.

1. **HALT** if a kill switch is set, a secret is found or a test has been weakened.
2. **ESCALATE** to the owner for any stop-list item. Give the evidence, open rows, options and a preferred next step.
3. **PARK** when a hard budget is spent (passes, tokens, spend or elapsed time).
4. **REROUTE** to design on a DESIGN row, when the open FIX count stays flat or rises between passes, or when at least half of a pass's new FIX rows are regressions from the previous fixes. Prefer, in order, redesign, revert the fix diff, a different model family, splitting the work, then park.
5. **FIX** if FIX rows remain and a verification pass is available. The builder changes only what the FIX rows require, including reverts. Scope creep gets a FIX row to revert it when a safe revert is possible.
6. **ACCEPT** when only TICKET and NOT-REAL rows remain. Record the TICKET rows for follow-up in the same step.

### Pass caps

One full review and at most two verification passes. Every pass counts, including a rerun by a fresh reviewer on the same revision. If FIX rows remain after the last pass, ESCALATE. A second full review needs the owner's approval.

## Owner-only stop list

Ask the owner only for these.

1. **Irreversible or external action.** Merge to the default branch, deploy, write to or migrate production data, send outside the team, publish, force-push, delete remote data or grant access.
2. **Spend or money.** Spend beyond the agreed budget, or any live money movement.
3. **Unresolved critical risk.** A risk-zone S1 left as TICKET or NOT-REAL under dispute, or with no responses left.
4. **Missing prerequisite.** A required credential, access or service is unavailable.
5. **Change to an owner-approved decision.** Threat model, acceptance criteria, a promised guarantee, the licence or user-facing wording. Narrowing a promise counts.
6. **Conflicting approved sources.** Two approved sources disagree and the choice changes behaviour. Quote both.

## Brief and output

```text
JUDGE <reviewed revision or artefact>, pass <n>, in fresh context.
You are independent of the builder and the reviewer.
Inputs <review report, artefacts, criteria, threat model, risk zones, prior judgements>.
Check triggers and impact yourself. Group by root cause and keep the finding IDs.
Return a Markdown table: ID(s) | L/S | disposition | checkable reason | next action.
Then counts by disposition, the previous open FIX count, any regression or scope creep, stop-list items, and one next action.
Do not edit code or write files.
```

### Example

| ID(s) | L/S | Disposition | Checkable reason | Next action |
| --- | --- | --- | --- | --- |
| R1-1 | L2/S1 | FIX | `settings.py:42` truncates the original before the write can fail. | Replace only after a successful write and verify that a failed write preserves the original. |

When a TICKET or NOT-REAL finding later affects a user, add it as an example and record what the judgement got wrong.
