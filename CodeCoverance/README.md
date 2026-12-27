# Code Coverage Analysis in Python with Pytest

**Course:** 192-211 Automated Software Testing
**Student:** Phone Pyae (6705140070)
**Institution:** Siam University
---
## 1. Introduction

Code coverage is a software testing metric that measures how much of a program's source code is executed when automated tests are performed.

It helps developers identify parts of the program that have not been tested, including statements, branches, and conditional logic.

However, achieving 100% code coverage does not necessarily mean that a program is free from defects. A test suite may execute every line of code without checking all possible conditions or input combinations.

This project demonstrates code coverage analysis using Python's `coverage.py` and `pytest-cov` through two case studies:

1. **Parcel Shipping System (`shipping.py`)** – Demonstrates the difference between incomplete and comprehensive test suites.
2. **Role-Based Access Control (`access.py`)** – Demonstrates how 100% statement and branch coverage can still leave important conditions untested.

## 2. Project Objectives

The objectives of this exercise are to:

- Understand the purpose of code coverage in automated software testing.
- Measure statement and branch coverage using pytest.
- Identify untested code and missing test cases.
- Compare weak and complete test suites.
- Understand the limitations of 100% code coverage.
- Apply appropriate testing techniques to improve test quality.

## 3. Project Structure

```text
Code-Coverage/
│
├── access.py
├── test_access_weak.py
├── test_access_complete.py
│
├── shipping.py
├── test_shipping.py
├── test_shipping_complete.py
│
├── htmlcov/
│
└── README.md
```

| File                        | Description                              |
| --------------------------- | ---------------------------------------- |
| `access.py`                 | Role-based access control implementation |
| `test_access_weak.py`       | Weak tests for access control            |
| `test_access_complete.py`   | Complete condition test cases            |
| `shipping.py`               | Parcel shipping calculation functions    |
| `test_shipping.py`          | Weak shipping test suite                 |
| `test_shipping_complete.py` | Extended shipping test suite             |
| `htmlcov/`                  | Generated HTML coverage reports          |
| `README.md`                 | Project documentation                    |

## 4. Understanding Code Coverage

Code coverage can be measured at different levels.

### 4.1 Statement Coverage

Statement coverage measures the percentage of executable statements that are executed during testing.

**Formula:**

Statement Coverage = (Executed Statements / Total Statements) × 100%

A test suite may achieve 100% statement coverage without testing every possible outcome of a decision.

### 4.2 Branch Coverage

Branch coverage measures whether each possible outcome of a decision has been executed.

For example, an `if` statement should be tested with both True and False outcomes.

**Formula:**

Branch Coverage = (Executed Branches / Total Branches) × 100%

In pytest, branch coverage can be enabled using:

```bash
--cov-branch
```

### 4.3 Condition Coverage

Condition coverage checks the individual Boolean expressions within a compound condition.

For example:

```python
if user_role == "admin" and is_active:
```

There are two individual conditions:

- `user_role == "admin"`
- `is_active`

Both conditions should be evaluated as True and False.

### 4.4 Multiple Condition Coverage and MC/DC

Multiple Condition Coverage checks all possible combinations of individual Boolean conditions.

For two Boolean conditions, there are four combinations:

| Condition A | Condition B | Result of A and B |
| ----------- | ----------- | ----------------- |
| True        | True        | True              |
| True        | False       | False             |
| False       | True        | False             |
| False       | False       | False             |

Modified Condition/Decision Coverage (MC/DC) is a related but distinct criterion. It checks that each condition can independently affect the overall decision outcome.

## 5. Case Study 1: Parcel Shipping System

### 5.1 System Under Test

The shipping system calculates delivery costs based on parcel weight and whether express shipping is selected.

```python
def calculate_shipping(weight, express=False):
    if weight <= 0:
        raise ValueError("Weight must be a positive number.")

    base = weight * 2

    if express:
        base = base * 1.5

    if weight > 100:
        base = base + 50

    return base


def free_shipping_eligible(order_total):
    return order_total >= 1000
```

### 5.2 Weak Test Suite

The initial test suite checks only standard and express shipping.

File: `test_shipping.py`

```python
from shipping import calculate_shipping

def test_basic_shipping():
    assert calculate_shipping(10) == 20

def test_express_shipping():
    assert calculate_shipping(10, express=True) == 30
```

**Coverage Results**

```text
Name          Stmts   Miss  Cover   Missing
-------------------------------------------
shipping.py      11      3    73%   3, 8, 12
-------------------------------------------
TOTAL            11      3    73%
```

**Identified Problems**

- Invalid weights are not tested.
- The heavy parcel surcharge is not tested.
- The free shipping eligibility function is not tested.

The test suite executes only part of the shipping system, leaving several important conditions unchecked.

### 5.3 Complete Test Suite

The extended test suite includes additional cases for invalid input, heavy parcels, and free shipping eligibility.

File: `test_shipping_complete.py`

```python
import pytest
from shipping import calculate_shipping, free_shipping_eligible

def test_basic_shipping():
    assert calculate_shipping(10) == 20

def test_express_shipping():
    assert calculate_shipping(10, express=True) == 30

def test_negative_weight():
    with pytest.raises(ValueError):
        calculate_shipping(-5)

def test_heavy_surcharge():
    assert calculate_shipping(150) == 350

def test_free_shipping_eligible():
    assert free_shipping_eligible(1000) is True
    assert free_shipping_eligible(1500) is True
```

**Coverage Results (As Recorded in the Original Exercise)**

```text
Name          Stmts   Miss Branch BrPart  Cover
------------------------------------------------
shipping.py      11      0      6      0   100%
------------------------------------------------
TOTAL            11      0      6      0   100%
```

