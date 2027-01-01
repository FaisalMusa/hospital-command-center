
# DATA DICTIONARY
## Batch 1: Patient, Organisation and Clinical Foundation

**Database:** CapitalCrestHospital  
**DBMS:** Microsoft SQL Server  
**Simulation period:** 2025  
**Currency:** NGN  
**Timezone:** UTC+1 for reporting

---

## 1. DEPARTMENTS

**Purpose:** Stores the hospital's organisational departments.

**Grain:** One row per department.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| department_id | VARCHAR(10) | PK | No | Unique department identifier |
| department_name | VARCHAR(100) | | No | Department name |
| department_category | VARCHAR(50) | | No | Department classification |
| is_clinical | BIT | | No | Whether department provides clinical services |
| is_active | BIT | | No | Whether department is operational |

**Rules:**
- department_id must be unique.
- department_name must be unique.
- is_clinical and is_active must contain 0 or 1.

---

## 2. STAFF

**Purpose:** Stores hospital employee information.

**Grain:** One row per staff member.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| staff_id | VARCHAR(10) | PK | No | Unique staff identifier |
| first_name | VARCHAR(60) | | No | Staff first name |
| last_name | VARCHAR(60) | | No | Staff surname |
| job_title | VARCHAR(80) | | No | Professional or administrative role |
| department_id | VARCHAR(10) | FK | No | Current department |
| employment_type | VARCHAR(30) | | No | Full-time, part-time or contract |
| employment_start_date | DATE | | No | Employment start date |
| employment_end_date | DATE | | Yes | Employment end date, if applicable |
| is_active | BIT | | No | Current employment status |

**Relationship:**
- department_id references Departments.department_id.

**Rules:**
- employment_end_date cannot precede employment_start_date.
- Historical transactions must retain the department responsible at the time of the event, even if the staff member later transfers.

---

## 3. BEDS

**Purpose:** Stores physical hospital bed information.

**Grain:** One row per physical bed.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| bed_id | VARCHAR(10) | PK | No | Unique bed identifier |
| bed_number | VARCHAR(20) | | No | Physical bed number |
| ward_name | VARCHAR(60) | | No | Ward or unit |
| bed_type | VARCHAR(40) | | No | General, private, ICU, etc. |
| department_id | VARCHAR(10) | FK | No | Responsible department |
| operational_status | VARCHAR(20) | | No | Active, maintenance or retired |

**Relationship:**
- department_id references Departments.department_id.

**Rules:**
- A physical bed must have a unique identifier.
- Bed occupancy will be derived from BedAssignments, not simply from the operational status.

---

## 4. PATIENTS

**Purpose:** Stores the hospital's synthetic patient registry.

**Grain:** One row per registered patient.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| patient_id | VARCHAR(12) | PK | No | Unique patient identifier |
| first_name | VARCHAR(60) | | No | Synthetic first name |
| last_name | VARCHAR(60) | | No | Synthetic surname |
| date_of_birth | DATE | | No | Date of birth |
| sex | VARCHAR(10) | | No | Recorded sex |
| registration_date | DATE | | No | Date first registered |
| residential_lga | VARCHAR(60) | | Yes | Synthetic residential LGA |
| state_of_residence | VARCHAR(60) | | Yes | State of residence |

**Rules:**
- patient_id must be unique.
- date_of_birth cannot be later than registration_date.
- All patient information must be synthetic.

---

## 5. PATIENT IDENTIFIERS

**Purpose:** Stores additional identifiers associated with a patient.

**Grain:** One row per patient identifier.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| patient_identifier_id | VARCHAR(12) | PK | No | Unique identifier record |
| patient_id | VARCHAR(12) | FK | No | Associated patient |
| identifier_type | VARCHAR(30) | | No | Hospital number, policy number, etc. |
| identifier_value | VARCHAR(60) | | No | Identifier value |
| issuing_authority | VARCHAR(80) | | Yes | Organisation that issued identifier |
| is_primary | BIT | | No | Whether it is the primary identifier |

**Relationship:**
- patient_id references Patients.patient_id.

**Rules:**
- A patient may have multiple identifiers.
- The combination of identifier_type and identifier_value must be unique.
- Only one primary hospital identifier should exist per patient.

---

## 6. ENCOUNTERS

**Purpose:** Records patient visits to the hospital.

**Grain:** One row per hospital encounter.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| encounter_id | VARCHAR(15) | PK | No | Unique encounter identifier |
| patient_id | VARCHAR(12) | FK | No | Patient attending |
| encounter_type | VARCHAR(20) | | No | OPD, Emergency or Inpatient |
| encounter_status | VARCHAR(20) | | No | Open, completed or cancelled |
| arrival_datetime | DATETIME2(0) | | No | Patient arrival time |
| registration_datetime | DATETIME2(0) | | No | Registration completion time |
| departure_datetime | DATETIME2(0) | | Yes | Departure time |
| department_id | VARCHAR(10) | FK | No | Responsible originating department |
| payer_type | VARCHAR(20) | | No | HMO, OOP or Corporate |

**Relationships:**
- patient_id references Patients.patient_id.
- department_id references Departments.department_id.

**Rules:**
- One patient can have many encounters.
- registration_datetime cannot precede arrival_datetime.
- departure_datetime cannot precede arrival_datetime.
- Cancelled encounters must retain their records and status.
- Admissions linked to an encounter do not count as additional encounters.

---

## 7. TRIAGE

**Purpose:** Stores patient triage assessments.

**Grain:** One row per triage assessment.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| triage_id | VARCHAR(15) | PK | No | Unique triage identifier |
| encounter_id | VARCHAR(15) | FK | No | Associated encounter |
| assessed_by_staff_id | VARCHAR(10) | FK | No | Staff member performing assessment |
| triage_datetime | DATETIME2(0) | | No | Assessment time |
| triage_category | VARCHAR(20) | | No | Emergency priority category |
| systolic_bp | SMALLINT | | Yes | Systolic blood pressure |
| diastolic_bp | SMALLINT | | Yes | Diastolic blood pressure |
| pulse_rate | SMALLINT | | Yes | Pulse rate |
| temperature_c | DECIMAL(4,1) | | Yes | Temperature in Celsius |
| oxygen_saturation | TINYINT | | Yes | Oxygen saturation percentage |

**Relationships:**
- encounter_id references Encounters.encounter_id.
- assessed_by_staff_id references Staff.staff_id.

