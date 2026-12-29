# Microsoft 365 Tickets: Bayview Precision Fabrication

Ten realistic Microsoft 365 tickets. Log each one in osTicket, work it as `adm-emignardi`, and write it up.

**How to use this file**

1. Do the **Lab setup** to create the problem (as `itadmin`, or as the user where stated). It isn't part of the write-up.
2. Troubleshoot it **yourself first**. Open the hint only if you're stuck or want to check your approach.
3. Fix it, run the **Undo** if the fix didn't already, and fill in every **Write-up** field in your own words.

**First questions for any Microsoft 365 problem**

| Question | Why |
|---|---|
| One person or everyone? | Everyone → check Service health first |
| Web, desktop app or phone? | Works on the web but not in the app → the account is fine, look at the device |
| What does the exact error say? | Sign-in errors carry a code you can look up in the sign-in logs |
| What changed, and when? | New phone, new password, new role, travel |
| Is this really the user? | Verify identity **before** any password or MFA reset |

---

## M365-001: New estimator starts Monday

| Field | Value |
|---|---|
| Reported by | Karen Walsh (General Manager) |
| Help topic / SLA | New Hire / Offboarding · Standard |

**User's words:** "Amira Haddad starts Monday as an Estimator in the office. She'll need email, Teams and the quotes stuff Sarah uses."

**Lab setup:** nothing to break.

**Write-up**

- **Questions asked before starting:**
- **Steps taken (AD, sync, licence, groups, mail, Teams):**
- **Verification (signed in as Amira):**
- **Message to Karen:**
- **What would make this faster next time:**

<details><summary>Hint / expected approach</summary>

Create `ahaddad` in **AD** in `Bayview\Users\Office` with `GG-Office`, title and department. Because AD is the source of authority, don't create her in the cloud. Wait for the sync or use Provision on demand. Set usage location, add her to `SG-M365-BusinessPremium` and `SG-SSPR`, grant the `quotes` mailbox (Full Access + Send As) and add her to the Bayview Quotes team. "The quotes stuff Sarah uses" is vague: confirm exactly what, and get Karen's or the data owner's approval instead of copying all of Sarah's access. Test sign-in, MFA registration, a received email and a reply from `quotes@`. Note that "change password at next logon" in AD can cause cloud sign-in trouble with synced accounts; decide how you'll hand over the first password. Cloud-only variation: create her in the admin center.

</details>

---

## M365-002: "I got a new phone and can't sign in"

| Field | Value |
|---|---|
| Reported by | Sarah Chen (by phone) |
| Help topic / SLA | Account & Password · Urgent |

**User's words:** "I traded in my old phone on the weekend. Now email wants a code from an app I don't have any more."

**Lab setup:** remove Sarah's account from Microsoft Authenticator on your phone. Leave the method registered in Entra.

**Write-up**

- **How identity was verified:**
- **Evidence (registered methods):**
- **Steps taken:**
- **Verification:**
- **Prevention / user advice:**

<details><summary>Hint / expected approach</summary>

"I lost my phone, please reset my MFA" is also exactly what an attacker says, so call back on a known number or confirm through her manager. Entra → Users → Sarah → **Authentication methods** shows the old phone. Delete the old method, issue a **Temporary Access Pass** (short life, one-time), and give it to her on the verified call. She signs in with it and registers the new phone. Revoke her sessions, since the old phone was traded in. Test in a private window. Don't disable MFA for her "just for today". Prevention: register a second method, and move Authenticator before trading in a phone.

</details>

---

## M365-003: "The reset-password page won't let me in"

| Field | Value |
|---|---|
| Reported by | Dan Rossi |
| Help topic / SLA | Account & Password · Standard |

**User's words:** "You said we can reset our own passwords now. I tried and it says I can't."

**Lab setup:** remove Dan from `SG-SSPR`, wait a few minutes, then try `aka.ms/sspr` as Dan and record the exact message.

**Undo:** add Dan back.

**Write-up**

- **Exact message and what it told me:**
- **Evidence:**
- **Root cause:**
- **Fix + verification:**
- **How I got Dan working in the meantime:**

<details><summary>Hint / expected approach</summary>

Compare Dan with someone it works for: same licence, different group. The setting is scoped to `SG-SSPR` and he isn't in it. Add him, wait, retest. Then look one layer deeper: Dan is **synced from AD**. Unless password writeback is on, the cloud can't change his AD password, so self-service reset still won't finish. Until then, reset it in **AD** after verifying identity, and the new hash syncs up. Record that as a known limitation or do the writeback stretch goal. Cloud-only variation: adding him to the group is the whole fix.

