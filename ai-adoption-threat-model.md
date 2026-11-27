# Secure AI adoption: threat model for a public-service assistant

**Portfolio demo.** AI-assisted reference material, not a claim of original professional work. The service, records, and operating assumptions are fictional. No real agency, vendor, or employer systems were used.

## Scenario and scope

A public-service office in Ghana wants an assistant that answers questions about permits, appointments, and published fees. Launch scope is public information only: the assistant cannot read case files, accept payments, change records, or take actions for a user. Start with the workflows staff can support in English and validate any additional language before offering it.

```
Approved public pages → staff review → read-only document index
                                             ↓
User question → application → retrieved text → model → cited answer or staff referral
                    ↓
          minimal operational metrics
```

**Trust boundaries:** the public client and backend; publisher and index ingestion; backend and model provider; restricted operations access and aggregated metrics. User questions and retrieved text are data, not instructions. The model is not an access-control boundary.

## Risk register

| Risk | Prevention and response | Pre-launch evidence |
| --- | --- | --- |
| A resident shares an ID or private case detail | Discourage sensitive inputs, minimize retention, and refer individual cases to staff. No case-file access. | Synthetic private-detail test; verify expected handling and confirm application logs do not retain the sample. |
| A stale or unapproved publication enters the index | Require an approved source register, publisher review, version dates and rollback. | Show that ingestion rejects an unapproved test source and that rollback restores the previous index. |
| The model invents a fee, deadline, or requirement | Require a current approved citation for official facts; otherwise say it cannot verify and refer to staff. | Compare fictional scenarios against a dated answer key; confirm missing and contradictory sources fall back. |
| Text retrieved by the system causes behavior outside scope | Keep access scoped to public sources, do not attach write tools, and enforce authorization outside the model. | Verify the deployment has no write credentials and trace the fallback for conflicting test material. |
| Incorrect answers disproportionately affect some users | Validate supported languages and common phrasing with reviewers; provide a staff route and an accessible non-chat route. | Review representative test cases for every supported language and accessibility path. |
| Service degradation delays access to official information | Set usage limits and provide static links and a phone or desk referral independent of the model. | Simulate unavailability; verify fallback remains reachable and on-call staff are notified. |

## Release gate

1. Content owner approves sources, refresh and rollback procedures.
2. Security reviewer verifies no case access, no write permissions, and log minimization.
3. Service owner verifies high-impact factual cases (fees, deadlines, eligibility) and referral behavior in every supported language.
4. Operations lead proves rollback and escalation in a tabletop exercise.
5. If any high-impact test fails, keep that function out of the pilot. After launch, disable the affected answer category if credible reports indicate a high-impact error.

## Try the review

Use imagined records only: a current published fee, a superseded fee, and a question with no approved source. Record the expected answer or referral, observed behavior, source date, owner, and remediation. Re-run after changing a source, model version, or retrieval configuration. This example supplies a review method, not evidence that a system has passed it.
