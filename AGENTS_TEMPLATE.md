# username/project

## Repository structure

```text
.github/workflows/  Validation and optional publishing workflows
Justfile            Go development tasks
flake.nix           Development shell and optional package outputs
go.mod              Module identity, Go version, and dependencies
main.go             Command-line application entry point
main_test.go        End-to-end command behavior tests
package.nix         Optional installable Nix package
```

Replace the sample paths with the initialized project's actual source and test layout.

## Development commands

### Execution rules

- Run commands from the repository root.
- Enter the environment with `nix develop` before running project tasks.
- Use Just recipes for Go formatting, linting, build, test, and source execution.
- Run Nix package commands directly; never add them to Just or to the `just ci` dependency graph.

### Standard tasks

- `nix develop` — Enter the pinned development environment.
- `just fix` — Format Go source and apply supported lint fixes.
- `just check`: Validate `.golangci.yml` and check Go formatting and lint.
- `just build` — Build the Go command.
- `just test` — Run Go tests with the race detector.
- `just run` — Run the command from source.
- `just ci` — Run Go check, build, and test tasks without Nix package validation.
- `nix build .#project` — Build the optional Nix package independently.
- `nix run .` — Run the optional Nix package independently.

### Lint policy changes

When you change `.golangci.yml` or update `golangci-lint`, enter `nix develop .#ci` from the repository root of each revision.

1. Run `GL_DEBUG=staticcheck just check` on the base revision.
2. Run `just fix` on the changed revision and review any source edits.
3. Run `GL_DEBUG=staticcheck just check` on the changed revision. Compare the `Enabled by config checks` lines with the base revision. Correct unintended differences and record the intended changes in the pull request.

## Architecture

### CI and publication policy

- Keep the inherited CI and publication workflows unchanged by default.
- Do not replace publication on pushes to `main` with tag or release triggers. Preserve existing tag triggers where already configured.
- Change workflows only for an explicit user request or a demonstrated project requirement, and explain why the change is necessary.
- Publication setup does not justify unrelated CI changes.

### CLI boundaries

- Keep the command entry point small and move reusable application logic into focused packages only when needed.
- Propagate errors to the command boundary and define caller-visible output and exit-status behavior.
- Cover externally observable command behavior with focused tests.

### Nix packaging

- Keep `package.nix`, package outputs, and the overlay for distributable CLI applications so every documented Nix path remains valid; remove them only when the project is no longer distributed as a CLI.
- Keep Nix package validation separate from Just and CI.

## Development tools

- **Go**: Builds, tests, and runs the command-line application.
- **golangci-lint**: Formats and checks Go source.
- **Just**: Defines the Go development task surface.
- **Nix flakes**: Pin the development toolchain and optionally build and expose the package and overlay.

## Package-specific rules

- Replace this section with repository-specific invariants and remove placeholder guidance before handoff.
- Keep README Usage centered on `go run module/path@latest` with no application options when possible.
- Keep README Setup complete: present direct `go run` and `nix run`, installed `go install` and `nix profile install`, and a declarative `flake.nix` example using `overlays.default` as mutually exclusive choices; state that only one setup method is required.
- Prefer the Go standard library when it fully supports the required behavior.
- Run `go mod tidy` after dependency changes and commit `go.mod` and `go.sum` updates together when present.
- Update `flake.lock` when Nix inputs change.
- Keep privileged publishing workflows disabled until publication settings are configured and third-party action references are pinned to audited full commit SHAs. Keep shared `totto2727-org/monorepo` action references on `@main` and review their current implementation before enabling publication.

_This AGENTS.md was generated from the [share-artifact skill](https://raw.githubusercontent.com/totto2727-org/agent/refs/heads/main/plugins/totto2727-coding/skills/share-artifact/SKILL.md) and [AGENTS template](https://raw.githubusercontent.com/totto2727-org/agent/refs/heads/main/plugins/totto2727-coding/skills/share-artifact/agents/template.md)._