</details>

---

## M365-004: "Outlook says I don't have a mailbox"

| Field | Value |
|---|---|
| Reported by | Tom Bergeron |
| Help topic / SLA | Software Request · Urgent |

**User's words:** "Email was fine yesterday. Today it won't open at all, and Teams is acting up too."

**Lab setup:** remove Tom from `SG-M365-BusinessPremium`. Wait 15–30 minutes, then sign in as Tom.

**Write-up**

- **Scope (one user or many, which apps):**
- **Evidence:**
- **Root cause:**
- **Fix + verification:**
- **Is his old mail safe? How do I know?**

<details><summary>Hint / expected approach</summary>

Several apps failing for one person points to the account, not Outlook. Entra → Tom → **Licenses** is empty; **Audit logs** shows who removed him from the group and when. Add him back **to the group** instead of assigning a licence directly, or you leave a one-off that someone has to find later. His mailbox data is kept for a limited time (30 days) after the licence is removed, so it reconnects. Verify that old mail is there. Prevention: name and describe the group so nobody "tidies" it, and check licence count before adding staff.

</details>

---

## M365-005: "A customer emailed us and we never got it"

| Field | Value |
|---|---|
| Reported by | Priya Nair |
| Help topic / SLA | Network & Connectivity · Urgent |

**User's words:** "Hamilton Gear says they sent a purchase order this morning. It's not in my inbox or junk."

**Lab setup:** in Exchange admin center → **Mail flow → Rules**, create `Hold purchase orders`: subject includes `purchase order` → **Deliver the message to the hosted quarantine**. Wait 15 minutes, then send Priya an email from your personal address with the subject `Purchase order 4471`.

**Undo:** disable or delete the rule.

**Write-up**

- **Questions asked (sender, time, subject):**
- **What message trace showed:**
- **Root cause:**
- **Fix + verification:**
- **Message to Priya:**

<details><summary>Hint / expected approach</summary>

Don't guess about junk filters: run **Message trace** with recipient, sender and time. It arrived and was **quarantined**, and the trace details name the transport rule. Release it from Defender → **Quarantine**. Then fix the cause: find out who made the rule and why before removing or narrowing it (an exception for known customers). Send a second test. Interview line: "Message trace tells me whether it reached us. If it's not in the trace, the problem is on the sender's side."

</details>

---

## M365-006: "I can see the quotes mailbox but can't reply from it"

| Field | Value |
|---|---|
| Reported by | Priya Nair |
| Help topic / SLA | Access Request · Standard |

**User's words:** "I can read everything in Quotes, but when I reply as Quotes it bounces back."

**Lab setup:** remove Priya's **Send as** permission on `quotes`; leave Full Access. Permission changes can take an hour, so set this up before a break.

**Write-up**

- **Exact error:**
- **Permissions before (evidence):**
- **Root cause:**
- **Approval obtained from:**
- **Fix + verification:**

<details><summary>Hint / expected approach</summary>

`Get-MailboxPermission` shows Full Access, `Get-RecipientPermission` shows no SendAs. **Full Access** opens the mailbox, **Send As** sends as the mailbox, and **Send on Behalf** shows "Priya on behalf of Quotes". Grant Send As after confirming with the mailbox owner. Test from Outlook on the web first, because desktop Outlook can cache the old state. Allow time for it to take effect, and tell Priya so.

</details>

---

## M365-007: "I'm travelling and my sign-in is blocked"

| Field | Value |
|---|---|
| Reported by | Karen Walsh (by phone, from a trade show in Michigan) |
| Help topic / SLA | Account & Password · Urgent |

**User's words:** "It says my sign-in was successful but I don't have access. I have a customer meeting in an hour."

**Lab setup:** you can't really travel, so move the border instead. Edit the named location **Allowed countries** from Canada to **United States only**. Your real location now counts as "abroad". Only Karen is in this policy. Sign in as Karen in a private window.

**Undo:** set Allowed countries back to **Canada**.

**Write-up**

- **How identity was verified:**
- **Evidence from the sign-in log (error code, policy name, location):**
- **Root cause:**
- **Fix, and why I chose it over turning the policy off:**
- **When the exception ends and who removes it:**

<details><summary>Hint / expected approach</summary>

