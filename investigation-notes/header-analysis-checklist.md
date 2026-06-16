# Email Header Analysis Checklist

When analysing a phishing email, the following header fields are important:

## From Address
Checks who the email appears to be from.

## Return-Path
Shows where bounced emails would return. This can reveal a different sender domain.

## Reply-To
Checks if replies go to a different or suspicious address.

## Received Path
Shows the servers the email travelled through.

## SPF
Checks whether the sending server is authorised to send emails for the domain.

## DKIM
Checks whether the email has a valid cryptographic signature.

## DMARC
Checks whether the domain's email authentication policy passed or failed.

## Message-ID
Can help identify the sending system or suspicious source.