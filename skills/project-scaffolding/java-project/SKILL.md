---
name: java-project
description: >-
  Audits, scaffolds, and retrofits Java projects with opinionated best-practice defaults
  (JDK detection, SDKMAN/toolchain setup, Maven/Gradle wrapper, Spotless + Palantir format,
  Checkstyle, PMD, JaCoCo, JSpecify + NullAway, doclint, markdownlint, Conventional Commits,
  VS Code config, AGENTS.md, and JAVA_CODING_STANDARDS.md). Use when creating or standardizing
  a Java repository; defer to spring-boot-project for Spring Boot specifics.
metadata:
  author: Graham Lynch
  namespace: gl-project-skills
  version: "0.1.0"
  domain: java
  harnesses: codex, claude-code, pi
---

# Java Project Scaffolding & Standardization

Follow this workflow step by step. Never overwrite an existing project without auditing first and confirming the adoption mode.

## Step 1: Audit Environment & Target Directory (Always First)

Inspect the target directory and local toolchain before asking the user any questions:

1. **Project status:** Check for `pom.xml`, `build.gradle`, `build.gradle.kts`, `src/`, `.git`, `AGENTS.md`, `JAVA_CODING_STANDARDS.md`, `.sdkmanrc`, and existing quality configs (Spotless, Checkstyle, PMD, JaCoCo, ErrorProne/NullAway, markdownlint, `.vscode/`).
2. **Installed JDKs & managers:**
   - Check SDKMAN (`~/.sdkman/candidates/java/`, excluding `current`), `mise`, `asdf`, `jenv`, `/usr/libexec/java_home -V` (macOS), and `java -version` / `$JAVA_HOME`.
   - Sort detected JDKs newest-first and identify the latest installed LTS (e.g., Java 25 LTS or Java 21 LTS).

Branch immediately based on what the audit found:
- **No build/source files found** -> Go to **Step 2A (New Project)**.
- **Existing Java build/source files found** -> Go to **Step 2B (Existing Project)**.

---

## Step 2A: New Project Prompts

Ask these questions clearly (with sensible defaults) before generating files:

1. **Java version:** List detected JDKs sorted newest-first, mark the latest installed LTS as `(recommended)`, and allow entering another version/SDKMAN identifier.
   - If SDKMAN is present, write `.sdkmanrc` with the chosen identifier. Otherwise respect the active manager (`mise`, `asdf`, `jenv`, or `JAVA_HOME`).
2. **Coordinates & package layout:**
   - `groupId` (default: `com.example` or repo convention)
   - `artifactId` (default: target directory name in kebab-case)
   - Package layout:
     1. `feature` — package-by-feature / vertical slices *(recommended)*
     2. `layer` — `controller`, `service`, `repository`, `model`
     3. `hybrid` — layered subpackages inside each feature
     4. `hexagonal` — `domain`, `application`, `adapter.in`, `adapter.out`
3. **Build tool:**
   1. **Maven** *(default)* — `./mvnw` pinned to latest stable Maven 3.10.x (e.g., `3.10.2`), `maven-enforcer-plugin` minimum version check, pinned plugin versions in `<pluginManagement>`, `<maven.compiler.release>` set to chosen Java version, preview features disabled unless requested.
   2. **Gradle** — Kotlin DSL (`build.gradle.kts`), `gradle/libs.versions.toml`, `./gradlew` pinned to latest Gradle 9.x (e.g., `9.9.3`), Java toolchain configured.
4. **Quality & tooling bundle:**
   1. **Full standard stack** *(recommended)*:
      - **Spotless** (`3.12.0`) with **Palantir Java Format** (`2.103.0`), POM/XML formatting, and trailing-whitespace/EOF newline rules
      - **Checkstyle** using `references/checkstyle.xml` (naming/design/import checks tuned not to conflict with Palantir formatting)
      - **PMD** (`3.28.0`) tuned for modern Java
      - **ErrorProne + NullAway (`0.14.4`) + JSpecify (`1.0.1`)** with `@NullMarked` package-info setup
      - **Javadoc `-Xdoclint:all,-missing`** (or strict `-Xdoclint:all` if requested)
      - **JaCoCo** (`0.8.16`) preserving `@{argLine}` in Surefire/Failsafe
      - **SonarQube** properties placeholder
      - **markdownlint** (`references/markdownlint.json`)
      - **Git + `.gitignore` + Conventional Commits** convention
      - **VS Code** (`references/vscode-settings.json` and `references/vscode-extensions.json`) when VS Code is used or requested
   2. **Lean stack** — Spotless + Palantir format, NullAway + JSpecify, JaCoCo, markdownlint, Git/Conventional Commits, VS Code config (skips Checkstyle, PMD, SonarQube).
   3. **Custom** — Let the user toggle individual tools.

---

## Step 2B: Existing Project Flow

1. Present a concise summary of the audit (current Java version, build tool, existing plugins/linters, missing standards, and potential conflicts such as Checkstyle rules clashing with Palantir format).
2. Ask the user to choose an adoption mode:
   1. **Audit & document only** — Do not modify build or source files; write `JAVA_CODING_STANDARDS.md` (and baseline `AGENTS.md`) documenting current state and agreed target standards.
   2. **Incremental / non-breaking adoption** — Add missing configs and plugins in report/non-blocking or scoped mode so existing code does not fail immediately, and document the ratchet plan in `JAVA_CODING_STANDARDS.md`.
   3. **Full enforcement** — Apply the chosen quality stack across the codebase, format code, and verify the build passes.
3. Ask which target standards from Step 2A (Java version, quality stack, IDE config) should be recorded and/or applied.

---

## Step 3: Scaffold / Apply & Verify

1. Generate or update build files, `.sdkmanrc`, package skeleton (`package-info.java` with `@NullMarked` when JSpecify/NullAway is enabled), lint configs (`references/`), Git setup, and IDE configs.
2. Run the project's formatter and verification command (e.g., `./mvnw spotless:apply verify` or `./gradlew spotlessApply check`) when files were created or modified in enforcement mode, and fix any template/config issues before finishing.

---

## Step 4: Write `AGENTS.md` and `JAVA_CODING_STANDARDS.md` (Required)

Always create or update both files at the repository root at the end of setup:

1. **`AGENTS.md`** (from `references/AGENTS.template.md`): Concise operational guide for coding agents—exact build, test, format, and lint commands; package layout rules; nullability & testing expectations; Conventional Commits; and guardrails.
2. **`JAVA_CODING_STANDARDS.md`** (from `references/JAVA_CODING_STANDARDS.template.md`): Definitive record of all standards chosen during setup (Java version & manager, build tool & wrapper, package layout, formatting, Checkstyle/PMD/NullAway/doclint rules, coverage & SonarQube, Markdown rules, and any incremental adoption exceptions).
