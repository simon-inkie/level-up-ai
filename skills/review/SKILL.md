---
name: review
description: Run an independent code, specification or package review. Use when briefing a reviewer, judging a review report in fresh context, or verifying scoped fixes.
---

# Review

The reviewer finds and describes problems. A separate judge triages every finding and gives the verdict. Both use the same revision or snapshot.

## Review scope

Name the base and head or the reviewed artefact, the intended behaviour and any project-specific threat model. By default, cover intended users and operators, ordinary input and failures, accidental overlap between instances, and untrusted callers on public interfaces.

For a spec or package review, the reviewed snapshot or tarball replaces `<base>..<head>`.

Review the diff or artefact and trace the callers and dependencies needed to assess the behaviour in scope. Identify whether each finding was introduced by the change, became reachable through it, or was already reachable independently. Record an unknown origin when the available evidence cannot establish it.

In a full review of a first public release, cover every public interface. For a new security boundary, cover every interface that crosses it. In both cases, trace failure and recovery paths and check upgrades from earlier supported data where applicable. Use the same pass cap.

### Risk zones

Risk zones are the parts of this project where failure is costly or irreversible.

1. If the project has a `RISKS.md` or a risk section in `AGENTS.md` or `CONTRIBUTING.md`, list the zones and files in scope. Keep project risk notes to 3 to 6 invariants. Each states what must never break, names the paths or symbols that own it, and gives one check.
2. Otherwise, flag in-scope material in any of the following categories.
   - **Irreversible or destructive operations.** Deletion, overwrites, migrations, format changes and dry-run bypasses.
   - **External effects.** Network requests, messages, process control, public APIs and package publishing.
   - **Shared state and persistence.** Concurrent access, locks, checkpoints, crash recovery and user-authored files.
   - **Trust, secrets and cost boundaries.** Permissions, sandboxes, credentials and unbounded calls to metered services.

Trace the behaviour in scope end to end through flagged files or artefacts, including rare but plausible timing or configuration. Verify that tests for critical guards would fail if the guard were removed. Report gaps in that evidence. Add any missed files or sections to the risk-zone list and give a one-line reason for each flagged item you omit.

### Standard edge cases

Apply this checklist to the behaviour in scope wherever relevant.

1. The main path works end to end with default configuration.
2. First run, empty state and missing optional configuration or files.
3. Invalid or unusual input, including empty or long values, Unicode and spaces in paths.
4. One dependency fails, times out or returns partial output. Check that earlier state is preserved where expected.
5. A user retries or reruns an operation. Check for duplicate effects.
6. Two ordinary instances or operations overlap on shared resources.
7. The process stops mid-operation and restarts. Check recovery and data integrity.
8. Existing data, configuration and callers still work after an upgrade.
9. Tests for core behaviour would fail if that behaviour broke.
10. Errors propagate to the caller and the command or interface reports failure accurately.

## Reviewer

Use stable IDs. For each finding, give the location (`file:line` where applicable), risk zone if any, actor, actual trigger, failure and impact. Label the evidence reproduced, traced or inferred and cite the test, command or code path. Give likelihood and severity with a short reason, the finding's origin, and a possible fix when clear. Summarise coverage and evidence gaps. Leave dispositions and the verdict to the judge.

```text
REVIEW <diff range, snapshot or tarball>, <full review or verification>, pass <n> of at most 3.
Intended behaviour <criteria> and threat model <project notes or default>.
Scope <behaviour under review> and risk zones <zones and files, with exclusions explained>.
For a full review, apply the checklist and risk-zone checks.
For verification, use the prior FIX rows and the changes between the previous and current revisions or artefacts. Follow the verification scope below.
Return findings, evidence and coverage using the Reviewer section. Leave the verdict to the judge.
```

## Judge

Use a fresh context for every judgement. Supply the artefacts, review report and prior judgements, and withhold the reviewer's and implementer's working conversations. Prefer a different model family from the reviewer when available.

Check each in-scope trigger and path against the reviewed revision or artefact. Rate likelihood and severity independently. Group findings by root cause and keep their original IDs visible.

