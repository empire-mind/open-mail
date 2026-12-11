# EmpireMind source maintenance

## Source ownership

This repository is EmpireMind's maintained source fork of [OpenMail](https://github.com/every-app/open-mail). The initial upstream baseline is [`64af1d53a1d43c958d5247f494bb852a90d71179`](https://github.com/every-app/open-mail/commit/64af1d53a1d43c958d5247f494bb852a90d71179). This records a source revision, not the version installed on any gateway.

| Item            | Preserved value                                                   |
| --------------- | ----------------------------------------------------------------- |
| Owned source    | [empire-mind/open-mail](https://github.com/empire-mind/open-mail) |
| Upstream        | [every-app/open-mail](https://github.com/every-app/open-mail)     |
| Licence         | [Apache-2.0](../../LICENSE), with existing attribution retained   |
| EveryApp app ID | `openmail`                                                        |
| SDK and CLI     | `0.3.0`, exactly as pinned in `package.json`                      |
| Package manager | `pnpm@10.34.5`, from the relevant `packageManager` field          |

The upstream installation instructions in the README still name upstream releases. Forking, reviewing or merging this source does not change an existing gateway's installation source. Keep deployment state, customer information and credentials outside this public repository.

## Verification

`CI` runs on pull requests and branch pushes with read-only repository permissions. It uses SHA-pinned GitHub-owned actions and Corepack to select the repository's pinned pnpm version. Pull requests check out the proposed head commit; push and manual events use the event commit. Checkout credentials are not persisted. No Cloudflare or model-provider credentials are supplied, and an empty runner configuration directory isolates local account state.

Install with `pnpm install --frozen-lockfile --ignore-scripts` at the repository root, then run the existing scripts:

| Command              | Check                                                                  |
| -------------------- | ---------------------------------------------------------------------- |
| `pnpm types:check`   | Worker types, React Router types and TypeScript.                       |
| `pnpm test`          | Existing unit and local Worker tests.                                  |
| `pnpm build`         | Development build and TypeScript.                                      |
| `pnpm check:deploy`  | Production release and manifest validation without a Cloudflare login. |
| `pnpm check:runbook` | Documented gateway setting names against the SDK.                      |

The original Cloudflare attribution and Apache-2.0 licence are retained. The Every App integration runbook remains in [docs/EVERY_APP.md](../EVERY_APP.md); its historical local verification records are not results from these new CI runs. The workflows do not send email or configure routing.

A workflow definition is not evidence of a passing run. Review the actual checks on the proposed commit before merging; live account behaviour needs separate acceptance checks.

## Release boundary

The `Release` workflow's read-only `build` job packages `everyapp-release.tar.gz` on pull requests and its configured push or manual triggers. It verifies the CLI-reported SHA-256 against the tarball bytes and retains the artifact for 14 days. It neither publishes a GitHub release nor deploys an app.

The separate `publish-upstream` job is limited to the exact `every-app/open-mail` repository. Only that job has `contents: write`. It downloads the packaged artifact, checks its digest again and uses the existing upstream tag/draft conventions. It does not install dependencies or execute app build scripts with a write token.

In `empire-mind/open-mail`, a branch push, tag push or manual run cannot enter that publishing job. An EmpireMind release requires a separately reviewed release process. Before introducing one, record the source commit, completed checks, toolchain versions, app version, artifact SHA-256 and release notes, and honour the repository's tag and branch rules. Publishing an artifact and deploying it are separate decisions.

## Maintaining the fork

Bring upstream changes into a review branch, keep the licence and app identity intact, and check changes to manifests, capabilities, migrations and SDK compatibility. Run the checks and package the candidate before selecting a release. Do not replace existing SDK or CLI pins as part of routine source ownership changes.

Revert an unsuitable source change through a pull request. Runtime recovery depends on the installed version and its data migrations; this source policy does not claim that a source revert rolls back a deployment.
