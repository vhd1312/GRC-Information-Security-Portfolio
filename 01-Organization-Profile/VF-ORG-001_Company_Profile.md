# Vial Financial Technologies

*Trust in every transaction.*

# Organization Profile

## Document Control

| Attribute | Details |
|---|---|
| Document ID | VF-ORG-001 |
| Version | 0.2 |
| Classification | Internal (Simulated) |
| Status | Draft |
| Prepared By | GRC Analyst |
| Document Owner | Security & GRC Department |
| Approved By | Pending Approval |

### Revision History

| Version | Description | Author |
|---|---|---|
| 0.1 | Initial organization profile and business operations | GRC Analyst |
| 0.2 | Organizational hierarchy, responsibilities and business process inventory | GRC Analyst |

---

## 1. Purpose

This document establishes an overview of Vial Financial Technologies, including its business operations, organizational structure, technology environment, information assets and security objectives.

It serves as a foundational reference for the establishment, implementation, maintenance and continual improvement of the organization's Information Security Management System (ISMS).

## 2. Organization Overview

Vial Financial Technologies is a mid-sized financial technology organization specializing in electronic payment processing solutions for businesses across the United States.

The organization enables merchants to securely accept, process and manage electronic payments through its integrated payment processing platform.

| Attribute | Details |
|---|---|
| Organization Name | Vial Financial Technologies |
| Industry | Financial Technology (FinTech) |
| Established | 2019 |
| Headquarters | Milwaukee, Wisconsin, USA |
| Employees | 250 |
| Merchant Clients | Approximately 500 |
| Annual Revenue | $25 million |
| Operating Hours | 24×7×365 |
| Primary Data Center | Chicago, Illinois |
| Disaster Recovery Site | Dallas, Texas |
| Cloud Service Provider | Amazon Web Services (AWS) |
| Infrastructure Model | Hybrid |
| Working Model | Hybrid |
| Geographic Market | United States |

## 3. Business Services

| Service | Description |
|---|---|
| Payment Processing | Processing credit and debit card transactions on behalf of merchants. |
| Payment Gateway | Providing a secure interface for accepting electronic payments. |
| Fraud Detection | Monitoring transactions to identify potentially fraudulent activities. |
| Recurring Payments | Supporting subscription-based and automated billing services. |
| Payment Tokenization | Replacing sensitive payment card numbers with tokens to reduce data exposure. |
| Reconciliation and Reporting | Providing transaction, refund and settlement reporting. |
| Merchant Onboarding | Facilitating merchant registration, verification and platform integration. |

## 4. Payment Processing Lifecycle

Vial Financial operates as an intermediary between merchants and financial institutions within the electronic payment ecosystem.

### 4.1 Payment Authorization Flow

```mermaid
flowchart TD
    A[Cardholder] <--> B[Merchant]
    B <--> C[Vial Financial]
    C <--> D[Acquiring Bank]
    D <--> E[Card Network]
    E <--> F[Issuing Bank]
    style C fill:#193c50,color:#ffffff
```

Payment authorization requests are transmitted through the relevant payment intermediaries to the issuing bank.

The authorization response is returned to the merchant through the payment ecosystem.

Clearing and settlement activities are performed separately following applicable payment network and banking arrangements.

## 5. Information Security and Compliance Objectives

Vial Financial aims to protect the confidentiality, integrity and availability of its information assets and business services.

The organization's information security objectives include:

- Establishing an ISMS aligned with ISO/IEC 27001:2022.
- Achieving ISO/IEC 27001 certification within 12 months.
- Assessing cybersecurity capabilities using NIST CSF 2.0.
- Establishing a formal information security risk management process.
- Developing a comprehensive third-party risk management program.
- Identifying applicable PCI DSS v4.0.1 requirements.
- Establishing internal auditing and continual improvement processes.

## 6. Organizational Structure

### 6.1 Organizational Hierarchy

```mermaid
flowchart TD
    CEO[Chief Executive Officer]
    CEO --> CTO[Chief Technology Officer]
    CEO --> COO[Chief Operating Officer]
    CEO --> CFO[Chief Financial Officer]
    CEO --> CISO[Chief Information Security Officer]

    CTO --> ENG[Engineering]
    CTO --> IT[IT Operations]
    CTO --> NET[Network and Cloud Security]

    COO --> PAY[Payment Operations]
    COO --> CS[Customer Success and Sales]
    COO --> HR[Human Resources]

    CFO --> FIN[Finance and Accounting]
    CFO --> LEG[Legal and Procurement]

    CISO --> SOC[Security Operations]
    CISO --> GRC[Risk and Compliance]
    GRC --> GM[GRC Manager]
    GM --> GA[GRC Analyst]

    BOARD[Board of Directors]
    BOARD --> CEO
    BOARD --> AC[Audit Committee]
    AC --> IA[Internal Audit]

    style GA fill:#d9eee5,color:#215d49
    style CEO fill:#193c50,color:#ffffff
```

