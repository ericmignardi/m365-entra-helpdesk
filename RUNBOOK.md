# RUNBOOK: Microsoft 365 & Entra ID Help Desk

Step-by-step build plan. **You do every step yourself.** Each step has a check (✔) and screenshot checkpoints (📸) named `pN-NN-short-name.png`.

**Pace:** about 12 days at 3–4 hours a day, plus 1 day of prep before the trial starts.
**Deadline:** the trial lasts **one month and covers this project AND the Intune project**. Don't start it until Phase 0 is finished in both.

---

## The one-month plan

| Trial days   | Work                                                                                 |
| ------------ | ------------------------------------------------------------------------------------ |
| Before day 1 | Phase 0 here **and** Phase 0 in the Intune project (free disk space, build CLIENT02) |
| 1–6          | Phases 1–5 here                                                                      |
| 7–12         | Phase 6 (tickets) and Phase 7 (wrap up) here                                         |
| 13–25        | Intune project                                                                       |
| 26–28        | Buffer, missing screenshots. This is tight at 3–4 hours a day, so protect these days |
| 28–29        | Phase 8 here: shut the tenant down cleanly                                           |

Behind schedule? Cut in this order: stretch goals → M365-009 → M365-006 → M365-003. Keep onboarding, MFA, message trace, compromised account and offboarding; they give you the strongest interview stories.

## Rules for the whole project

1. **End every session with a `git push`.**
2. **Turn off recurring billing on day 1** (Phase 1.2). The trial otherwise becomes a paid one-year subscription.
3. **Never lock yourself out.** Every Conditional Access policy excludes the emergency account and starts in **Report-only**.
4. **Do ticket work as `adm-emignardi`, not the Global Administrator.**
5. **The repo is public, so check every screenshot.** Blur your real email, phone number, home IP address (it appears in sign-in logs), tenant ID, billing pages, QR codes and temporary passwords.
6. **No real people's data in the tenant.** Test mail goes only between the lab and your own personal address.
7. **Wait before you troubleshoot.** Licences, new mailboxes, policies and logs can take minutes to hours. Note the time you made the change.
8. **Snapshot DC01 before Phase 2**, and stay at 2 snapshots per VM. Never delete files in a VM's folder by hand.
9. **Portals move.** If a menu differs, use the search bar at the top of the admin center and match by meaning.
10. **Stuck for more than 30 minutes?** Note what you tried, then ask Claude with the exact error and a screenshot.

### Lab values

