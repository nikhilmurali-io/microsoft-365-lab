# Project 1 — Tenant foundation: users, groups, group-based licensing, and delegated admin

**Status:** ✅ Complete — 2026-12-29  
**Lab:** LAB-002 Microsoft 365 Administration  
**Portfolio:** [LAB-002 · Microsoft 365 Administration Lab](https://nikhilmurali-io.github.io/labs/microsoft-365.html)

## Objective

Build the identity and collaboration foundation for a fictional Microsoft 365 company with IT, Finance, HR, and Operations users, using:

- automated licence assignment through group-based licensing instead of manual per-user licensing;
- separate groups for licensing, department access/policy targeting, and company-wide collaboration;
- least-privilege delegated administration instead of giving the IT support user Global Administrator;
- end-user validation to prove the design works, not just that the admin portal accepted the settings.

This project comes first because every later Exchange, SharePoint, Teams, Defender, and Purview project depends on the right users, groups, and licences existing.

## Prerequisites

- A Microsoft 365 trial tenant where the lab owner has Global Administrator access for the initial build.
- Office 365 E5 licences available. In this build, E5 initially showed **2 of 25 assigned, 23 available**, so there was room for four lab users.
- A separate private/incognito browser window for end-user validation, so the test user session does not mix with the Global Administrator session.
- Secure storage for the fictional users’ passwords. Passwords are never written in this runbook or shown in evidence.
- Awareness that Conditional Access in the tenant may require MFA registration for administrator roles. That happened for Ava and was treated as expected validation, not a failure.
- Redaction plan before screenshots are shared: tenant domain, UPNs/full email addresses, and object IDs must be cropped or blacked out.

## Design / settings

### Users created

All four users were created with **no direct licence**, **user role only** at creation, and **usage location: Canada**. Usage location matters because licence assignment depends on it.

| Display name | Job title | Department | Direct licence at creation | Initial admin role |
|---|---|---|---|---|
| Ava Patel | IT Support Specialist | IT | None | None at creation; Helpdesk Administrator added later in this project |
| Liam Chen | Finance Analyst | Finance | None | None |
| Sophia Roy | HR Specialist | HR | None | None |
| Noah Martin | Operations Coordinator | Operations | None | None |

Exact usernames/UPNs are intentionally omitted from this public runbook. A user template was **not** saved, to avoid reusing one department’s settings or password pattern for the others.

### Licensing design

| Setting | Value | Reason |
|---|---|---|
| Licensing group | `M365-LAB-Users` | One group controls who receives E5 |
| Group type | Security group | Its job is access/licensing; it does not need a shared mailbox, site, calendar, or Teams channel |
| Microsoft Entra role assignment for the group | No | Least privilege; the group itself should not be assignable to admin roles |
| Initial membership | Empty | Attach the licence to the group before adding users, then watch licence consumption change as users join |
| Licence assigned to group | Office 365 E5 | Provides Exchange, SharePoint, Teams, Defender, Purview, and other services needed by later projects |
| E5 apps/services | Left on | Later projects need the services; disabling them now would create artificial blockers |
| Intune assigned to `M365-LAB-Users` | No | Avoid consuming Intune licences needed by LAB-001 |
| Microsoft Entra ID P2 assigned to `M365-LAB-Users` | No | Avoid consuming P2 licences needed by LAB-001 |
| E5 before lab users | 2/25 assigned, 23 available | Baseline |
| E5 after Ava only | 22/25 available | Proved Ava consumed one licence through group membership |
| E5 after all four lab users | 19/25 available (6 assigned) | Proved all four consumed licences through the group |

### Department security groups

Department groups were created manually first. Dynamic membership rules based on the Department attribute are a later automation comparison, not part of this completed project.

| Group | Type | Entra role assignment | Member |
|---|---|---|---|
| `M365-IT` | Security group | No | Ava Patel |
| `M365-Finance` | Security group | No | Liam Chen |
| `M365-HR` | Security group | No | Sophia Roy |
| `M365-Operations` | Security group | No | Noah Martin |

Reasoning: the licensing group answers “who gets E5?” Department groups answer “who may access this department’s resources?” and “which team should this policy target?” For example, a Finance SharePoint library or an HR DLP/sensitivity policy should target only the relevant department group, not everyone who has a licence.

### Company-wide collaboration group

| Setting | Value |
|---|---|
| Name | `M365 All Staff` |
| Type | Microsoft 365 group |
| Privacy | Private |
| Description | Company-wide Microsoft 365 lab collaboration group |
| Alias | `m365-all-staff` |
| Owner | Ava Patel |
| Members | Ava Patel, Liam Chen, Sophia Roy, Noah Martin |
| Teams connected | No — deliberately not connected yet |
| Provisioned resources observed | Group email, SharePoint site, Add Teams prompt |

The existing default public **All Company** group was not used. A separate private lab group keeps the fictional company structure clean and avoids changing tenant-default behaviour.

### Delegated administration

| Setting | Value | Reason |
|---|---|---|
| User | Ava Patel | IT Support Specialist is the natural delegated support account |
| Role | Helpdesk Administrator | Routine support such as password resets without tenant takeover, role assignment, or major security-setting changes |
| Global Administrator | Not assigned | Least privilege |
| Assignment type in this project | Permanent assignment for the basic model | Production would prefer PIM-eligible activation; that comparison belongs to a later identity project |

## Step-by-step build

> Portal labels can change over time. The navigation below records the route used for this build. If a label differs in a future tenant, follow the equivalent object page rather than forcing the old label.

### Step 1 — Verify licence availability before creating users

**Why first:** creating users before checking licence count can leave accounts unlicensed or consume licences needed elsewhere.

1. Open the **Microsoft 365 admin center**.
2. Go to **Billing → Licenses**.
3. Open **Office 365 E5**.
4. Confirm the starting count: **2 of 25 assigned, 23 available**.
5. Confirm there are enough available licences for four lab users without touching licences already in use.

**Expected result:** E5 has at least four licences available.

### Step 2 — Create the licensing security group

**Why a security group:** this group’s only job is licensing/access control. It does not need group email, a shared calendar, files, Planner, or Teams, so a Microsoft 365 group would add collaboration resources that are not wanted here.

1. In the Microsoft 365 admin center, go to **Teams & groups → Active teams & groups**.
2. Open the **Security groups** tab.  
   - Important: a security group will not appear under the **Teams & Microsoft 365 groups** tab. Looking on the wrong tab was the first confusion in this build.
3. Choose **Add a security group**.
4. Name the group **`M365-LAB-Users`**.
5. Set **Microsoft Entra role assignment** to **No**.
6. Create the group with **no members yet**.
7. Confirm the group exists as a security group with 0 members.

**Expected result:** `M365-LAB-Users` exists, empty, ready to receive the licence assignment.

### Step 3 — Assign Office 365 E5 to the licensing group

**Why before adding users:** attaching the licence while the group is empty makes the later licence-count change easy to prove. When users join, consumption should move exactly by the number of new members.

1. Stay in **Teams & groups → Active teams & groups → Security groups**.
2. Open **`M365-LAB-Users`**.
3. Open **Licenses and apps**.
4. Assign **Office 365 E5** to the group.
5. Leave E5 apps/services on for later Exchange, SharePoint, Teams, Defender, and Purview projects.
6. Do **not** assign Intune or Microsoft Entra ID P2 to this group.
7. Save/confirm the assignment.
8. Check the count again. With the group still empty, E5 still showed **2/25 assigned**; no new licence was consumed yet.

**Expected result:** E5 is assigned to the group, but consumption does not change until members are added.

### Step 4 — Create Ava Patel first, without a direct licence

**Why Ava first:** she is the IT/delegated-admin test user, so proving licensing and sign-in with Ava validates the design before repeating it for the other departments.

1. In the Microsoft 365 admin center, go to **Users → Active users**.
2. Choose **Add a user**.
3. Create **Ava Patel** with:
   - Job title: **IT Support Specialist**
   - Department: **IT**
   - Usage location: **Canada**
   - Licence: **none / no direct licence**
   - Role: **user only** at creation
   - Password: set by the lab owner and stored securely; never recorded here
4. Review the summary page before finishing.
5. Finish creation.
6. Confirm the creation result shows **Licenses assigned: None**.
7. Do **not** save a user template.

**Expected result:** Ava exists but is not yet licensed, because she has not joined `M365-LAB-Users` yet.

### Step 5 — Add Ava to the licensing group and prove group-based licensing

1. Go to **Teams & groups → Active teams & groups → Security groups**.
2. Open **`M365-LAB-Users`**.
3. Open **Members**.
4. Add **Ava Patel** as a member.
5. Confirm the group shows **1 member**. It also showed **0 owners**; that does not block licensing. An owner manages membership, while the Global Administrator can still manage the group.
6. Open **Licenses and apps** for the group.
7. Confirm Office 365 E5 now shows **22 of 25 available**.
8. Confirm Intune and Microsoft Entra ID P2 are still **not assigned** to this group.

**Expected result:** Ava consumed exactly one E5 licence through group membership, with no direct licence assignment.

### Step 6 — Create Liam, Sophia, and Noah the same way

Repeat **Users → Active users → Add a user** for each remaining fictional user. For every user:

- set usage location to **Canada**;
- assign **no direct licence**;
- leave the role as **user only**;
- use a different password stored securely by the lab owner;
- review before finishing;
- do not save/use a user template.

Create:

| User | Job title | Department |
|---|---|---|
| Liam Chen | Finance Analyst | Finance |
| Sophia Roy | HR Specialist | HR |
| Noah Martin | Operations Coordinator | Operations |

**Expected result:** all four department users exist, still with no direct licences.

### Step 7 — Add Liam, Sophia, and Noah to `M365-LAB-Users`

1. Go to **Teams & groups → Active teams & groups → Security groups**.
2. Open **`M365-LAB-Users` → Members**.
3. Add **Liam Chen**, **Sophia Roy**, and **Noah Martin**.
4. Confirm the group now shows **4 members**: Ava, Liam, Sophia, and Noah.
5. Open **Licenses and apps**.
6. Confirm Office 365 E5 shows **19 of 25 available**.
7. Reconcile the maths: 2 originally assigned + 4 lab users = 6 assigned; 25 − 6 = 19 available.

**Expected result:** group-based licensing is proven end to end for all four users.

### Step 8 — Create the four department security groups

**Why separate from licensing:** department resources and policies must be targetable to one team without changing who is licensed.

For each group below:

1. Go to **Teams & groups → Active teams & groups → Security groups**.
2. Choose **Add a security group**.
3. Enter the group name.
4. Set **Microsoft Entra role assignment** to **No**.
5. Create the group.
6. Open the group → **Members**.
7. Add the single department member.
8. Confirm the member list.

| Create group | Add member |
|---|---|
| `M365-IT` | Ava Patel |
| `M365-Finance` | Liam Chen |
| `M365-HR` | Sophia Roy |
| `M365-Operations` | Noah Martin |

**Expected result:** four department security groups exist, each with exactly one correct member.

### Step 9 — Create the private `M365 All Staff` Microsoft 365 group

**Why a Microsoft 365 group here:** unlike the licensing group, All Staff is a collaboration identity. It should have group email, a shared calendar, files/SharePoint site, and Planner, with Teams available later if wanted.

1. Go to **Teams & groups → Active teams & groups**.
2. Use **+ Add a Microsoft 365 group**.  
   - Do not use **Add a team** for this step; creating the group first shows the difference, and Teams can be connected later.
   - Do not use the existing default public **All Company** group.
3. Name the group **`M365 All Staff`**.
4. Description: **Company-wide Microsoft 365 lab collaboration group**.
5. Alias: **`m365-all-staff`**.
6. Privacy: **Private**.
7. Owner: **Ava Patel**.
8. Members intended: **Ava Patel, Liam Chen, Sophia Roy, Noah Martin**.
9. Do not connect Teams yet.
10. Create the group.
11. Wait for provisioning if the portal says it may take a few minutes to appear.
12. Open the group and check the **General** tab:
    - Private group;
    - group email present (full address omitted here);
    - SharePoint site provisioned (full address omitted here);
    - **Add Teams** prompt present, proving no team is connected yet.
13. Open membership/ownership and confirm:
    - Owner: Ava Patel;
    - Members initially showed Liam, Noah, and Sophia.
14. Add **Ava Patel as a member as well**, because owner and member are separate roles: the owner manages the group, while a member participates and receives conversations/calendar invitations.
15. Confirm final membership is all four users, with Ava remaining owner.

**Expected result:** private `M365 All Staff` exists with Ava as owner/member and all four users as members; Teams is not connected.

### Step 10 — Assign Ava Helpdesk Administrator only

**Why not Global Administrator:** the lab should model real delegated support. Ava needs routine helpdesk capability, not tenant-wide control.

1. In the Microsoft 365 admin center, go to **Users → Active users**.
2. Open **Ava Patel**.
3. Open the roles/admin-role assignment area for Ava. Exact label not recorded in the source notes.
4. Assign **Helpdesk Administrator**.
5. Do not assign Global Administrator or any additional admin role in this project.
6. Save/confirm.
7. Reopen Ava’s user page and confirm **Helpdesk Administrator** is shown.

**Expected result:** Ava has delegated helpdesk access only.

### Step 11 — Validate as Ava in a private browser window

**Why private/incognito:** Ava’s session must stay separate from the Global Administrator session. In this build a Brave private window was used (**Ctrl + Shift + N**).

1. Open a private/incognito browser window.
2. Sign in as Ava using the password stored securely by the lab owner. Do not screenshot or share the password.
3. When prompted for MFA/2FA setup, treat it as expected: Ava has an admin role, and Conditional Access requires MFA for administrator roles.
4. Register Microsoft Authenticator as a work/school account by scanning the QR code. Never screenshot or send the QR code, verification number, or password.
5. Complete sign-in.
6. Confirm the Microsoft 365/My Account page shows **Welcome back, Ava Patel** and title **IT Support Specialist**.
7. Open **Outlook on the web** as Ava.
8. Confirm Ava’s mailbox loads. This proves Exchange mailbox provisioning from the group-assigned E5 licence.
9. Confirm the mailbox contains **“You’ve joined the M365 All Staff group”**. A Microsoft Audio Conferencing notice was also present; it was not part of the validation criteria.
10. In the same private window, open the **Microsoft 365 admin center** as Ava.
11. Confirm the view is limited and helpdesk-centred, with **User management** and **Reset password** prominent rather than unrestricted tenant control.
12. Do not treat visible headings such as Billing or Setup as proof of permission; the role controls which actions are actually available.

**Expected result:** Ava can sign in with MFA, her profile/mailbox/group membership work, and her admin access is limited to delegated helpdesk scope.

## Validation checklist

| Check | Expected | Result |
|---|---|---|
| E5 baseline | 2/25 assigned, 23 available | ✅ Observed |
| Licensing group created empty | `M365-LAB-Users` security group, 0 members | ✅ Observed |
| E5 assigned to group before members | Count unchanged at 2/25 assigned | ✅ Observed |
| Ava created | No direct licence; Licenses assigned: None | ✅ Observed |
| Ava added to licensing group | 1 member; E5 22/25 available | ✅ Observed |
| Liam/Sophia/Noah created | No direct licences; Canada usage location | ✅ Completed |
| All four in licensing group | 4 members; E5 19/25 available | ✅ Observed |
| Department groups | Four groups, one correct member each | ✅ Completed |
| All Staff group | Private; Ava owner/member; all four members; Teams not connected | ✅ Observed after adding Ava as member |
| Delegated role | Ava Helpdesk Administrator only; no Global Administrator | ✅ Observed |
| Ava MFA | MFA registration required for admin role | ✅ Observed and completed |
| Ava profile | Name/title correct in Microsoft 365 | ✅ Observed |
| Ava mailbox | Outlook loads; All Staff welcome message present | ✅ Observed |
| Ava admin center | Limited helpdesk/password-reset view | ✅ Observed |

## Troubleshooting / lessons

### Security group not visible under Teams & Microsoft 365 groups

- **Symptom:** the licensing group could not be found where first looked.
- **Cause:** the portal was on the **Teams & Microsoft 365 groups** tab; `M365-LAB-Users` is a security group.
- **Fix:** switch to **Teams & groups → Active teams & groups → Security groups**.
- **Lesson:** group type determines where the object is managed and what resources it provides. Security group ≠ Microsoft 365 group ≠ distribution list.

### Group shows 0 owners

- **Symptom:** `M365-LAB-Users` showed 1 member and 0 owners after Ava was added.
- **Diagnosis:** owner and member are different concepts. Zero owners did not block group-based licensing, and the Global Administrator could still manage the group.
- **Fix:** no fix required for licensing. In production, assign an accountable owner for lifecycle management.
- **Lesson:** do not assume every warning-looking count is a blocker; prove impact with the licence count.

### All Staff membership did not immediately appear everywhere

- **Symptom:** Ava’s Groups list initially showed department/licensing groups but not yet `M365 All Staff`; All Staff membership also initially showed Ava as owner but not member.
- **Cause:** two separate issues were possible: provisioning delay, and owner/member being separate roles.
- **Fix:** verify on the group itself rather than assuming; add Ava as a member explicitly; confirm final owner/member state.
- **Lesson:** after creating Microsoft 365 groups, allow provisioning time and verify owner and member lists separately.

### MFA prompt during Ava sign-in

- **Symptom:** signing in as Ava prompted 2FA/MFA setup.
- **Cause:** expected behaviour. Ava had been given Helpdesk Administrator, and Conditional Access requires MFA for administrator roles.
- **Fix:** register Microsoft Authenticator privately; never capture the QR code or verification number as evidence.
- **Lesson:** delegated admin still needs strong authentication. Least privilege does not mean weak sign-in.

### Admin center headings visible to delegated admin

- **Symptom:** Ava’s admin center could show broad headings.
- **Diagnosis:** visible navigation does not equal permission to change settings.
- **Fix:** validate the actual available actions, centred on user management/password reset.
- **Lesson:** test delegated access by what the account can do, not only by what menu labels render.

## Evidence

Only redacted evidence is included in this repository.

### Licensing group members

`M365-LAB-Users` security group with four members; UPNs/full addresses are blacked out.

![M365-LAB-Users licensing group with four redacted members](../../evidence/01-licensing-group-members-redacted.png)

### Group-based E5 licence assignment

Office 365 E5 assigned to `M365-LAB-Users`, with **19 of 25 available** after four lab users joined. Intune and Microsoft Entra ID P2 are shown as not assigned to this group.

![Office 365 E5 assigned to M365-LAB-Users with 19 of 25 available](../../evidence/02-group-based-e5-licence.png)

Additional screenshots were captured during the build for department groups, All Staff ownership/membership, Helpdesk Administrator assignment, and Ava’s limited admin view, but they are not included here unless already redacted for public use. Exact filenames for those additional captures are not recorded in this runbook.

## Cleanup / rollback notes

Do not clean up while later projects depend on these users/groups. If the lab is retired or rebuilt:

1. Remove Ava’s Helpdesk Administrator assignment first, so delegated access does not outlive the lab design.
2. Remove users from `M365-LAB-Users` or remove the E5 assignment from the group to release group-based licences. Confirm the E5 available count increases as expected.
3. Delete or archive `M365 All Staff` only after checking whether its mailbox, SharePoint site, files, calendar, or Planner data must be retained. Deleting a Microsoft 365 group affects connected resources.
4. Delete department security groups after confirming no SharePoint, Teams, sensitivity-label, DLP, or policy assignments still target them.
5. Delete the fictional users only after mailbox/group/resource dependencies are understood. In a real tenant, follow joiner/mover/leaver retention and legal-hold requirements instead of immediate deletion.
6. Never use cleanup as a reason to publish passwords, UPNs, tenant domain, or object IDs.

## Not recorded / gaps

- Exact usernames/UPNs are intentionally omitted for public safety.
- Exact click labels on Ava’s role-assignment page were not recorded.
- Whether a group description was entered for `M365-LAB-Users` or the department groups is not recorded.
- Additional evidence screenshots exist from the build, but only the two already-redacted Project 1 images above are included in this repository.
