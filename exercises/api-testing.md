# Exercise: API Testing

## Basic API Checklist

- Request method is correct.
- URL path is correct.
- Required headers are present.
- Required parameters are present.
- Request body format is correct.
- Status code is correct.
- Response body fields are correct.
- Error message is clear.
- Response time is acceptable.
- Database state is correct when data changes.

## Example: Login API

Endpoint:

```text
POST /api/login
```

Request body:

```json
{
  "username": "test_user",
  "password": "Password123"
}
```

Cases:

| Case ID | Scenario | Input | Expected Result |
| --- | --- | --- | --- |
| API-LOGIN-001 | Valid login | Valid username and password | Status 200, token returned |
| API-LOGIN-002 | Missing username | Empty username | Status 400, clear error |
| API-LOGIN-003 | Missing password | Empty password | Status 400, clear error |
| API-LOGIN-004 | Wrong password | Valid username, wrong password | Status 401 or business failure code |
| API-LOGIN-005 | Invalid body format | Malformed JSON | Status 400 |

## Postman Assertions

```javascript
pm.test("status code is 200", function () {
  pm.response.to.have.status(200);
});

pm.test("token exists", function () {
  const json = pm.response.json();
  pm.expect(json.token).to.exist;
});
```

## Fiddler Notes

Use Fiddler to capture browser or app traffic, inspect request headers and response body, and replay requests when analyzing API behavior.

