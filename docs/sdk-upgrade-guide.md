# Upgrading the Univer SDK

> **Maintainer workflow notice.** This document describes the SDK upgrade
> workflow of the `univer-cli-examples` repository. It is **not** an external
> example or tutorial. For runnable examples, see the directories under
> `examples/`.

Every example pins exact `@univer-cli` / `@univerjs` / `@univerjs-pro`
versions and keeps its own `pnpm-lock.yaml`. Shared configuration lives at the
repository root (`pnpm-workspace.yaml`). The branch policy in
[README.md](../README.md#branch-policy) applies: `main` is the only
long-lived branch and depends only on publicly released stable SDK versions
(`X.Y.Z`), while `next` is an ephemeral branch created only during an active
public prerelease cycle (`alpha` / `beta` / `rc`).

## Automated release sync (default path)

Most SDK upgrades are handled automatically by
`.github/workflows/sync-public-release.yml` (backed by
`dream-num/release-actions/sync-public-sdk@v1` with `manage-next-branch: "true"`):

- **Pre-promotion verification (`registry_mode: insider`)**: verifies candidate
  packages in an unmerged verification PR without creating `next` (targeting
  `main` when `next` does not exist or for stable candidates, and `next` while
  an active prerelease cycle is underway).
- **Public prerelease (`X.Y.Z-alpha.*` / `beta.*` / `rc.*`, `registry_mode: public`)**:
  - When `next` does not exist yet, creates `next` from `main` after local bump,
    per-example lockfile refresh, and public hygiene checks pass, then opens an
    auto-merge PR targeting `next`.
  - Subsequent prereleases in the same cycle open auto-merge PRs targeting `next`.
  - Fails closed if an existing `next` lags behind `main`, preventing a new cycle
    from building on an expired branch.
- **Public stable release (`X.Y.Z`, `registry_mode: public`)**:
  - Opens an auto-merge PR targeting `main` (never commits `.npmrc`).
  - Once `chore/public-npm-<X.Y.Z>` merges into `main`, the `cleanup-next` job
    verifies that `next` is a prerelease at or below `X.Y.Z` with no open PRs
    targeting it, then deletes `next` automatically.

## Manual adaptation (breaking changes or new APIs)

When an automated sync PR fails CI because examples need code adaptations, or
when updating examples manually against an already-published public SDK version:

1. **Choose the target branch**:
   - Stable SDK (`X.Y.Z`): branch from `main` and open the PR against `main`.
   - Active public prerelease (`X.Y.Z-alpha.*` / `beta.*` / `rc.*`): branch from
     `next` (or update the open sync PR branch) and open the PR against `next`.
2. **Bump the SDK pins**:
   - Move `@univer-cli` / `@univerjs` / `@univerjs-pro` dependencies in all
     `examples/*/package.json` to the exact target version (independently
     versioned packages such as native bindings and `@univerjs-pro/cli-assets`
     keep their own versions unless updated upstream), and update any version
     mentions in example READMEs if needed.
   - Add any new Univer package names to `minimumReleaseAgeExclude` in
     `pnpm-workspace.yaml` (full package names only, no scope wildcards).
3. **Refresh each lockfile and verify**:

   ```sh
   pnpm --dir examples/<example> install --no-frozen-lockfile
   pnpm --dir examples/<example> install --frozen-lockfile
   pnpm --dir examples/<example> check
   ```

4. **Merge**:
   - Ensure all `Check` jobs pass (and `merge-gate` passes for PRs targeting `main`).
   - Never commit a non-public `.npmrc` or prerelease SDK pins to `main`.
   - Squash-merge the PR; short-lived branches are deleted after merging.
