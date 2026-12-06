# Requirements — SauceDemo

## 1. Document Information

| Field | Value |
| :--- | :--- |
| **Project** | SauceDemo |
| **Document** | Functional Requirements Specification |
| **Version** | 1.0 |
| **Author** | Snizhana Starchenko |
| **Application** | [https://saucedemo.com](https://saucedemo.com) |
| **Testing Type** | Manual Functional Testing |

---

## 2. Project Overview

This document describes the functional requirements of the **SauceDemo** web application. The requirements are reverse-engineered for a personal Manual QA portfolio project and cover the core application modules: Authentication, Inventory, Shopping Cart, and Checkout.

---

## 3. Functional Requirements

### 3.1 Authentication

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| `REQ-AUTH-001` | The system shall allow users to log in using valid credentials. | High |
| `REQ-AUTH-002` | The system shall display an error message when invalid credentials are entered. | High |
| `REQ-AUTH-003` | The system shall prevent locked-out users from logging in and display a corresponding error message. | High |
| `REQ-AUTH-004` | The password field shall mask entered characters. | Medium |
| `REQ-AUTH-005` | The system shall display an error message when the username field is empty. | High |
| `REQ-AUTH-006` | The system shall display an error message when the password field is empty. | High |
| `REQ-AUTH-007` | The system shall allow logged-in users to log out via the navigation sidebar menu. | Medium |

### 3.2 Products / Inventory

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| `REQ-PROD-001` | The system shall display a list of available products on the inventory page. | High |
| `REQ-PROD-002` | Each product card shall display its name, description, price, and image. | High |
| `REQ-PROD-003` | The system shall allow users to open a product details page by clicking on its title or image. | Medium |
| `REQ-PROD-004` | The system shall allow users to sort products by name in ascending order (A to Z). | Medium |
| `REQ-PROD-005` | The system shall allow users to sort products by name in descending order (Z to A). | Medium |
| `REQ-PROD-006` | The system shall allow users to sort products by price in ascending order (low to high). | Medium |
| `REQ-PROD-007` | The system shall allow users to sort products by price in descending order (high to low). | Medium |

### 3.3 Shopping Cart

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| `REQ-CART-001` | The system shall allow users to add products to the shopping cart. | High |
| `REQ-CART-002` | The system shall allow users to remove products from the shopping cart. | High |
| `REQ-CART-003` | The system shall display a badge with the correct number of products added to the cart. | High |
| `REQ-CART-004` | The shopping cart shall display the selected products with their names, descriptions, and prices. | High |

### 3.4 Checkout

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| `REQ-CHK-001` | The system shall allow users to proceed to checkout from the shopping cart. | High |
| `REQ-CHK-002` | The system shall require users to enter First Name, Last Name, and Postal Code to continue checkout. | High |
| `REQ-CHK-003` | The system shall display an error message when any required checkout field is missing. | High |
| `REQ-CHK-004` | The system shall display an order overview with selected products, item total, tax (8%), and total price. | High |
| `REQ-CHK-005` | The system shall allow users to complete an order and display an order confirmation message. | High |

---

## 4. Requirements Notes

* **Reverse Engineering:** Requirements are based on the observed functionality of the SauceDemo application (standard user flow).
* **Prioritization:** Priority levels (`High`, `Medium`, `Low`) are assigned based on business criticality for this personal testing project.
* **Traceability:** Each requirement must be covered by one or more test cases in the **Test Cases** document and mapped in the **Requirements Traceability Matrix (RTM)**.
* **Defect Management:** Any deviations from the expected behavior defined in these requirements must be documented as bug reports.
