# Hospital Management System

**File:** `Project 2.ipynb`

## Overview
A Python-based Hospital Management System with three subsystems for managing patients, doctors, and appointments, using JSON file storage and pandas for data analysis.

## Key Features
- **PatientSystem** — Create, Read, Update, Delete (CRUD) patient records
- **DoctorSystem** — Manage doctor profiles and availability
- **AppointmentSystem** — Schedule and track appointments

## Technical Details
- **Storage:** JSON files for persistent data
- **Analysis:** pandas DataFrames for querying and reporting
- **Visualization:** matplotlib charts for hospital statistics
- **Joins:** Merged patients + appointments + doctors tables for comprehensive reports

## Architecture
Three-subsystem design allowing independent management of each entity while supporting cross-entity queries (e.g., all appointments for a specific doctor).
