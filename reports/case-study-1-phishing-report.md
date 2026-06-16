# Phishing Email Investigation Report

## Case Study

Microsoft 365 Account Suspension Email

## Executive Summary

A suspicious email claimed that the recipient's Microsoft 365 account would be suspended due to unusual login activity. The email requested the user to verify their account through a suspicious link. The message used urgency, fear and brand impersonation, which are common phishing techniques.

## Email Details

| Field | Information |
|---|---|
| Subject | Urgent: Your Microsoft 365 Account Will Be Suspended |
| Sender | Microsoft Support <support@microsoft-security-login.com> |
| Suspicious URL | https://microsoft-security-login.com/verify |
| Target Brand | Microsoft 365 |
| Risk Rating | High |

## Red Flags Identified

1. The email uses urgent language.
2. The sender domain is not an official Microsoft domain.
3. The email uses a generic greeting.
4. The message threatens account suspension.
5. The link directs to a suspicious verification page.
6. The email attempts to impersonate Microsoft.

## Header Analysis

A full header analysis would normally review SPF, DKIM, DMARC, Return-Path, Reply-To and Received headers. Since this case study uses a safe simulated phishing email, real authentication results are not available.

## URL Analysis

The URL `https://microsoft-security-login.com/verify` is suspicious because it uses Microsoft branding but is not an official Microsoft domain. The `/verify` path suggests an attempt to make the user enter credentials.

## Indicators of Compromise

| Type | Value |
|---|---|
| Sender Email | support@microsoft-security-login.com |
| Domain | microsoft-security-login.com |
| URL | https://microsoft-security-login.com/verify |

## Impact

If a user clicked the link and entered credentials, the attacker could potentially steal Microsoft 365 login details. This could lead to account compromise, data theft and further phishing attacks.

## Recommended Actions

1. Do not click the link.
2. Report the email to the security team.
3. Block the suspicious sender and domain.
4. Warn users about Microsoft 365 impersonation phishing.
5. If credentials were entered, reset the password immediately.
6. Review account login activity.
7. Enable multi-factor authentication if not already enabled.

## Conclusion

The email is highly suspicious and likely represents a credential harvesting phishing attempt. The use of urgency, brand impersonation and a suspicious verification link makes this a high-risk phishing email.