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
      articles/
      assets/
      code/
      datasets/
      design-inspiration/
      documentation/
      research/
      skills/
      video-transcripts/
    public/
      articles/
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

[corpus.md](corpus.md) says what each `corpus/` folder holds and how to file into it. A folder is made when its first item arrives, so a new Caldera starts with fewer than this.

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