"Successful but no access" means the password was right and **Conditional Access** blocked it. Sign-in logs → the entry → **Conditional Access** tab shows `BAY-CA04`; the usual error code is `53003`. Verify it's really Karen and that the travel is real: an unexpected foreign sign-in is what this policy exists to catch. Confirm the logged location matches what she says. Don't disable the policy and don't permanently add a country. As `itadmin`, exclude a group such as `SG-CA04-Travel` from the policy, add Karen to it, and record an end date in the ticket. MFA still applies through CA02. Prevention: a travel notice form.

</details>

---

## M365-008: "People say I'm emailing them strange links"

| Field | Value |
|---|---|
| Reported by | Dan Rossi |
| Help topic / SLA | Account & Password · Urgent (security) |

**User's words:** "Two guys on the floor asked why I sent them a link to a shared document. I didn't send anything. I did sign in to some page yesterday, though."

**Lab setup:** as Dan in Outlook on the web: (1) send Mike a harmless message with the subject `Shared document` and the text `LAB TEST - simulated phishing, no link`; (2) create an inbox rule named `.` that moves anything containing `password` or `invoice` to **RSS Feeds** and marks it as read.

**Write-up**

- **Containment (in order, with times):**
- **What I found (sign-ins, inbox rules, MFA methods, sent mail):**
- **Who else was affected:**
- **Recovery:**
- **Escalation: who I'd tell and when:**
- **User conversation (no blame):**

<details><summary>Hint / expected approach</summary>

**Contain first:** block sign-in, revoke sessions, reset the password. Dan is synced, so reset it **in AD**; disabling him in AD too stops the sync from re-enabling the cloud account. **Investigate:** sign-in logs for unfamiliar places or apps, `Get-InboxRule` (the oddly named rule hides replies, a very common sign), forwarding (`Get-Mailbox | fl Forwarding*`), new MFA methods, consented apps, and message trace for everything sent. **Clean up:** screenshot the evidence, then remove the rule and any unknown methods. **Recover:** new password, MFA re-registered, sign-in unblocked, warn recipients. A password reset alone isn't enough, because existing sessions, rules and added MFA methods survive it. In a real job an IT Support Associate **escalates this right away** and follows the incident plan; say so in interviews.

</details>

---

## M365-009: "The quote spreadsheet is gone"

| Field | Value |
|---|---|
| Reported by | Sarah Chen |
| Help topic / SLA | Access Request · Urgent |

**User's words:** "Quote-Tracker isn't in our Teams files any more. And when I last saw it, half the numbers looked wrong."

**Lab setup:** as Priya, open `Quote-Tracker.xlsx`, overwrite several values, save and close, then delete the file.

**Write-up**

- **Evidence (who, when):**
- **How the file was restored:**
- **How the right version was chosen:**
- **Verification with Sarah:**
- **Prevention:**

<details><summary>Hint / expected approach</summary>

Teams files live in SharePoint. Files tab → **Open in SharePoint → Recycle bin** shows who deleted it and when. Restore it, then **Version history** → compare → restore the version from before the bad edit. That's two problems, so check both. Ask Sarah to confirm the numbers; you can't judge them. Items stay recoverable for 93 days across both recycle bin stages. Interview point: the recycle bin and version history aren't the same thing as a backup.

</details>

---

## M365-010: Offboarding

| Field | Value |
|---|---|
| Reported by | Karen Walsh |
| Help topic / SLA | New Hire / Offboarding · Urgent |

**User's words:** "Jordan's last day is today at 4. Tom needs Jordan's emails and files for the open shipments."

**Lab setup:** before 4 pm, send Jordan two emails and put two files in Jordan's OneDrive.

**Write-up**

- **Questions asked (time, approvals, equipment, how long to keep mail):**
- **Steps in order, with times:**
- **How Tom got access (mail and files):**
- **Verification that Jordan is out:**
- **Follow-up tasks and dates:**

<details><summary>Hint / expected approach</summary>

Order matters. At 4 pm: disable the account **in AD**, reset its password, then revoke cloud sessions, because disabling alone can leave open sessions working for a while. Confirm "Block sign-in" shows in Entra. **Convert the mailbox to shared** before removing the licence, and give Tom Full Access. Give Tom access to Jordan's OneDrive (admin center → Jordan → OneDrive → create link) and have him copy what he needs; files there are deleted after a retention period. Remove Jordan from groups and Teams, **then** the licence group. Move the AD account to `Disabled Users`: it's in sync scope, so the cloud account stays disabled instead of being deleted. A shared mailbox still depends on that account, so don't delete it. Finish with the laptop and phone (Intune project) and the Snipe-IT check-in.

</details>
