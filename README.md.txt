# Clinic DBMS Project

## Project Description
This project is a simple database system designed to manage clinic appointments between patients and doctors. 
It maintains records of patients, doctors, departments, appointments, and billing information.

## Entities
- Patient
- Doctor
- Department
- Appointment
- Bill

## Relationships
- One Department has many Doctors
- One Patient can book many Appointments
- One Doctor attends many Appointments
- Each Appointment generates one Bill

## How to Run
1. Run schema.sql
2. Run insert_data.sql
3. Run queries.sql
4. Run transaction.sql