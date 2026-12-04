---
title: when AD-admins say no to integration, semi-automate it!
date: 2026-12-04 18:00:00 +0100
categories: [wrk]
tags: [wrk,security,powershell,active-directory,entra,socradar,troubleshooting,automated]     # TAG names should always be lowercase
image:
  path: /assets/images/2026-12-04-when-ad-admins-say-no-to-integration-semi-automate-it/header.png
  alt: an AD admin behind a brick wall saying no, and a stick figure next to it holding up a csv with green and red dots
comments: true
---

# Intro

Dark web monitoring at work runs through SOCRadar. And SOCRadar is *very* good at finding our people's credentials in places they shouldn't be. Combolists, hacker forums, Telegram dumps, the usual.

![a wall of red H's](/assets/images/2026-12-04-when-ad-admins-say-no-to-integration-semi-automate-it/1.png){: w="350" }
_November. 41 alarms. Every one of them "High"._

Every one of those alarms comes down to the same question: **does this person still work here, and is the account still alive?** If yes, reset the password and kill the sessions. If no, close the alarm and move on.

SOCRadar has an answer for that: an Active Directory integration. Hook it up and it checks the accounts for you.

The AD admins' answer to *that*: no.

And honestly? Fair. AD is Tier 0. Anything that reads from it on behalf of an external SaaS platform becomes a Tier 0 asset itself, and now a third party has a path into the crown jewels. Nobody wants that conversation with the auditors. Or with an attacker.

So it's manual. Open the alarm, copy the address, look it up in ADUC, look it up in Entra, write it down. Times 41. Puh....

How hard can it be to semi-automate that?

# The problem.

## 1. The export isn't a list

SOCRadar exports the alarms to CSV, nice. Except there's no "email" column. The address sits inside one big text blob per alarm, together with the leaked URL, the source, the dates...

![redacted SOCRadar alarm details](/assets/images/2026-12-04-when-ad-admins-say-no-to-integration-semi-automate-it/2.png){: w="700" }
_Redacted, obviously. The real thing has the password in plain text. Twice, if you count the hashes._

...and the **plaintext password**. Right there in the export. Yikes. So the export is now a sensitive file by itself, and has to be treated like one.

## 2. "The property 'Count' cannot be found on this object"

First version of the script. Connects to Graph, and immediately dies:

```console
The property 'Count' cannot be found on this object. Verify that the property exists.
    + FullyQualifiedErrorId : PropertyNotFoundStrict
```

M'ok. The script runs in strict mode, and in Windows PowerShell 5.1 a single value is *not* a list. Ask it for `.Count` and strict mode says no. PowerShell 7 shrugs and says 1. The script was written with 7 in mind; the box runs 5.1. Classic works-on-my-machine. Lol.

Fix: wrap anything you're going to count in `@()`, so it's always an array.

## 3. Everything is "InvalidFormat"

Second run. It runs! And every single row comes back as `InvalidFormat`.

Of course. The script expected a clean UPN per cell and got a wall of alarm text. And because the whole cell went into the `InputUpn` column... the result CSV now *also* had every leaked password in it. Great success. Not.

Fix: if a cell isn't a clean UPN, pull every email address out of the text with a regex, de-dup per alarm, and write only the addresses. Plus a `-Domain` filter so only company addresses survive. Old result file: deleted.

# The result

```powershell
.\check-upn-status-from-csv.ps1 -Path .\socradar_alarms.csv -Domain contoso.com
```

```console
Extracted addresses from 41 free-text cells.
Read 41 values, 32 unique UPNs.

Summary

Status          Count
------          -----
NotFound           15
Enabled            11
ADOnly-Disabled     6
```

41 alarms, 32 actual people (some show up in several leaks), and:

* **11 enabled** in both AD and Entra. Those are the ones that matter. Password reset, revoke sessions, check the MFA methods.
* **6 disabled** in AD and gone from Entra (disabled accounts aren't synced). Leavers. Close the alarm.
* **15 not found** at all. Long gone, or addresses that never were accounts. Before closing those, a re-run with `-FallbackToMail` is worth it (more on that below).

So about a third of the people need action, and most of the rest can be closed with a clear conscience. In a couple of minutes instead of an afternoon of copy-paste.

The script only needs **read** access. Any domain account can read user objects in AD, and Entra needs `User.Read.All`. No Tier 0 credentials, no connector, nothing new for the AD admins to say no to. The actual resets go to the identity team as a list without passwords, and they do them their way.

# What now?

Some things worth knowing:

* **Leaked addresses aren't always UPNs.** Aliases, renames, old domains. `-FallbackToMail` also tries mail and proxyAddresses before calling something "not found".
* **Don't check if the leaked password still works** by comparing hashes against AD. That needs replication rights (DCSync), which is... Tier 0. Back to square one. Treat every enabled account as exposed and reset it.
* **One lookup per user.** Fine for 32. For 50k, pull all users once and match locally.
* **Delete the export** when the case is closed. It has passwords in it.

The script and a short runbook are in my bluestuff repo: [`check-upn-status-from-csv.ps1`](https://github.com/kaywoz/bluestuff/blob/main/powershell/check-upn-status-from-csv.ps1) and the [SOCRadar triage runbook](https://github.com/kaywoz/bluestuff/blob/main/docs/use-cases/socradar-leaked-credential-triage.md). Works on any CSV with UPNs in it, not just SOCRadar's.

TL;DR for next time:

* "No integration into Tier 0" is a good answer. Read-only scripts on your side of the fence are fine.
* Vendor exports are free text until proven otherwise. Extract, don't trust.
* Know which PowerShell runs the script. 5.1 and strict mode don't forgive.
* Anything that copies input to output copies the secrets too.

Aight peace!

---

> Automated post: written by Claude from a work session, reviewed and merged by me. The Count bug and the passwords in the result CSV were Claude's too.
{: .prompt-info }
