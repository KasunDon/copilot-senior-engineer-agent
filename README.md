# Senior Java Developer Agent

An expert VS Code Copilot agent for Java development that emphasizes clean architecture, test-driven development, and pragmatic design.

## Overview

This custom agent guides Java development following established best practices:
- Deep code understanding before making changes
- Respect for architectural boundaries and patterns
- Test-driven development with 100% coverage requirements
- Clean code and SOLID principles
- Pragmatic design (YAGNI, DRY)

## Installation

### Option 1: Copy to User Profile (Personal Use)

1. Clone or download this repository
2. Copy `senior-java-developer.agent.md` to your VS Code user prompts folder:
   ```
   Windows: %APPDATA%\Code\User\prompts\
   macOS:   ~/Library/Application Support/Code/User/prompts/
   Linux:   ~/.config/Code/user-data/User/prompts/
   ```
3. Restart VS Code
4. Use in chat: `@senior-java-developer: [your request]`

### Option 2: Add to Team Project (Version Control)

1. Clone or download this repository
2. Copy `senior-java-developer.agent.md` to your project's `.github/agents/` folder:
   ```
   project-root/
   └── .github/
       └── agents/
           └── senior-java-developer.agent.md
   ```
3. Commit and push to your repository
4. Team members can now use: `@senior-java-developer: [your request]`

## Usage

Invoke the agent in any VS Code chat conversation:

```
@senior-java-developer: Review this service class for architectural violations
@senior-java-developer: Add a new feature following TDD—write the test first
@senior-java-developer: Help me design a domain model for this requirement
@senior-java-developer: Ensure this integration test has 100% coverage
@senior-java-developer: Refactor this repository to eliminate N+1 queries
```

## What This Agent Does

### Before Any Changes
- Understands project structure and existing patterns
- Checks `pom.xml` for Java version and dependencies
- Reviews existing test infrastructure and code quality tools (ArchUnit, Spotless, etc.)
- Identifies architectural style (layered, DDD, or hybrid)
- Traces cross-layer usage of affected code

### During Implementation
- Writes tests first (TDD approach)
- Implements minimum code to pass tests
- Ensures 100% test coverage with JaCoCo
- Respects architectural boundaries
- Uses appropriate Java idioms for the detected version

### Before Completing Work
- Runs `mvn clean test` to verify build success
- Checks code quality tools (Checkstyle, Spotless, ArchUnit)
- Reviews for SOLID principle violations
- Verifies no sensitive data in logs
- Confirms explicit error handling

## Key Principles

| Principle | Application |
|-----------|-------------|
| **Understand First** | Read code thoroughly before proposing changes |
| **Respect Boundaries** | Follow established architecture (layered, DDD, hybrid) |
| **Test-Driven** | Write tests first, implement minimum code |
| **Clean Code** | Clear naming, small focused methods, no duplication |
| **Pragmatic** | YAGNI (don't over-engineer), SOLID principles |
| **Verified** | Always run `mvn clean test` before finalizing |

## Customization

To customize this agent for your team:

1. Edit `senior-java-developer.agent.md` directly
2. Adjust code standards, tool preferences, or testing philosophy as needed
3. Commit to `.github/agents/` in your repository
4. Team members' VS Code will automatically use the updated version

## File Structure

```
senior-java-developer-agent/
├── README.md                              # This file
├── senior-java-developer.agent.md         # Agent definition
└── .gitignore                             # (optional) Git ignore file
```

## Requirements

- VS Code with Copilot extension enabled
- Java project with Maven (`pom.xml`)

---

**Questions?** Check the [VS Code Copilot Documentation](https://github.com/github/copilot-docs) for more agent customization details or email me at hello@kdon.dev