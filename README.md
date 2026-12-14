# Laser Eye Treatment Clinic — Relational Database & SQL Project

> **Project Type:** Collaborative Group Project[cite: 26, 27, 28, 29, 30, 31]

## Overview
A relational database design and SQL implementation for a **Laser Eye Treatment Clinic**, covering the end-to-end clinical and administrative workflow from initial appointment booking and pre-operative eye measurements to surgical treatments and billing[cite: 27, 28, 29, 31]. Built using **Oracle SQL Data Modeler** and **Oracle SQL**, with attention to data integrity, role-based access rules, and healthcare privacy compliance (HIPAA / GDPR)[cite: 26, 27, 28, 29, 30].

---

## Core Entities & Clinical Workflow
* **PATIENT:** Tracks patient identity (`Patient_ID`), name (`P_Fname`, `P_Lname`), unique email (`P_Email`), address (`P_Address`), and consent date (`Consent_Date`)[cite: 27, 28, 29].
* **STAFF:** Stores clinical and administrative personnel (`Staff_ID`), name (`S_Fname`, `S_Lname`), role (`S_Role` constrained to `'Technician'`, `'Surgeon'`, or `'Admin'`), speciality (`S_Speciality`), and hire date (`S_HiredDate`)[cite: 27, 28, 29].
* **APPOINTMENT:** Manages booking schedules (`Appt_ID`, `Appt_Date`, `Appt_Time`, `Patient_ID`, `Staff_ID`, `App_Type`, `App_Status`)[cite: 27, 28].
* **TREATMENT:** Records clinical procedures (`Treatment_ID`, `Patient_ID`, `Surgeon_ID`, `T_Date`, `T_Type`, `T_LaserUsed`, `T_Outcome`) linked to valid patient and surgeon records[cite: 27, 28].
* **PRE_OP_MEASUREMENT:** Captures pre-surgical eye diagnostics (`Treatment_ID`, `Eye`, `Meas_Date`, `Sphere_Value`, `Corneal_Thickness`) where accuracy is critical for patient safety[cite: 27, 28].

---

## Database Modeling, Integrity & SQL Scope
* **Data Modeling (`ER-RELATIONSHIP-Diagram.dmd` & `oracle sql - ER Diagram.png`):** Designed logical and relational models in **Oracle SQL Data Modeler**, including relationship cardinalities and join/delete rules (`NO ACTION`, etc.)[cite: 26, 28, 30].
* **Data Integrity & Constraints:** Enforced primary keys (`pk_patient`, `pk_staff`), unique constraints (`uc_pemail`), `NOT NULL` rules, `CHECK` constraints (`ck_role`), and foreign key referential integrity (with integrity testing covering constraint violations such as `ORA-02291` / `ORA-02292`)[cite: 27, 29].
* **SQL Querying & DML Testing:** Structured SQL scripts and query workflows covering table creation, sample population, `BETWEEN`, `DISTINCT`, `TO_CHAR`, aggregate functions, `GROUP BY`, subqueries, and `INSERT` / `UPDATE` / `DELETE` testing[cite: 29, 31].

---

## Repository Contents
* `ER-RELATIONSHIP-Diagram/` — Diagram artifacts[cite: 26]
* `ER-RELATIONSHIP-Diagram.dmd` — Oracle SQL Data Modeler design file[cite: 26, 28]
* `oracle sql - ER Diagram.png` — Visual Entity-Relationship diagram[cite: 26]
* `Laser Eye Treatment Clinic - Report.pdf` — Full project report covering business analysis, ER design, relational tables, SQL scripts, and query/DML testing[cite: 26, 27, 29, 31]

<img width="1366" height="768" alt="oracle sql - ER Diagram" src="https://github.com/user-attachments/assets/a0abfea4-49d5-47f3-bd29-b2fbe8bba0bf" />
<img width="587" height="322" alt="image" src="https://github.com/user-attachments/assets/0ee8d8dc-4373-4cec-bad3-a8f0599b2923" />
<img width="310" height="397" alt="image" src="https://github.com/user-attachments/assets/4b5f2707-865b-4674-b5e8-c523e69b52cd" />
<img width="392" height="370" alt="image" src="https://github.com/user-attachments/assets/73346843-bb7a-48c1-be61-74aef4e3b025" />

---

## Team Collaboration Note
This repository documents a **group database project**[cite: 26, 27, 28, 29, 30, 31]. All team contributions are presented transparently alongside the complete relational model, SQL DDL/constraints, and documentation report[cite: 26, 27, 28, 29, 30, 31].
