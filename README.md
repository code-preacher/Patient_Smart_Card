# Patient Smart Card (Automated Healthcare System)

Keeps patient records and treatment history for a healthcare provider.

## Features

- Admins manage doctors, specializations, treatment types and patients
- Doctors view patients and their treatment history
- Patients view their own treatment history and doctors

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Patient_Smart_Card.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `doctor/extract_here.zip`, `patient/extract_here.zip`.
4. Create a MySQL database named `smartcard` and import `sql/smartcard.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Patient_Smart_Card/`.

## Database tables

`doctor`, `login`, `patient`, `specialization`, `treatment`, `treatment_history`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `doctor/` | Doctor pages |
| `library/` | Helper functions |
| `patient/` | Patient pages |
| `sql/` | Database file |
