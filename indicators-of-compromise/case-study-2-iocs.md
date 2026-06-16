# Indicators of Compromise - Case Study 2

| Type | Value |
|---|---|
| Suspicious Sender | security@paypal-alerts-support.com |
| Reply-To Address | paypal.verify.account@gmail.com |
| Suspicious Domain | paypal-alerts-support.com |
| Suspicious Domain | paypal-secure-verification-login.com |
| Suspicious URL | https://paypal-secure-verification-login.com/account/verify |
| Suspicious IP Address | 185.199.110.45 |
| Authentication Result | SPF fail, DKIM none, DMARC fail |

## Risk Level

High

## Reason for Suspicion

The email impersonates PayPal, uses a suspicious sender domain, includes a Gmail Reply-To address, fails SPF and DMARC checks, and contains a fake verification URL.