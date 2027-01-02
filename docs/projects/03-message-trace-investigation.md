# Project 3 — Message trace investigation

**Status:** ✅ Complete — 2026-12-30  
**Lab:** LAB-002 Microsoft 365 Administration  
**Depends on:** [Project 1 — Tenant foundation](01-tenant-users-groups-licences.md), [Project 2 — Exchange mailboxes](02-exchange-mailboxes.md)  
**Portfolio:** [LAB-002 · Microsoft 365 Administration Lab](https://nikhilmurali-io.github.io/labs/microsoft-365.html)

## Objective

Investigate Exchange Online mail flow with message trace in both the Exchange admin center and Exchange Online PowerShell, using real test messages already created in Project 2 plus one controlled failed-delivery message.

The support questions this project answers:

- Did Exchange accept the message, and what was the final transport status?
- Was it delivered, expanded to distribution-group members, handed to an external system, or failed?
- For a shared mailbox, who actually sent the message — the team identity, or an identifiable delegate?
- If trace says **Delivered** but the user cannot see the message, where else should support check?
- How do the GUI and PowerShell views of the same message compare?

Core lesson: message trace proves the **transport path and status**. It does not, by itself, prove a message is visible in a user's Inbox.

## Prerequisites

- Projects 1–2 complete: Ava Patel, Liam Chen, Sophia Roy, Noah Martin, the `M365 IT Support` shared mailbox, and the `M365 Finance Updates` distribution group exist and are licensed.
- Project 2 test messages still present:
  - Ava Send As as `M365 IT Support` to Liam, subject `Send As test from IT Support`;
  - Noah Send on Behalf of `M365 IT Support` to Sophia, subject `Send on Behalf test from IT Support`;
  - Ava announcement to `M365 Finance Updates`, subject `Finance Updates distribution test`, delivered to Liam, Sophia, and Noah;
  - external outbound test from `M365 IT Support` to the lab owner's personal mailbox, subject `Test` (address intentionally omitted everywhere in this runbook).
- Exchange admin center access as the lab Global Administrator: **Mail flow → Message trace**.
- A Windows host PC with internet access for Exchange Online PowerShell (the PC is only a client; the data lives in Exchange Online).
- Redaction plan before any screenshot is shared: tenant domain, UPNs/full addresses, message IDs, message-trace IDs, IP addresses, internal server hostnames, and personal email addresses must never appear in public evidence.
- Background facts from Microsoft Learn research recorded during planning:
  - message trace data is retained **90 days** and retention is not configurable;
  - PowerShell queries cover a maximum of **10 days per query**;
  - a new message may take **5–10 minutes** to appear in trace;
  - statuses include Delivered, Expanded, Failed, FilteredAsSpam, GettingStatus, Pending, and Quarantined;
  - **Delivered** does not prove Inbox visibility — check Junk Email, Deleted Items, Archive, Focused/Other, inbox rules, and forwarding;
  - **no result** requires checking the timezone and search window, the search criteria, and whether Exchange accepted the message at all.

## Design / scenarios

| # | Scenario | Sender → recipient | Expected trace lesson |
|---|---|---|---|
| 1 | Shared-mailbox Send As | `M365 IT Support` (Ava) → Liam Chen | Delivered; sender shown as the shared mailbox |
| 2 | Shared-mailbox Send on Behalf | Noah Martin on behalf of `M365 IT Support` → Sophia Roy | Delivered; trace sender is Noah, the actual delegate |
| 3 | Distribution-group expansion | Ava Patel → `M365 Finance Updates`, then Ava → Noah | Group record Expanded; member record Delivered |
| 4 | External outbound | `M365 IT Support` → personal external mailbox | Sent / TRANSFER = handoff, not Inbox proof. **Steps/result only — no screenshot is published for this scenario** |
| 5 | Controlled failed delivery | Ava Patel → nonexistent lab recipient | Failed, 550 5.1.10, NDR correlation, UTC window lesson |
| 6 | PowerShell trace | Same failed message as Scenario 5 | `Get-MessageTraceV2` + `Get-MessageTraceDetailV2` match the GUI |

Identity naming matters before every search: name who actually acted, which mailbox/address the message shows as sender, and who received it — then check which of those the search field expects. Scenario 2 is the example: Noah acted, the mailbox represented was `M365 IT Support`, Sophia received it, and the trace **Sender** field expects Noah.

## Step-by-step build

### Step 1 — Open message trace

1. Sign in to the Exchange admin center as the lab Global Administrator.
2. Go to **Mail flow → Message trace**.
3. For each scenario below, start a new trace, set sender, recipient, subject contains, and a date/time window that includes the test message.
4. **Timezone warning learned in this project:** the portal window used UTC. An evening Toronto (EST, UTC−5) event is already the next day in UTC, so a window ending on the local date in UTC silently excludes the message. Always convert the event time into the portal timezone and extend the end of the window beyond the event.

### Step 2 — Scenario 1: trace the Send As message

1. Sender: `M365 IT Support`. Recipient: Liam Chen. Subject contains: `Send As test from IT Support`.
2. Result: **1 item, status Delivered**.
3. Open the detail: **Received → Processed → Delivered**, with text confirming delivery to the recipient's Inbox folder.
4. Delivery time: **2026-12-30 01:19:37 UTC** = 2026-12-29 20:19 EST.
5. Expand **Message events**: **Receive, Submit, Deliver**, all 01:19 UTC. The Receive event detail contained an internal Microsoft server hostname — private evidence only, cropped/redacted before any public use.
6. Expand **More information**: Message ID, MessageTrace ID, message size **42.16 KB**, and a From IP were present; To IP was blank, which is expected for internal delivery. All identifier values are private and are not recorded in this runbook.
7. Interpretation: with Send As, the trace sender is the shared mailbox identity, matching what Liam saw. The recipient-visible identity and the trace identity agree; identifying the individual delegate behind a Send As message requires mailbox audit logging (the `SendAs` operation), not message trace alone.

### Step 3 — Scenario 2: trace the Send on Behalf message

1. Sender: **Noah Martin** (not `M365 IT Support`). Recipient: Sophia Roy. Subject filter cleared for the first search; window covering 2026-12-29 to 2026-12-30.
2. Result: **2 items**, both Delivered — `[LAB] Boardroom conflict test` (04:07 UTC) and the target `Send on Behalf test from IT Support` (01:26 UTC). A sender/recipient search returns every matching message, so the subject is needed to pick the right row.
3. Open the correct message: **Delivered** to Sophia's Inbox, delivery **2026-12-30 01:27:01 UTC** = 2026-12-29 20:27 EST.
4. Events: **Receive, Submit, Deliver**. Message size **42.6 KB**. IDs/IP/tenant details private.
5. Interpretation: Noah opened the shared mailbox while authenticated as himself. The mailbox represented was `M365 IT Support`, the actual sender was Noah, Sophia saw “Noah Martin on behalf of M365 IT Support”, and the trace sender is Noah. The copy in shared Sent Items exists because sent-items copying was enabled in Project 2 — it does not change who the sender was.
6. Follow-up question answered during the project: if Noah had used Send As instead, the recipient and the trace sender would both show only `M365 IT Support`, but an admin could still identify Noah through mailbox audit logging — Microsoft Purview → Audit, operation “Send message using Send As permissions”, or `Search-UnifiedAuditLog -Operations SendAs`, correlated by mailbox, time, subject, and Message ID. Caveats: audit retention, admin permissions, customised audit actions, and audit bypass can limit this.

### Step 4 — Scenario 3: trace distribution-group expansion, then a member

1. Sender: Ava Patel. Recipient: `M365 Finance Updates`. Subject contains: `Finance Updates distribution test`.
2. Result: **1 item, status Expanded**, **2026-12-30 03:14 UTC** = 2026-12-29 22:14 EST.
3. Events: **Receive, Submit, Expand DL, Drop**. The Drop reason was `RESOLVER.GRP.Expanded`.
4. Interpretation of Drop here: the original group-addressed copy ended after expansion. It is **not** a member delivery failure. The detail text itself says to search a member address to verify individual receipt. Message size **40.73 KB**; IDs/IP/tenant details private.
5. Member-level trace: sender Ava Patel, recipient Noah Martin, same subject.
6. Result: **1 item, Delivered** to Noah's Inbox at **2026-12-30 03:14:06 UTC**, with a successful Deliver event. Size **43.01 KB**. The member record carried the same Message ID / MessageTrace ID as the group expansion record (values private), which is how the two records are connected.
7. Interpretation: **Expanded** proves the group expanded; member-level **Delivered** records (and the members' inboxes from Project 2) prove individual delivery. One without the other is an incomplete answer.

### Step 5 — Scenario 4: trace external outbound mail (steps/result only)

> **Evidence boundary:** no screenshot of this scenario is published anywhere. The personal external address and tenant domain appear in the private capture and stay private. Only the steps and result are documented.

1. Sender: `M365 IT Support`. Recipient: the lab owner's personal external mailbox (address omitted). Subject: `Test`.
2. Result: **1 item**, final stage **Sent**, status text stating Office 365 successfully sent the message to the external address. Time: **2026-12-30 01:38 UTC** = 2026-12-29 20:38 EST.
3. Events: **Receive, Submit, TRANSFER**.
4. Interpretation: for external mail, **Sent / TRANSFER** proves handoff to the external system. It does not prove Inbox placement at the receiving provider, which can still spam-filter, file, forward, or reject the message after handoff. This is the outbound equivalent of the “Delivered ≠ visible” lesson.

### Step 6 — Scenario 5: controlled failed delivery and the UTC window lesson

1. As Ava, send a controlled test to a **nonexistent recipient in the lab tenant** (an address that cannot belong to a real person), subject `[LAB] Message trace failed delivery test`.
2. Result in Ava's mailbox: a non-delivery report (NDR) — recipient wasn't found, Action Required, Unknown To address. The NDR screenshot is private evidence; the tenant domain in it must be redacted before any public use.
3. First trace attempt returned **no results**. Diagnosis before blaming the service: the portal window was in UTC and ended **2026-12-30 23:30 UTC**, while the message was sent **2026-12-31 03:21 UTC** (2026-12-30 22:21 EST). The window excluded the event. This was a search error, not a missing record.
4. Correct the window to extend beyond the event in UTC and re-run.
5. Result: **1 item, status Failed**, 2026-12-31 03:21 UTC. Detail: **Received → Processed → Not delivered**. Error: **550 5.1.10 RESOLVER.ADR.RecipientNotFound**. An NDR was sent to Ava, matching Step 2.
6. Events: **Receive, Submit, Fail**. Message size **21.57 KB**. IDs/IP/tenant details private.
7. Interpretation: **Failed** plus the error code explains why; the status alone does not. Correlate the trace detail with the sender's NDR before reporting a root cause.

### Step 7 — Scenario 6: repeat the failed-message trace in PowerShell

Reasoning: the GUI is best for one message visually. PowerShell is repeatable, filterable, exportable, and automatable across many messages — the tool a support/SOC analyst reaches for during an incident. Limits still apply: 90-day retention, 10 days per query, UTC timestamps.

1. On the host PC (not a VM), open PowerShell. Internet access is required: Exchange Online PowerShell is a client talking HTTPS to the cloud service. Admins normally run it from a workstation, jump server, or Cloud Shell; hybrid on-premises Exchange Management Shell is a separate thing. Local commands work offline; cloud cmdlets do not.
2. First install attempt:

   ```powershell
   Install-Module ExchangeOnlineManagement -Scope CurrentUser -Force
   ```

   This failed because PackageManagement commands were already available and `-AllowClobber` was required; the following import/connect/command checks then failed because the module was not installed. One early failure cascaded — verify each stage before running the next.
3. Working install and connect sequence:

   ```powershell
   Install-Module ExchangeOnlineManagement -Scope CurrentUser -Force -AllowClobber
   Import-Module ExchangeOnlineManagement
   Connect-ExchangeOnline
   ```

   Sign in as the lab Global Administrator and complete MFA when prompted. (Finding which account holds Global Administrator: Microsoft 365 admin center → Users → Active users with the Roles column, or Microsoft Entra → Roles and administrators → Global Administrator → Assignments.)
4. Verify the cmdlets exist before querying:

   ```powershell
   Get-Command Get-MessageTraceV2, Get-MessageTraceDetailV2
   ```

   Both were available as functions, version 1.0, from the temporary Exchange Online module session.
5. Query the failed message, filtering by sender (Ava), the nonexistent recipient, subject contains, status Failed, and a last-2-days window; store the result in `$trace`. Exact filter syntax used is not recorded; the result was: Received **2026-12-31 03:21:23 UTC**, Status **Failed**, subject matched. Tenant/IDs private.
6. Get the event detail from the stored object:

   ```powershell
   $trace | Get-MessageTraceDetailV2 | Format-List Date, Event, Action, Detail
   ```

   Result: **Receive, Submit, Fail** at **2026-12-31 03:21:25 UTC**; the Fail detail carried **550 5.1.10 RESOLVER.ADR.RecipientNotFound** — the same finding as the GUI, proving GUI/PowerShell agreement.

## Validation checklist

- [x] Send As message traced: Delivered, Receive/Submit/Deliver, sender = shared mailbox.
- [x] Send on Behalf message traced: Delivered, trace sender = Noah, the actual delegate.
- [x] Distribution-group record traced: Expanded, Expand DL, Drop/`RESOLVER.GRP.Expanded` correctly interpreted.
- [x] Member-level record traced: Delivered to Noah, connected to the group record.
- [x] External outbound traced: Sent/TRANSFER handoff; steps/result only, no screenshot published.
- [x] Controlled failed delivery: NDR received; trace Failed with 550 5.1.10 after correcting the UTC window.
- [x] PowerShell `Get-MessageTraceV2` summary and `Get-MessageTraceDetailV2` events match the GUI.
- [x] Interpretation table built from observed statuses (below).
- [x] All public evidence redacted; external-email screenshot excluded entirely.

## Interpretation table

| Status / event | Meaning | What it does not prove | Next support check |
|---|---|---|---|
| Delivered / Deliver | Exchange delivered to the recipient mailbox folder named in the detail | The message is visible in the Inbox | Junk, Deleted, Archive, Focused/Other, inbox rules, forwarding, mailbox search |
| Expanded / Expand DL | Distribution group expanded to its members | Any individual member received or read it | Trace each member address; check member inboxes |
| Drop / `RESOLVER.GRP.Expanded` | Original group copy ended after expansion | A member delivery failed | Member-level Delivered records |
| Sent / TRANSFER | Message handed to the external system | Final Inbox placement at the receiver | Receiving provider's filtering; ask recipient to check spam/junk |
| Failed / Fail | Exchange could not deliver | Root cause by itself | Error code in detail (e.g. 550 5.1.10), sender NDR, recipient validity, policy |
| No data | No matching record in the search window | The message does not exist | Timezone/window (UTC!), sender/recipient/subject criteria, 5–10 minute indexing delay, whether Exchange accepted it |
| FilteredAsSpam / Quarantined / Pending / GettingStatus | Reference only — not observed in this project | — | Junk/Quarantine review; wait and re-run for pending states |

## Troubleshooting / lessons

### No trace result was a UTC window error, not a missing message

The first failed-delivery search ended 2026-12-30 23:30 UTC; the message existed at 2026-12-31 03:21 UTC. Evening local events are next-day UTC. Convert first, extend the window end beyond the event, then interpret an empty result.

### Sender search returned two messages

Noah → Sophia matched both a boardroom test and the Send on Behalf test. Sender/recipient alone is not a unique key; add the subject (or narrow the window) before opening a result.

### “Why is the sender Noah when he sent from the shared mailbox?”

Because opening a shared mailbox does not change who authenticated. Noah acted, `M365 IT Support` was the mailbox represented, and Send on Behalf is transparent by design. Send As is the opposite design: recipient and trace show the team identity, and the individual is found in audit logging, not trace.

### Drop does not always mean failure

In distribution expansion, Drop with `RESOLVER.GRP.Expanded` is the normal end of the group-addressed copy. Read the reason before reporting a failure.

### PowerShell install cascade

`Install-Module` failed on a PackageManagement command conflict, so import, connect, and `Get-Command` all failed downstream. Fix: `-AllowClobber`, then verify module → import → connect → cmdlets in stages instead of pasting the whole chain.

### Delivered and Sent are transport statements

Delivered proves delivery to a mailbox folder, not Inbox visibility. Sent/TRANSFER proves external handoff, not recipient placement. Both need a mailbox-side check to close a user report.

## Evidence

Private screenshots for every scenario are kept in the lab record. Only the redacted images below are included in this repository. The external-outbound scenario has **no published screenshot by design** — steps and result only.

### Controlled failed delivery — trace detail

Addresses redacted; Received → Processed → Not delivered and error 550 5.1.10 `RESOLVER.ADR.RecipientNotFound` visible.

![Message trace failed delivery detail with addresses redacted](../../evidence/09-message-trace-failed-redacted.png)

### PowerShell trace detail

`Get-MessageTraceDetailV2` Receive/Submit/Fail events; server/address detail redacted.

![PowerShell Get-MessageTraceDetailV2 output with detail redacted](../../evidence/10-message-trace-powershell-redacted.png)

## Cleanup / rollback notes

- Message trace is read-only investigation; tracing existing messages needs no cleanup.
- The controlled test messages and NDR may be deleted from lab mailboxes after evidence capture if they are not needed later; deletion was not recorded as done.
- Keep the Project 2 shared Sent Items messages while later projects (mail-flow rules, Defender) still correlate against them.
- Nothing was released from quarantine in this project; no spam/quarantine trace scenario was executed here (that was covered, inconclusively, by the GTUBE attempt in [Project 5](05-defender-office365.md)).

## Not recorded / gaps

- Exact PowerShell filter syntax for the `Get-MessageTraceV2` query (parameters beyond sender/recipient/subject/status/window) was not recorded.
- Message IDs, message-trace IDs, IP addresses, internal server hostnames, UPNs, and the personal external address exist only in private evidence and are deliberately omitted.
- FilteredAsSpam, Quarantined, Pending, and GettingStatus were not observed in this project; their table rows are reference-only.
- External inbound trace was not executed as a Project 3 scenario; inbound external mail was later validated through the `[EXTERNAL]` warning rule in [Project 4](04-mail-flow-rules.md).
