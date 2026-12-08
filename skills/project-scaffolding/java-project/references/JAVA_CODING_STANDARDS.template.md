# Java Coding Standards

- **Status / Adoption Mode:** `{{ADOPTION_MODE}}`
- **Java Version & Tool Manager:** `{{JAVA_VERSION}}` / `{{JDK_MANAGER}}`
- **Build Tool & Wrapper:** `{{BUILD_TOOL}}` (`{{WRAPPER_CMD}}`)
- **Package Layout:** `{{PACKAGE_LAYOUT}}` (`{{ROOT_PACKAGE}}`)

## Formatting & Static Analysis
- **Code Formatter:** Spotless + Palantir Java Format (`2.103.0`)
- **Checkstyle:** `config/checkstyle/checkstyle.xml`
- **PMD:** Enabled / Configured
- **Nullability:** JSpecify (`1.0.1`) + ErrorProne + NullAway (`0.14.4`)
- **Javadoc (`doclint`):** Configured
- **Coverage & SonarQube:** JaCoCo (`0.8.16`) / SonarQube properties
- **Markdown:** `.markdownlint.json`

## Testing & Commits
- **Testing:** JUnit 5 (Jupiter) & Mockito (plus Testcontainers / Spring Boot test support where applicable)
- **Git Commits:** Conventional Commits

## Notes & Exceptions
- {{ADOPTION_NOTES}}
