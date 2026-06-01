---
name: best-practices-typescript
description: Write clean and human-readable TypeScript code that follows common best practices
---

# Best Practices for TypeScript
Typescript is used in this project for the purposes of ensuring code quality and maintainability. 

## General Guidance
-- Types should be clear and explain their intent in the codebase
-- Focus on maintainability and readability, rather than trying to be clever or concise

## Type Guidelines
-- **AVOID** use of `any` and unsafe type assertions (e.g. `as any`), as they defeat the purpose of using TypeScript and can lead to runtime errors.
-- **PREFER** using specific types and interfaces to define the shape of data and function signatures, as this improves code readability and helps catch errors at compile time.

## Types and Interfaces
-- Types should aim to be small, concise, and focused on a single responsibility. This promotes code reuse and makes it easier to understand the purpose of each type.
-- **AVOID** creating large, monolithic types that try to encompass too much functionality, as this can lead to confusion and make it harder to maintain the codebase.
-- **PREFER** using interfaces for defining object shapes and types for more complex type definitions, as this can help improve code organization and readability.

## Enums and Constants
-- **AVOID** using enums for anything

## Error Handling
-- **PREFER** using result objects (e.g. `Result<T, E>`) instead of throwing exceptions for error handling, as this can lead to more predictable and manageable code.
-- **AVOID** using exceptions for control flow, as this can make the code harder to understand and maintain.

## Null and Undefined
-- Handle Null and Undefined explicitly and separately, rather than using union types (e.g. `string | null`), as this can lead to clearer code and better error handling.
-- **PREFER** using control flow and guards where possible