# Carpentry
Project Instruction Report – Carpentry Production & Job Cost Management System (LAN-Based)

Company Context:

Carpentry manufacturing company in Qatar

~100+ workers, working 8 AM – 6 PM (1-hour break 12:30-1:30), Friday off

Work may include small jobs where a worker works on multiple job numbers per day

Overhead: 25%, Margin: 10%

System should track labor, material, job progress, efficiency, and invoice-ready costs

Existing MS Access database records customer details, work orders, order received/given dates, production %, delivery info, gatepass numbers, etc.

1. System Scope & Objectives

1.1 Goals:

Track all jobs/orders from customer receipt to delivery

Assign daily labor hours to one or multiple jobs per worker

Capture department-wise material usage (Carpentry, Painting, Fabrics, Site)

Calculate job cost automatically (Labor + Material + OH + Margin)

Generate invoice-ready values

Track worker efficiency

Provide dashboards and reports

Handle exceptions (attendance machine failures, weekends, holidays)

Operate fully on LAN with role-based access per department

2. System Modules
2.1 Job & Order Management

Import existing MS Access job/order data

Job attributes:

Job Number / ID

Customer Name & Company

Order received/given dates

Production completion %

Delivery details & gatepass numbers

Job Status: Not Started / Ongoing / Completed / On Hold

Assign jobs to Departments

Track multi-job labor assignments per day

2.2 Employee Management

Employee attributes: ID, Name, Department, Designation

Attendance Import:

Excel/Access file from attendance machine

Store daily attendance hours

Support multi-job allocation per employee per day

Calculate overtime if hours exceed standard schedule

Handle attendance machine failure:

Export previous day attendance

Allow manual adjustment and re-import

2.3 Department Material Management

Departments: Carpentry, Painting, Fabrics, Site

Track material usage per job:

Material Name

Quantity

Unit Cost

Total Cost

Allow multi-job material entry per day per department

Real-time update of job cost as materials are entered

2.4 Labor & Job Assignment

Foreman assigns worker hours to one or multiple jobs daily

Interface should allow:

Drag-and-drop or table entry

Automatic validation (total assigned hours ≤ attendance hours)

Overtime marking

Calculate labor cost per job:

Standard Rate × Hours + Overtime Rate × OT Hours

2.5 Job Cost Calculation

Formula:

Total Job Cost = Labor Cost + Material Cost
Total Job Cost with OH = Total Job Cost × 1.25
Invoice Value = Total Job Cost with OH × 1.10


Store all cost details per job for future reference & audit

2.6 Invoice & Records

Generate invoice-ready records per job

Export to PDF / Excel

Track invoice date, job, and value

Link invoice to customer and job ID

2.7 Reporting & Dashboards

Job Status Report (Weekly / Daily)

Completed / Ongoing / Not Started

Progress % per job

Worker Efficiency Report:

Planned vs actual hours per job

Multi-job tracking

Department Material Usage Report

Cost & Invoice Summary

Weekly Meeting Preparation:

Generate report for Saturday meetings

Include job status, efficiency, material cost, invoices

2.8 Exception Handling

Attendance machine failure:

Export previous day’s attendance

Update hours manually

Re-import into system

Partial job assignments, small jobs, or multiple job allocation

3. System Architecture

3.1 LAN-Based Architecture

Central Server:

Database: MySQL/PostgreSQL

Backend: Laravel (PHP) or Node.js

Job & cost logic, attendance import, multi-job allocation

Client PCs / Tablets:

Frontend: Vue.js / React.js (browser-based)

Roles: Foreman, Departments, Management

Data Flow:

Attendance → Multi-job allocation → Material usage → Job cost → Invoice

Role-Based Access:

Production/Foreman → Assign hours, update progress

Departments → Update material usage

Management → Reports, dashboards, invoice generation

4. Data Structure / Tables (Proposed)

Employees: EmployeeID, Name, Department, Designation

Jobs: JobID, CustomerID, OrderReceivedDate, OrderGivenDate, Status, Production%, Gatepass, DeliveryDate

Departments: DeptID, Name

Materials: MaterialID, Name, UnitCost, DeptID

Job_Materials: JobID, MaterialID, Quantity, Cost, DeptID

Attendance: EmployeeID, Date, Hours, OTHours

Job_Hours: EmployeeID, JobID, Date, HoursAssigned, OTHours, Notes

Invoices: InvoiceID, JobID, TotalCost, OH, Margin, InvoiceValue, InvoiceDate

Reports: Auto-generated from Jobs, Job_Hours, Job_Materials

5. Key Functional Workflows
5.1 Daily Operation

Upload attendance

Foreman assigns hours to jobs

Departments update materials per job

System calculates labor & material cost, overhead, margin

Generate daily job cost & efficiency report

5.2 Weekly Meeting

On Saturday:

System generates report of all jobs: Completed / Ongoing / Not Started

Highlight progress %, worker efficiency, department material usage

5.3 Attendance Exception

If attendance machine fails:

Export previous day attendance

Adjust hours for today

Re-import

5.4 Multi-Job Worker

Allow assigning same worker’s hours to multiple jobs per day

Validation: Total assigned ≤ total attendance hours

6. Development Steps

Requirement Finalization – Use this report as blueprint

Database Design – Create tables with relationships and constraints

Backend Development – Attendance import, labor assignment, material usage, job cost calculation, invoice generation

Frontend Development – Forms for Foreman, Departments, Management; dashboards & reports

Testing – Daily operation, multi-job allocation, material updates, cost calculations, exception handling

Deployment – Central server + LAN clients; train Foremen and department heads

Documentation & Handover – Detailed user guide for AI agent or staff

7. Additional Recommendations

Use role-based authentication

Include audit logs for material updates and job assignment changes

Keep backup schedule for server database

Ensure real-time cost updates so management can monitor expenses daily

Optional: Mobile/tablet interface for floor staff for real-time updates

✅ Deliverable:

This report can be uploaded to an AI agent or software team to generate:

Complete LAN-based software with all modules, forms, tables, and reports

Handles multi-job labor, department material usage, cost calculation, and invoice generation

Supports weekly progress meetings and attendance exception handling
