# Prisma Schema Management Handbook

## 1. Purpose

This document defines the management and migration strategy for Prisma schemas. As the single source of truth for the database, the schema must be managed with extreme care to prevent data loss and ensure seamless deployments.

## 2. Scope

Applies to the lifecycle of `schema.prisma` file, including migrations, seeding, and database synchronization.

## 3. Engineering Principles

- **Version Control:** Migrations must always be committed to the repository.
- **Incremental Changes:** Changes must be applied in small, reversible steps.
- **Automated Verification:** Migrations should be verified in staging before production.

## 4. Rules

- **Migration Policy:** Never edit migration SQL manually unless absolutely necessary. Use `prisma migrate dev --create-only` for complex changes.
- **Data Integrity:** Never delete columns without creating a migration that handles data migration first (e.g., renaming or data movement).
- **Environment Parity:** The database schema must be identical across local, staging, and production environments.

## 5. Best Practices

- Use `prisma format` before every commit.
- Use `prisma generate` after every schema change to update the client.
- Always seed your database with representative data for development and testing.

## 6. Anti-patterns

- **Manual DB Changes:** Using tools like pgAdmin or direct SQL to alter tables (avoids tracking).
- **Migration Reset:** Running `prisma migrate reset` in production (causes total data loss).
- **Long-running Migrations:** Large data migrations without pagination or background processing.

## 7. Decision Tree

- Do you need to update the structure? -> Modify `schema.prisma` -> Run `migrate dev`.
- Do you need to populate data? -> Update `prisma/seed.ts`.
- Is the database out of sync? -> Run `migrate status`.

## 8. Examples

### Migration Command Workflow

```bash
# 1. Modify schema.prisma
# 2. Generate migration script
npx prisma migrate dev --name add_user_role
# 3. Apply changes locally
```

## 9. Good Example (Seeding)

```typescript
// prisma/seed.ts
async function main() {
  await prisma.role.upsert({
    where: { name: "ADMIN" },
    update: {},
    create: { name: "ADMIN" },
  });
}
```

## 10. Bad Example

```bash
# Never do this in production
npx prisma db push --force-reset
```

## 11. Checklist

- [ ] Has `prisma format` been run?
- [ ] Have migration files been committed to Git?
- [ ] Is seeding script updated for new models?
- [ ] Has the Prisma client been regenerated?

## 12. References

- Prisma Migration Documentation.
- Database Version Control Best Practices.
