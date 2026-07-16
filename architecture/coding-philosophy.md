# Coding Philosophy Handbook

## 1. Purpose

This document establishes the foundational mindset and standards for all software engineering activities within the project. It ensures that every contributor and AI agent writes code that is sustainable, readable, and highly maintainable.

## 2. Scope

This philosophy applies to all source code, configuration files, and documentation created within the project ecosystem.

## 3. Engineering Principles

- **Clarity over Cleverness:** Code is read significantly more than it is written. Prioritize readability.
- **Fail Fast:** Systems should validate state and input as early as possible and fail explicitly.
- **Don't Repeat Yourself (DRY):** Abstract duplicated logic, but avoid premature abstraction.
- **Single Responsibility Principle (SRP):** Every module or class should do one thing, and do it well.
- **Immutable State:** Prefer immutability to prevent side effects and race conditions.

## 4. Rules

- **TypeScript Strict Mode:** All projects must run with `strict: true` and `noImplicitAny: true`.
- **Error Handling:** Never swallow errors. Every exception must be logged or propagated with context.
- **Documentation:** Public APIs must have TSDoc/JSDoc comments.
- **Version Control:** Commit messages must follow the Conventional Commits specification.

## 5. Best Practices

- Use functional programming patterns (map, filter, reduce) where possible to reduce mutation.
- Use explicit types rather than implicit inference for public function parameters and return types.
- Favor composition over inheritance.
- Keep functions small (ideally under 20 lines).

## 6. Anti-patterns

- **The "Big Bang" Refactor:** Attempting to rewrite the entire system at once instead of incremental improvements.
- **Hidden Dependencies:** Using global variables or singletons instead of Dependency Injection.
- **Magic Strings/Numbers:** Hardcoding values that should be defined in a configuration or constant file.

## 7. Decision Tree

- Is the logic reusable? -> Extract to a utility or service.
- Is the state volatile? -> Wrap in a state management or reactive pattern.
- Are you repeating yourself? -> Apply DRY principle, but only if the abstraction simplifies the system.

## 8. Examples

### Proper Type Usage

```typescript
// Good
interface User {
  id: string;
  email: string;
}

export const formatUserEmail = (user: User): string => {
  return user.email.toLowerCase();
};
```

## 9. Good Example (Fail Fast)

```typescript
export const processPayment = (amount: number) => {
  if (amount <= 0) {
    throw new Error("Invalid payment amount: must be positive.");
  }
  // Logic proceeds...
};
```

## 10. Bad Example (Silent Failure)

```typescript
try {
  database.save(data);
} catch (e) {
  // Swallowing error - Bad practice
}
```

## 11. Checklist

- [ ] Is the code readable for a junior developer?
- [ ] Are type definitions explicit?
- [ ] Does the code follow the Single Responsibility Principle?
- [ ] Are all potential errors handled or propagated?
- [ ] Does the commit message describe the _why_, not just the _what_?

## 12. References

- "Clean Code" by Robert C. Martin.
- "The Pragmatic Programmer" by Andrew Hunt and David Thomas.
