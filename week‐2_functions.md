## **Functions Documentation:**

**ROLE Table Functions (in role_functions package)**

**get_role_name**

- **What it does**: Gets the name of a role using its ID.
- **Input**: p_role_id (NUMBER) - The ID of the role (e.g., 1 or 99).
- **Output**: VARCHAR2 - The role name (e.g., 'Admin') or an error if not found.
- **Result**:
  - Success: Shows the role name (e.g., for role_id 1, returns 'Admin').
  - Failure: Error if role doesn’t exist (e.g., for role_id 99, shows 'ORA-20010: No role found for role_id: 99').

**USER_TABLE Functions (in user_functions package)**

**get_user_role**

- **What it does**: Finds the role name for a user based on their ID.
- **Input**: p_user_id (NUMBER) - The ID of the user (e.g., 1 or 99).
- **Output**: VARCHAR2 - The role name (e.g., 'Admin') or an error if not found.
- **Result**:
  - Success: Shows the user’s role (e.g., for user_id 1, returns 'Admin').
  - Failure: Error if user or role doesn’t exist (e.g., for user_id 99, shows 'ORA-20012: No user or role found for user_id: 99').

**AUDIT_LOG Functions (in audit_functions package)**

**get_latest_audit_time**

- **What it does**: Gets the latest update time from audit logs for a specific table.
- **Input**: p_tablename (VARCHAR2) - The name of the table (e.g., 'USER_TABLE', 'ROLE', or 'Customer').
- **Output**: TIMESTAMP - The latest timestamp (e.g., '2025-03-18 10:00:00') or an error if no logs exist.
- **Result**:
  - Success: Shows the latest time (e.g., for 'USER_TABLE', returns '2025-03-18 10:00:00'; for 'ROLE', returns '2025-03-18 12:00:00').
  - Failure: Error if no logs for the table (e.g., for 'Customer', shows 'ORA-20014: No audit logs found for table: Customer').
---
**CUSTOMER Table Functions (in customer_functions package)**

**get_customer_count**

- **What it does:** Returns the total number of customers in the CUSTOMER table.
- **Input:** None.
- **Output:** NUMBER - The total count of customers (e.g., 3).
- **Result:**
  - Success: Returns the total number of customers (e.g., 3).
  - Failure: N/A (This function always returns a count).

**validate_customer_email**

- **What it does:** Checks if a given email is unique in the CUSTOMER table.
- **Input**: p_email (VARCHAR2) - The email to check for uniqueness (e.g., '<john@example.com>').
- **Output:** BOOLEAN - TRUE if the email is unique, FALSE if it is not.
- **Result:**
  - Success: Returns TRUE if the email is unique (e.g., '<john@example.com>' is unique).
  - Failure: Returns FALSE if the email already exists in the table.

&nbsp;

**VEHICLE Table Functions (in vehicle_functions package)**

**get_vehicle_count**

- **What it does:** Returns the number of vehicles associated with a specific customer.
- **Input:** p_cust_id (NUMBER) - The ID of the customer (e.g., 1).
- **Output:** NUMBER - The count of vehicles for the specified customer (e.g., 2).
- **Result:**
  - Success: Returns the number of vehicles for the customer (e.g., 2 for cust_id 1).
  - Failure: N/A (This function always returns a count).

**get_vehicle_age**

- **What it does:** Calculates the age of a vehicle based on its manufacturing year.
- **Input:** p_year (NUMBER) - The year of manufacture of the vehicle (e.g., 2020).
- **Output:** NUMBER - The age of the vehicle in years (e.g., 3).
- **Result:**
  - Success: Returns the age of the vehicle (e.g., 3 years for a vehicle manufactured in 2020).
  - Failure: N/A (This function always returns an age based on the current year).

&nbsp;

**APPOINTMENT Table Functions (in appointment_functions package)**

**get_appointment_count**

- **What it does:** Returns the number of appointments scheduled for a specific customer.
- **Input: p_cust_id (NUMBER) -** The ID of the customer (e.g., 1).
- **Output:** NUMBER - The count of appointments for the specified customer (e.g., 2).
- **Result:**
  - Success: Returns the number of appointments for the customer (e.g., 2 for cust_id 1).
  - Failure: N/A (This function always returns a count).

**is_appointment_valid**

