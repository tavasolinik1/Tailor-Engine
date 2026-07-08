# Database Schema

## Tables

### Measurements Table
- id (Primary Key)
- customer_id (Foreign Key)
- measurement_type
- value
- unit
- created_at
- updated_at

### Customers Table
- id (Primary Key)
- name
- email
- phone
- created_at

### Formulas Table
- id (Primary Key)
- name
- definition
- active
- created_at

## Relationships

- One customer has many measurements
- Formulas are applied to measurement sets