**Rules:**
- An encounter may have multiple triage assessments where clinically appropriate.
- Vital signs must fall within defined validation limits.
- Triage category must use a documented controlled vocabulary.

---

## 8. CONSULTATIONS

**Purpose:** Records consultations conducted during patient encounters.

**Grain:** One row per consultation event.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| consultation_id | VARCHAR(15) | PK | No | Unique consultation identifier |
| encounter_id | VARCHAR(15) | FK | No | Associated encounter |
| doctor_staff_id | VARCHAR(10) | FK | No | Consulting clinician |
| department_id | VARCHAR(10) | FK | No | Department conducting consultation |
| consultation_start | DATETIME2(0) | | No | Consultation start time |
| consultation_end | DATETIME2(0) | | Yes | Consultation end time |
| consultation_status | VARCHAR(20) | | No | Completed, cancelled or in progress |
| consultation_type | VARCHAR(30) | | No | Initial, review or follow-up |

**Relationships:**
- encounter_id references Encounters.encounter_id.
- doctor_staff_id references Staff.staff_id.
- department_id references Departments.department_id.

**Rules:**
- One encounter may contain multiple consultations.
- consultation_end cannot precede consultation_start.
- Department attribution must reflect the department conducting the consultation at that time.

---

## 9. ADMISSIONS

**Purpose:** Records inpatient admission episodes.

**Grain:** One row per inpatient admission episode.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| admission_id | VARCHAR(15) | PK | No | Unique admission identifier |
| encounter_id | VARCHAR(15) | FK | No | Associated hospital encounter |
| admission_datetime | DATETIME2(0) | | No | Admission date and time |
| discharge_datetime | DATETIME2(0) | | Yes | Discharge date and time |
| admitting_staff_id | VARCHAR(10) | FK | No | Authorising clinician |
| admission_type | VARCHAR(30) | | No | Emergency, elective or transfer |
| admission_status | VARCHAR(20) | | No | Admitted, discharged or cancelled |

**Relationships:**
- encounter_id references Encounters.encounter_id.
- admitting_staff_id references Staff.staff_id.

**Rules:**
- An admission must be associated with an encounter.
- An inpatient encounter may have one admission episode in this initial model.
- Discharge time cannot precede admission time.
- Length of stay will be calculated from timestamps.

---

## 10. BED ASSIGNMENTS

**Purpose:** Tracks which beds are assigned to admitted patients and when.

**Grain:** One row per bed assignment period.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| bed_assignment_id | VARCHAR(15) | PK | No | Unique assignment identifier |
| admission_id | VARCHAR(15) | FK | No | Associated admission |
| bed_id | VARCHAR(10) | FK | No | Assigned physical bed |
| assignment_start | DATETIME2(0) | | No | Assignment start time |
| assignment_end | DATETIME2(0) | | Yes | Assignment end time |
| assignment_status | VARCHAR(20) | | No | Active, completed or cancelled |

**Relationships:**
- admission_id references Admissions.admission_id.
- bed_id references Beds.bed_id.

**Rules:**
- One admission may have multiple bed assignments due to transfers.
- A bed cannot have overlapping active assignments.
- Bed occupancy must be calculated using assignment periods and available bed time, not the number of admission records.

---

## Batch 1 Completion

**Tables documented:** 10 of 37.

**Next batch:** Services, tariffs, service orders, service executions, laboratory and radiology workflows.


# BATCH 2: SERVICES AND DIAGNOSTICS

## 11. SERVICES

**Purpose:** Master catalogue of services offered by the hospital.

**Grain:** One row per service.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| service_id | VARCHAR(12) | PK | No | Unique service identifier |
| service_name | VARCHAR(120) | | No | Service description |
| service_category | VARCHAR(50) | | No | Consultation, laboratory, radiology, procedure, etc. |
| department_id | VARCHAR(10) | FK | No | Department responsible for service |
| is_billable | BIT | | No | Whether service is normally chargeable |
| is_active | BIT | | No | Whether service is currently offered |

**Relationship:**
- department_id references Departments.department_id.

**Rules:**
- service_id must be unique.
- A service must belong to a valid department.
- Non-billable services must not automatically generate patient charges.
- Retired services must retain their historical records.

---

## 12. TARIFFS

**Purpose:** Stores the prices applicable to services for different payer arrangements.

**Grain:** One row per service, payer and effective pricing period.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| tariff_id | VARCHAR(15) | PK | No | Unique tariff identifier |
| service_id | VARCHAR(12) | FK | No | Service being priced |
| payer_id | VARCHAR(10) | FK | No | Applicable payer |
| tariff_amount | DECIMAL(12,2) | | No | Applicable service price in NGN |
| effective_start_date | DATE | | No | Date tariff becomes effective |
| effective_end_date | DATE | | Yes | Date tariff expires |
| is_active | BIT | | No | Current tariff status |

**Relationships:**
- service_id references Services.service_id.
- payer_id references Payers.payer_id.

**Rules:**
- tariff_amount must be greater than or equal to zero.
- Effective end date cannot precede effective start date.
- Tariff periods for the same service and payer must not overlap.
- Historical tariff records must never be overwritten merely because prices change.
- The applicable tariff must be determined using the service date and payer arrangement.

---

## 13. SERVICE ORDERS

**Purpose:** Records services requested for patients during encounters.

**Grain:** One row per service order.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| service_order_id | VARCHAR(15) | PK | No | Unique service order identifier |
| encounter_id | VARCHAR(15) | FK | No | Associated encounter |
| service_id | VARCHAR(12) | FK | No | Requested service |
| ordering_staff_id | VARCHAR(10) | FK | No | Staff member requesting service |
| ordering_department_id | VARCHAR(10) | FK | No | Department placing order |
| order_datetime | DATETIME2(0) | | No | Time order was created |
| order_priority | VARCHAR(20) | | No | Routine, urgent or emergency |
| order_status | VARCHAR(20) | | No | Pending, completed, cancelled or rejected |

**Relationships:**
- encounter_id references Encounters.encounter_id.
- service_id references Services.service_id.
- ordering_staff_id references Staff.staff_id.
- ordering_department_id references Departments.department_id.

**Rules:**
- Every order must reference a valid encounter and service.
- Cancelled orders must not be treated as completed services.
- One order may have multiple execution records where the service design permits it.

---

## 14. SERVICE EXECUTIONS

