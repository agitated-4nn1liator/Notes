To establish relationships like one‑to‑many, many‑to‑many, and one‑to‑one in SQL, primary keys and foreign keys are used along with constraints to connect tables.
# One-to-Many
- One record in Table A can be linked to multiple records in Table B.
- For example, On department has many employees.

```sql
CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    Name VARCHAR(50),
    DepartmentID INT,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);
```
# Many-to-Many
- Records in Table A can be linked to many records in Table B, and vice versa.
- For example, Students can enroll in many courses, and each course can have many students.
- Implementation requires a junction (bridge) table.

```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50)
);

CREATE TABLE Courses (
    CourseID INT PRIMARY KEY,
    CourseName VARCHAR(50)
);

-- Junction table
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID INT,
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);
```
# One-to-One
- One record in Table A corresponds to exactly one record in Table B.
- For example, each employee has a unique profile.
- Implementation requires use of `UNIQUE` constraint.

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    Name VARCHAR(50)
);

CREATE TABLE EmployeeProfiles (
    ProfileID INT PRIMARY KEY,
    EmployeeID INT UNIQUE,
    Address VARCHAR(100),
    FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
);
```
