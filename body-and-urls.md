# Body and URL Analysis

## Visible message

A fake Facebook login alert claiming a new device (Samsung S21) logged into the account, with three action buttons: "Report the user," "Yes, me," and "unsubscribe."

## Links

| Display text | Actual destination |
|---|---|
| Facebook (logo/name) | Real facebook.com URL — included to make the email look genuine |
| Report the user | mailto:solutionteam-recognizd@hotmail.com |
| Yes, me | mailto:solutionteam-recognizd@hotmail.com |
| unsubscribe | mailto:solutionteam-recognizd@hotmail.com |

## Hidden tracking pixel

A hidden 1x1 image loads from hxxp://thebandalisty[.]com/track/... when the email is opened. This confirms to the attacker that the address is live and actively monitored — it does not capture credentials or install anything.

## Conclusion

The links and tracking pixel all served one purpose, confirming that a live, active target existed behind this email address.

## Inconsistency noted

The subject line claims a login *attempt* ("Someone tried to Iog in"), while the body claims the login already *succeeded* ("A user just logged into your Facebook account from a new device Samsung S21"). Real Facebook notifications are worded consistently between subject and body. 
This mismatch suggests a hastily assembled phishing template rather than genuine system-generated text.
