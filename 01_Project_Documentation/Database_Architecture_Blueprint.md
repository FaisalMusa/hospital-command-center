# DATABASE ARCHITECTURE AND TABLE BLUEPRINT

Design principle: each table should represent one identifiable business entity or transaction, with a clearly defined row-level grain.
1. The 37-table architecture
Tables organised into seven business domains and ten functional areas.

## Domain A — Patient and clinical operations
No.	Table	What one row represents
1	Patients :	One registered patient
2	PatientIdentifiers :	One identifier assigned to a patient
3	Encounters :	One hospital visit
4	Triage : One triage assessment
5	Consultations :	One consultation event
6	Admissions : One inpatient admission episode

## Domain B — Organisation and resources
No.	Table	What one row represents
7	Departments	: One hospital department
8	Staff : One staff member
9	Beds : One physical hospital bed
10	BedAssignments : One bed assignment period

## Domain C — Services and diagnostics
No.	Table	What one row represents
11	Services : One billable or operational service
12	Tariffs : One service price for a payer and effective period
13	ServiceOrders :	One requested service
14	ServiceExecutions : One recorded service execution
15	LaboratoryOrders : One laboratory order
16	LaboratoryResults : One laboratory result record
17	RadiologyOrders : One radiology order
18	RadiologyResults : One radiology result record

## Domain D — Finance and revenue cycle
No.	Table	What one row represents
19	Invoices : One invoice
20	InvoiceLines : One charge line on an invoice
21	Payments : One payment transaction
22	PaymentAllocations : One allocation of a payment to an invoice

## Domain E — HMO and insurance
No.	Table	What one row represents
23	Payers	: One payer organisation
24	Policies : One patient insurance coverage record
25	Authorisations : One request for service authorisation
26	HMOClaims : One submitted claim
27	ClaimLines : One service line submitted within a claim
28	ClaimAdjudications : One adjudication decision on a claim line

## Domain F — Pharmacy and procurement
No.	Table	What one row represents
29	Drugs : One medication product
30	MedicationOrders : One medication order
31	Dispensing : One dispensing transaction
32	InventoryTransactions : One stock movement
33	Suppliers : One supplier
34	PurchaseOrders : One purchase order
35	GoodsReceipts : One goods-receipt event
## Domain G — Management
No.	Table	What one row represents
36	Appointments : One scheduled appointment
37	DepartmentTargets : One department KPI target for a defined period

<badge color="success">37 tables accounted for</badge>


 Important relationship design
These relationships are particularly important:

<box border radius="lg" padding={3} gap={2}>
  **Patient and encounter**
  <row align="center" gap={2}>
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      **Patients**
      <text color="secondary" size="xs">One patient</text>
    </box>
    <icon name="arrow-right" color="secondary"/>
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      **Encounters**
      <text color="secondary" size="xs">Many visits</text>
    </box>
  </row>
  <divider color="subtle"/>
  **Service and billing**
  <box background="surface-secondary" radius="md" padding={2}>
    **ServiceOrders**
    <text color="secondary" size="xs">Requested service</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary"/>
  </row>
  <box background="surface-secondary" radius="md" padding={2}>
    **ServiceExecutions**
    <text color="secondary" size="xs">What was actually performed</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary"/>
  </row>
  <box background="surface-secondary" radius="md" padding={2}>
    **InvoiceLines**
    <text color="secondary" size="xs">What was charged</text>
  </box>
  <divider color="subtle"/>
  **Payments and invoices**
  <row align="center" gap={2}>
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      **Payments**
    </box>
    <icon name="arrow-left-right" color="secondary"/>
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      **Invoices**
    </box>
  </row>
  <text color="secondary" size="xs">PaymentAllocations handles the many-to-many relationship.</text>
</box>


This architecture allows identification of possible gaps between services performed and services billed, without automatically treating every gap as financial loss.
3. A few design decisions preserve
- Tariffs must retain effective start and end dates so historical prices remain correct.
- PaymentAllocations must support one payment being distributed across several invoices.
- ClaimAdjudications must allow multiple decisions or adjustments against a claim line.
- BedAssignments must preserve admission and discharge timestamps.
- InventoryTransactions must record stock movements rather than just current stock balances.
- ServiceExecutions must distinguish completed, cancelled and partially completed services.
- A patient can have multiple encounters and multiple insurance policies over time.