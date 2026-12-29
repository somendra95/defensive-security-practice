# Defensive security casebook

> Independent, AI-assisted practice using fictional records. These materials do not represent a completed course, assessment, certification or platform credit from TryHackMe, Hack The Box or OWASP.

[Case index](README.md#case-index) · [Interactive file](index.html)

Pick two records and a decision in each case. Write a short handover before opening the worked example. Case times are local to each scenario unless an offset is shown.

## SOC 01. A new destination

**Network traffic analysis**

At 09:10, a workstation contacted a destination it had never used before. A change ticket covers a software update between 09:00 and 09:30. The shift lead wants to know whether to close the alert.

**Which two records link the connection to the planned update?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | 09:09 | DNS log | WS-14 resolved updates.example to 192.0.2.24. |
| 2 | 09:10 | Flow log | WS-14 opened an encrypted connection to 192.0.2.24. The client used process 482. |
| 3 | 09:10 | Inventory | WS-14 belongs to the finance team. A separate machine has the same operating system. |
| 4 | 09:10 | Endpoint log | On WS-14, process 482 is the approved updater. Its job matches change CH-27. |

- **A** · Close because the destination name sounds familiar.
- **B** · Document the approved update and close this alert.
- **C** · Escalate every first-time connection immediately.

<details>
<summary>Show the worked example</summary>

**Records 2 and 4 · Decision B**

The flow identifies the process on WS-14. The endpoint event ties that same process to the approved change. The DNS result helps with context but cannot establish the process identity.

The host, process, time and change record agree. The conclusion applies to this event.

**Example handover**

WS-14 contacted 192.0.2.24 at 09:10 through the approved updater for CH-27. Close this alert and retain the two matching records.

</details>

[Back to index](README.md#case-index)

## SOC 02. The silent workstation

**Log availability**

Host WS-08 looks quiet in the monitoring dashboard. Its last searchable event arrived at 10:15. You need to distinguish missing evidence from a genuinely idle host.

**Which two records best explain the gap in the dashboard?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | 10:30 | Endpoint log | WS-08 recorded eight local events in the last five minutes. |
| 2 | 10:31 | Queue monitor | The WS-08 forwarder has 114 unsent records. Last delivery was at 10:15. |
| 3 | 10:32 | Dashboard | No high-severity alerts appear for WS-08. |
| 4 | 10:32 | Asset list | WS-08 is assigned to the training room. |

- **A** · Close the review because there are no severe alerts.
- **B** · Classify the host as compromised.
- **C** · Report a delivery gap and request a controlled replay.

<details>
<summary>Show the worked example</summary>

**Records 1 and 2 · Decision C**

Local events show the machine is active. The unsent queue explains why those records have not reached the dashboard.

Restore delivery, preserve the queue and reconcile received events before closing the gap.

**Example handover**

Visibility for WS-08 is incomplete after 10:15. Ask the logging team to restore forwarding, preserve queued records and confirm the missing interval is searchable.

</details>

[Back to index](README.md#case-index)

## SOC 03. Two clocks, one event

**Timeline reconstruction**

A support ticket and a service log appear to disagree about when an export finished. The service uses UTC. The support desk uses India Standard Time (UTC+05:30). All records refer to the same day.

**Which records describe the same export at the same instant?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | 08:42 UTC | Service | Export E-51 completed on worker 3. |
| 2 | 14:12 IST | Support | Export E-57 completed on worker 3. |
| 3 | 14:12 IST | Support | Export E-51 completed on worker 3. |
| 4 | 08:42 IST | Support | Export E-51 entered the queue. |

- **A** · Record one completion at 14:12 IST.
- **B** · Record two completions because the clock readings differ.
- **C** · Merge all reports from worker 3.

<details>
<summary>Show the worked example</summary>

**Records 1 and 3 · Decision A**

08:42 UTC plus 5 hours 30 minutes is 14:12 IST. Only the completion for E-51 matches both the time and event type.

The export identifier, event type and converted time all match.

**Example handover**

Export E-51 completed once at 08:42 UTC / 14:12 IST. Preserve the original timestamps and use one time zone in the incident timeline.

</details>

[Back to index](README.md#case-index)

## SOC 04. An unresolved file alert

**Incident escalation**

A file alert appears on a shared workstation. The normal procedure is to escalate when a protective action fails and the file is still present. The file has not been analysed.

**Which records show that the escalation condition is met?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | 11:02 | Alert | The scanner assigned a medium-confidence warning to file F-20. |
| 2 | 11:03 | Action log | The endpoint agent could not quarantine F-20. The action ended in an error. |
| 3 | 11:04 | Activity log | The workstation user opened the help page. |
| 4 | 11:05 | Inventory | The latest inventory still lists F-20 on the affected device. |

- **A** · Mark the file as confirmed malware.
- **B** · Close the alert because an action was requested.
- **C** · Escalate with the failed action and current file status.

<details>
<summary>Show the worked example</summary>

**Records 2 and 4 · Decision C**

The action result establishes the failure. The later inventory confirms the file remains on the machine. The alert severity alone cannot answer the containment question.

Include the error and latest inventory, and leave the file classification open.

**Example handover**

F-20 remains present after quarantine failed at 11:03. Escalate to the incident handler for approved containment and analysis. Classification remains open.

</details>

[Back to index](README.md#case-index)

## SOC 05. A burst of notifications

**Alert correlation**

The duty phone shows three notifications in 30 seconds. You are reconciling the incident queue before handover. Your process groups delivery retries under their original source event.

**Which two notifications belong to the same source event?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | 16:00:04 | Notification A | Host WEB-2, source EVT-41, delivery attempt 1. |
| 2 | 16:00:09 | Notification B | Host WEB-2, source EVT-42, delivery attempt 1. |
| 3 | 16:00:24 | Notification C | Host WEB-2, source EVT-41, delivery attempt 2. |
| 4 | 16:01:00 | Dashboard | The system recorded three deliveries in the last minute. |

- **A** · Group A and B because they occurred close together.
- **B** · Group A and C. Keep B separate.
- **C** · Close all three because retries are expected.

<details>
<summary>Show the worked example</summary>

**Records 1 and 3 · Decision B**

The source event is stable across delivery attempts. A and C share EVT-41, while B refers to EVT-42.

The matching host and source event identify a delivery retry.

**Example handover**

Three notifications represent two distinct events on WEB-2. Link A and C to EVT-41, retain their delivery history and investigate EVT-42 separately.

</details>

[Back to index](README.md#case-index)

## A01. Who can approve a refund?

**Access control**

The refund team is retiring temporary permissions. Company policy allows only current finance approvers to approve refunds. You are reviewing a planned access change.

**Which two records determine whether the old grant still belongs?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Policy | Finance owner | Only current members of the Approvers group may approve a refund. |
| 2 | Roster | Support lead | U-17 is still employed in customer support. |
| 3 | Grant | Access register | User U-17 left Approvers yesterday but still has a direct refund approval grant. |
| 4 | Review | Ticketing | The next quarterly report is due Friday. |

- **A** · Keep the grant until the next quarterly review.
- **B** · Ask for a second manager to receive email notifications.
- **C** · Request removal of the obsolete grant and verify effective access.

<details>
<summary>Show the worked example</summary>

**Records 1 and 3 · Decision C**

The owner defines eligibility. The grant record shows a direct permission that outlived group membership.

Have the access owner reconcile permissions with the current group and record the outcome.

**Example handover**

Ask the finance access owner to remove U-17’s residual approval grant, confirm effective access and attach the result to the review.

</details>

[Back to index](README.md#case-index)

## A02. A production exception

**Configuration review**

An operations team is reviewing the settings of a customer support application. The production baseline permits standard diagnostics only. Time-limited exceptions are recorded separately.

**Which two records justify a configuration correction today?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Current | Production | Detailed request logging is enabled in the live environment. |
| 2 | Expired | Exception register | The temporary approval for detailed logging ended yesterday. No renewal exists. |
| 3 | Current | Test environment | Detailed logging is permitted in the isolated test environment. |
| 4 | Current | Capacity report | The logging volume is below the quota. |

- **A** · Restore the production baseline and review the affected period.
- **B** · Raise the storage quota.
- **C** · Treat test approval as an extension for production.

<details>
<summary>Show the worked example</summary>

**Records 1 and 2 · Decision A**

The production setting is still active after its exception expired. Test settings and spare storage do not extend that approval.

Return to approved settings and ask the data owner to assess handling of existing logs.

**Example handover**

Return production to standard diagnostics under change control. Document the end of the exception and review retained records with the data owner.

</details>

[Back to index](README.md#case-index)

## A03. A component changes hands

**Software supply chain**

Release policy requires a recorded owner and a reviewed source for every third-party component. A package has changed publisher. You are checking the release paperwork.

**Which two records determine the release decision?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Build | CI dashboard | The application compiled successfully. |
| 2 | Inventory | Component register | The proposed package now comes from publisher B. The approval covers publisher A only. |
| 3 | Testing | QA report | The existing user interface tests all passed. |
| 4 | Approval | Release register | No review of publisher B or its distribution source is recorded. |

- **A** · Proceed because compilation succeeded.
- **B** · Hold the component change for a source and ownership review.
- **C** · Declare the new publisher malicious.

<details>
<summary>Show the worked example</summary>

**Records 2 and 4 · Decision B**

The inventory shows what changed. The release register shows that the new publisher and source have not received the required review.

Resolve the missing evidence before including the change in a release.

**Example handover**

The component changed publishers. Pause the change, assign a reviewer and update the approved inventory once evidence is available.

</details>

[Back to index](README.md#case-index)

## A04. The archive copy

**Data protection**

A records team is reviewing the storage of confidential reports. The data owner requires managed encryption for every retained copy, including temporary archives.

**Which two records show where the requirement still needs attention?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Register | Classification | Archive AR-2 contains retained confidential reports. |
| 2 | Primary | Storage report | Managed encryption is active for the live reporting database. |
| 3 | Archive | Storage report | AR-2 is marked unencrypted. No compensating protection is recorded. |
| 4 | Schedule | Backup team | AR-2 was copied at the approved time. |

- **A** · Ask the data owner to restrict access and move AR-2 to approved protected storage.
- **B** · Accept the primary database report for all copies.
- **C** · Delete the archive immediately.

<details>
<summary>Show the worked example</summary>

**Records 1 and 3 · Decision A**

The classification establishes the protection requirement for this copy. Its own storage report shows that the requirement is unmet.

Follow the retention process, then confirm the archive protection in the storage report.

**Example handover**

Keep AR-2 under controlled access, arrange approved encryption through the storage team and obtain a new protection report without changing retention.

</details>

[Back to index](README.md#case-index)

## A05. A safer report filter

**Keeping data separate from queries**

The reporting team is choosing a design for a new search filter. Its engineering standard requires the database library to treat user-entered search terms as data.

**Which two design records show that the requirement is met?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Interface | Design note | The browser suggests common search terms. |
| 2 | Service | Design note | The service selects a fixed, reviewed statement for each report. |
| 3 | Display | Design note | The interface limits how much text appears in the results table. |
| 4 | Database | Library contract | Search terms are supplied through the library’s separate parameter bindings. |

- **A** · Approve the browser suggestions as the main control.
- **B** · Accept the result display limit as the control.
- **C** · Approve the fixed statement and separate value bindings.

<details>
<summary>Show the worked example</summary>

**Records 2 and 4 · Decision C**

A fixed statement supplies the query structure. Parameter binding supplies the search term independently. Both records support the design decision.

The service design and library contract together establish the intended separation.

**Example handover**

Record the fixed report statements and bound values as the approved design. Ask engineering to retain review evidence when a new report is added.

</details>

[Back to index](README.md#case-index)

## A06. Two people, one approval

**Secure workflow design**

The payments team requires two different people for a high-value refund. The review concerns whether the proposed workflow enforces separation of duties.

**Which two records decide whether this design can be approved?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Policy | Payments owner | A second person must approve a high-value refund. |
| 2 | Workflow | State model | The only transition condition is that the reviewer has an approver role. The originator is not compared. |
| 3 | Copy | Interface | The confirmation page reminds users to seek independent review. |
| 4 | Analytics | Dashboard | Median review time was three minutes last quarter. |

- **A** · Approve because the workflow includes two screens.
- **B** · Require a distinct reviewer in the approval rule before sign-off.
- **C** · Use a longer review timer.

<details>
<summary>Show the worked example</summary>

**Records 1 and 2 · Decision B**

The policy requires distinct people. The proposed state transition records a role check but has no distinct-person rule.

Make the two-person requirement part of the workflow itself and retain both identities in its audit history.

**Example handover**

Return the design to the workflow owner. Require separate originator and reviewer identities for these approvals and document the acceptance criteria.

</details>

[Back to index](README.md#case-index)

## A07. The identity check

**Authentication assurance**

An internal console is entering service. The operations team requires multi-factor authentication for every staff sign-in. You need assurance that the requirement applies to the console.

**Which two records provide the strongest evidence of coverage?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Roster | Training | Every member attended the access briefing. |
| 2 | Policy | Identity service | The enforced multi-factor policy covers all staff sign-ins to this console with no listed exclusions. |
| 3 | Record | Access review | A sample console sign-in records successful verification of both factors under the enforced policy. |
| 4 | Survey | Service desk | Most staff reported no issues signing in. |

- **A** · Record the policy scope and sample evidence, then continue routine monitoring.
- **B** · Declare every historical sign-in verified by the sample.
- **C** · Use the training roster as sole proof of coverage.

<details>
<summary>Show the worked example</summary>

**Records 2 and 3 · Decision A**

The policy defines scope. The audit record supplies a concrete example. Keep the conclusion limited to the current policy and observed evidence.

The enforced policy covers the specified population and the sample shows the policy in operation.

**Example handover**

Current policy covers all staff console sign-ins. One sampled event shows both factors verified. Retain the evidence and monitor future policy changes.

</details>

[Back to index](README.md#case-index)

## A08. A release on hold

**Software and data integrity**

An internal release gate requires both matching release provenance and a successful integrity check for the exact artifact being deployed.

**Which two records control the decision on release R-32?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Manifest | Release owner | The approved build is R-32 from pipeline P-2. |
| 2 | Calendar | Operations | The maintenance window closes in 15 minutes. |
| 3 | Verification | Release service | Artifact R-32 from pipeline P-2 returned an integrity mismatch. Deployment is paused. |
| 4 | Testing | QA team | The prior R-31 release passed its acceptance checks. |

- **A** · Rely on the R-31 acceptance record.
- **B** · Proceed because the maintenance window is closing.
- **C** · Keep deployment paused and request a verified artifact.

<details>
<summary>Show the worked example</summary>

**Records 1 and 3 · Decision C**

The approved build and the check refer to the same release and pipeline. The failed integrity check prevents release even though the provenance labels match.

Retain the discrepancy and refer it to the release owner for reconciliation.

**Example handover**

Hold R-32. Attach the matching manifest and integrity result, then request a verified replacement through the approved pipeline.

</details>

[Back to index](README.md#case-index)

## A09. The alert that never arrived

**Logging and alert delivery**

A scheduled monitoring exercise generates a harmless test event. The on-call team received no notification. You need to identify which part of the reporting chain needs attention.

**Which two records locate the delivery problem?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Exercise | Planner | Test window began at 12:00. |
| 2 | Rule | Monitor | The rule matched test event T-90 and created notification N-18 at 12:01. |
| 3 | Roster | Shift schedule | An analyst was assigned to the noon shift. |
| 4 | Delivery | Notification service | N-18 could not be routed to a destination. No delivery receipt exists. |

- **A** · Treat a rule match as successful notification.
- **B** · Ask the routing owner to restore delivery and verify with another approved test.
- **C** · Ask the analyst to acknowledge a notification they never received.

<details>
<summary>Show the worked example</summary>

**Records 2 and 4 · Decision B**

The rule successfully generated N-18. The delivery service recorded a routing failure for that same identifier.

The matching identifier connects the generated notice to the unsuccessful delivery.

**Example handover**

Alert generation worked for T-90. Delivery of N-18 failed. Request a routing correction and end-to-end confirmation with a new test event.

</details>

[Back to index](README.md#case-index)

## A10. A decision during an outage

**Safe exception handling**

An order service needs an approval decision before dispatch. Its policy requires pending status whenever that decision is unavailable. A dependency timed out during a scheduled resilience drill.

**Which two records establish what should happen next?**

| No. | Time or label | Source | Observation |
| --- | --- | --- | --- |
| 1 | Dependency | Event log | Order O-61 timed out before the approval service returned a decision. |
| 2 | State | Order ledger | O-61 is pending with no dispatch entry. Its existing request identifier is preserved. |
| 3 | Display | Status page | The customer sees a temporary delay message. |
| 4 | History | Daily report | Yesterday’s orders were dispatched on time. |

- **A** · Keep O-61 pending and reconcile the original request once the service recovers.
- **B** · Treat the timeout as approval.
- **C** · Create another order to replace O-61.

<details>
<summary>Show the worked example</summary>

**Records 1 and 2 · Decision A**

The approval event is inconclusive. The ledger shows that the order is already in the required pending state with no dispatch recorded.

Preserve the existing order identity and seek a confirmed decision before any dispatch.

**Example handover**

Order O-61 remains pending after a timeout. Preserve its request identifier, reconcile the decision after recovery and confirm there is only one final outcome.

</details>

[Back to index](README.md#case-index)

## References

The application cases use the category numbers and order of the [OWASP Top 10 (2025)](https://owasp.org/Top10/2025/) by the OWASP Top 10 team, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The short titles, synthetic records, choices and explanations are original teaching material.

- [NIST SP 800-61 Rev. 3 — Incident response](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [OWASP guidance on logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP guidance on handling errors](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)