### 6.2 Departmental Responsibilities

| Department | Employees | Responsibilities |
|---|---:|---|
| Executive Management | 5 | Business strategy and governance |
| Engineering | 65 | Application development and testing |
| IT Operations | 30 | Infrastructure and endpoint management |
| Network and Cloud Security | 15 | Network and cloud security controls |
| Security Operations | 10 | Security monitoring and incident response |
| Risk and Compliance | 8 | ISMS, risk management, compliance and TPRM |
| Payment Operations | 50 | Payment processing and fraud monitoring |
| Customer Success and Sales | 30 | Merchant onboarding and customer support |
| Human Resources | 10 | Employee lifecycle management |
| Finance | 12 | Financial management and reconciliation |
| Legal and Procurement | 12 | Contracts, vendor management and legal obligations |
| Internal Audit | 3 | Independent assurance and auditing |
| **Total** | **250** | |

### 6.3 Information Security Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Board of Directors | Strategic oversight and corporate governance |
| Audit Committee | Oversight of independent assurance activities |
| CEO | Executive oversight and strategic direction |
| CTO | Technology strategy and infrastructure management |
| COO | Business operations and service delivery |
| CFO | Financial governance and resource management |
| CISO | Information security strategy and ISMS oversight |
| GRC Manager | Coordination of risk and compliance activities |
| GRC Analyst | Risk assessments, documentation, control assessments and compliance monitoring |
| Department Managers | Management of assigned business processes, assets, risks and controls |
| Internal Audit | Independent assessment of governance, risk management and controls |

### 6.4 Ownership and Accountability

| Role | Accountability |
|---|---|
| Business Process Owner | Successful operation of an assigned business process |
| Asset Owner | Appropriate management and protection of an information asset |
| Risk Owner | Management and treatment of an assigned risk |
| Control Owner | Implementation and maintenance of an assigned security control |
| Control Operator | Execution of day-to-day control activities |
| Internal Auditor | Independent evaluation of requirements, controls and evidence |

## 7. Technology Infrastructure

*Pending development.*

## 8. Business Process Inventory

| Process ID | Business Process | Process Owner |
|---|---|---|
| BP-001 | Payment Transaction Processing | Payment Operations Manager |
| BP-002 | Merchant Onboarding | Customer Success Manager |
| BP-003 | Fraud Detection and Monitoring | Payment Operations Manager |
| BP-004 | Settlement and Reconciliation | Finance Manager |
| BP-005 | Application Development and Deployment | Engineering Manager |
| BP-006 | IT Infrastructure Management | IT Operations Manager |
| BP-007 | Security Incident Management | SOC Manager |
| BP-008 | Employee Lifecycle Management | HR Manager |
| BP-009 | Vendor Onboarding and Procurement | Procurement Manager |
| BP-010 | Backup and Disaster Recovery | IT Operations Manager |
| BP-011 | Network Security and Change Management | Network Security Manager |
| BP-012 | Information Security Governance | CISO |

Business process criticality, supporting assets, third-party dependencies and associated information security risks will be evaluated during subsequent assessment activities.

## 9. Information Assets and Data Flows

*Pending development.*

## 10. Third-Party Dependencies

*Pending development.*

## 11. Current Information Security Posture

*Pending development.*

---

## Framework References

| Reference | Relevance |
|---|---|
| ISO/IEC 27001:2022 – Clause 4.1 | Understanding the organization and its context |
| ISO/IEC 27001:2022 – Clause 4.2 | Understanding the needs and expectations of interested parties |
| ISO/IEC 27001:2022 – Clause 4.3 | Determining the scope of the ISMS |
| ISO/IEC 27001:2022 – Clause 5.3 | Organizational roles, responsibilities and authorities |
| ISO/IEC 27001:2022 – Annex A.5.2 | Information security roles and responsibilities |
| ISO/IEC 27001:2022 – Annex A.5.3 | Segregation of duties |
| NIST CSF 2.0 – GV.OC | Organizational Context |
| NIST CSF 2.0 – GV.RR | Roles, Responsibilities and Authorities |

This document provides supporting information for subsequent ISMS implementation activities. It does not independently establish conformity with the referenced requirements.

---

## Disclaimer

Vial Financial Technologies is a fictional organization created for educational and professional portfolio development purposes. All organizational details, business operations, documentation and supporting evidence are simulated.

