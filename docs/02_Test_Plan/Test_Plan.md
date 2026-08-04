# Test Plan

## 1. Introduction

This Test Plan defines the testing approach, scope, objectives, resources, and schedule for the nopCommerce QA Automation Project.

The project focuses on validating customer-facing features through manual testing, UI automation, API testing, and performance testing.

## 2. Test Objectives

The objectives of this testing project are:

- Verify that customer-facing features function according to the business requirements.
- Validate end-to-end business workflows, including user registration, login, product search, shopping cart, and checkout.
- Identify and report functional defects before automation testing.
- Automate regression test scenarios using Selenium WebDriver.
- Validate REST APIs using REST Assured.
- Evaluate application performance using Apache JMeter.
- Demonstrate a complete QA testing workflow for portfolio purposes.

## 3. Test Scope

### In Scope

The following features are included in the testing scope:

- Authentication
- Product Catalog
- Product Search
- Shopping Cart
- Checkout
- Customer Account
- Newsletter Subscription
- Contact Us

### Out of Scope

The following features are excluded from this project:

- Administration Portal
- Product Management
- Order Management (Admin)
- Customer Management (Admin)
- Store Configuration
- Third-party integrations

### Testing Levels

The following testing levels are covered in this project:

- Functional Testing
- Regression Testing
- Smoke Testing
- API Testing
- Performance Testing

The following testing types are not covered:

- Security Testing
- Penetration Testing
- Compatibility Testing
- Accessibility Testing


## 4. Test Strategy

The project adopts a hybrid testing strategy that combines manual testing and automation testing to ensure the quality of the nopCommerce Demo Store.

### 4.1 Manual Testing

Manual testing will be performed to:

- Understand business requirements.
- Validate functional requirements.
- Create test scenarios and test cases.
- Perform exploratory testing.
- Report and track defects.

### 4.2 UI Automation Testing

UI automation testing will be implemented using Selenium WebDriver with TestNG and Maven.

Automation focuses on:

- Smoke testing.
- Regression testing.
- End-to-end business workflows.
- Critical functional test cases.


### 4.3 API Testing

API testing will be performed using REST assured to validate the functionality of REST APIs independently from user interface.

The API strategy includes:

- Authentication.
- CRUD operations.
- Status code validation.
- Response body validation.
- Response header validation.
- JSON schema validation.

### 4.4 Performance Testing

Performance testing will be conducted using Apache JMeter to evaluate  the responsiveness and stability of the application under expected user load.

The performance testing activities include:

- Simulating concurrent users
- Measuring response times
- Monitoring throughput.
- Analyzing error rates.
- Generating performance reports for analysis.

### 4.5 Defect Management

All identified defects will be documented with:

- Defect ID
- Summary
- Description
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Status
- Environment
- Screenshots (if applicable)

## 5. Test Environment

| Item | Value |
|------|-------|
| Application | nopCommerce Demo Store |
| Environment | | Demo Testing Environment |
| URL | https://demo.nopcommerce.com |
| Operating System | Windows 11 Home Single Language 25H2 (Build 26200.8875) |
| Browser | Google Chrome 150.0.7871.188 |
| Programming Language | Java 17 (17.0.12 LTS) |
| IDE | IntelliJ IDEA Community Edition 2024.2.6 |
| Build Tool | Apache Maven 3.9.14 |
| UI Automation Tool | Selenium WebDriver |
| Test Framework | TestNG |
| API Testing Tool | REST Assured |
| Performance Testing Tool | Apache JMeter |
| Version Control | Git |
| Repository | GitHub |

## 6. Test Deliverables

The following deliverables will be produced during the project:

- Business Requirement Specification
- Test Plan
- Test Scenarios
- Test Cases
- Requirement Traceability Matrix (RTM)
- Bug Reports
- Test Summary Report
- Selenium UI Automation Framework
- REST Assured API Automation Suite
- Apache JMeter Performance Test Scripts
- Test Execution Reports

## 7. Entry Criteria

Testing can begin when the following conditions are met:

- Business requirements have been reviewed and approved.
- Test Plan has been completed and reviewed.
- Test scenarios and test cases are prepared.
- The test environment is available and accessible.
- Required test data has been prepared.
- The application build is deployed successfully.



## 8. Exit Criteria

Testing is considered complete when:

- All planned test cases have been executed.
- Critical and High severity defects have been resolved or accepted.
- Test execution results have been documented.
- Test Summary Report has been completed.
- Test objectives have been achieved.

## 9. Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| The public demo website may be temporarily unavailable or under maintenance. | Testing activities may be delayed. | Resume testing when the website becomes available. |
| Test data may be reset or modified by other users. | Existing test accounts or orders may become invalid. | Create reusable test accounts and prepare backup test data. |
| Changes to the demo website may affect existing test cases or automation scripts. | Manual and automated test results may become outdated. | Review and update test artifacts regularly. |
| Browser or WebDriver version incompatibility. | Automation tests may fail unexpectedly. | Keep browser and automation dependencies up to date. |


## 10. Test Schedule

| Phase | Activity | Deliverable |
|------|----------|-------------|
| Phase 0 | Project Setup | GitHub Repository, Project Structure |
| Phase 1 | Requirement Analysis | Business Requirement Specification |
| Phase 2 | Test Planning | Test Plan |
| Phase 3 | Test Design | Test Scenarios, Test Cases, RTM |
| Phase 4 | Manual Test Execution | Test Execution Results, Bug Reports |
| Phase 5 | UI Automation Testing | Selenium Automation Framework |
| Phase 6 | API Automation Testing | REST Assured Test Suite |
| Phase 7 | Performance Testing | JMeter Test Scripts and Reports |
| Phase 8 | Test Closure | Test Summary Report |

## 11. Test Data

The following test data will be used during testing:

- Valid customer accounts
- Invalid login credentials
- Existing customer accounts
- Sample shipping addresses
- Product search keywords
- Discount codes (if available)