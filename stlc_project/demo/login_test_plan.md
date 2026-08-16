# Test Plan: ONDC Dev Login Page

| Field | Value |
|-------|-------|
| **Version** | 1.0.0 |
| **Author** | QA Team |
| **Date** | 2026-08-16 |
| **Environment** | Dev |
| **Browser** | Chromium, Firefox, WebKit |

---

## 1. Introduction

This test plan describes the testing approach for **ONDC Dev Login Page**. It outlines the scope, test strategy, resources, schedule, and deliverables for the testing effort.

## 2. Objectives

- Verify core functionality works as expected
- Identify defects before production release
- Ensure user flows are complete and error-free
- Validate UI elements and navigation

## 3. Scope

### In Scope
- Verification of UI elements (Logos, 'Sign In' text, Input fields, Buttons, Links)
- Standard Email/Password login functionality
- Password visibility toggle (eye icon)
- Third-party SSO integrations (Google Sign In, Microsoft/External Account)
- "Forgot password?" link redirection
- Form validation (empty fields, invalid formats)

### Out of Scope
- Account registration (not present on the login page)
- Post-login features and dashboard functionality
- Performance and load testing
- Backend API testing independent of UI

## 4. Test Strategy

### Test Approach
- **Automation Tool:** Playwright with @playwright/test
- **Test Type:** End-to-end functional testing
- **Browser:** Chromium, Firefox, WebKit
- **Environment:** Dev

### Test Levels
- Smoke Testing (critical paths)
- Functional Testing (all features)
- Negative Testing (invalid inputs, error handling)

## 5. Test Environment

| Component | Details |
|-----------|---------|
| Application URL | https://ondc-dev.tekdinext.com/login |
| Browser | Chromium, Firefox, WebKit |
| OS | Cross-platform (Node.js) |
| Framework | Playwright v1.58+ |
| Reporter | HTML + JSON |

## 6. Entry Criteria

- Application is deployed and accessible
- Test environment is configured
- Test data is available
- Test cases are reviewed and approved

## 7. Exit Criteria

- All planned test cases executed
- All critical/high priority defects resolved
- Test report generated and reviewed
- No open blockers

## 8. Test Cases Summary

- **TC01:** Verify all UI elements (Logos, 'Sign In' text, Inputs, Buttons) are visible and correctly aligned.
- **TC02:** Verify successful login with valid Email and Password credentials.
- **TC03:** Verify error message is displayed when attempting to log in with an invalid Email or Password.
- **TC04:** Verify validation message when 'Sign In' is clicked with empty Email or Password fields.
- **TC05:** Verify the password visibility toggle (eye icon) changes password text from masked to visible and vice-versa.
- **TC06:** Verify that clicking "Sign in with Google" redirects the user to the Google authentication flow.
- **TC07:** Verify that clicking "Microsoft Account/External Account" redirects the user to the Microsoft authentication flow.
- **TC08:** Verify that clicking "Forgot password?" redirects the user to the password recovery page.

## 9. Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Application downtime | High | Use stable test environment |
| Flaky tests | Medium | Implement proper waits, no retries |
| Environment differences | Medium | Use consistent browser version |
| Third-party SSO failures | High | Mock SSO responses or maintain dedicated test accounts |

## 10. Schedule

| Phase | Duration |
|-------|----------|
| Test Planning | 1 day |
| Test Case Design | 1 day |
| Test Execution | 1 day |
| Defect Reporting | Ongoing |
| Test Closure | 1 day |

## 11. Deliverables

- [x] Test Plan (this document)
- [ ] Test Cases Document
- [ ] Test Execution Report (HTML)
- [ ] Defect Reports (Jira tickets)
- [ ] Test Summary Report
