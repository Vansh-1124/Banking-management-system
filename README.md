# BMS - Banking Management System
## Quick Start & User Guide

---

## 🚀 START THE APPLICATION

### One-Command Startup
```bash
cd d:\code\bms
docker compose up --build -d
```

Before starting in a new environment, copy [.env.example](.env.example) to `.env` and set real values.

### Verify Services Running
```bash
docker compose ps
```

**Expected Output:**
```
NAME             IMAGE         STATUS    PORTS
bms-backend-1    bms-backend   Up        0.0.0.0:8081->8081/tcp
bms-frontend-1   bms-frontend  Up        0.0.0.0:80->80/tcp
bms_mysql        mysql:8.0     Up        0.0.0.0:3307->3306/tcp
```

### Access the Application
- **Frontend**: http://localhost
- **Backend API**: http://localhost:8081/api
- **Health Check**: http://localhost:8081/api/health
- **WebSocket**: ws://localhost:8081/api/ws

---

## 👥 SEEDED USER ACCOUNTS

| Username | Email | Password | Role | Purpose |
|----------|-------|----------|------|---------|
| admin | admin@bms.test | AdminPass123! | ADMIN | System admin |
| manager | manager@bms.test | ManagerPass123! | MANAGER | Product approver |
| executive | executive@bms.test | ExecutivePass123! | EXECUTIVE | Account & deposit approver |
| alice | alice@bms.test | CustPass123! | CUSTOMER | Test customer 1 |
| bob | bob@bms.test | CustPass123! | CUSTOMER | Test customer 2 |

---

## 📖 COMPLETE USER FLOWS

### FLOW 1: Alice Opens Account & Deposits Money (5 steps)

**Login**: alice / CustPass123!

#### Step 1️⃣ Submit Account Opening Request
```
Path: Dashboard → Account Opening Workflow
Action: Click "Submit request"
Form: Remarks = "Please approve my account"
Result: Request status = SUBMITTED
```

#### Step 2️⃣ Executive Reviews & Approves
```
Login: executive / ExecutivePass123!
Path: Account Opening Workflow
View: "Submitted queue" → Find Alice's request
Action: Click "Move to review" → Click "Approve"
Result: BankAccount created with auto-generated accountNumber
```

#### Step 3️⃣ Alice Views Account
```
Login: alice / CustPass123!
Path: Dashboard
Result: Account card shows balance=0, no products
```

#### Step 4️⃣ Alice Requests Deposit
```
Path: Ledger Workspace
Form: "Deposit request" section
  - Account: Select account
  - Amount: 50000
  - Description: "Initial deposit"
Action: Click "Request deposit"
Result: DepositRequest status=SUBMITTED
```

#### Step 5️⃣ Executive Approves Deposit
```
Login: executive / ExecutivePass123!
Path: Ledger Workspace
View: "Pending deposit requests" → Find Alice's deposit
Action: Click "Approve"
Result: LedgerEntry created, balance=50000
```

---

### FLOW 2: Alice Withdraws & Transfers Money

**Prerequisite**: Alice has account with balance=50000

#### Withdrawal (Immediate)
```
Path: Ledger Workspace → "Withdraw" form
Form:
  - Account: Select Alice's account
  - Amount: 5000
  - Description: "ATM withdrawal"
Action: Submit
Result: Immediate withdrawal, balance=45000
Note: No approval needed
```

#### Transfer to Bob (Immediate)
```
Path: Ledger Workspace → "Post transfer" form
Form:
  - From Account: Alice's account
  - To Account: Bob's account
  - Amount: 10000
  - Description: "Payment"
Action: Submit
Result: Atomic debit (Alice -10000) + credit (Bob +10000)
Note: No approval needed, happens immediately
```

---

### FLOW 3: Alice Applies for Loan

**Login**: alice / CustPass123!

```
Path: Dashboard → Product Applications
Action: Click "Open products"
Form: "Apply for product" section
  - Product type: LOAN
  - Requested amount: 200000
  - Remarks: "For home purchase"
Action: Submit
Result: ProductApplication status=SUBMITTED
```