**Purpose:** Records services actually performed by hospital personnel.

**Grain:** One row per service execution event.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| execution_id | VARCHAR(15) | PK | No | Unique execution identifier |
| service_order_id | VARCHAR(15) | FK | No | Associated service order |
| performing_staff_id | VARCHAR(10) | FK | Yes | Staff member performing service |
| performing_department_id | VARCHAR(10) | FK | No | Department performing service |
| execution_start | DATETIME2(0) | | No | Execution start time |
| execution_end | DATETIME2(0) | | Yes | Execution completion time |
| execution_status | VARCHAR(20) | | No | Completed, partial, cancelled or failed |
| execution_notes | VARCHAR(250) | | Yes | Short operational note |

**Relationships:**
- service_order_id references ServiceOrders.service_order_id.
- performing_staff_id references Staff.staff_id.
- performing_department_id references Departments.department_id.

**Rules:**
- Execution must be linked to an existing order.
- Execution end cannot precede execution start.
- Only completed executions qualify for completed-service analysis.
- Partial, cancelled and failed executions must retain their statuses.
- An execution is not automatically equivalent to an invoice line. Billing rules and service-to-charge mapping must be applied.

---

## 15. LABORATORY ORDERS

**Purpose:** Records laboratory investigations requested for patients.

**Grain:** One row per laboratory order.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| lab_order_id | VARCHAR(15) | PK | No | Unique laboratory order |
| service_order_id | VARCHAR(15) | FK | No | Associated service order |
| specimen_type | VARCHAR(50) | | No | Blood, urine, stool, etc. |
| specimen_collection_datetime | DATETIME2(0) | | Yes | Specimen collection time |
| specimen_received_datetime | DATETIME2(0) | | Yes | Laboratory receipt time |
| lab_order_status | VARCHAR(20) | | No | Ordered, collected, received, completed or cancelled |

**Relationship:**
- service_order_id references ServiceOrders.service_order_id.

**Rules:**
- Laboratory order must reference a valid service order.
- Collection and receipt timestamps must follow logical chronology.
- Not every order necessarily results in a valid specimen or completed test.
- Cancelled orders must be excluded from completed-test turnaround calculations.

---

## 16. LABORATORY RESULTS

**Purpose:** Stores laboratory findings and result release information.

**Grain:** One row per reported laboratory result.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| lab_result_id | VARCHAR(15) | PK | No | Unique laboratory result |
| lab_order_id | VARCHAR(15) | FK | No | Associated laboratory order |
| result_value | VARCHAR(100) | | Yes | Reported result |
| result_unit | VARCHAR(30) | | Yes | Measurement unit |
| reference_range | VARCHAR(60) | | Yes | Applicable reference range |
| result_status | VARCHAR(20) | | No | Preliminary, final, corrected or cancelled |
| verified_by_staff_id | VARCHAR(10) | FK | Yes | Staff member verifying result |
| result_release_datetime | DATETIME2(0) | | Yes | Time result was released |

**Relationships:**
- lab_order_id references LaboratoryOrders.lab_order_id.
- verified_by_staff_id references Staff.staff_id.

**Rules:**
- Results must be linked to valid laboratory orders.
- Corrected results must retain an audit trail in the implemented data design.
- Final result release time cannot precede specimen collection.
- Laboratory turnaround time will initially be calculated as:

  Result release datetime - Specimen collection datetime.

- Only eligible completed tests with valid timestamps will enter the KPI calculation.

---

## 17. RADIOLOGY ORDERS

**Purpose:** Records radiological investigations requested for patients.

**Grain:** One row per radiology order.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| radiology_order_id | VARCHAR(15) | PK | No | Unique radiology order |
| service_order_id | VARCHAR(15) | FK | No | Associated service order |
| modality | VARCHAR(40) | | No | X-ray, ultrasound, CT, MRI, etc. |
| body_region | VARCHAR(60) | | Yes | Anatomical region examined |
| scheduled_datetime | DATETIME2(0) | | Yes | Scheduled investigation time |
| procedure_datetime | DATETIME2(0) | | Yes | Actual investigation time |
| radiology_order_status | VARCHAR(20) | | No | Ordered, scheduled, completed or cancelled |

**Relationship:**
- service_order_id references ServiceOrders.service_order_id.

**Rules:**
- Radiology orders must reference valid service orders.
- Procedure time must not precede the order time.
- Cancelled orders must not count as completed investigations.

---

## 18. RADIOLOGY RESULTS

**Purpose:** Records radiology reporting and result release.

**Grain:** One row per radiology report.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| radiology_result_id | VARCHAR(15) | PK | No | Unique radiology result |
| radiology_order_id | VARCHAR(15) | FK | No | Associated radiology order |
| reporting_staff_id | VARCHAR(10) | FK | Yes | Reporting radiologist |
| report_summary | VARCHAR(500) | | Yes | Synthetic report summary |
| report_status | VARCHAR(20) | | No | Preliminary, final, corrected or cancelled |
| report_datetime | DATETIME2(0) | | Yes | Time report was completed |
| result_release_datetime | DATETIME2(0) | | Yes | Time report was released |

**Relationships:**
- radiology_order_id references RadiologyOrders.radiology_order_id.
- reporting_staff_id references Staff.staff_id.

**Rules:**
- Each report must reference a valid radiology order.
- Report release cannot precede the actual procedure.
- Corrected reports must preserve their audit history.
- Reporting turnaround time can be measured using procedure datetime and result release datetime.

---

## Batch 2 Completion

**Tables documented:** 18 of 37.

**Key analytical opportunities:**
- Ordered versus completed services.
- Completed services versus invoice lines.
- Laboratory turnaround time.
- Radiology reporting turnaround time.
- Service volumes by department.
- Service performance by payer.



# BATCH 3: FINANCE AND REVENUE CYCLE

## 19. INVOICES

**Purpose:** Stores financial invoices issued to patients, HMOs or corporate payers.

**Grain:** One row per invoice.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| invoice_id | VARCHAR(15) | PK | No | Unique invoice identifier |
| encounter_id | VARCHAR(15) | FK | No | Associated hospital encounter |
| patient_id | VARCHAR(12) | FK | No | Patient being billed |
| payer_id | VARCHAR(10) | FK | No | Responsible payer |
| invoice_date | DATETIME2(0) | | No | Date and time invoice was issued |
| invoice_type | VARCHAR(30) | | No | Patient, HMO or corporate |
| invoice_status | VARCHAR(20) | | No | Draft, issued, partially paid, paid, voided |
| gross_amount | DECIMAL(14,2) | | No | Total before discounts and adjustments |
| discount_amount | DECIMAL(14,2) | | No | Total discounts |
| adjustment_amount | DECIMAL(14,2) | | No | Net signed adjustments excluding payments |
| net_amount | DECIMAL(14,2) | | No | Final invoiced amount after discounts and adjustments |

