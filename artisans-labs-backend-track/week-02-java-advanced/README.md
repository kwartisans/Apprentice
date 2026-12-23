# Week 2: Java Advanced
**Dates:** 13 January – 19 January 2027
**Submit by:** Friday 17 January, 5:00 PM
**Prerequisite:** Week 1 PR merged
**Lab:** 1

## What you will learn
- Inheritance and polymorphism
- Abstract classes and interfaces
- Generics
- Collections: HashMap, HashSet, LinkedList
- Exception handling with custom exceptions
- File I/O: reading and writing text files

## Extend your Week 1 project

Continue the same project track you chose in Week 1 and add advanced features:

### Track A — Bank Account III
- Abstract `Account` base class; `SavingsAccount` and `CurrentAccount` extending it
- `SavingsAccount` earns interest; `CurrentAccount` has an overdraft limit
- A generic `TransactionHistory<T>` class
- Custom exceptions: `InsufficientFundsException`, `AccountNotFoundException`
- Save and load all account data to/from a `.txt` file

### Track B — Student Grade Management III
- Abstract `Person` base class; `Student` and `Instructor` extending it
- Interface `Gradeable` with `calculateGrade()` and `getLetterGrade()`
- Generic `Repository<T>` for storing any entity by ID
- Custom exceptions: `StudentNotFoundException`, `InvalidGradeException`
- Export the full grade book to a CSV file

### Track C — Task Management System III
- Abstract `BaseTask` class; `PriorityTask` and `RecurringTask` extending it
- Interface `Schedulable` with `getNextDueDate()` and `isOverdue()`
- Generic `TaskFilter<T>` for filtering any list by a predicate
- Custom exceptions: `TaskNotFoundException`, `DuplicateTaskException`
- Persist tasks to a JSON-like text file and reload on startup

## Requirements (all tracks)
- At least 2 levels of inheritance
- At least 1 interface
- At least 1 generic class
- At least 2 custom exceptions
- File I/O for persistence

## How to submit
1. Branch: `week-02/your-name`
2. Update your project in: `week-02-java-advanced/your-name/`
3. PR must include a screenshot of the console output including file save/load
