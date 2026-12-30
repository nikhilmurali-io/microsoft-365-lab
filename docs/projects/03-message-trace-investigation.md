# Project 3 — Message trace investigation

**Status:** 📋 Planned / next — **not complete**  
**Lab:** LAB-002 Microsoft 365 Administration  
**Depends on:** [Project 1 — Tenant foundation](01-tenant-users-groups-licences.md), [Project 2 — Exchange mailboxes](02-exchange-mailboxes.md)

> Nothing in this document is claimed as built or validated yet. Every step below is a **planned step** to execute and then replace with observed results, redacted evidence, and troubleshooting actually encountered.

## Objective

Learn to investigate email delivery with Exchange message trace in both the Exchange admin center and PowerShell, and to interpret what each status does and does not prove.

Planned investigation questions:

- Did Exchange accept the message?
- Was it delivered, expanded, failed, filtered as spam, quarantined, pending, or still getting status?
- For a distribution group, did the original message expand to members?
- For a shared mailbox, can the actual sender be identified even when Send As hides the individual in the normal recipient view?
- If trace says Delivered but the user cannot see the message, where else should support check?

## Prerequisites

- Projects 1–2 complete: Ava, Liam, Sophia, Noah, `M365 IT Support`, `M365 Finance Updates`, and `M365 Boardroom 1` exist.
- Existing Project 2 test messages available where possible:
  - Ava Send As to Liam;
  - Noah Send on Behalf to Sophia;
  - Ava announcement to `M365 Finance Updates`, expanded to Liam/Sophia/Noah;
  - external outbound test from IT Support;
  - room acceptance/decline calendar responses, noting these are calendar responses rather than ordinary mail-flow examples.
- Exchange admin center access for **Mail flow → Message trace**.
- Exchange Online PowerShell access planned for `Get-MessageTraceV2` and `Get-MessageTraceDetailV2`.
- A test-message log with date/time, sender display name, recipient display name/group, subject, expected result, and actual inbox result. Full addresses/UPNs/message IDs must be redacted before public evidence is saved.
- Awareness from Microsoft Learn research recorded during planning:
  - message trace data retention is 90 days and not configurable;
  - PowerShell queries cover a maximum of 10 days per query;
  - a new message may take 5–10 minutes to appear;
  - statuses include Delivered, Expanded, Failed, FilteredAsSpam, GettingStatus, Pending, and Quarantined;
  - Delivered does not prove the message is visible in the Inbox; check Junk, Deleted Items, Archive, Other/Focused views, inbox rules, and forwarding;
  - no trace result requires checking timezone, search criteria, and whether Exchange accepted the message at all.

## Planned design / scenarios

| # | Planned scenario | Sender → recipient | Expected trace lesson |
|---|---|---|---|
| 1 | Internal delivered | Ava → Liam, ordinary user mail | Baseline Delivered trace and detail events |
| 2 | Shared mailbox Send As | Ava as `M365 IT Support` → Liam | Team identity vs actual sender investigation |
| 3 | Shared mailbox Send on Behalf | Noah on behalf of `M365 IT Support` → Sophia | Transparent delegate identity in trace |
| 4 | Distribution-group expansion | Ava → `M365 Finance Updates` | Expanded status and member delivery |
| 5 | External outbound | IT Support → external personal mailbox | Outbound acceptance/delivery path; address redacted |
| 6 | External inbound | External personal mailbox → lab recipient | Inbound acceptance/filtering path; address redacted |
| 7 | Failed delivery | Lab sender → deliberately invalid lab recipient, if safe and controlled | Failed status and non-delivery interpretation |
| 8 | Spam/quarantine | Controlled test only if it can be done safely without real malicious content | FilteredAsSpam/Quarantined interpretation |
| 9 | Mail-flow-rule action | Later, after mail-flow rules project | Rule action visible in trace/detail |
| 10 | DLP action | Later, after DLP project | DLP block/action interpretation |

Scenarios 9–10 are explicitly later dependencies, not part of the first Project 3 pass unless those projects are completed first.

## Planned step-by-step build

### Planned Step 1 — Prepare the test-message log

1. Create a table with columns: scenario, date/time with timezone, sender, recipient, subject, expected status, inbox result, trace status, detail finding, evidence filename.
2. Reuse Project 2 messages first before sending new tests.
3. Record exact send times from Outlook Sent Items/Inbox where available.
4. Keep full addresses, UPNs, and message IDs out of the public version; use display names and redacted subjects if needed.

### Planned Step 2 — Trace an internal delivered message in the GUI

1. Open the **Exchange admin center**.
2. Go to **Mail flow → Message trace**.
3. Start a trace for Ava → Liam using the narrowest date/time window that includes the test message.
4. Search by sender/recipient/subject as available, with identifiers redacted in evidence.
5. Open the matching result.
6. Record status, received/sent times, sender, recipient, subject, and detail events.
7. Compare trace status with Liam’s actual Inbox result.

### Planned Step 3 — Trace shared-mailbox Send As and Send on Behalf

1. Trace Ava’s Send As message to Liam.
2. Record how sender identity appears in trace summary and detail.
3. Trace Noah’s Send on Behalf message to Sophia.
4. Compare the two: recipient-visible identity, trace identity, and shared Sent Items evidence from Project 2.
5. Write the support lesson: Send As hides the individual in normal recipient view, but investigation/auditing may still identify the actual sender.

### Planned Step 4 — Trace distribution-group expansion

1. Trace Ava’s announcement to `M365 Finance Updates`.
2. Look for **Expanded** status or equivalent expansion detail.
3. Confirm member delivery to Liam, Sophia, and Noah in trace/detail and personal inboxes.
4. Record how expansion differs from a shared mailbox receiving one central copy.

### Planned Step 5 — Trace external outbound and inbound tests

