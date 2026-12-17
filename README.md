# Automated Cyber Lab & Security Configuration Auditor

A modular Python CLI tool designed to streamline local security lab validation, service availability checks, and automated vulnerability assessment reporting.

## Overview

Setting up local testing environments and documenting baseline security misconfigurations can be repetitive. This project automates the initial reconnaissance and defensive configuration auditing workflow for local lab targets (such as Docker containers or VMs) and outputs structured Markdown reports.

### Key Features
- **Service Availability Check:** Verifies target host and port reachability via raw TCP sockets before initiating scans.
- **HTTP Security Header Auditing:** Inspects web application responses for critical defensive headers (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy`).
- **Automated Reporting:** Generates timestamped Markdown audit reports (`lab_audit_report.md`) complete with findings and remediation guidance.

## Project Structure

```text
Automated-Lab/
├── auditor.py           # Main script for port checks, header audits, and report generation
├── requirements.txt     # Python dependencies
├── .gitignore           # Ignored files and temporary reports
└── README.md            # Project documentation
```

## Prerequisites

- Python 3.8 or higher
- A running local lab target (e.g., DVWA, OWASP Juice Shop, or a local web server)

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd automated-cyber-lab-auditor
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Update the `TARGET_HOST` and `TARGET_PORT` variables in `auditor.py` to match your local lab environment (defaults to `127.0.0.1:8080`).
2. Run the script:
   ```bash
   python auditor.py
   ```
3. Review the generated `lab_audit_report.md` file in the project directory for a summary of missing security headers and remediation steps.

## Roadmap

- [ ] **Container Orchestration:** Integrate the Python `docker` SDK to automatically spin up and tear down lab containers before and after audits.
- [ ] **Nmap XML/JSON Parser:** Parse service discovery results (`-sV`) and append open port details to the audit report.
- [ ] **DOCX/PDF Export:** Add support for exporting executive-ready VAPT reports using `python-docx`.

## Disclaimer

This tool is built strictly for educational purposes and authorized defensive auditing within isolated, local lab environments.
