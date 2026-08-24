# smarthealth-database-project
A MySQL database management system for a medical appointment and billing system.
# SmartHealth: Medical Appointment & Billing Database System

## 📌 Project Overview
SmartHealth is a relational database management system designed to streamline clinic operations, manage doctor schedules, and track patient billing. Developed using MySQL, this project optimizes hospital administration workflows by linking patient appointments directly with doctor availability and financial transactions.

## 📊 Database Architecture (EER Diagram)
*Below is the visual relationship mapping of the database tables, showcasing primary and foreign key constraints.*

![Database Schema](schema_diagram.png)

### Core Entities & Relationships:
*   **doctor:** Stores medical practitioner profiles, specialties, and contact details.
*   **appointment:** Tracks scheduled clinical visits, linking a patient to a specific doctor.
*   **appointment_details:** Captures granular visit logs, diagnoses, or check-in statuses.
*   **payment:** Records financial transactions, tracking billing statuses for completed appointments.

---

## 🛠️ Business Insights & SQL Analytics
*The following analytical queries demonstrate how the database can be used to extract meaningful hospital operations insights.*

### 1. Doctor Revenue Performance
*Business Goal: Identify which medical departments or doctors generate the highest revenue.*
```sql
SELECT 
    d.doctor_id,
    d.first_name,
    d.last_name,
    SUM(p.amount) AS total_revenue_generated,
    COUNT(a.appointment_id) AS total_appointments
FROM doctor d
JOIN appointment a ON d.doctor_id = a.doctor_id
JOIN payment p ON a.appointment_id = p.appointment_id
WHERE p.payment_status = 'Paid'
GROUP BY d.doctor_id, d.first_name, d.last_name
ORDER BY total_revenue_generated DESC;
```

### 2. Appointment Operational Efficiency (Views)
*Business Goal: Create an optimized view for front-desk receptionists to monitor daily schedules easily.*
```sql
CREATE VIEW v_daily_schedule AS
SELECT 
    a.appointment_id,
    a.appointment_date,
    a.appointment_time,
    CONCAT(d.first_name, ' ', d.last_name) AS doctor_name,
    ad.status AS appointment_status
FROM appointment a
JOIN doctor d ON a.doctor_id = d.doctor_id
JOIN appointment_details ad ON a.appointment_id = ad.appointment_id;
```

---

## 🚀 How to Deploy This Project
To replicate this database environment locally:

1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open **MySQL Workbench** or any SQL terminal.
3. Import and run the foundational schema script:
   ```sql
   SOURCE smarthealth_backup.sql;
