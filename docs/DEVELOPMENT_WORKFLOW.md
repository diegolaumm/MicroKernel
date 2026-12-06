# AI-Assisted Engineering Workflow & Governance

Project MicroKernel is developed using a **human-led, multi-agent, phase-gated engineering methodology**. Rather than relying on ad-hoc code generation, every architectural change, patch, and baseline freeze is governed by formal rules, isolated builds, reproducible tests, and independent adversarial review.

---

## 1. Role Separation & Accountability

The workflow enforces strict separation of responsibilities across four roles:

| Role | Identity | Authority | Core Responsibilities |
| :--- | :--- | :--- | :--- |
| **Project Owner** | Human | **Final Decision Authority** | Sets technical direction, requirements, and scope; authorizes phase entry and closeout; approves toolchain changes; conducts real-desktop visual/gameplay acceptance; controls all Git commits and public releases. |
| **Project Architect** | AI Architect | **Architectural & Gate Decisions** | Designs work packages, defines acceptance gates, triages review findings (`P0`–`P4`), and issues formal numbered Architect Decisions (currently past Decision 205). |
| **Lead Developer** | AI Coding Agent | **Code & Test Execution** | Implements isolated patches, build/test scripts, and benchmark harnesses strictly within the authorized phase scope; produces handoff evidence with exact logs and SHA-256 digests. Cannot self-approve phase closeout. |
| **Independent Technical Reviewer** | Read-Only AI Reviewer | **Adversarial Audit** | Conducts independent, read-only security, memory-safety, concurrency, and regression reviews of every candidate patch and manifest. Flags Critical/Major/Minor findings and verifies fixes before closeout. |

> **Transparency Regarding Grok**: Grok has **not** participated in Project MicroKernel's development to date. If selected for **Grok for Builders**, we plan to integrate Grok into low-level C/C++ development, ABI/JNI compatibility research, cross-architecture debugging, automated test generation, performance analysis, and independent code review.

---

## 2. Phase-Gated Development Lifecycle

Every feature or remediation follows a strict lifecycle:

1. **Authorization**: No work starts without an explicit Architect Decision and Project Owner authorization defining scope, target baseline, and exit gates.
2. **Isolated Patch Authoring**:
   - The upstream Lunaria repository (`upstream/lunaria/`) is **never modified in place**.
   - Changes are authored as clean, LF-normalized patch files appended to a versioned manifest (e.g., `crossengine-stable-v9.manifest` with 126 ordered patches).
   - Builds run in clean, isolated staging directories with PE DLL import checks to prevent unintended runtime dependencies.
3. **Deterministic Verification**:
   - **Host C Unit & Fault-Injection Tests**: Verify low-level C invariants, memory boundaries, and error paths (e.g., `R2-T1`–`R2-T5` TLS store failure injection).
   - **Synthetic ARM64 / DEX Guest Tests**: Execute compiled ARM64/DEX test APKs inside the runtime to verify ABI, JNI, Framework, and negative security cases (e.g., malformed ELF, path traversal, untrusted CA).
   - **Cross-Engine Smoke & Regression Suites**: Verify both LibGDX (**Shattered Pixel Dungeon**) and Unity IL2CPP ARM64 (**Daggerfall Unity**) run without fatal errors.
4. **Independent Adversarial Review**:
   - Findings are triaged by severity: **P0** (security/data corruption/severe architecture) and **P1** (core functionality blocker) **must** be resolved or the patch is rejected. **P2**–**P4** non-blocking notes are tracked without causing infinite nitpick loops.
5. **Accept, Remediate, or Reject**:
   - **Real Example of Gate Enforcement (Phase 07B.1 — December 2026)**: Patch `0135` R2 (`AsyncTask` lifecycle) passed initial developer smoke tests, but independent review identified 2 unresolved Major issues. Under **Architect Decision 205**, the patch was formally **`REJECTED / DEFERRED`**, the phase was **`CLOSED WITHOUT MERGE`**, and the V10 development baseline was restored to the verified 127-patch state (`Patch 0134 R2` Windows TLS Trust Bridge).
6. **Immutable Baseline Freeze**:
   - Only after all gates pass and the Project Owner approves does a candidate become a frozen **Cross-Engine Stable** baseline (V1 through V9), archived with a complete `SHA256-INVENTORY.json` covering the runtime binary, all bundled DLLs, license files, and every patch in the manifest.

---

## 3. Evidence & Anti-Hallucination Discipline

To prevent exaggerated claims or unverified metrics—especially critical in AI-assisted systems programming—the project enforces hard evidence rules:
- **No Fabricated Results**: Only locally executed, directly observed test outputs and logs may be reported. Unrun or unmeasurable items are explicitly marked `PENDING`, `BLOCKED`, or `NOT MEASURABLE`.
- **Re-Test After Every Edit**: Any code modification invalidates prior test runs and requires full re-execution of affected suites.
- **Explicit Interpretation Guardrails**: Performance reports distinguish measured facts from log-supported inferences and unverified hypotheses (e.g., prohibiting `WM_CLOSE` teardown memory drops from being misreported as steady-state memory equilibrium, and prohibiting isolated-desktop unthrottled `Present()` rates from being reported as displayed FPS).
- **Compliance & Legal Hygiene**: Modifying commercial APKs, bypassing DRM/anti-cheat/login/payment systems, copying GPL-3.0 code into non-GPL modules, or committing commercial game assets are strictly forbidden across all roles.
