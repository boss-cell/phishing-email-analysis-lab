# Case Study 2: PayPal Phishing Email Header Analysis

## Email Summary

This email claims to be from PayPal Security and warns the user about an unusual payment attempt. The email asks the user to verify their account using a suspicious link. The message uses urgency and fear to pressure the user into clicking.

## Header Findings

| Header Field | Finding | Analyst Meaning |
|---|---|---|
| From | PayPal Security <security@paypal-alerts-support.com> | The display name uses PayPal branding, but the domain is not the official PayPal domain. |
| Reply-To | paypal.verify.account@gmail.com | Suspicious because replies go to a Gmail address instead of a PayPal-owned domain. |
| Return-Path | bounce@paypal-alerts-support.com | The return path uses the same suspicious domain. |
| Received | unknown-host.local [185.199.110.45] | The message appears to come from an unknown host/IP address. |
| SPF | fail | The sending IP is not authorised to send email for the claimed domain. |
| DKIM | none | No valid DKIM signature is present. |
| DMARC | fail | The email failed domain authentication checks. |
| Message-ID | paypal-alerts-support.com | The Message-ID uses the suspicious sender domain. |

## Red Flags

- Sender domain is not the official PayPal domain.
- Reply-To address uses Gmail.
- SPF failed.
- DKIM is missing.
- DMARC failed.
- Email uses urgent language.
- Message threatens account restriction.
- URL uses PayPal branding but is not an official PayPal website.
- Greeting is generic: Dear Customer.

## Risk Rating

High

## Reason

The email attempts to impersonate PayPal and redirect the user to a fake verification page. The failed SPF and DMARC results make the email highly suspicious. The likely goal is credential theft.