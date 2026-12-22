# the-bank-ci

Reusable GitHub Actions workflows for all [**The Bank**](https://github.com/danilgugu/the-bank) repositories (see ADR-0002 in `the-bank`).

| Workflow | Purpose |
|---|---|
| `.github/workflows/go.yml` | golangci-lint, `go test -race` with coverage, Codecov upload, optional coverage gate, rejects committed `replace` directives |
| `.github/workflows/image.yml` | Multi-arch (amd64 + arm64) image build, push to GHCR as `sha-<short>`, Trivy scan uploaded to code scanning |

## Usage

```yaml
# .github/workflows/ci.yml in a service repo
name: ci
on:
  push: { branches: [main] }
  pull_request:
jobs:
  go:
    uses: danilgugu/the-bank-ci/.github/workflows/go.yml@v1
    secrets: inherit
  image:
    needs: go
    if: github.ref == 'refs/heads/main'
    uses: danilgugu/the-bank-ci/.github/workflows/image.yml@v1
    permissions: { contents: read, packages: write, security-events: write }
```

## Versioning
Callers pin a major tag (`@v1`). After a compatible change, move the tag: `git tag -f v1 && git push -f origin v1`. Breaking changes get `v2`.

The repository must be public, or its Actions access settings must allow other repositories of the owner to use these workflows.