**Relationships:**
- encounter_id references Encounters.encounter_id.
- patient_id references Patients.patient_id.
- payer_id references Payers.payer_id.

**Financial rules:**

Net invoice amount:

`gross_amount - discount_amount + adjustment_amount`

- gross_amount must be non-negative.
- discount_amount must be non-negative.
- The net amount must be reconciled to the invoice lines and approved adjustments.
- Payments must not be stored as invoice adjustments.
- Voided invoices must be retained for auditability.
- An invoice must have at least one invoice line before being issued.

---

## 20. INVOICE LINES

**Purpose:** Records the individual services, products or charges making up an invoice.

**Grain:** One row per invoice charge line.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| invoice_line_id | VARCHAR(15) | PK | No | Unique invoice line |
| invoice_id | VARCHAR(15) | FK | No | Parent invoice |
| service_id | VARCHAR(12) | FK | Yes | Associated hospital service |
| execution_id | VARCHAR(15) | FK | Yes | Associated service execution |
| line_description | VARCHAR(150) | | No | Description of charge |
| quantity | DECIMAL(10,2) | | No | Quantity billed |
| unit_price | DECIMAL(12,2) | | No | Price per unit |
| line_discount | DECIMAL(12,2) | | No | Discount on line |
| line_amount | DECIMAL(14,2) | | No | Final charge amount |
| line_status | VARCHAR(20) | | No | Active, reversed or adjusted |

**Relationships:**
- invoice_id references Invoices.invoice_id.
- service_id references Services.service_id.
- execution_id references ServiceExecutions.execution_id.

**Rules:**
- Each invoice line belongs to one invoice.
- Quantity must be greater than zero.
- Unit price and line discount must be non-negative.
- Line amount must reconcile with quantity, unit price and discount, subject to the defined adjustment rules.
- Service-related charges should be traceable to the corresponding service execution where applicable.
- A service execution may generate multiple invoice lines if the approved billing structure requires it.
- Non-service charges may have no execution_id.

**Important:** A completed service without a corresponding invoice line is a potential billing exception, not automatic proof of revenue loss.

---

## 21. PAYMENTS

**Purpose:** Records actual payments received by the hospital.

**Grain:** One row per payment transaction.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| payment_id | VARCHAR(15) | PK | No | Unique payment identifier |
| patient_id | VARCHAR(12) | FK | No | Patient associated with payment |
| payer_id | VARCHAR(10) | FK | No | Party making payment |
| payment_datetime | DATETIME2(0) | | No | Time payment was received |
| payment_method | VARCHAR(30) | | No | Cash, POS, bank transfer, etc. |
| payment_amount | DECIMAL(14,2) | | No | Amount received in NGN |
| payment_status | VARCHAR(20) | | No | Successful, pending, failed or reversed |
| transaction_reference | VARCHAR(80) | | Yes | External transaction reference |
| received_by_staff_id | VARCHAR(10) | FK | Yes | Staff member recording payment |

**Relationships:**
- patient_id references Patients.patient_id.
- payer_id references Payers.payer_id.
- received_by_staff_id references Staff.staff_id.

**Rules:**
- Payment amount must be greater than zero.
- Only successful payments qualify as cash collected.
- Failed, pending and reversed transactions must not count as successful collections.
- Transaction references should be unique when provided by the payment channel.
- Payments must be allocated to invoices using PaymentAllocations.
- A payment must not be counted multiple times when allocated across multiple invoices.

---

## 22. PAYMENT ALLOCATIONS

**Purpose:** Links payments to the invoices they settle.

**Grain:** One row per payment-to-invoice allocation.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| allocation_id | VARCHAR(15) | PK | No | Unique allocation identifier |
| payment_id | VARCHAR(15) | FK | No | Payment being allocated |
| invoice_id | VARCHAR(15) | FK | No | Invoice receiving payment |
| allocated_amount | DECIMAL(14,2) | | No | Amount allocated to invoice |
| allocation_datetime | DATETIME2(0) | | No | Date and time of allocation |
| allocation_status | VARCHAR(20) | | No | Active, reversed or adjusted |

**Relationships:**
- payment_id references Payments.payment_id.
- invoice_id references Invoices.invoice_id.

**Rules:**
- One payment can be allocated across multiple invoices.
- One invoice can receive allocations from multiple payments.
- Allocated amounts must be greater than zero.
- Total active allocations cannot exceed the successful payment amount.
- Allocations against an invoice must not exceed its eligible outstanding balance, subject to approved credits and adjustments.
- Reversed allocations must remain traceable.
- Only active allocations from successful payments count towards invoice settlement.

---

## 23. FINANCIAL RECONCILIATION LOGIC

The following rules govern financial calculations.

### A. Gross billed charges

Sum of valid invoice-line charges before discounts and adjustments.

### B. Net billed revenue

Sum of issued, valid invoice amounts after discounts and adjustments.

### C. Cash collected

Sum of successful payment transactions, counted once per payment.

### D. Allocated collections

Sum of active payment allocations linked to successful payments.

### E. Outstanding receivables

For each valid invoice:

Net invoice amount - active allocated payments - applicable credits or settlements.

The final receivables calculation must exclude voided invoices and account for approved write-offs and other adjustments.

### F. Potential unbilled services

Identify completed billable service executions that do not have an appropriate active invoice line.

These exceptions must be investigated before being classified as actual financial leakage.

### G. Important distinction

**Cash collected is not the same as allocated collections.**

A successful payment may be received but not yet allocated to an invoice. It is still cash received, but its settlement status must be investigated.

---

## Batch 3 Completion

**Tables documented:** 22 of 37.

**Key analytical opportunities:**
- Gross and net billed revenue.
- Cash collection performance.
- Outstanding receivables.
- Unallocated payments.
- Invoice settlement rates.
- Potential unbilled service exceptions.
- Revenue performance by payer and department.


# BATCH 4: HMO AND INSURANCE

## 23. PAYERS

