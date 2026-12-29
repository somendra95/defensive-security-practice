# Defensive security practice

**5 SOC investigations · 10 application security reviews · 15 worked handovers**

**[Open the interactive casebook](https://somendra95.github.io/defensive-security-practice/)** · [Start with SOC triage](https://somendra95.github.io/defensive-security-practice/#soc-01) · [Try an application review](https://somendra95.github.io/defensive-security-practice/#a10)

A dashboard goes silent. Is the workstation idle, or have logs stopped arriving? In each case, select two records, decide what the evidence supports and compare your handover with a worked example.

> Independent, AI-assisted practice using fictional records. These materials do not represent a completed course, assessment, certification or platform credit from TryHackMe, Hack The Box or OWASP.

## Try a case

- **Read on GitHub** — open the [worked casebook](CASEBOOK.md) or choose a case below. Expand the walkthrough after making your decision.
- **Practise offline** — download [index.html](index.html) using the download button on its file page. Open the saved file in a browser. It is self-contained and needs no sign-in, installation or network connection.
- **Keep your notes** — use *Save notes* to export a plain text file before closing or reloading the page. Enter fictional information only.

## Case index

| ID | Case | Focus |
| --- | --- | --- |
| [SOC 01](CASEBOOK.md#soc-01-a-new-destination) | A new destination | Network traffic analysis |
| [SOC 02](CASEBOOK.md#soc-02-the-silent-workstation) | The silent workstation | Log availability |
| [SOC 03](CASEBOOK.md#soc-03-two-clocks-one-event) | Two clocks, one event | Timeline reconstruction |
| [SOC 04](CASEBOOK.md#soc-04-an-unresolved-file-alert) | An unresolved file alert | Incident escalation |
| [SOC 05](CASEBOOK.md#soc-05-a-burst-of-notifications) | A burst of notifications | Alert correlation |
| [A01](CASEBOOK.md#a01-who-can-approve-a-refund) | Who can approve a refund? | Access control |
| [A02](CASEBOOK.md#a02-a-production-exception) | A production exception | Configuration review |
| [A03](CASEBOOK.md#a03-a-component-changes-hands) | A component changes hands | Software supply chain |
| [A04](CASEBOOK.md#a04-the-archive-copy) | The archive copy | Data protection |
| [A05](CASEBOOK.md#a05-a-safer-report-filter) | A safer report filter | Keeping data separate from queries |
| [A06](CASEBOOK.md#a06-two-people-one-approval) | Two people, one approval | Secure workflow design |
| [A07](CASEBOOK.md#a07-the-identity-check) | The identity check | Authentication assurance |
| [A08](CASEBOOK.md#a08-a-release-on-hold) | A release on hold | Software and data integrity |
| [A09](CASEBOOK.md#a09-the-alert-that-never-arrived) | The alert that never arrived | Logging and alert delivery |
| [A10](CASEBOOK.md#a10-a-decision-during-an-outage) | A decision during an outage | Safe exception handling |

## What makes a useful handover?

State the event, identify the two records that support your conclusion and name the next person or team to act. Keep uncertain facts visible. A failed notification, for example, can show that a delivery path needs repair without proving the underlying system is compromised.

## References

The application cases use the category numbers and order of the [OWASP Top 10 (2025)](https://owasp.org/Top10/2025/) by the OWASP Top 10 team, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The short titles, synthetic records, choices and explanations are original teaching material.

- [NIST SP 800-61 Rev. 3 — Incident response](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [OWASP guidance on logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP guidance on handling errors](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)
