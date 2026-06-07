# Interview Notes

## Boundary Value Analysis

Boundary value analysis focuses on values near the edge of an input range because defects often appear around minimum and maximum limits.

Example: age range 18-60.

Important cases:

- 17: invalid, below minimum.
- 18: valid, minimum boundary.
- 19: valid, just above minimum.
- 59: valid, just below maximum.
- 60: valid, maximum boundary.
- 61: invalid, above maximum.

## Equivalence Partitioning

Equivalence partitioning divides input data into groups that should behave similarly. One representative value from each group is usually enough for basic coverage.

Example: phone number field.

- Valid class: 11-digit phone number.
- Invalid class: empty input.
- Invalid class: fewer than 11 digits.
- Invalid class: more than 11 digits.
- Invalid class: contains letters or special characters.

## Database And Logs

In real work, testers often use SQL to verify whether front-end operations changed backend data correctly. Linux commands are used to inspect logs and find error messages, request IDs, or exception stacks.

Common answer:

> If a user reports that an order failed, I would reproduce the issue, check the request and response, query the order table by user ID or order ID, then use `grep` or `tail -f` to inspect logs around the failure time.

## API Testing

For API testing, I check request method, URL, headers, parameters, body, status code, response fields, response time, and database changes if needed.

Typical cases:

- Normal input returns success.
- Missing required parameter returns a clear error.
- Invalid token returns 401 or 403.
- Invalid data format returns 400.
- Server exception should not expose sensitive details.

## Automation Testing

Selenium is mainly used for web UI automation. Appium is mainly used for mobile app automation. Automation is suitable for stable and repeated regression scenarios, such as login, search, order creation, or form submission.

