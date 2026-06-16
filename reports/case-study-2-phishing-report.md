# Phishing Email Investigation Report - Case Study 2

## Case Study

PayPal Payment Security Alert

## Executive Summary

A simulated phishing email claimed to be from PayPal Security and warned the recipient about an unusual payment attempt. The email asked the user to verify their account using a suspicious link. Header analysis showed several phishing indicators, including a suspicious sender domain, Gmail Reply-To address, SPF failure, missing DKIM and DMARC failure. The suspicious URL also used PayPal-related wording but was not an official PayPal domain.

## Email Details

| Field | Information |
|---|---|
| Subject | Payment Security Alert - Action Required |
| Sender | PayPal Security <security@paypal-alerts-support.com> |
| Reply-To | paypal.verify.account@gmail.com |
| Return-Path | bounce@paypal-alerts-support.com |
| Suspicious URL | https://paypal-secure-verification-login.com/account/verify |
| Suspicious IP | 185.199.110.45 |
| Risk Rating | High |

## Header Analysis

| Header Field | Finding | Analyst Meaning |
|---|---|---|
| From | security@paypal-alerts-support.com | Uses PayPal branding but not the official PayPal domain. |
| Reply-To | paypal.verify.account@gmail.com | Suspicious because replies go to Gmail. |
| Return-Path | bounce@paypal-alerts-support.com | Uses the same suspicious sender domain. |
| Received | unknown-host.local [185.199.110.45] | Unknown host and IP address. |
| SPF | fail | Sender is not authorised. |
| DKIM | none | No valid DKIM signature was found. |
| DMARC | fail | Domain authentication failed. |

## URL/Domain Analysis

The suspicious URL was:

`https://paypal-secure-verification-login.com/account/verify`

This URL does not belong to the official PayPal domain. It uses words such as "secure", "verification" and "login", which are commonly used in phishing pages to make users believe they are visiting a legitimate account verification page.

VirusTotal was used to check the domain reputation. Since this was a simulated phishing domain, live reputation results may be limited or unavailable. However, the domain remains suspicious due to brand impersonation and the context of the email.

## Red Flags Identified

1. Sender domain is not an official PayPal domain.
2. Reply-To address uses Gmail.
3. SPF failed.
4. DKIM was missing.
5. DMARC failed.
6. Email uses urgent language.
7. Email threatens account restriction.
8. URL imitates PayPal security wording.
9. Greeting is generic.
10. The email asks the user to verify account details.

## Indicators of Compromise

| Type | Value |
|---|---|
| Suspicious Sender | security@paypal-alerts-support.com |
| Reply-To | paypal.verify.account@gmail.com |
| Suspicious Domain | paypal-alerts-support.com |
| Suspicious Domain | paypal-secure-verification-login.com |
| Suspicious URL | https://paypal-secure-verification-login.com/account/verify |
| Suspicious IP Address | 185.199.110.45 |

## Impact

If a user clicked the link and entered login details, an attacker could steal PayPal credentials. This could lead to account takeover, financial fraud, unauthorised transactions and further phishing attempts.

## Recommended Actions

1. Do not click the suspicious link.
2. Report the email as phishing.
3. Block the sender domain.
4. Block the suspicious URL/domain.
5. Search mail logs for similar emails.
6. Warn users about PayPal impersonation attacks.
7. Reset credentials if the link was clicked.
8. Review account login activity.
9. Enable multi-factor authentication.

## Final Verdict

This email is assessed as a high-risk phishing attempt. The combination of brand impersonation, suspicious sender domain, Gmail Reply-To address, failed SPF, missing DKIM, failed DMARC, urgency and suspicious verification URL strongly indicates phishing.