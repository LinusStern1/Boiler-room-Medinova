# MediNova – Data Flows

## 1. Overview

This document describes how information moves between MediNova's systems and external services.

Some technical details are still unknown and must be confirmed.

## 2. Identified Data Flows

| ID | From | To | Information | Status |
|---|---|---|---|---|
| DF-01 | Patient | Patient portal | Booking requests and healthcare information | Known at a general level |
| DF-02 | Patient portal | Electronic patient records | Patient and booking information | Technical connection unknown |
| DF-03 | Diagnostic equipment | Electronic patient records | Diagnostic results | Exact data flow unknown |
| DF-04 | Patient portal | Payment service | Payment information related to bookings | Exact connection unknown |
| DF-05 | MediNova | 1177 | Patient-related information and referrals | Exact information flow unknown |
| DF-06 | MediNova | Försäkringskassan | Information related to healthcare administration | Exact information flow unknown |
| DF-07 | MediNova staff | Microsoft 365 | Work-related information and communication | Exact information flow unknown |
| DF-08 | External IT provider | MediNova's IT systems | IT support and administration | Access and permissions unknown |

## 3. Sensitive Information

The following information may be sensitive:

- Patient information
- Electronic patient records
- Diagnostic results
- Booking information
- Payment-related information
- Staff and internal business information

## 4. Trust Boundaries and External Dependencies

Important boundaries and dependencies include:

- Patients accessing the patient portal.
- Connections between the patient portal and internal systems.
- External payment services.
- 1177 and Försäkringskassan.
- The external IT provider.
- Connected diagnostic equipment.

The exact technical boundaries and security controls are not yet confirmed.

## 5. Unknowns and Questions

1. How does the patient portal communicate with the electronic patient records?
2. Where are patient records stored?
3. How are users authenticated and authorized?
4. Can the external IT provider access patient information?
5. How are diagnostic results transferred?
6. What information is exchanged with 1177 and Försäkringskassan?
7. How is data protected during transfer and storage?

## 6. Next Steps

- Confirm the data flows with the group.
- Add missing information when evidence becomes available.
- Update the system diagram.
- Connect relevant unknowns to the Assumptions, Evidence & Unknowns log.
