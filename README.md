# thinkpod-ci

Shared, reusable GitHub Actions workflows for [thinkpod](https://github.com/skylartaylor/thinkpod)
apps (`pokemon-team-builder`, `qr-decoder`, `photo-editor`, ...).

The deploy side of onboarding is already zero-touch -- thinkpod's `app-factory`
discovers a repo from the `thinkpod-app` GitHub topic. This repo packages the CI
side: the **container image build/push + Helm chart tag bump** that every app
shares, so a repo no longer copy-pastes ~150 lines of `publish-image` YAML.

## `build-publish.yml`

A `workflow_call` reusable workflow with three event-gated jobs:

| job | when | what |
|---|---|---|
| `preview-image` | PR labelled `preview` | build+push `ghcr.io/<repo>:sha-<head-sha>` for the per-PR [preview environment](https://github.com/skylartaylor/thinkpod/blob/main/docs/preview-environments.md) |
| `preview-comment` | PR labelled `preview` | post/refresh a sticky comment linking the preview-factory hostname |
| `publish-image` | push to `main` | build+push `sha-<sha>` + `latest`, then bump `charts/<repo>/values.yaml`'s `image.tag` and commit (this is what makes Flux redeploy) |

`IMAGE_NAME` and the chart path resolve to the **calling** repo. Pass `slug` for
the standard preview prefix and `host` for the exact production hostname. Apps
at `<slug>.taylor-barrick.com` preview at `<slug>-pr-<n>.taylor-barrick.com`;
custom domains preview at `pr-<n>.<host>`.

## Usage

Add `.github/workflows/publish.yml` to an app repo (thinkpod's Terraform manages
this file for you -- see below):

```yaml
name: Publish
on:
  push: { branches: [main] }
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, labeled]
jobs:
  publish:
    uses: oliviabarrick/thinkpod-ci/.github/workflows/build-publish.yml@main
    permissions: { contents: write, packages: write, pull-requests: write }
    secrets: inherit
    with:
      slug: pokemon   # preview host prefix
      host: pokemon.taylor-barrick.com
```

Repo-specific testing (`go vet`/`test`/`build`, WASM, generate checks) stays in
each repo's own `test.yml` -- it is intentionally not part of this shared
workflow.

## Access

This repo is **public**, so its reusable workflows are callable by any repo. That
is what lets both fleet owners' apps -- `oliviabarrick`'s and `skylartaylor`'s --
call `build-publish.yml`. Its visibility is codified by thinkpod's Terraform
(`terraform/github` -> the `github_repository.ci` resource). While it was private,
workflows were only callable by repos owned by the same account, so cross-account
use wasn't possible -- that's why it was made public.

## Management

This repo, the callers' `publish.yml`, and the `thinkpod-app`/`thinkpod-preview`
topics are all managed by the Terraform in
[`skylartaylor/thinkpod`](https://github.com/skylartaylor/thinkpod) under
`terraform/github/`. Onboarding a new app is an entry in the fleet list
(`cluster/apps/fleet.yaml`).
