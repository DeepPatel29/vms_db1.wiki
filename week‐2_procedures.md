## **Procedure Documentation**

### Procedure: Authenticate User

### Description
Authenticates a user by verifying their email and password, and retrieves the associated role name.

### **Input Parameters**
- `p_email` (IN `VARCHAR2`):  
  The email address of the user attempting to authenticate.  
  **Example:** `'sarita.@example.com'`

- `p_password` (IN `VARCHAR2`):  
  The password provided by the user for authentication.  
  **Example:** `'Pass123'`

- `p_role_name` (OUT `VARCHAR2`):  
  Variable to store the role name associated with the authenticated user.


### **Output**
- The role name of the authenticated user is returned via the `p_role_name` parameter.  
  **Example Output:** `'Admin'`


### **Result**
- **Success:**  
  If authentication succeeds:
  - A welcome message is displayed.  
    **Example:** `Authentication successful! Welcome, Sarita. You are logged in as an Admin.`
  - The `p_role_name` is populated with the user's role.

- **Failure:**  
  If authentication fails (e.g., due to invalid email or password):
  - An error message is displayed.
  - The procedure terminates without setting `p_role_name`.

---


**ROLE Table Procedures (in role_procedures package)**

**add_role**

- **What it does**: Adds a new role to the ROLE table.
- **Input**: p_role_name (VARCHAR2) - Name of the new role (e.g., 'Manager').
- **p_role_id (OUT NUMBER)** - Variable to store the generated role ID.
- **Output**: The generated role_id is returned via the p_role_id parameter (e.g., 1).
- **Result**: A new role is added with a unique role_id (e.g., 3 for 'Manager') and Error handling is also implemented.

**get_role**

- **What it does**: Retrieves all roles from the ROLE table.
- **Input**: p_cursor (OUT SYS_REFCURSOR) - Cursor to hold the result set.
- **Output**: : A cursor containing all role data (e.g., role_id, role_name).
- **Result**: Returns all roles (e.g., role_id 1 'Manager', role_id 2 'Administrator') and Error handling is also implemented.

**update_role**

- **What it does**: Updates the name of an existing role in the ROLE table.
- **Input**: p_role_id (NUMBER) - Role ID to update (e.g., 21).
             p_new_role_name (VARCHAR2) - New role name (e.g., 'Administrator').
- **Output**: None (updates the table).
- **Result**: Role name changes (e.g., role_id 21 updated to 'Administrator')and Error handling is also implemented.

**delete_role**

- **What it does**: Deletes a role if no users are assigned to it.
- **Input**: p_role_id (NUMBER) - ID of the role to delete.
- **Output**: None (deletes from the table or raises an error).
- **Result**:
  - Success: Role is deleted (e.g., role_id 3 deleted).
  - Failure: Error if users exist (e.g., role_id 1 fails because users like Sarita use it).
---
**USER_TABLE Procedures (in user_procedures package)**

**add_user**

- **What it does**: Adds a new user to the USER_TABLE.
- **Input**:
  - p_role_id (NUMBER) - Role ID (e.g., 2).
  - p_username (VARCHAR2) - Username (e.g., 'Amit').
  - p_email (VARCHAR2) - Email (e.g., '[Amit@example.com](mailto:Amit@example.com)').
  - p_password (VARCHAR2) - Password (e.g., 'amit123').
  - p_user_id (OUT NUMBER) - Variable to store the generated user ID.
- **Output**: The generated user_id is returned via the p_user_id parameter (e.g., 1).
- **Result**:
  - Success: New user added (e.g., user_id 1 for Amit).
  - Failure: Error if username and email is duplicate 

**get_user**

- **What it does**: Retrieves user details (all users or a specific one).
- **Input**: 
  - `p_user_id (NUMBER, optional)` - User ID (e.g., `1` or `NULL`); If `NULL`, fetches all users.
  - `p_cursor (OUT SYS_REFCURSOR)` - Cursor to hold the result set.
- **Output**: A cursor containing user data (e.g., user_id, role_id, username, email, password).
- **Result**:
  - If `p_user_id` is `NULL`: Shows all users (e.g., Sarita, Jashan, etc.).
  - If `p_user_id` is provided: Shows the user with the specified ID (e.g., user with ID `1` 'Amit').

**update_user**

