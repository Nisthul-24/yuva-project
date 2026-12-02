# CITIZEN SERVICE SECURITY RISK & COMPLIANCE

## Project Description
This repository contains a comprehensive academic Governance, Risk, and Compliance (GRC) assessment for the fictional **Thiruvananthapuram State Citizen-Services Mission (TSCSM)**. The project evaluates TSCSM's cybersecurity posture, information assets, third-party vendor risks, and regulatory compliance exposure based on a clearly labelled hypothetical baseline.

> **Disclaimer:** TSCSM is a fictional organization. This is an academic GRC assessment and not a formal legal opinion, independent audit, or ISO certification assessment. All financial figures are indicative estimates only, not formal vendor quotations.

## Assignment Objectives
1. Establish a formal **Information Asset Register** (22 assets) with 4-tier data classification.
2. Conduct a structured **Cybersecurity Risk Assessment** (20 risks) with 5x5 Inherent and Residual Risk Heat Maps and an indicative treatment budget in INR.
3. Perform an indicative **Compliance Gap Analysis** against **ISO/IEC 27001:2022** (32 Annex A controls), **DPDP Act, 2023 & Rules, 2025**, and **CERT-In Directions (28 April 2022)**.
4. Develop three concise **Security Policies** (<3 pages each), a **Vendor Risk Assessment Questionnaire** (25 questions), and a **Staff Security Awareness & Phishing Simulation Plan** (5 authorized scenarios).
5. Deliver a **12-Month Compliance Roadmap**, **Board-Level Executive Summary**, and **Comprehensive GRC Assessment Report**.

## Compliance Frameworks Covered
- **Digital Personal Data Protection (DPDP) Act, 2023 & DPDP Rules, 2025** (Phased enforcement: Phase I Nov 2025, Phase II Nov 2026, Phase III May 13, 2027).
- **CERT-In Cybersecurity Directions (28 April 2022)** under Section 70B(6) of the IT Act, 2000 (6-hour incident reporting, 180-day Indian log retention, NIC/NPL NTP sync, PoC).
- **ISO/IEC 27001:2022** (Annex A Organizational, People, Physical, and Technological controls).

## Summary of Risk Assessment
- **Total Assets Identified:** 22 (9 Restricted, 8 Confidential, 4 Internal, 1 Public)
- **Total Risks Assessed:** 20 (Inherent: 6 Critical, 11 High, 3 Moderate, 0 Low | Projected Residual: 0 Critical, 0 High, 16 Moderate, 4 Low)
- **Top 3 Priority Risks:**
  1. `RSK-001` (Score 25 - Critical): Unauthorized access to citizen identity & application databases.
  2. `RSK-002` (Score 20 - Critical): Phishing and credential theft targeting mission staff.
  3. `RSK-003` (Score 20 - Critical): Weak administrative authentication on the Admin Portal.
- **Indicative Year 1 Budget:** ₹32,30,000 (Implementation) + ₹22,00,000 (Annual Operating) — *indicative estimates only*.

## Folder Structure & Deliverables
```text
├── README.md
├── 01_Reports/
│   ├── Citizen_Service_GRC_Assessment_Report.docx
│   └── Board_Level_Executive_Summary.docx
├── 02_Workbooks/
│   ├── Information_Asset_Register.xlsx
│   ├── Cybersecurity_Risk_Register_and_Heatmap.xlsx
│   ├── ISO27001_DPDP_CERTIn_Gap_Analysis.xlsx
│   └── 12_Month_Compliance_Roadmap.xlsx
├── 03_Policies/
│   ├── Information_Access_Control_Policy.docx
│   ├── Cybersecurity_Incident_Response_Policy.docx
│   └── Data_Retention_and_Disposal_Policy.docx
├── 04_Supporting_Documents/
│   ├── Vendor_Risk_Assessment_Questionnaire.docx
│   └── Staff_Security_Awareness_Plan.docx
└── 05_Diagrams/
    ├── Diagram_1_GRC_Lifecycle.png
    ├── Diagram_2_Asset_Classification.png
    ├── Diagram_3_Risk_Management_Workflow.png
    ├── Diagram_4_Compliance_Mapping.png
    └── Diagram_5_12Month_Roadmap.png
```
