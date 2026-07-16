# Naming Convention Handbook

## 1. Purpose

This document provides the standard naming rules for files, classes, functions, and variables. Consistent naming is vital for readability, searchability, and maintaining a cohesive codebase across multiple contributors and AI-driven automated refactoring.

## 2. Scope

Applies to all code, configuration files, and documentation within the repository.

## 3. Engineering Principles

- **Semantic Clarity:** Names should reveal intent. A variable named `d` is poor; `daysUntilExpiration` is descriptive.
- **Consistency:** Use the same terminology throughout the project for the same domain concepts.
- **Convention over Configuration:** Follow standard community conventions (e.g., PascalCase for classes, camelCase for functions/variables).

## 4. Rules

- **Classes/Interfaces:** PascalCase (e.g., `UserService`, `IOrderRepository`).
- **Variables/Functions:** camelCase (e.g., `userRepository`, `calculateTotal`).
- **Constants:** UPPER_SNAKE_CASE (e.g., `MAX_RETRY_ATTEMPTS`).
- **Files:** kebab-case (e.g., `create-user.use-case.ts`).
- **Booleans:** Prefix with `is`, `has`, `should`, or `can` (e.g., `isActive`, `hasPermission`).
- **Private Properties:** Prefix with `#` (standard private) or `_` (convention for protected).

## 5. Best Practices

- Avoid hungarian notation (e.g., `strName` or `iCount`).
- Use domain-specific terminology for business entities.
- Keep names concise but descriptive; if a name is too long, the scope of the function/class may be too broad.

## 6. Anti-patterns

- **Generic Names:** `data`, `info`, `process`, `handle`.
- **Negated Booleans:** `isNotValid` (use `isValid` and negate where used).
- **Abbreviation:** `res` (use `response`), `err` (use `error`).

## 7. Decision Tree

- Is it a class or interface? -> PascalCase.
- Is it a function or variable? -> camelCase.
- Is it a file? -> kebab-case.
- Is it a boolean? -> `is`/`has` prefix.

## 8. Examples

### Correct Naming

```typescript
export class UserProcessor {
  // Class: PascalCase
  private readonly maxRetries = 3; // Variable: camelCase

  public isActive(user: User): boolean {
    // Function: camelCase, Boolean prefix
    return user.status === "ACTIVE";
  }
}
```

## 9. Good Example

```typescript
const DEFAULT_TIMEOUT_MS = 5000;
const fetchUserData = async (userId: string): Promise<User> => { ... };
```

## 10. Bad Example

```typescript
const data = 5000; // Too generic
const FetchData = () => { ... }; // PascalCase for function
const is_not_admin = true; // Snake case for boolean
```

## 11. Checklist

- [ ] Are all classes PascalCase?
- [ ] Are all variables/functions camelCase?
- [ ] Are constants in UPPER_SNAKE_CASE?
- [ ] Do boolean names clearly indicate state?
- [ ] Are file names consistently kebab-case?

## 12. References

- Google TypeScript Style Guide.
- Clean Code by Robert C. Martin.