**Purpose:** Stores organisations responsible for paying hospital bills.

**Grain:** One row per payer organisation.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| payer_id | VARCHAR(10) | PK | No | Unique payer identifier |
| payer_name | VARCHAR(120) | | No | Name of payer organisation |
| payer_type | VARCHAR(30) | | No | HMO, corporate or self-pay |
| contact_email | VARCHAR(120) | | Yes | Synthetic contact email |
| contact_phone | VARCHAR(30) | | Yes | Synthetic contact phone |
| is_active | BIT | | No | Whether payer arrangement is active |

**Rules:**
- payer_id must be unique.
- Payer names must be unique within the simulated payer registry.
- Self-pay must be represented as a payer category so financial transactions can use a consistent payer reference.

---

## 24. POLICIES

**Purpose:** Stores patient insurance coverage arrangements.

**Grain:** One row per patient insurance policy or coverage record.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| policy_id | VARCHAR(15) | PK | No | Unique policy record |
| patient_id | VARCHAR(12) | FK | No | Covered patient |
| payer_id | VARCHAR(10) | FK | No | Insurance organisation |
| policy_number | VARCHAR(60) | | No | Synthetic policy number |
| plan_name | VARCHAR(80) | | No | Insurance plan |
| coverage_start_date | DATE | | No | Coverage start date |
| coverage_end_date | DATE | | Yes | Coverage end date |
| annual_limit | DECIMAL(14,2) | | Yes | Maximum annual coverage in NGN |
| policy_status | VARCHAR(20) | | No | Active, expired, suspended or cancelled |

**Relationships:**
- patient_id references Patients.patient_id.
- payer_id references Payers.payer_id.

**Rules:**
- Each policy must belong to a valid patient and payer.
- Coverage end date cannot precede coverage start date.
- Policy must be active and within its coverage period to qualify for coverage, subject to the plan's rules.
- Policy numbers must be unique within the relevant payer.
- A patient may have multiple policies over time or with different payers.

---

## 25. AUTHORISATIONS

**Purpose:** Records requests for insurance approval before services are provided.

**Grain:** One row per authorisation request.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| authorisation_id | VARCHAR(15) | PK | No | Unique authorisation identifier |
| policy_id | VARCHAR(15) | FK | No | Insurance policy |
| encounter_id | VARCHAR(15) | FK | No | Associated encounter |
| service_order_id | VARCHAR(15) | FK | Yes | Associated service order |
| authorisation_reference | VARCHAR(60) | | Yes | HMO approval reference |
| request_datetime | DATETIME2(0) | | No | Request submission time |
| decision_datetime | DATETIME2(0) | | Yes | HMO decision time |
| requested_amount | DECIMAL(14,2) | | No | Amount requested |
| approved_amount | DECIMAL(14,2) | | Yes | Amount approved |
| authorisation_status | VARCHAR(20) | | No | Pending, approved, partially approved, denied or expired |

**Relationships:**
- policy_id references Policies.policy_id.
- encounter_id references Encounters.encounter_id.
- service_order_id references ServiceOrders.service_order_id.

**Rules:**
- Requested amount must be non-negative.
- Approved amount cannot be negative or exceed requested amount without an explicitly documented exception.
- Decision datetime cannot precede request datetime.
- Not every service requires prior authorisation.
- An authorisation is not proof that the service was performed or that the HMO paid for it.

---

## 26. HMO CLAIMS

**Purpose:** Stores claims submitted to HMOs for reimbursement.

**Grain:** One row per submitted claim.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| claim_id | VARCHAR(15) | PK | No | Unique claim identifier |
| payer_id | VARCHAR(10) | FK | No | HMO or responsible payer |
| policy_id | VARCHAR(15) | FK | Yes | Relevant insurance policy |
| claim_reference | VARCHAR(60) | | No | External or internal claim reference |
| submission_datetime | DATETIME2(0) | | No | Claim submission time |
| claim_period_start | DATE | | No | Beginning of service period |
| claim_period_end | DATE | | No | End of service period |
| submitted_amount | DECIMAL(14,2) | | No | Total amount submitted |
| claim_status | VARCHAR(25) | | No | Draft, submitted, processing, adjudicated or withdrawn |

**Relationships:**
- payer_id references Payers.payer_id.
- policy_id references Policies.policy_id.

**Rules:**
- Every claim must have a valid payer.
- Claim period end cannot precede claim period start.
- Submitted amount must reconcile with its claim lines.
- Claim reference must be unique within the relevant payer.
- A claim may contain multiple invoice lines.
- Claims withdrawn before adjudication must not be included in the adjudicated-claim denial-rate denominator.

---

## 27. CLAIM LINES

**Purpose:** Records individual invoice charges submitted to an HMO.

**Grain:** One row per invoice charge submitted within a claim.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| claim_line_id | VARCHAR(15) | PK | No | Unique claim line |
| claim_id | VARCHAR(15) | FK | No | Parent claim |
| invoice_line_id | VARCHAR(15) | FK | No | Original hospital invoice line |
| claimed_amount | DECIMAL(14,2) | | No | Amount submitted for reimbursement |
| claim_line_status | VARCHAR(20) | | No | Submitted, adjudicated, withdrawn or pending |

**Relationships:**
- claim_id references HMOClaims.claim_id.
- invoice_line_id references InvoiceLines.invoice_line_id.

**Rules:**
- Every claim line must reference a valid claim and invoice line.
- Claimed amount must be non-negative.
- A submitted invoice line must be traceable to its original hospital charge.
- The same invoice line may be claimed more than once only where a documented resubmission or correction process permits it.
- Total claimed amounts must reconcile to the claim header amount.

---

## 28. CLAIM ADJUDICATIONS

**Purpose:** Records the HMO's decisions on individual submitted claim lines.

**Grain:** One row per adjudication decision or adjustment event on a claim line.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| adjudication_id | VARCHAR(15) | PK | No | Unique adjudication record |
| claim_line_id | VARCHAR(15) | FK | No | Associated claim line |
| adjudication_datetime | DATETIME2(0) | | No | Date and time of decision |
| decision_status | VARCHAR(20) | | No | Approved, partially approved or denied |
| approved_amount | DECIMAL(14,2) | | No | Amount approved by HMO |
| denied_amount | DECIMAL(14,2) | | No | Amount denied by HMO |
| denial_reason_code | VARCHAR(30) | | Yes | Reason code for denial |
| adjudication_notes | VARCHAR(250) | | Yes | Explanation or adjustment note |

