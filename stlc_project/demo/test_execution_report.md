# Test Execution Report: ONDC Dev Login

**Date:** 2026-08-16
**Environment:** Dev (`https://ondc-dev.tekdinext.com/login`)
**Execution Tool:** Playwright MCP

---

## Execution Summary

| TC ID | Title | Status | Execution Notes / Logs |
|---|---|---|---|
| **TC-001** | Invalid Login - Dummy/Random Email and Password | **FAILED/BLOCKED** | The Email field is marked as `readonly` (`user@ondcaiv2.com`), preventing the entry of dummy email addresses. Executed with a dummy password (`WrongPass123!`), resulting in a backend `401 (Unauthorized)` error. |
| **TC-002** | Invalid Login - Arabic Characters | **BLOCKED** | Unable to type Arabic characters in the Email field due to it being `readonly`. |
| **TC-003** | Invalid Login - Chinese Characters | **BLOCKED** | Unable to type Chinese characters in the Email field due to it being `readonly`. |
| **TC-004** | Invalid Login - Empty Fields | **BLOCKED** | Unable to clear the Email field due to it being `readonly`. Leaving the password empty may trigger a validation error, but full empty submission is not possible. |
| **TC-005** | Invalid Format but Unregistered User | **BLOCKED** | Unable to input an unregistered email due to the `readonly` constraint on the Email field. |

---

## Detailed Findings

During the Playwright MCP test execution, the following insights were uncovered:

1. **Readonly Email Field:** The input field for the Email has the `readonly` attribute set in the DOM (`<input readonly type="email" value="user@ondcaiv2.com" ... />`). This means standard users (and Playwright) cannot alter the email address directly on this page to test various negative email inputs.
2. **Backend Authentication Error:** When submitting the pre-filled email with an incorrect password, the application correctly intercepts the failure, and the API `https://ondc-ani-api-dev.tekdinext.com/api/v1/auth/login` returns a `401 (Unauthorized)` error.

> [!WARNING]
> Because the email field is pre-filled and `readonly`, negative test cases targeting the Email input format (Arabic, Chinese, empty, etc.) cannot be fully automated or executed on this specific build of the login page.
