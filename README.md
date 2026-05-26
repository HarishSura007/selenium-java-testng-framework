# ☕ Selenium Java TestNG Framework

A robust **Test Automation Framework** using **Selenium WebDriver (Java)** with **TestNG** and **Cucumber BDD**, designed for scalable regression and functional testing of web applications.

## 🚀 Tech Stack

- **Selenium WebDriver** (Java) — Browser automation
- - **TestNG** — Test execution and reporting
  - - **Maven** — Build and dependency management
    - - **Cucumber** — BDD with Gherkin feature files
      - - **REST-Assured / Postman** — API testing
        - - **JIRA** — Defect tracking and Agile sprint management
          - - **Jenkins / GitHub Actions** — CI/CD integration
            - - **ExtentReports** — Rich HTML test reports
             
              - ## 📁 Project Structure
             
              - ```
                selenium-java-testng-framework/
                ├── src/
                │   ├── main/java/
                │   │   ├── pages/          # Page Object Model classes
                │   │   └── utils/          # Helper methods, config readers
                │   └── test/java/
                │       ├── tests/           # TestNG test classes
                │       ├── features/        # Cucumber feature files
                │       └── stepdefs/        # Step definition classes
                ├── testng.xml               # TestNG suite configuration
                ├── pom.xml                  # Maven dependencies
                └── Jenkinsfile              # CI/CD pipeline config
                ```

                ## ✅ Features

                - Full regression and functional test coverage for web applications
                - - BDD scenarios in Gherkin for business-readable test cases
                  - - Database testing with SQL query validation
                    - - API testing for service reliability and contract validation
                      - - 200+ automated test cases across functional, regression, and UI scenarios
                        - - Defect lifecycle tracking via JIRA integration
                          - - Agile/Scrum workflow with daily standups and sprint cycles
                           
                            - ## 🛠️ Setup & Run
                           
                            - ```bash
                              # Clone the repository
                              git clone https://github.com/HarishSura007/selenium-java-testng-framework.git

                              # Run all tests
                              mvn clean test

                              # Run specific suite
                              mvn clean test -DsuiteFile=testng.xml

                              # Generate ExtentReport
                              mvn clean test -Dgroups=regression
                              ```

                              ## 👨‍💻 Author

                              **Ranga Harish S** — QA Automation Engineer | 6+ yrs
                              [LinkedIn](https://www.linkedin.com/in/ranga-harish-s-0b9a674b)
