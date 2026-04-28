# 🎓 University Portal Management System

A console-based university management system built with **Python** and **Microsoft SQL Server**. Manage students, faculty, courses, enrollments, grades, and attendance through an interactive menu.

---

## ✨ Features

- **Department Management** — Add, update, delete, view departments; see student & faculty counts per department
- **Student Management** — Full CRUD with soft-delete (deleted students are archived automatically via SQL trigger)
- **Faculty Management** — Full CRUD with soft-delete archive via SQL trigger
- **Course Management** — Manage courses and view enrolled students via stored procedure
- **Enrollment Management** — Enroll/drop students from courses, update enrollments
- **Grades Management** — Assign, update, delete, and view grades by course
- **Attendance Management** — Mark and view attendance by student or course

---

## 🗄️ Database Schema

| Table | Description |
|-------|-------------|
| `Departments` | University departments |
| `Students` | Student records |
| `FacultyMember` | Faculty/teacher records |
| `Courses` | Course catalog |
| `Enrollments` | Student-course enrollment records |
| `Grades` | Grade records per enrollment |
| `Attendance` | Daily attendance per student per course |
| `Deleted_students` | Archive of deleted students (auto-populated via trigger) |
| `Deleted_faculty_members` | Archive of deleted faculty (auto-populated via trigger) |

**Triggers:**
- `s1` — Automatically archives a student record to `Deleted_students` on delete
- `f1` — Automatically archives a faculty record to `Deleted_faculty_members` on delete

**Stored Procedure:**
- `students_in_courses` — Returns all students enrolled in a given course by name

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.x |
| Database | Microsoft SQL Server (SQLEXPRESS) |
| DB Driver | pyodbc |
| Auth | Windows Trusted Connection |

---

## ⚙️ Requirements

- **Python 3.x**
- **Microsoft SQL Server** (Express or full edition)
- **pyodbc** library

---

## 🚀 Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/hamzakhan220/university-management-system.git
cd university-management-system
```

**2. Install dependencies**
```bash
pip install pyodbc
```

**3. Set up the database**
- Open **SQL Server Management Studio (SSMS)**
- Run the full script in `Database_Structure.sql` to create the database, tables, triggers, and stored procedure

**4. Configure your server name**
- Open `main.py`
- Find this line at the top and update it:
```python
SERVER = 'YOUR_SERVER_NAME\\SQLEXPRESS'   # <-- Change this
```
- Replace with your actual SQL Server instance name (e.g. `DESKTOP-XXXX\\SQLEXPRESS` or `localhost\\SQLEXPRESS`)
- You can find your server name in SSMS when you connect

**5. Run the application**
```bash
python main.py
```

---

## 📁 Project Structure

```
university-management-system/
│
├── main.py                   # Main application — all functions and menus
├── Database_Structure.sql    # SQL script to set up the full database
└── README.md
```

---

## 🐛 Bug Fixes (from original version)

- **Enrollment menu** was calling `add_student()` and `delete_student()` instead of `add_enrollment()` and `delete_enrollment()`
- **Update Enrollment** function existed but was missing from the menu — now added
- **Hard-coded server name** replaced with a configurable variable at the top of the file
- **Connection errors** now show a helpful message instead of crashing silently

---

## 👨‍💻 Author

**Hamza Khan**
BS Computer Science — Superior University, Gold Campus
📧 su92-bscsm-f23-299@superior.edu.pk
🔗 [GitHub](https://github.com/hamzakhan220)
