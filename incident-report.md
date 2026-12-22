# Incident Report: Fake Facebook Login Alert

| Field | Value |
|-------|-------|
| Analyst | Oluwakemi E. Adeoye |
| Date of analysis | 2026-12-21 |
| Severity | Medium |
| Status | Closed |

## 1. Executive Summary

The email claimed to be a Facebook security alert, stating that someone had logged into the recipient's account from a new device. It prompted the recipient to either "Report the user," confirm "Yes, me," or unsubscribe from future alerts. All three actions led to a `mailto:` link to the same external Hotmail address, not to Facebook.

**Verdict: Phishing, high confidence.** The strongest evidence is `thebandalisty.com`, the domain hosting the email's hidden tracking pixel, which 10 of 92 VirusTotal vendors currently flag as malicious, tagged specifically as phishing by multiple named vendors.

## 2. Timeline

| Time (UTC) | Event |
|------------|-------|
| 2023-06-05 23:15:45 | Email composed/sent from iustozncau.co.uk (89.144.9.91) |
| 2023-06-05 23:15:56 | Received by Microsoft Exchange Online Protection |
| 2026-12-21 | Reviewed and analyzed |


## 3. Analysis

- **Headers:** The subject line uses look-alike letters (capital I in place of lowercase l, and lowercase l in place of capital I) to evade spam filters, and the sender address `solutionteam-recognizd@hotmail.com` has no connection to Facebook, which would use a `facebook.com` address or something similar.
- **Body and links:** A real Facebook URL is included to make the email look genuine, but the "Report the user," "Yes, me," and "unsubscribe" buttons all go directly to the attacker's Hotmail address instead of Facebook.
- **Attachment:** None.
- **Tracking pixel:** A hidden image loaded from `thebandalisty.com` confirms to the attacker that the email was opened by a live, active recipient.

## 4. Indicators of Compromise

See `iocs/iocs.csv` for the full list.

## 5. MITRE ATT&CK Mapping

See `mitre-mapping.md` for the full table.

## 6. Recommended actions

###Containment :
- block the sender domain (iustozncau.co.uk) and the ip (89.144.9.91) at the mail gateway and block (thebandalisty.com) at DNS/proxy level.
- search mailbox for similar mails and delete them.

###If user interacted:
-If the clicked any of the links, it’s already known to the attacker that they are live, so prepare for future phishing attempts, also flag the address for closer monitoring.
-If any info has been given out, change passwords.
-Report the email to facebook since it impersonates them.

###Prevention:
- Enforce SPF/DKIM/DMARC checking on inbound mails so spoofed senders would be flagged or automatically rejected.
- Ensure automatic image loading is disabled.
- Conduct targeted awareness training for employees.

## 7. Lessons Learned

-Read the details carefully, small things like a capital I substituted for a lowercase l in a subject line can be the clearest giveaway in the whole email.
-A clean or low score on VirusTotal doesn't mean something is safe, it can simply mean there are no recent reports. 
-Not every phishing email aims to deliver malware or steal credentials directly, this one existed purely to confirm whether a live, active recipient existed, which is still a real and useful piece of reconnaissance for an attacker.