**Relationship:**
- claim_line_id references ClaimLines.claim_line_id.

**Rules:**
- Approved and denied amounts must be non-negative.
- Approved amount plus denied amount must reconcile with the adjudicated amount for that event.
- A claim line may have multiple adjudication records where corrections, appeals or resubmissions occur.
- The latest valid adjudication decision must be distinguishable from earlier decisions.
- Denied amounts must not automatically be classified as permanent losses.
- Pending claim lines must not be counted as adjudicated denials.

---

## 29. HMO REIMBURSEMENT DESIGN NOTE

Actual HMO reimbursement must be recorded as a successful payment in the Payments table.

The payment should be allocated to the appropriate invoice or invoices through PaymentAllocations.

This allows us to distinguish:

1. Amount submitted to the HMO.
2. Amount approved by the HMO.
3. Amount denied by the HMO.
4. Amount actually received by the hospital.
5. Amount still outstanding.

An approved claim that has not been paid remains an outstanding reimbursement obligation, not cash collected.

---

## Batch 4 Completion

**Tables documented:** 28 of 37.

**Key analytical opportunities:**
- HMO claims submitted.
- Claim approval rate.
- Claim denial rate.
- HMO underpayment.
- Outstanding approved claims.
- Claims processing time.
- Reimbursement performance by payer.


# BATCH 5: PHARMACY AND PROCUREMENT

## 29. DRUGS

**Purpose:** Stores the hospital's medication catalogue.

**Grain:** One row per medication product.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| drug_id | VARCHAR(12) | PK | No | Unique medication identifier |
| drug_name | VARCHAR(120) | | No | Generic or product name |
| brand_name | VARCHAR(120) | | Yes | Brand name |
| dosage_form | VARCHAR(40) | | No | Tablet, capsule, injection, syrup, etc. |
| strength | VARCHAR(40) | | No | Medication strength |
| unit_of_measure | VARCHAR(30) | | No | Tablet, pack, bottle, vial, etc. |
| drug_category | VARCHAR(60) | | No | Therapeutic or inventory category |
| reorder_level | DECIMAL(12,2) | | No | Stock threshold for replenishment |
| is_active | BIT | | No | Whether medication is currently stocked |

**Rules:**
- drug_id must be unique.
- reorder_level cannot be negative.
- Medication names and strengths must be consistently represented.
- Discontinued products must retain their historical transaction records.

---

## 30. MEDICATION ORDERS

**Purpose:** Records medication prescriptions or orders made for patients.

**Grain:** One row per medication order line.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| medication_order_id | VARCHAR(15) | PK | No | Unique medication order |
| encounter_id | VARCHAR(15) | FK | No | Associated encounter |
| drug_id | VARCHAR(12) | FK | No | Medication prescribed |
| prescribing_staff_id | VARCHAR(10) | FK | No | Prescribing clinician |
| order_datetime | DATETIME2(0) | | No | Order date and time |
| prescribed_quantity | DECIMAL(12,2) | | No | Quantity prescribed |
| dosage_instruction | VARCHAR(150) | | Yes | Synthetic dosage instruction |
| order_status | VARCHAR(20) | | No | Active, completed, cancelled or discontinued |

**Relationships:**
- encounter_id references Encounters.encounter_id.
- drug_id references Drugs.drug_id.
- prescribing_staff_id references Staff.staff_id.

**Rules:**
- Prescribed quantity must be greater than zero.
- Medication orders must reference valid drugs and encounters.
- Cancelled orders must not count as completed dispensing.
- One medication order may result in multiple dispensing transactions where partial dispensing is permitted.

---

## 31. DISPENSING

**Purpose:** Records medication quantities actually supplied to patients.

**Grain:** One row per medication dispensing transaction.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| dispensing_id | VARCHAR(15) | PK | No | Unique dispensing identifier |
| medication_order_id | VARCHAR(15) | FK | No | Associated medication order |
| drug_id | VARCHAR(12) | FK | No | Medication supplied |
| dispensing_staff_id | VARCHAR(10) | FK | No | Staff member dispensing medication |
| dispensing_datetime | DATETIME2(0) | | No | Dispensing date and time |
| quantity_dispensed | DECIMAL(12,2) | | No | Actual quantity supplied |
| dispensing_status | VARCHAR(20) | | No | Completed, partial, reversed or cancelled |
| unit_selling_price | DECIMAL(12,2) | | No | Selling price per unit in NGN |

**Relationships:**
- medication_order_id references MedicationOrders.medication_order_id.
- drug_id references Drugs.drug_id.
- dispensing_staff_id references Staff.staff_id.

**Rules:**
- Dispensed quantity must be greater than zero for completed transactions.
- Dispensing drug must match the drug on the medication order.
- Total completed quantity dispensed must not exceed the valid prescribed quantity unless a documented correction exists.
- Reversed dispensing transactions must remain traceable.
- A completed dispensing transaction should create the appropriate inventory stock-out movement.
- Dispensing is not automatically equivalent to successful payment.

---

## 32. INVENTORY TRANSACTIONS

**Purpose:** Records all medication stock movements.

**Grain:** One row per inventory movement event.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| inventory_transaction_id | VARCHAR(15) | PK | No | Unique inventory movement |
| drug_id | VARCHAR(12) | FK | No | Medication involved |
| transaction_datetime | DATETIME2(0) | | No | Movement date and time |
| transaction_type | VARCHAR(30) | | No | Purchase receipt, dispensing, adjustment, return or transfer |
| quantity_change | DECIMAL(12,2) | | No | Signed quantity change |
| unit_cost | DECIMAL(12,2) | | Yes | Unit acquisition cost in NGN |
| reference_type | VARCHAR(40) | | Yes | Related business transaction |
| reference_id | VARCHAR(15) | | Yes | Related transaction identifier |
| transaction_status | VARCHAR(20) | | No | Posted, reversed or pending |

**Relationship:**
- drug_id references Drugs.drug_id.

**Rules:**
- Every movement must reference a valid drug.
- Positive quantity_change represents stock entering inventory.
- Negative quantity_change represents stock leaving inventory.
- Zero-quantity transactions require a documented reason.
- Reversed transactions must remain traceable.
- Posted transactions contribute to stock balances.
- Current stock is calculated from opening stock plus valid posted movements.
- Purchase receipts and dispensing transactions must be traceable to their source events.