- **What it does**: Updates an existing user in `USER_TABLE`.
- **Input**: 
  - `p_user_id (NUMBER)` - User ID to update (e.g., `23`).
  - `p_username (VARCHAR2)` - New username (e.g., `'AmitUpdated'`).
  - `p_email (VARCHAR2)` - New email (e.g., `'amit.updated@example.com'`).
  - `p_password (VARCHAR2)` - New password (e.g., `'newpass123'`).
  - `p_role_id (NUMBER)` - New role ID (e.g., `2`).
- **Output**: `None` (updates the table).
- **Result**: 
  - The user’s details are updated (e.g., user with ID `23` updated to `'AmitUpdated'`, `'amit.updated@example.com'`, `role_id 2`).
  - If no user with the specified ID exists, it displays `No user found with ID: <p_user_id>`.


**delete_user**

- **What it does**: Deletes a user from `USER_TABLE`.
- **Input**: 
  - `p_user_id (NUMBER)` - User ID to delete (e.g., `23`).
- **Output**: `None` (deletes from the table).
- **Result**: 
  - The specified user is removed (e.g., user with ID `23` and username `'Amit'` is deleted).
  - If no user with the specified ID exists, it displays `No user found with ID: <p_user_id>`.
---
**AUDIT_LOG Procedures (in audit_procedures package)**

**get_audit_logs**

- **What it does**: Retrieves audit logs with optional filters.
- **Input**:
  - p_tablename (VARCHAR2, optional) - Table name (e.g., 'USER_TABLE' or NULL).
  - p_start_date (TIMESTAMP, optional) - Start date filter (e.g., NULL).
  - p_end_date (TIMESTAMP, optional) - End date filter (e.g., NULL).
  - p_cursor (OUT SYS_REFCURSOR) - Cursor for results.
- **Output**: p_cursor - Cursor with audit log records.
- **Result**:
  - No filters (NULL, NULL, NULL): Shows all logs (e.g., Audit ID: 1 for USER_TABLE, Audit ID: 2 for ROLE).
  - Filter by 'USER_TABLE': Shows only USER_TABLE logs (e.g., Audit ID: 1, User: Sarita, Action: UPDATE, Old Value: [Sarita@example.com](mailto:Sarita@example.com), New Value: [Sarita.updated@example.com](mailto:Sarita.updated@example.com), Updated At: 2025-03-18 10:00:00).
---
**CUSTOMER Table Procedures (in customer_procedures package)**

**add_customer**

- **What it does**: Adds a new customer to the CUSTOMER table.
- **Input**:
  - p_cust_name (VARCHAR2) - Name of the customer (e.g., 'Khush Santoki').
  - p_phone (VARCHAR2) - Customer’s phone number (e.g., '9865321470').
  - p_email (VARCHAR2) - Customer’s email (e.g., '<Khush@example.com>').
  - p_address (VARCHAR2) - Customer’s address (e.g., '123 vadnagar Street').
- **Output**: None (inserts data into the table).
- **Result**:
  - Success: A new customer is added with a unique cust_id (e.g., cust_id 4 for 'Khush Santoki').
  - Failure: Error if the insert fails (e.g., due to database constraints).

**get_customer**

- **What it does**: Retrieves customer details (all customers or a specific one).
- **Input**:
  - p_cust_id (NUMBER, optional) - Customer ID (e.g., 1 or NULL).
  - p_cursor (OUT SYS_REFCURSOR) - Cursor to hold the result set.
- **Output**: p_cursor - Cursor with customer records.
- **Result**:
  - If p_cust_id is NULL: Shows all customers (e.g., Customer ID: 1, Name: Dev Patel; Customer ID: 2, Name: Vatsal Shah).
  - If p_cust_id is given: Shows one customer (e.g., Customer ID: 1, Name: Dev Patel, Phone: 9876543210, Email: <dev@example.com>, Address: 123 MG Road, Mumbai).

**update_customer**

- **What it does**: Updates a customer’s details in the CUSTOMER table.
- **Input**:
  - p_cust_id (NUMBER) - ID of the customer to update (e.g., 2).
  - p_cust_name (VARCHAR2) - New name (e.g., 'Vatsal Mistry').
  - p_phone (VARCHAR2) - New phone number (e.g., '8765432109').
  - p_email (VARCHAR2) - New email (e.g., '<vatsal@example.com>').
  - p_address (VARCHAR2) - New address (e.g., '456 Oak Avenue').
- **Output**: None (updates the table).
- **Result**: Customer details updated (e.g., cust_id 2 changes to Name: 'Vatsal Mistry', Address: '456 Oak Avenue').

**delete_customer**

