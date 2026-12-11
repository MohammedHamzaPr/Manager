Staff Management System

A Python Desktop Application for Employee Data Management

Overview

Staff Management System is a desktop application developed using Python to simplify employee information management through a graphical user interface.

The application provides an organized environment for managing employee records, including personal information, job details, contact information, recruitment dates, and educational qualifications.

It integrates Tkinter for the graphical interface with an SQL database for storing and retrieving employee records.

Features

* Employee Management: Add and manage employee information.
* Employee Records Display: View employee data in an organized table.
* Database Integration: Store and retrieve records using SQL.
* Input Validation: Validate required fields and prevent duplicate email addresses and phone numbers.
* Employee Information: Manage names, ages, jobs, gender, emails, phone numbers, addresses, and qualifications.
* Recruitment Tracking: Record employee recruitment dates.
* Delete Records: Remove employee records using their unique ID.
* Update Interface: Includes an interface for employee record update operations.
* Data Reset: Clear input fields and refresh displayed records.
* Desktop GUI: Built with Tkinter and ttk widgets.

Technologies Used

Technology	Purpose
Python	Core programming language
Tkinter	Desktop GUI
ttk	Table and interface components
SQL	Database operations
SQLite-compatible DB API	Database interaction
datetime	Recruitment date handling

Employee Data Fields

The system manages the following information:

Field	Description
ID	Unique employee identifier
Name	Employee full name
Age	Employee age
Job	Job title
Email	Email address
Gender	Employee gender
Address	Residential address
Degree	Educational qualification
Recruitment	Recruitment date
Phone Number	Employee contact number

Project Structure

Staff-Management/
│
├── main.py
│
├── Library.py
│
├── SQL.py
│
├── ICON.ico
│
└── README.md

Installation

Clone the repository:

git clone YOUR_REPOSITORY_URL

Navigate to the project directory:

cd Staff-Management

Install the required dependencies if they are not already available.

The project uses Python’s built-in Tkinter interface and a database module configured in SQL.py.

Running the Application

Run the main Python file:

python main.py

Application Interface

The application provides a desktop dashboard containing:

* Employee information input fields.
* Employee records table.
* Add, Delete, Update, and Clear controls.
* A structured view of stored employee information.

Learning Objectives

This project demonstrates practical experience with:

* Python desktop application development.
* GUI design using Tkinter.
* SQL database integration.
* CRUD operations (Create, Read, Update, Delete).
* Form validation and data handling.
* Working with structured employee records.
* Organizing Python application components.

Future Improvements

Potential improvements include:

* Complete employee update functionality.
* Search and filtering capabilities.
* Advanced input validation.
* Employee profile management.
* Exporting employee records to CSV or Excel.
* Improved database architecture.
* User authentication and access control.

Author

Mohammed Hamza

Software Developer | Python Developer

* GitHub: MohammedHamzaPr
* Telegram: @lw_w7

⸻

Developed by Mohammed Hamza
