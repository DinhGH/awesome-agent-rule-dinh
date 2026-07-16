# Error Handling Handbook

## 1. Purpose

This document defines the standardized error-handling strategy for Express.js applications. A robust error-handling mechanism prevents sensitive stack trace leakage, provides meaningful feedback to API consumers, and ensures consistent system state recovery.

## 2. Scope

Applies to all synchronous and asynchronous code execution paths within the Express.js backend.

## 3. Engineering Principles

- **Fail Gracefully:** Never allow an application to crash due to an unhandled exception.
- **Centralize:** Handle all errors via a centralized middleware to ensure uniform logging and response formatting.
- **Information Hiding:** Never expose internal stack traces or database error details to the end-user in production environments.

## 4. Rules

- **Global Middleware:** Every app must implement a central error-handling middleware (`(err, req, res, next) => ...`).
- **Standardized Response:** All API errors must follow the structure: `{ status: number, code: string, message: string }`.
- **Async Handling:** All async routes must be wrapped in an `asyncHandler` or use `next(error)` in `catch` blocks.
- **Logging:** All errors must be logged to a persistent storage (e.g., Winston, Sentry) with the request context.

## 5. Best Practices

- Define a custom `AppError` class that extends `Error` to include HTTP status codes.
- Distinguish between "Operational Errors" (e.g., validation failed) and "Programmer Errors" (e.g., null pointer).
- Use environment variables to toggle "Verbose Mode" (stack traces) only in development.

## 6. Anti-patterns

- **Swallowing Errors:** `try { ... } catch (e) { console.log(e); }` without re-throwing or sending a response.
- **Leaky Responses:** Sending `res.json(error)` which includes sensitive database details.
- **Manual Catching:** Using `try/catch` in every route instead of a centralized wrapper.

## 7. Decision Tree

- Is it a client error? -> Return 4xx status.
- Is it a server error? -> Log, return 500, trigger alerts.
- Is it a validation error? -> Return 400.

## 8. Examples

### Custom Error Class

```typescript
export class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public code: string,
  ) {
    super(message);
    Error.captureStackTrace(this, this.constructor);
  }
}
```

## 9. Good Example (Global Handler)

```typescript
app.use((err: AppError, req: Request, res: Response, next: NextFunction) => {
  const status = err.statusCode || 500;
  res.status(status).json({
    status,
    code: err.code || "INTERNAL_ERROR",
    message: err.message,
  });
});
```

## 10. Bad Example

```typescript
app.get("/data", (req, res) => {
  try {
    throw new Error("Something went wrong");
  } catch (e) {
    res.send(e); // Leaks implementation details
  }
});
```

## 11. Checklist

- [ ] Is a global error-handling middleware implemented?
- [ ] Are all async routes wrapped or using `next(err)`?
- [ ] Is sensitive error info stripped before sending to the client?
- [ ] Are errors logged with request context?

## 12. References

- Express.js Error Handling Guide.
- OWASP Error Handling Cheat Sheet.