- **What it does**: Deletes a customer from the CUSTOMER table if no vehicles are associated.
- **Input**:
  - p_cust_id (NUMBER) - ID of the customer to delete (e.g., 5).
- **Output**: None (deletes from the table or raises an error).
- **Result**:
  - Success: Customer is deleted (e.g., cust_id 5 deleted).
  - Failure: Error if vehicles exist (e.g., cust_id 1 fails because vehicles like 'MH01A1234' are associated).

&nbsp;

**VEHICLE Table Procedures (in vehicle_procedures package)**

**add_vehicle**

- **What it does**: Adds a new vehicle to the VEHICLE table.
- **Input**:
  - p_cust_id (NUMBER) - ID of the customer who owns the vehicle (e.g., 4).
  - p_licence_plate (VARCHAR2) - License plate of the vehicle (e.g., 'ABC123').
  - p_make (VARCHAR2) - Vehicle manufacturer (e.g., 'Toyota').
  - p_model (VARCHAR2) - Vehicle model (e.g., 'Camry').
  - p_year (NUMBER) - Manufacturing year (e.g., 2022).
- **Output**: None (inserts data into the table).
- **Result**:
  - Success: A new vehicle is added with a unique Vehicle_id (e.g., Vehicle_id 4 for 'ABC123').
  - Failure: Error if the insert fails (e.g., invalid cust_id).

**get_vehicle**

- **What it does**: Retrieves vehicle details (all vehicles or a specific one).
- **Input**:
  - p_vehicle_id (NUMBER, optional) - Vehicle ID (e.g., 1 or NULL).
  - p_cursor (OUT SYS_REFCURSOR) - Cursor to hold the result set.
- **Output**: p_cursor - Cursor with vehicle records.
- **Result**:
  - If p_vehicle_id is NULL: Shows all vehicles (e.g., Vehicle ID: 1, License Plate: MH01A1234; Vehicle ID: 2, License Plate: MH02B5678).
  - If p_vehicle_id is given: Shows one vehicle (e.g., Vehicle ID: 1, License Plate: MH01A1234, Make: Toyota, Model: Corolla, Year: 2020).

**update_vehicle**

- **What it does**: Updates a vehicle’s details in the VEHICLE table.
- **Input**:
  - p_vehicle_id (NUMBER) - ID of the vehicle to update (e.g., 1).
  - p_licence_plate (VARCHAR2) - New license plate (e.g., 'XYZ789').
  - p_make (VARCHAR2) - New manufacturer (e.g., 'Honda').
  - p_model (VARCHAR2) - New model (e.g., 'Accord').
  - p_year (NUMBER) - New year (e.g., 2021).
- **Output**: None (updates the table).
- **Result**: Vehicle details updated (e.g., Vehicle_id 1 changes to License Plate: 'XYZ789', Make: 'Honda', Model: 'Accord', Year: 2021).

**delete_vehicle**

- **What it does**: Deletes a vehicle from the VEHICLE table if no appointments are associated.
- **Input**:
  - p_vehicle_id (NUMBER) - ID of the vehicle to delete (e.g., 4).
- **Output**: None (deletes from the table or raises an error).
- **Result**:
  - Success: Vehicle is deleted (e.g., Vehicle_id 4 deleted).
  - Failure: Error if appointments exist (e.g., Vehicle_id 1 fails because appointments like app_id 1 are associated).

&nbsp;

**APPOINTMENT Table Procedures (in appointment_procedures package)**

**schedule_appointment**

- **What it does**: Schedules a new appointment in the APPOINTMENT table.
- **Input**:
  - p_cust_id (NUMBER) - Customer ID (e.g., 1).
  - p_vehicle_id (NUMBER) - Vehicle ID (e.g., 1).
  - p_app_date (DATE) - Appointment date (e.g., '2023-10-01').
  - p_app_time (TIMESTAMP) - Appointment time (e.g., '11:30:00').
  - p_status (VARCHAR2) - Appointment status (e.g., 'Scheduled').
  - p_service_id (NUMBER) - Service ID (e.g., 1).
  - p_emp_id (NUMBER) - Employee ID (e.g., 1).
- **Output**: None (inserts data into the table).
- **Result**:
  - Success: A new appointment is added with a unique app_id (e.g., app_id 4 for customer 1, vehicle 1).
  - Failure: Error if the insert fails (e.g., invalid foreign key).

**get_appointment**