1. Trace the IT Support external outbound test. Redact the personal external address in all evidence.
2. Send a controlled external inbound test to a lab recipient if needed.
3. Wait 5–10 minutes before declaring a new message missing from trace.
4. Trace inbound acceptance and any filtering/quarantine result.
5. Compare trace result with the recipient mailbox/Junk/Quarantine result.

### Planned Step 6 — Controlled failed-delivery scenario

1. Send a controlled test to a deliberately invalid recipient only if it will not affect real people or external systems.
2. Capture the non-delivery report if one arrives.
3. Trace the message and record **Failed** status/detail.
4. Write what Failed proves and what additional detail is needed to explain why.

### Planned Step 7 — Spam/quarantine scenario, only if safe

1. Do not send real malware, phishing content, or harmful attachments.
2. If a safe Microsoft test method is available, use it; otherwise mark this scenario as not executed and explain why.
3. If executed, trace for **FilteredAsSpam** or **Quarantined**, then verify the message location in Junk/Quarantine.
4. Record release/review steps only if actually performed.

### Planned Step 8 — Repeat key traces in PowerShell

Planned commands, to be run only during the actual project and with identifiers redacted in evidence:

```powershell
Get-MessageTraceV2
Get-MessageTraceDetailV2
```

Planned PowerShell work:

1. Connect to Exchange Online PowerShell using the lab admin account.
2. Run a narrow `Get-MessageTraceV2` query for one internal delivered message.
3. Run `Get-MessageTraceDetailV2` for the matching message/recipient.
4. Repeat for distribution-group expansion and one shared-mailbox message.
5. Compare GUI vs PowerShell fields: status, timestamps, sender, recipient, subject, and detail events.
6. Record the 10-days-per-query limit in the final runbook if confirmed during execution.
7. Redact UPNs/full addresses/message IDs before saving any terminal screenshot or transcript.

### Planned Step 9 — Build the interpretation table

Create a final table with one row per observed status:

| Status | What it means | What it does not prove | Next support check |
|---|---|---|---|
| Delivered | Exchange delivered to the recipient mailbox | Message is visible in Inbox | Junk, Deleted, Archive, Other, rules, forwarding, search |
| Expanded | Distribution group expanded to members | Every member read it | Member delivery rows/inboxes |
| Failed | Delivery failed | Root cause by itself | Detail events, NDR, recipient validity, policy |
| FilteredAsSpam | Message was filtered as spam | User can release it without review | Junk/Quarantine, anti-spam policy |
| Quarantined | Message held in quarantine | Message is safe | Quarantine review/release process |
| Pending / GettingStatus | Trace result not final yet | Message is lost | Wait, re-run trace, check time window/timezone |

This table must be updated with only statuses actually observed, or clearly mark unobserved rows as reference-only.

## Planned validation checklist

- [ ] Internal delivered message traced in GUI and compared with Inbox.
- [ ] Send As message traced and actual-sender visibility recorded.
- [ ] Send on Behalf message traced and compared with Send As.
- [ ] Distribution-group expansion traced to Liam/Sophia/Noah.
- [ ] External outbound traced with personal address redacted.
- [ ] External inbound traced or marked not executed with reason.
- [ ] Failed-delivery scenario executed safely or marked not executed with reason.
- [ ] Spam/quarantine scenario executed safely or marked not executed with reason.
- [ ] PowerShell `Get-MessageTraceV2` query completed for at least one message.
- [ ] PowerShell `Get-MessageTraceDetailV2` detail completed for at least one message.
- [ ] Interpretation table completed from observed results.
- [ ] All evidence redacted for tenant domain, UPNs/full addresses, message IDs, meeting links/passcodes, and personal email.

## Planned troubleshooting topics

These are topics to investigate if encountered; they are not claimed as already experienced in Project 3.

- **No trace result:** check timezone, date window, sender/recipient spelling, subject filter, 5–10 minute indexing delay, and whether Exchange accepted the message.
- **Delivered but user cannot find it:** check Junk, Deleted Items, Archive, Other/Focused, inbox rules, forwarding, mailbox search, and retention/moving rules.
- **Distribution group confusion:** Expanded proves group expansion; member rows/inboxes prove individual delivery.
- **Shared mailbox identity confusion:** compare recipient view, shared Sent Items, trace summary, and trace detail before naming the actual sender.
- **PowerShell returns too much/too little:** narrow the date window, remember the planned 10-days-per-query limit, and filter by sender/recipient/subject with redaction before sharing output.

## Evidence plan

No Project 3 evidence exists yet. Planned evidence, after redaction:

1. GUI trace summary for internal Delivered message.
2. GUI trace detail for the same message.
3. Send As vs Send on Behalf trace comparison.
4. Distribution-group Expanded trace.
5. External outbound/inbound trace with personal address redacted.
6. Failed/FilteredAsSpam/Quarantined trace only if safely executed.
7. PowerShell trace summary/detail output with identifiers redacted.
8. Final interpretation table.

## Cleanup / rollback notes

- Message trace itself is read-only investigation; no cleanup is required for tracing existing messages.
- Controlled test messages may be deleted from lab mailboxes after evidence is captured, if retention is not needed for later projects.
- Do not delete Project 2 shared Sent Items evidence until Project 3 has reused/traced those messages or decided not to.
- If a quarantine release is performed during the project, record who released it, why, and the final delivery result; do not release unsafe content for the sake of a screenshot.

## Not recorded / gaps

- Project 3 has not started; no trace results, screenshots, PowerShell output, or troubleshooting outcomes exist yet.
- Exact Project 2 announcement subject/body and external test subject/body were not recorded, so trace searches may need date/time + sender/recipient instead of subject alone.
- Spam/quarantine and failed-delivery scenarios require a safety decision during execution.
