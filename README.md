
# NetworkWalks – Week 4 Black Box Security Assessment

## Project Overview
An educational black-box security assessment of Mediroza General Hospital, documenting reconnaissance, PDF security review, information disclosure findings, and remediation recommendations.

## Project Milestones

### M1 – Initial Reconnaissance
- Reviewed HTTP headers, robots.txt and sitemap.
- Documented publicly visible directory listing.
- Recorded application and server observations.

### M2 – PDF Security Assessment
- Reviewed three password-protected PDF reports.
- Confirmed all three opened successfully using their respective passwords.
- Documented security recommendations.

### M3 – Deep Reconnaissance
- Identified sensitive PDF metadata.
- Documented public directory listing exposing a database backup filename.
- Recorded backup file integrity verification.

### M4 – Final Assessment Report
- Consolidated findings.
- Documented potential impacts.
- Provided remediation recommendations.

## Screenshots

Assessment screenshots are included in this repository as supporting evidence.

## Recommendations
1. Disable public directory listing.
2. Store backups outside public web directories.
3. Remove sensitive metadata from documents.
4. Use strong, unique document passwords.
5. Apply appropriate access controls.

## Tools Used
- Kali Linux
- theHarvester
- ExifTool
- QPDF
- Linux utilities

## Evidence Handling
Patient records, passwords, employee information, shareholder details and confidential database contents are excluded.

## Disclaimer
Educational security assessment documentation. Findings are based on the evidence collected during the assessment.

## Screenshots

### M1 – Reconnaissance
![Reconnaissance and theHarvester](Screenshot_2026-12-05_23-12-31%20(copy%201).png)

### M3 – Metadata Analysis
![ExifTool Metadata Analysis](Screenshot%202026-12-07%20124807.png)