| Item                         | Value                                                                              |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| Tenant name                  | `__________.onmicrosoft.com` (for example `bayviewfab`; it can't be renamed later) |
| Trial start / end            | `__________` / `__________`                                                        |
| Recurring billing off?       | ☐ Date: `__________`                                                               |
| Sign-up Global Administrator | `itadmin@<tenant>`                                                                 |
| Emergency access account     | `breakglass@<tenant>`                                                              |
| Daily admin account          | `adm-emignardi@<tenant>` (cloud-only)                                              |
| Everyday account             | `emignardi@<tenant>` (synced)                                                      |
| Licence group                | `SG-M365-BusinessPremium`                                                          |
| Shared mailbox / list        | `quotes@<tenant>` / `shopfloor@<tenant>`                                           |

| Portal                     | Address                                                           |
| -------------------------- | ----------------------------------------------------------------- |
| Microsoft 365 admin center | `admin.microsoft.com`                                             |
| Entra admin center         | `entra.microsoft.com`                                             |
| Exchange admin center      | `admin.exchange.microsoft.com`                                    |
| Defender portal            | `security.microsoft.com`                                          |
| Teams / SharePoint admin   | `admin.teams.microsoft.com` / from the Microsoft 365 admin center |

---

## Phase 0: Prep (before the trial starts) · ~1 day

- [x] Finish **Phase 0 of the Intune project** too, so CLIENT02 is waiting when you need it
- [x] Create a **public** GitHub repo `m365-entra-helpdesk`. `git init` here and add the remote. First commit: `Initial plan`
- [x] Boot DC01 and run Windows Update. Clean up AD users if anything changed since the Snipe-IT project:
  ```powershell
  Get-ADUser -Filter * -SearchBase "OU=Bayview,DC=bayview,DC=internal" -Properties Department,Title,mail |
    Select-Object Name,SamAccountName,Enabled,Department,Title,mail,DistinguishedName | Format-Table -AutoSize
  ```
- [x] Shut down → snapshot **`DC01-pre-m365`** (delete an old non-`lab-complete` one first if you're at 2)
- [x] Install Microsoft Authenticator on your phone
- [x] In Edge or Chrome create two profiles: **Bayview Admin** and **Bayview User**. Mixing accounts in one profile causes confusing sign-in problems.
- [x] Read all 10 tickets once
- ✔ You have a run of about 4 weeks with 3–4 hours most days. If not, wait to start the trial.

---

## Phase 1: Tenant, billing and admin accounts · ~1 day

### 1.1 Start the trial

- [x] Go to Microsoft's **Business Premium** page (Canada) → **Try free for one month**. Use a personal email for contact, company name `Bayview Precision Fabrication (Lab)`.
- [x] Choose the tenant name and the first admin account `itadmin`. Save the password in your password manager.
- [x] Read the order summary: **$0 due today**, and note the date the trial ends in Lab values

### 1.2 Turn off recurring billing now

- [x] Admin center → **Billing → Your products** → Business Premium → **Edit recurring billing** → **Off** → Save
- [x] Put a calendar reminder on your phone for **3 days before** the end date
- ✔ The product page shows an **expiry** date, not a renewal date. It still works until then.
- 📸 `p1-01-trial-active.png` (crop out billing details)

### 1.3 Admin accounts

- [x] Create **`breakglass`**: cloud-only, no licence, **Global Administrator**, long random password in your password manager. Microsoft requires MFA for the admin portals even for emergency accounts, so register a method on it. A passkey is recommended.
- [x] Create **`adm-emignardi`**: cloud-only, no licence. Roles: **User Administrator, Authentication Administrator, License Administrator, Exchange Administrator, Teams Administrator, SharePoint Administrator, Security Reader, Reports Reader**
- [x] Sign in as each one and register MFA
- ✔ `adm-emignardi` can open Users and Exchange, but can't add a Global Administrator
- 📸 `p1-02-admin-roles.png`

> **Interview point:** why not use Global Admin for everything? If a help desk account is phished, the damage is limited to the roles it holds.

### 1.4 PowerShell on the host

- [x] In PowerShell (no admin needed):
  ```powershell
  Install-Module ExchangeOnlineManagement -Scope CurrentUser
  Install-Module Microsoft.Graph.Users, Microsoft.Graph.Users.Actions, Microsoft.Graph.Groups, Microsoft.Graph.Identity.DirectoryManagement -Scope CurrentUser
  Connect-MgGraph -Scopes "User.Read.All","Group.Read.All","Organization.Read.All"
  Get-MgUser -All | Select-Object DisplayName, UserPrincipalName, AccountEnabled
  Get-MgSubscribedSku | Select-Object SkuPartNumber, ConsumedUnits
  ```
  The first connection asks for consent. Approve it once as `itadmin`.
- ✔ Your cloud accounts are listed. The older `MSOnline` and `AzureAD` modules are retired; if a guide uses `Connect-MsolService`, it's out of date.
- [x] `git push`

---

## Phase 2: Sync Active Directory to Entra ID · ~1–1.5 days

**The idea:** AD stays the _source of authority_. Staff keep one username and password, and changes flow from DC01 to the cloud.

### 2.1 Install the agent on DC01

- [x] Sign in to `entra.microsoft.com` **as `itadmin`** (needs at least Hybrid Identity Administrator) → **Entra Connect → Cloud Sync → Agents → Download on-premises agent**
- [x] Copy it to DC01 and run it as `BAYVIEW\adm-emignardi`. Sign in as `itadmin`, choose **Create gMSA**, add the domain `bayview.internal`, Confirm.
- ✔ Portal: the agent is **active**. DC01 → `services.msc`: _Microsoft Azure AD Connect Provisioning Agent_ and its _Updater_ are **Running**.
- 📸 `p2-01-agent-active.png`

### 2.2 Configure what syncs

- [x] Cloud Sync → **New configuration → AD to Microsoft Entra ID sync** → `bayview.internal`, **password hash sync on**
- [x] **Scoping filters → Selected organizational units**, add these three:
  ```
  OU=Users,OU=Bayview,DC=bayview,DC=internal
  OU=Groups,OU=Bayview,DC=bayview,DC=internal
  OU=Disabled Users,OU=Bayview,DC=bayview,DC=internal
  ```
- [x] **Not** in scope: `Admin Accounts` and `Service Accounts`. A cloud compromise shouldn't reach domain admins, or the reverse.
- [x] Use **Provision on demand** with Sarah Chen's distinguished name first, then enable the configuration
- ✔ Sarah appears in Entra → Users with **On-premises sync enabled: Yes**
- ✔ Her sign-in name is `schen@<tenant>.onmicrosoft.com`. `bayview.internal` can't be verified on the internet, so Entra uses the tenant's own domain instead.
- ✔ Sarah signs in at `office.com` with her **normal AD password**
- 📸 `p2-02-scope.png` · `p2-03-provision-on-demand.png` · `p2-04-synced-users.png`

> **Why sync Disabled Users?** Your offboarding process moves leavers there. If that OU were out of scope, moving someone would **delete** their cloud account and start the countdown on their mailbox. In scope, they're just disabled. You'll rely on this in M365-010.

### 2.3 Prove how it behaves

- [x] Change Priya's job title in **AD** → wait a few minutes → it changes in Entra
- [x] Try to change it in **Entra** → the field is read-only
- 📸 `p2-05-source-of-authority.png`

**If it won't work:** setup sign-in window blank → turn off IE Enhanced Security for admins in Server Manager. Agent inactive → DC01's clock, DNS and outbound 443. gMSA error → `Get-KdsRootKey` on DC01 (no key means `Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))`, a lab-only shortcut). User skipped → Cloud Sync → **Provisioning logs**.
**Still stuck after one full day?** Use the fallback in [samples/](samples/README.md), write down why in Lessons learned, and move on. Tickets 001, 003 and 010 have a cloud-only variation in their hints.

- [x] `git push`

---

## Phase 3: Licences, mail, Teams and files · ~1 day

- [x] Set **Usage location = Canada** on every user (users can't be licensed without it):
  ```powershell
  Connect-MgGraph -Scopes "User.ReadWrite.All"
  Get-MgUser -All -Property Id,UserPrincipalName,UsageLocation |
    Where-Object { -not $_.UsageLocation } |
    ForEach-Object { Update-MgUser -UserId $_.Id -UsageLocation "CA" }
  ```
- [x] Create the cloud security group **`SG-M365-BusinessPremium`** and add the staff accounts
- [x] Admin center → **Billing → Licenses → Microsoft 365 Business Premium → Groups** → assign to that group
- ✔ Each user's licence shows as inherited from the group. After a few minutes, mailboxes exist.
- [x] Exchange admin center:
  - [x] Shared mailbox **`quotes`**: Sarah and Priya get **Read and manage (Full Access)** _and_ **Send as**
  - [x] Distribution list **`shopfloor`**: Mike (owner), Dan
- [x] Teams: create the team **Bayview Quotes** (Sarah owner; Priya and Karen members), channels `Quotes` and `Customer drawings`. Upload 2–3 made-up files, including `Quote-Tracker.xlsx`, and edit it a few times so it has version history.
- [x] Send a test email from your personal address to `schen@` and to `quotes@`, and reply to each
- ✔ Mail works both ways, including a reply sent **from** `quotes@`
- 📸 `p3-01-group-licensing.png` · `p3-02-shared-mailbox.png` · `p3-03-teams-files.png`
- [x] `git push`

---

## Phase 4: Secure sign-in · ~1 day

Do this as `itadmin`, and keep a second browser signed in as `breakglass` while you work.

- [ ] Entra → **Authentication methods → Policies**: enable **Microsoft Authenticator** and **Temporary Access Pass**
- [ ] **Password reset → Properties**: **Selected** → a new group `SG-SSPR` with all staff
- [ ] Entra → Overview → Properties → **Security defaults → Disabled** (reason: using Conditional Access). Go straight on to the next step, because the tenant is less protected in between.
- [ ] Create these Conditional Access policies. **Exclude `breakglass` from all of them. Set each to Report-only first.**

| Policy                       | Users                 | Condition                                                             | Control     |
| ---------------------------- | --------------------- | --------------------------------------------------------------------- | ----------- |
| `BAY-CA01 MFA for admins`    | Admin directory roles | All resources                                                         | Require MFA |
| `BAY-CA02 MFA for all staff` | All users             | All resources                                                         | Require MFA |
| `BAY-CA03 Block legacy auth` | All users             | Client apps: Exchange ActiveSync + Other                              | Block       |
| `BAY-CA04 Allowed countries` | `kwalsh` only (pilot) | Any location except the named location **Allowed countries** (Canada) | Block       |

- [ ] Use the **What If** tool for Sarah, `adm-emignardi` and `breakglass`
- [ ] Sign in as Sarah, then open her entry in **Sign-in logs → Report-only** and confirm the result you expected
- [ ] Turn the policies **On** one at a time, testing after each
- [ ] Register MFA for Sarah, Karen and Dan (your phone can hold all of them)
- ✔ Sarah is asked for MFA. `breakglass` can still sign in.
- 📸 `p4-01-ca-policies.png` · `p4-02-what-if.png` · `p4-03-report-only-result.png`

> **Interview point:** "How would you roll out MFA without locking people out?" Pilot group, report-only, check the logs, exclude an emergency account, tell users first, then turn it on in stages.

- [ ] `git push`

---

## Phase 5: Email protection and evidence · ~0.5 day

- [ ] Defender portal → **Email & collaboration → Policies & rules → Threat policies → Preset security policies** → turn on **Standard protection** for all recipients
- [ ] As `itadmin`: Defender portal → **Permissions → Email & collaboration roles → Quarantine Administrator** → add `adm-emignardi`, so you can release messages in M365-005
- [ ] Learn where the evidence lives **before** you need it: Exchange **Message trace**, Defender **Quarantine**, Entra **Sign-in logs** and **Audit logs**
- [ ] Try them from PowerShell:
  ```powershell
  Connect-ExchangeOnline -UserPrincipalName adm-emignardi@<tenant>.onmicrosoft.com
  Get-MessageTraceV2 -RecipientAddress schen@<tenant>.onmicrosoft.com -StartDate (Get-Date).AddDays(-2) -EndDate (Get-Date)
  Get-InboxRule -Mailbox schen@<tenant>.onmicrosoft.com
  Get-MailboxPermission quotes@<tenant>.onmicrosoft.com
  Get-RecipientPermission quotes@<tenant>.onmicrosoft.com
  ```
- ✔ You can find your own Phase 3 test email in message trace, in both the portal and PowerShell
- 📸 `p5-01-message-trace.png`
- [ ] `git push`

---

## Phase 6: Work the tickets · ~5 days

Work through [TICKETS.md](TICKETS.md) in order, about two a day. Log each in osTicket first.

- 📸 At least 2 per ticket: the evidence, and the fix confirmed
- [ ] Fill in the write-up **the same day**, in your own words
- [ ] Push after every 2–3 tickets

---

## Phase 7: Wrap up the project · ~0.5 day

- [ ] README: best 8–12 screenshots, **Lessons learned**, ticket statuses, honest notes, status → ✅ Complete. Change "What this lab covers" to only what you finished.
- [ ] Check every screenshot against rule 5
- [ ] Final `git push`, pin the repo
- [ ] Say the main workflow out loud for each ticket in under 90 seconds: situation, what you checked, cause, fix, prevention
- [ ] Tell Claude "the Microsoft 365 lab is finished" → resume bullets
- [ ] **Leave the tenant and the sync running.** The Intune project needs both. Go there next.

---

## Phase 8: End of trial (after the Intune project) · ~0.5 day

Do this **2–3 days before** the trial ends.

- [ ] Both repos have every screenshot you need. Assume you can't get back in afterwards.
- [ ] Billing → Your products: recurring billing is still **Off** and no other product shows a renewal date
- [ ] Entra → Cloud Sync → **delete the configuration**
- [ ] DC01 → uninstall the _Microsoft Azure AD Connect Provisioning Agent_ and its updater, then `Get-ADServiceAccount -Filter *` and remove `provAgentgMSA`
- [ ] Remove lab accounts from Microsoft Authenticator
- ✔ On DC01, AD, DNS and the shares work as before. If anything's wrong, restore `DC01-pre-m365`.
- [ ] Once DC01 is confirmed healthy, delete the `DC01-pre-m365` snapshot
- [ ] After the end date, check your card statement once

---

## Stretch goals

- **Password writeback**, so self-service reset also changes the AD password. Watch for the 1-day **minimum password age** you met in Help Desk-in-a-Box: it can block the reset.
- **Custom domain** (roughly $15–20 a year): verify it, set up SPF, DKIM and DMARC, and change users' addresses.
- **Attack-free phishing drill:** write a one-page "how to report a suspicious email" guide for Bayview staff.

## Quick reference

| Task                       | Where / command                                                                    |
| -------------------------- | ---------------------------------------------------------------------------------- |
| Why was a sign-in blocked? | Entra → Sign-in logs → the entry → **Conditional Access** tab                      |
| Sign a user out everywhere | `Revoke-MgUserSignInSession -UserId <upn>` (needs scope `User.RevokeSessions.All`) |
| MFA methods                | Entra → user → **Authentication methods**                                          |
| Where did an email go?     | Exchange admin center → Mail flow → **Message trace**                              |
| Suspicious inbox rules     | `Get-InboxRule -Mailbox <upn>`                                                     |
| Did a change sync?         | Entra → Cloud Sync → **Provisioning logs**                                         |
| Who changed this?          | Entra → **Audit logs**                                                             |
| Is it us or Microsoft?     | Admin center → Health → **Service health**                                         |
