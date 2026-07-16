# Clean Architecture Handbook

## 1. Purpose

The purpose of this document is to define the architectural standards for decoupled, testable, and maintainable systems. By implementing Clean Architecture, we ensure that business logic remains independent of frameworks, databases, and UI layers.

## 2. Scope

This architecture applies to all backend services, core business logic, and API layers within this repository.

## 3. Engineering Principles

- **Independence of Frameworks:** The system should not depend on the library of some feature-laden software.
- **Testability:** Business rules can be tested without the UI, database, web server, or any other external element.
- **Independence of UI:** The UI can change easily without changing the rest of the system.
- **Independence of Database:** You can swap out SQL for NoSQL without affecting business logic.

## 4. Rules

- **Dependency Rule:** Source code dependencies can only point inwards. Nothing in an inner circle can know anything at all about something in an outer circle.
- **Layers:**
  - Entities (Core Enterprise Rules)
  - Use Cases (Application-specific rules)
  - Interface Adapters (Presenters, Controllers)
  - Frameworks & Drivers (DB, Web, UI)

## 5. Best Practices

- Keep core business logic pure JavaScript/TypeScript.
- Use Dependency Injection to manage cross-layer communication.
- Enforce strict separation between DTOs (Data Transfer Objects) and Domain Entities.

## 6. Anti-patterns

- **God Services:** Where one service handles authentication, database access, and email logic.
- **Leakage:** Database models (e.g., Prisma models) being passed directly to the UI/API response.
- **Circular Dependencies:** Modules depending on each other in a loop.

## 7. Decision Tree

- Does this code involve business calculation? -> Move to Entities.
- Does this code orchestrate a user action? -> Move to Use Cases.
- Does this code communicate with the outside world? -> Move to Interface Adapters.

## 8. Examples

### Directory Structure

```text
src/
  domain/         # Entities, Interfaces
  use-cases/      # Application Logic
  adapters/       # Controllers, Presenters
  infrastructure/ # DB, External APIs
```

## 9. Good Example (Use Case)

```typescript
// src/use-cases/CreateUser.ts
export class CreateUser {
  constructor(private userRepository: IUserRepository) {}

  async execute(data: UserDTO): Promise<User> {
    // Business rule: validation, entity creation
    return await this.userRepository.save(data);
  }
}
```

## 10. Bad Example

```typescript
// Inside a Controller (Express route)
app.post("/user", async (req, res) => {
  const user = await prisma.user.create({ data: req.body }); // Direct DB coupling
  res.json(user);
});
```

## 11. Checklist

- [ ] Dependencies flow inwards?
- [ ] Is business logic framework-agnostic?
- [ ] Are entities separate from database models?
- [ ] Are all use cases covered by tests?

## 12. References

- Robert C. Martin, "Clean Architecture: A Craftsman's Guide to Software Structure and Design."
