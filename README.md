# MySQL DDL Assignment

This repository contains the Data Definition Language (DDL) scripts for creating and modifying the relational database schema in MySQL Workbench.

---

## 📁 Repository Structure

* `DDL script SQL` — Contains all DDL SQL statements for creating tables, defining constraints, and performing structural alterations.
* `DDL_Execution_Report.pdf` — Contains screenshots and documentation verifying successful execution in MySQL Workbench.
* `README.md` — Project overview and setup instructions.

---

## 🛠️ Database Schema Summary

The database consists of three main entities with relational integrity:

* **`Departments Info`** — Stores department data.
  * Primary Key: `department id`
* **`Locations`** — Stores physical/branch locations.
  * Primary Key: `location id`
* **`Employees`** — Stores employee records.
  * Primary Key: `employee id`
  * Foreign Keys: `department id` (references `Departments Info`), `location id` (references `Locations`)
  * Key Constraints: `UNIQUE` emails, `CHECK` constraints on gender and salary.

---

## 💻 SQL Execution Commands

```sql
-- Step 1: Database Initialization
CREATE DATABASE IF NOT EXISTS employees db;
USE employees db;

-- Step 2: Parent Tables
CREATE TABLE IF NOT EXISTS Locations (
    location id INT AUTO_INCREMENT PRIMARY KEY,
    location name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS Departments Info (
    department id INT AUTO_INCREMENT PRIMARY KEY,
    department name VARCHAR(100) NOT NULL UNIQUE
);

-- Step 3: Employee Table with Foreign Keys & Constraints
CREATE TABLE IF NOT EXISTS Employees (
    employee id INT AUTO_INCREMENT PRIMARY KEY,
    employee name VARCHAR(100) NOT NULL,
    gender VARCHAR(10) CHECK (gender IN ('Male', 'Female', 'Other')),
    date of joining DATE NOT NULL,
    designation VARCHAR(200) NOT NULL,
    salary DECIMAL(10, 2) CHECK (salary > 0),
    department id INT,
    location id INT,
    email VARCHAR(150) UNIQUE NOT NULL,
    FOREIGN KEY (department_id) REFERENCES Departments_Info(department_id) ON DELETE SET NULL,
    FOREIGN KEY (location_id) REFERENCES Locations(location_id) ON DELETE SET NULL
);

-- Step 4: Verification
DESCRIBE Employees;