| Likelihood | S1 Critical | S2 Major | S3 Minor |
| --- | --- | --- | --- |
| L1 Routine | FIX | FIX | TICKET |
| L2 Plausible in ordinary use | FIX | FIX | TICKET |
| L3 Rare but plausible | TICKET | TICKET | TICKET |

L1 covers the default or common path. L2 covers normal failures, options or actor behaviour. L3 requires unusual but in-scope conditions. S1 covers data loss or corruption, unintended irreversible effects or breaches of a trust boundary. S2 covers broken core behaviour or materially wrong results. S3 covers limited, recoverable failures and minor defects.

Apply rule 4 to confirmed fix regressions. For other findings, use the first applicable rule below, then the table.

1. **NOT-REAL** requires a guard that prevents the scenario, an absent trigger with evidence of where you looked, a misread line, or a threat-model clause excluding the scenario. Cite the evidence. Low likelihood alone is insufficient.
2. **TICKET** for a new, unconfirmed finding or a defect already reachable independently of the change. A finding is unconfirmed if the judge checks the reported trigger and path and can neither reproduce nor trace the failure. Record what would confirm it.
3. **DESIGN** when a resolved finding recurs or a targeted fix closes one finding while another confirmed finding from the same underlying mechanism persists. Explain the design change needed.
4. **FIX** for a confirmed regression introduced by a fix or a confirmed L3/S1 finding that threatens a risk zone's critical behaviour. Keep incomplete fixes and fixes whose closure could not be verified open as FIX under their original IDs.

FIX calls for action in this change. TICKET calls for separate follow-up. Flag confirmed regressions on any row. Give a checkable reason for every row and rating or table override. Cite a location at the reviewed revision, a test or command with its result, or a quoted requirement with its source.

```text
JUDGE <reviewed revision or artefact>, pass <n>, in fresh context.
Inputs <review artefacts, review report, criteria, threat model, risk zones, prior judgements>.
Check triggers and impact independently. Group by root cause and retain the finding IDs.
Return a Markdown table with ID(s) | L/S | disposition | checkable reason | next action.
List counts by disposition, the previous open FIX count if available, any regression or scope creep, and one verdict.
```

### Worked example

**Finding F1 (`settings.py:42`)**. An operator saves updated settings. If the write fails after the file is opened, the existing settings are lost. The risk zone is shared state and persistence. Traced through `save_settings`, where the change opens the existing file in write mode before writing the replacement. L2 because writes can fail in ordinary use. S1 because the previous settings are lost. Write to a temporary file and replace the original after the write succeeds.

| ID(s) | L/S | Disposition | Checkable reason | Next action |
| --- | --- | --- | --- | --- |
| F1 | L2/S1 | FIX | `settings.py:42` truncates the original before the write can fail. | Replace only after a successful write and verify that a failed write preserves the original. |

## Fixes, verification and verdict

Run one full review and at most two verification passes. Each pass counts, including a rerun on the same revision. After each pass, send the report to a fresh judge.

The implementer changes only what the open FIX rows require, including any reverts they call for.

The reviewer verifies each prior FIX row against the new revision or artefact and cites evidence for its status. Limit regression checks to the fix diff or artefact changes and the behaviour they affect. Leave untouched code out of the audit and keep TICKET and NOT-REAL rows closed. Flag scope creep by citing edits that no FIX row calls for.

The judge checks the verification evidence, determines which FIX rows close and keeps TICKET and NOT-REAL dispositions closed. For scope creep, add a FIX row to revert it when a safe revert is possible. Escalate to the owner when it cannot be safely reverted or no pass remains.

The judge gives one verdict, in this order.

1. **ESCALATE TO OWNER** on a DESIGN row, a decision that would change agreed scope or guarantees, or scope creep that cannot be safely reverted. Escalate if FIX rows remain and no passes are left. Also escalate if the open FIX count stayed flat or rose since the previous pass, unless the latest pass confirmed a fix regression or called for a new scope-creep revert. End the loop and give the owner the evidence, open rows and proposed next step.
2. **FIX THEN VERIFY** if FIX rows remain and another verification pass is available. Give a confirmed regression found during verification or a newly required revert one fix round followed by that pass.
3. **ACCEPT** if no FIX or DESIGN rows remain and no escalation applies. Record TICKET rows for follow-up.
