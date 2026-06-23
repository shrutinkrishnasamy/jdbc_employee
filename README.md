# Employee Management System

A simple Java JDBC-based Employee Management System that performs CRUD (Create, Read, Update, Delete) operations using Oracle Database.

## Features

* Add a new employee
* Update employee details
* Fetch a single employee record
* Fetch all employee records
* Delete an employee
* JDBC database connectivity
* Layered architecture (Bean, DAO, Service, Main)

## Project Structure

```
src/
├── in.kce.bean
│   └── Employee.java
├── in.kce.dao
│   └── EmployeeDAO.java
├── in.kce.service
│   └── EmployeeService.java
├── in.kce.util
│   └── DBUtil.java
└── in.kce.main
    └── TestEmployee.java
```

## Technologies Used

* Java
* JDBC
* Oracle Database
* Eclipse IDE
* Git & GitHub

## Database Table

```sql
CREATE TABLE employee2 (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(50),
    designation VARCHAR2(50)
);
```

## How to Run

1. Clone the repository.
2. Open the project in Eclipse.
3. Configure Oracle JDBC Driver.
4. Update database credentials in `DBUtil.java`.
5. Run `TestEmployee.java`.

## Sample Menu

```
===== Employee Management System =====
1. Store Employee
2. Update Employee
3. Fetch One Employee
4. Fetch All Employees
5. Delete Employee
6. Exit
```

## Author

Shrutin Krishnasamy

## GitHub Repository

https://github.com/shrutinkrishnasamy/jdbc_employee
