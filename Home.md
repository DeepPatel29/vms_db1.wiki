# Vehicle Management System - Git Wiki

## Project Overview
The **Vehicle Management System** is a comprehensive backend solution developed by **Aviato** for managing vehicle maintenance and service operations. Built using **Oracle SQL**, this system handles various data related to roles, users, customers, vehicles, employees, appointments, services, inventory, invoices, payments, and audit logs. The system leverages **triggers**, **functions**, **procedures**, and **test blocks** to maintain data integrity, automate processes, and ensure proper functionality.

This wiki serves as the guide for setting up, contributing to, and maintaining the project, with detailed instructions on repository structure, usage, and troubleshooting.

---

## Table of Contents
1. [Repository Structure](#repository-structure)
2. [Prerequisites](#prerequisites)
3. [Setup Instructions](#setup-instructions)
4. [Running the Application](#running-the-application)
5. [Testing](#testing)
6. [Contributing](#contributing)
7. [Troubleshooting](#troubleshooting)
8. [Documentation](#documentation)
9. [License](#license)

---

## Repository Structure
The repository consists of the following files:

- **Schema.sql**: Defines the database schema, including tables (e.g., ROLE, USER_TABLE, CUSTOMER, VEHICLE, APPOINTMENT, SERVICE, INVENTORY, INVOICE, PAYMENT, AUDIT_LOG), sequences, relationships, and constraints.
- **Triggers.sql**: Contains triggers for maintaining data integrity and auditing. Examples include preventing duplicate invoices (`trg_prevent_duplicate_invoices`), auto-generating invoices (`trg_auto_generate_invoice`), and logging changes (`trg_user_audit`, `trg_inventory_audit`).
- **Functions.sql**: Includes reusable functions like `role_functions.get_role_name` and `inventory_function_pkg.check_low_stock`.
- **Procedures.sql**: Defines complex operations through stored procedures such as `user_procedures.add_user`, `appointment_procedures.schedule_appointment`, and `invoice_pkg.generate_invoice`.
- **TestBlocks.sql**: Provides PL/SQL test blocks to validate the system’s functionality across various use cases.
- **README.md**: Offers an overview of the project, setup instructions, and usage guidelines.

plaintext
vehicle-management-system/
├── Schema.sql
├── Triggers.sql
├── Functions.sql
├── Procedures.sql
├── TestBlocks.sql
└── README.md


Prerequisites
-------------

To work with this project, ensure you have the following:

*   **Oracle SQL Database**: Oracle Database Express Edition (XE) or a compatible version (e.g., 19c or later).
    
*   **SQL Client**: Tools like SQL\*Plus, SQLcl, or Oracle SQL Developer for executing scripts.
    
*   **Git**: For cloning and managing the repository.
    
*   **Basic SQL Knowledge**: Familiarity with PL/SQL, triggers, procedures, and cursors.
    
*   **Optional**: A text editor (e.g., VS Code) for editing SQL scripts.
    

Setup Instructions
------------------

Follow these steps to set up the project locally:

1.  git clone https://github.com/your-username/vehicle-management-system.gitcd vehicle-management-system
    
2.  **Set Up Oracle Database**:
    
    *   Install Oracle Database Express Edition or connect to an existing Oracle server.
        
    *   Create a user/schema with sufficient privileges (e.g., CREATE TABLE, CREATE TRIGGER, CREATE PROCEDURE).
        
    *   CREATE USER vehicle\_admin IDENTIFIED BY password;GRANT CONNECT, RESOURCE, CREATE SESSION TO vehicle\_admin;
        
3.  **Execute SQL Scripts**:
    
    *   Connect to your Oracle database using SQL\*Plus, SQLcl, or SQL Developer.
        
    *   sqlplus vehicle\_admin/password @Schema.sqlsqlplus vehicle\_admin/password @Triggers.sqlsqlplus vehicle\_admin/password @Functions.sqlsqlplus vehicle\_admin/password @Procedures.sqlsqlplus vehicle\_admin/password @TestBlocks.sql
        
    *   Alternatively, in SQL Developer, open and execute each file sequentially.
        
4.  **Verify Setup**:
    
    *   SELECT \* FROM user\_tables;SELECT \* FROM user\_triggers;SELECT \* FROM user\_procedures;
        
    *   Run the test blocks in TestBlocks.sql to confirm functionality.
        

Running the Application
-----------------------

The backend is a database-driven system, so "running" involves interacting with the database via SQL scripts or a frontend application (not included in this repository). To use the system:

1.  **Execute Procedures**:
    
    *   Use procedures like customer\_procedures.add\_customer or appointment\_procedures.schedule\_appointment to perform operations.
        
    *   EXEC customer\_procedures.add\_customer('John Doe', '1234567890', 'john@example.com', '123 Main St', v\_cust\_id);
        
2.  **Test Use Cases**:
    
    *   Run the test blocks in TestBlocks.sql to simulate real-world scenarios, such as user authentication or invoice generation.
        
    *   SET SERVEROUTPUT ON;@TestBlocks.sql
        
3.  **Monitor Audit Logs**:
    
    *   SELECT audit\_id, user\_name, tablename, action, oldValue, newValue, Updated\_atFROM AUDIT\_LOGORDER BY Updated\_at DESC;
        

Testing
-------

The TestBlocks.sql file includes comprehensive test cases to validate the system. Key use cases include:

*   **User Authentication**: Tests email/password validation and role-based access (Admin vs. Sales Representative).
    
*   **Service and Invoice Generation**: Simulates updating a service to 'Completed' and checks for auto-generated invoices via trg\_auto\_generate\_invoice.
    
*   **Admin Tasks**: Tests inventory updates and value calculations using inventory\_pkg.update\_inventory and inventory\_function\_pkg.get\_inventory\_value.
    
*   **Sales Representative Tasks**: Validates appointment dates and retrieves invoice totals.
    
*   **Inventory Management**: Updates inventory and checks low stock warnings via trg\_inventory\_qty\_warning.
    
*   **Customer Journey**: Simulates adding a customer, vehicle, appointment, service, invoice, and payment, with exception handling.
    

To run tests:

SET SERVEROUTPUT ON;
@TestBlocks.sql

Review the DBMS\_OUTPUT messages for success or error details. Ensure sample data exists in tables (as defined in Schema.sql) to avoid NO\_DATA\_FOUND errors.

Contributing
------------

We welcome contributions to enhance the Vehicle Management System. To contribute:

1.  **Fork the Repository**:
    
    *   Create a fork on GitHub and clone it locally.
        
2.  git checkout -b feature/your-feature-name
    
3.  **Make Changes**:
    
    *   Add or modify SQL scripts (e.g., new triggers, procedures, or test cases).
        
    *   Ensure scripts are compatible with Oracle SQL and follow the existing structure.
        
    *   Update README.md or this wiki if necessary.
        
4.  **Test Changes**:
    
    *   Run existing test blocks and add new ones in TestBlocks.sql to validate your changes.
        
    *   Check for errors using DBMS\_OUTPUT or SQL Developer.
        
5.  git commit -m "Add feature: your-feature-name"git push origin feature/your-feature-name
    
6.  **Submit a Pull Request**:
    
    *   Open a pull request on GitHub, describing your changes and referencing any related issues.
        
    *   Ensure your code passes all tests and adheres to the project’s coding standards.
        

**Coding Standards**:

*   Use clear, descriptive names for triggers, functions, and procedures (e.g., trg\_prevent\_duplicate\_invoices).
    
*   Include error handling in PL/SQL blocks (e.g., EXCEPTION WHEN OTHERS THEN).
    
*   Add comments to explain complex logic.
    
*   Test all changes thoroughly to avoid breaking existing functionality.
    

Troubleshooting
---------------

Common issues and solutions:

*   **ORA-20001 to ORA-20005 Errors**:
    
    *   These are custom errors from triggers (e.g., trg\_prevent\_duplicate\_invoices).
        
    *   Check the error message for details (e.g., duplicate invoice detected) and verify input data.
        
    *   Example: For ORA-20003: No appointment found, ensure the APPOINTMENT table has a record for the given service\_id.
        
*   **ORA-02291: Foreign Key Violation**:
    
    *   Occurs when inserting data without corresponding parent records (e.g., adding an APPOINTMENT without a CUSTOMER).
        
    *   Solution: Insert parent records first or check foreign key constraints in Schema.sql.
        
*   **ORA-04098: Trigger is Invalid**:
    
    *   Indicates a compilation error in a trigger.
        
    *   SELECT \* FROM user\_errors WHERE name = 'TRIGGER\_NAME';
        
    *   Fix syntax errors and recompile: ALTER TRIGGER trigger\_name COMPILE;.
        
*   **No Data Found in Test Blocks**:
    
    *   Ensure sample data exists in tables (as provided in Schema.sql).
        
    *   Solution: Re-run Schema.sql to populate tables or manually insert required records.
        
*   **Permission Issues**:
    
    *   GRANT CONNECT, RESOURCE, CREATE SESSION TO vehicle\_admin;
        

For further assistance, check the Oracle documentation or create an issue in the repository.

Documentation
-------------

Additional documentation is available in:

*   README.md: High-level project overview and setup instructions.
    
*   TestBlocks.sql: Detailed test cases with comments explaining each use case.
    
*   **Inline Comments**: Triggers, functions, and procedures include comments describing their purpose and logic.
    
*   **Schema.sql**: Comments on table structures and relationships.
    

For a deeper understanding, review the triggers in Triggers.sql (e.g., trg\_auto\_generate\_invoice) and procedures in Procedures.sql (e.g., invoice\_pkg.generate\_invoice).

This wiki is maintained by the **Aviato** team. For questions or suggestions, please open an issue or contact the repository maintainers.