# agent-skills

Reusable [Agent Skills](https://agentskills.io/) for coding harnesses such as Codex, Claude Code, and Pi.

## Available Skills

### Project Scaffolding (`skills/project-scaffolding/`)
- **`java-project`** — Audits, scaffolds, and retrofits Java projects with opinionated defaults (JDK/SDKMAN detection, Maven/Gradle wrapper, Spotless + Palantir format, Checkstyle, PMD, JaCoCo, JSpecify + NullAway, doclint, markdownlint, Conventional Commits, VS Code config, `AGENTS.md`, and `JAVA_CODING_STANDARDS.md`).

## Installation

### Via Skills CLI (GitHub)
```bash
npx skills add glynch/agent-skills
```

To install a specific skill:
```bash
npx skills add glynch/agent-skills --skill java-project
```

### Local Development (Symlinks)
```bash
ln -s /Users/glynch/development/projects/agent-skills/skills/project-scaffolding/java-project ~/.agents/skills/java-project
```

## License

MIT — see [LICENSE](LICENSE).
