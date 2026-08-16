Excel Validation POC

A Proof of Concept for validating Excel-based test data and spreadsheet content as part of software quality assurance workflows.

Overview

ExcelValidation-POC demonstrates an automated approach to validating Excel data and identifying data-quality issues programmatically.

The project is intended to support QA activities where Excel spreadsheets are used as test data, business input, expected results, or validation artifacts. Automating these checks can reduce repetitive manual verification and make spreadsheet-based testing more consistent and repeatable.

Objectives

Automate validation of Excel-based data.

Reduce repetitive manual spreadsheet verification.

Identify invalid or unexpected data efficiently.

Provide a reusable foundation for spreadsheet validation in QA workflows.

Demonstrate how data-driven validation can be incorporated into automated testing.

Key Areas

Excel file/data validation

Structured data comparison

Input and expected-data verification

Automated validation logic

QA-oriented data quality checks

Technology

Java

Excel processing

Automated validation

Data-driven testing concepts

Project Structure

The project is organized around the validation logic and supporting test resources.

ExcelValidation-POC/
├── src/
│   ├── main/
│   └── test/
├── pom.xml
└── README.md

The exact structure may vary as the project evolves.

Getting Started

Prerequisites

Make sure the following are installed:

Java JDK

Maven

Git

Verify the installations:

java -version
mvn -version
git --version

Clone the Repository

git clone https://github.com/RaihanMahmud-514/ExcelValidation-POC.git
cd ExcelValidation-POC

Build the Project

mvn clean install

Run Tests

mvn test

QA Use Cases

Excel validation can be useful in several software-testing scenarios, including:

Validating test-data files before automated execution.

Comparing expected and actual spreadsheet values.

Verifying data transformations.

Checking imported/exported Excel files.

Validating business rules represented in spreadsheet data.

Detecting missing, malformed, or inconsistent values.

Supporting regression testing for spreadsheet-driven workflows.

Why This POC Matters

Spreadsheet-based data is commonly used throughout software projects, particularly for test data preparation, business validation, reporting, migration activities, and data exchange.

Manual verification becomes increasingly error-prone as the volume of spreadsheet data grows. This POC explores how automated validation can make such verification more reliable, repeatable, and scalable.

Future Improvements

Potential extensions include:

Schema-based Excel validation.

Configurable validation rules.

Detailed validation reports.

Automated comparison of multiple Excel files.

Support for multiple worksheets.

Data-driven integration with Selenium/API automation.

CI/CD execution.

HTML/Allure reporting.

Parameterized validation rules.

Improved handling of large Excel datasets.

Author

Md. Raihan Mahmud

Software Quality Assurance Engineer | QA Automation | AI-Assisted Software Engineering

GitHub: https://github.com/RaihanMahmud-514

LinkedIn: https://linkedin.com/in/raihanmahmud514

License

This project is intended as a Proof of Concept and learning/research project.
