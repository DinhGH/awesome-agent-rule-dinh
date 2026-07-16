# Folder Convention Handbook

## 1. Purpose

This document defines the standardized directory structure for the application. Uniformity across projects enables developers and AI agents to locate logic, data, and configurations instantly, reducing cognitive load and improving onboarding efficiency.

## 2. Scope

This convention applies to all source code directories within the project. It covers organizational patterns for domain logic, infrastructure, and delivery mechanisms.

## 3. Engineering Principles

- **Predictability:** Files should be located where they are expected based on their responsibility.
- **Cohesion:** Related files (test, logic, type definitions) should reside together.
- **Scalability:** The structure must support growth without turning the root directory into a "flat list of shame."

## 4. Rules

- **Layer-First Structure:** Organize by layer (`domain`, `use-cases`, `adapters`, `infrastructure`) rather than by feature, or use a "feature-first" slice if the project grows to micro-services.
- **Internal vs Public:** Use `internal/` or `private/` directories for modules that should not be exposed externally.
- **Standard Suffixes:**
  - `.entity.ts` for domain models
  - `.use-case.ts` for application logic
  - `.controller.ts` for request handlers
  - `.repo.ts` for data persistence logic
  - `.test.ts` for unit tests

## 5. Best Practices

- **Feature Modules:** Within each layer, group by feature (e.g., `src/use-cases/users/`, `src/use-cases/orders/`).
- **Shared Code:** Place truly global utilities in `src/shared/`.
- **Test Colocation:** Keep `*.test.ts` files in the same directory as the source file to ensure high discoverability.

## 6. Anti-patterns

- **The "Misc" Folder:** A folder named `utils`, `helpers`, or `common` that contains 500+ unrelated files.
- **Deep Nesting:** Going beyond 4-5 levels of depth (e.g., `src/a/b/c/d/e/file.ts`).
- **Flat Root:** Having 50+ files in the `src/` directory.

## 7. Decision Tree

- Does the file represent a business domain? -> `src/domain/`
- Is it a request/response handler? -> `src/adapters/`
- Is it a database connector? -> `src/infrastructure/db/`
- Is it a shared constant or type? -> `src/shared/`

## 8. Examples

### Ideal Directory Tree

```text
src/
  domain/          # Core Business Models (Entities, Interfaces)
  use-cases/       # App Logic (Use Cases)
  adapters/        # Interface Adapters (Controllers, Mappers)
  infrastructure/  # External details (Database, Mailers, API Clients)
  shared/          # Global utils, DTOs, constants
```

## 9. Good Example (Feature Grouping)

```text
src/use-cases/users/
  CreateUser.use-case.ts
  CreateUser.use-case.test.ts
  DeleteUser.use-case.ts
```

## 10. Bad Example

```text
src/
  UserUtils.ts
  UserLogic.ts
  DatabaseConnection.ts
  Controller.ts
  // Everything is flat and unorganized
```

## 11. Checklist

- [ ] Does every directory follow the established layer-first naming?
- [ ] Are test files colocated with their corresponding logic?
- [ ] Are there no "misc" or "helper" catch-all folders?
- [ ] Is the depth capped at reasonable levels?

## 12. References

- "Clean Architecture" File Structure standards.
- Node.js project best practices.
