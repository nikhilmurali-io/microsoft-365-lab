# Project 2 — Exchange Online mailboxes and permissions

**Status:** ✅ Complete — 2026-12-29  
**Lab:** LAB-002 Microsoft 365 Administration  
**Depends on:** [Project 1 — Tenant foundation](01-tenant-users-groups-licences.md)  
**Portfolio:** [LAB-002 · Microsoft 365 Administration Lab](https://nikhilmurali-io.github.io/labs/microsoft-365.html)

## Objective

Build and validate the main Exchange recipient types used in a company:

- a **shared mailbox** for a team inbox, with different sending identities compared side by side;
- a **distribution group** that expands one address to separate copies in members’ personal inboxes;
- a **room mailbox** that automatically accepts available bookings and declines conflicts/out-of-policy requests.

The project deliberately gives Ava **Send As** and Noah **Send on Behalf** for the same shared mailbox, so the recipient-visible difference can be proven with test messages instead of only described.

## Prerequisites

- Project 1 complete: Ava, Liam, Sophia, and Noah exist, are licensed through `M365-LAB-Users`, and have working mailboxes.
- Access to the **Microsoft 365 admin center** and **Exchange admin center** as the lab Global Administrator for recipient creation.
- Private/incognito browser windows or separate browser profiles for signing in as Ava, Liam, Noah, and Sophia during validation.
- Passwords stored securely by the lab owner; never documented or screenshotted.
- A personal external mailbox for one outbound test. The address is intentionally omitted from this public runbook.
- Redaction plan: tenant domain, UPNs/full email addresses, meeting links, passcodes, and object IDs must not appear in evidence.

## Design / settings

### Recipient comparison

| Recipient type | Used for | Central inbox/calendar? | How people use it |
|---|---|---|---|
| Shared mailbox | Team identity such as IT Support | Yes — shared inbox/calendar/history | Delegated permission from each person’s own sign-in |
| Distribution group | Announcements to a list | No — expands to members’ personal inboxes | Send to the group address; each member receives a separate copy |
| Microsoft 365 group | Collaboration identity | Yes — group mailbox/calendar/files/Planner | Owners/members participate; Teams optional |
| Room mailbox | Bookable resource | Resource calendar | Invite/select the room as a resource attendee in a meeting |

### Shared mailbox: `M365 IT Support`

| Setting | Value |
|---|---|
| Display name | `M365 IT Support` |
| Alias | `it-support` |
| Type | Shared mailbox |
| Show in global address list | Yes |
| Initial Read and manage permissions | 0 |
| Initial Send as permissions | 0 |
| Initial Send on behalf permissions | 0 |
| Initial sent-items copying | Not copied, then enabled during this project |
| Direct sign-in as shared mailbox | Not used; access is through delegation from Ava/Noah’s own accounts |

Permission design:

| Person | Read and manage (Full Access) | Send As | Send on Behalf | Why |
|---|---:|---:|---:|---|
| Ava Patel | Yes | Yes | No | Customer/team-facing identity: recipient sees only `M365 IT Support` |
| Noah Martin | Yes | No | Yes | Transparent delegate identity: recipient sees Noah on behalf of IT Support |
| Liam Chen | No | No | No | Recipient for Ava’s Send As test |
| Sophia Roy | No | No | No | Recipient for Noah’s Send on Behalf test |

Final permission counts shown in the portal:

- Read and manage permissions: **2**
- Send as permissions: **1**
- Send on behalf of permissions: **1**

Sent-items design:

| Setting | Value | Reason |
|---|---|---|
| Copy sent items for Send As | Enabled | Team replies must be visible in shared Sent Items, not only in Ava’s personal Sent Items |
| Copy sent items for Send on Behalf | Enabled | Team replies must be visible in shared Sent Items, not only in Noah’s personal Sent Items |

### Distribution group: `M365 Finance Updates`

| Setting | Value |
|---|---|
| Display name | `M365 Finance Updates` |
| Alias | `finance-updates` |
| Description | Finance announcements for the Microsoft 365 lab |
| Owner | Liam Chen |
| Members | Liam Chen, Sophia Roy, Noah Martin |
| External senders | Disabled / not allowed |
| Final portal counts | 1 owner, 3 members |

Ava is intentionally not a member, so her announcement test proves delivery to members without Ava receiving a member copy.

### Room mailbox: `M365 Boardroom 1`

| Setting | Value |
|---|---|
| Display name | `M365 Boardroom 1` |
| Alias | `boardroom1` |
| Type | Room mailbox/resource |
| Capacity | 8 |
| Intended location | Kitchener Office |
| Hide from global address list | No |
| Allow repeated/recurring meetings | Checked/allowed |
| Allow scheduling only during working hours | Left unchecked for the lab |
| Automatically decline meetings outside booking limits | Checked/enabled |
| Booking window | Changed from 180 days to **90 days** |
| Maximum meeting duration | Changed from 24 hours to **8 hours** |
| Additional reply text | “M365 Boardroom 1 is booked for your meeting. Please cancel the booking if the room is no longer required.” |

## Step-by-step build

> Portal labels can change over time. The navigation below records the route used for this build. If a label differs in a future tenant, follow the equivalent recipient page rather than forcing the old label.

### Step 1 — Create the `M365 IT Support` shared mailbox

**Why a shared mailbox:** IT Support needs one team inbox, one shared history, and permissions that can be granted/removed per person without sharing a password.

1. Open the **Microsoft 365 admin center**.
2. Go to **Teams & groups → Shared mailboxes**.  
   - Equivalent Exchange route: **Exchange admin center → Recipients → Mailboxes**, then create a shared mailbox. The exact creation screen used is not recorded beyond the resulting settings below.
3. Choose **Add a shared mailbox**.
4. Name: **`M365 IT Support`**.
5. Alias: **`it-support`**. Full email address omitted here.
6. Create the mailbox.
7. Open the new shared mailbox and confirm the starting state:
   - Read and manage: **0**
   - Send as: **0**
   - Send on behalf: **0**
   - Sent items: **not copied** initially
   - Show in global address list: **Yes**

**Expected result:** shared mailbox exists with no delegates yet.

### Step 2 — Assign Read and manage, Send As, and Send on Behalf

**Why three separate permissions:** opening/working in the mailbox and sending from it are different rights. Full Access alone does not prove sending identity, and Send As/Send on Behalf produce different recipient-visible sender names.

1. Open **`M365 IT Support`** in the Microsoft 365 admin center shared-mailbox list, or open it in **Exchange admin center → Recipients → Mailboxes**.
2. Open **Manage mailbox permissions** / mailbox delegation settings.
3. Under **Read and manage** (Full Access), add:
   - **Ava Patel**
   - **Noah Martin**
4. Under **Send as**, add:
   - **Ava Patel**
5. Under **Send on behalf of**, add:
   - **Noah Martin**
6. Save/confirm each permission change.
7. Reopen the mailbox permissions and confirm:
   - Members/delegates shown: Ava Patel and Noah Martin;
   - Read and manage permissions: **2**;
   - Send as permissions: **1**;
   - Send on behalf of permissions: **1**;
   - Show in global address list: **Yes**.

**Expected result:** Ava and Noah can open/work in the shared mailbox; only Ava can Send As; only Noah can Send on Behalf.

### Step 3 — Enable sent-items copying for both sending types

**Why:** without copying, a reply sent as/on behalf of IT Support may be visible only in the sender’s personal Sent Items, breaking shared team history.

1. Open **`M365 IT Support`**.
2. Open the sent-items copying settings for the shared mailbox. Exact portal label/path not recorded in the source notes.
3. Enable copying sent items to the shared mailbox for **Send As**.
4. Enable copying sent items to the shared mailbox for **Send on Behalf**.
5. Save/confirm.
6. Leave the setting enabled for the Ava/Noah tests below; the shared Sent Items folder is part of the validation.

**Expected result:** messages sent by Ava as IT Support and by Noah on behalf of IT Support are copied into the shared mailbox Sent Items.

### Step 4 — Ava Send As test to Liam

**Why:** prove the recipient/sent-items identity is the team mailbox, not Ava personally.

1. Open a private/incognito browser window.
2. Sign in as **Ava Patel** with her securely stored password.
3. Open **Outlook on the web**.
4. Try the normal compose route first:
   - **New mail**;
   - show the **From** field through compose options if it is hidden;
   - search for the IT Support shared mailbox.
5. In this build, searching for the new shared mailbox in Ava’s From field initially returned only Ava. This was treated as new mailbox/permission propagation into From-address search, not as proof the permission failed.
6. Use the workaround:
   - Ava profile/avatar menu → **Open another mailbox**;
   - enter/select the IT Support shared mailbox address (full address omitted here);
   - Outlook opens the shared mailbox context while Ava remains authenticated as herself.
7. In the shared mailbox, confirm **Show fields** is greyed out or unnecessary because the sender context is already IT Support.
8. Compose a new message:
   - To: **Liam Chen**
   - Subject: **Send As test from IT Support**
   - Body: “This message was sent by Ava using Send As permission for the M365 IT Support shared mailbox.”
   - Note: a planned `[LAB]` subject prefix was omitted in the actual test; the subject above is the one shown in evidence.
9. Send the message.
10. Open the shared mailbox **Sent Items**.
11. Confirm the sent copy shows sender **M365 IT Support**, recipient **Liam Chen**, and the Send As test subject/body.

**Expected result:** Ava’s Send As message is copied to shared Sent Items and displays as from `M365 IT Support`.

### Step 5 — Noah Send on Behalf test to Sophia

**Why:** prove the transparent delegate identity differs from Send As.

1. Open a separate private/incognito window or browser profile.
2. Sign in as **Noah Martin**.
3. Open **Outlook on the web**.
4. Open the shared mailbox through profile/avatar menu → **Open another mailbox** → IT Support shared mailbox.
5. Compose a new message:
   - To: **Sophia Roy**
   - Subject: **Send on Behalf test from IT Support**
   - Body: “This message was sent by Noah using Send on Behalf permission for the M365 IT Support shared mailbox.”
6. Send the message.
7. Open the shared mailbox **Sent Items**.
8. Confirm the sent copy shows **Noah Martin on behalf of M365 IT Support**, recipient **Sophia Roy**, and the Send on Behalf test subject/body.
9. Confirm Ava’s earlier Send As copy is also present in shared Sent Items, proving shared history across delegates.

**Expected result:** Noah’s identity remains visible as the sender acting on behalf of IT Support.

### Step 6 — Confirm normal shared-mailbox access model

**Why:** “Open another mailbox” is a valid access route, but it is not the only everyday method and it is not direct sign-in as the shared mailbox.

1. Note that Ava/Noah remained authenticated as themselves; Outlook changed mailbox context through delegated Full Access.
2. Normal Outlook on the web method after propagation:
   - compose from personal Outlook;
   - show **From**;
   - choose `M365 IT Support` if Send As/Send on Behalf permission allows it;
   - or add the shared mailbox/folder to the personal folder list for everyday access.
3. Outlook desktop usually automaps shared mailboxes where Full Access is granted; exact desktop behaviour was not part of this validation.
4. Do not give the shared mailbox a shared password for team sign-in. Delegation keeps actions auditable under individual identity and lets a leaver’s permission be removed without deleting the mailbox.

**Expected result:** the team understands delegation vs direct sign-in.

### Step 7 — External outbound test from IT Support

**Why:** a support mailbox usually must send to external customers/vendors, not only internal users.

1. From the IT Support shared-mailbox context, compose a test message to the lab owner’s personal external mailbox. Address omitted here.
2. Type the external recipient address.
3. If **Send** is greyed out, press **Tab** or **Enter**, or select the suggestion, so Outlook resolves the typed text into a recipient chip.
4. Confirm **Send** becomes available.
5. Send the test message.
6. Confirm receipt in the external personal mailbox.

**Actual result:** after pressing Tab to resolve the recipient, the external message was received.

**Design note:** external people can also send **to** a shared mailbox by default, like a user mailbox. That is often intentional for IT Support/customer-facing mailboxes. If a shared mailbox must be internal-only, restrict it with Exchange delivery management/transport rules and protect public-facing mailboxes with Defender for Office 365, training, and careful link/attachment handling.

### Step 8 — Create the `M365 Finance Updates` distribution group

**Why a distribution group:** Finance announcements need one address that expands to members’ personal inboxes. They do not need a central shared inbox/calendar/history.

1. Open the **Microsoft 365 admin center**.
2. Go to **Teams & groups → Active teams & groups**.
3. Open the distribution-list/groups area or choose the add option for a distribution group. Exact add-button label not recorded in the source notes.
4. Create a distribution group with:
   - Name: **`M365 Finance Updates`**
   - Alias: **`finance-updates`**
   - Description: **Finance announcements for the Microsoft 365 lab**
   - Owner: **Liam Chen**
   - Members: **Liam Chen, Sophia Roy, Noah Martin**
   - External senders: **disabled / not allowed**
5. Save/create the group.
6. Open the group and confirm:
   - Type shown as distribution list group;
   - **1 owner, 3 members**;
   - description correct;
   - primary email address present but redacted in evidence;
   - role assignments not allowed.

**Expected result:** distribution group exists with Liam as owner and Liam/Sophia/Noah as members.

### Step 9 — Validate distribution-group expansion

**Why:** creating the group does not prove Exchange expands it to every member.

1. Sign in as **Ava Patel** in a private/incognito window. Ava is not a member, so she is a clean sender for the test.
2. Open **Outlook on the web**.
3. Compose an announcement to **`M365 Finance Updates`**. Exact subject/body not recorded in the source notes.
4. Send the announcement.
5. Sign in/check as **Noah Martin**:
   - confirm a separate copy arrived in Noah’s personal Inbox;
   - confirm it was addressed to the distribution group.
6. Check as **Sophia Roy**:
   - confirm a separate copy arrived in Sophia’s personal Inbox.
7. Check as **Liam Chen**:
   - confirm a separate copy arrived in Liam’s personal Inbox.
8. Confirm there is no central Finance Updates inbox to check; each member received their own copy by design.

**Expected result:** all three members receive separate personal-inbox copies, proving distribution-group expansion.

### Step 10 — Create the `M365 Boardroom 1` room mailbox

**Why a room mailbox:** a boardroom is a bookable resource, not a person. Exchange should automatically accept/decline based on the resource calendar and booking policy.

1. Open the **Exchange admin center**.
2. Go to **Recipients → Resources**.
3. Choose **Add a resource mailbox** / create room mailbox. Exact button label not recorded in the source notes.
4. Create:
   - Name: **`M365 Boardroom 1`**
   - Alias: **`boardroom1`**
   - Type: **Room**
   - Capacity: **8**
   - Location intended: **Kitchener Office**
   - Hide from global address list: **No**
5. Save/create the room mailbox.
6. Confirm the room mailbox exists and is visible for booking.

**Expected result:** Boardroom 1 exists as a room resource with capacity 8.

### Step 11 — Customize the Boardroom 1 booking policy

**Why:** default room settings may allow bookings that do not match the fictional company’s rules. The policy must be explicit before conflict testing.

1. In **Exchange admin center → Recipients → Resources**, open **`M365 Boardroom 1`**.
2. Open booking/booking-policy settings. Exact tab label not recorded in the source notes.
3. Set:
   - **Allow repeated/recurring meetings:** checked/allowed.
   - **Allow scheduling only during working hours:** left unchecked for the lab.
   - **Automatically decline meetings outside booking limits:** checked/enabled.
   - **Booking window:** change **180 days → 90 days**.
   - **Maximum duration:** change **24 hours → 8 hours**.
   - **Additional reply text:** “M365 Boardroom 1 is booked for your meeting. Please cancel the booking if the room is no longer required.”
4. Save the policy.
5. Confirm the Save button becomes greyed out after saving, indicating no unsaved changes remain.

**Expected result:** Boardroom 1 auto-processes bookings under the 90-day/8-hour/recurring-allowed policy with the custom reply text.

### Step 12 — First room-booking attempt and diagnosis

**Why record this:** the first attempt appeared to fail, and diagnosing it taught the difference between location text and a resource attendee.

1. Sign in as **Liam Chen**.
2. Create a meeting for **2026-12-30 10:00–10:30 Toronto time**.
3. Invite **Ava Patel**.
4. Add/select **M365 Boardroom 1** as the room/location.
5. Outlook indicated everyone was available.
6. Send/save the meeting.
7. Check Liam’s Inbox for a room acceptance.
8. Check the event tracking/attendees.

**Observed result:**

- The calendar event existed.
- Ava had not responded.
- No room acceptance arrived in Liam’s Inbox.
- Event tracking showed Ava as attendee and the room only as location.
- Searching directory/calendar for Boardroom 1 initially returned no results late on 2026-12-29, which first suggested directory/GAL propagation delay.
- The room mailbox delegation/settings were checked; they did not explain the missing acceptance.

**Working diagnosis at that point:** either propagation delay, or Liam’s request had not actually reserved the room as a resource attendee.

### Step 13 — Noah same-slot booking proves automatic acceptance

**Why:** if another organizer books the same slot correctly and Exchange accepts, automatic room processing works and the first attempt likely did not reserve the resource.

1. Sign in as **Noah Martin**.
2. Create a **new event** in Outlook Calendar. Do not use Add calendar/New calendar; that only adds a calendar view.
3. Title: **`[LAB] Boardroom conflict test`**.
4. Date/time: **2026-12-30 10:00–10:30 Toronto time**, the same slot Liam attempted.
5. Invite **Sophia Roy**.
6. Select **`M365 Boardroom 1`** from the room suggestions so Exchange treats it as a resource attendee, not merely typed location text.
7. Send the meeting request.
8. Check Noah’s Inbox/calendar response.

**Observed result:** Boardroom 1 automatically accepted at 11:07 p.m. on 2026-12-29 and included the configured reply text.

**Conclusion:** automatic room processing worked. Liam’s first request most likely had the room as location text only, or used the wrong calendar action, so Exchange never received a resource booking request to accept/decline.

### Step 14 — Ava overlapping booking proves conflict decline

**Why:** acceptance alone does not prove double-booking protection. A second overlapping request must be declined.

1. Sign in as **Ava Patel**.
2. Create a **new event** in Outlook Calendar.
3. Title: **`[LAB] Boardroom double-booking test`**.
4. Date/time: **2026-12-30 10:00–10:30 Toronto time**, overlapping Noah’s accepted booking.
5. Invite **Liam Chen**.
6. Select **`M365 Boardroom 1`** from room suggestions.
7. Before sending, confirm Outlook shows **Boardroom 1** and Liam as **Unavailable** for that slot.
8. Send the meeting request.
9. Check Ava’s Inbox for the room response.

**Observed result:** Ava received a decline: “Your request was declined because there are conflicts,” naming Noah Martin’s conflicting 2026-12-30 10:00–10:30 Eastern meeting. The custom Boardroom 1 reply text was included.

**Expected result:** Exchange protects the room calendar from double-booking.

### Step 15 — Confirm the calendar-action lesson

1. Compare the failed/ambiguous first attempt with Noah/Ava’s successful resource bookings.
2. Record the rule:
   - **New event** creates a meeting, invites attendees, and can book a room resource.
   - **Add calendar / New calendar** only adds a calendar view; it does not book anything.
   - Typing a room name as location text is not enough.
   - The room must be selected from suggestions so Exchange treats `M365 Boardroom 1` as a resource attendee.
3. Use Ava’s pre-send **Unavailable** indicator as evidence the room was recognized as a resource in the conflict test.

## Validation checklist

| Check | Expected | Result |
|---|---|---|
| Shared mailbox created | `M365 IT Support`, alias `it-support`, GAL Yes | ✅ Completed |
| Initial permissions | Read/manage 0, Send As 0, Send on Behalf 0 | ✅ Observed |
| Final permissions | Read/manage 2, Send As 1, Send on Behalf 1 | ✅ Observed |
| Sent-items copying | Enabled for Send As and Send on Behalf | ✅ Completed |
| Ava Send As | Shared Sent Items shows from `M365 IT Support` to Liam | ✅ Observed |
| Noah Send on Behalf | Shared Sent Items shows Noah on behalf of IT Support to Sophia | ✅ Observed |
| External outbound | Personal external mailbox receives IT Support test after recipient Tab-resolution | ✅ Observed |
| Distribution group created | Liam owner; Liam/Sophia/Noah members; external senders disabled | ✅ Observed |
| Distribution expansion | Liam, Sophia, Noah each receive personal-inbox copy | ✅ Observed |
| Room mailbox created | Boardroom 1, capacity 8, GAL visible | ✅ Completed |
| Booking policy | Recurring allowed, 90-day window, 8-hour max, auto-decline outside limits, custom reply | ✅ Completed |
| Room auto-accept | Noah same-slot booking accepted with configured reply | ✅ Observed |
| Room conflict decline | Ava overlapping booking declined due to Noah conflict | ✅ Observed |
| Optional equipment mailbox | Not required for core completion | ⏸ Not done |
| Optional mailbox alias | Not required for core completion | ⏸ Not done |

## Troubleshooting / lessons

### Shared mailbox not found in Ava’s From field

- **Symptom:** Ava showed the From field and searched for the new IT Support mailbox, but only Ava appeared.
- **Diagnosis:** new mailbox/permission propagation into From-address search can lag. The permission itself was already assigned in the portal.
- **Workaround used:** Ava profile → **Open another mailbox** → IT Support.
- **Lesson:** do not declare delegation broken from one compose-search result. Verify permission counts in the portal, then test through Open another mailbox and shared Sent Items.

### “Why do we always need Open another mailbox?”

- **Symptom:** Ava/Noah could send through Open another mailbox, raising the question of whether that is always required.
- **Diagnosis:** no. Open another mailbox changes mailbox context while the person remains authenticated as themselves. After propagation, the normal method is personal Outlook → New mail → Show From → choose IT Support, or add the shared mailbox to the folder list. Outlook desktop usually automaps Full Access shared mailboxes.
- **Lesson:** shared mailbox access is delegation, not a shared password and not direct sign-in as the mailbox.

### Sent copies not seen in personal Inbox

- **Symptom:** Ava/Noah did not see copies of their test messages in their personal Inboxes.
- **Diagnosis:** senders do not receive Inbox copies unless they are recipients/Cc/distribution members. Ava sent to Liam; Noah sent to Sophia. The team-history copies belong in shared **Sent Items** because sent-items copying was enabled.
- **Fix:** check recipient Inbox for delivery and shared Sent Items for team history.
- **Lesson:** Inbox, personal Sent Items, and shared Sent Items answer different questions.

### Send button greyed out for external recipient

- **Symptom:** entering a personal external email address left **Send** greyed out.
- **Cause:** Outlook had typed text, not a resolved recipient.
- **Fix:** press **Tab** or **Enter**, or select the suggestion, so the address becomes a recipient chip.
- **Result:** external test message was received.
- **Lesson:** a disabled Send button can be recipient-resolution UI state, not a mail-flow failure.

### Shared mailbox vs distribution group confusion

- **Question:** how are a shared mailbox and distribution group different?
- **Answer proven in this project:** IT Support has one shared inbox/calendar/history and delegated permissions. Finance Updates has no central inbox; Exchange expands it into separate copies in Liam, Sophia, and Noah’s personal inboxes.
- **Lesson:** choose shared mailbox for team work/history; choose distribution group for announcements.

### Send As vs Send on Behalf use cases

- **Send As:** team/customer-facing identities such as IT Support, HR, Customer Support, Accounts Payable, or Sales, where the recipient should see the team identity.
- **Send on Behalf:** assistants/delegates/manager transparency, where the actual sender should remain visible.
- **Caution:** Send As hides the individual in the normal recipient view, but Exchange auditing/message trace can still identify the actual sender. Avoid giving the same person both Send As and Send on Behalf for the same mailbox because identity precedence/confusion can follow.

### Room booking produced no acceptance

- **Symptom:** Liam’s first Boardroom 1 meeting existed, Ava was invited, Outlook said everyone was available, but no room acceptance arrived.
- **Checks taken:** event tracking showed Ava as attendee and room only as location; directory/calendar search for the room initially returned no results; room delegation/settings were inspected.
- **Initial theories:** GAL/directory propagation delay, or room not reserved as a resource.
- **Decisive test:** Noah booked the same slot by selecting Boardroom 1 as a room resource; Exchange auto-accepted with the custom reply.
- **Conclusion:** automatic processing worked; Liam’s first request likely used location text/wrong calendar action rather than a resource attendee.
- **Lesson:** typing a room name in Location is not a booking. Select the room from suggestions in a **New event** so Exchange receives a resource request.

### Conflict decline proves the room calendar is protected

- **Symptom/test:** Ava requested the same room/time Noah had already booked.
- **Observed:** Boardroom 1 showed Unavailable before sending; after sending, Exchange declined because of Noah’s conflicting meeting.
- **Lesson:** validate both sides of room automation: available slot accepted, overlapping slot declined.

## Evidence

Only redacted evidence is included in this repository.

### Shared-mailbox permissions

Ava and Noah are delegates; permission counts show Read and manage **2**, Send as **1**, Send on behalf **1**. Shared mailbox is shown in the global address list.

![M365 IT Support shared mailbox permission counts](../../evidence/03-shared-mailbox-permissions.png)

### Ava Send As validation

Shared Sent Items shows the message from **M365 IT Support** to Liam Chen.

![Send As test in shared Sent Items showing M365 IT Support as sender](../../evidence/04-send-as-validation.png)

### Noah Send on Behalf validation

Shared Sent Items shows **Noah Martin on behalf of M365 IT Support** to Sophia Roy, with Ava’s earlier Send As copy also present.

![Send on Behalf test in shared Sent Items showing Noah Martin on behalf of M365 IT Support](../../evidence/05-send-on-behalf-validation.png)

### Distribution group

`M365 Finance Updates` distribution list group with 1 owner and 3 members; primary email address is redacted.

![M365 Finance Updates distribution group with redacted email address](../../evidence/06-distribution-group-redacted.png)

### Room booking accepted

Noah’s Boardroom 1 booking was automatically accepted with the configured reply text. Meeting-link details are redacted/cropped.

![M365 Boardroom 1 automatic acceptance](../../evidence/07-room-booking-accepted.png)

### Room conflict declined

Ava’s overlapping Boardroom 1 request was declined because Noah’s meeting already held the slot.

![M365 Boardroom 1 conflict decline](../../evidence/08-room-conflict-declined.png)

## Cleanup / rollback notes

Do not clean up while Project 3 message-trace scenarios may reuse these recipients/messages. If the lab is retired or rebuilt:

1. Remove shared-mailbox permissions before deleting `M365 IT Support`, and confirm whether shared Sent Items/history must be exported or retained.
2. Disable sent-items copying only if intentionally returning to the initial state; otherwise team history will fragment into personal Sent Items.
3. Delete `M365 Finance Updates` only after confirming no mail-flow rules, policies, or announcements still target it.
4. Cancel future Boardroom 1 bookings before deleting the room mailbox, and notify organizers if the resource is being retired.
5. Restore booking-policy defaults only as a deliberate rollback: booking window 180 days, maximum duration 24 hours, and remove custom reply text if required.
6. In a real tenant, follow retention, legal hold, audit, and change-management requirements before deleting mailboxes or groups.

## Not recorded / gaps

- Exact shared-mailbox creation screen/route is not recorded beyond the resulting settings.
- Exact portal label/path for sent-items copying settings is not recorded.
- Exact subject/body of the external outbound test and Finance Updates announcement are not recorded.
- Exact distribution-group add-button label and room-mailbox add-button label are not recorded.
- Optional equipment mailbox and additional mailbox alias were not done and are not claimed as complete.
- Full email addresses/UPNs, tenant domain, meeting links, and passcodes are intentionally omitted.
