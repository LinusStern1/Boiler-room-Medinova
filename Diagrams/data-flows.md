# MediNova – Data Flows and Security Context

## 1. Purpose

This document describes MediNova's main IT systems, data flows, external dependencies and security considerations.

It provides a system model that can be used as a foundation for threat modelling, risk assessment and security analysis.

The document also connects the system model to the Assumptions, Evidence and Unknowns (A/E/U) log.

All information is based on the available MediNova case facts. Technical details that have not been confirmed are marked as unknown and must be investigated.

## 2. System Overview

MediNova is a healthcare provider with approximately 60 employees. It operates across four regions and uses several internal systems and external services.

| Component | Purpose | Information involved |
|---|---|---|
| Patient portal | Patient access and bookings | Patient and booking information |
| Electronic patient records | Store patient records | Patient information and healthcare records |
| Diagnostic equipment | Support examinations and diagnostics | Diagnostic results |
| Microsoft 365 | Staff communication and collaboration | Internal business information |
| Payment service | Handle payments related to bookings | Payment-related information |
| 1177 | External healthcare service | Patient-related information and referrals |
| Försäkringskassan | External public authority | Healthcare administration information |
| External IT provider | IT support and administration | Access to IT systems; exact permissions unknown |

## 3. Visual Data Flow Diagram

The following diagram provides an initial overview of MediNova's systems, users and external dependencies.

```mermaid
flowchart TD
    PAT[Patient] -->|Requests and bookings| PORTAL[Patient Portal]
    PORTAL -.->|Possible information exchange| EHR[Electronic Patient Records]

    DEVICE[Diagnostic Equipment] -.->|Diagnostic results - connection unknown| EHR

    PORTAL -.->|Booking-related payment| PAY[Payment Service]

    STAFF[Staff] -->|Work information| M365[Microsoft 365]

    MED[MediNova] -.->|Information exchange - details unknown| S1177[1177]
    MED -.->|Information exchange - details unknown| FK[Försäkringskassan]

    IT[External IT Provider] -.->|Support and administration| SYSTEMS[MediNova IT Systems]

    subgraph INTERNAL[Internal MediNova Environment]
        PORTAL
        EHR
        M365
        SYSTEMS
    end

    subgraph EXTERNAL[External Users and Services]
        PAT
        DEVICE
        PAY
        S1177
        FK
        IT
    end
```

**Diagram notes:**

- Solid arrows represent general relationships supported by the case information.
- Dashed arrows represent connections or technical details that require confirmation.
- The boundaries between internal and external environments are preliminary trust boundaries.
- The exact technical architecture and direction of some information exchanges are unknown.

## 4. Identified Data Flows

| ID | From | To | Information | Status |
|---|---|---|---|---|
| DF-01 | Patient | Patient portal | Booking requests and healthcare information | General use known |
| DF-02 | Patient portal | Electronic patient records | Patient and booking information | Technical connection unknown |
| DF-03 | Diagnostic equipment | Electronic patient records | Diagnostic results | Exact data flow unknown |
| DF-04 | Patient portal | Payment service | Payment information related to bookings | Exact connection unknown |
| DF-05 | MediNova | 1177 | Patient-related information and referrals | Exact exchange unknown |
| DF-06 | MediNova | Försäkringskassan | Healthcare administration information | Exact exchange unknown |
| DF-07 | Staff | Microsoft 365 | Work-related information and communication | General use known |
| DF-08 | External IT provider | MediNova IT systems | IT support and administration | Access and permissions unknown |

## 5. Critical Data Flow 1 – Patient Login

This flow describes the expected steps in the patient login process. The actual authentication implementation has not been confirmed.

### 5.1 Login Flow Diagram

```mermaid
flowchart TD
    A[Patient] -->|1. Credentials| B[Patient Portal]
    B -->|2. Authentication request| C[Authentication Process]
    C -->|3. Token| B
    B -->|4. Login confirmation| A
```

### 5.2 Flow Description

1. The patient enters login credentials in the patient portal.
2. The credentials are sent for authentication.
3. An authentication token is issued if authentication succeeds.
4. The patient receives a login confirmation.

The exact authentication method, token handling and technical components are unknown.

### 5.3 Security Considerations

