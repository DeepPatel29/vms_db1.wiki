## BEFORE DELETE Trigger: trg_role_before_delete
- Prevent deletion if role is in use
- This prevents deleting a role if it’s referenced in USER_TABLE.

##  BEFORE UPDATE Trigger: trg_user_before_insert
- Prevent changing role_id to non-existent role
- This ensures that if role_id is updated, it references a valid role in the ROLE table.


# Audit Trigger Documentation
## 1. trg_user_audit
- **Table**: `USER_TABLE`
- **Attributes Logged**:
  - `INSERT`: `user_id`
  - `UPDATE`: `username`, `email`
  - `DELETE`: `user_id`
- **Purpose**: Tracks user account changes for security and accountability.

---

## 2. trg_invoice_audit
- **Table**: `INVOICE`
- **Attributes Logged**:
  - `INSERT`: `invoice_id`
  - `UPDATE`: `total_amount`
  - `DELETE`: `invoice_id`
- **Purpose**: Monitors invoice changes for financial accuracy.

---

## 3. trg_payment_audit
- **Table**: `PAYMENT`
- **Attributes Logged**:
  - `INSERT`: `payment_id`
  - `UPDATE`: `amount_paid`, `payment_method`
  - `DELETE`: `payment_id`
- **Purpose**: Tracks payment updates for financial reconciliation.

---

## 4. trg_inventory_audit
- **Table**: `INVENTORY`
- **Attributes Logged**:
  - `INSERT`: `item_id`
  - `UPDATE`: `quantity`
  - `DELETE`: `item_id`
- **Purpose**: Monitors stock changes for inventory management.

---

## 5. trg_customer_audit
- **Table**: `CUSTOMER`
- **Attributes Logged**:
  - `UPDATE`: `cust_name`, `email`
- **Purpose**: Tracks customer data updates for compliance and accuracy.

---

## 6. trg_vehicle_audit
- **Table**: `VEHICLE`
- **Attributes Logged**:
  - `UPDATE`: `licence_plate`, `make`, `model`
- **Purpose**: Monitors vehicle detail changes for record integrity.

---

## 7. trg_appointment_audit
- **Table**: `APPOINTMENT`
- **Attributes Logged**:
  - `UPDATE`: `status`
- **Purpose**: Tracks appointment status changes for scheduling accuracy.

---

## 8. trg_service_audit
- **Table**: `SERVICE`
- **Attributes Logged**:
  - `UPDATE`: `status`, `cost`
- **Purpose**: Monitors service updates for operational and billing accuracy.

### Audit Trigger Documentation End

## Trigger for invoice and payment

### 1. **trg_auto_generate_invoice**
- **Purpose**: Generates an invoice when a service's status is updated to "Completed."
- **Event**: Trigger fires **AFTER UPDATE** on the `service` table, when the status is set to "Completed."
- **Logic**:
  - Retrieves `app_id` from the `appointment` table based on `service_id`.
  - Checks if an invoice exists for the service and appointment.
  - If no invoice exists, a new one is created with the service cost and current date.

### 2. **trg_prevent_duplicate_invoices**
- **Purpose**: Prevents insertion of duplicate invoices for the same service and appointment.
- **Event**: Trigger fires **BEFORE INSERT** on the `invoice` table.
- **Logic**:
  - Checks if an invoice already exists for the same `service_id` and `app_id`.
  - If an invoice exists, an error is raised, preventing the insert.

### 3. **trg_prevent_duplicate_payments**
- **Purpose**: Prevents duplicate payments for the same invoice.
- **Event**: Trigger fires **BEFORE INSERT** on the `payment` table.
- **Logic**:
  - Checks if a payment has already been made for the given `invoice_id`.
  - If a payment exists, an error is raised, preventing the insert.

## Trigger for appointment and vehicle

### Trigger: `trg_appointment_overlap`

- **Type**: BEFORE Trigger
- **Purpose**: Prevents scheduling conflicts by ensuring no two appointments for the same employee (`emp_id`) occur at the same date (`app_date`) and time (`app_time`) before an `INSERT` or `UPDATE` operation.
- **Logic**:
  - Declares a variable `v_count` to store the number of conflicting appointments.
  - Queries the `APPOINTMENT` table to count rows where:
    - `emp_id` matches `:NEW.emp_id`.
    - `app_date` matches `:NEW.app_date`.
    - `app_time` matches `:NEW.app_time`.
    - `app_id` is different from `:NEW.app_id` (using `NVL(:NEW.app_id, -1)` to handle inserts where `app_id` is null).
  - If `v_count > 0`, raises an error indicating a scheduling conflict.
- **Error Handling**:
  - Raises custom exception `-20004` with message: `"Employee already has an appointment at this date and time"` if a conflict is detected.
- **Use Case**: Ensures employees are not double-booked, maintaining scheduling integrity for service appointments.


### Trigger: `trg_appointment_date_check`

- **Type**: BEFORE Trigger
- **Purpose**: Ensures that the `app_date` for a new appointment is not in the past (before the current date) before an `INSERT` operation is committed.
- **Logic**:
  - Compares `:NEW.app_date` with `TRUNC(SYSDATE)` (current date without time).
  - If `:NEW.app_date < TRUNC(SYSDATE)`, raises an error indicating the date is in the past.
- **Error Handling**:
  - Raises custom exception `-20036` with message: `"Appointment date cannot be in the past"` if the date is earlier than today.
- **Use Case**: Prevents scheduling new appointments for past dates, ensuring appointments are planned for the present or future.

### Trigger: `trg_vehicle_year_check`

- **Type**: BEFORE Trigger
- **Purpose**: Ensures that the `Year` of a vehicle is neither in the future (beyond the current year) nor unreasonably old (before 1900) before an `INSERT` or `UPDATE` operation is committed.
- **Logic**:
  - Compares `:NEW.Year` with the current year extracted from `SYSDATE` using `EXTRACT(YEAR FROM SYSDATE)`.
  - If `:NEW.Year > EXTRACT(YEAR FROM SYSDATE)`, raises an error indicating the year is in the future.
  - If `:NEW.Year < 1900`, raises an error indicating the year is too old.
- **Error Handling**:
  - Raises custom exception `-20032` with message: `"Vehicle year cannot be in the future"` if the year exceeds the current year.
  - Raises custom exception `-20033` with message: `"Vehicle year cannot be before 1900"` if the year is before 1900.
- **Use Case**: Prevents the insertion or updating of vehicle records with invalid years, ensuring data integrity for vehicle manufacturing dates.