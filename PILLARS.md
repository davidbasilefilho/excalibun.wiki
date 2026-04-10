# PILLARS

## TABLE OF CONTENTS

1. [STABLE PACKAGES](#stable-packages)
2. [FAST PACKAGES](#fast-packages)
3. [MINIMALISM](#minimalism)
4. [SECURITY](#security)

---

## STABLE PACKAGES

Stability is paramount for production software. Pre-release packages introduce unpredictable risk.

### Rules

Never use packages marked `beta`, `alpha`, or `rc`. Wait for stable releases. Pin dependency versions. Test thoroughly before upgrading major versions.

### Why It Matters

Predictable builds reduce failures. Production systems require reproducible environments. Security patches arrive faster on stable releases.

---

## FAST PACKAGES

Performance directly impacts user experience. Fast tooling reduces friction and improves runtime.

### Areas of Focus

Build tools (Vite 5 to Vite 8 + Rolldown), package manager (Bun instead of npm), linting (oxc instead of ESLint + Prettier), and optimized execution paths.

### Why It Matters

Faster CI/CD pipelines, improved developer feedback loops, and better end-user experience.

---

## MINIMALISM

Less code to achieve the same goal means fewer bugs, easier maintenance, and better performance. Every line of code is a liability.

### Principles

Write the smallest amount of code necessary. Prefer standard library over dependencies. Remove dead code aggressively. Keep functions focused. Clarity is still required.

### Why It Matters

Reduced attack surface, easier audit and review, faster compilation and execution, lower maintenance burden.

---

## SECURITY

Production software must protect users. Vulnerabilities compromise systems, data, and trust.

### Requirements

All new code includes security tests. Dependencies are audited regularly. No secrets in code; use environment variables. Follow principle of least privilege. Keep dependencies updated.

### Practices

Use `bun audit` to check for vulnerabilities. Review code for common issues (injection, XSS). Encrypt sensitive data at rest and in transit. Implement proper input validation.

### Why It Matters

Protects users and their data. Prevents supply chain attacks. Maintains trust and reputation.