- **Spoofing:** Could someone pretend to be another patient?
- **Information Disclosure:** Could login credentials or tokens be exposed?
- **Tampering:** Could authentication requests be manipulated?
- **Elevation of Privilege:** Could someone gain unauthorized access?

### 5.4 A/E/U Connection

| Type | ID | Description |
|---|---|---|
| Evidence | E-001 | MediNova has a patient portal. |
| Assumption | A-001 | The patient portal uses an authentication process involving credentials and a token. |
| Unknown | U-001 | How are credentials verified and tokens protected? |

## 6. Critical Data Flow 2 – Access to Laboratory Results

This flow describes the expected process when a patient requests and views laboratory results.

The exact technical connection between the patient portal and electronic patient records has not been confirmed.

### 6.1 Laboratory Results Flow Diagram

```mermaid
flowchart TD
    A[Patient] -->|1. Request| B[Patient Portal]
    B -->|2. Access request| C[Authorization Check]
    C -->|3. Approved request| D[Retrieval]
    D -->|4. Retrieve result| E[Electronic Patient Records]
    E -->|5. Laboratory results| B
    B -->|6. Display| A
```

### 6.2 Flow Description

1. The patient requests access to laboratory results.
2. The system checks whether the patient is authorized to access the information.
3. If access is approved, the result is retrieved.
4. The electronic patient records provide the requested information.
5. The laboratory result is returned to the patient portal.
6. The result is displayed to the patient.

The exact authorization process, integration and retrieval mechanism remain unknown.

### 6.3 Security Considerations

- **Spoofing:** Could someone pretend to be an authorized patient?
- **Tampering:** Could laboratory results be changed without authorization?
- **Information Disclosure:** Could another patient view sensitive laboratory results?
- **Repudiation:** Can access to patient records be traced?
- **Denial of Service:** Could patients be prevented from accessing important results?
- **Elevation of Privilege:** Could a user access records beyond their permissions?

### 6.4 A/E/U Connection

| Type | ID | Description |
|---|---|---|
| Evidence | E-002 | MediNova uses electronic patient records. |
| Evidence | E-003 | MediNova has a patient portal. |
| Assumption | A-002 | Patients may access laboratory results through the patient portal. |
| Unknown | U-002 | How is authorization performed before laboratory results are displayed? |
| Unknown | U-003 | How does the patient portal communicate with the patient record system? |

## 7. Security Considerations

The main security objectives are confidentiality, integrity and availability.

### 7.1 Confidentiality

Patient information and laboratory results must only be accessible to authorized people.

### 7.2 Integrity

Patient records, bookings and diagnostic results must not be changed without authorization.

### 7.3 Availability

Important healthcare systems must be available when needed by patients and staff.

### 7.4 Authentication and Authorization

Users must be correctly identified and only receive access appropriate to their responsibilities.

### 7.5 Logging and Monitoring

Important access and changes should be traceable. The actual logging and monitoring controls are unknown.

### 7.6 External Dependencies

External providers and services may introduce additional security risks and dependencies.

## 8. Trust Boundaries and External Dependencies

A trust boundary separates systems, users or environments with different levels of trust.

Important trust boundaries in the MediNova environment include:

1. **Patient boundary:** Between patients and the patient portal.
2. **Internal system boundary:** Between the patient portal and electronic patient records.
3. **Diagnostic equipment boundary:** Between connected equipment and internal IT systems.
4. **Payment boundary:** Between MediNova and the external payment service.
5. **External service boundary:** Between MediNova and 1177 and Försäkringskassan.
6. **IT provider boundary:** Between MediNova and the external IT provider.
7. **Cloud service boundary:** Between MediNova staff and Microsoft 365.

The exact technical boundaries, authentication mechanisms and security controls must be confirmed.

## 9. A/E/U – Assumptions, Evidence and Unknowns

A/E/U helps the group distinguish established facts from assumptions and missing information.

### 9.1 Evidence

| ID | Evidence | Related component |
|---|---|---|
| E-001 | MediNova has a patient portal. | Patient portal |
| E-002 | MediNova uses electronic patient records. | Patient records |
| E-003 | MediNova uses connected diagnostic equipment. | Diagnostic equipment |
| E-004 | MediNova uses Microsoft 365. | Microsoft 365 |
| E-005 | MediNova has an external IT provider. | IT provider |
| E-006 | MediNova is listed on 1177 and receives referrals. | 1177 |
| E-007 | MediNova is connected to Försäkringskassan. | Försäkringskassan |
| E-008 | MediNova operates in four regions. | Organization |

