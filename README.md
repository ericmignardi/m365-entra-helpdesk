# Microsoft 365 & Entra ID Help Desk

A small manufacturer moves its email, files and sign-in to **Microsoft 365 Business Premium**. Its existing on-premises **Active Directory** accounts are synced to **Microsoft Entra ID**, and the lab then works the tickets an IT Support Associate handles every day: onboarding, MFA resets, licences, missing email, shared mailboxes, blocked sign-ins, a compromised account and offboarding. It extends the Bayview Precision Fabrication lab built in [Help Desk-in-a-Box](https://github.com/ericmignardi/helpdesk-in-a-box).

> **Status:** 📝 Planned, not started. Build steps are in [RUNBOOK.md](RUNBOOK.md) and the tickets in [TICKETS.md](TICKETS.md).
> **Lab, not production:** a trial tenant, a fictional company and fictional users.

---

## Scenario

**Bayview Precision Fabrication Ltd.** (fictional, Hamilton, ON, ~25 staff) has run on one on-premises server. Management wants cloud email, Teams and working from anywhere without giving staff a second password. As the one-person IT team, I set up the tenant, sync the existing AD accounts, secure sign-in with MFA and Conditional Access, and support staff through the change.

## What this lab covers

| Area | What gets built or done |
|---|---|
| Tenant administration | Tenant setup, licences assigned by group, separate admin account with only the roles it needs, emergency access account |
| Hybrid identity | Microsoft Entra Cloud Sync from `bayview.internal`, scoped to chosen OUs, with password hash sync |
| Sign-in security | MFA registration, Conditional Access (report-only first), blocked legacy authentication, self-service password reset |
| Exchange Online | User and shared mailboxes, distribution list, mail flow rules, message trace, quarantine |
| Teams & SharePoint | A department team, file permissions, version history and file recovery |
| PowerShell | Microsoft Graph and Exchange Online modules for lookups and repeatable tasks |
| Ticket work | 10 tickets, from report to resolution |

## Topology

```mermaid
flowchart LR
  subgraph LAB["VMware lab (VMnet8) 10.10.10.0/24"]
    DC["DC01<br/>Active Directory<br/>+ Cloud Sync agent"]
  end
  subgraph M365["Microsoft 365 tenant (Business Premium trial)"]
    ENTRA["Entra ID<br/>users, groups, MFA,<br/>Conditional Access"]
    EXO["Exchange Online"]
    SPO["Teams / SharePoint / OneDrive"]
  end
  HOST["Laptop browser<br/>admin profile + user profile"]
  DC -- "users, groups, password hashes<br/>outbound HTTPS 443 only" --> ENTRA
  ENTRA --> EXO
  ENTRA --> SPO
  HOST -- "MFA + Conditional Access" --> ENTRA
```

## Environment

| Component | Role |
|---|---|
| Microsoft 365 Business Premium (one-month trial, up to 25 users) | Entra ID P1, Exchange Online, Teams, SharePoint, Intune, Defender for Office 365 |
| DC01 (10.10.10.10) | Existing domain controller; runs the Cloud Sync agent |
| Host laptop | Admin portals, PowerShell, and "user" sign-ins in separate browser profiles |
| osTicket | Unchanged from Help Desk-in-a-Box; tickets are logged there |

No new virtual machine is needed for this project.

## Tickets

Full scenarios and write-ups are in [TICKETS.md](TICKETS.md).

| # | Ticket | Skills | Status |
|---|---|---|---|
| M365-001 | New estimator starts Monday | AD → sync → licence → mailbox → Teams | ☐ |
| M365-002 | "I got a new phone and can't sign in" | MFA methods, identity check, Temporary Access Pass | ☐ |
| M365-003 | "The reset-password page won't let me in" | Self-service password reset scope, synced accounts | ☐ |
| M365-004 | "Outlook says I don't have a mailbox" | Group-based licensing | ☐ |
| M365-005 | "A customer emailed us and we never got it" | Message trace, mail flow rules, quarantine | ☐ |
| M365-006 | "I can see the quotes mailbox but can't reply from it" | Full Access vs Send As | ☐ |
| M365-007 | "I'm travelling and my sign-in is blocked" | Sign-in logs, Conditional Access, time-limited exceptions | ☐ |
| M365-008 | "People say I'm emailing them strange links" | Compromised account response | ☐ |
| M365-009 | "The quote spreadsheet is gone" | SharePoint recycle bin, version history | ☐ |
| M365-010 | Offboarding | Sign-out, shared mailbox, OneDrive handover, licence recovery | ☐ |

## Cost

| Item | Cost |
|---|---|
| Business Premium trial (shared with the Intune lab) | $0 for one month. **A credit card is required.** Recurring billing is turned off on day 1 |
| Everything else | $0 (existing lab, `onmicrosoft.com` domain) |

## Screenshots

*Add the best 8–12 at the end (RUNBOOK Phase 7).*

## Lessons learned

*Fill in as you go: what broke, what surprised you, what you'd do differently.*

## Limitations and honest notes

- **Trial tenant:** one month, fictional users, no production data.
- **No custom domain:** addresses end in `onmicrosoft.com`, so SPF, DKIM and DMARC for a company domain aren't covered unless the stretch goal is done.
- **One person plays every role**, so the user side of each ticket is simulated.
- **Cloud Sync runs on the domain controller.** Microsoft supports this, but a separate, hardened server is the better production choice.
- **AI assistance:** the plan and documentation were drafted with AI assistance (Claude). *Before publishing, confirm this line still describes who did what.*

## Repo structure

```
├── README.md      ← you are here
├── RUNBOOK.md     ← step-by-step build plan with checkboxes
├── TICKETS.md     ← 10 tickets with write-up templates and hints
├── samples/       ← fallback user list if sync can't be used
└── screenshots/
```
