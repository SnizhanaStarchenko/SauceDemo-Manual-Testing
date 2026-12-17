# Test Summary Report - SauceDemo

## 1. Document Information

| Field | Value |
| :--- | :--- |
| **Project** | SauceDemo |
| **Document** | Test Summary Report |
| **Version** | 1.0 |
| **Author** | Snizhana Starchenko |
| **Application Under Test** | [SauceDemo](https://www.saucedemo.com/) |
| **Testing Approach** | Manual Functional Testing (Black-box) + Additional Exploratory Testing |
| **Status** | Completed |

---

## 2. Executive Summary

This Test Summary Report presents the results of manual testing performed on the **SauceDemo** e-commerce web application against the functional requirements documented in [Requirements.md](../requirements/Requirements.md) and scoped in [TestPlan.md](../test-plan/TestPlan.md).

- **Requirements Covered:** **23 / 23 (100%)** mapped in [RequirementsTraceabilityMatrix.md](../rtm/RequirementsTraceabilityMatrix.md).
- **Planned Test Cases (Qase):** **24 / 24 Passed (100% pass rate)** across 4 core modules (`TC-01`-`TC-24`; Qase case IDs `SAUCE-1`-`SAUCE-24`).
- **Additional Exploratory Testing (Jira):** **2 findings** identified during additional exploratory sessions beyond the execution of the planned test cases and logged in Jira (`SAUCE-1` - Major / High; `SAUCE-3` - Minor / Low).
- **Overall Assessment:** Core functional flows pass against documented requirements within the planned test suite. Additional exploratory findings outside the planned suite are documented separately; resolving the empty-cart checkout behavior (`SAUCE-1`) is recommended before any production-like release.

---

## 3. Test Scope & Environment

### 3.1 Scope
- **In Scope (Planned):**
  - **Modules:** Authentication, Inventory, Shopping Cart, and Checkout.
  - **Testing Types:** Functional Testing, UI Testing, and Negative Testing (as defined in [TestPlan.md](../test-plan/TestPlan.md)).
  - **Accounts Used:** `standard_user` and `locked_out_user` (plus invalid/empty credential inputs).
- **Additional Activity (Beyond Planned Suite):**
  - **Exploratory Testing:** Performed outside the strict scope of the 24 planned test cases to check edge cases (e.g., empty-cart checkout and Postal Code input handling).
- **Out of Scope:**
  - Special-purpose built-in accounts (`problem_user`, `performance_glitch_user`, `error_user`, `visual_user`).
  - Performance and load testing, security and penetration testing, automated testing, API testing, cross-browser compatibility testing, mobile application testing, and accessibility testing.

### 3.2 Test Environment

| Component | Description |
| :--- | :--- |
| **Application** | SauceDemo web application (`https://www.saucedemo.com/`) |
| **Device** | MacBook Air (13.6-inch, Apple M2, 16 GB RAM) |
| **Display Resolution** | 2560 × 1664 |
| **Operating System** | macOS Golden Gate 27.2.1 |
| **Browser** | Google Chrome `158.0.8127.108` |
| **Testing Method** | Manual |
| **Test Management Tool** | Qase (`24` test cases executed in planned run) |
| **Defect Tracking Tool** | Jira (project key: `SAUCE`) |
| **Documentation** | Google Sheets, VS Code |
| **Version Control** | Git, GitHub |

---

## 4. Test Execution Results

All 24 planned test cases exported in [TestCases.pdf](../test-cases/TestCases.pdf) were executed in **Qase**, with full requirements mapping tracked in [RequirementsTraceabilityMatrix.md](../rtm/RequirementsTraceabilityMatrix.md).

| Module / Test Suite | Requirements Covered | Planned Cases | Passed | Failed | Blocked / Skipped | Pass Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Authentication** (`TC-01`-`TC-09`) | 7 | 9 | 9 | 0 | 0 | 100% |
| **Products / Inventory** (`TC-10`-`TC-16`) | 7 | 7 | 7 | 0 | 0 | 100% |
| **Shopping Cart** (`TC-17`-`TC-20`) | 4 | 4 | 4 | 0 | 0 | 100% |
| **Checkout** (`TC-21`-`TC-24`) | 5 | 4 | 4 | 0 | 0 | 100% |
| **Total** | **23** | **24** | **24** | **0** | **0** | **100%** |

*Note: Test case IDs in Qase (`SAUCE-1`-`SAUCE-24`) are separate from Jira defect IDs (`SAUCE-1`, `SAUCE-3`), as both tools use the `SAUCE` project prefix.*

---

## 5. Defects Summary (Additional Exploratory Testing - Jira)

While all 24 planned test cases passed, additional **exploratory testing** beyond the planned suite uncovered **2 findings**, logged in Jira and documented with supporting screenshots in [BugReports.md](../bug-reports/BugReports.md):

| Jira Bug ID | Summary | Severity | Priority | Basis / Notes | Jira Status |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **`SAUCE-1`** | User is able to proceed to Checkout and complete an order with an empty shopping cart | **Major** | **High** | Exploratory finding based on expected business logic (empty-cart checkout was not covered by the 24 planned cases or explicitly restricted in `Requirements.md`) | `To Do` |
| **`SAUCE-3`** | Postal Code field accepts special characters without validation | **Minor** | **Low** | Exploratory finding / potential validation gap based on expected input validation practices; Postal Code format requirements are not explicitly defined in `Requirements.md` | `To Do` |

- **By Severity:** 1 Major, 1 Minor (0 Blocker, 0 Critical, 0 Trivial).
- **By Priority:** 1 High, 1 Low.

---

## 6. Exit Criteria Verification

Based on the exit criteria defined in [TestPlan.md](../test-plan/TestPlan.md):

| Exit Criterion | Status | Notes |
| :--- | :---: | :--- |
| All planned test cases have been executed | Met | `24 / 24` executed in Qase |
| Actual results have been documented | Met | Recorded in Qase and mapped in RTM |
| All identified defects have been reported | Met | `SAUCE-1`, `SAUCE-3` logged in Jira |
| Critical and high-priority defects have been reviewed | Not Verified | `SAUCE-1` (Major / High) was assessed and documented; no separate team/stakeholder defect review was performed |
| A Test Summary Report has been prepared | Met | This document |

---

## 7. Risks & Recommendations

1. **Block Empty-Cart Checkout (`SAUCE-1` - Major / High):** Prevent users from proceeding to `/checkout-step-one.html` or completing an order when the cart contains zero items, and display an informative message or disable the **Checkout** button.
2. **Review and Define Postal Code Validation Rules (`SAUCE-3` - Minor / Low):** Define the expected Postal Code format and validation rules based on supported regions, then implement appropriate validation to reject invalid input.
3. **Re-testing & Regression:** Once fixes for `SAUCE-1` and `SAUCE-3` are deployed, re-test both defects and perform a regression check on the Checkout suite (`TC-21`-`TC-24`).

---

## 8. Project Deliverables

| Deliverable | File |
| :--- | :--- |
| Requirements Specification | [Requirements.md](../requirements/Requirements.md) |
| Test Plan | [TestPlan.md](../test-plan/TestPlan.md) |
| Test Checklist | [TestChecklist.pdf](../checklists/TestChecklist.pdf) |
| Test Cases (Qase Export) | [TestCases.md](https://github.com/SnizhanaStarchenko/SauceDemo-Manual-Testing/blob/main/test-cases/TestCases.md) |
| Requirements Traceability Matrix | [RequirementsTraceabilityMatrix.md](../rtm/RequirementsTraceabilityMatrix.md) |
| Bug Reports (Jira) | [BugReports.md](../bug-reports/BugReports.md) |
| Test Summary Report | [TestSummaryReport.md](./TestSummaryReport.md) (this document) |