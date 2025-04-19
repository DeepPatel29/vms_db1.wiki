# **Week 1: Database Setup and Initial Data Population**
## Overview
In Week 1, we focused on setting up the database schema and populating it with initial data. The database consists of several tables that represent different entities in our system, such as roles, users, customers, vehicles, appointments, employees, services, invoices, payments, and inventory.

## ER Diagram
![image](https://github.com/user-attachments/assets/1d68f709-1bab-490f-8ae7-1b52043175d9)
---
![image](https://github.com/user-attachments/assets/2783a7f1-966f-43f7-9053-ac07d4911982)


## Gantt Chart
![image](https://github.com/user-attachments/assets/360eb47b-00a9-48cb-8582-6614c460173d)


## ROLE
Purpose: Defines user roles within the system.    
Key Fields: role_id, role_name  
Constraints: role_name can only be 'Admin' or 'Sales Representative'.  

## USER_TABLE
Purpose: Stores user information.  
Key Fields: user_id, role_id, username, Email, Password  
Constraints: Email must be unique.  

## AUDIT_LOG
Purpose: Logs changes made by users.  
Key Fields: audit_id, user_name, tablename, action, oldValue, newValue, Updated_at  
Defaults: Updated_at defaults to the current timestamp.  

## CUSTOMER
Purpose: Stores customer details.  
Key Fields: cust_id, cust_name, phone, email, address  

## VEHICLE
Purpose: Stores vehicle information associated with customers.  
Key Fields: Vehicle_id, cust_id, Licence_plate, Make, Model, Year  
Relationships: References CUSTOMER(cust_id).  

## APPOINTMENT
Purpose: Manages appointments for vehicle services.  
Key Fields: app_id, cust_id, vehicle_id, app_date, app_time, status, service_id, emp_id  
Relationships: References CUSTOMER(cust_id), VEHICLE(vehicle_id), EMPLOYEE(emp_id), SERVICE(service_id).  

## EMPLOYEE
Purpose: Stores employee details.  
Key Fields: emp_id, emp_name, position, emp_phn, email, salary, hire_date, hours_worked  

## employee_appointment
Purpose: Maps employees to appointments with their roles.  
Key Fields: employee_id, appointment_id, role  
Relationships: References EMPLOYEE(emp_id) and APPOINTMENT(app_id).  

## Service
Purpose: Records services provided.  
Key Fields: service_id, service_type, service_date, status, cost    

## Invoice
Purpose: Stores invoice details for services.    
Key Fields: invoice_id, service_id, app_id, invoice_date, total_amount, created_at    
Relationships: References Service(service_id) and Appointment(app_id).      

## Payment
Purpose: Records payment details for invoices.        
Key Fields: payment_id, invoice_id, payment_date, amount_paid, payment_method, status        
Relationships: References Invoice(invoice_id).        

## inventory
Purpose: Manages inventory items.        
Key Fields: item_id, item_name, quantity, price_per_unit        

## service_inventory
Purpose: Tracks inventory used in services.        
Key Fields: service_id, item_id, quantity_used        
Relationships: References inventory(item_id).        

## Conclusion
In Week 1, we successfully set up the database schema and populated it with initial data. This setup will serve as the foundation for further development and testing.
