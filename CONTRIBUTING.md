# Contributing

Contribution guide lives in [doc/developers/contributing.md](./doc/developers/contributing.md).

Quick version:

```bash
npm install
npm run check   # lint + type-check
npm test
npm run build
```

`npm run verify-pack` packs the tarball, installs it into a clean project, and
proves `require()`, `import()`, the stylesheet subpath, and `tsc` all resolve.
Run it before proposing anything that touches `package.json` or the build.

## Working with AI tools

AI coding assistants are welcome here. You are responsible for what you submit:
read the diff, understand it, and run the checks yourself.

### Where the instructions live

```
AGENTS.md              the one source of truth: source map, invariants, conventions
CLAUDE.md              a pointer to AGENTS.md, for Claude Code
.claude/launch.json    how Claude Code starts the docs and demo previews
```

If your tool reads `AGENTS.md`, there is nothing to set up. If it looks for a
different file, add one that only points to `AGENTS.md`, the way `CLAUDE.md`
does. Do not copy the rules into it; copies drift apart.

When a change alters how the project works, update `AGENTS.md` in the same pull
request.

### What to give the assistant

1. The issue or bug, with steps to reproduce it.
2. `AGENTS.md`, especially the "Invariants" section. Each one guards against a
   bug that really happened.
3. The files involved. The source map in `AGENTS.md` says which file does what.

### Before you open the pull request

- [ ] A bug fix has a test that fails without the fix.
- [ ] `npm run check`, `npm test` and `npm run build` pass.
- [ ] `npm run verify-pack` passes if `package.json` or the build changed.
- [ ] Docs and `CHANGELOG.md` match any change to a prop, default or class name.
- [ ] No new runtime dependency, and no unrelated changes in the diff.