### 5.4 Test Suite Comparison

| Test Case                 | Weak Suite  | Complete Suite |
| ------------------------- | ----------- | -------------- |
| Standard shipping         | Covered     | Covered        |
| Express shipping          | Covered     | Covered        |
| Invalid weight            | Not covered | Covered        |
| Heavy parcel surcharge    | Not covered | Covered        |
| Free shipping eligibility | Not covered | Covered        |

The extended test suite covers more functionality and provides better testing of the shipping system.

**Important verification:** The displayed complete suite tests only negative weight, not zero weight. It also tests only the True outcome of `free_shipping_eligible()`. Therefore, the recorded 100% branch coverage should be verified by rerunning the tests. Add tests for zero weight, weight boundaries, and an order total below 1000 to check the missing cases.

## 6. Case Study 2: Role-Based Access Control

### 6.1 System Under Test

The access control system determines whether a user is allowed to access a protected function.

File: `access.py`

```python
def check_acces(user_role, is_active):
    access = "denied"

    if user_role == "admin" and is_active:
        access = "granted"

    return access
```

Access is granted only when the user has an administrator role and their account is active.

### 6.2 The Illusion of 100% Coverage

The weak test suite contains two test cases.

File: `test_access_weak.py`

```python
from access import check_acces

def test_admin_active():
    assert check_acces("admin", True) == "granted"

def test_user_inactive():
    assert check_acces("user", False) == "denied"
```

**Coverage Results**

```text
Name        Stmts   Miss Branch BrPart  Cover
------------------------------------------------
access.py       5      0      2      0   100%
------------------------------------------------
TOTAL           5      0      2      0   100%
```

Although both statement and branch coverage report 100%, the test suite does not verify every combination of the two Boolean conditions.

This happens because Python uses short-circuit evaluation.

For example:

```python
check_acces("user", False)
```

Python evaluates the first condition as False. Because the conditions use `and`, Python does not need to evaluate the second condition.

As a result, the weak test suite does not verify whether an administrator with an inactive account is denied access.

### 6.3 Complete Condition Test Suite

To address the missing combinations, the complete test suite checks all four possible combinations.

File: `test_access_complete.py`

```python
from access import check_acces

def test_admin_active_granted():
    assert check_acces("admin", True) == "granted"

def test_admin_inactive_denied():
    assert check_acces("admin", False) == "denied"

def test_non_admin_active_denied():
    assert check_acces("user", True) == "denied"

def test_non_admin_inactive_denied():
    assert check_acces("user", False) == "denied"
```

### 6.4 Truth Table

| User is Admin | Account Active | Expected Result |
| ------------- | -------------- | --------------- |
| True          | True           | Granted         |
| True          | False          | Denied          |
| False         | True           | Denied          |
| False         | False          | Denied          |

The complete suite checks all four combinations, including the cases missing from the weak suite.

It helps detect potential security problems, such as accidentally granting access to inactive administrators.

## 7. Testing Tools and Commands

This project uses two Python testing tools.

**coverage.py**

A Python tool that measures which parts of the source code are executed during testing.

**pytest-cov**

A pytest plugin that integrates coverage.py with pytest and generates coverage reports.

### 7.1 Install Dependencies

```bash
pip install pytest pytest-cov
```

### 7.2 Run Tests

Run all tests from the project directory:

```bash
python -m pytest -v
```

### 7.3 Generate a Statement Coverage Report

```bash
python -m pytest test_shipping.py --cov=shipping --cov-report=term-missing
```

### 7.4 Generate a Branch Coverage Report

```bash
python -m pytest test_shipping_complete.py --cov=shipping --cov-report=term-missing --cov-branch
```

### 7.5 Test Access Control

```bash
python -m pytest test_access_weak.py --cov=access --cov-report=term-missing --cov-branch
```

```bash
python -m pytest test_access_complete.py --cov=access --cov-report=term-missing --cov-branch
```

### 7.6 Generate an HTML Coverage Report

```bash
python -m pytest test_shipping_complete.py --cov=shipping --cov-report=html
```

The report is generated inside the `htmlcov/` directory.

Open `htmlcov/index.html` in a web browser to view the report.

The HTML report uses different colors to identify coverage:

- **Green:** Executed statements.
- **Red:** Statements that were not executed.
- **Yellow:** Partially covered branches.

## 8. Key Findings

The two case studies demonstrate several important points about automated software testing.

1. **Coverage does not guarantee software quality.** It measures code execution, not whether the tests correctly verify the requirements.

2. **Weak test suites leave gaps.** Testing only normal inputs may miss invalid inputs, boundary conditions, and alternative decision outcomes.

3. **100% coverage does not guarantee complete condition testing.** The access control example demonstrates how compound Boolean conditions can contain untested combinations.

4. **Additional testing techniques are necessary.** Boundary Value Analysis, Equivalence Partitioning, and exception testing help identify problems that basic coverage measurements may not reveal.

5. **Branch coverage provides additional information.** Using `--cov-branch` helps identify decision outcomes that statement coverage alone may not show.

## 9. Conclusion

This exercise demonstrates how code coverage can help evaluate the effectiveness of automated test suites using Python and pytest.

The parcel shipping example shows how additional tests can improve coverage by checking invalid inputs, shipping surcharges, and free shipping conditions.

The access control example demonstrates that even 100% statement and branch coverage may not be sufficient to verify every combination of compound Boolean conditions.

Overall, code coverage is a useful tool for identifying untested parts of a program, but it should be combined with other testing techniques to produce more reliable and effective test suites.
