# username/project

Replace this line with a one-sentence summary of what the Go CLI provides.

## Scope and commands

- Run commands from the repository root inside `nix develop`.
- `just fix`: Format Go source and apply supported lint fixes (`golangci-lint fmt` + `run --fix`).
- `just check`: Verify formatting and lint findings (`golangci-lint fmt --diff` + `run`).
- `just build`: Build the binary (`./_build/project`).
- `just test`: Run tests with the race detector (`go test -race ./...`).
- `just run`: Run the command from source (`go run .`).
- `just ci`: Run `check`, `build`, and `test` without Nix package builds.
- `nix build .#project` / `nix run .`: Build or run the optional Nix package independently (never add Nix builds to Just or `just ci`).

## Principles and constraints

- Keep requirements, state transitions, invariants, and protocol specifications in `specs/*.fsl` (FSL) or `docs/`, not in `AGENTS.md`.
- Keep `AGENTS.md` canonical; do not create `CLAUDE.md`.
- Prefer the Go standard library when it meets the requirement; keep command I/O small and propagate errors to the CLI boundary.
- Run `go mod tidy` after dependency changes, commit `go.mod` and `go.sum` together when present, and update `package.nix` vendoring metadata and `flake.lock` when dependencies or Nix inputs change.
- Retain `package.nix` and flake package/overlay outputs while distributed as a CLI.
- Keep CI and publication workflows unchanged unless explicitly requested; publication runs on pushes to `main`. Keep `flakehub-publish-rolling.yml.disabled` disabled until configured and third-party actions are pinned to audited commit SHAs.
