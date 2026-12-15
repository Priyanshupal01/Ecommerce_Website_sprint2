# E-Commerce Website — Sprint 2 (Java, OOPs, TestNG & Manual Testing)

![Java](https://shields.io)
![Maven](https://shields.io)
![TestNG](https://shields.io)
![Tests](https://shields.io)

A structured **Sprint-2 Quality Assurance & Test Automation** project built using **Core Java**, **Apache Maven**, **TestNG**, and **Manual Testing Documentation**. The project validates core business workflows across five e-commerce modules—**Registration**, **Login**, **Products**, **Payment**, and **Logout**—applying Object-Oriented Programming (OOP) principles alongside manual test cases and bug reporting.

---

## Key Modules Covered

| Module | Service & Test Classes | Functional Scope |
| :--- | :--- | :--- |
| **1. Registration** | `RegistrationService.java` / `RegistrationTest.java` | Mandatory field validation, email format checks, duplicate email detection (via `for-each` loop), minimum password length, and password confirmation matching using `User` POJO. |
| **2. Login** | `LoginService.java` / `LoginTest.java` | Iterative credential lookup using `ArrayList<User>` and a `for-each` loop, blank input rejection, unregistered email handling, wrong password checks, and active session tracking. |
| **3. Products** | `ProductService.java` / `ProductsTest.java` | Encapsulated `Product` catalog display, case-insensitive product search, unavailable product validation, and shopping cart item/total price calculation. |
| **4. Payment** | `PaymentService.java` / `PaymentTest.java` | Encapsulated `Payment` POJO validation enforcing authenticated checkout, non-empty cart verification, valid payment method check, and transaction approval. |
| **5. Logout** | `LogoutService.java` / `LogoutTest.java` | Active session termination, unauthenticated logout rejection, and post-logout protected page redirection. |

---

## OOPs Design & Architecture

* **Abstraction (`BaseService.java`):** Defines the abstract contract `getModuleName()` enforced across all five service classes and centralizes reusable defensive validation (`isNullOrEmpty(String)`).
* **Encapsulation (`User.java`, `Product.java`, `Payment.java` & Service Classes):** Protects entity attributes and internal module state (`private` fields, collections, cart totals, and session flags) behind controlled constructors, getters/setters, and public service methods.
* **Inheritance & Modularity:** All five service classes extend `BaseService`, cleanly separating domain models (`com.ecommerce.models`), business logic (`com.ecommerce.services`), and automated test suites (`com.ecommerce.tests`).

---

## Project Folder Structure

```text
ecommerce-sprint2/
├── .gitignore
├── pom.xml
├── README.md
├── docs/
│   ├── Ecommerce_Sprint2_Manual_Testing_Documentation.xlsx
│   └── Ecommerce_Sprint2_Project_Documentation.docx
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── ecommerce/
    │               ├── base/
    │               │   └── BaseService.java
    │               ├── models/
    │               │   ├── Payment.java
    │               │   ├── Product.java
    │               │   └── User.java
    │               └── services/
    │                   ├── LoginService.java
    │                   ├── LogoutService.java
    │                   ├── PaymentService.java
    │                   ├── ProductService.java
    │                   └── RegistrationService.java
    └── test/
        └── java/
            └── com/
                └── ecommerce/
                    └── tests/
                        ├── LoginTest.java
                        ├── LogoutTest.java
                        ├── PaymentTest.java
                        ├── ProductsTest.java
                        └── RegistrationTest.java
```

---

## How to Run the Project

### Prerequisites
* **Java Development Kit (JDK):** Version 11 or higher
* **Apache Maven:** Version 3.6 or higher (or Eclipse / IntelliJ IDEA with Maven & TestNG support)

### Execution Steps
1. Open the project as a **Maven Project** in Eclipse or IntelliJ IDEA (or navigate to the project root in terminal).
2. Run the TestNG test suite via Maven:
   ```bash
   mvn test
   ```
   *(In **Eclipse IDE**, you can also right-click `com.ecommerce.tests` and select **Run As > TestNG Test**.)*

---

## Test Execution Output (`19/19 Passing`)

```text
Empty Login Validation Passed
Invalid Login Passed
Unregistered Email Validation Passed
Valid Login Passed
Login Status Verified
Logout Without Login Rejected
Logout Successful
Logout Status Verified
Payment Without Login Rejected
Payment Without Product Rejected
Payment Successful
Products Displayed Successfully
Product Search Passed
Product Selected Successfully
Unavailable Product Validation Passed
Empty Registration Validation Passed
Existing Email Validation Passed
Invalid Email Validation Passed
Password Mismatch Validation Passed
Registration Successful

Tests run: 19, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

---

## Documentation & Manual Testing Deliverables

All QA documentation deliverables are located inside the `docs/` folder:
* **`Ecommerce_Sprint2_Manual_Testing_Documentation.xlsx`** — Sprint-2 Test Plan, Manual Test Cases, and Bug Report tracking log.
* **`Ecommerce_Sprint2_Project_Documentation.docx`** — Complete 15-section project documentation covering architecture, OOPs design, module specifications, validation rules, automated TestNG results, and manual testing/bug report summaries.
