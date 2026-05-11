# Student Accounting System - Backend Setup

A comprehensive Node.js + Express backend with MySQL database for managing student accounts, fees, payments, and financial reporting.

## 📋 Prerequisites

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MySQL** (v5.7 or higher) or **MariaDB** - [Download](https://www.mysql.com/downloads/) or [MariaDB](https://mariadb.org/download/)
- **npm** (comes with Node.js)

## 🚀 Quick Start Guide

### 1. Install Dependencies
```bash
npm install
```

### 2. Setup MySQL Database

#### Option A: Using MySQL Command Line
```bash
# Open MySQL/MariaDB command line
mysql -u root -p

# Then run the database schema
source database.sql
```

#### Option B: Using a GUI Tool (MySQL Workbench, DBeaver, etc.)
1. Create a new connection to your MySQL server
2. Open and execute the `database.sql` file
3. Database and all tables will be created automatically

### 3. Configure Environment Variables

Edit the `.env` file with your database credentials:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password_here
DB_NAME=student_accounting
DB_PORT=3306
SERVER_PORT=5000
NODE_ENV=development
```

### 4. Start the Server

**Development Mode (with auto-reload):**
```bash
npm run dev
```

**Production Mode:**
```bash
npm start
```

Server will start at: `http://localhost:5000`

## 📚 API Endpoints

### Students
- `GET /api/students` - Get all students
- `GET /api/students/:id` - Get student by ID
- `POST /api/students` - Create new student
- `PUT /api/students/:id` - Update student
- `DELETE /api/students/:id` - Delete student

### Fees
- `GET /api/fees` - Get all fees
- `GET /api/fees/category/:category` - Get fees by category
- `POST /api/fees` - Create new fee
- `PUT /api/fees/:id` - Update fee
- `DELETE /api/fees/:id` - Delete fee

### Transactions (Payments)
- `GET /api/transactions` - Get all transactions
- `GET /api/transactions/student/:id` - Get student's transactions
- `GET /api/transactions/range/:startDate/:endDate` - Get transactions by date range
- `POST /api/transactions` - Record new payment
- `PUT /api/transactions/:id` - Update transaction
- `DELETE /api/transactions/:id` - Delete transaction

### Assessments (Charges)
- `GET /api/assessments` - Get all assessments
- `GET /api/assessments/student/:id` - Get student's assessments
- `POST /api/assessments` - Create assessment
- `PUT /api/assessments/:id` - Update assessment
- `DELETE /api/assessments/:id` - Delete assessment

### Reports
- `GET /api/reports/account-summary/:studentId` - Get student account summary
- `GET /api/reports/all-accounts/summary` - Get all students' account summary
- `GET /api/reports/outstanding-balances/list` - Get students with outstanding balances
- `GET /api/reports/collections/daily/:date` - Get daily collections
- `GET /api/reports/collections/monthly/:yearMonth` - Get monthly collections
- `GET /api/reports/fees/structure` - Get fee structure report
- `GET /api/reports/payments/methods-summary` - Get payment methods summary
- `GET /api/reports/alerts/registration-blocked` - Get students who can't register
- `GET /api/reports/financial/summary` - Get overall financial summary

## 🗄️ Database Schema

### Tables

1. **students** - Student information and enrollment details
   - student_id (Primary Key)
   - name, course, status
   - units_enrolled, scholarship_discount

2. **fees_master** - Fee types and amounts
   - fee_id (Primary Key)
   - category, fee_name, amount

3. **student_assessments** - Student charges/assessments
   - assessment_id (Primary Key)
   - student_id, fee_id (Foreign Keys)
   - amount, semester, academic_year

4. **transactions** - Payment records (audit trail)
   - transaction_id (Primary Key)
   - student_id (Foreign Key)
   - amount, or_number, payment_date
   - payment_method, description

5. **payment_methods** - Available payment methods
6. **audit_logs** - System audit trail

### Views
- **student_account_summary** - Real-time account summaries for each student

## 💡 Example API Requests

### Create a Student
```bash
POST http://localhost:5000/api/students
Content-Type: application/json

{
  "student_id": "2024-0001",
  "name": "John Doe",
  "course": "BS Information Technology",
  "status": "Active",
  "units_enrolled": 18,
  "scholarship_discount": 0
}
```

### Create a Fee
```bash
POST http://localhost:5000/api/fees
Content-Type: application/json

{
  "category": "Tuition",
  "fee_name": "Tuition per Unit",
  "amount": 1500.00,
  "description": "Tuition fee per unit enrolled"
}
```

### Record a Payment
```bash
POST http://localhost:5000/api/transactions
Content-Type: application/json

{
  "student_id": "2024-0001",
  "description": "1st Installment",
  "transaction_type": "Credit",
  "amount": 5000.00,
  "or_number": "OR-2024-001",
  "payment_date": "2024-05-04",
  "payment_method": "Bank Transfer"
}
```

### Create Assessment
```bash
POST http://localhost:5000/api/assessments
Content-Type: application/json

{
  "student_id": "2024-0001",
  "fee_id": 1,
  "amount": 27000.00,
  "semester": "First",
  "academic_year": "2024-2025"
}
```

## 🐛 Troubleshooting

### Connection Error: "Access denied for user 'root'@'localhost'"
- Check your MySQL username and password in `.env`
- Ensure MySQL server is running

### Error: "Database doesn't exist"
- Run `database.sql` to create the database and tables
- Check the `DB_NAME` in `.env` matches the created database

### Port Already in Use
- Change `SERVER_PORT` in `.env` to another port (e.g., 5001)

### MySQL Connection Issues
- Verify MySQL is installed and running
- Check `DB_HOST`, `DB_USER`, `DB_PASSWORD` in `.env`
- On Windows, ensure MySQL service is running

## 📊 Key Features

✅ **Relational Database** - Properly normalized tables for data integrity
✅ **Real-time Calculations** - Account summaries calculated on-the-fly
✅ **Audit Trail** - Complete transaction history
✅ **Financial Reports** - Comprehensive reporting endpoints
✅ **Balance Alerts** - Track students with outstanding balances
✅ **Flexible Payment Tracking** - Multiple payment methods
✅ **Foreign Keys** - Data integrity with referential constraints
✅ **Indexes** - Optimized queries for performance

## 📝 Notes

- All amounts are stored with 2 decimal precision (DECIMAL 10,2)
- Scholarship discounts are percentages (0-100)
- Payment type should be 'Credit' for payments, 'Debit' for charges
- OR Number is unique and required for payment tracking
- All timestamps use UTC

## 🔐 Security Considerations

For production use:
- Use environment variables for sensitive data
- Implement authentication/authorization
- Use HTTPS for API calls
- Add input validation and sanitization
- Implement rate limiting
- Use prepared statements (already implemented)

---

**Created:** May 2024
**Backend:** Node.js + Express
**Database:** MySQL/MariaDB