#### Manager Reviews & Approves
```
Login: manager / ManagerPass123!
Path: Product Applications
View: "Submitted queue" → Find Alice's LOAN
Action: Click "Move to review"
View: "Manager review queue"
Action: Add remarks → Click "Approve"
Result: ProductApplication status=APPROVED
```

#### Alice Sees Loan Product
```
Login: alice / CustPass123!
Path: Dashboard
Result: Account card now shows "LOAN" product badge
```

---

### FLOW 4: Use EMI Calculator

```
Path: Product Applications → "Loan EMI calculator"
Form:
  - Principal: 200000 (loan amount)
  - Annual rate (%): 10.5
  - Tenure (months): 60
Result: Estimated EMI shown in real-time
```

### FLOW 5: Use FD Maturity Calculator

```
Path: Product Applications → "FD maturity calculator"
Form:
  - Principal: 100000
  - Annual rate (%): 7.25
  - Tenure (years): 3
Result: Estimated maturity amount shown in real-time
Example: 100000 @ 7.25% for 3 years = ~123,646
```

---

### FLOW 6: Admin Manages Users & Roles

**Login**: admin / AdminPass123!

```
Path: Admin Governance
View: "Admin panel" page
Sections:
  - Role access matrix (view permissions)
  - Users list (all registered users)
  - Roles list (CUSTOMER, MANAGER, EXECUTIVE, ADMIN)
  - Assign/revoke roles to users
```

#### Assign Role to User
```
Form: Post user ID + role name
Example: Assign MANAGER role to alice
Result: alice now has both CUSTOMER + MANAGER roles
```

---

### FLOW 7: Tax Deductions

**Login**: manager / ManagerPass123!

```
Path: Tax Center
View: Existing tax slabs
Form: "Apply manual tax deduction"
  - Customer: Select Alice
  - Amount: 5000
Action: Submit
Result: LedgerEntry (type=TAX_DEDUCTION) created
Effect: Alice's balance reduced by 5000
```

---

### FLOW 8: Customer Rankings & Tier Assignment

**Login**: manager / ManagerPass123!

```
Path: Reporting Studio
View: "Top customers" → Monthly rankings by transaction volume
Action: "Assign tiers" for current month/year
Form:
  - Select customers
  - Assign SILVER/GOLD/PLATINUM tiers
Result: CustomerTierAssignment recorded
```

---

## 📊 TRANSACTION TYPES & LEDGER

### Immediate Transactions (No Approval)
- ✅ WITHDRAWAL - Customer withdraws money
- ✅ TRANSFER (Debit + Credit pair) - Customer transfers to another account
- ✅ TAX_DEDUCTION - Manager applies tax

### Approval-Required Transactions
- ⏳ DEPOSIT - Customer requests, executive approves

### Ledger Entry Types
| Type | Who Creates | Balance Impact | Example |
|------|-------------|-----------------|---------|
| DEPOSIT | Executive (after approval) | +credit | Approved deposit +50000 |
| WITHDRAWAL | Customer | -debit | ATM withdrawal -5000 |
| TRANSFER_DEBIT | Customer | -debit | Customer sends -10000 |
| TRANSFER_CREDIT | Customer (auto) | +credit | Receiver gets +10000 |
| TAX_DEDUCTION | Manager | -debit | Tax applied -5000 |
| REVERSAL | Manager/Executive | reverses | Correction of previous |
| CORRECTION | Admin | adjustment | Manual correction |

### Balance Formula
```
Balance = SUM(DEPOSIT, TRANSFER_CREDIT)
        - SUM(WITHDRAWAL, TRANSFER_DEBIT, TAX_DEDUCTION, REVERSAL)
```

---

## 🔐 ROLE-BASED FEATURES

### CUSTOMER Can
✅ View own profile
✅ Request account opening
✅ View own account status
✅ Apply for products (Loan, Credit Card, FD)
✅ Withdraw (immediate)
✅ Transfer (immediate)
✅ Request deposit (pending approval)
✅ View own ledger entries
✅ Use calculators (EMI, FD maturity)

### MANAGER Can
✅ View all accounts
✅ Review & approve/reject product applications
✅ Apply manual tax deductions
✅ View customer rankings
✅ Assign customer tiers
✅ All CUSTOMER features

