# go-project-template

A GitHub repository template to be used as a starting point for projects written
in Go.

## Usage

The following files require your attention immediately after creating a
repository from this template:

- [ ] `.github/CODEOWNERS`
- [ ] `.github/workflows/lint.yml`
- [ ] `.github/workflows/release.yml`
- [ ] `.github/workflows/update.yml`
- [ ] `cmd/app/main.go`
- [ ] `go.mod`
- [ ] `Makefile`
- [ ] `README.md`

## Required Secrets

The following secrets must be added to the GitHub repository:

| Secret Name | Description                                                                                    |
| ----------- | ---------------------------------------------------------------------------------------------- |
| `GH_TOKEN`  | A personal access token used by the update workflow to push branches and create pull requests. |
