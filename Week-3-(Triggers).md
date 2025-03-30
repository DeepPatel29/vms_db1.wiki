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
