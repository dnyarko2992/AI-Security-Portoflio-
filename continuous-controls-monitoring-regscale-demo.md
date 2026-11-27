# From cloud evidence to a reviewable control decision

**AI-assisted portfolio demo.** An independent, fictional workflow inspired by RegScale’s public material on continuous controls monitoring. It is not affiliated with RegScale, does not call a RegScale API, and has not been tested in a RegScale tenant or certified for FedRAMP. Account names, timestamps and observations below are synthetic.

## Problem

An assessment team receives a monthly screenshot that says cloud storage is protected. It does not tell the assessor whether every in-scope account was queried, whether a collection job broke, or who will fix a failing control. This demo treats evidence freshness, collection coverage and the control result as three separate facts.

## Workflow

1. **Scope:** Maintain an approved account inventory and one owner per account. The fictional scope is `prod-shared`, `prod-data` and `prod-app`; development accounts are excluded and documented.
2. **Collect:** Use a dedicated read-only collector. Record source, collection time (UTC), account, rule version and completeness. Save sanitized raw records in access-controlled storage; record a SHA-256 digest for change detection, not as proof the source was trustworthy.
3. **Evaluate:** For each in-scope account, check whether the fictional organization’s rule requiring centralized public-access protections for object storage is met. The demo freshness window is 24 hours, not a FedRAMP requirement. Report confirmed failures even if another account is missing. Never treat stale or missing evidence as a pass.
4. **Review:** An assessor confirms scope coverage, inheritance and applicability. A control owner can propose remediation or document an approved, time-bound exception. Automation does not close findings or make an authorization decision.
5. **Retest:** Collect new evidence after remediation. Close only when the reviewer confirms fresh passing evidence for the implicated scope and retains the prior finding and decision history.

## Illustrative run

Review time: 2026-11-27 16:00 UTC. Rule version: `storage-public-access-v1`.

| Account | Collected (UTC) | Observation | Decision |
| --- | --- | --- | --- |
| prod-shared | 2026-11-27 13:10 | All required protections present | Pass |
| prod-data | 2026-11-27 13:11 | One required protection disabled | Fail; open finding |
| prod-app | 2026-11-26 12:00 | Last snapshot passed; now 28 hours old | Unknown; renew evidence |

**Roll-up:** One pass, one fail, one unknown. Fresh evidence coverage is 2/3. The control is not ready for sign-off; fix the known failure and investigate the stale collector separately. As an illustrative mapping, the observations could support selected least-functionality or information-flow assessment objectives, but never automatically satisfy all requirements of a mapped control.

### Fictional remediation record

- **Finding CCM-001:** `prod-data` did not meet the internal rule. Cloud platform owns remediation. Attach the affected observation and its scope.
- **Milestones:** Confirm configuration and expected exceptions; restore approved protection through change control; collect fresh evidence; obtain assessor closure.
- **Separate monitoring issue CCM-002:** Restore evidence collection for `prod-app`. Closing the collection issue does not close the control finding. An expired exception triggers a new review rather than auto-closing either item.

## How this would fit into OSCAL

In NIST OSCAL terms, use the SSP for the system boundary and control implementation; the assessment plan for the objective, scope and procedure; assessment results for observations, findings and relevant evidence references; and the POA&M for remediation tracking. Preserve stable references between records. This demo is a workflow sketch, not an OSCAL export or a schema-validation claim.

## Review criteria

- Replaying identical evidence does not duplicate the finding.
- Failed collection makes the affected account unknown even if its previous status was pass.
- An approved exception has an owner, scope and expiration and is reported separately from an ordinary pass.
- A confirmed finding stays open until fresh evidence and human review support closure.
- An assessor can trace each decision back to its source, time, scope, rule version and reviewer.

## References

- [RegScale: Continuous Controls Monitoring Built on OSCAL](https://regscale.com/continuous-monitoring-built-on-oscal/)
- [NIST: Open Security Controls Assessment Language](https://pages.nist.gov/OSCAL/)
