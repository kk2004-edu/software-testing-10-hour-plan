# Testing Theory And Test Case Design

This note is designed for fast learning. First understand the idea, then copy the method into real cases.

## 1. What Testing Is

Software testing is not just clicking around. It is the process of checking whether software meets requirements and finding risks before users find them.

You should always ask three questions:

1. What should this feature do?
2. What inputs, states, or operations may break it?
3. How can I prove the result is correct?

Common testing goals:

- Verify normal business flows.
- Find defects in abnormal flows.
- Check boundary and special data.
- Confirm error messages are clear.
- Reduce regression risk after changes.

## 2. What A Test Case Contains

A test case is a clear step-by-step check. A good case lets another person run the same test and get the same expected result.

Core fields:

| Field | Meaning | Example |
| --- | --- | --- |
| Case ID | Unique number | TC-LOGIN-001 |
| Title | What this case checks | Login with valid account |
| Precondition | What must already be true | User account exists |
| Test Data | Data used in the case | username, password |
| Steps | Exact operations | Enter username, enter password, click Login |
| Expected Result | Correct result | Login succeeds and home page appears |
| Priority | Importance | High |

Simple formula:

```text
Requirement + test data + operation steps + expected result = test case
```

## 3. Equivalence Partitioning

Equivalence partitioning means dividing input data into groups. Data in the same group should produce similar results, so you pick representative values instead of testing every possible value.

Use it when an input has clear valid and invalid categories.

Example requirement:

```text
Username must be 6-12 characters and can contain letters and numbers.
```

Equivalence classes:

| Class | Example | Expected Result |
| --- | --- | --- |
| Valid length and valid characters | test123 | Valid |
| Empty input | empty | Invalid |
| Too short | abc | Invalid |
| Too long | testuser123456 | Invalid |
| Contains special character | test@123 | Invalid |

Quick method:

1. Find the input rule.
2. Split valid classes.
3. Split invalid classes.
4. Pick 1-2 representative values from each class.
5. Turn each representative value into a test case.

## 4. Boundary Value Analysis

Boundary value analysis focuses on values near the edge of a rule. Many bugs happen at minimum, maximum, just inside, and just outside the boundary.

Use it when a requirement contains numbers, length, amount, date range, quantity, or file size.

Example requirement:

```text
Age must be between 18 and 60.
```

Boundary cases:

| Input | Why Test It | Expected Result |
| --- | --- | --- |
| 17 | Just below minimum | Invalid |
| 18 | Minimum boundary | Valid |
| 19 | Just above minimum | Valid |
| 59 | Just below maximum | Valid |
| 60 | Maximum boundary | Valid |
| 61 | Just above maximum | Invalid |

Common boundary pattern:

```text
min - 1, min, min + 1, normal value, max - 1, max, max + 1
```

For length rules, use the same idea.

Example:

```text
Password length must be 8-20 characters.
```

Test lengths:

```text
7, 8, 9, 19, 20, 21
```

## 5. Difference Between Equivalence Classes And Boundaries

| Method | Main Question | Best For |
| --- | --- | --- |
| Equivalence partitioning | What kinds of data should I test? | Valid and invalid categories |
| Boundary value analysis | What edge values should I test? | Ranges, lengths, numbers, dates |

Simple memory trick:

- Equivalence class decides the groups.
- Boundary value decides the edges.

In real work, use them together.

Example:

```text
Amount must be 1-9999.
```

Equivalence classes:

- Valid amount: 1-9999.
- Invalid amount: less than 1.
- Invalid amount: greater than 9999.
- Invalid amount: non-number.
- Invalid amount: empty.

Boundary values:

- 0, 1, 2, 9998, 9999, 10000.

## 6. How To Design Cases Fast

Use this 5-step process:

1. Read the requirement and mark rules.
2. List normal flow.
3. List abnormal flow.
4. Add equivalence classes.
5. Add boundary values.

Example feature:

```text
Login requires username and password. Username cannot be empty. Password length is 8-20.
```

Case ideas:

| Case ID | Scenario | Test Data | Expected Result |
| --- | --- | --- | --- |
| TC-LOGIN-001 | Valid login | Existing user, correct password | Login succeeds |
| TC-LOGIN-002 | Empty username | Empty username, valid password | Show username required |
| TC-LOGIN-003 | Empty password | Valid username, empty password | Show password required |
| TC-LOGIN-004 | Wrong password | Valid username, wrong password | Login fails |
| TC-LOGIN-005 | Password length 7 | 7-character password | Invalid |
| TC-LOGIN-006 | Password length 8 | 8-character password | Valid format |
| TC-LOGIN-007 | Password length 20 | 20-character password | Valid format |
| TC-LOGIN-008 | Password length 21 | 21-character password | Invalid |

## 7. Common Beginner Mistakes

- Only testing the happy path.
- Writing vague expected results like "works normally".
- Forgetting empty input and invalid input.
- Forgetting boundaries.
- Mixing multiple checks in one case.
- Not preparing test data before running the case.

Better expected results:

| Weak | Better |
| --- | --- |
| Login failed | Error message says password is incorrect |
| Page normal | User stays on login page and no token is created |
| Save success | New record appears in list and database status is saved |

## 8. Interview Answer Templates

Question: How do you design test cases?

Answer:

> I first analyze the requirement and identify normal and abnormal flows. Then I use equivalence partitioning to cover valid and invalid input groups, and boundary value analysis to cover edge values. For each case, I write preconditions, test data, steps, and expected results. Finally, I prioritize important business flows and high-risk cases.

Question: What is equivalence partitioning?

Answer:

> Equivalence partitioning divides input data into valid and invalid groups. Data in the same group should have similar behavior, so I choose representative values from each group to reduce repeated testing while keeping useful coverage.

Question: What is boundary value analysis?

Answer:

> Boundary value analysis tests values around the minimum and maximum limits, such as min-1, min, min+1, max-1, max, and max+1. It is useful because many bugs appear near input boundaries.

## 9. Practice Tasks

Finish these tasks in `exercises/test-case-design.md`.

1. Add 4 more login cases.
2. Design equivalence classes for a phone number field.
3. Design boundary cases for age 18-60.
4. Write cases for password length 8-20.
5. Write cases for shopping cart quantity 1-99.