- **What it does:** Checks if a given appointment date is valid (e.g., not in the past).
- **Input: p_app_date (DATE) -** The date of the appointment to validate (e.g., TO_DATE('2023-10-15', 'YYYY-MM-DD')).
- **Output:** BOOLEAN - TRUE if the appointment date is valid, FALSE if it is not.
- **Result:**
  - Success: Returns TRUE if the appointment date is valid (e.g., a future date).
  - Failure: Returns FALSE if the appointment date is invalid (e.g., a past date).

&nbsp;

**EMPLOYEE Table Functions (in employee_functions package)**

**get_employee_salary**

- **What it does:** Returns the salary of an employee based on their ID.
- **Input:** p_emp_id (NUMBER) - The ID of the employee (e.g., 1).
- **Output:** NUMBER - The salary of the employee (e.g., 50000.00).
- **Result:**
  - Success: Returns the salary of the employee (e.g., 50000.00 for emp_id 1).
  - Failure: Error if the employee ID does not exist (e.g., ORA-20023: No employee found for emp_id: 99).

**get_total_hours_worked**

- **What it does:** Returns the total hours worked by an employee.
- **Input:** p_emp_id (NUMBER) - The ID of the employee (e.g., 1).
- **Output:** NUMBER - The total hours worked by the employee (e.g., 160.00).
- **Result:**
  - Success: Returns the total hours worked by the employee (e.g., 160.00 for emp_id 1).
  - Failure: Error if the employee ID does not exist (e.g., ORA-20024: No employee found for emp_id: 99).

**FUNCTION**

**\-- SERVICE Table Function for get service cost by service_id**

**Get_service**

What it does : get_service_cost function retrieves the cost of a service based on the provided service_id.

Input : p_service_id – service ID for the cost is to be fetched.

Results : If the service_id exists in the **Service** table, the function will return the cost of the service. Or throw an error .

\-- Function to check if service is completed or not

**Service_completed**

What it does : is_service_completed function checks whether a service with a specific service_id has a status of 'COMPLETED' or not .

Input : p_service_id – service ID to check.

Results : If execution successful then function checks status of the service is 'COMPLETED' and prints the result. Or throw an error.

\-- Function on INVENTORY table to check if item stock is low (< 10)

**Check_low_status**

What it does : this function checks whether the stock of an inventory item is low (i.e., its quantity is less than 10).

Input : p_item_id – Inventory ID for item check.

Results : The function checks if the quantity of the item is less than 10 and display result. If the stock is low (quantity < 10) then it returns TRUE else it returns FALSE.

\-- Function to get total value of an inventory item

**Get_inventory_value**

What it does : The get_inventory_value function calculates the total value of an inventory item by multiplying the quantity by the price_per_unit.

Input : p_item_id – Inventory ID to calculate the value .

Results : The function calculates the total value of the item (i.e., quantity \* price_per_unit) and display the result. If the item exists the total value is displayed else throw an error.

\-- Function to get total cost of inventory

**Get_usage_cost**

What it does : The get_usage_cost function calculates the total cost of all inventory items used in a specific service. It joins the **service_inventory** table and the **inventory** table based on the item_id and calculates the total cost as the sum of the product of price_per_unit and quantity_used.

Input : p_service_id – Service ID for usage cost calculation.

Results : The function calculates the total cost of the items used in the service by multiplying their price_per_unit and quantity_used from the **service_inventory** table.

It returns the total cost for the service.

If no items are used, it returns 0.

**1\. Invoice Functions (invoice_functions_pkg)**

- **Purpose:** This package contains a function get_invoice_total to retrieve the total amount of an invoice.
- **Input:** p_invoice_id (Invoice ID).
- **Output:** The total amount of the invoice or NULL if the invoice is not found or if an error occurs.
- **Logic:**
  - Queries the INVOICE table for the total_amount based on the provided invoice_id.
  - Returns the amount or NULL if no data is found or an error occurs.

**2\. Payment Functions (payment_functions_pkg)**

- **Purpose:** This package contains a function get_payment_balance to calculate the remaining balance of an invoice.
- **Input:** p_invoice_id (Invoice ID).
- **Output:** The remaining balance of the invoice or NULL if an error occurs.
- **Logic:**
  - Retrieves the total_amount from the INVOICE table and the total paid amount from the PAYMENT table.
  - Calculates the remaining balance by subtracting the paid amount from the total amount.
  - Returns the remaining balance or NULL if no data is found or an error occurs.