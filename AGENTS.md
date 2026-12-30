# deskremote

Read `CLAUDE.md` first: it covers the server, the Android app and how they authenticate.

## Code Review Rules

### Server and app must keep understanding each other

- Treat any change to the signed message format as P1 unless `server/auth.py`, `HmacInterceptor.kt` and `spec/hmac-vectors.json` all change together.
- Treat anything that sends the shared token over the network, weakens the freshness window or nonce check, or changes how releases are signed as P1.

### Dependency updates

- For a major update, or a minor one below 1.0, read the release notes of every version in between and check each place `server/` or `android/` uses the package.
- For an update to a GitHub Action, compare the inputs and outputs the files in `.github/` use with the new version, and check whether it needs another runner, Node version or token permission. Actions stay pinned to a full commit hash with the version in a comment.
- `server/requirements.lock` must satisfy `server/requirements.txt`. An update to only one of them is not mergeable.
- The Android Gradle Plugin, Gradle, Kotlin and its compiler plugins depend on each other. Check that the versions in the update are compatible.