**Important limitation:** This initial table does not separately model drug batches and expiry dates. We will document that limitation and decide whether batch-level inventory is required during architecture validation.

---

## 33. SUPPLIERS

**Purpose:** Stores organisations supplying medicines and other hospital materials.

**Grain:** One row per supplier.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| supplier_id | VARCHAR(12) | PK | No | Unique supplier identifier |
| supplier_name | VARCHAR(120) | | No | Supplier organisation |
| supplier_category | VARCHAR(50) | | No | Pharmaceutical, medical equipment, consumables, etc. |
| contact_person | VARCHAR(100) | | Yes | Synthetic contact person |
| contact_phone | VARCHAR(30) | | Yes | Synthetic phone number |
| contact_email | VARCHAR(120) | | Yes | Synthetic email |
| supplier_status | VARCHAR(20) | | No | Active, inactive or suspended |

**Rules:**
- supplier_id must be unique.
- Supplier records must be retained for historical procurement analysis.
- All supplier contact details must be synthetic.

---

## 34. PURCHASE ORDERS

**Purpose:** Records purchase requests formally issued to suppliers.

**Grain:** One row per purchase order.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| purchase_order_id | VARCHAR(15) | PK | No | Unique purchase order |
| supplier_id | VARCHAR(12) | FK | No | Selected supplier |
| ordered_by_staff_id | VARCHAR(10) | FK | No | Staff member initiating order |
| department_id | VARCHAR(10) | FK | No | Requesting department |
| order_datetime | DATETIME2(0) | | No | Purchase order date |
| expected_delivery_date | DATE | | Yes | Expected delivery |
| purchase_order_status | VARCHAR(20) | | No | Draft, approved, sent, partially received, completed or cancelled |
| total_order_amount | DECIMAL(14,2) | | No | Total order value in NGN |

**Relationships:**
- supplier_id references Suppliers.supplier_id.
- ordered_by_staff_id references Staff.staff_id.
- department_id references Departments.department_id.

**Rules:**
- Every purchase order must reference a valid supplier.
- Order amount cannot be negative.
- A purchase order may be partially received through multiple goods receipts.
- A cancelled order must remain in the database for audit purposes.

---

## 35. GOODS RECEIPTS

**Purpose:** Records materials physically received against purchase orders.

**Grain:** One row per goods-receipt event.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| goods_receipt_id | VARCHAR(15) | PK | No | Unique receipt identifier |
| purchase_order_id | VARCHAR(15) | FK | No | Related purchase order |
| received_by_staff_id | VARCHAR(10) | FK | No | Staff member receiving goods |
| receipt_datetime | DATETIME2(0) | | No | Actual receipt time |
| receipt_status | VARCHAR(20) | | No | Accepted, partially accepted or rejected |
| receipt_notes | VARCHAR(250) | | Yes | Short receiving note |

**Relationships:**
- purchase_order_id references PurchaseOrders.purchase_order_id.
- received_by_staff_id references Staff.staff_id.

**Rules:**
- Every goods receipt must reference a valid purchase order.
- A purchase order may have multiple goods receipts.
- Goods receipt does not automatically mean every ordered item was accepted.
- Accepted quantities must be reconciled against the relevant purchase order lines.

**Implementation note:**

The current 37-table design does not yet contain a PurchaseOrderLines table. This will be assessed during architecture validation because a purchase order can contain multiple products, and each product can have a different quantity and price.

---

## Batch 5 Completion

**Tables documented:** 35 of 37.

**Key analytical opportunities:**
- Medication dispensing volume.
- Prescription fulfilment rate.
- Pharmacy stock balance.
- Stockout frequency.
- Inventory adjustments and losses.
- Procurement spending.
- Supplier performance.
- Purchase order fulfilment.
- Goods receipt performance.


# BATCH 6: MANAGEMENT

## 36. APPOINTMENTS

**Purpose:** Records scheduled patient visits and appointments.

**Grain:** One row per scheduled appointment.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| appointment_id | VARCHAR(15) | PK | No | Unique appointment identifier |
| patient_id | VARCHAR(12) | FK | No | Patient scheduled to attend |
| department_id | VARCHAR(10) | FK | No | Department responsible |
| assigned_staff_id | VARCHAR(10) | FK | Yes | Assigned clinician or staff member |
| appointment_datetime | DATETIME2(0) | | No | Scheduled date and time |
| appointment_type | VARCHAR(30) | | No | Initial consultation, follow-up or procedure |
| appointment_status | VARCHAR(20) | | No | Scheduled, attended, cancelled or no-show |
| encounter_id | VARCHAR(15) | FK | Yes | Encounter created when patient attends |

**Relationships:**
- patient_id references Patients.patient_id.
- department_id references Departments.department_id.
- assigned_staff_id references Staff.staff_id.
- encounter_id references Encounters.encounter_id.

**Rules:**
- Every appointment must reference a valid patient and department.
- Cancelled and no-show appointments must be retained.
- An attended appointment may be linked to an encounter.
- An appointment is not automatically an encounter.
- Appointment time must not be confused with actual patient arrival time.

---

## 37. DEPARTMENT TARGETS

**Purpose:** Stores operational and financial performance targets for hospital departments.

**Grain:** One row per department, KPI and reporting period.

| Column | SQL Server Type | Key | Null? | Description |
|---|---|---|---|---|
| target_id | VARCHAR(15) | PK | No | Unique target identifier |
| department_id | VARCHAR(10) | FK | No | Department responsible |
| kpi_name | VARCHAR(100) | | No | Performance indicator |
| target_value | DECIMAL(14,2) | | No | Target numerical value |
| target_unit | VARCHAR(30) | | No | Minutes, percentage, NGN, count, etc. |
| reporting_period_start | DATE | | No | Beginning of target period |
| reporting_period_end | DATE | | No | End of target period |
| target_direction | VARCHAR(20) | | No | Higher is better or lower is better |

**Relationship:**
- department_id references Departments.department_id.

**Rules:**
- Every target must reference a valid department.
- Reporting period end cannot precede reporting period start.
- Target values must be appropriate for their KPI and unit.
- The same KPI may have different targets across departments or periods.
- Performance must be evaluated using the correct direction of improvement.

**Examples:**

