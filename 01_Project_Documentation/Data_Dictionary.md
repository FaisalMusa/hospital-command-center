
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
