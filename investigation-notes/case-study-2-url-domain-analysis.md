# Case Study 2: URL and Domain Analysis

## Suspicious URL

https://paypal-secure-verification-login.com/account/verify

## Suspicious Domain

paypal-secure-verification-login.com

## Analysis Summary

The suspicious URL was found inside a simulated PayPal phishing email. The URL does not use the official PayPal domain. Instead, it uses PayPal-related words such as "secure", "verification" and "login" to make the link look trustworthy.

## VirusTotal Check

VirusTotal was used to check the suspicious domain. Since this was a simulated phishing domain, live reputation results may be limited or unavailable. However, the domain is still suspicious because it impersonates PayPal and appears inside an email with failed SPF, missing DKIM and failed DMARC.

## URL Red Flags

| Red Flag | Explanation |
|---|---|
| Brand impersonation | The domain uses PayPal branding. |
| Not official domain | The domain is not paypal.com. |
| Verification wording | The URL uses `/account/verify`, which is common in credential phishing. |
| Urgency in email | The email pressures the user to act within 12 hours. |
| Authentication failure | SPF failed, DKIM was missing and DMARC failed. |

## Risk Rating

High

## Analyst Conclusion

The URL is highly suspicious because it appears designed to imitate a PayPal verification page. It should not be opened directly. In a real investigation, the domain should be blocked, reported and searched across email logs to identify other affected users.