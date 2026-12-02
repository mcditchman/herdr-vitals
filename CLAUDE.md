# herdr-vitals

Herdr TUI plugin (Go): polls `session.snapshot` over Herdr's socket, tails Claude Code transcripts, and publishes
`$ctx`, `$branch`, `$subagents`, `$monitors` and per-space agent counts as metadata tokens for `config.toml` rows.
For the Herdr *app*, see the sibling repo `herdr-app-vitals` (a separate design: hooks + labels + a mod).

## Conventions (override the global work-repo rules)

- Personal GitHub repo: use `gh`, not `az`. Branch `main`. No ticket numbers in branches, commits or PRs.
- Commits use the GitHub noreply email (set in this repo's git config). Never commit or push with the work email.

## Before calling a change done

```sh
go vet ./... && go test ./...
go build -o herdr-vitals.exe ./cmd/herdr-vitals    # Herdr does not build linked plugins
herdr server reload-config                         # after config.toml changes
```

The binary must be rebuilt for a linked checkout to pick up changes; the plugin restarts with the Herdr server.
`herdr-plugin.toml` defines the build and startup commands Herdr uses on `herdr plugin install`.

## Where things are

- `internal/app`: the poll loop and what gets published. `internal/herdr`: socket client and protocol.
- `internal/transcript`: incremental transcript reading (context, subagents, monitors).
- `internal/git`: branch from `.git` files, no `git` process. `internal/usage`: model windows and the bar.
