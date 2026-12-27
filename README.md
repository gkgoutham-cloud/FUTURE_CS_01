# FUTURE_CS_01 – Website Vulnerability Assessment

## Project Overview
This project was completed as part of the Future Interns Cybersecurity Internship (Task 1).

The objective was to conduct a passive security assessment of a WordPress.com website and identify observable security configurations, potential weaknesses and areas for improvement.

## Target Website
- **Website:** Thrifteria
- **URL:** https://thrifteriablog.wordpress.com/
- **Platform:** WordPress.com
- **Assessment Type:** Passive Website Security Assessment

## Assessment Activities
- HTTP security header inspection
- HTTPS and TLS certificate review
- Browser cookie security attribute inspection
- HTML source code review
- robots.txt inspection
- XML sitemap review
- Public technology information analysis

## Tools Used
- Microsoft Edge
- Microsoft Edge Developer Tools

## Key Observations
- HTTPS and HSTS were observed.
- TLS 1.3 was used for the inspected connection.
- Several recommended security headers were not observed in the inspected homepage response.
- WordPress platform information was publicly identifiable.
- Cookie security attributes were reviewed.

No directly exploitable vulnerability was established within the limited passive assessment scope.

## Repository Contents
- `Vulnerability_Assessment_Report.pdf` – Final assessment report.
- `Evidence/` – Sanitised screenshots supporting the assessment.

## Disclaimer
This assessment was performed for educational purposes on a website owned or controlled by the project author. Testing was limited to passive observation. No exploitation or unauthorised access attempts were performed.
