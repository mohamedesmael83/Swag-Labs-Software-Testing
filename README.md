# Swag Labs – Software Testing Project

A comprehensive Software Testing project covering **Manual Testing, Web Automation Testing, and Mobile Application Testing** for the Swag Labs e-commerce application.

This project demonstrates practical Quality Assurance skills through test case design, test execution, defect reporting, bug reproduction, UI automation, integration testing, and end-to-end testing.

---

## Project Overview

The project is divided into three main testing areas:

| Testing Area | Description | Deliverables |
|---|---|---|
| Manual Testing | Functional testing of the SauceDemo web application | 30 Test Cases, 9 Bug Reports |
| Web Automation Testing | Automated UI, Integration, and E2E testing | Selenium & TestNG Automation Suite |
| Mobile App Testing | Testing of the Swag Labs Android application | APK, Testing Documentation & Evidence |

---

## Project Resources

### 1. Manual Testing

Manual testing of the SauceDemo e-commerce application, covering its main functionalities and user journeys.

**Testing Scope:**

- Login
- Products
- Search / Filtering
- Shopping Cart
- Checkout

**Deliverables:**

- 30 Test Cases
- 9 Bug Reports
- Bug Reproduction Videos

**Tools:**

- Microsoft Excel
- Git & GitHub

**Project Documentation & Test Cases:**

[Access Manual & Mobile Testing Files – Google Drive](https://drive.google.com/drive/folders/1_Onpu1YUBCtT4HnKy-x4WugkdA99dzsc?hl=ar)

**Bug Reproduction Videos:**

[Watch Bug Reproduction Videos – Google Drive](https://drive.google.com/drive/folders/18sefRP_a6yENM6-17oYusIAVAowZQDw6)

---

### 2. Web Automation Testing

Automated testing suite developed using Java, Selenium WebDriver, TestNG, and Maven.

**GitHub Project Directory:**

[View Swag Labs Automation Project](./Swag-Labs-main/)

**Tech Stack:**

| Component | Technology |
|---|---|
| Programming Language | Java |
| Automation Tool | Selenium WebDriver 4.27.0 |
| Testing Framework | TestNG 7.10.2 |
| Build Tool | Apache Maven |
| Browser | Google Chrome |
| Reporting | Custom TestNG Listener & CSV Reports |
| IDE | IntelliJ IDEA |

#### Project Structure

```text
Swag-Labs-main/
├── .gitignore
├── README.md
└── Test12/
    ├── pom.xml
    ├── Reports/
    │   ├── Cart/
    │   ├── Checkout/
    │   ├── E2E/
    │   ├── Integration/
    │   ├── Login/
    │   ├── Logout/
    │   └── Home_Page/
    └── src/
        └── test/
            └── java/
                └── SwagLabs_Automation_Testing/
                    ├── login.java
                    ├── home_page.java
                    ├── Cart.java
                    ├── Checkout.java
                    ├── Logout.java
                    ├── Integration.java
                    ├── Integration_Testing.java
                    ├── E2E.java
                    ├── Reports.java
                    └── test.java
```

#### Automation Test Coverage

| Module | Test Cases | Coverage |
|---|---:|---|
| Login | 5 | Authentication & Validation |
| Home / Inventory | 6 | Products, Sorting & Cart Actions |
| Shopping Cart | 6 | Cart Operations & Navigation |
| Checkout | 6 | Form Validation & Order Completion |
| Logout | 5 | Logout & Session Protection |
| Integration | 12 | Cross-Module Workflows |
| End-to-End (E2E) | 3 | Complete User Journeys |
| **Total** | **43** | |

#### Key Automated Scenarios

- Valid and invalid login scenarios.
- Locked-out user validation.
- Product sorting and product details verification.
- Add-to-cart and remove-from-cart functionality.
- Cart badge and product information validation.
- Checkout form validation and order completion.
- Logout and session protection.
- Cross-module integration scenarios.
- Complete end-to-end purchase journeys.

#### Automation Reporting

The project includes a custom TestNG listener (`Reports.java`) that generates CSV reports after test execution.

Generated reports:

- `TestResults.csv` – Records test execution results (PASS / FAIL).
- `BugReport.csv` – Captures failed test cases and their error descriptions.

**Recorded Execution Results:**

| Test Suite | Passed | Failed |
|---|---:|---:|
| Login | 5 | 0 |
| Home Page | 6 | 0 |
| Cart | 6 | 0 |
| Checkout | 4 | 2 |
| Logout | 5 | 0 |
| Integration | 6 | 0 |
| E2E | 3 | 0 |

**Note:** The two Checkout failures were recorded for `problem_user` and `error_user` scenarios due to intentional application defects.

#### Running Automation Tests

**Prerequisites:**

- JDK (Java 26 configuration in `pom.xml`).
- Apache Maven.
- Google Chrome.
- Compatible ChromeDriver.

Navigate to the automation project:

```bash
cd Swag-Labs-main/Test12
```

Run all tests:

```bash
mvn test
```

Run an individual test class:

```bash
mvn test -Dtest=login
```

**Note:** Update the ChromeDriver path in the relevant test classes to match your local environment.

---

### 3. Mobile Application Testing

Mobile application testing of the Swag Labs Android application.

**APK Download:**

[Download Swag Labs Android APK](https://www.pgyer.com/apk/apk/com.swaglabsmobileapp)

**Mobile Testing Documentation & Evidence:**

[Access Mobile Testing Files – Google Drive](https://drive.google.com/drive/folders/1_Onpu1YUBCtT4HnKy-x4WugkdA99dzsc?hl=ar)

---

## Skills Demonstrated

- Manual Software Testing
- Test Case Design and Execution
- Bug Reporting and Defect Tracking
- Bug Reproduction and Documentation
- Web Application Testing
- Mobile Application Testing
- Selenium WebDriver Automation
- Java Programming
- TestNG Framework
- Maven
- Integration Testing
- End-to-End Testing
- Test Execution Reporting
- Git & GitHub

---

## Project Links

| Resource | Link |
|---|---|
| Web Automation Source Code | [GitHub](./Swag-Labs-main/) |
| Manual Testing Documentation | [Google Drive](https://drive.google.com/drive/folders/1_Onpu1YUBCtT4HnKy-x4WugkdA99dzsc?hl=ar) |
| Bug Reproduction Videos | [Google Drive](https://drive.google.com/drive/folders/18sefRP_a6yENM6-17oYusIAVAowZQDw6) |
| Mobile Application APK | [Pgyer](https://www.pgyer.com/apk/apk/com.swaglabsmobileapp) |
| Target Web Application | [SauceDemo](https://www.saucedemo.com/) |

---

**Project:** Swag Labs – Software Testing

**Testing Areas:** Manual Testing | Web Automation | Mobile Application Testing

**Focus:** Software Quality Assurance (QA)