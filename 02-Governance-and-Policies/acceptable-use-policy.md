# Acceptable Use Policy (AUP)

| Field | Value |
|---|---|
| **Document ID** | `POL-AUP-001` |
| **Title** | Acceptable Use Policy |
| **Version** | `1.0` |
| **Effective Date** | 01 Jan 2027 |
| **Next Review Date** | 01 Jan 2028 |
| **Policy Owner** | Information Security Team |
| **Approved By** | Executive Management / Privacy Officer |
| **Framework Alignment** | ISO/IEC 27001:2022 (`A.5.1`, `A.5.10`, `A.5.15`, `A.7.9`), NIST CSF 2.0 (`GV.PO`, `PR.AA`, `PR.DS`) |

## 1. Purpose
This policy defines the acceptable and prohibited use of RD's Health Insurance Company IT systems, networks, and data assets. It exists to protect policyholder medical records, personal identifying information (PII), and banking data from unauthorized access, data loss, and malware/ransomware (`R001`, `R002`).

## 2. Scope
This policy applies to all **113 employees**, contractors, and temporary staff, and covers all company-owned workstations, servers, cloud storage environments, network segments (`VLAN 10`, `VLAN 20`, `VLAN 30`), email, and removable media.

## 3. Roles & Responsibilities
- **All Employees:** Comply with this policy, protect assigned credentials, and report suspected violations or data exposures immediately.
- **IT Security Team:** Monitor compliance, enforce network/access controls, manage encrypted removable media requests, and investigate policy violations.
- **Department Managers & Privacy Officer:** Validate departmental access boundaries and review reported exceptions or disciplinary matters.

## 4. Acceptable Use
- Company systems, email, and cloud storage must be used strictly for authorized business purposes related to health insurance operations and claims processing.
- Sensitive medical, personal, and financial data must remain within approved company systems and designated network segments (`VLAN 20` for claims, `VLAN 30` for financial systems).
- When physical data transfer is strictly required for business operations, employees must request an **encrypted, company-issued USB drive** from the IT Department.

## 5. Prohibited Activities
- **Personal Email & Unapproved Web Services:** Accessing personal email accounts from company workstations is strictly prohibited to reduce phishing and malware/ransomware risk (`R001`).
- **Personal Devices & Removable Media:** Transferring, copying, storing, or photographing company or policyholder data on personal devices—including personal USB drives, smartphones, tablets, and smartwatches—is prohibited.
- **Unauthorized Cross-Department Access:** Employees must not access or attempt to access systems, folders, or records belonging to other departments outside their authorized role (e.g., general claims or support staff accessing `VLAN 30` banking/financial records without authorization).
- **Unapproved Cloud Sharing:** Uploading medical or policyholder records to public or misconfigured cloud storage locations is strictly prohibited (`R002`).

## 6. Monitoring & Enforcement
- Compliance is monitored via Endpoint Detection and Response (EDR), logging, firewall/VLAN access controls, and Data Loss Prevention (DLP) alerts (e.g., Microsoft Purview).
- **Violations:** Failure to comply with this policy will result in **immediate access restriction**, **mandatory security retraining**, and formal **disciplinary action** up to and including termination, depending on severity.

## 7. Exceptions Process
- **Personal USB drives are never approved under exception.** Only encrypted, IT-issued USB drives may be authorized for documented business needs.
- Any other temporary exception must be submitted in writing to the IT Security Team and approved by both the Risk Owner and Privacy Officer, with a defined expiration date.

## 8. Policy Review
This policy is reviewed **annually** by the Information Security Team, or following any major security incident, system change, or regulatory update.
