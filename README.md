 HOSPITAL MANAGEMENT SYSTEM

A Relational Database Management Project Using MySQL


🚀 Project Overview

The Hospital Management System is a structured and relational database project developed using MySQL to simplify and organize essential hospital operations. The system is designed to maintain and manage critical healthcare information, including patient records, doctor profiles, medical departments, appointments, room allocations, admissions, billing transactions, and prescriptions.

This project focuses on building an efficient database architecture using relational database principles, ensuring data consistency, meaningful relationships, and easy information retrieval. It demonstrates the practical implementation of SQL concepts through real-world hospital management scenarios.

The project transforms complex hospital record management into an organized database solution using advanced SQL operations and database objects.

🎯 Project Vision

To design a reliable and well-structured hospital database that demonstrates how relational database technology can improve information organization, data accessibility, and operational management in a healthcare environment.

✨ Core Functionalities

Module

Description

🧑 Patient Management

Maintains patient personal and medical records

👨‍⚕️ Doctor Management

Stores doctor profiles and specialization details

🏢 Department Management

Organizes hospital departments and locations

📅 Appointment Management

Maintains patient-doctor appointment schedules

🛏️ Room Management

Tracks room types, charges, and availability

🏥 Admission Management

Records patient admissions and discharge details

💳 Billing Management

Maintains billing amounts and payment status

💊 Prescription Management

Stores prescribed medicines and dosage details

🛠️ Technology Stack

Database: MySQL

Query Language: SQL

Database Tool: MySQL Workbench

Database Architecture: Relational Database Management System (RDBMS)

🗄️ Database Architecture

The database consists of eight interconnected tables designed to maintain structured hospital information.

Database Schema

Department – Hospital department information.

Doctor – Doctor profiles and department references.

Patient – Patient demographic and contact information.

Room – Room details, charges, and availability.

Appointment – Patient and doctor appointment records.

Admission – Patient admission and room allocation records.

Billing – Financial transactions and payment information.

Prescription – Doctor-prescribed medicines and dosage details.

Database Relationships

One department can have multiple doctors.

One patient can have multiple appointments.

One doctor can handle multiple appointments.

Patients can have admission and billing records.

Doctors can issue multiple prescriptions.

Room records are connected to patient admission records.

⚡ Advanced SQL Implementation

This project demonstrates practical SQL implementation through the following concepts:

1. Database & Table Creation

CREATE DATABASE

CREATE TABLE

AUTO_INCREMENT

Data Types and Constraints

2. Data Manipulation (CRUD Operations)

INSERT – Add new records.

SELECT – Retrieve information.

UPDATE – Modify existing records.

DELETE – Remove records.

3. Database Relationships

PRIMARY KEY

FOREIGN KEY

UNIQUE Constraint

Relational Table Design

4. SQL Joins
Implemented JOIN queries to retrieve meaningful information from multiple related tables, including patient appointments, doctor departments, billing details, and room allocation.

5. Aggregate Functions

COUNT() – Calculate total records.

SUM() – Calculate paid and pending amounts.

6. Views
Created PatientAppointmentDetails to simplify access to combined patient and doctor appointment information.

7. Stored Procedures
Implemented GetPatientDetails() to retrieve patient records through a reusable stored procedure.

8. Triggers
Implemented CheckPatientAge as a BEFORE INSERT trigger to prevent invalid patient ages from entering the database.

📊 Key Database Reports

The project includes SQL queries to generate useful hospital management reports:

Total number of registered patients.

Total number of doctors.

Total scheduled appointments.

Available hospital rooms.

Pending patient bills.

Total paid revenue.

Total pending payment amount.

Patient appointment details.

Doctor and department information.

📁 Project Structure

Hospital-Management-System/
│
├── hospital_management.sql
│
└── README.md

▶️ Installation & Execution

Step 1: Install MySQL Server and MySQL Workbench.

Step 2: Open MySQL Workbench and create a new SQL query tab.

Step 3: Import or paste the hospital_management.sql source code.

Step 4: Execute the SQL script to create the database, tables, and sample records.

Step 5: Run SELECT queries to verify database records and generated reports.

💡 What Makes This Project Valuable?

This project demonstrates the practical application of database engineering concepts in a real-world healthcare management scenario.

It highlights the ability to:

Design relational database structures.

Establish meaningful table relationships.

Write optimized and structured SQL queries.

Retrieve information using multiple-table joins.

Implement database automation using triggers.

Create reusable database logic using stored procedures.

Generate reports using aggregate functions.

🔮 Future Enhancements

The database can be extended into a complete hospital management application by integrating:

Web-based Admin Dashboard.

Patient and Doctor Login Authentication.

Online Appointment Booking.

Automated Billing System.

Medical History Tracking.

Backend Integration using Java, Python, or Node.js.

👨‍💻 Developer

Ajeet Upadhyay

Aspiring Software Developer | SQL & Database Management Enthusiast

⭐ Project Highlights

Project Name: Hospital Management System

Project Type: Database Management System

Database: MySQL

Core Skills: SQL | RDBMS | Database Design | Joins | Views | Stored Procedures | Triggers

Project Goal: Building a structured and efficient relational database for hospital operations.
