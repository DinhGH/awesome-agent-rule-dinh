# Dependency Rule Handbook

## 1. Purpose

The Dependency Rule is the foundational principle of Clean Architecture. This document defines how to enforce boundary strictness to ensure that high-level business logic is never tainted by low-level implementation details like frameworks, databases, or UI.

## 2. Scope

This rule applies to all layers of the application. It governs how modules interact and how dependencies are managed via import statements and architectural boundaries.

## 3. Engineering Principles

- **Inward Directionality:** Dependencies must always point from the outer circles to the inner circles.
- **Abstraction over Concrete:** High-level code (Use Cases) should never depend on low-level code (Infrastructure). Both should depend on abstractions (Interfaces).
- **Isolation:** Inner layers are oblivious to the existence of outer layers.

## 4. Rules

- **Entities/Domain:** Must not import anything from `use-cases`, `adapters`, or `infrastructure`.
- **Use Cases:** May import from `domain`, but must NOT import from `adapters` or `infrastructure`.
- **Adapters/Infrastructure:** May import from `use-cases` and `domain`.
- **Enforcement:** Use ESLint `no-restricted-imports` or `import-boundaries` rules to strictly forbid illegal cross-layer imports.

## 5. Best Practices

- **Dependency Inversion:** Use Constructor Injection to pass dependencies.
- **Interface Segregation:** Define narrow interfaces in the domain layer that infrastructure must implement.
- **Barrel Files:** Use `index.ts` files to expose only public API surfaces, preventing accidental exposure of internal implementation details.

## 6. Anti-patterns

- **Circular Imports:** A domain entity importing a service that imports the entity.
- **Framework Leakage:** Importing Express `Request` or `Response` objects into a `Use Case` or `Domain` class.
- **God Barrel:** An `index.ts` that exports everything, breaking encapsulation.

## 7. Decision Tree

- Does the imported code belong to a higher-level layer? -> You are violating the Dependency Rule.
- Does the imported code belong to a lower-level layer? -> Use an Interface (Dependency Inversion).
- Is it a shared constant? -> Move to a `shared` or `common` package/module.

## 8. Examples

### Correct Dependency Flow

```text
(Core) [Domain] <- (App) [Use Case] <- (Adapters) [Infrastructure]
```

## 9. Good Example (Dependency Inversion)

```typescript
// src/use-cases/ProcessOrder.ts
export interface IOrderRepository {
  save(order: Order): Promise<void>;
}

export class ProcessOrder {
  constructor(private repo: IOrderRepository) {} // Domain-level abstraction

  async execute(order: Order) {
    await this.repo.save(order);
  }
}
```

## 10. Bad Example

```typescript
// src/use-cases/ProcessOrder.ts
import { PrismaClient } from "@prisma/client"; // Infrastructure leakage!

export class ProcessOrder {
  private prisma = new PrismaClient();
  // ...
}
```

## 11. Checklist

- [ ] Have you verified that Domain does not import any Infrastructure?
- [ ] Are all external dependencies injected via constructors or factories?
- [ ] Are interfaces defined in the domain layer?
- [ ] Is there an ESLint rule preventing violation of this structure?

## 12. References

- The Clean Architecture (Uncle Bob Martin).
- Dependency Inversion Principle (SOLID).
