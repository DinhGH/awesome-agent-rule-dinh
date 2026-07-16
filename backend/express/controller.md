# Express Controller Handbook

## 1. Purpose

This document defines the standard for Express.js controllers. Controllers act as the entry point for API requests; this guide ensures they remain thin, delegating all business logic to service layers to maintain clean architecture.

## 2. Scope

Applies to all request handlers and middleware within the Express.js framework.

## 3. Engineering Principles

- **Separation of Concerns:** Controllers should only parse request parameters, call a service, and return a standardized response.
- **Single Responsibility:** Controllers handle transport-level concerns; they must not contain business logic or database queries.
- **Consistency:** All controllers must return structured JSON responses with appropriate HTTP status codes.

## 4. Rules

- **Controller Logic:** Must never contain business rules.
- **Error Handling:** Must delegate errors to a global error-handling middleware.
- **Naming:** Must end with `.controller.ts`.
- **Validation:** Must use validation middleware (e.g., Joi or Zod) to validate `req.body` and `req.params` before reaching the controller body.

## 5. Best Practices

- Keep methods `async`.
- Use a `BaseController` or standardized response wrapper to ensure uniform API structure.
- Always validate input before passing to services.

## 6. Anti-patterns

- **Business Logic in Controller:** Creating entities, performing calculations, or writing directly to the database.
- **Manually Sending Responses:** Manually calling `res.status(200).send({...})` in every method (use a wrapper).
- **Hardcoded Error Codes:** Throwing raw strings instead of predefined error objects.

## 7. Decision Tree

- Is input invalid? -> Middleware validation error.
- Does the service return data? -> Return 200/201.
- Is there a business exception? -> Throw error (caught by global middleware).

## 8. Examples

### Controller Structure

```typescript
export const createUser = async (
  req: Request,
  res: Response,
  next: NextFunction,
) => {
  try {
    const user = await userService.create(req.body);
    res.status(201).json(user);
  } catch (error) {
    next(error);
  }
};
```

## 9. Good Example (Clean Controller)

```typescript
export const getUser = async (
  req: Request,
  res: Response,
  next: NextFunction,
) => {
  const { id } = req.params;
  const user = await userService.findById(id);
  res.status(200).json(user);
};
```

## 10. Bad Example

```typescript
export const getUser = async (req: Request, res: Response) => {
  const user = await prisma.user.findUnique({ where: { id: req.params.id } });
  if (!user) return res.send("Not Found"); // Business logic in controller
  res.json(user);
};
```

## 11. Checklist

- [ ] Are business logic or database calls absent from the controller?
- [ ] Is input validation applied via middleware?
- [ ] Is `next(error)` used for all exceptions?
- [ ] Is the response format consistent across the application?

## 12. References

- Express.js documentation.
- Clean Architecture principles (Presentation layer separation).
