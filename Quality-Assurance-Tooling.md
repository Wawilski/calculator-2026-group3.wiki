# Quality Assurance Tooling

This page summarizes the main tools we use to ensure software quality across the project.

## CI and automation

- **GitHub Actions** runs the CI pipelines on `master` and `dev`.
- Main workflows are used to build, run tests, publish reports, and check code quality.

## Automated tests

- **JUnit 5** is used for unit testing.
- **Cucumber** is used for BDD scenarios and executable specifications.
- Tests are executed locally and in CI with:

```bash
mvn test
```

## Coverage and reporting

- **JaCoCo** generates code coverage reports.
- Coverage is produced in:

```text
target/site/jacoco/
```

- CI also updates coverage badges (coverage and branches) for repository visibility.

## Static analysis and code health

- **SonarCloud / SonarQube ecosystem** is used for static analysis and long-term code quality monitoring.
- The project tracks maintainability, reliability, and technical debt indicators through quality dashboards.

## Build quality gate

The standard verification command for local quality checks is:

```bash
mvn clean install
```

This runs compilation, tests, and the configured quality/reporting plugins.