### 9.2 Assumptions

| ID | Assumption | Related component | Verification needed |
|---|---|---|---|
| A-001 | Patient login uses credentials and an authentication token. | Patient portal | Confirm authentication method |
| A-002 | Patients may access laboratory results through the patient portal. | Portal and records | Confirm the functionality |
| A-003 | Patient portal information may be transferred to electronic patient records. | Portal and records | Confirm integration |
| A-004 | Diagnostic results may be transferred to electronic patient records. | Diagnostic equipment | Confirm data flow |
| A-005 | The external IT provider may have administrative access. | IT provider | Confirm permissions |

### 9.3 Unknowns

| ID | Unknown | Related component | Next step |
|---|---|---|---|
| U-001 | How are patients authenticated? | Patient portal | Investigate login process |
| U-002 | How is authorization handled for laboratory results? | Patient records | Investigate access control |
| U-003 | How does the portal communicate with patient records? | Portal and records | Confirm technical integration |
| U-004 | Where are patient records stored? | Patient records | Confirm hosting and storage |
| U-005 | How are diagnostic results transferred? | Diagnostic equipment | Confirm technical integration |
| U-006 | What access does the IT provider have? | IT provider | Investigate permissions |
| U-007 | What information is exchanged with 1177? | 1177 | Confirm information exchange |
| U-008 | What information is exchanged with Försäkringskassan? | Försäkringskassan | Confirm information exchange |
| U-009 | How are data transfers protected? | All relevant systems | Investigate encryption and controls |
| U-010 | How are access and changes logged? | Patient records | Investigate logging and monitoring |

**Important:** These entries should also be reviewed and maintained in the group's central A/E/U log. Do not treat assumptions as verified evidence.

## 10. Connection to STRIDE Threat Modelling

The system model and the two critical data flows provide a foundation for STRIDE analysis.

| STRIDE category | Main security question |
|---|---|
| Spoofing | Could someone pretend to be another user? |
| Tampering | Could data or requests be changed without authorization? |
| Repudiation | Could an action be denied because reliable evidence is missing? |
| Information Disclosure | Could sensitive patient information be exposed? |
| Denial of Service | Could legitimate users be prevented from using a service? |
| Elevation of Privilege | Could someone gain more access than they should have? |

Threat records should include:

- Unique threat ID.
- Related component or data flow.
- STRIDE category and justification.
- Specific threat scenario.
- Attack path or prerequisites.
- Potential consequences.
- Suggested security control.
- Related assumptions and unknowns.

At least three threats should later be prioritized and peer reviewed by the group.

## 11. Connection to Risk Assessment

The identified threats can be developed into risks using the course risk scoring model.

**Risk score = Likelihood × Impact**

Both dimensions are scored from 1 to 5.

| Score | Priority |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

Each risk should include:

- Risk description.
- Related threat.
- Likelihood and justification.
- Impact and justification.
- Risk owner.
- Proposed treatment.
- Assumptions and missing information.
- Preliminary residual risk.

Risk scores are used for prioritization and should not be treated as objective measurements.

## 12. AI Use and Verification

AI may be used to suggest:

- Potential threats.
- Attack paths.
- Security controls.
- Regulatory questions.

All AI suggestions must be verified against:

1. The MediNova system model.
2. Established case facts.
3. Reliable and official sources when relevant.

Accepted, rejected and revised AI suggestions must be documented in the group's AI-use log.

**AI suggestions are not evidence and must not be treated as verified analysis.**

## 13. Next Steps

1. Review the system model with the group.
2. Confirm at least two critical data flows.
3. Identify where identity, information and trust change.
4. Confirm and document trust boundaries.
5. Update the central A/E/U log.
6. Select a manageable scope for STRIDE analysis.
7. Develop at least three traceable threat scenarios.
8. Conduct peer review.
9. Connect prioritized threats to Risk Register v1.
10. Update the Living Document with links to relevant artefacts.

## 14. Document Status

This document is an initial system and data-flow model for MediNova.

General system information is based on the provided case facts. Some technical connections, authentication methods, access permissions and security controls remain unknown.

The document must be reviewed and updated as the group gathers new evidence.

The purpose is to create a traceable foundation for threat modelling, risk assessment and further security analysis.
