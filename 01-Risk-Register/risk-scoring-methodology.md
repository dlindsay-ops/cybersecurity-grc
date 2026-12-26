# Risk Assessment Methodology - RD's Health Insurance Company

## 1. Organization Profile & Scope
- **Company:** RD's Health Insurance Company (fictional)
- **Location:** New Brunswick, Canada (serving Rothesay, Quispamsis, NB, and out-of-province policyholders)
- **Size:** 113 employees | ~47,853 policyholders
- **Primary Business:** Processing health insurance claims for critically ill patients
- **In-Scope Systems:** Claims processing servers, policyholder databases (medical, personal, and banking data), cloud document storage, and two LLM applications (*Claims Assistant* for document summarization and *Customer Support Assistant* for coverage/claim inquiries).

## 2. Assumed Current Environment
- **Implemented (Unverified):** MFA, EDR, VLAN network segmentation (`VLAN 10` workstations, `VLAN 20` claims servers, `VLAN 30` financial systems), and daily backups.
- **Known Gaps:** Backup restoration has never been tested; no formal disaster recovery plan exists; cloud configuration monitoring needs improvement; RBAC and least privilege are only partially validated.

## 3. 5×5 Scoring Matrix
**Risk Score = Likelihood × Impact** (scale of 1–25)

| Score | Rating | Definition |
|---|---|---|
| **1–4** | Low | Minor exposure; monitor during routine reviews. |
| **5–9** | Moderate | Noticeable exposure; track and schedule remediation. |
| **10–16** | High | Serious exposure; prioritize remediation within 30–90 days. |
| **17–25** | Critical | Severe exposure; immediate executive attention required. |

- **Likelihood (1–5):** `1` Rare | `2` Unlikely | `3` Possible | `4` Likely | `5` Almost Certain
- **Impact (1–5):** `1` Negligible | `2` Minor | `3` Moderate | `4` Major | `5` Severe (regulatory fines, major breach, or disruption to critically ill patients' claims)

## 4. Inherent, Residual, and Target Risk
- **Inherent Risk:** Exposure before controls are considered.
- **Current Residual Risk:** Exposure remaining with *existing, verified* controls. Because RD's current controls have not been formally tested or evidenced, conservative scores are retained until validation is complete.
- **Target Residual Risk:** Expected exposure *after* recommended treatments are implemented and verified with evidence.

## 5. Recovery Objectives
- **RTO (Recovery Time Objective):** **8 hours** — Maximum acceptable downtime for critical claims processing systems.
- **RPO (Recovery Point Objective):** **3.5 hours** — Maximum acceptable data loss measured in time.