- **What it does**: Retrieves appointment details (all appointments or a specific one).
- **Input**:
  - p_app_id (NUMBER, optional) - Appointment ID (e.g., 1 or NULL).
  - p_cursor (OUT SYS_REFCURSOR) - Cursor to hold the result set.
- **Output**: p_cursor - Cursor with appointment records.
- **Result**:
  - If p_app_id is NULL: Shows all appointments (e.g., Appointment ID: 1, Date: 2023-10-01; Appointment ID: 2, Date: 2023-10-05).
  - If p_app_id is given: Shows one appointment (e.g., Appointment ID: 1, Date: 2023-10-01, Time: 09:00:00, Status: Scheduled).

**update_appointment_status**

- **What it does**: Updates the status of an existing appointment.
- **Input**:
  - p_app_id (NUMBER) - ID of the appointment to update (e.g., 1).
  - p_status (VARCHAR2) - New status (e.g., 'Completed').
- **Output**: None (updates the table).
- **Result**: Appointment status updated (e.g., app_id 1 status changes from 'Scheduled' to 'Completed').

**delete_appointment**

- **What it does**: Deletes an appointment from the APPOINTMENT table.
- **Input**:
  - p_app_id (NUMBER) - ID of the appointment to delete (e.g., 22).
- **Output**: None (deletes from the table).
- **Result**: Appointment is removed (e.g., app_id 22 deleted).

&nbsp;

**EMPLOYEE Table Procedures (in employee_procedures package)**

**add_employee**

- **What it does**: Adds a new employee to the EMPLOYEE table.
- **Input**:
  - p_emp_name (VARCHAR2) - Employee’s name (e.g., 'Alice Johnson').
  - p_position (VARCHAR2) - Employee’s position (e.g., 'Manager').
  - p_emp_phn (VARCHAR2) - Employee’s phone number (e.g., '1928374650').
  - p_email (VARCHAR2) - Employee’s email (e.g., '<alice@example.com>').
  - p_salary (NUMBER) - Employee’s salary (e.g., 60000.00).
  - p_hire_date (DATE) - Hire date (e.g., '2018-03-25').
  - p_hours_worked (NUMBER) - Hours worked (e.g., 45.75).
- **Output**: None (inserts data into the table).
- **Result**:
  - Success: A new employee is added with a unique emp_id (e.g., emp_id 4 for 'Alice Johnson').
  - Failure: Error if the insert fails (e.g., due to database constraints).

**get_employee**

- **What it does**: Retrieves employee details (all employees or a specific one).
- **Input**:
  - p_emp_id (NUMBER, optional) - Employee ID (e.g., 1 or NULL).
  - p_cursor (OUT SYS_REFCURSOR) - Cursor to hold the result set.
- **Output**: p_cursor - Cursor with employee records.
- **Result**:
  - If p_emp_id is NULL: Shows all employees (e.g., Employee ID: 1, Name: John Doe; Employee ID: 2, Name: Jane Smith).
  - If p_emp_id is given: Shows one employee (e.g., Employee ID: 1, Name: John Doe, Position: Mechanic, Phone: 1234567890).

**update_employee**

- **What it does**: Updates an employee’s details in the EMPLOYEE table.
- **Input**:
  - p_emp_id (NUMBER) - ID of the employee to update (e.g., 1).
  - p_emp_name (VARCHAR2) - New name (e.g., 'Alice Smith').
  - p_position (VARCHAR2) - New position (e.g., 'Senior Manager').
  - p_emp_phn (VARCHAR2) - New phone number (e.g., '1928374651').
  - p_email (VARCHAR2) - New email (e.g., '<alice.smith@example.com>').
  - p_salary (NUMBER) - New salary (e.g., 65000.00).
  - p_hire_date (DATE) - New hire date (e.g., '2018-03-25').
  - p_hours_worked (NUMBER) - New hours worked (e.g., 48.00).
- **Output**: None (updates the table).
- **Result**: Employee details updated (e.g., emp_id 1 changes to Name: 'Alice Smith', Position: 'Senior Manager', Salary: 65000.00).

**delete_employee**

- **What it does**: Deletes an employee from the EMPLOYEE table if no appointments are associated.
- **Input**:
  - p_emp_id (NUMBER) - ID of the employee to delete (e.g., 21).
- **Output**: None (deletes from the table or raises an error).
- **Result**:
  - Success: Employee is deleted (e.g., emp_id 21 deleted).
  - Failure: Error if appointments exist (e.g., emp_id 1 fails because appointments like app_id 1 are associated).

&nbsp;

\---- SERVICE Table Procedures for add_service

