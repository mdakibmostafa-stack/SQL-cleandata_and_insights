# BRACU Database Cleanup & Insights

A university database management system for **BRAC University** — part of the MIS443 group project (Section 1, Group 1). This project cleans, normalizes, and analyzes a Microsoft SQL Server database to derive actionable academic and administrative insights.

## Features

- **Data Cleaning & Normalization**: Removes duplicates, standardizes phone numbers, converts string-based date columns to proper `DATE` types, enforces primary/foreign key constraints, and normalizes the schema to 2NF.
- **Analytical SQL Queries**: 13 business intelligence queries covering:
  - Revenue tracking by department
  - Student academic risk detection (low CGPA + excessive absences)
  - Curriculum performance (dead courses with no enrollments)
  - Library borrowing trends
  - Cross-departmental research collaboration
  - Financial hardship among top students
  - Grading without payment detection

## Database Schema

The database includes the following key tables after cleanup:

| Table | Description |
|---|---|
| `Students` | Student demographic and academic records |
| `Faculty` | Faculty member information |
| `Courses` | Course catalog |
| `Sections` | Course sections with faculty assignments |
| `Enrollments` | Student enrollment records |
| `Attendance` | Daily attendance tracking |
| `Grades` | Final grade outcomes |
| `Fees` | Tuition and fee records |
| `Payments` | Payment transaction history |
| `LibraryBooks` / `BookIssues` | Library management |
| `ResearchProjects` / `ProjectMembers` | Research tracking |
| `Departments` / `Buildings` / `Rooms` | Institutional structure |

## Requirements

- **Microsoft SQL Server** 2016 or later (for database restoration)
- **SQL Server Management Studio (SSMS)** — recommended for running scripts
- **Git LFS** — required to clone the database backup file

## Setup

```bash
# Clone with Git LFS
git lfs clone https://github.com/mdakibmostafa-stack/SQL-cleandata_and_insights.git
```

1. **Restore the database** from `BRACU(After Cleanup)` in SSMS:
   - Right-click **Databases** → **Restore Database**
   - Select **Device** → browse for the file
   - Name the database `BRACU`
   - Note: this file has **no file extension** but is a SQL Server native backup

2. **Run the cleanup script** (if starting from a fresh backup):
   - Open `Data_Cleaning_Queries_Final.txt` in SSMS
   - Execute against the `BRACU` database

3. **Run the analytical queries**:
   - Open `Report Queries.txt`
   - Execute each query to generate insights

## Files

| File | Description |
|---|---|
| `BRACU(After Cleanup)` | SQL Server database backup (~20 MB, tracked via Git LFS) |
| `Data_Cleaning_Queries_Final.txt` | Full normalization and cleanup script (718 lines) |
| `Report Queries.txt` | 13 analytical SQL queries with business context |
| `ERD.docx` | Entity Relationship Diagram |
| `Project Report_Group1_Section 1.pdf` | Final project report |

## Sample Queries

**Student Engagement Risk Audit** — identifies students with zero attendance and no exam results:
```sql
SELECT s.student_id, s.name, s.email, d.dept_name
FROM dbo.Students s
JOIN dbo.Departments d ON s.dept_id = d.dept_id
LEFT JOIN dbo.Attendance a ON s.student_id = a.student_id
LEFT JOIN dbo.ExamResults er ON s.student_id = er.student_id
WHERE a.attendance_id IS NULL AND er.result_id IS NULL;
```

**Departmental Revenue Performance** — revenue per enrollment by department:
```sql
SELECT TOP 5 d.dept_name AS Department_Category,
       ISNULL(de.Total_Enrollments, 0) AS Total_Enrollments,
       ISNULL(dr.Total_Revenue, 0) AS Total_Revenue,
       ISNULL(dr.Total_Revenue, 0) / NULLIF(ISNULL(de.Total_Enrollments, 0), 0) AS Avg_Revenue_Per_Enrollment
FROM dbo.Departments d
LEFT JOIN ... -- see Report Queries.txt for full query
ORDER BY Total_Revenue DESC;
```

## Project Details

- **Course**: MIS443 (Database Management Systems)
- **Section**: 1
- **Group**: 1
- **Term**: Fall 2025
- **University**: BRAC University

## License

This project is submitted as academic coursework. All rights reserved to the project team.
