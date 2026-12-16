# LogDrop AI plugin: maintainer tooling

This branch holds the maintainer scripts and the logo (`assets/logo.png`) for the plugin on `main`. **Never copy the logo, an icon field or any script to `main`**: the Claude directory refuses those for an organization that is not Verified (see the Important note in the `main` README). It is kept off `main` on
purpose: the Claude plugin directory refuses a version when the tracked branch contains scripts or a
`package.json` with fields it does not allow (our organization is not Verified). See "Maintainer
tooling" in the `main` README.

Check it out inside a `main` checkout, at `.tooling/` (ignored by Git on `main`):

```sh
git fetch origin tooling
git worktree add .tooling tooling
npm --prefix .tooling run sync      # regenerate Claude files from plugin.json and mcp.json
npm --prefix .tooling run check     # offline checks, including the Claude directory file rules
npm --prefix .tooling run package   # build dist/logdrop-<version>/ for Codex and local tests
```

Never merge this branch into `main` or copy these files there.

## Text rules for `main` (added in 0.1.2)

Other plugins got the same generic Claude refusal ("Not accepted by the automated review") because of text inside their Markdown files, not only because of image files. Since 0.1.2, `check` fails when any Markdown, text or YAML file on `main` contains a web address, an install or shell command, a `$VARIABLE`, an image or font file name, or a settings file name (`.mcp.json`, `plugin.json`, `.claude-plugin`). Web addresses belong only in the manifest link fields.

- Maintainer docs (local testing, platform notes, skill review) live in `docs/` on this branch. The old `main` README is kept as `docs/main-readme-before-0.1.2.md`.
- Skill default prompts on `main` say "Use the <skill> skill"; `package` rewrites them to Codex's `$<skill>` form inside the ZIP.