**add_service**  
<br/>**What it does** : The add_service procedure inserts a new record into the Service table.

**Input ** : p_service_type – type of service (e.g., "Engine Tune-Up").

p_service_date – date when the service is scheduled (e.g., '2025-03-20').

p_status – status of the service (e.g., "Pending").

p_cost – cost of the service (e.g., 150.00).

**Output** : It inserts a new record into the Service table.

**Result ** : A new record is added to the Service table with the provided details.

\------ SERVICE Table Procedures for get service

**get_service**

**What it does** : The get_service procedure retrieves service records from the Service table. It uses a **SYS_REFCURSOR**, a cursor that allows fetching multiple rows dynamically.

**Input ** : p_service_id specific service ID retrieve If NULL then all records are returned.

**Output ** : If p_service_id is **NULL** then it retrieves all service records p_service_id is **provided** then it retrieves only the matching service record.

**Result ** : if procedure successful then procedure fetches service records and prints all or if procedure fail then throw an ERROR .

\------ SERVICE Table Procedures for update service

**Update_service**

**What it does ** : The update_service procedure updates the **status** and **cost** of an existing service record in the Service table based on the given service_id.

**Input ** : p_service_id – update service ID p_status – new status of the service (e.g., "Completed") p_cost – new cost of the service.

#### Result

#### If Execution is Successful : status and cost of the service with service_id = 1 are updated

If Execution Fail :

then Case 1: service_id does not exist and procedure raises the error:  
"Service ID not found" and there is No changes on the table.

Case 2: Any other database error (like, constraint violation, datatype mismatch)

The procedure rolls back any changes.

An error message is raised:  
"Error updating service”

\------ SERVICE Table Procedures for delete service

**Delete_service**

**What it does** : this procedure removes a service record from the **Service** table along with its related records in the **service_inventory** table. first deletes any records in service_inventory linked to the given service_id. Then deletes the corresponding record from the Service table. If no matching service_id is found, an error is raised.

**Input ** : p_service_id – service ID

**Result ** : If Execution is Successful then service record with service_id = 1 is removed from the Service table.

If Execution Fails :

Case 1: service_id does not exist Then procedure raises the error  
"Service ID not found"

Case 2: The procedure rolls back the transaction. An error message is raised  
"Error deleting service”

\---- INVENTORY Table Procedures for add_inventory_item

**Add_inventory**

**What it does ** : add_inventory_item procedure inserts a new inventory item into the **inventory** table.

**Input ** : p_item_name – Name of the inventory item (e.g., "Air Filter").

p_quantity – Number of items in stock (e.g., 20).

p_price_per_unit – Price per unit of the item (e.g., 25.00).

**Output** : It inserts a new record into the inventory table.

**Result ** : A new record is added to the inventory table.

\--- INVENTORY Table Procedures for get_inventory

**Get_inventory**

**What it does** : get_inventory procedure retrieves inventory items from the **inventory** table. If p_item_id is **NULL** then it retrieves all inventory records. If p_item_id is provided then it retrieves only matching record. The results are stored in a SYS_REFCURSOR which allows fetching multiple rows dynamically.

**Input ** : p_item_id retrieve specific ID of a inventory item to retrieve.

p_cursor A cursor holds the query result.

**Result ** : The procedure fetches inventory records and display record . If fails then throw an error.

\--- INVENTORY Table Procedures for update_inventory

**Update_inventory**

**What it does** : The update_inventory procedure updates the **quantity** and **price per unit** of an existing inventory item in the **inventory** table.

**Input ** : p_item_id – update inventory ID.

p_quantity – new quantity for the item.

p_price_per_unit – new price per unit.

**Result ** : The quantity and price of the inventory item with item_id = 1 are updated. If fails then throw an error.

\--Inventory table procedure for delete_inventory

**Delete_inventory**

**What it does** : procedure removes an inventory item from the **inventory** table

**Input ** : p_item_id – The ID of the inventory item to delete.

**Result ** : inventory item with item_id = 1 is deleted.  

\----SERVICE_INVENTORY Table Procedures use_inventory

**Use_inventory**

**What it does** : use_inventory procedure manages the usage of inventory items in service.

**Input ** : p_service_id – service ID for an inventory item.

p_item_id – ID of the inventory item used.

p_quantity_used – quantity of the inventory item used for the service.

**Result ** : A new record is inserted into the **service_inventory** table If execution fails then throw an error.  

\--procedure for get service_inventory

**Get_service_inventory**

