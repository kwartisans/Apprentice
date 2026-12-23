# Week 3: Advanced JavaScript & Testing
**Dates:** 20 January – 26 January 2027
**Submit by:** Friday 24 January, 5:00 PM
**Prerequisite:** Week 2 PRs merged
**Labs this week:** 2

---

## Lab 1 — Task Manager API Client
**Topic:** Advanced JavaScript (ES6+) · Async/Await · OOP · ES6 Modules

### What you will learn
- ES6+ syntax: arrow functions, destructuring, spread/rest, template literals
- Array methods: `map`, `filter`, `reduce`
- Async programming: Promises, `async/await`, `Promise.all()`
- Classes and inheritance
- ES6 modules and code organisation
- `Map` and `Set` data structures

### Assignment
Build a backend-style JavaScript client that fetches users and tasks from the JSONPlaceholder API (`https://jsonplaceholder.typicode.com/`):

**Task 1 — API Client class:**
- `fetchUsers()`, `fetchTodos()`, `fetchUserTodos(userId)`
- Both Promise and async/await styles
- `Promise.all()` for concurrent requests
- Graceful error handling

**Task 2 — Models:**
- `Task` base class: `id`, `title`, `completed`, `userId`; methods: `toggle()`, `isOverdue()`, `getStatus()`
- `PriorityTask` extending `Task`: adds `priority` and `dueDate`
- `User` class: `id`, `name`, `email`, `tasks`; methods: `addTask()`, `getCompletionRate()`, `getTasksByStatus()`

**Task 3 — Data Processing:**
- Group tasks by user using `Map`
- Use `Set` for unique tags
- Filter, sort, and search functions
- A statistics generator using `reduce`

**Task 4 — Modules:**
Split your code into: `api.js`, `models.js`, `taskProcessor.js`, `main.js`

**Task 5 — CLI menu:**
A simple command-line interface to list users, show tasks, and filter by status

**Requirements:**
- Node.js — no browser required
- Zero use of `.then()` chains — async/await throughout
- All errors handled with try/catch and meaningful messages

**Stretch goal:** Add closure-based caching so the same user is not fetched twice.

### How to submit
1. Branch: `week-03/lab-01/your-name`
2. Add project to: `week-03-advanced-js-and-testing/lab-01/your-name/`
3. PR must include a screenshot of the CLI menu running in your terminal

---

## Lab 2 — Task Manager: Testing with Jest
**Topic:** Testing Basics · Jest · Unit Tests · Test-Driven Development

### What you will learn
- Setting up Jest in a Node.js project
- Writing unit tests for functions and classes
- Mocking API calls in tests
- Testing async code

### Assignment
Write a full Jest test suite for your Lab 1 Task Manager API Client:

1. **Model tests:** Unit tests for `Task`, `PriorityTask`, and `User` class methods
2. **API tests:** Mock `fetch` and test that `fetchUsers` and `fetchTodos` return correct shapes
3. **Data processing tests:** Test your filter, sort, search, and statistics functions
4. **Error handling tests:** Confirm that failed fetches produce the right error messages
5. **Async tests:** Use `async/await` in tests for all asynchronous methods

**Requirements:**
- At least 15 test cases
- All tests must pass: `npm test` exits with code 0
- Mock all API calls with `jest.fn()` — no real HTTP requests in tests
- Each test has a clear description of what it verifies

**Stretch goal:** Add code coverage and get to at least 80% (`jest --coverage`).

### How to submit
1. Branch: `week-03/lab-02/your-name`
2. Add your test file(s) to: `week-03-advanced-js-and-testing/lab-02/your-name/`
3. PR must include a screenshot of the passing test output (`npm test`)
