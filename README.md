# gh-setup-kubeconform

Installs a pinned [kubeconform](https://github.com/yannh/kubeconform) release and **verifies
the download before installing it**. Fails closed when verification isn't possible.

```yaml
- uses: sbe-devops/gh-setup-kubeconform@v0.1.0
  with:
    version: "0.8.0"
```

Strongest form — pin the digest in *your* repo, so an upstream artifact change fails the build:

```yaml
- uses: sbe-devops/gh-setup-kubeconform@v0.1.0
  with:
    version: "0.8.0"
    expected-sha256: 1f53fc8e81258197a35e8603054162a5af1de8c5af13746c71ab680d9534ed87
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `version` | `0.8.0` | Release to install, no leading `v` |
| `expected-sha256` | `""` | Pin the platform tarball's digest; checked *instead of* upstream CHECKSUMS |

## What the verification does and does not prove

`CHECKSUMS` is served from the **same release** as the tarball. Verifying against it proves
**integrity** — the artifact downloaded intact, and a tarball swapped without updating
CHECKSUMS is caught. It is **not provenance**: anyone able to replace the release asset could
replace CHECKSUMS too. kubeconform does not sign its releases, so signature verification isn't
available upstream.

Use `expected-sha256` when you want the stronger guarantee — the digest then lives in your
repo, and any upstream change to the artifact fails the build.

## Why this exists

kubeconform ships only a Docker action, which can't be used from inside a composite action that
needs the binary on `PATH`. Per `standards/github-actions.md`, that puts it at tier 3: an SBE
`gh-setup-<tool>` action. It replaces two inline `curl` installs that had drifted apart in
`helm-kustomize` and `yamllint-kubeconform`.
