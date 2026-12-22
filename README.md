# Student Management Database (Oracle SQL)

Final Lab Project: Database Systems | Sahiwal Campus

A relational database for managing departments, students, courses and enrollments, built from scratch in Oracle SQL. The project demonstrates table design, constraints, referential integrity, aggregate queries, views and design decisions for real-world edge cases.

---

## Tools Used

- Oracle Database
- Oracle SQL Developer
- Microsoft Word (project report)

---

## Database Design

### Tables

| Table | Columns | Primary Key | Foreign Key(s) |
|---|---|---|---|
| `DEPARTMENTS` | Department_ID, Department_Name, Location | Department_ID | none |
| `STUDENTS` | Student_ID, Student_Name, Email, Age, Department_ID (plus Contact_Number added later) | Student_ID | Department_ID -> DEPARTMENTS |
| `COURSES` | Course_ID, Course_Name, Credit_Hours, Department_ID | Course_ID | Department_ID -> DEPARTMENTS |
| `ENROLLMENTS` | Enrollment_ID, Student_ID, Course_ID, Marks, Enrollment_Date | Enrollment_ID | Student_ID -> STUDENTS, Course_ID -> COURSES |

### Relationships (all One-to-Many)

| Parent | Child | Linking Column |
|---|---|---|
| DEPARTMENTS | STUDENTS | Department_ID |
| DEPARTMENTS | COURSES | Department_ID |
| STUDENTS | ENROLLMENTS | Student_ID |
| COURSES | ENROLLMENTS | Course_ID |

```
DEPARTMENTS (Department_ID)
