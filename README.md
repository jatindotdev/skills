# Skills

Jatin's personal agent skills.

## tidy-instructions

- Audits layered agent instructions: global `~/.agents/AGENTS.md`, a workspace `AGENTS.md`, each repo's `AGENTS.md`.
- Finds duplicates, rules in the wrong layer, stale facts, bloat and missing `CLAUDE.md` symlinks.
- Proposes the fixes as a diff.

## Install

```sh
npx skills add jatindotdev/skills -g
```

## Update

```sh
npx skills update -g
```

## License

MIT, see [LICENSE](LICENSE).
