## Testing and Quality

### Testing stack

- **JUnit 4 & 5** for unit tests.
- **Mockito** (`mockito-inline`) for mocking dependencies and isolating logic.
- **JaCoCo** for code coverage measurement and enforcement.

### Test coverage strategy

- The Maven build is configured to:
  - Run tests via `maven-surefire-plugin`.
  - Generate JaCoCo coverage reports.
  - Enforce a **minimum line coverage threshold** at the bundle level (see `pom.xml`).
- Certain packages (DTOs, simple models, enums, repositories, messaging, factory classes) are excluded from strict coverage rules to focus on business logic.

### Test locations

- Tests are under `src/test/java/com/oceanview/resort`, including:
  - Controller tests (`controllerTest`)
  - Service tests (`serviceTest`)
  - DAO/Repository tests (`daoTest`, `repositoryTest`)
  - Mapper tests (`mapperTest`)
  - Strategy, observer, messaging, and utility tests

### Running tests

- **Standard test run**

  ```bash
  mvn clean test
  ```

- **With packaging**

  ```bash
  mvn clean package
  ```

  This runs tests, coverage, and produces the WAR if all checks pass.

### JaCoCo reports

- After a test run, JaCoCo reports are available under:

  - `target/site/jacoco/index.html`

Open this report in a browser to review package and class-level coverage.

### Quality practices

- Use small, focused tests for each service, controller, and strategy.
- Keep business logic in services (not controllers) to make it easier to test.
- Add regression tests whenever you fix a bug or add a new feature.

