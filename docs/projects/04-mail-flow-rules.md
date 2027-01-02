# Project 4 — Exchange mail-flow rules

**Status:** ✅ Complete — 2027-01-01  
**Lab:** LAB-002 Microsoft 365 Administration  
**Depends on:** [Project 2 — Exchange mailboxes](02-exchange-mailboxes.md), [Project 3 — Message trace](03-message-trace-investigation.md)  
**Portfolio:** [LAB-002 · Microsoft 365 Administration Lab](https://nikhilmurali-io.github.io/labs/microsoft-365.html)

## Objective

Create and validate three Exchange Online mail-flow (transport) rules that act on messages **during transport**, then correlate each result with message trace:

1. warn users when mail comes from outside the organization;
2. reject risky executable/script attachment types, tell the sender why, and notify IT through an incident report;
3. hold sensitive outbound finance mail for human approval before it leaves.

Each rule teaches a different transport control: modify, reject + report, and moderate. Together they also teach rule priority, stop-processing, exceptions, severity, and fail-closed behaviour on processing errors.

## Prerequisites

- Projects 1–3 complete: Ava, Liam, Sophia, Noah, `M365 IT Support` shared mailbox, and message-trace skills for correlation.
- Exchange admin center access as the lab Global Administrator: **Mail flow → Rules**.
- A personal external mailbox for inbound/outbound tests. The address is intentionally omitted everywhere in this runbook; external-mailbox evidence is steps/result only.
- A harmless test file that can be renamed to a `.ps1` extension (comment text only — never real script content, never malware).
- Redaction plan: tenant domain, UPNs/full addresses, personal email, message/report IDs, and IPs must not appear in public evidence.
- Rule-design vocabulary used throughout:
  - **Condition** — which messages the rule checks (for example, sender outside the organization).
  - **Action** — what happens to a matching message (prepend subject, reject, forward for approval).
  - **Exception** — the special case where the action is skipped even though the condition matched.
  - **Priority** — evaluation order; lower number runs first.
  - **Stop processing more rules** — after this rule acts, do not evaluate lower-priority rules for that message.
  - **Severity** — reporting classification (Low/High), not a delivery action.
  - **Defer on processing errors** — if the rule cannot be evaluated, defer the message instead of letting it through (fail closed).
  - **Match sender: Header vs Envelope** — header is the visible From identity; envelope is the SMTP return path. These rules used Header matching.
  - A newly finished rule is **disabled by default** until enabled on the Rules page. Creating a rule is not the same as enforcing it.

## Design / settings

### Rule order design

| Priority | Rule | Stop processing | Why this order |
|---|---|---|---|
| 0 | `LAB - External sender warning` | No | Tagging must not prevent later security rules from also evaluating the message |
| 1 | `LAB - Block risky attachment types` | Yes | A rejected message needs no further rule evaluation |
| 2 | `LAB - Finance keyword external approval` | Yes | A message held for approval should not continue through later rules |

### Rule 1 — `LAB - External sender warning`

| Setting | Value |
|---|---|
| Condition | The sender is external/internal → **Outside the organization** (shown as `NotInOrganization`) |
| Action | **Prepend the subject of the message with** `[EXTERNAL] ` (trailing space included) |
| Exception | Subject includes `[EXTERNAL]` |
| Mode | Enforce |
| Severity | Low |
| Priority | 0 |
| Stop processing more rules | Unchecked (false) |
| Defer on processing errors | Unchecked (Ignore) — warning-only rule, do not block mail on a tagging error |
| Activate/deactivate dates | None |
| Match sender | Header |
| Comments | “Lab rule: warn users when mail comes from outside the organization. Exception prevents duplicate [EXTERNAL] tags.” |

Reasoning: an `[EXTERNAL]` tag makes users pause on impersonation/phishing mail. It does not prove a message is malicious — only that the sender is outside the organization. The exception prevents reply chains growing `[EXTERNAL] [EXTERNAL] Re: …` every time an already-tagged subject comes back.

### Rule 2 — `LAB - Block risky attachment types`

| Setting | Value |
|---|---|
| Condition | Any attachment → **File extension includes these words**: `exe`, `bat`, `cmd`, `ps1`, `js`, `vbs`, `scr`, `msi` |
| Action 1 | **Block the message → Reject the message and include an explanation**: “This message was blocked by lab policy because it contains a risky attachment type. Please share the file through an approved link instead.” |
| Action 2 (added after first validation) | **Generate incident report and send it to** `M365 IT Support`, including **Sender, Recipients, Subject** (no message body, no attachment) |
| Exception | None |
| Mode | Enforce |
| Severity | High |
| Priority | 1 |
| Stop processing more rules | Checked (true) |
| Defer on processing errors | Checked (Defer) — fail closed for a security block |
| Match sender | Header |
| Comments | “Lab rule: reject risky executable/script attachment types and tell sender to use an approved sharing link.” |

Reasoning: executable/script attachments are a common malware delivery method. Rejecting during transport with a plain explanation protects the recipient without relying on user judgement, and tells a legitimate sender the approved alternative. Reject-with-explanation was chosen over silent deletion so senders are not left guessing. The incident report was added because a sender NDR is **not** an admin notification — without it, IT has no visibility that the block fired.

### Rule 3 — `LAB - Finance keyword external approval`

| Setting | Value |
|---|---|
| Condition 1 | The recipient is external/internal → **Outside the organization** |
| Condition 2 | Subject or body includes any of: `invoice`, `payment`, `bank details`, `wire transfer` |
| Action | **Forward the message for approval to** Liam Chen (Finance) |
| Exception | Sender is Liam Chen |
| Mode | Enforce |
| Severity | High |
| Priority | 2 |
| Stop processing more rules | Checked (true) |
| Defer on processing errors | Checked (Defer) — fail closed |
| Match sender | Header |
| Comments | “Lab rule: external finance keyword mail requires Liam Chen approval; Liam is exempt as Finance approver.” |

Reasoning: this is a business-email-compromise / payment-fraud and data-loss control. Outbound external mail talking about invoices, payments, bank details, or wire transfers is exactly the traffic that should get a second pair of eyes. Liam is exempt as the approver so Finance's own legitimate mail is not held for Liam to approve himself. Both conditions must match (AND): internal finance mail and external non-finance mail flow normally.

## Step-by-step build

### Step 1 — Create Rule 1 (external sender warning)

1. Exchange admin center → **Mail flow → Rules → Add a rule → Create a new rule**.
2. Name: `LAB - External sender warning`.
3. Condition: **The sender → is external/internal → Outside the organization**.
4. Action: choose **prepend the subject of the message with** and enter `[EXTERNAL] ` with a trailing space so the original subject stays readable.
   - Troubleshooting during the build: the action was first set to **set a message header**. A header is hidden metadata users never see; the visible warning needs the subject-prepend action, which sits further up the same dropdown.
5. Add exception: **Except if → the subject includes** `[EXTERNAL]`.
   - Concept check during the build: condition = “check this type of message”, action = “do this”, exception = “skip the action in this special case”. Without the exception, every external reply to a tagged thread adds another tag.
6. Settings page: Enforce; Severity **Low**; no activate/deactivate dates; **uncheck Stop processing more rules**; leave Defer unchecked; Match sender **Header**; add the comment from the design table.
7. Review page check: Enforce, Low, Priority 0, stop processing false, processing errors Ignore, no date range. The review also warns the rule is **turned off by default after Finish** until enabled.
8. Click **Finish**. On the Rules list the rule showed **Disabled**, Priority 0, stop processing ×, size 672 bytes at that point.
9. Select the rule and **enable** it. Detail pane confirmed “Rule status updated successfully”, Status Enabled, Priority 0, Enforce, Low, Header matching, with the condition/action/exception as designed.

### Step 2 — Validate Rule 1 (external tagged, internal not tagged)

Allow up to ~30 minutes for a new/changed rule to propagate before declaring a test failed.

1. External test: from the personal external mailbox, send to Ava, subject `[LAB] External warning test`.
   - Result: arrived in Ava's Inbox at **14:00 Toronto** as **`[EXTERNAL] [LAB] External warning test`**. ✅ Tag applied.
   - Evidence is private (personal address/tenant visible) — steps/result only in public material.
2. A second external message with subject `[EXTERNAL] [LAB] Internal control test` also arrived tagged. Lesson recorded: the rule evaluates **sender location**, not the words in the subject. Naming a test “internal” does not make it internal.
3. Proper internal control: Ava → Liam, subject `[LAB] Internal control test`, body stating internal mail should not be tagged.
   - Result: arrived in Liam's Inbox at **14:04 Toronto** with **no** `[EXTERNAL]` tag. ✅ Internal mail untouched.
4. Rule 1 complete: external tagged, internal not tagged, exception in place for reply chains.

### Step 3 — Create Rule 2 (block risky attachment types)

1. **Mail flow → Rules → Add a rule → Create a new rule**.
2. Name: `LAB - Block risky attachment types`.
3. Condition: **Any attachment → File extension includes these words** → add `exe`, `bat`, `cmd`, `ps1`, `js`, `vbs`, `scr`, `msi` (extensions without the dot).
4. Action: **Block the message → Reject the message and include an explanation** → enter: “This message was blocked by lab policy because it contains a risky attachment type. Please share the file through an approved link instead.”
5. No exception.
6. Settings: Enforce; Severity **High**; no dates; **check Stop processing more rules**; **check Defer** (fail closed); Match sender Header; add the design-table comment.
7. Review: Enforce, High, Priority 1, stop processing true, processing errors Defer. The portal warned that block actions can be irreversible / cause data loss and required **Confirm** — expected for a reject rule; confirm only because the design intends rejection.
8. Finish, then enable the rule on the Rules list.
9. Rules list check: Rule 1 Enabled Priority 0 stop ×; Rule 2 Enabled Priority 1 stop ✓.

### Step 4 — Validate Rule 2 (rejection, NDR, trace)

1. Prepare a harmless test file named `lab-test.ps1` containing only a comment.
   - Troubleshooting: the file first saved as `lab-test.ps1.txt` because Windows hid the real extension. Fix used: File Explorer → View → Show → **File name extensions**, rename to remove `.txt`, confirm the extension-change prompt. (PowerShell `Set-Content` was the alternative.)
2. Ava → Liam, subject `[LAB] Risky attachment block test`, attach `lab-test.ps1`, send.
3. Result: message rejected. Ava received an NDR stating a custom mail-flow rule blocked the message, showing the exact lab explanation, Action Required, “Blocked by mail flow rule”. Liam received nothing. NDR screenshot is private evidence (tenant domain visible).
4. Correlate in message trace (Project 3 skill): **Received → Processed → Not delivered**; status names `LAB - Block risky attachment types`; events **Receive, Submit, Fail, Transport rule**; Fail reason **550 5.7.1 TRANSPORT.RULES.RejectMessage**. IDs/IP/tenant details private.
5. Question answered during validation: “Will admin get a notification if delivery fails due to attachment?” **Not automatically.** The sender gets the NDR, the recipient gets nothing, and an admin only sees it by tracing/reporting — unless the rule also generates an incident report. That gap led directly to Step 5.

### Step 5 — Add the incident-report action to Rule 2 and revalidate

1. Edit `LAB - Block risky attachment types`.
2. Add action: **Generate incident report and send it to** → `M365 IT Support`. Include message properties **Sender, Recipients, Subject** only — deliberately no body and no attachment, so the report itself cannot become a malware carrier or leak content.
3. Remove the extra empty “And” action row the editor added, then **Save**.
4. Retest: Ava → Liam, subject `[LAB] Risky attachment incident report test`, attach `lab-test.ps1`.
5. Results: Ava received the rejection NDR again, and the `M365 IT Support` shared mailbox received the generated incident report at **14:49 Toronto** showing sender, recipients, and subject. Report/message IDs and tenant details in the private screenshot stay private.
6. Rule 2 complete, including the admin-visibility path: sender informed, recipient protected, IT notified, trace explains the rejection.

### Step 6 — Create Rule 3 (finance keyword external approval)

1. **Mail flow → Rules → Add a rule → Create a new rule**.
2. Name: `LAB - Finance keyword external approval`.
3. Condition 1: **The recipient → is external/internal → Outside the organization**.
4. Add condition 2: **The subject or body includes** → `invoice`, `payment`, `bank details`, `wire transfer`.
5. Action: **Forward the message for approval to** → Liam Chen.
6. Exception: **Except if → the sender is** Liam Chen.
7. Settings: Enforce; Severity **High** (changed from the “Not specified” default); **check Stop processing**; **check Defer**; Match sender Header; add the design-table comment.
8. Review: Enforce, High, Priority 2, stop true, Defer, approval to Liam, Liam exempt. The portal warned approval actions affect delivery and can be irreversible, requiring **Confirm**.
9. Finish, enable, and verify the Rules list: all three rules **Enabled** at priorities **0 / 1 / 2**, with last-execution times showing Rule 1 and Rule 2 had already fired during validation.

### Step 7 — Validate Rule 3 (held, approved, delivered)

1. Ava → personal external mailbox, subject `[LAB] Invoice payment approval test`, body: “Please review this invoice payment and bank details.”
2. Result: the message was **held for moderation**. Liam received “Your decision is requested” with **Approve / Reject** and a preview of Ava's message. Ava's Sent Items contained a copy — recorded lesson: Sent Items does **not** prove external delivery; the moderation request proves the message was held before leaving.
3. Liam clicked **Approve**.
4. Result: the external mailbox received the message (shown 8:20 PM UTC / **3:20 PM Toronto**). External-mailbox screenshot is private — steps/result only publicly.
5. Rule 3 complete: sensitive outbound finance mail held, human decision recorded, delivery only after approval.

## Validation checklist

- [x] Rule 1 external test tagged `[EXTERNAL]`; internal control untagged.
- [x] Rule 1 exception prevents duplicate tags on already-tagged subjects (by design; reply-chain retest not recorded).
- [x] Rule 2 harmless `.ps1` rejected; sender NDR shows lab explanation; recipient received nothing.
- [x] Rule 2 trace correlation: Transport rule event, 550 5.7.1 `TRANSPORT.RULES.RejectMessage`.
- [x] Rule 2 incident report received by `M365 IT Support` with Sender/Recipients/Subject only.
- [x] Rule 3 outbound finance-keyword mail held; Liam moderation request received.
- [x] Rule 3 approval released the message to the external mailbox.
- [x] All three rules Enabled at priorities 0/1/2 with intended stop-processing behaviour.
- [x] Public evidence redacted; external-mailbox evidence steps/result only.

## Troubleshooting / lessons

### Set a message header is not a user warning

The first Rule 1 action set a hidden header. Users cannot act on metadata they cannot see. Visible warnings need subject prepend (or a disclaimer); headers are for downstream systems and investigation.

### A new rule is disabled until enabled

Finish creates the rule in a Disabled state. Every rule in this project needed an explicit enable step and a Rules-list check. “I created the rule” is not evidence it is enforcing.

### Subject words do not change sender location

The mislabelled “internal control” test sent from outside was still tagged. Conditions evaluate message properties, not test names. Design controls around the property the rule actually checks.

### Hidden file extensions broke the test file

`lab-test.ps1.txt` is a text file; the rule correctly ignores it. Show file-name extensions before preparing attachment tests, and verify the real extension, not the display name.

### Sender NDR ≠ admin notification

Rejection informs the sender only. Admin visibility needs an incident-report action (added and validated), reporting, or trace investigation. Decide the notification path when designing the rule, not after an incident.

### Sent Items does not prove delivery

Ava's moderated message sat in Sent Items while held. The same caution applies to Project 3: prove delivery with trace/recipient evidence, not the sender's folder.

### Shared-mailbox sign-in question (recap during this project)

`M365 IT Support` cannot be signed into directly with its own email/password; the shared-mailbox account is disabled for sign-in by design. Ava/Noah sign in as themselves and open the shared mailbox through delegation (**Open another mailbox** / added shared folder / desktop automapping), preserving individual identity, MFA, auditability, and the licensing model. Creating one: Exchange admin center → Recipients → Mailboxes → Add a shared mailbox, set name/alias, assign Read and manage / Send As / Send on Behalf, enable sent-items copying, then validate from a delegate's Outlook. Distribution groups (Recipients → Groups → Add a group → Distribution) expand to members' inboxes instead of providing a central mailbox — see [Project 2](02-exchange-mailboxes.md).

## Evidence

Private screenshots (26) are kept in the lab record. Only the redacted images below are included in this repository. External-mailbox screenshots are **not** published — steps/result only.

### All three mail-flow rules enabled

Priorities 0–2, stop-processing × / ✓ / ✓, last-execution times from validation.

![Three enabled mail-flow rules at priorities 0 to 2](../../evidence/11-mail-flow-rules-enabled.png)

### Finance approval request

Liam's moderation request with Approve/Reject; external personal address redacted.

![Finance keyword approval request with external address redacted](../../evidence/12-finance-approval-request-redacted.png)

## Cleanup / rollback notes

- Rules can be disabled instantly on the Rules list without deleting them — the safe rollback if a rule misfires in production. Deletion was not performed; all three rules remain enabled in the lab tenant.
- To fully remove: disable first, confirm mail flow normalises, then delete. Record the design (this runbook) before deleting so the control can be rebuilt.
- The harmless `lab-test.ps1` file and test messages may be deleted after evidence capture; deletion not recorded.
- Moderation note: messages held for approval that are never decided eventually expire per moderation settings; exact expiry behaviour was not recorded in this lab.

## Not recorded / gaps

- Exact rule sizes after final edits (Rule 1 was 672 bytes when first created, before later rules existed; final list sizes are visible only in private screenshots).
- Reply-chain duplicate-tag exception was designed and configured but a dedicated retest result was not recorded.
- Reject-path test for Rule 3 (Liam clicking Reject) was not executed; only the Approve path was validated.
- Message/report IDs, IPs, UPNs, tenant domain, and the personal external address exist only in private evidence and are deliberately omitted.
