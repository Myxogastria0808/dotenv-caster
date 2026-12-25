# Maintenance policy

How dependency updates and releases work in this repository, and why.

## Principles

- Merging is automatic. Publishing to npm always needs a human approval, because a published version cannot practically be taken back.
- New versions wait before they are merged, so that a compromised release has time to be discovered.
- Code from dependencies never runs in a job that can publish.

## Dependency updates

Configured in `renovate.json` and `pnpm-workspace.yaml`.

| Update                             | Automerged when                                                |
| ---------------------------------- | -------------------------------------------------------------- |
| Regular updates, including majors  | Released at least 7 days ago, `test` passes, on Saturday (JST) |
| Security fixes                     | `test` passes (no waiting period, any day)                     |
| Transitive dependencies (lockfile) | Refreshed weekly, `test` passes, on Saturday (JST)             |

- If `test` fails, the PR stays open and is handled manually.
- pnpm refuses versions published less than 3 days ago, including transitive dependencies. Renovate adds security fixes to `minimumReleaseAgeExclude` so that they can be installed immediately.
- Do not work around `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` by relaxing the policy. Use an older version, or wait and rerun CI.
- `test` also generates TypeDoc and the Vitest UI and coverage reports, because `docs.yaml` publishes them.
- GitHub Actions are pinned to commit SHAs. Renovate keeps them up to date.

Accepted risk: security fixes skip the waiting period, so a compromised "fix" could be merged. The npm approval is the safeguard that keeps it from reaching users.

## Releases

Handled by `.github/workflows/release.yaml` on every push to `main`.

1. If the `version` in `package.json` is already on npm, nothing happens.
2. Otherwise the package is tested, built and packed without publish permissions.
3. The run summary shows the file list and the diff against the latest version on npm.
4. The `publish` job waits for approval in the `npm` environment. **Check the diff before approving.**
5. The package is published with npm trusted publishing (OIDC, no long-lived token), and the GitHub release is created.

When the version changes:

- **`peerDependencies` updates:** Renovate bumps the patch version in its PR, because these affect users.
- **`devDependencies` updates:** no bump and no release, because they are not part of the published package.
- **Changes to the library itself:** bump `version` manually.

## Required settings

These live outside the repository files.

- **npm trusted publisher:** user `Myxogastria0808`, repository `dotenv-caster`, workflow `release.yaml`, environment `npm`, allowed action `npm publish`
- **GitHub environment `npm`:** the maintainer as required reviewer, deployments from `main` only
- **GitHub ruleset for `main`:** `test` must pass and the branch must be up to date. Force pushes and deletion are blocked. Admins can bypass it.
- **Dependabot alerts:** enabled, because Renovate reads them to create security fixes

Renaming `release.yaml`, the `npm` environment or the `test` job breaks these settings, so update both sides together.
