# hospital-appointments-sql-analysis (SQL Porfolio Project)
SQL queries and business insights from hospital appointment data
Project Overview
This project demonstrates SQL skills applied to hospital appointment data:
- Collecting raw data on Kaggle
- Creating a relational database in MySQL
- Cleaning and standardizing the data
- Handling missing values
- Using temporary tables to avoid tampering with the original dataset ( Doctors_temp, Patients_temp, Appointments_temp, department_temp, bedrecords_temp, beds_temp, ward_temp, helpers_temp, medicalrecord_temp, nurse_temp, room_temp, roomrecords_temp, staffshift_temp, surgeryrecords_temp) 
- Writing SQL queries to generate insights
- Answering real business questions

Workflow
1. 	Data Collection – Kaggle dataset imported into MySQL.
2. 	Database Creation – Tables for Doctors, Patients, Appointments, Payments, bedrecords, beds, wards, helpers, medicalrecords, nurse, rooms, roomrecords, staffshift, surgeryrecords  .
3. 	Data Cleaning – Removed duplicates, standardized formats, handled nulls.
4. 	Temporary Tables – Used  for safe analysis.
5. 	SQL Queries – Extracted insights on appointments, revenue, patient behavior

   STEPS IN THE PROJECT

### 1. Data Collection
- Downloaded dataset from Kaggle (CSV format).
- Explored the structure: Doctors, Patients, Appointments, Payments, bedrecords, beds, wards, helpers, medicalrecords, nurse, rooms, roomrecords, staffshift, surgeryrecords 

### 2. Database Creation
- Created a new MySQL database: `HospitalManagementSystem_db`.
- Designed tables: Doctor, Patients, Appointments, Payments, bedrecords, beds, wards, helpers, medicalrecords, nurse, rooms, roomrecords, staffshift, surgeryrecords 
- Imported Kaggle CSV data into MySQL tables.

### 3. Data Cleaning
- Removed duplicates.
- Standardized column names (e.g., `doct_Id`, `patient_Id`, `appointment_Date`).
- Converted dates into proper `DATE` format.
- Normalized payment methods (e.g., "Cash", "Card", "Transfer").

### 4. Using Temporary Tables
To protect the original tables, I created **temporary tables** for cleaning and analysis:

CREATE TEMPORARY TABLE appointment_temp AS
SELECT *
FROM Appointments;
•	All cleaning (null handling, standardization) was done on appointment_temp.
•	The original Appointments table remained untouched.
•	This demonstrates safe data handling practices.
5. Handling Nulls
•	Checked for missing values in patient info and appointment records.
•	Replaced nulls with defaults where appropriate (e.g., unknown payment → "Not Specified").

### Creating Full Name
To make reporting clearer, I joined `first_name` and `last_name` into a single `full_name` column:


6. Generating Insights (SQL Queries)
•	Appointments per day

SELECT appointment_Date, COUNT(*) AS total_appointments
FROM appointment_temp
GROUP BY appointment_Date;
•	Appointments per doctor with doctor name

SELECT d.name AS doctor_name, COUNT(*) AS total_appointments
FROM appointment_temp a
JOIN Doctors d ON a.doct_Id = d.doct_Id
GROUP BY d.name;
•	Monthly appointments with month name

SELECT YEAR(appointment_Date) AS year,
       MONTHNAME(appointment_Date) AS month_name,
       COUNT(*) AS total_appointments
FROM appointment_temp
GROUP BY year, month_name;
8. Business Questions Answered
•	 How many appointments occur per day? → appointments varies per day with 155 appointments on mondays(the busiest) to friday 129 appointments the least busiest.
•	Which doctor sees the most patients? → Dr. 'Dr. Raza Hasnain' with 426 appointments.
•	 Which month generates the highest revenue? → December, with 166,127 total revenue.
•	 Which doctors have more than 5 unique patients? → Dr. Raza Hasnain, Dr. Waqas Javed, Dr. Muhammad Imran, Dr. Najeeb Basir, Dr. Tahir Hamid, Dr. Muhammad Saleem Ahmad Siddiqui, Dr. Kamran Ahmed, Dr. Hanif Kamal, Dr. Sheikh M. Ilyas.
 Insights & Impact
•	Identified busiest doctors and days → helps with staff scheduling.
•	Found revenue trends by month → supports financial planning.
•	Analyzed patient behavior → guides retention strategies.
•	Highlighted cancellation patterns → improves service quality
