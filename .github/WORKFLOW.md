# Dependency updates and releases

Dependency updates are merged automatically. When the version in `package.json` changes, a release is prepared automatically and published after approval.

## Flow

1. [Renovate](../renovate.json) opens a pull request for an update.
2. The [`test` workflow](workflows/test.yaml) runs the tests and the build, and generates TypeDoc and the test reports. It also runs the [Git hooks](#git-hooks) on all files.
3. Renovate merges the pull request if `test` passes. This includes major updates.
4. On `main`, if the version in `package.json` is not on npm yet, the [`release` workflow](workflows/release.yaml) tests and builds the package, and shows the difference to the published version in its run summary.
5. A maintainer checks the difference and approves the `npm` deployment in that run. Discord gets a message with the link when the approval is due. The workflow then publishes to npm and creates the GitHub release.

## When updates are merged

| Update                                                   | Waits for                | Merged on | Release prepared   |
| -------------------------------------------------------- | ------------------------ | --------- | ------------------ |
| Range in `peerDependencies` changes (`dotenv`)           | 7 days after publication | Saturday  | Yes, patch version |
| `devDependencies`, pnpm or GitHub Actions                | 7 days after publication | Saturday  | No                 |
| Security fix                                             | Nothing                  | Any day   | No                 |
| Weekly refresh of `pnpm-lock.yaml` (transitive packages) | 7 days after publication | Saturday  | No                 |

- Only `peerDependencies` affect users of this package. `devDependencies` and `pnpm-lock.yaml` do not, so their updates are not released. A security fix is released only if it also changes `peerDependencies`.
- If `test` fails, the pull request stays open and is handled by hand.

## What pnpm rejects

[`pnpm-workspace.yaml`](../pnpm-workspace.yaml) makes pnpm refuse versions younger than 3 days, including transitive packages. Renovate adds security fixes to `minimumReleaseAgeExclude`, so they can be installed immediately.

When Renovate updates `pnpm-lock.yaml`, it passes its own 7 days to pnpm (`minimumReleaseAgePackageManagerSync` in `renovate.json`). Without that option, the weekly refresh would wait forever, because Renovate has no publication date to check for it.

If `test` fails with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`, rerun the job once the version is old enough, or use an older version. Do not relax the setting.

Security fixes skip the waiting period, so a compromised fix could be merged. The approval before publishing keeps it from reaching users.

## Updates of `flake.lock`

The [`flake-update` workflow](workflows/flake-update.yaml) runs `nix flake update` every Wednesday, separately from Renovate. It pushes the update to the branch `flake-update`, runs the `test` workflow there, and pushes the commit to `main` only if the tests pass. There is no pull request and no release. If it fails, `main` stays as it is and the next run tries again.

There is no waiting period for these updates. The job which can publish does not use Nix.

## Release by hand

Change the version in `package.json` and push it to `main`. Then approve the release as above. Do not run `npm publish` or create the tag or the release yourself: the workflow skips a version which is already on npm.

## Git hooks

[lefthook](https://github.com/evilmartians/lefthook) runs these commands before every commit. They are defined in [`lefthook.yml`](../lefthook.yml).

| Hook        | Runs                                                |
| ----------- | --------------------------------------------------- |
| `typecheck` | `pnpm run typecheck`                                |
| `fmt`       | Prettier on the staged files, and stages the result |
| `build`     | `pnpm run build`                                    |
| `gitleaks`  | `gitleaks protect --staged`                         |

`pnpm i` installs the hooks. gitleaks comes from the Nix dev shell, so commit from there (`nix develop` or direnv).

Hooks can be skipped, and commits made on GitHub or by Renovate do not run them. So the [`lefthook` workflow](workflows/lefthook.yaml) runs them again on all files, fails if they change a file, and scans the whole history with gitleaks. It is called by the `test` workflow as the job `lefthook`.

## Setup

**Trusted Publisher.** npm accepts releases from this workflow without a stored API token. Configured at <https://www.npmjs.com/package/dotenv-caster/access>:

| Field                | Value             |
| -------------------- | ----------------- |
| Organization or user | `Myxogastria0808` |
| Repository           | `dotenv-caster`   |
| Workflow filename    | `release.yaml`    |
| Environment name     | `npm`             |
| Allowed actions      | `npm publish`     |

Renaming the workflow file or the environment breaks publishing until this is changed too.

**Environment `npm`.** Can only be used from `main`, and needs the approval of a maintainer.

**Ruleset `main: require test`.** Requires `test` on an up-to-date branch, and forbids force pushes and deletion. Repository admins can bypass it. The `lefthook` job is not required by the ruleset, but Renovate does not merge while it fails.

**Dependabot alerts.** Enabled, because Renovate reads them to find security fixes. Dependabot itself does not open pull requests.

**Discord.** The secret `DISCORD_WEBHOOK_URL` is the webhook URL without `/github` at the end. The webhook in the repository settings cannot announce pending approvals, because Discord does not support that event. Without the secret, releases work but are not announced.

**Secrets.** Only `DISCORD_WEBHOOK_URL` is stored, and only the `notify` job gets it. The code of the dependencies never runs in that job or in the job which can publish.

## If a release fails

Fix the cause and rerun only the failed jobs. If publishing succeeded but the GitHub release is missing, this creates only the release.

