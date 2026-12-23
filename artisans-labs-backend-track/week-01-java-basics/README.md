# Week 1: Java Basics
**Dates:** 6 January – 12 January 2027
**Submit by:** Friday 10 January, 5:00 PM
**Lab:** 1

## What you will learn
- Java syntax: variables, data types, operators
- Control flow: if/else, switch, for/while loops
- Methods and return types
- Arrays and ArrayList
- Basic OOP: classes, constructors, instance variables

## Choose your project track

Pick ONE and build it throughout the full 8 weeks:

### Track A — Bank Account Management I
Build a console-based bank account system:
- `BankAccount` class with: `accountNumber`, `owner`, `balance`
- Methods: `deposit(double amount)`, `withdraw(double amount)`, `getBalance()`
- Prevent overdrafts — throw an exception if `withdraw` exceeds `balance`
- A `main()` method that demonstrates creating accounts and running transactions
- Print a formatted account statement to the console

### Track B — Student Grade Management I
Build a console-based grade tracking system:
- `Student` class with: `id`, `name`, `grades` (ArrayList of doubles)
- Methods: `addGrade(double)`, `getAverage()`, `getHighest()`, `getLowest()`
- A `GradeBook` class that holds a list of students and can search by name or ID
- Print a class summary showing each student's average and pass/fail status

### Track C — Task Management System I
Build a console-based task manager:
- `Task` class with: `id`, `title`, `description`, `dueDate`, `completed`
- Methods: `complete()`, `isOverdue()`, `toString()`
- A `TaskManager` class that stores tasks in an ArrayList
- Operations: add, remove, list all, list by status (complete/incomplete), search by title
- A simple text menu in `main()` for navigating options

## Requirements (all tracks)
- Pure Java — no frameworks or external libraries
- Meaningful variable and method names
- Handle edge cases (empty list, negative amounts, invalid input)
- At least 10 meaningful test-style `main()` calls demonstrating your code

## How to submit
1. Fork this repo
2. Branch: `week-01/your-name`
3. Add your project to: `week-01-java-basics/your-name/`
4. PR must include a screenshot of your console output
