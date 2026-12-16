# caldera

Caldera is a local project setup pattern for agentic workflows. It allows a single user to have a bird's eye vantage point of a large sandbox that can accommodate multiple, simultaneously developed projects. Caldera brings the spirit and ergonomics of a monorepo to a collection of disparate repos and folders.

## Example folder structure.

```
caldera/
  _intake/
  AGENTS.md
  corpus/
    private/
      archive/
        _intake-logs/
      assets/
      code/
      datasets/
      design-inspiration/
      documentation/
      research/
      skills/
    public/
      archive/
      assets/
      code/
      datasets/
      documentation/
      research/
      skills/
  helm/
    user-info/
    working/
    reflections/
    tools/      
```

## Optional tool-specific customizations:

```
caldera/
  .claude/
  .codex/
  .cursor/
  .gemini/
  .github/
  .hermes.md
  .ignore
  .vscode/
  .zed/
  CLAUDE.md
```
