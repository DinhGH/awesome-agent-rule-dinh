# Prisma Schema Design Handbook

## 1. Purpose

This document establishes standards for Prisma schema design. A well-structured schema is the backbone of type-safe data access; this playbook ensures that database models are maintainable, performant, and correctly mapped to domain entities.

## 2. Scope

Applies to all `schema.prisma` files within the repository.

## 3. Engineering Principles

- **Explicit Relationships:** Always define relations explicitly to avoid hidden behavior.
- **Naming Consistency:** Use `camelCase` for model fields and `PascalCase` for model names.
- **DRY Schema:** Utilize Prisma's relation features to keep schemas normalized.

## 4. Rules

- **Naming:** Models must be singular PascalCase (e.g., `User`).
- **IDs:** Primary keys must use `@default(uuid())` or `@default(cuid())` for distributed systems.
- **Timestamps:** Every table must have `createdAt` and `updatedAt` fields.
- **Indexes:** Explicitly index foreign keys and fields used in `WHERE` clauses.

## 5. Best Practices

- Use `@@map("table_name")` to explicitly map models to database tables (snake_case in DB, PascalCase in Prisma).
- Keep relation names clear (e.g., `author User @relation(fields: [authorId], references: [id])`).
- Use `index` for fields frequently used for lookups.

## 6. Anti-patterns

- **God Models:** Models with 50+ fields (split them or use JSON type for auxiliary data).
- **Implicit Relations:** Relying on implicit many-to-many when you need metadata on the join table.
- **Mixing Naming Styles:** Using `user_id` inside the schema instead of `userId`.

## 7. Decision Tree

- Is it a unique identifier? -> Use `@id` and `uuid()`.
- Is it a frequently filtered field? -> Use `@@index`.
- Does it need to store unstructured data? -> Use `Json`.

## 8. Examples

### Standard Schema Definition

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@map("users")
}
```

## 9. Good Example (Relation)

```prisma
model Post {
  id       String @id @default(uuid())
  authorId String
  author   User   @relation(fields: [authorId], references: [id])

  @@index([authorId])
  @@map("posts")
}
```

## 10. Bad Example

```prisma
model user_table {
  id Int @id @default(autoincrement()) // Use UUID for production
  // No timestamps
}
```

## 11. Checklist

- [ ] Are all models singular PascalCase?
- [ ] Are `createdAt` and `updatedAt` included?
- [ ] Are primary keys using UUIDs?
- [ ] Are indexes added for foreign keys and frequent query fields?
- [ ] Is `@@map` used for database naming?

## 12. References

- Prisma Schema Documentation.
- PostgreSQL Indexing Best Practices.
