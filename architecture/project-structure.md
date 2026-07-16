# Project Structure Handbook

## 1. Purpose

This document provides the high-level map of the repository. It serves as the master guide for developers and AI agents to navigate the project's organization, ensuring that every directory has a clear, defined responsibility.

## 2. Scope

This structure applies to the root level of the project and dictates how major domains, backend services, frontend applications, and DevOps configurations are separated.

## 3. Engineering Principles

- **Separation of Concerns:** Separate infrastructure (DevOps) from application logic (Backend/Frontend).
- **Modularity:** Distribute components into discrete folders to enable independent scaling and testing.
- **Root-level Discoverability:** Keep the root directory clean; avoid dumping files in the top-level directory.

## 4. Rules

- **Core Directories:**
  - `architecture/` - Architectural documentation and principles.
  - `backend/` - All server-side logic, organized by domain or service.
  - `database/` - Migrations, schema definitions, and raw SQL queries.
  - `devops/` - CI/CD pipelines, Dockerfiles, and infrastructure as code.
  - `frontend/` - Client-side applications.
  - `templates/` - Reusable boilerplate for generating new code.
  - `testing/` - Global testing strategies and shared fixtures.
  - `workflows/` - Standard operating procedures for common coding tasks.
- **Root File Constraints:** Only essential configuration files (e.g., `package.json`, `README.md`, `LICENSE`) are allowed at the root.

## 5. Best Practices

- Use `README.md` in major subdirectories to explain the purpose of that directory.
- Keep dependencies as local to the submodule as possible.
- Use path aliases (e.g., `@domain`, `@infrastructure`) in `tsconfig.json` to avoid deep relative imports (`../../../../`).

## 6. Anti-patterns

- **Root Bloat:** Having 20+ configuration files at the root.
- **Deep Nesting:** Files nested 6+ levels deep.
- **Cross-Layer Corruption:** Frontend code importing backend logic directly.

## 7. Decision Tree

- Is it deployment or CI/CD? -> `devops/`
- Is it database schema/SQL? -> `database/`
- Is it a shared architectural principle? -> `architecture/`
- Is it an end-user product/service? -> `backend/` or `frontend/`

## 8. Examples

### Root Structure

```text
/
  architecture/
  backend/
  database/
  devops/
  frontend/
  templates/
  testing/
  workflows/
```

## 9. Good Example (Backend Domain)

```text
backend/
  auth/           # Auth micro-service or module
  express/        # Core Express app
  prisma/         # Prisma configuration
```

## 10. Bad Example

```text
/
  Auth.ts         # Logic in root
  Database.js     # Config in root
  Dockerfile      # Nested under backend/ for no reason
  index.ts        # Logic in root
```

## 11. Checklist

- [ ] Is the root directory limited to configuration and top-level folders?
- [ ] Are architectural guides in `architecture/`?
- [ ] Are DevOps tasks in `devops/`?
- [ ] Does every top-level folder have a clear purpose?

## 12. References

- "12-Factor App" methodology.
- Standard Node.js monorepo patterns.
