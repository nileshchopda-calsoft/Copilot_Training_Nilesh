# 📘 GitHub Copilot Hands-On: Production-Grade Testing

### Step 1 — Setup

**Prompt:**

```
Please setup a python environment for my project in ".venv" with libraries to be installed- pytest, pytest-mock, pytest-cov for creating test cases to my python project.
```
 must show output like below or similar

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install pytest pytest-mock pytest-cov
```

---

### Step 2 — Create Application Code (`bank_account.py`)

```python
class BankAccount:
    def __init__(self, initial_balance=0, notification_system=None):
        if initial_balance < 0:
            raise ValueError("Initial balance cannot be negative.")
        self.balance = initial_balance
        self.notification_system = notification_system

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive.")
        self.balance += amount
        if self.notification_system:
            self.notification_system.notify(f"Deposited {amount}, new balance: {self.balance}")

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive.")
        if amount > self.balance:
            raise ValueError("Cannot withdraw more than the current balance.")
        self.balance -= amount
        if self.notification_system:
            self.notification_system.notify(f"Withdrew {amount}, new balance: {self.balance}")

    def get_balance(self):
        return self.balance
```

---

### Step 3 — Baseline Unit Tests

**Prompt:**

```
Generate pytest unit tests for the BankAccount class. 
- Cover constructor validation, valid deposits and withdrawals, boundary conditions (zero, negative, very large amounts), floating-point precision handling, and exceptions. 
- Use pytest.raises for errors and Arrange-Act-Assert structure.
```

May show output like below or similar:

```bash
pytest -q
```

---

### Step 4 - Add function to determine account type by age

**prompt:**
```
Create "get_account_type" to get account type of bank based on age. If age >18 then Minor account, if between 18 and 60 then Regular else its Senior Account.

Add comprehensive pytest unit tests for the get_account_type method in BankAccount class. With Below Instructions:

    Create a new test class in test file with test cases covering:
    1. Minor account classification (age 16)
    2. Regular account classification (age 30) 
    3. Senior account classification (age 65)
    4. Boundary condition at age 18 (should be Regular)
    5. Boundary condition at age 60 (should be Senior)
    6. Edge cases: age 0, age 17, age 59
    7. Invalid age handling (negative ages)

Use Arrange-Act-Assert structure, group tests in TestBankAccountGetAccountType class, and include descriptive test names and docstrings.
```

### Step 5 — Refactor & Expand Coverage

**Prompt:**

```
Refactor the tests to group them logically (constructor, deposit, withdraw etc.). Replace repetitive cases with pytest parameterized tests, add stress tests simulating multiple transactions, and confirm invalid operations do not change account state. Use fixtures for reusable setup.
```

May show output like below or similar::

```bash
pytest -q --maxfail=1 --disable-warnings -v
```

---

### Step 6 — Integration Tests with Mocks

**Prompt:**

```
Write integration-style pytest tests using unittest.mock. Verify that notification_system.notify is called with the correct message after successful deposits and withdrawals, and confirm it is not called for failed or invalid operations. Use assert_called_once_with and assert_not_called for strictness.
```

May show output like below or similar:

```bash
pytest -q
```

---

### Step 7 — Production-Ready Enhancements

**Prompt:**

```
Enhance the test suite for production readiness: add resilience tests ensuring state consistency after failed transactions, enforce type validation (reject strings or None as amounts), and generate a pytest command with coverage and XML reporting suitable for CI pipelines.
```

May show output like below or similar:

```bash
pytest --cov=bank_account --junitxml=report.xml
```

---

✅ **End Result:** You now have a **production-grade test suite** with unit tests, integration tests, edge case coverage, and CI/CD-ready reporting.

# Adios! You have completed this handson exercise.
---
