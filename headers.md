# Header Analysis

## Key findings

- **From:** "Facebook" with an empty address
- **Reply-To:** solutionteam-recognizd@hotmail.com (free webmail, unrelated to Facebook)
- **Return-Path:** bounce@iustozncau.co.uk
- **Origin domain:** iustozncau.co.uk
- **Origin IP:** 89.144.9.91
- **SPF:** none
- **DKIM:** none (message not signed)
- **DMARC:** none
- **Subject line trick:** "Someone tried to Iog in To Your Account, User lD"  (capital I substituted for lowercase l, and lowercase l substituted for capital I, to evade spam filters)

## Conclusion

The sender was shown as "Facebook" but had no actual address, and replies were routed to solutionteam-recognizd@hotmail.com, which has no relation to Facebook. 
The absence of SPF, DKIM and DMARC records means there was nothing in place to verify the sender at all, no record, signature, or policy to check against.
The subject line also used look-alike character substitutions (lD instead of ID, Iog instead of log) to dodge spam filters.
Together, these findings confirm the email did not originate from Facebook.
