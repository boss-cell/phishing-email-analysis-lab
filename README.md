## Practical Case Study: PayPal Phishing Email

## Safety Notice

This project uses simulated phishing email samples for educational and portfolio purposes only. No real phishing emails were sent, no malicious attachments were used, and no suspicious links were opened directly. All analysis was performed safely using screenshots, email headers and reputation-checking tools.

A simulated PayPal phishing email was opened in Thunderbird inside a Windows VM. The full email source was reviewed to analyse sender details, Reply-To, Return-Path, SPF, DKIM, DMARC and the suspicious verification URL.

### Key Findings

- Sender domain was not the official PayPal domain.
- Reply-To address used Gmail.
- SPF failed.
- DKIM was missing.
- DMARC failed.
- Suspicious URL used PayPal-related verification wording.
- Risk rating was High.

### Evidence Collected

- Thunderbird email view
- Full email header/source view
- VirusTotal domain check
- URL/domain analysis notes
- IOC list
- Final phishing investigation report

## Evidence Screenshots

### Full Email Header View

![full-email-header-view.png](screenshots/full-email-header-view.png)

### VirusTotal Domain Check

![VirusTotal Domain Check](screenshots/virustotal-domain-check.png)

### URLScan or WHOIS Check

![URLScan Domain Check](screenshots/urlscan-domain-check.png)

## Project Outcome

This lab demonstrated a practical phishing email investigation workflow. A simulated PayPal phishing email was opened in Thunderbird, the full email header was reviewed, authentication results were analysed, the suspicious URL/domain was checked using safe tools, indicators of compromise were documented, and a SOC-style phishing investigation report was created.

The email was assessed as high risk because it used brand impersonation, a suspicious sender domain, Gmail Reply-To address, SPF failure, missing DKIM, DMARC failure, urgent wording and a fake verification URL.