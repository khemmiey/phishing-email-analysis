# Phishing Email Analysis

A SOC-style investigation of a phishing email: header analysis, URL and attachment triage, IOC extraction, MITRE ATT&CK mapping, and a written incident report.

**Analyst:** Oluwakemi E. Adeoye
**Date of analysis:** 2026-12-21
**Verdict:** Phishing, confidence: High
**Sample source:** [Phishing Pot](https://github.com/rf-peixoto/phishing_pot), file `email/sample-10196.eml`

## Summary

## Summary

The email claimed to be a Facebook security alert, inconsistently stating both that someone "tried" to log in and that a login from a Samsung S21 device had already succeeded.
Its real aim was not credential theft, but to confirm whether this was a live, active target that could be exploited later, through a hidden tracking pixel and reply-based "Report the user" / "Yes, me" buttons that all led straight to the attacker's own inbox.

## Key findings

- **Sender:** "Facebook" display name with an empty address, Reply to/Return path unrelated to facebook
- **Authentication:** SPF none, DKIM none, DMARC none
- **Lure:** fake log in alert creating urgency
- **Malicious URL(s):** hxxp://thebandalisty[.]com/track/... (hidden tracking pixel)
- **Attachment:** none