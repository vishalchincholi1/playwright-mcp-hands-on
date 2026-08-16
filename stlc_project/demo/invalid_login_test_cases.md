# Test Cases: ONDC Dev

| Field | Value |
|-------|-------|
| **Version** | 1.0.0 |
| **Author** | QA Team |
| **Date** | 2026-08-16 |
| **Total Test Cases** | 5 |

---

## Test Case Format

Each test case follows this structure:

| Field | Description |
|-------|-------------|
| **TC ID** | Unique identifier (TC-001, TC-002, ...) |
| **Title** | Brief description of what is tested |
| **Preconditions** | What must be true before the test |
| **Steps** | Step-by-step instructions |
| **Expected Result** | What should happen |
| **Priority** | High / Medium / Low |
| **Category** | Smoke / Functional / Negative |
| **Spec File** | Corresponding Playwright spec file |

---

## Test Cases

### TC-001: Invalid Login - Dummy/Random Email and Password
| Field | Value |
|-------|-------|
| **TC ID** | TC-001 |
| **Title** | Verify login fails when using a random dummy email and password |
| **Preconditions** | User is on the ONDC Dev login page |
| **Steps** | 1. Enter a dummy email (e.g., `invalid.user@dummy.com`) in the Email field.<br>2. Enter a dummy password (e.g., `WrongPass123!`) in the Password field.<br>3. Click the "Sign In" button. |
| **Expected Result** | System should display an error message (e.g., "Invalid credentials" or "User not found") and prevent access to the application. |
| **Priority** | High |
| **Category** | Negative |
| **Spec File** | `login.negative.spec.ts` |

### TC-002: Invalid Login - Arabic Characters
| Field | Value |
|-------|-------|
| **TC ID** | TC-002 |
| **Title** | Verify login behavior when using Arabic characters in the credentials |
| **Preconditions** | User is on the ONDC Dev login page |
| **Steps** | 1. Enter an email with Arabic characters (e.g., `مستخدم@ondc.com`) in the Email field.<br>2. Enter a password with Arabic characters (e.g., `كلمةالمرور123`) in the Password field.<br>3. Click the "Sign In" button. |
| **Expected Result** | System should gracefully handle the input and display an appropriate error message indicating invalid credentials or invalid format, without crashing. |
| **Priority** | High |
| **Category** | Negative |
| **Spec File** | `login.negative.spec.ts` |

### TC-003: Invalid Login - Chinese Characters
| Field | Value |
|-------|-------|
| **TC ID** | TC-003 |
| **Title** | Verify login behavior when using Chinese characters in the credentials |
| **Preconditions** | User is on the ONDC Dev login page |
| **Steps** | 1. Enter an email with Chinese characters (e.g., `用户@测试.com`) in the Email field.<br>2. Enter a password with Chinese characters (e.g., `密码123!`) in the Password field.<br>3. Click the "Sign In" button. |
| **Expected Result** | System should gracefully handle the input and display an appropriate validation or error message, preventing login. |
| **Priority** | High |
| **Category** | Negative |
| **Spec File** | `login.negative.spec.ts` |

### TC-004: Invalid Login - Empty Fields
| Field | Value |
|-------|-------|
| **TC ID** | TC-004 |
| **Title** | Verify login fails when both Email and Password fields are left empty |
| **Preconditions** | User is on the ONDC Dev login page |
| **Steps** | 1. Leave the Email field completely empty.<br>2. Leave the Password field completely empty.<br>3. Click the "Sign In" button. |
| **Expected Result** | System should not submit the form and should display inline validation errors (e.g., "Email is required" and "Password is required"). |
| **Priority** | High |
| **Category** | Negative |
| **Spec File** | `login.negative.spec.ts` |

### TC-005: Invalid Login - Valid Email Format but Unregistered User
| Field | Value |
|-------|-------|
| **TC ID** | TC-005 |
| **Title** | Verify login fails when using a properly formatted but unregistered email |
| **Preconditions** | User is on the ONDC Dev login page |
| **Steps** | 1. Enter a validly formatted email that is not registered in the system (e.g., `not.in.db@ondc-dev.com`) in the Email field.<br>2. Enter any valid password string (e.g., `ValidPass123!`).<br>3. Click the "Sign In" button. |
| **Expected Result** | System should display an error message indicating that the user does not exist or credentials are incorrect. |
| **Priority** | High |
| **Category** | Negative |
| **Spec File** | `login.negative.spec.ts` |

---

## Summary

| Priority | Count |
|----------|-------|
| High | 5 |
| Medium | 0 |
| Low | 0 |
| **Total** | **5** |

| Category | Count |
|----------|-------|
| Smoke | 0 |
| Functional | 0 |
| Negative | 5 |
