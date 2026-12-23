# Week 3: Clean Code, Testing & Git
**Dates:** 20 January – 26 January 2027
**Submit by:** Friday 24 January, 5:00 PM
**Prerequisite:** Week 2 PR merged
**Lab:** 1

## What you will learn
- Clean Code principles: naming, small methods, single responsibility
- Unit testing with JUnit 5
- Mocking dependencies with Mockito
- Git branching strategy and PR workflow
- Code review practices

## Refactor and test your Week 2 project

Apply clean code principles and add a full test suite to your existing project:

### Track A — Bank Account Management II
- Refactor to follow Single Responsibility Principle — no method over 15 lines
- Write JUnit 5 tests for: `deposit`, `withdraw`, overdraft logic, interest calculation
- Mock file I/O in tests so they run without touching disk
- Apply the Git branching workflow: `main` → `dev` → `feature/<name>`
- Achieve at least 80% test coverage (`mvn test jacoco:report`)

### Track B — Student Grade Management II
- Refactor: separate data classes, service classes, and repository classes
- Write JUnit 5 tests for: grade calculation, average, letter grade conversion, search
- Mock the `Repository` in service tests using Mockito
- Apply the Git branching workflow: at least 3 feature branches merged via PR
- Achieve at least 80% test coverage

### Track C — Task Management System II
- Refactor: `TaskService`, `TaskRepository`, `TaskValidator` as separate classes
- Write JUnit 5 tests for: add, remove, search, overdue check, file persistence
- Mock `TaskRepository` in service tests using Mockito
- Apply the Git branching workflow: at least 3 feature branches merged via PR
- Achieve at least 80% test coverage

## Requirements (all tracks)
- JUnit 5 (`@Test`, `@BeforeEach`, `@AfterEach`, parameterized tests)
- At least 15 test cases; all tests pass
- Mockito for mocking external dependencies
- A `GIT_WORKFLOW.md` documenting your branching strategy
- Maven project structure (`pom.xml`)

## How to submit
1. Branch: `week-03/your-name`
2. Add project to: `week-03-clean-code-testing-git/your-name/`
3. PR description must include the JUnit test results screenshot and coverage report
