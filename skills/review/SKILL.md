---
name: review
description: Run an independent code, specification or package review that finds and describes problems. Use when briefing a reviewer or running a review or verification pass. The verdict belongs to a separate judge (see the judge skill).
---

# Review

The reviewer finds and describes problems. It gives no verdict: no accept or reject, no fix or ticket call, no blocker labels. Every review report goes to a judge in a fresh context, using the `judge` skill (`skills/judge/SKILL.md`), on the same revision or snapshot.

## Review scope

Name the base and head or the reviewed artefact, the intended behaviour and any project-specific threat model. By default, cover intended users and operators, ordinary input and failures, accidental overlap between instances, and untrusted callers on public interfaces.

For a spec or package review, the reviewed snapshot or tarball replaces `<base>..<head>`.

Review the diff or artefact and trace the callers and dependencies needed to assess the behaviour in scope. Identify whether each finding was introduced by the change, became reachable through it, or was already reachable independently. Record an unknown origin when the available evidence cannot establish it. List problems in untouched code under "Pre-existing", one line each, unless the change makes them newly reachable.

In a full review of a first public release, cover every public interface. For a new security boundary, cover every interface that crosses it. In both cases, trace failure and recovery paths and check upgrades from earlier supported data where applicable.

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

Leave out hostile processes running as the same user, power loss, double faults and clock skew unless the threat model admits them. Give anything out of scope one line under "Noticed, not pursued".

## Rating scales

The reviewer rates each finding. The judge rates it again independently.

- **L1 Routine.** The default or common path.
- **L2 Plausible in ordinary use.** Normal failures, documented options, the edge cases above, or an anonymous caller on a public interface.
- **L3 Rare but plausible.** Unusual but in-scope timing or configuration. Inferred evidence with no named trigger is at most L3.
- **S1 Critical.** Data loss or corruption, unintended irreversible effects, or a breached trust boundary.
- **S2 Major.** Broken core behaviour or materially wrong results, including reporting success on failure.
- **S3 Minor.** Limited, recoverable failures and minor defects.

## Finding format

```text
ID: R<pass>-<n>, stable across passes
Location: file:line, or the section of the artefact
Zone: <risk zone or none>
Scenario: actor, a trigger that exists today (route, command, schedule or call), what goes wrong, what the user sees or loses
Evidence: reproduced | traced | inferred, citing the test, command or code path
Likelihood: L1 to L3, one line of reasoning
Severity: S1 to S3, one line of reasoning
Origin: introduced | made reachable | pre-existing | unknown
Fix: one line if clear, size S (local, under about 30 lines) | M | L (design change)
```

End the report with "Noticed, not pursued", "Pre-existing" and at most five lines on coverage and evidence gaps.

### Example

```text
ID: R1-1
Location: settings.py:42
Zone: shared state and persistence
Scenario: an operator saves updated settings; if the write fails after the file is opened, the existing settings are lost
Evidence: traced through save_settings, which opens the existing file in write mode before writing the replacement
Likelihood: L2, writes can fail in ordinary use
Severity: S1, the previous settings are lost
Origin: introduced
Fix: write to a temporary file and replace the original after the write succeeds, size S
```

## Briefs

Run one full review and at most two verification passes. Every pass counts, including a rerun on the same revision by a fresh reviewer.

### Full review

```text
REVIEW <diff range, snapshot or tarball>, full review, pass 1 of at most 3.
Intended behaviour <criteria> and threat model <project notes or default>.
Scope <behaviour under review> and risk zones <zones and files, with exclusions explained>.
Apply the standard edge cases and the risk-zone checks.
Return findings in the finding format, then "Noticed, not pursued", "Pre-existing" and coverage.
Give no verdict and no fix or ticket call. Do not edit code or write files.
```

### Verification pass

```text
REVIEW <new revision>, previous pass reviewed <old revision>, verification, pass <n> of at most 3.
Attached: the judge's table from pass <n-1>. The fix diff is <old>..<new>.
1. For each FIX row, report FIXED | PARTLY | NOT FIXED with a file:line, test or reproduction.
2. Review only the fix diff and the behaviour it affects for regressions, with the same edge cases and zone checks.
3. Cite any edit that no FIX row calls for as scope creep.
4. Leave TICKET and NOT-REAL rows closed unless you can reproduce one.
5. Skip untouched code. Report a new finding outside the fix diff only at L1 or L2 and S1 or S2, and say why pass 1 missed it.
Use the finding format with IDs R<n>-<k>. Give no verdict. Do not edit code or write files.
```

Send every report, including verification reports, to a fresh judge using the `judge` skill.
