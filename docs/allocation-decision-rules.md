# Allocation Decision Rules

This guide explains the decision sequence used by the demo staffing allocator. It is intended to help reviewers understand why a candidate is accepted or rejected for a shift.

## Evaluation sequence

For each open shift, evaluate candidates in this order:

1. **Role match** — the staff member must have the role required by the shift.
2. **Availability** — the staff member must be available for the shift.
3. **Required skills** — every skill listed by the shift must be present.
4. **Weekly-hours limit** — the assignment must not take the staff member above their configured maximum.
5. **Priority ordering** — process higher-priority shifts before lower-priority shifts.
6. **Candidate selection** — among eligible candidates, prefer the lowest current-hours-to-maximum-hours ratio.
7. **Deterministic tie-break** — use staff ID to make otherwise equal choices repeatable.

## Explaining an outcome

A useful allocation explanation should identify:

- the shift and its required role/skills;
- the candidate checks that passed;
- the specific constraint that rejected an ineligible candidate; and
- why the selected candidate ranked ahead of other eligible candidates.

For an unfilled shift, report the unmet requirement or constraint rather than returning an unexplained empty assignment.

## Safety and scope

This repository is a synthetic-data portfolio demo, not an operational healthcare staffing system. Before any real-world use, qualified people would need to validate credentials, privacy and security controls, labor rules, rest periods, fairness, and all organization-specific policies. Human review remains necessary.

## Reviewer checklist

- [ ] Role and skill requirements are validated.
- [ ] Availability is checked before assignment.
- [ ] Weekly-hours limits cannot be bypassed.
- [ ] Priority and tie-breaking behavior are deterministic.
- [ ] Rejected candidates and unfilled shifts have understandable reasons.
- [ ] Tests cover both successful assignments and constraint failures.
