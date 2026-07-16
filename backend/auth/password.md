# Password Security Handbook

## 1. Purpose

This document defines the production standards for password handling, storage, and validation. Improper password management is a critical security vulnerability; this playbook ensures that all authentication systems meet modern industry standards (OWASP).

## 2. Scope

Applies to all authentication modules, user management services, and database schemas handling credential storage.

## 3. Engineering Principles

- **Never Store in Plaintext:** Passwords must be hashed with a slow, salted algorithm.
- **Defense in Depth:** Even if the database is compromised, password recovery should require multi-factor verification.
- **Minimal Exposure:** Keep passwords out of logs, traces, and debugging output.

## 4. Rules

- **Algorithm:** Use `Argon2id` as the primary hashing algorithm. If unavailable, use `bcrypt` with a work factor of at least 12.
- **Salting:** Salts must be cryptographically secure and unique per user (handled automatically by modern libraries).
- **Complexity:** Enforce minimum requirements (e.g., 12+ characters, mixed case, numbers, special symbols) at the service level.
- **Rate Limiting:** Authentication endpoints must be rate-limited to prevent brute-force attacks.

## 5. Best Practices

- Use a dedicated library for hashing (e.g., `argon2` or `bcryptjs`).
- Implement "Timing Attack" protection (use constant-time comparison for credentials).
- Enforce credential rotation for compromised accounts.

## 6. Anti-patterns

- **MD5/SHA1:** Never use fast, insecure hashes.
- **Custom Hashing:** Never roll your own security algorithms.
- **Hardcoded Secrets:** Storing Pepper or Salt keys in version control.

## 7. Decision Tree

- Is the password too simple? -> Reject at registration.
- Is the password correct? -> Compare using constant-time hash comparison.
- Is the account locked? -> Verify against failed attempt threshold before processing.

## 8. Examples

### Secure Hashing

```typescript
import * as argon2 from "argon2";

export const hashPassword = async (password: string): Promise<string> => {
  return await argon2.hash(password, { type: argon2.argon2id });
};
```

## 9. Good Example

```typescript
// Constant time comparison
const isValid = await argon2.verify(hashedPassword, plainTextPassword);
if (!isValid) {
  throw new UnauthorizedError("Invalid credentials");
}
```

## 10. Bad Example

```typescript
// NEVER DO THIS
const isMatch = password === storedPassword; // Vulnerable to timing attacks
```

## 11. Checklist

- [ ] Is `Argon2id` or `bcrypt` (work factor 12+) used?
- [ ] Is rate-limiting enabled on the `/login` route?
- [ ] Is the password field excluded from global loggers?
- [ ] Are constant-time comparison functions used?

## 12. References

- OWASP Password Storage Cheat Sheet.
- Argon2 Official Documentation.