| Department | KPI | Target | Unit | Direction |
|---|---|---:|---|---|
| OPD | Average waiting time | 30 | Minutes | Lower is better |
| Laboratory | Average turnaround time | 120 | Minutes | Lower is better |
| Pharmacy | Stock availability | 95 | Percentage | Higher is better |
| Inpatient | Bed occupancy | 75 | Percentage | Higher is better |

---

## Batch 6 Completion

**Tables documented:** 37 of 37.

**Key analytical opportunities:**
- Appointment attendance rate.
- No-show rate.
- Appointment-to-encounter conversion.
- Department performance against targets.
- KPI trends over reporting periods.


## 38. PurchaseOrderLines

**Purpose:** Stores the individual products or drugs included in a purchase order.

**Grain:** One row per item on a purchase order.

| Column | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| purchase_order_line_id | BIGINT | PK | No | Unique purchase order line identifier |
| purchase_order_id | BIGINT | FK | No | References PurchaseOrders |
| drug_id | BIGINT | FK | No | References Drugs |
| quantity_ordered | DECIMAL(12,2) | | No | Quantity requested |
| unit_cost | DECIMAL(12,2) | | No | Agreed purchase cost per unit |
| line_total | DECIMAL(14,2) | | No | Quantity ordered multiplied by unit cost |

**Relationships:** One PurchaseOrder can contain many PurchaseOrderLines. One Drug can appear on many purchase order lines.

**Business rules:**
- Quantity ordered must be greater than zero.
- Unit cost cannot be negative.
- `line_total = quantity_ordered × unit_cost`.
- Purchase order header totals must reconcile with their line totals.

---

## 39. GoodsReceiptLines

**Purpose:** Records the individual products and quantities received against purchase order lines.

**Grain:** One row per item received within a goods receipt.

| Column | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| goods_receipt_line_id | BIGINT | PK | No | Unique receipt line identifier |
| goods_receipt_id | BIGINT | FK | No | References GoodsReceipts |
| purchase_order_line_id | BIGINT | FK | No | References PurchaseOrderLines |
| drug_batch_id | BIGINT | FK | Yes | References DrugBatches |
| quantity_received | DECIMAL(12,2) | | No | Quantity physically received |
| quantity_accepted | DECIMAL(12,2) | | No | Quantity accepted into inventory |
| unit_cost | DECIMAL(12,2) | | No | Actual unit acquisition cost |
| receipt_line_status | VARCHAR(30) | | No | Accepted, rejected or partially accepted |

**Relationships:** One GoodsReceipt can contain many GoodsReceiptLines. One PurchaseOrderLine can be fulfilled through multiple receipt lines.

**Business rules:**
- Quantity received must be greater than zero.
- Accepted quantity cannot exceed received quantity.
- Cumulative accepted quantity must not exceed the ordered quantity unless an authorised over-receipt is recorded.
- Accepted quantities should generate corresponding inventory transactions.
- Rejected quantities must not increase available stock.

---

## 40. DrugBatches

**Purpose:** Tracks individual batches of drugs for expiry monitoring and inventory traceability.

**Grain:** One row per drug batch.

| Column | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| drug_batch_id | BIGINT | PK | No | Unique drug batch identifier |
| drug_id | BIGINT | FK | No | References Drugs |
| batch_number | VARCHAR(100) | | No | Manufacturer's batch or lot number |
| manufacture_date | DATE | | Yes | Manufacturing date |
| expiry_date | DATE | | No | Expiry date |
| date_received | DATE | | No | Date batch was received |
| batch_status | VARCHAR(30) | | No | Active, quarantined, expired or recalled |

**Relationships:** One Drug can have many DrugBatches. InventoryTransactions and Dispensing can reference a specific batch.

**Business rules:**
- Batch number must be unique for the relevant drug.
- Expiry date must be later than manufacture date when manufacture date is available.
- Expired, recalled or quarantined batches must not be dispensed.
- Batch-level stock is calculated from posted inventory transactions, not manually maintained as an independent balance.

---

## 41. FinancialAdjustments

**Purpose:** Records authorised financial changes made to invoices after their initial creation.

**Grain:** One row per financial adjustment event.

| Column | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| financial_adjustment_id | BIGINT | PK | No | Unique adjustment identifier |
| invoice_id | BIGINT | FK | No | References Invoices |
| invoice_line_id | BIGINT | FK | Yes | References InvoiceLines when adjustment relates to a specific line |
| adjustment_type | VARCHAR(30) | | No | Credit note, write-off or debit adjustment |
| adjustment_amount | DECIMAL(14,2) | | No | Positive amount of the adjustment |
| adjustment_datetime | DATETIME2 | | No | Date and time adjustment was recorded |
| reason | VARCHAR(255) | | No | Explanation for the adjustment |
| adjustment_status | VARCHAR(30) | | No | Pending, approved, rejected or posted |
| authorised_by_staff_id | BIGINT | FK | Yes | References Staff |

**Relationships:** One Invoice can have many FinancialAdjustments. An adjustment may optionally relate to one InvoiceLine.

**Business rules:**
- Only posted adjustments affect financial reporting.
- Credit notes and write-offs reduce the outstanding invoice balance.
- Debit adjustments increase the outstanding invoice balance.
- `Invoices.adjustment_amount` must reconcile with the signed total of posted adjustments.
- An adjustment must have a documented reason and approval status.
- A cash refund is not the same as an invoice adjustment; cash refunds are outside this initial model.

---

## 42. HMORemittances

**Purpose:** Records settlement batches received from Health Maintenance Organisations.

**Grain:** One row per HMO remittance batch.

| Column | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| remittance_id | BIGINT | PK | No | Unique remittance identifier |
| payer_id | BIGINT | FK | No | References Payers |
| remittance_reference | VARCHAR(100) | | No | HMO-provided settlement reference |
| remittance_datetime | DATETIME2 | | No | Date and time of remittance |
| remittance_amount | DECIMAL(14,2) | | No | Total amount stated in the remittance |
| remittance_status | VARCHAR(30) | | No | Pending, received, reconciled or disputed |

**Relationships:** One Payer can have many HMORemittances. A remittance can be linked to the corresponding Payments record.

**Business rules:**
- Remittance references should be unique within the relevant payer.
- A remittance is evidence of a settlement event, not evidence that every submitted claim was approved.
- Actual cash received must be represented in Payments.
- The remittance amount must reconcile with its linked payment amount, subject to documented differences.
- Claim adjudication and remittance receipt must remain separate processes.
