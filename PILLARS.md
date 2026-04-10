# PILLARS

## TABLE OF CONTENTS

1. [STABLE PACKAGES](#stable-packages)
2. [FAST PACKAGES](#fast-packages)
3. [MINIMALISM](#minimalism)
4. [SECURITY](#security)

---

## STABLE PACKAGES

Stability is paramount for production software. Unpredictable breaking changes from pre-release packages introduce risk that accumulative across dependencies.

### Rules

- Never use packages marked as `beta`, `alpha`, or `rc`
- Wait for stable releases (semver `major.minor.patch`)
- Pin dependency versions in production
- Test thoroughly before upgrading major versions

### Why It Matters

- Predictable builds reduce unexpected failures
- Production systems require reproducible environments
- Security patches arrive faster on stable releases

---

## FAST PACKAGES

Performance directly impacts user experience. Fast tooling reduces development friction and improves application runtime.

### Areas of Focus

- **Build tools**: Replace slow toolchains (e.g., Vite 5 → Vite 8 + Rolldown)
- **Package manager**: Bun instead of npm for faster installs
- **Linting/formatting**: oxc instead of ESLint + Prettier
- **Runtime**: Optimized execution paths

### Why It Matters

- Faster CI/CD pipelines
- Improved developer feedback loops
- Better end-user experience

---

## MINIMALISM

Less code to achieve the same goal means fewer bugs, easier maintenance, and better performance. Every line of code is a liability.

### Principles

- Write the smallest amount of code necessary
- Prefer standard library over dependencies
- Remove dead code aggressively
- Keep functions focused and small
- Minimalist code is not necessarily cryptic code—clarity is still required

### Why It Matters

- Reduced attack surface
- Easier to audit and review
- Faster compilation and execution
- Lower maintenance burden

---

## SECURITY

Production software must protect its users. Security vulnerabilities can compromise systems, data, and trust.

### Requirements

- All new code must include security tests
- Dependencies must be audited regularly
- No secrets in code—use environment variables
- Follow principle of least privilege
- Keep dependencies updated for security patches

### Practices

- Use `bun audit` to check for vulnerabilities
- Review code for common vulnerabilities (injection, XSS, etc.)
- Encrypt sensitive data at rest and in transit
- Implement proper input validation

### Why It Matters

- Protects users and their data
- Prevents supply chain attacks
- Maintains trust and reputation
