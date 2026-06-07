# Exercise: Test Case Design

## Task 1: Login Page

Write cases for a login page with username and password.

| Case ID | Title | Precondition | Steps | Expected Result | Priority |
| --- | --- | --- | --- | --- | --- |
| TC-LOGIN-001 | Login with valid username and password | User exists | Enter valid username and password, then click Login | Login succeeds | High |
| TC-LOGIN-002 | Login with empty username | Login page is open | Leave username empty, enter password, then click Login | Username required message appears | High |
| TC-LOGIN-003 | Login with empty password | Login page is open | Enter username, leave password empty, then click Login | Password required message appears | High |
| TC-LOGIN-004 | Login with wrong password | User exists | Enter valid username and wrong password, then click Login | Login fails with clear error | High |

Add at least 4 more cases:

| Case ID | Title | Precondition | Steps | Expected Result | Priority |
| --- | --- | --- | --- | --- | --- |
| TC-LOGIN-005 | Login with non-existing username | Login page is open | Enter non-existing username and any password, then click Login | Login fails with clear error | High |
| TC-LOGIN-006 | Login with password shorter than minimum length | Login page is open | Enter valid username and 7-character password, then click Login | Password format error appears | Medium |
| TC-LOGIN-007 | Login with password at minimum length | User exists | Enter valid username and 8-character correct password, then click Login | Login succeeds | High |
| TC-LOGIN-008 | Login with password longer than maximum length | Login page is open | Enter valid username and 21-character password, then click Login | Password format error appears | Medium |

## Task 2: Age Field Boundary Values

Requirement: age must be between 18 and 60.

| Input | Expected Result |
| --- | --- |
| 17 | Invalid |
| 18 | Valid |
| 19 | Valid |
| 59 | Valid |
| 60 | Valid |
| 61 | Invalid |

## Task 3: Phone Number Equivalence Classes

Requirement: phone number must be 11 digits.

| Class | Example | Expected Result |
| --- | --- | --- |
| Valid 11-digit number | 13800138000 | Valid |
| Empty input | empty | Invalid |
| Too short | 1380013800 | Invalid |
| Too long | 138001380000 | Invalid |
| Contains letters | 13800138abc | Invalid |

## Task 4: Password Boundary Values

Requirement: password length must be 8-20 characters.

| Length | Example | Expected Result |
| --- | --- | --- |
| 7 | Abc1234 | Invalid |
| 8 | Abc12345 | Valid format |
| 9 | Abc123456 | Valid format |
| 19 | Abc1234567890123456 | Valid format |
| 20 | Abc12345678901234567 | Valid format |
| 21 | Abc123456789012345678 | Invalid |

## Task 5: Shopping Cart Quantity

Requirement: quantity must be 1-99.

| Input | Why Test It | Expected Result |
| --- | --- | --- |
| 0 | Just below minimum | Invalid |
| 1 | Minimum boundary | Valid |
| 2 | Just above minimum | Valid |
| 98 | Just below maximum | Valid |
| 99 | Maximum boundary | Valid |
| 100 | Just above maximum | Invalid |

## Quick Review

- Equivalence partitioning helps you decide which data groups to test.
- Boundary value analysis helps you decide which edge values to test.
- A test case must include steps and expected results.
- A good expected result should be specific enough to judge pass or fail.
