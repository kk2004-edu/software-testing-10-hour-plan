# Exercise: Automation Testing Basics

## Selenium

Selenium is used for web UI automation.

Typical flow:

1. Open browser.
2. Visit target page.
3. Locate username input.
4. Enter username.
5. Locate password input.
6. Enter password.
7. Click login button.
8. Assert login result.

Python-style example:

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com/login")

driver.find_element(By.ID, "username").send_keys("test_user")
driver.find_element(By.ID, "password").send_keys("Password123")
driver.find_element(By.ID, "login").click()

assert "dashboard" in driver.current_url
driver.quit()
```

## Appium

Appium is used for mobile app UI automation on Android and iOS.

Typical flow:

1. Start Appium server.
2. Connect to device or emulator.
3. Open app.
4. Locate mobile elements.
5. Perform tap, input, swipe, and assertion.

Pseudocode:

```text
open app
tap username field
input username
tap password field
input password
tap login button
assert home page appears
```

## Suitable Automation Cases

- Stable login flow.
- Stable search flow.
- Repeated order creation flow.
- Regression checks that run frequently.

## Not Suitable At First

- UI that changes every day.
- Cases requiring human visual judgment.
- One-time exploratory checks.
- Requirements that are still unclear.

