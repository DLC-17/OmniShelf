---
name: Isolated frontend previews
description: Capture UI previews without changing the project's locked dependencies when package security blocks installation.
---

When the repository lockfile is blocked by the package firewall, do not change tracked dependencies just to capture a documentation screenshot. An isolated temporary copy with updated compatible preview dependencies can render the real UI without changing the project. New major frontend tool versions may not accept older build configuration, so use preview-only configuration in that copy.

**Why:** The project dependency install was blocked by critical-CVE policy findings; using an isolated preview preserved the imported dependency files while still allowing a real UI screenshot.

**How to apply:** Use this only for a screenshot or visual preview. Do not treat the isolated build as proof that the project's locked dependencies build successfully.
