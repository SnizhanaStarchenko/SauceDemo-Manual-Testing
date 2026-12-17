# Test Plan - SauceDemo

## 1. Document Information

- **Project:** SauceDemo
- **Document:** Test Plan
- **Version:** 1.0
- **Author:** Snizhana Starchenko
- **Status:** Planned
- **Application:** [SauceDemo](https://www.saucedemo.com/)
- **Testing Approach:** Manual Functional Testing (Black-box)

## 2. Introduction & Objectives

This Test Plan describes the scope, objectives, and approach for manually testing the SauceDemo web application.

The purpose of testing is to verify core application functionality against the documented requirements ([Requirements.md](../requirements/Requirements.md)) and identify defects that may affect the user experience.

**Key Objectives:**

- Verify authentication flows, including successful login, invalid credentials, locked-out users, and logout.
- Validate product catalog display, product information, and sorting functionality.
- Verify shopping cart operations, including adding and removing products.
- Test the complete checkout process and required form field validations.
- Verify order information and price calculations.
- Identify, document, and track discovered defects.

## 3. Scope of Testing

### 3.1 In Scope

The following modules and functionalities will be tested:

- **Authentication:** Login, logout, valid and invalid credentials, empty fields, and locked-out users.
- **Inventory:** Product listing, product information, product details, and sorting.
- **Shopping Cart:** Adding and removing products, cart badge, and cart contents.
- **Checkout:** Checkout navigation, form validation, order overview, price calculations, and order completion.

The following testing types will be performed:

- **Functional Testing:** Verification of application functionality against documented requirements.
- **UI Testing:** Verification of required interface elements, displayed product and cart information, input fields, buttons, badges, and validation messages.
- **Negative Testing:** Verification of application behavior when invalid or unexpected inputs are provided.

### 3.2 Out of Scope

The following activities are excluded from this project:

- Testing of special-purpose built-in accounts (`problem_user`, `performance_glitch_user`, `error_user`, and `visual_user`).
- Performance and load testing.
- Security and penetration testing.
- Automated testing.
- API testing.
- Cross-browser compatibility testing.
- Mobile application testing.
- Accessibility testing.

## 4. Test Approach & Environment

### 4.1 Test Approach

Testing will be performed manually using a black-box testing approach.

The application will be tested through its user interface without accessing or modifying its internal code.

The testing process will include:

1. Reviewing functional requirements.
2. Preparing test checklists.
3. Creating test cases based on documented requirements.
4. Executing test cases and recording actual results.
5. Comparing actual results with expected results.
6. Reporting identified defects.

### 4.2 Test Environment

| Component | Description |
|---|---|
| Application | SauceDemo web application |
| Device | MacBook Air (13.6-inch, Apple M2, 16 GB RAM) |
| Display Resolution | 2560 × 1664 |
| Operating System | macOS Golden Gate 27.2.1 |
| Browser | Google Chrome |
| Browser Version | 158.0.8127.108 |
| Testing Method | Manual |
| Test Management Tool | Qase |
| Defect Tracking Tool | Jira |
| Documentation | Google Sheets, VS Code |
| Version Control | Git, GitHub |

Testing will be performed in a desktop browser environment.

## 5. Test Data & Criteria

### 5.1 Test Data

The following test data will be used:

- Valid credentials (`standard_user`).
- Locked-out user credentials (`locked_out_user`).
- Invalid username and/or password.
- Empty login fields.
- Valid checkout information.
- Invalid or missing checkout information.
- Selected products for shopping cart and checkout verification.

Only built-in test accounts and non-sensitive dummy information will be used.

### 5.2 Entry Criteria

Testing can begin when the following conditions are met:

- The application is accessible.
- The test environment is available.
- Functional requirements have been documented and reviewed.
- Test checklists and test cases have been prepared.
- Required test data is available.

### 5.3 Exit Criteria

Testing will be considered complete when:

- All planned test cases have been executed.
- Actual results have been documented.
- All identified defects have been reported.
- Critical and high-priority defects have been reviewed.
- A Test Summary Report has been prepared.

## 6. Defect Management, Risks & Deliverables

### 6.1 Defect Management

All identified defects will be documented and tracked in Jira.

Each bug report should include:

- Bug ID.
- Summary.
- Environment.
- Preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity.
- Priority.
- Attachments, such as screenshots, where applicable.

Identified defects will be tracked until they are resolved, rejected, or otherwise closed.

### 6.2 Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Application unavailability | Resume testing when the application becomes accessible. |
| Limited testing time | Prioritize critical functionality and main user flows. |
| Incomplete test coverage | Use Requirements Traceability Matrix (RTM) to track requirement coverage. |
| Test data inconsistency | Reset application state and verify test data before execution. |
| Unexpected application behavior | Document defects with clear reproduction steps and supporting evidence. |

### 6.3 Test Deliverables

The following deliverables will be prepared as part of this project:

| Deliverable | Description |
|---|---|
| Requirements Specification | Document containing functional requirements. |
| Test Plan | Document describing testing scope, objectives, approach, and activities. |
| Test Checklist | List of testing conditions and scenarios. |
| Test Cases | Detailed test cases with steps and expected results. |
| Bug Reports | Documentation of identified defects. |
| Requirements Traceability Matrix (RTM) | Mapping between requirements and test cases. |
| Test Summary Report | Final overview of testing activities and results. |

## 7. Test Completion

After all planned testing activities have been completed, a Test Summary Report will be prepared to describe the executed tests, test coverage, identified defects, and overall application quality based on the testing results.