**What it does** : get_service_inventory procedure retrieves the inventory details associated with a specific service.

**Input ** : p_service_id – service Id for retrieved inventory details p_cursor A cursor that will hold the query results.

**Result ** : The procedure fetches the service inventory details for the specified service and display all records. If fails then No data is retrieved and the process is stopped.

\--procedure for delete service_inventory

**Delete service_inventory**

**What it does** : delete_service_inventory procedure removes a specific record from the **service_inventory** table.

**Input ** : p_service_id – service ID for inventory record p_item_id – inventory ID .

**Results ** : record with service_id = 1 and item_id = 2 is deleted from the **service_inventory** table.


**--search_service_inventory_by_item_id**

**What it does** : Searches for records in the service_inventory table by item ID (partial match).

**Input** : p_item_id (VARCHAR2) — Item ID to search.

**Output ** : Printed service inventory details: service_id, item_id, quantity_used.

**Result ** : Displays matching service-inventory records or a message if none found.

**--search_service_by_type**

**What it does** : Searches services exactly matching the given service type (case-insensitive) and returns results in a cursor.

**Input ** : p_service_type (VARCHAR2) — Service type to match exactly.

**Output ** : Returns a SYS_REFCURSOR containing: service_id, service_type, service_date, status, cost.

**Result ** : Cursor can be fetched to display service details dynamically (like a table view).

**--get_all_service_inventory**

**What it does** : Retrieves all service inventory records, optionally filtered by a specific item ID.

**Input ** : p_item_id (NUMBER, optional) — Item ID to filter (can be NULL for all records).

**Output ** : SYS_REFCURSOR with service_id, item_id, quantity_used.

**Result ** : Displays all service inventory records or filtered by item ID.

**--search_service_inventory_by_item_id**

**What it does** : Searches service inventory for a specific item ID (similar to get_all_service_inventory but used specifically for searching).

**Input ** : p_item_id (NUMBER, optional) — Item ID to search.

**Output ** : SYS_REFCURSOR with service_id, item_id, quantity_used.

**Result ** : Displays the matched service inventory records.


**--get_inventory_alerts**

**What it does ** : Lists inventory items with quantity below a threshold (default 10), along with linked service inventory info.

**Input ** : No input parameter (internally uses threshold of 10).

**Output ** : SYS_REFCURSOR with item_id, item_name, quantity, price_per_unit, service_id, quantity_used.

**Result ** : Displays inventory items that need replenishment along with their usage details.


**Invoice and Payment Procedures Documentation**


**1\. Invoice Procedures**

**Procedure: generate_invoice**

**What it does:** Inserts a new invoice into the INVOICE table.

**Input:**

- p_invoice_id (NUMBER) - Unique ID of the invoice.
- p_service_id (NUMBER) - ID of the associated service.
- p_app_id (NUMBER) - ID of the associated appointment.
- p_total_amount (NUMBER) - Total amount of the invoice.

**Output:** None (inserts data into the table).

**Result:** A new invoice record is created with a unique invoice ID.

**Procedure: get_invoice_by_id**

**What it does:** Retrieves invoice details for a given invoice ID.

**Input:**

- p_invoice_id (NUMBER) - The invoice ID to fetch details.

**Output:** Displays the invoice details.

**Result:** If found, the invoice details are shown. If not, an error message is displayed.

**2\. Payment Procedures**

**Procedure: record_payment**

**What it does:** Inserts a new payment record into the PAYMENT table.

**Input:**

- p_payment_id (NUMBER) - Unique ID for the payment.
- p_invoice_id (NUMBER) - Associated invoice ID.
- p_amount_paid (NUMBER) - Amount paid.
- p_payment_method (VARCHAR2) - Payment method (e.g., Credit Card, Cash).
- p_status (VARCHAR2) - Payment status (e.g., Pending, Successful).

**Output:** None (inserts data into the table).

**Result:** A new payment record is added with the given details.

**Procedure: get_payment_by_id**

**What it does:** Retrieves payment details for a given payment ID.

**Input:**

- p_payment_id (NUMBER) - The payment ID to fetch details.

**Output:** Displays the payment details.

**Result:** If found, the payment details are shown. If not, an error message is displayed.

**Procedure: update_payment_status**

**What it does:** Updates the status of an existing payment.

**Input:**

- p_payment_id (NUMBER) - The payment ID to update.
- p_new_status (VARCHAR2) - The new status (e.g., Successful, Failed).

**Output:** None (updates the table).

**Result:** The payment status is updated successfully.