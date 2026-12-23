# Phishing-Email-Investigation
Analysed a Visa-themed phishing email using header analysis, IOC extraction, VirusTotal and URLScan.io, with MITRE ATT&amp;CK mapping and recommended response actions.

## About the Project

This project involves the investigation of a suspicious email impersonating Visa through a World Cup 2026 prize promotion.

The investigation follows a SOC analyst workflow to examine email headers, analyse the email body, extract Indicators of Compromise (IOCs), perform threat intelligence checks, and identify relevant techniques using the MITRE ATT&CK framework.

The objective was to understand how suspicious emails can be investigated and how findings can support incident response.

## Investigation Objectives

- Examine email headers and authentication results.
- Decode and analyse the email body.
- Identify suspicious URLs and IP addresses.
- Extract and document Indicators of Compromise (IOCs).
- Check indicators using threat intelligence platforms.
- Map the observed phishing activity to MITRE ATT&CK.
- Prepare incident assessment and response recommendations.

## Tools Used

| Tool | Purpose |
|---|---|
| PowerShell | SHA256 hash calculation |
| MXToolbox | Email header analysis |
| CyberChef | Email body decoding |
| VirusTotal | IP and URL reputation checks |
| URLScan.io | Existing URL scan analysis |
| MITRE ATT&CK | Phishing technique mapping |

## Investigation Process

1. **Evidence Collection:** Collected and preserved the original `.eml` sample.
2. **Email Header Analysis:** Examined sender details, authentication results, and delivery information.
3. **Email Body Analysis:** Decoded the email content and identified suspicious elements.
4. **IOC Extraction:** Identified the sender IP, destination hostname, and suspicious URL.
5. **Threat Intelligence:** Checked the extracted indicators using VirusTotal and URLScan.io.
6. **MITRE ATT&CK Mapping:** Mapped the observed activity to the phishing technique.
7. **Incident Assessment:** Evaluated the findings and prepared response recommendations.

## Key Findings

- The email used Visa branding and advertised World Cup 2026-related prizes.
- SPF, DKIM, and DMARC authentication results were absent in the examined headers.
- The Reply-To address differed from the From address.
- The email contained a suspicious participation URL.
- VirusTotal showed one phishing detection out of 92 vendors for the destination URL.
- URLScan identified Google Cloud hosting but returned no classification for the hostname.

## MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1566 | Phishing |
| T1566.002 | Spearphishing Link |

## Repository Contents

- `Phishing_Email_Investigation_Report.pdf` – Complete investigation report.
- `Screenshots/` – Screenshots collected during the investigation.
- `README.md` – Project overview and investigation summary.

## Outcome

The investigation identified multiple indicators consistent with a phishing attempt. The findings were documented along with an incident assessment and recommended response actions.

No successful credential theft, malware execution, or account compromise was established during this investigation.

## Disclaimer

This project was conducted for educational purposes as part of cybersecurity and SOC analyst learning. The suspicious destination was not intentionally visited. Findings are based on the collected email sample and available third-party analysis results.
