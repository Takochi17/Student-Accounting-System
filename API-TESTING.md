# API Testing Guide

This guide helps you test the Student Accounting System API endpoints.

## 🛠️ Testing Tools

You can test the API using:
- **Postman** - [Download](https://www.postman.com/downloads/)
- **Insomnia** - [Download](https://insomnia.rest/)
- **Thunder Client** (VS Code Extension)
- **cURL** (Command line)

## 📋 Sample Requests

### 1. Students Management

#### Create Student
```
POST /api/students
Content-Type: application/json

{
  "student_id": "2024-0001",
  "name": "Maria Santos",
  "course": "BS Information Technology",
  "status": "Active",
  "units_enrolled": 18,
  "scholarship_discount": 0
}
```

#### Get All Students
```
GET /api/students
```

#### Get Single Student
```
GET /api/students/2024-0001
```

#### Update Student
```
PUT /api/students/2024-0001
Content-Type: application/json

{
  "name": "Maria Santos",
  "course": "BS Information Technology",
  "status": "Active",
  "units_enrolled": 18,
  "scholarship_discount": 15
}
```

#### Delete Student
```
DELETE /api/students/2024-0001
```

---

### 2. Fee Management

#### Create Fee - Tuition
```
POST /api/fees
Content-Type: application/json

{
  "category": "Tuition",
  "fee_name": "Tuition - 18 Units",
  "amount": 1500.00,
  "description": "Regular tuition fee per unit"
}
```

#### Create Fee - Miscellaneous
```
POST /api/fees
Content-Type: application/json

{
  "category": "Miscellaneous",
  "fee_name": "Library Fee",
  "amount": 500.00,
  "description": "Library and reference materials"
}
```

#### Create Fee - Other
```
POST /api/fees
Content-Type: application/json

{
  "category": "Other",
  "fee_name": "ID Validation",
  "amount": 150.00,
  "description": "Student ID validation and production"
}
```

#### Get All Fees
```
GET /api/fees
```

#### Get Fees by Category
```
GET /api/fees/category/Tuition
GET /api/fees/category/Miscellaneous
GET /api/fees/category/Other
```

#### Delete Fee
```
DELETE /api/fees/1
```

---

### 3. Student Assessments

#### Create Assessment (Add charges to student)
```
POST /api/assessments
Content-Type: application/json

{
  "student_id": "2024-0001",
  "fee_id": 1,
  "amount": 27000.00,
  "semester": "First",
  "academic_year": "2024-2025"
}
```

#### Get Student Assessments
```
GET /api/assessments/student/2024-0001
```

#### Get All Assessments
```
GET /api/assessments
```

---

### 4. Payment Recording

#### Record Payment (Credit Transaction)
```
POST /api/transactions
Content-Type: application/json

{
  "student_id": "2024-0001",
  "description": "1st Installment Payment",
  "transaction_type": "Credit",
  "amount": 5000.00,
  "or_number": "OR-2024-001",
  "payment_date": "2024-05-04",
  "payment_method": "Bank Transfer"
}
```

#### Record Another Payment
```
POST /api/transactions
Content-Type: application/json

{
  "student_id": "2024-0001",
  "description": "2nd Installment Payment",
  "transaction_type": "Credit",
  "amount": 5000.00,
  "or_number": "OR-2024-002",
  "payment_date": "2024-05-15",
  "payment_method": "Cash"
}
```

#### Get All Transactions
```
GET /api/transactions
```

#### Get Student's Transactions
```
GET /api/transactions/student/2024-0001
```

#### Get Transactions by Date Range
```
GET /api/transactions/range/2024-05-01/2024-05-31
```

---

### 5. Reports & Summaries

#### Get Student Account Summary
```
GET /api/reports/account-summary/2024-0001
```

Response:
```json
{
  "student_id": "2024-0001",
  "name": "Maria Santos",
  "course": "BS Information Technology",
  "total_assessment": 27000.00,
  "total_paid": 10000.00,
  "balance_due": 17000.00
}
```

#### Get All Students Account Summary
```
GET /api/reports/all-accounts/summary
```

#### Get Outstanding Balances
```
GET /api/reports/outstanding-balances/list
```

#### Get Daily Collections
```
GET /api/reports/collections/daily/2024-05-04
```

Response:
```json
{
  "date": "2024-05-04",
  "transaction_count": 5,
  "total_collection": 25000.00,
  "transactions": [...]
}
```

#### Get Monthly Collections
```
GET /api/reports/collections/monthly/2024-05
```

#### Get Fee Structure Report
```
GET /api/reports/fees/structure
```

#### Get Payment Methods Summary
```
GET /api/reports/payments/methods-summary
```

#### Get Students Blocked from Registration
```
GET /api/reports/alerts/registration-blocked
```

#### Get Overall Financial Summary
```
GET /api/reports/financial/summary
```

Response:
```json
{
  "total_students": 50,
  "total_assessment": 1350000.00,
  "total_collected": 900000.00,
  "total_receivables": 450000.00,
  "collection_rate": "66.67%"
}
```

---

## 🧪 Complete Workflow Example

This shows a realistic flow from student enrollment to payment and reporting.

### Step 1: Create Student
```bash
curl -X POST http://localhost:5000/api/students \
  -H "Content-Type: application/json" \
  -d '{
    "student_id": "2024-0050",
    "name": "Juan Dela Cruz",
    "course": "BS Computer Science",
    "status": "Active",
    "units_enrolled": 16,
    "scholarship_discount": 20
  }'
```

### Step 2: Setup Fees (if not already done)
```bash
curl -X POST http://localhost:5000/api/fees \
  -H "Content-Type: application/json" \
  -d '{
    "category": "Tuition",
    "fee_name": "Tuition - Per Unit",
    "amount": 1500,
    "description": "Tuition per unit"
  }'
```

### Step 3: Create Assessment (Add charges)
```bash
curl -X POST http://localhost:5000/api/assessments \
  -H "Content-Type: application/json" \
  -d '{
    "student_id": "2024-0050",
    "fee_id": 1,
    "amount": 24000,
    "semester": "First",
    "academic_year": "2024-2025"
  }'
```

### Step 4: Record Payment
```bash
curl -X POST http://localhost:5000/api/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "student_id": "2024-0050",
    "description": "Downpayment",
    "transaction_type": "Credit",
    "amount": 8000,
    "or_number": "OR-2024-050",
    "payment_date": "2024-05-04",
    "payment_method": "Cash"
  }'
```

### Step 5: View Account Summary
```bash
curl -X GET http://localhost:5000/api/reports/account-summary/2024-0050
```

### Step 6: Check Financial Summary
```bash
curl -X GET http://localhost:5000/api/reports/financial/summary
```

---

## 📱 Using Postman

1. **Create a new collection** named "Student Accounting System"
2. **Create folders** for:
   - Students
   - Fees
   - Assessments
   - Transactions
   - Reports
3. **Add requests** for each endpoint
4. **Use environment variables** for base URL:
   - Set `{{baseUrl}}` = `http://localhost:5000`
   - Use `{{baseUrl}}/api/students` in requests

---

## ✅ Common Response Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Request successful |
| 201 | Created - Resource created successfully |
| 400 | Bad Request - Missing or invalid data |
| 404 | Not Found - Resource doesn't exist |
| 500 | Server Error - Internal server error |

---

## 💾 Sample Test Data

You can use this data to populate the system:

### Students
- 2024-0001, Maria Santos, BS IT, Active, 18 units
- 2024-0002, Juan Reyes, BS CS, Active, 16 units
- 2024-0003, Ana Garcia, BS Civil Eng, Inactive, 12 units

### Fees
- Tuition: ₱1,500/unit
- Library: ₱500
- Lab: ₱300
- Medical: ₱200
- ID Validation: ₱150

---

For more details, see README.md
