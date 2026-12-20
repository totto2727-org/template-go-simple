# template-go-simple initialization

## CI and publication policy

Keep `.github/workflows/ci.yml` and `flakehub-publish-rolling.yml.disabled` unchanged by default. Preserve existing triggers (do not replace `main`-push publication with tag triggers). Change workflows only for an explicit user request or demonstrated project requirement, keep `totto2727-org/monorepo` actions on `@main`, and retain this policy in the generated `AGENTS.md`.

## 1. Establish the project and environment

- Confirm repository name, Go module path, command name, purpose, license, and publication targets (Go module releases / FlakeHub) with the user.
- Enter `nix develop` from the copied repository root before running project tasks. Review `.envrc` before running `direnv allow`.

## 2. Replace metadata and starter files

- Replace `github.com/username/project` in `go.mod` and `project` in `Justfile`, `package.nix`, `flake.nix` (package/overlay attributes and description), and `LICENSE`.
- Replace `main.go` and `main_test.go` with the smallest implementation and focused tests that satisfy the request (prefer the Go standard library when sufficient).
- Retain `package.nix` and flake package/overlay outputs for a distributable CLI (remove them together with Nix install paths if not a CLI). Run `go mod tidy` after dependency changes and update `package.nix` vendoring metadata as needed. Do not create `CLAUDE.md`.

## 3. Promote project documentation

- Customize `README_TEMPLATE.md` for end-user usage (`go run <module>@latest`), supported installation alternatives (`go run`/`nix run`, `go install`/`nix profile add`, declarative `flake.nix` overlay), and public API.
- Customize `AGENTS_TEMPLATE.md` keeping it slim (overview, non-obvious constraints, commands, and `specs/*.fsl` / `docs/` pointer for specifications).
- Replace the template docs and remove the `*_TEMPLATE.md` files:

```bash
rm README.md AGENTS.md
mv README_TEMPLATE.md README.md
mv AGENTS_TEMPLATE.md AGENTS.md
```

## 4. Configure optional publication

- **Go module releases**: No automated workflow is included. Confirm public visibility and `go.mod` path, then tag a semantic version (e.g. `v0.1.0`) after explicit release approval; never rewrite published tags.
- **FlakeHub (`flakehub-publish-rolling.yml.disabled`)**: Keep disabled until explicitly requested (delete if unwanted). Verify public visibility and trusted org binding via [flakehub.com/new](https://flakehub.com/new), pin third-party actions to audited commit SHAs, protect `main`, and rename to `flakehub-publish-rolling.yml`.

## 5. Validate and hand off

- Run `just ci` inside `nix develop` (checks formatting/lint, builds, and runs tests with `-race`). Keep Nix package builds outside Just and normal CI.
- Review final docs for leftover placeholders and broken links, run `git diff --check`, and commit.
