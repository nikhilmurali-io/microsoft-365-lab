# Project 5 — Defender for Office 365

**Status:** ✅ Complete — 2027-01-01  
**Lab:** LAB-002 Microsoft 365 Administration  
**Depends on:** [Project 1 — Tenant foundation](01-tenant-users-groups-licences.md), [Project 2 — Exchange mailboxes](02-exchange-mailboxes.md), [Project 4 — Mail-flow rules](04-mail-flow-rules.md)  
**Portfolio:** [LAB-002 · Microsoft 365 Administration Lab](https://nikhilmurali-io.github.io/labs/microsoft-365.html)

## Objective

Configure Microsoft Defender for Office 365 email protection for the lab users and validate it with safe test messages, links, and attachments only — no real malware, no real phishing.

The protection stack, and the question each layer answers:

| Layer | Question it answers |
|---|---|
| Anti-phishing | Is the sender impersonating a trusted user/domain, or spoofing identity? |
| Safe Links | Where does this link actually go **at click time**, including links that turn malicious after delivery? |
| Safe Attachments | What does this file do when detonated in a sandbox? |
| Anti-spam (EOP) | Is this spam/bulk/phishing by content, reputation, authentication, and bulk signals — Junk or quarantine? |
| Anti-malware (EOP) | Is this known malware or a risky common attachment type — reject/quarantine, including after delivery (ZAP)? |
| Quarantine policy | Who is notified about held mail, and who may release it? |
| Submissions + auditing | How are false positives/negatives reported to Microsoft, and what evidence exists for admin/user actions? |

## Prerequisites

- Projects 1–4 complete: Ava, Liam, Sophia, Noah; `M365 All Staff` Microsoft 365 group with all four as members (Ava owner); `M365 IT Support` shared mailbox; mail-flow rules from Project 4 enabled.
- Office 365 E5 trial licence assigned through `M365-LAB-Users` (Defender for Office 365 Plan 2 features included in E5). Trial expiry 2027-01-15 with recurring billing off, so evidence was captured during the build.
- Microsoft Defender portal access as lab Global Administrator: **Policies & rules → Threat policies**.
- Exchange Online PowerShell available from Project 3 for the organization-customization check.
- A personal external mailbox for controlled inbound tests (address omitted everywhere; external evidence steps/result only).
- Redaction plan: tenant domain, UPNs/full addresses, personal email, message/report IDs, Safe Links token URLs, and IPs never appear in public evidence.

## Design decisions

- **Custom policies instead of presets.** Preset **Standard protection** and **Strict protection** were both **Off**. They were deliberately left off so custom policies could be built, scoped, and evidenced for learning; preset policies override custom settings for included users, which would have hidden the effect of the lab's own choices. In production, presets are Microsoft's recommended baseline — this was a lab-learning decision, recorded as such.
- **Scope = `M365 All Staff`.** The first scoping attempt used `M365-LAB-Users` and failed: that is a plain security group (built for licensing in Project 1) and is **not mail-enabled**, so Defender's Groups field returned “No data available”. Defender policy group scope needs a mail-enabled group (Microsoft 365 group, distribution group, or mail-enabled security group). `M365 All Staff` contains all four lab users and was used for every custom policy in this project.
- **Admin-only quarantine for high-risk detections.** Impersonation, spoof, high-confidence phishing, and malware actions use `AdminOnlyAccessPolicy`, so the recipient cannot self-release a convincing fake. A quarantine policy controls notification, who may release, and retention; for phishing/impersonation, admin review is the safer default despite the false-positive delay trade-off.
- **Safe Links: rewrite + track + no click-through.** URL rewriting on so click-time checking is visible and testable; click tracking on for SOC evidence; users may not click through a blocked original URL.
- **Safe Attachments: Dynamic Delivery.** Message body delivered immediately, attachment replaced by a placeholder during detonation, clean file reattached, malicious file quarantined. This balances user productivity against protection better than holding the whole message (Block) or delivering-and-tracking (Monitor). Trade-off recorded in Step 5: the block-unscanned/encrypted-attachments option belongs to the Block action and was not available with Dynamic Delivery in this portal flow.

## Step-by-step build

### Step 1 — Inspect current state: dashboard, threat policies, presets

1. Open the Microsoft Defender portal home. Recorded state: Secure Score **40.9%** (109.19/267 points, calculated 2026-12-31), 0 users at risk, 0% noncompliant devices. Decision: do not chase Secure Score first; configure the email policies, which is the project objective.
2. Go to **Policies & rules → Threat policies**. Inventory recorded:
   - Templated policies: Preset Security Policies, Configuration analyzer.
   - Policies: Anti-phishing, Anti-spam, Anti-malware, Safe Attachments, Safe Links.
   - Rules: Tenant Allow/Block Lists, Email authentication settings, Advanced delivery, Enhanced filtering, Quarantine policies.
3. Open **Preset Security Policies**: Standard protection **Off**, Strict protection **Off** (with the built-in protection note for paid email/collaboration security tenants). Record the custom-policy decision above and continue.

### Step 2 — Create `LAB - Anti-phishing`

1. **Threat policies → Anti-phishing**. Existing state: `Office365 AntiPhish Default (Default)`, Always on, Priority Lowest; 0 impersonated domains/users in the past 7 days.
2. Click **Create**. Name: `LAB - Anti-phishing`. Description records lab impersonation protection, safety tips, and quarantine (exact description text not recorded).
3. **Users, groups, and domains** page — scope troubleshooting:
   - Typing `M365-LAB-Users` in the **Users** field returned “No data available”: users, groups, and domains are separate fields.
   - Typing `M365-LAB-Users` in the **Groups** field also returned “No data available”: the licensing security group is not mail-enabled.
   - Fix: scope to **`M365 All Staff`** in the Groups field. Accepted.
4. **Phishing threshold & protection** page:
   - Phishing threshold: move from **1 - Standard** to **2 - Aggressive**. (Slider troubleshooting: click the slider track/second position, or focus the handle and use the Right-arrow key.)
   - **Enable users to protect**: add **Liam Chen** and **Ava Patel** (2 of 350). Concept: specific identities attackers pretend to be — for example external mail with display name “Liam Chen” from a free-mail address asking for a payment change. Protect executives, Finance, IT, HR, and key external partners, up to 350.
   - **Enable domains to protect**: check **Include domains I own**; custom domains left at 0. Concept: lookalike-domain impersonation (misspelled/extra-word/character-substituted domains). “Domains I own” = verified tenant domains; custom domains would add partner/vendor/bank/payroll domains. User protection guards identity; domain protection guards the sending domain.
   - **Trusted senders and domains**: leave at 0 — every trusted entry is a hole in impersonation protection and needs a proven reason.
   - **Enable mailbox intelligence**: checked.
   - **Enable intelligence for impersonation protection**: checked.
   - **Spoof** section: **Enable spoof intelligence** checked (0 spoofed emails in past 7 days at build time).
   - No safety-tip options appear on this page; they are on the Actions page.
5. **Actions** page:
   - If user impersonation: **Quarantine the message** (changed from “Don't apply any action”).
   - If domain impersonation: **Quarantine the message**.
   - If mailbox intelligence detects an impersonated user: **Quarantine the message**.
   - Apply quarantine policy: **`AdminOnlyAccessPolicy`** for the impersonation actions.
   - **Honor DMARC record policy when detected as spoof**: checked.
   - DMARC `p=quarantine`: **Quarantine the message**. DMARC `p=reject`: **Reject the message**.
   - If spoof intelligence detects spoofing: changed from **Move to Junk** to **Quarantine the message** + `AdminOnlyAccessPolicy`.
   - Safety tips — check all: first contact safety tip; user impersonation safety tip; domain impersonation safety tip; unusual characters safety tip; `(?)` for unauthenticated senders; `via` tag. Reasoning: safety tips are the user-facing warning layer on mail that is delivered; quarantine handles mail that must not be delivered.
6. **Review** page check: scope `M365 All Staff`, threshold 2 Aggressive, 2 protected users, owned domains on / custom 0, trusted 0, mailbox + impersonation + spoof intelligence on, impersonation/spoof quarantine with AdminOnly, DMARC reject honoured, all safety tips on. (The review screenshot contains the tenant group address — private evidence.)
7. Click **Submit**. First attempt **failed**: “Client Error — An error occurred when creating the policy.” Detailed error: BadRequest, `InvalidOperationDehydratedContextException`, command not allowed until `Enable-OrganizationCustomization` is run. Only the default policy existed afterwards — no partial/duplicate policy.
8. Diagnose in Exchange Online PowerShell (new/trial tenants can start “dehydrated”, blocking some customizations until organization customization is enabled):

   ```powershell
   Connect-ExchangeOnline
   Enable-OrganizationCustomization
   Get-OrganizationConfig | Select-Object Name, IsDehydrated
   ```

   Result: `Enable-OrganizationCustomization` reported customization was **already enabled**; `IsDehydrated` was **False**. (Tenant name in the output is private.) Interpretation: the portal error was stale/propagation-related, not a real tenant block.
9. Retry creation with the identical settings. If it had failed again, the planned isolation step was scoping to the four users individually instead of the group.
10. Result: **`LAB - Anti-phishing` created, Policy on, Priority 0, effective immediately**, above the Always-on default.

### Step 3 — Create `LAB - Safe Links`

1. **Threat policies → Safe Links**. Existing state: Built-in protection (Microsoft), On, Priority Lowest.
2. Click **Create**. Name: `LAB - Safe Links`. Description records URL rewriting, click-time checking, tracking, and no click-through (exact text not recorded). Scope: **`M365 All Staff`**.
3. **Protection settings** — every option reviewed before saving:
   - **Email Safe Links**: On — rewrite URLs in email and check at click time.
   - **Apply Safe Links to email messages sent within the organization**: On — internal mail can still carry compromised-account phishing.
   - **Apply real-time URL scanning for suspicious links and links that point to files**: On — scan the destination, including file links, when clicked.
   - **Wait for URL scanning to complete before delivering the message**: On — stronger protection; trade-off is possible delivery delay.
   - **Do not rewrite URLs, do API checks only**: **unchecked** (was checked by default). API-only mode checks without rewriting, which hides the protection from users and makes validation invisible; rewriting was wanted for this lab.
   - **Do not rewrite the following URLs**: list left at 0 — every allowlisted URL is an unchecked hole; add only with proven breakage.
   - **Teams Safe Links**: On — links in Teams are checked at click time (Teams links are not rewritten; checking happens on click).
   - **Office 365 Apps Safe Links**: On — links in Office documents/apps are checked.
   - **Track user clicks**: On — click telemetry is core SOC evidence for “who clicked the phishing link?”.
   - **Let users click through to the original URL**: **unchecked** (was checked by default) — a user must not be able to continue to a URL Defender has blocked.
   - **Display the organization branding on notification pages**: Off — optional trust cue; not needed for the lab.
4. **Notification & URL** page: keep the **default notification text**; leave **custom URLs** unchecked. Custom text is a production helpdesk-contact option; custom URLs are exceptions only with proven need.
5. Review check: scope `M365 All Staff`; email/internal/real-time/wait on; Do-not-rewrite Off; do-not-rewrite list 0; Teams on; Office apps on; track clicks on; click-through Off; branding Off; custom notification/custom URLs Off.
6. Submit. Result: **`LAB - Safe Links` Policy on, Priority 0**, above Built-in protection.

### Step 4 — Validate Safe Links (plain text vs hyperlink, decode safely)

1. First test: Ava → Liam, subject `[LAB] Safe Links rewrite test`, body containing `https://example.com` typed as text.
2. Liam received it at 18:02 Toronto. The visible text read `example.com`, and the right-click menu offered Copy / Copy clean link / Copy link to highlight / Go to the address — but **no “Copy link address”**. Diagnosis: the URL was sent as **plain text, not a real hyperlink**, so there was no link target to rewrite. Display text staying original is normal even when rewriting works; the hidden link target is what changes.
3. Resend correctly: Ava → Liam, subject `[LAB] Safe Links hyperlink test`, display text “Open Example Domain”, inserted with **Ctrl+K** pointing to `https://example.com`.
4. Copy the link address from Liam's copy and inspect only its beginning: it was a **`can01.safelinks.protection.outlook.com`** wrapper URL whose encoded `url=` parameter pointed to `example.com`. ✅ Rewriting proven. The full wrapper URL contains tenant/user tracking data and a signature — it is private and is never published; do not paste full Safe Links URLs into public tools or documents.
5. Liam clicked the rewritten link: **Example Domain opened**. ✅ Click-time check passed a safe destination.
6. Decoding lesson recorded during validation:
   - The destination is the `url=` query parameter, URL-encoded (`%3A` = `:`, `%2F` = `/`). Decoding it locally is safe; **visiting** a decoded suspicious URL is not.
   - PowerShell: `[uri]::UnescapeDataString(...)` on the encoded value, or parse the query string from the clipboard. Browser DevTools Console: `decodeURIComponent("https%3A%2F%2Fexample.com%2F")`, or `new URL(<wrapper>).searchParams.get("url")` — run only code you understand, never random JavaScript from the message.
   - Never paste a full tenant Safe Links token into public decoder websites. Inspect the decoded domain spelling, then investigate through Defender Explorer/message trace/threat intelligence without visiting the link.

### Step 5 — Create `LAB - Safe Attachments`

1. **Threat policies → Safe Attachments**. Existing state: Built-in protection (Microsoft), On, Priority Lowest.
2. Click **Create**. Name: `LAB - Safe Attachments`. Scope: **`M365 All Staff`**.
3. **Settings** — unknown-malware response options compared:
   - **Off**: no detonation scanning. Rejected.
   - **Monitor**: deliver with attachment, track detection results. Weakest useful option; users can open the file before a verdict.
   - **Block**: hold the whole message until detonation completes; detected malware quarantined admin-only. Strong, but delays all mail with attachments.
   - **Dynamic Delivery**: deliver the body immediately with a placeholder, detonate in the background, reattach if clean, quarantine if malicious. **Selected** — best balance, and the placeholder/reattach behaviour is directly observable evidence.
4. Quarantine policy: **`AdminOnlyAccessPolicy`** (default shown; kept).
5. **Enable redirect**: left unchecked. Redirect (send detected attachments to an admin/security mailbox for review) only supports the Monitor action, so it does not apply to Dynamic Delivery.
6. Review check: scope `M365 All Staff`, Dynamic Delivery, redirect Disabled, quarantine AdminOnly, **Block unscanned attachments: Disabled**.
7. Block-unscanned investigation: there was no control to enable it in this flow. Microsoft documentation confirms the block-encrypted/unscanned-attachments setting is available when **Block** is the selected unknown-malware response, to quarantine encrypted attachments Safe Attachments cannot scan/detonate. Decision: keep Dynamic Delivery for placeholder/reattach validation and document the trade-off — with Dynamic Delivery, an unscannable (for example password-encrypted) attachment is not held by this setting; environments that must fail closed on unscannable files should choose Block + block-unscanned and accept delivery delay.
8. Submit. Result: **`LAB - Safe Attachments` Policy on, Priority 0**, Dynamic Delivery, AdminOnly quarantine, redirect Disabled, block unscanned Disabled.

### Step 6 — Validate Safe Attachments Dynamic Delivery

1. Ava → Liam, subject `[LAB] Safe Attachments dynamic delivery test`, body stating it tests Dynamic Delivery with a harmless file, with a clean 6 MB attachment.
2. Liam received the message at **20:41 Toronto** with the body readable immediately and the attachment shown as a placeholder: **“Safe Attachments Scan In Progress” / Outlook Item**. ✅ Dynamic Delivery placeholder proven — the user can read the mail but cannot open the unscanned file.
3. After scanning completed, refreshing the message showed the placeholder replaced by the clean 6 MB attachment. ✅ Reattach proven.
4. Note recorded: with small/clean files the placeholder can be replaced very quickly; catching it may need the recipient to open the message immediately after sending.

### Step 7 — Verify global file-protection settings

1. **Threat policies → Safe Attachments → Global settings** (exact navigation label as shown in the portal).
2. Verified, no change needed:
   - Protect files in **SharePoint, OneDrive, and Microsoft Teams**: **On**.
   - **Safe Documents for Office clients**: **On**.
   - Allow people to click through Protected View even if Safe Documents identified the file as malicious: **Off**.
3. Reasoning: email is only one delivery path. The same detonation/Protected View protection must cover files arriving through collaboration storage and Teams, and a malicious verdict must not be click-through-able by the user.

### Step 8 — Review Quarantine

1. Defender portal → **Email & collaboration security → Review → Quarantine**. Tabs: Email, Files, Teams messages. Filters included last 30 days and “don't show blocked senders”; columns included time, subject, sender, quarantine reason, release status, policy type, expiry, recipient.
2. Result: **nothing in quarantine**. Interpretation recorded as expected, not a failure:
   - external warning test (Project 4) was delivered with a tag, not held;
   - risky `.ps1` was **rejected** by the mail-flow rule, not quarantined;
   - Safe Links test was clean and delivered;
   - Safe Attachments test was clean and reattached;
   - no impersonation/spoof/malware detection had occurred yet.
3. Lesson: an empty quarantine after clean tests proves nothing is broken. Quarantine evidence requires a detection whose action is quarantine.

### Step 9 — GTUBE spam test (inconclusive — not quarantine proof)

A safe GTUBE test was chosen to try to produce a spam/quarantine detection without real malicious content. The GTUBE string is a standard anti-spam test signature; exact string is a public test pattern and is recorded in the private lab notes.

1. Attempt 1: external personal mailbox → Ava, subject `[LAB] GTUBE quarantine test`. The body as received was **missing the first character** of the signature. Result: delivered to Ava's Inbox with the `[EXTERNAL]` tag. A broken signature is not a test.
2. Attempt 2: resent, but rich-text formatting interpreted the asterisks in the signature as italic markup and **stripped them**, corrupting the string. Result: delivered again.
3. Attempt 3: resent in **plain-text mode** (Outlook: Format text → Plain text; Gmail: three-dot menu → Plain text mode), subject `[LAB] GTUBE quarantine test 3`, body containing only the exact signature.
   - Sender Sent Items confirmed the exact string was sent.
   - Ava did **not** receive it (Inbox or Junk).
   - Defender Quarantine search for `GTUBE`: nothing.
   - Message trace search (sender/recipient/subject, window extended to the following day to rule out the UTC error from Project 3): the test-3 message **did not appear**. The two earlier GTUBE attempts traced as Delivered.
4. Conclusion recorded honestly: **inconclusive**. The exact-signature message appears to have been filtered on the sender side or at the edge before becoming a traceable tenant message. Without a quarantine record or a trace status (FilteredAsSpam/Quarantined/Failed), this project does **not** claim GTUBE quarantine validation. Chasing it further was stopped deliberately; the quarantine review itself (Step 8) and the action mappings (Step 11) are the evidence.
5. External-mailbox screenshots from this step are private; steps/result only publicly.

### Step 10 — Review Submissions and turn on auditing

1. The Review page shows only Quarantine and Restricted entities in this portal layout. Submissions lives under **Investigation & response → Actions & submissions → Submissions**, direct page `security.microsoft.com/reportsubmission`.
2. Submissions state: tabs **Emails, Teams messages, Email attachments, URLs, User reported**; totals for past 7 days **0 pending / 0 completed**; “Submit to Microsoft for analysis” available.
3. Banner found: **auditing was off** — user/admin activity was not being recorded for reports. Clicked **Turn on auditing**; the banner cleared.
4. Reasoning: quarantine release is only half the workflow. Submissions report false positives/false negatives to Microsoft for reanalysis and create an audit trail; without auditing, actions such as quarantine release, submissions, and policy changes lack evidence. Turning auditing on also prepares the later audit/eDiscovery project.
5. No test submission was sent; the workflow was reviewed, not exercised. Recorded as a gap below.

### Step 11 — Review anti-spam and anti-malware defaults

1. **Threat policies → Anti-spam**. Defaults, all Always on / Lowest priority: Anti-spam inbound policy (Default), Connection filter policy (Default), Anti-spam outbound policy (Default).
2. Open **Anti-spam inbound policy (Default)** and record:
   - Bulk email threshold: **7**.
   - Advanced spam filter properties (URL to .biz/.info, image links, numeric IP URL, URL redirect, empty messages, JavaScript/VBScript in HTML, object/frame/embedded/form tags, web bugs, sensitive words, SPF hard fail, Sender ID hard fail, backscatter, international spam languages/regions): **Off**. Test mode action: None.
   - Actions: **Spam → Move to Junk**; **High confidence spam → Junk**; **Phishing → Junk**; **High confidence phishing → Quarantine** with `AdminOnlyAccessPolicy`; **Bulk → Junk**. Bulk moves: NotSet. Intra-organizational action scope: Default.
   - Spam safety tips: **On** for spam and phishing messages.
   - Interpretation: ordinary spam-classified mail (including a GTUBE-classified message, had it reached the tenant) goes to **Junk**, not quarantine. Only high-confidence phishing quarantines by default. This action mapping is required knowledge before interpreting any “missing mail” report.
3. **Threat policies → Anti-malware**. Default (Default), Always on, Lowest priority. Open it and record:
   - **Common attachments filter: On**, covering types including `.ace`, `.apk`, `.app`, `.appx`, `.ani`, `.arj`, `.bat`, `.cab`, `.cmd`, `.com` and 43 other file types.
   - When these file types are found: **Reject the message with an NDR**.
   - **Zero-hour auto purge (ZAP) for malware: On** — malware detected after delivery can be purged from mailboxes retroactively.
   - Notify admin about undelivered internal/external messages: **Off**. Customize notifications: Off.
   - Quarantine policy: `AdminOnlyAccessPolicy`.
   - Interpretation: this EOP layer overlaps the Project 4 mail-flow rule by design — defence in depth. The transport rule gives a custom explanation plus incident report for the lab's chosen extensions; anti-malware rejects its broader common-type list and adds known-malware detection plus ZAP.
4. No custom anti-spam/anti-malware policies were created; defaults were reviewed and recorded. Recorded as a deliberate scope decision, not an omission.

## Validation checklist

- [x] Preset Standard/Strict confirmed Off; custom-policy decision recorded.
- [x] `LAB - Anti-phishing` created after scope and dehydrated-tenant troubleshooting; Policy on, Priority 0.
- [x] Anti-phishing settings verified on Review: Aggressive threshold, 2 protected users, owned domains, intelligence on, AdminOnly quarantine, DMARC handling, safety tips.
- [x] `LAB - Safe Links` created; Policy on, Priority 0; rewriting/tracking/no-click-through verified.
- [x] Safe Links plain-text non-rewrite diagnosed; real hyperlink rewritten to Safe Links wrapper; click opened safe destination.
- [x] `LAB - Safe Attachments` created; Policy on, Priority 0; Dynamic Delivery + AdminOnly quarantine.
- [x] Dynamic Delivery placeholder observed; clean attachment reattached after scanning.
- [x] Global SharePoint/OneDrive/Teams protection and Safe Documents verified On; Protected View click-through Off.
- [x] Quarantine reviewed; empty result correctly interpreted.
- [x] GTUBE attempted safely; exact-signature result documented as inconclusive, not claimed as quarantine proof.
- [x] Submissions reviewed; auditing turned on.
- [x] Anti-spam inbound actions and anti-malware default recorded.
- [x] Public evidence redacted; no Safe Links token, tenant domain, UPNs, personal email, or message IDs published.

## Troubleshooting / lessons

### Mail-enabled group scope

Defender group scoping silently returns no results for a non-mail-enabled security group. `M365-LAB-Users` (licensing) and `M365 All Staff` (collaboration) look similar in a group list but only the mail-enabled group can scope email policies. Check group type before debugging the policy.

### Dehydrated-tenant creation error

`InvalidOperationDehydratedContextException` blocked the first anti-phishing save. PowerShell proved customization was already enabled and `IsDehydrated = False`, so the fix was a clean retry with identical settings — after first confirming no partial policy had been created, to avoid duplicates.

### Plain-text URL is not a hyperlink

Safe Links rewrites link targets. A typed URL with no hyperlink has no target, so nothing rewrites and the context menu lacks “Copy link address”. Insert links with Ctrl+K when testing, and judge rewriting by the copied link target, not the display text.

### Dynamic Delivery vs Block-unscanned trade-off

Block-unscanned/encrypted protection belongs to the Block response. Choosing Dynamic Delivery gains immediate body delivery with placeholder evidence, and gives up fail-closed handling of unscannable attachments in this configuration. State the trade-off in the design; do not present Dynamic Delivery as strictly stronger.

### GTUBE formatting traps

A missing first character and rich-text asterisk stripping both silently invalidated the test signature. Plain-text mode is required. Even then, sender-side/edge filtering can prevent a traceable tenant record — without trace/quarantine evidence, report the test as inconclusive.

### Empty quarantine is a result, not a failure

Clean tests deliver, transport-rule rejections reject, and only quarantine-action detections populate quarantine. Interpret the empty queue against the action mappings before changing policy.

### Auditing off by default in this tenant

The Submissions banner exposed that user/admin activity was not being audited. Security tooling without audit evidence cannot answer “who released/changed/submitted this?” — check auditing early in any tenant build.

## Evidence

Private screenshots (49) are kept in the lab record. Only the redacted images below are included in this repository. No Safe Links wrapper/token screenshot is published.

### Anti-phishing policy created

Confirmation that `LAB - Anti-phishing` was created and takes effect immediately, after the scope and dehydrated-tenant troubleshooting.

![New anti-phishing policy created confirmation](../../evidence/13-antiphishing-policy-created.png)

### Safe Attachments Dynamic Delivery placeholder

Message body delivered immediately; attachment held as “Safe Attachments Scan In Progress” placeholder.

![Safe Attachments Scan In Progress placeholder in Liam's message](../../evidence/14-safe-attachments-scan-in-progress.png)

### Clean attachment reattached

After detonation scanning, the placeholder was replaced by the clean 6 MB attachment.

![Clean attachment reattached after Safe Attachments scanning](../../evidence/15-safe-attachments-reattached.png)

## Cleanup / rollback notes

- Custom policies can be turned off or deleted in Threat policies, returning scope to the Always-on defaults / built-in protection. Nothing was removed; all three custom policies remain On at Priority 0 in the lab tenant.
- Before deleting a policy in production, record its full settings (this runbook) and confirm which default/preset will cover the users afterwards, so protection does not silently drop.
- Auditing, once on, should stay on; turning it off destroys future evidence.
- Test messages may be deleted after evidence capture; deletion not recorded. No quarantine release was performed because quarantine was empty.

## Not recorded / gaps

- Exact description text entered for the three custom policies was not recorded.
- No live impersonation/spoof detection was triggered; anti-phishing validation is configuration + Review verification, not a detected-attack test. No real phishing content was used, by design.
- GTUBE quarantine validation is **not** claimed; the exact-signature test was inconclusive (Step 9).
- No message was actually submitted through Submissions; the workflow and auditing were reviewed/enabled only.
- Custom anti-spam and anti-malware policies were not created; defaults were reviewed only.
- Safe Links click-tracking report/Explorer correlation for the test click was not captured.
- Tenant domain, UPNs, personal email, message/report IDs, IPs, and the full Safe Links token URL exist only in private evidence and are deliberately omitted.
