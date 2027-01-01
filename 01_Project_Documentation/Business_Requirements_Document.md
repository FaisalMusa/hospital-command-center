
# BUSINESS REQUIREMENTS DOCUMENT (BRD)

## 1. Project Information

**Project:** Hospital Command Center  
**System:** Hospital Operations & Financial Intelligence Platform  
**Hospital:** Capital Crest Specialist Hospital  
**Location:** Gwarinpa, Abuja, FCT, Nigeria  
**Simulation Period:** 1 January – 31 December 2025  
**Currency:** Nigerian Naira (NGN)  
**Data Classification:** Entirely synthetic  
**Target Encounter Volume:** 20,000  

## 2. Project Background

Capital Crest Specialist Hospital is a fictional medium-sized private multispecialty hospital in Abuja.

The hospital requires an integrated management intelligence system to improve operational visibility, financial accountability, resource utilisation and management decision-making.

The Hospital Command Center will simulate the hospital's operational and financial information environment and transform its records into actionable management intelligence.

## 3. Project Objectives

1. Monitor hospital operational performance.
2. Identify potential revenue leakage and billing exceptions.
3. Monitor collections, receivables and HMO claims.
4. Evaluate outpatient waiting times.
5. Monitor laboratory turnaround times.
6. Track pharmacy inventory and stock availability.
7. Monitor bed occupancy and resource utilisation.
8. Provide management with reliable, evidence-based performance indicators.

## 4. Scope

### Included

- Patient registration and identification.
- Patient encounters and consultations.
- Emergency and inpatient activities.
- Department and staff management.
- Service orders and service execution.
- Laboratory and radiology workflows.
- Tariffs and billing.
- Invoices and invoice lines.
- Payments and payment allocations.
- HMO policies, authorisations and claims.
- Pharmacy and medication dispensing.
- Inventory and procurement.
- Bed assignments and occupancy.
- Department performance targets.
- Management dashboards and reports.

### Excluded

- Real patient records or identifiable patient information.
- Live hospital integrations.
- Actual financial transactions.
- Clinical diagnosis or treatment recommendations.
- Production deployment or claims of real-world hospital validation.

## 5. Key Stakeholders

| Stakeholder | Primary Interest |
|---|---|
| Chief Medical Director | Overall hospital performance |
| Hospital Administrator | Operational efficiency and resources |
| Finance Director | Revenue, collections and receivables |
| HMO/Claims Manager | Claims and reimbursement |
| OPD Manager | Patient waiting time |
| Laboratory Manager | Laboratory turnaround time |
| Pharmacy Manager | Inventory and dispensing |
| Procurement Manager | Purchasing and stock availability |

## 6. Core Business Problems

1. Completed billable services may not have corresponding invoice lines.
2. Payments and invoices may be incorrectly allocated or unreconciled.
3. HMO claims may be denied, underpaid or remain outstanding.
4. Patients may experience excessive outpatient waiting times.
5. Laboratory results may be delayed.
6. Pharmacy stockouts may affect service delivery.
7. Hospital resources may be underutilised or poorly monitored.

These are potential exceptions to investigate, not automatic evidence of fraud or financial loss.

## 7. Core Performance Indicators

### Financial
- Gross billed charges.
- Net billed revenue.
- Cash collected.
- Outstanding receivables.
- HMO claims submitted.
- HMO denial rate.
- Potential unbilled service exceptions.

### Clinical Operations
- Total encounters.
- Average OPD waiting time.
- Laboratory turnaround time.
- Emergency encounter volume.
- Admission volume.

### Pharmacy and Resources
- Stockout frequency.
- Inventory value.
- Medication dispensing volume.
- Bed occupancy rate.

Each KPI must have a documented definition, calculation method, reporting period and eligibility rules.

## 8. Technical Architecture

### Data Generation
Python, Pandas, NumPy and Faker.

### Operational Database
SQL Server.

### Data Transformation
SQL and Power Query.

### Business Intelligence
Microsoft Power BI and DAX.

### Documentation and Version Control
Markdown, Git and GitHub.

## 9. Data Governance Principles

- All generated data must be synthetic.
- Every major entity must have a unique identifier.
- Foreign-key relationships must be valid.
- Historical tariff rates must be preserved.
- Cancelled records must retain their status.
- Payment allocations must reconcile with payment records.
- HMO approval must not be treated as cash collection.
- Financial measures must not be double counted.
- Operational timestamps must be logically consistent.
- Reporting timestamps will use West Africa Time (UTC+1).

## 10. Project Acceptance Criteria

The project will be considered technically complete when:

1. The synthetic dataset meets the approved volume specifications.
2. Database relationships and constraints are implemented.
3. Data-quality and reconciliation tests pass.
4. Core operational and financial KPIs are calculated correctly.
5. Power BI dashboards communicate the findings clearly.
6. Potential revenue leakage exceptions are traceable to source records.
7. Technical and executive documentation are complete.
8. The project is published with a working demonstration.

## 11. Important Limitation

This project is an educational and professional portfolio simulation. Its results demonstrate technical capability and analytical reasoning, not the actual performance of a real hospital.
