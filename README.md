# LAB-002 — Microsoft 365 Administration Lab

A hands-on Microsoft 365 administration lab by **Nikhil Murali**, built in a personal trial tenant with fictional users. This is lab work, honestly labelled — not production experience.

The lab models a small company with IT, Finance, HR, and Operations users. Each project is built in the admin portals, validated from the end-user side where possible, troubleshot when it does not behave as expected, and documented with redacted evidence.

- Portfolio page: [LAB-002 · Microsoft 365 Administration Lab](https://nikhilmurali-io.github.io/labs/microsoft-365.html)
- Related lab: [LAB-001 · Microsoft Entra ID & Intune](https://nikhilmurali-io.github.io/labs/intune-entra.html)
- Portfolio home: [nikhilmurali-io.github.io](https://nikhilmurali-io.github.io/)

> **Status:** in progress. Projects 1–5 are complete and validated. Next: SharePoint permissions, Teams policies, then sensitivity labels / DLP.

## Fictional company architecture

### Department users

| User | Job title | Department | Purpose in the lab |
|---|---|---|---|
| Ava Patel | IT Support Specialist | IT | Delegated helpdesk admin; shared-mailbox Send As tester |
| Liam Chen | Finance Analyst | Finance | Distribution-group owner; room-booking tester |
| Sophia Roy | HR Specialist | HR | Recipient/member validation |
| Noah Martin | Operations Coordinator | Operations | Shared-mailbox Send on Behalf tester; room-booking organizer |

All four users were created **without direct licence assignments**. Their usage location was set to **Canada**. Passwords were stored securely by the lab owner and are never documented here.

### Groups

| Group | Type | Members / owner | Purpose |
|---|---|---|---|
| `M365-LAB-Users` | Security group | Ava, Liam, Sophia, Noah | Carries the Office 365 E5 group-based licence assignment |
| `M365-IT` | Security group | Ava | IT access control and policy targeting |
| `M365-Finance` | Security group | Liam | Finance access control and policy targeting |
| `M365-HR` | Security group | Sophia | HR access control and policy targeting |
| `M365-Operations` | Security group | Noah | Operations access control and policy targeting |
| `M365 All Staff` | Microsoft 365 group, private | Ava is owner and member; Liam, Sophia, and Noah are members | Company-wide collaboration identity with group email, calendar, files/SharePoint site, and Planner; Teams intentionally not connected yet |

The licensing group is deliberately separate from the department groups: `M365-LAB-Users` answers “who gets E5?”, while the department groups answer “who may access this department’s resources or receive this department’s policy?” The Microsoft 365 lab groups are also kept separate from the LAB-001 endpoint/Conditional Access groups so Intune and Conditional Access targeting is not affected by accident.

### Licensing and delegated administration

- Office 365 E5 was assigned to `M365-LAB-Users`, not directly to each user.
- Before the four lab users were added, E5 showed **2 of 25 assigned / 23 available**.
- After all four were added, E5 showed **19 of 25 available** (6 assigned), proving group-based licensing consumed one licence per new member.
- Intune and Microsoft Entra ID P2 were deliberately **not** assigned to `M365-LAB-Users`, to avoid consuming licences needed by LAB-001.
- Ava Patel was assigned **Helpdesk Administrator only** — not Global Administrator — to model least-privilege delegated support.

### Exchange recipients built in Project 2

| Recipient | Type | Key settings |
|---|---|---|
| `M365 IT Support` | Shared mailbox | Ava and Noah: Read and manage; Ava: Send As; Noah: Send on Behalf; sent-items copying enabled for both sending types |
| `M365 Finance Updates` | Distribution group | Owner: Liam; members: Liam, Sophia, Noah; external senders disabled |
| `M365 Boardroom 1` | Room mailbox | Capacity 8; visible in the global address list; recurring meetings allowed; 90-day booking window; 8-hour maximum duration; automatic decline outside policy limits and on conflicts |

### Mail-flow rules and Defender policies built in Projects 4–5

| Control | Type | Key settings |
|---|---|---|
| `LAB - External sender warning` | Mail-flow rule, priority 0 | Outside-organization sender → prepend `[EXTERNAL] `; exception if already tagged; do not stop processing |
| `LAB - Block risky attachment types` | Mail-flow rule, priority 1 | `exe/bat/cmd/ps1/js/vbs/scr/msi` → reject with explanation + incident report to `M365 IT Support`; stop processing; fail closed |
| `LAB - Finance keyword external approval` | Mail-flow rule, priority 2 | External recipient + invoice/payment/bank-details/wire-transfer wording → Liam approval; Liam exempt; stop processing; fail closed |
| `LAB - Anti-phishing` | Defender policy, Priority 0 | Scoped to `M365 All Staff`; Aggressive threshold; Liam + Ava impersonation protection; owned domains; intelligence on; AdminOnly quarantine; safety tips on |
| `LAB - Safe Links` | Defender policy, Priority 0 | URL rewriting, internal mail, real-time scan, Teams/Office apps, click tracking, no click-through |
| `LAB - Safe Attachments` | Defender policy, Priority 0 | Dynamic Delivery placeholder/reattach; AdminOnly quarantine; redirect and block-unscanned disabled (trade-off documented) |

## Project index

| # | Project | Status | Runbook |
|---|---|---|---|
| 1 | Tenant foundation — users, groups, group-based licensing, delegated admin | ✅ Complete — 2026-12-29 | [01-tenant-users-groups-licences.md](docs/projects/01-tenant-users-groups-licences.md) |
| 2 | Exchange Online mailboxes and permissions | ✅ Complete — 2026-12-29 | [02-exchange-mailboxes.md](docs/projects/02-exchange-mailboxes.md) |
| 3 | Message trace investigation | ✅ Complete — 2026-12-30 | [03-message-trace-investigation.md](docs/projects/03-message-trace-investigation.md) |
| 4 | Exchange mail-flow rules | ✅ Complete — 2027-01-01 | [04-mail-flow-rules.md](docs/projects/04-mail-flow-rules.md) |
| 5 | Defender for Office 365 | ✅ Complete — 2027-01-01 | [05-defender-office365.md](docs/projects/05-defender-office365.md) |

Each completed project runbook includes prerequisites, exact portal navigation, every object created, setting values, permission assignments, test messages/bookings, validation checks, troubleshooting actually encountered, evidence, and cleanup/rollback notes.

## Skills demonstrated so far

- Microsoft 365 administration and Microsoft Entra ID users/groups
- Security groups vs Microsoft 365 groups vs distribution groups
- Group-based licensing and usage-location awareness
- Delegated administration and least privilege
- Conditional Access MFA impact on administrator roles
- Exchange Online recipient administration
- Shared-mailbox delegation: Read and manage (Full Access) vs Send As vs Send on Behalf
- Shared-mailbox sent-items copying
- Distribution-group ownership, membership, expansion, and external-sender control
- Room mailbox and booking-policy administration
- End-user validation in Outlook on the web
- Message trace investigation in the GUI and Exchange Online PowerShell, including UTC window troubleshooting
- Mail-flow (transport) rules: external warning, risky-attachment rejection with incident reports, finance approval moderation
- Defender for Office 365: anti-phishing impersonation protection, Safe Links, Safe Attachments Dynamic Delivery, quarantine/submissions, auditing
- Anti-spam and anti-malware default action mapping (Junk vs quarantine vs reject, ZAP)
- Troubleshooting with evidence instead of assumptions

## Safety and redaction note

This repository is prepared for public portfolio use. The following are **never** included:

- Tenant name or tenant domain
- User principal names (UPNs) or full email addresses
- Object IDs, device IDs, or other tenant identifiers
- Passwords, MFA QR codes, verification codes, meeting links, or meeting passcodes
- Personal email addresses
- Message IDs, report IDs, IP addresses, internal server hostnames, or Safe Links token URLs
- External-email evidence screenshots — external tests are documented as steps/result only

Evidence screenshots are cropped/redacted before inclusion. Fictional display names, group names, mailbox names, aliases, and setting values are shown because they are the lab design itself.

## Roadmap

Priority sequence actually followed before the Office 365 E5 trial expiry: tenant foundation → Exchange mailboxes → message trace → mail-flow rules → Defender for Office 365. Projects 1–5 are complete; everything below is planned unless its runbook says otherwise.

### Next

6. SharePoint site, library, and permissions — **next**
7. Teams meeting, messaging, guest, and app policies
8. Purview sensitivity labels
9. Data Loss Prevention (DLP)

### Then

10. OneDrive sharing and Known Folder Move
11. SharePoint/OneDrive sharing governance
12. Retention policies

### Advanced

13. Audit, eDiscovery, and legal hold
14. Microsoft 365 Conditional Access and session controls
15. PowerShell and Microsoft Graph automation
16. Secure Score and attack simulation
17. Capstone: phishing incident response

Priority before the Office 365 E5 trial expiry around 2027-01-15 is: SharePoint → Teams → sensitivity labels → DLP, capturing redacted evidence after each project.

## How to read these runbooks

- **Objective** explains why the project exists.
- **Design / settings** records the exact values chosen.
- **Step-by-step build** records the portal navigation and actions in the order they were done.
- **Validation** records the checks that proved the build worked, including end-user tests.
- **Troubleshooting / lessons** records what actually went wrong or confused, how it was diagnosed, and what fixed it.
- **Evidence** links the redacted screenshots included in [`evidence/`](evidence/).
- **Cleanup / rollback** explains how the objects could be removed or reversed safely.
- If a detail was not recorded during the build, the runbook says **“not recorded”** rather than inventing it.
