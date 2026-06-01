---
name: unit-test-creation-best-practices
description: Write concise and effective unit tests that follow common best practices
---

# Best Practices for Unit Test Creation
We're using Vitetest and React Testing Library for unit testing in this project. The following guidelines will help you write effective and maintainable unit tests.

## General Guidance
-- Unit tests should be focused on testing a single piece of functionality or behavior, rather than trying to test multiple things at once.
-- Tests should be concise and easy to read, with clear and descriptive names that explain what the test is verifying.
-- Avoid testing implementation details, and instead focus on testing the observable behavior of the code under test.
-- Ensure that tests are deterministic and can be run in any order without affecting the results.
-- Aim for test coverage of around 80% of new code. This is a good balance between ensuring that your code is well-tested and avoiding the pitfalls of trying to achieve 100% coverage, which can lead to writing tests that are not meaningful or maintainable.
-- **AVOID** writing tests that are just designed to pass, rather than to actually test the functionality of the code. This can lead to a false sense of security and can make it harder to identify real issues in the codebase.

## Mocks
-- **Prefer** using test doubles (e.g. mocks, stubs) where appropriate to isolate the code under test and avoid dependencies on external systems or resources.
-- Move commonly used test doubles to a shared location, such as a `__mocks__` directory or the setupTests file, to promote reuse and maintainability of your tests.

## Test Organization
-- Organize tests in a way that reflects the structure of the codebase, such as by grouping tests by module or feature. This can help improve the readability and maintainability of your tests.

## Test Data
-- Use realistic and representative test data in your tests, rather than using arbitrary or contrived values. This can help ensure that your tests are meaningful and can help identify real issues in the codebase
-- Keep the data concise and avoid using large, complex data structures in your tests, as this can make the tests harder to read and maintain. Instead, focus on using just enough data to effectively test the functionality of the code under test.