# Depthmark Reusable Workflows

Security-hardened reusable GitHub Actions workflows for Depthmark projects.
Callers should pin workflows to a release tag or commit SHA rather than `main`.

## Release Workflows

<!-- markdownlint-disable MD013 -->

| Workflow | Publishes | Signing and provenance |
| --- | --- | --- |
| `go-release.yml` | Architecture-specific Go archives and checksums on a GitHub release | Optional Cosign checksum signature and GitHub SLSA provenance for every checksummed artifact |
| `docker-build-push.yml` | Multi-platform OCI image | Cosign signature, BuildKit SBOM/provenance, and GitHub SLSA provenance for the image index digest |
| `helm-package-push.yml` | Helm chart in an OCI registry and optionally a GitHub release | Cosign signature and GitHub SLSA provenance |

<!-- markdownlint-enable MD013 -->

The Go and Docker workflows are designed to run in parallel for the same
immutable release tag. They create separate attestations because a release
archive and an OCI image have different artifact digests.

See [Go and container releases](docs/go-and-container-releases.md) for:

- The normative caller contract and required permissions.
- A complete `.goreleaser.yaml` example.
- Combined Go and Docker release workflow examples.
- `Depthmark/github-sts` integration guidance.
- Signature and attestation verification commands.
- Failure modes and troubleshooting.

## Quick Example

```yaml
jobs:
  go:
    uses: Depthmark/reusable-workflows/.github/workflows/go-release.yml@<commit-sha>
    with:
      tag_name: v1.2.3
    permissions:
      contents: write
      id-token: write
      attestations: write
      artifact-metadata: write

  docker:
    uses: Depthmark/reusable-workflows/.github/workflows/docker-build-push.yml@<commit-sha>
    with:
      tag_name: v1.2.3
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
      artifact-metadata: write
```

The caller must provide `.goreleaser.yaml` and make its checksum filename match
the Go workflow's `checksum-file` input. The default contract is
`dist/checksums.txt`.

## CI Workflows

`ci-go.yml` lints, tests and builds a Go module, and `ci-node.yml` a Node.js
package. `ci-docker.yml` builds the repository's Dockerfile without pushing it,
whatever the language. A repository that ships an image calls its language
workflow and `ci-docker.yml`, as two jobs:

```yaml
jobs:
  go:
    name: Go
    uses: Depthmark/reusable-workflows/.github/workflows/ci-go.yml@<commit-sha>
    permissions:
      contents: read

  docker:
    name: Docker
    uses: Depthmark/reusable-workflows/.github/workflows/ci-docker.yml@<commit-sha>
    permissions:
      contents: read
```

Its checks are `Go / Lint`, `Go / Test`, `Go / Build` and
`Docker / Docker Build`. `ci-docker.yml` takes the same `context` (default `.`)
and `dockerfile` (default `Dockerfile`, relative to `context`) inputs as
`docker-build-push.yml`. A Node.js service calls `ci-node.yml` in place of
the `go` job.

A Go library with no image calls `ci-go.yml` alone:

```yaml
jobs:
  go:
    name: Go
    uses: Depthmark/reusable-workflows/.github/workflows/ci-go.yml@<commit-sha>
    permissions:
      contents: read
```

### Upgrading from v1

v2.0.0 removes the `docker-build`, `docker-context` and `docker-file` inputs
from `ci-go.yml` and `ci-node.yml`, so a caller that still passes one fails
before any job starts. Move them to a `docker` job that calls `ci-docker.yml`,
renaming `docker-context` to `context` and `docker-file` to `dockerfile`. The
check moves to the new job, for example from `Go / Docker Build` to
`Docker / Docker Build`: update any required status check that names it.

## Action Lockfile

`.github/workflows/actions.lock` records the commit of every action these
workflows use, including actions called by other actions. The workflows name
each action by its release tag, but GitHub runs the locked commit, even if
that tag later moves. When a caller runs one of these workflows, this
repository's lockfile governs the actions inside it, so callers need to do
nothing for it.

A caller's own lockfile does not lock a call to a reusable workflow in another
repository: the ref in the caller's `uses:` line alone decides which version
runs. Pin it to a commit SHA, as the examples above do.

After changing any `uses:` line, regenerate the lockfile with
[`gh actions-lock`](https://github.com/github/gh-actions-lock) and commit it
with the workflow change:

```sh
gh extension install github/gh-actions-lock
gh actions-lock
```

The `Lockfile` check in `ci-workflows.yml` fails when a workflow is missing
from the lockfile or a locked commit no longer verifies upstream. Dependabot
regenerates the lockfile in its own action update pull requests.