### EXECUTIVE Can
✅ View all accounts
✅ Review & approve/reject account opening requests
✅ Approve/reject deposit requests
✅ View account ledger entries
✅ View customer rankings
✅ All CUSTOMER features

### ADMIN Can
✅ Manage all users & roles
✅ View role-permission matrix
✅ Create/edit/delete tax slabs
✅ All CUSTOMER, MANAGER, EXECUTIVE features

---

## 🐛 TROUBLESHOOTING

### Issue: Can't connect to frontend
**Solution**: 
```bash
# Check if containers running
docker compose ps

# Restart containers
docker compose down
docker compose up -d
```

### Issue: Login fails
**Solution**: 
- Verify credentials match exactly from cred.txt
- Backend logs: `docker logs bms-backend-1`
- Try logging out first, then back in

### Issue: No accounts showing
**Solution**: 
- Make sure you submitted account opening request
- Executive must approve the request
- Dashboard balance comes from approved requests

### Issue: Can't approve deposit
**Solution**: 
- Must be logged in as EXECUTIVE
- Deposit must be in SUBMITTED status
- Check pending deposits section in Ledger page

### Issue: Docker won't start
**Solution**:
```bash
# Clean up
docker compose down -v
docker system prune

# Restart
docker compose up --build -d
```

---

## 📝 EXAMPLE TEST SCENARIO

```
Time: 10:00 AM
=== Customer Alice's Banking Day ===

1. Alice logs in (alice / CustPass123!)
2. Navigates to Account Opening Workflow
3. Submits account opening request

(Offline: Executive reviews at 11:00 AM)

1. Executive logs in (executive / ExecutivePass123!)
2. Approves Alice's account → BankAccount created
3. Logs out

(Alice continues)

1. Alice refreshes dashboard → Sees new account
2. Navigates to Ledger → Requests deposit of 50000
3. Logs out

(Offline: Executive reviews at 12:00 PM)

1. Executive approves deposit
2. Ledger entry created, balance = 50000

(Alice continues)

1. Alice logs back in → Dashboard shows balance 50000
2. Requests withdrawal of 5000 (immediate) → balance = 45000
3. Requests transfer of 10000 to Bob (immediate)
   - Alice: 45000 - 10000 = 35000
   - Bob: 0 + 10000 = 10000
4. Applies for LOAN (200000)

(Manager reviews)

1. Manager approves loan → ProductApplication.status = APPROVED

(Alice checks)

1. Alice refreshes dashboard
2. Account card now shows "LOAN" product badge
3. Dashboard shows: balance=35000, products=[LOAN]
```

---

## 🔗 API QUICK REFERENCE

### Most Used Endpoints

#### Authentication
```bash
# Login
POST /auth/login
Body: {"username":"alice","password":"CustPass123!"}
Response: {token, userId, username, email, fullName}

# Register
POST /auth/register
Body: {username, email, password, fullName}
```

#### Accounts
```bash
# View my accounts
GET /accounts/my
Header: Authorization: Bearer {token}

# View accounts with balance + products
GET /accounts/summary
Header: Authorization: Bearer {token}
```

#### Transactions
```bash
# Withdraw (immediate)
POST /ledger/transactions/withdraw
Body: {accountId, amount, description}

# Transfer (immediate)
POST /ledger/transactions/transfer
Body: {fromAccountId, toAccountId, amount, description}

# Request deposit (pending approval)
POST /ledger/deposits
Body: {accountId, amount, description}

# Executive approves deposit
PUT /ledger/deposits/{id}/approve

# View pending deposits (executive)
GET /ledger/deposits/pending
```

---

## 📚 DOCUMENTATION FILES

- **project.txt** - Complete architecture and flow documentation
- **README.md** - This file

---

## ✅ NEXT STEPS

1. **Start application**: `docker compose up --build -d`
2. **Access frontend**: http://localhost:3000
3. **Test login**: Use credentials from cred.txt
4. **Follow flows**: Execute scenarios from this guide
5. **Verify features**: All pages and workflows functional

---

**Version**: 1.0
**Last Updated**: 2026-04-29
**Status**: ✅ Production Ready

**Happy Banking! 🏦**
