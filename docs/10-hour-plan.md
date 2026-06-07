# 10-Hour Software Testing Study Plan

## Hour 0-2: Testing Theory And Case Design

Focus:

- What testing is: verify requirements, find defects, reduce delivery risk.
- Common test types: functional, UI, compatibility, regression, smoke, exploratory.
- Test case elements: case ID, title, precondition, steps, expected result, priority.
- Equivalence partitioning: split valid and invalid input groups.
- Boundary value analysis: test min, min+1, normal, max-1, max, and outside boundaries.

Practice:

- Pick a login page and write at least 8 cases.
- Pick an age input field with range 18-60 and write boundary cases.
- Pick a mobile phone field and split valid and invalid equivalence classes.

Deliverable:

- Finish `exercises/test-case-design.md`.

## Hour 2-4: Database And Linux

Focus:

- SQL: `select`, `where`, `like`, `order by`, `limit`, `count`, `group by`, `join`.
- Common testing use: verify data creation, query user/order status, compare front-end display with database records.
- Linux: `pwd`, `ls`, `cd`, `cat`, `tail`, `grep`, `find`, `ps`.
- Log inspection: find error keywords, filter request IDs, watch real-time logs.

Practice:

- Write 8 common SQL statements.
- Use Linux commands to describe how to locate an error log.

Deliverable:

- Finish `exercises/database-linux.md`.

## Hour 4-6.5: API Testing

Focus:

- HTTP methods: GET, POST, PUT, DELETE.
- Request structure: URL, query params, headers, body, cookies.
- Response structure: status code, response body, headers, response time.
- Common status codes: 200, 201, 400, 401, 403, 404, 500.
- Postman: create request, set params/body/headers, use environment variables, write simple assertions.
- Fiddler: capture traffic, inspect request and response, replay requests.

Practice:

- Test a login or user query API with normal, abnormal, and boundary inputs.
- Write expected status code and key field assertions.

Deliverable:

- Finish `exercises/api-testing.md`.

## Hour 6.5-8.5: Automation Testing Basics

Focus:

- Selenium: browser UI automation for web applications.
- Appium: mobile app UI automation for Android/iOS.
- What automation is good for: stable regression checks, repeated flows, data-driven checks.
- What automation is not good for at first: unstable UI, frequently changing requirements, complex visual judgment.
- Basic script idea: open page, locate element, input text, click, assert result.

Practice:

- Read and understand one Selenium login script.
- Write simple pseudocode for one Appium flow.

Deliverable:

- Finish `exercises/automation-basics.md`.

## Hour 8.5-10: Review And GitHub Portfolio

Focus:

- Review all notes and turn them into interview-ready language.
- Make commits with clear messages.
- Update checklist completion.
- Prepare a short GitHub README summary.

Practice:

- Explain one example each for equivalence partitioning and boundary value analysis.
- Explain how you would test an API.
- Explain how you would locate a bug using database queries and logs.

Deliverable:

- Finish `docs/interview-notes.md`.

