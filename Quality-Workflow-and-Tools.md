# Quality Workflow and Tools

This page summarizes the tools we actually use in the project to keep code quality at a good level.

## Continuous Integration

- **GitHub Actions** runs workflows automatically on `master` and `dev`.
- In these workflows, we run the build, tests, and quality checks.

## Tests

- **JUnit 5** is used for unit tests.
- **Cucumber** is used for BDD scenarios.
- Main command:

```bash
mvn test
```

## Coverage

- **JaCoCo** generates the coverage report.
- Local report path:

```text
target/site/jacoco/
```

- Coverage badges are also updated through CI.

## Static Analysis

- **SonarCloud** (SonarQube ecosystem) is used to track overall code quality.
- We mainly use it to monitor maintainability, reliability, and technical debt.

## Full Verification Before Delivery

```bash
mvn clean install
```

This command compiles the project, runs tests, and executes the configured quality plugins.
