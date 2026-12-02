# Shared workflows

Reusable GitHub Actions workflows for Codemowers projects. Call them from a
tagged version, for example `@v1`, and grant `packages: write` to the calling
job.

- `oci-image.yaml` builds an image on every call. For `v*` tags it pushes
  `ghcr.io/<owner>/<image>` tagged with the commit SHA and release tag; `main`
  also tags `latest` locally. Images default to linux/amd64 and linux/arm64;
  the amd64 variant is scanned with Trivy.
- `helm-chart.yaml` lints and renders the chart on every call. For
  `vMAJOR.MINOR.PATCH[-PRERELEASE]` tags it replaces each `image: NAME:latest`
  values line with the release digest, sets `imageRegistry: ghcr.io/<owner>`
  and pushes the chart to `oci://ghcr.io/<owner>/charts`.

```yaml
jobs:
  checks:
    runs-on: ubuntu-latest
    steps: []  # project tests
  image:
    needs: checks
    uses: codemowers/workflows/.github/workflows/oci-image.yaml@v1
    permissions: {contents: read, packages: write}
    with:
      image: example
  chart:
    needs: image
    uses: codemowers/workflows/.github/workflows/helm-chart.yaml@v1
    permissions: {contents: read, packages: write}
    with:
      images: example
```

Action and Helm versions are pinned here. After changing them, move the
major tag (`git tag -f v1 && git push -f origin v1`) once a caller's tagged
release has published cleanly.
