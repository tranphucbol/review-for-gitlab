# 026 - The extension is published to Open VSX

**Status:** accepted - 2026-12-20

## Context

[015](015_the-extension-is-published-to-the-marketplace.md) put the extension
on the Visual Studio Marketplace, and
[002](002_the-pipeline-runs-only-what-this-instance-can.md) still left Open VSX
out because the fork had no credentials for it. Today
`https://open-vsx.org/api/tranphucbol/review-for-gitlab` returns 404.

VSCodium, Cursor, Gitpod and the other VS Code builds that are not Microsoft's
install extensions from Open VSX. The Marketplace's terms allow it to be used
only from Microsoft's own products, so for users of those builds the
Marketplace listing doesn't help. Their only other option is installing a
`.vsix` by hand, and VS Code never updates one installed that way.

[023](023_the-fork-is-hosted-on-github.md) keeps no long-lived publishing secret
in the repository: the Marketplace is reached through a federated Azure
identity scoped to the `marketplace` environment. The usual Open VSX setup is a
personal access token stored as `OVSX_PAT`.

The decision is constrained by:

- Only stable `X.Y.Z` versions go to a store; a prerelease stays a GitHub
  Release download, as it does for the Marketplace.
- The store gets the `.vsix` that `package` built and checksummed, not a
  rebuild.
- A failure at one store must not block publishing to the other.

## Evidence

| Check                                                                        | Result                                                              |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `https://open-vsx.org/api/version`                                           | `"trustedPublishingAudience":"https://open-vsx.org"`, `v1.5.0-ef.1` |
| `POST /api/-/trusted-publishing/token` with a malformed token                | "Failed to pre-parse token.": the exchange endpoint is live         |
| `ovsx` 1.5.0 `publish --help`                                                | `--trusted-publishing` trades the CI ID token for a publish token   |
| `ovsx verify-pat`                                                            | Needs a personal access token; there is no trusted-publishing check |
| `https://open-vsx.org/api/tranphucbol/review-for-gitlab` (and the namespace) | 404                                                                 |

## Decision

An `X.Y.Z` tag runs `publish-openvsx` next to `publish-marketplace`. It
downloads the `vsix` artifact and runs
`ovsx@1 publish <vsix> --trusted-publishing --skip-duplicate`. Nothing is
stored:

- The job runs in the `openvsx` GitHub environment, which only `main` and `v*`
  tags may deploy to, with `id-token: write`.
- `ovsx` sends the job's GitHub ID token to Open VSX, which returns a
  publishing token that lasts minutes. Open VSX issues it only for the trusted
  publisher registered on `tranphucbol.review-for-gitlab`: this repository,
  `.github/workflows/ci.yml` and the `openvsx` environment.
- The two publish jobs both need only `package`, so either store can fail on
  its own and be re-run alone.

The stable release notes link to the Open VSX page as well as the Marketplace.

The `tranphucbol` namespace already holds the owner's other extensions. The
first version was published by hand with a personal access token used once and
not stored: the `v0.2.1` release's `.vsix`, after checking its checksum.
Re-running the old tag would use the old workflow file, which has no Open VSX
job.

This replaces the Open VSX part of
[002](002_the-pipeline-runs-only-what-this-instance-can.md) and keeps
[023](023_the-fork-is-hosted-on-github.md)'s rule unchanged.

## Consequences

- VSCodium, Cursor, Gitpod and other Open VSX clients can install and update
  the extension; Microsoft's VS Code keeps using the Marketplace.
- Anyone who can create a `v*` tag can publish to both stores. A branch, a pull
  request or a run outside the `openvsx` environment gets an ID token Open VSX
  does not accept.
- `check-publishing` checks only the Marketplace. With no stored token there is
  nothing for `ovsx verify-pat` to verify, so the first real tag is the first
  end-to-end check of trusted publishing.
- The repository's OIDC subject is immutable (`use_immutable_subject`, see
  [023](023_the-fork-is-hosted-on-github.md)). If Open VSX matches the
  trusted publisher against the subject rather than the repository, workflow
  and environment claims, the first publish fails and the publisher needs
  adjusting.
- `ovsx` 1 needs Node 22 or later; the job uses `.tool-versions`' Node 24.

Revisit when Open VSX changes or retires trusted publishing, or the namespace
moves to another owner.

## Alternatives rejected

- **An `OVSX_PAT` secret in the `openvsx` environment.** It would work, and
  would let `check-publishing` run `ovsx verify-pat`, but it is a long-lived
  secret to rotate, and it is exactly what 023 avoids. Open VSX's trusted
  publishing makes it unnecessary.
- **Rebuilding the `.vsix` in the publish job.** The two stores could ship
  different bytes from the GitHub Release's checksummed file.
- **Publishing prereleases to Open VSX.** The Marketplace refuses them, and
  the two stores should offer the same versions.
