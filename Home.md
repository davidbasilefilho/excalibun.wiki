# HOME

## TABLE OF CONTENTS

1. [ABOUT](#about)
2. [WHY EXCALIBUN?](#why-excalibun)
3. [GUIDING PRINCIPLES](#guiding-principles)
4. [GETTING STARTED](#getting-started)
5. [DOCUMENTATION](#documentation)

---

## ABOUT

Excalibun is a modernized fork of [Excalidraw](https://github.com/excalidraw/excalidraw)—the popular open-source collaborative whiteboard. This project strips away cloud-specific infrastructure and updates the toolchain to modern, performant alternatives.

The result is a leaner, faster, and simpler foundation optimized for self-hosting.

---

## WHY EXCALIBUN?

Excalidraw is excellent software, but its open-source version has accumulated technical debt and cloud dependencies that complicate self-hosting. Excalibun addresses this by:

- **Modernizing the stack**: Bun, oxc, Vite 8, Rolldown
- **Removing cloud lock-in**: No monetization layers, no cloud-only features
- **Improving DX**: Faster builds, simpler tooling, less configuration
- **Strengthening security**: Audit-ready codebase, minimal dependencies

---

## GUIDING PRINCIPLES

Excalibun is built on four pillars that inform every decision:

1. **[STABLE PACKAGES](PILLARS.md#stable-packages)**: Production-grade stability, no pre-release dependencies
2. **[FAST PACKAGES](PILLARS.md#fast-packages)**: Performance-first toolchain and runtime
3. **[MINIMALISM](PILLARS.md#minimalism)**: Less code, less complexity, fewer bugs
4. **[SECURITY](PILLARS.md#security)**: Thorough testing, regular audits, no compromises

See [GOAL.md](GOAL.md) for the full modernization roadmap.

---

## GETTING STARTED

```bash
# Clone the repository
git clone https://github.com/davidbasilefilho/excalibun.git

# Install dependencies (Bun required)
bun install

# Run development server
bun run dev
```

---

## DOCUMENTATION

| Page                     | Description                |
| ------------------------ | -------------------------- |
| [GOAL.md](GOAL.md)       | Project goals and roadmap  |
| [PILLARS.md](PILLARS.md) | Foundational principles    |
| [FORMAT.md](FORMAT.md)   | Wiki conventions and style |
