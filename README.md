# Phishing Analysis & Defense Guide

This repository serves as a comprehensive resource for identifying, analyzing, and defending against phishing attacks. It outlines the full lifecycle of a phishing incident, from initial triage to documentation and proactive defense strategies.

## Table of Contents

  - [Phishing Overview](#phishing-overview)
  - [Attack Types](#attack-types)
  - [Attack Techniques](#attack-techniques)
  - [Analysis Methodology](#analysis-methodology)
  - [Defense Strategies](#defense-strategies)
  - [Documentation & Reporting](#documentation--reporting)

-----

## Phishing Overview

Phishing is the act of attempting to steal sensitive information using social engineering techniques through various communication channels.

**Attackers leverage:**

  - Authority
  - Trust
  - Urgency
  - Intimidation
  - Familiarity
  - Scarcity

**Common Purposes:**

  - Impersonating legitimate organizations or individuals.
  - Stealing sensitive information (passwords, credit card details, etc.).
  - Delivering and installing malware.

## Attack Types

  - Credential harvesting
  - Malware Delivery
  - Spear Phishing
  - Whaling
  - CEO Fraud (Business Email Compromise)
  - Smishing, Vishing, Quishing
  - Information gathering
  - Spam

## Attack Techniques

  - **Spoofing (Impersonation):** Domain and email address spoofing.
  - **Attachment:** Malicious docs, PDFs.
  - **Encoding:** Obfuscating JS, HTML, URL encoding, and Base64 to evade detection.
  - **URL Manipulation:** URL shortening, homographs, typosquatting, subdomain spoofing.
  - **Abuse of Legitimate Service:** Using trusted services to send malware.

-----

## Analysis Methodology

1.  **Initial Triage:** Assess and prioritize the email based on the subject and recipient (To:).
2.  **Header Examination:** Check true origin (SPF, DKIM, DMARC), investigate IPs, and track MTAs.
      - *Tools:* `whois`, `dig`, `nslookup`, `mxtoolbox`, [mha.azurewebsites.net](http://mha.azurewebsites.net).
3.  **Content Examination:** Look for social engineering flags, format, and language. Inspect `content-type` and `content-transfer-encoding`. Use `CyberChef` to decode content.
4.  **URL and Web Examination:** Inspect domains/TLDs. Extract URLs from source (using \`\<a\>\` tags).

<!-- end list -->

  - *Tools:* `CyberChef`, `PhishTank`, `VirusTotal`, `urlscan.io`, `URL2PING`, `wannabrowser`. Verify via Google Safe Browsing.

<!-- end list -->

5.  **Attachment Examination:** Analyze in a secure sandbox. Check hash reputations on `VirusTotal` and `Cisco Talos`. Inspect for macros or embedded files (e.g., using `DidierStevenSuite/oledump.py`).
      - *Automated Tool:* `PhishTool` can analyze headers and attachments in one click.
6.  **Dynamic Analysis:** Use sandboxes (e.g., `anyrun`, `joesandbox`, `hybrid analysis`) to monitor behavior, processes, and scripts in a secure environment.
7.  **Defense Measures:** Take reactive/proactive action and communicate with stakeholders.
8.  **Documentation and Reporting:** Document the process, findings, and actions, then close the ticket.

-----

## Defense Strategies

### Reactive Defense

  - **Containment:** Assess scope, quarantine emails, block sender IDs or domains.
  - **Eradication:** Remove malicious files/emails, force credential resets.
  - **Recovery:** Restore systems.
  - **Communication:** Notify affected users and stakeholders.
  - **User Education:** Train end-users to recognize threats.

### Proactive Defense

  - **Email Authentication:** Enforce SPF, DKIM, and DMARC.
  - **Email Filtering:** Mark external emails, use security appliances.
  - **URL Scanning:** Block recently registered domains, implement real-time URL inspection.
  - **Attachment Filtering:** Sandboxing and blocking risky file extensions.
  - **User Training:** Consistent security awareness training.

-----

## Documentation & Reporting

Every investigation should document the following:

  - **Metadata:** Date, Subject, To, From, Reply-to, Return-path, Sender-IP, Host, Message-ID.
  - **Artifacts:** Extracted URLs and Attachment details (name, hashes).
  - **Analysis:** Detailed breakdown of Sender, URL, and Attachment investigation.
  - **Verdict:** Final conclusion reached.
  - **Defense Action:** Actions taken to resolve the incident and preventive measures implemented.
