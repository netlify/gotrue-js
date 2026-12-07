# Releasing

## Production Release

Merge the release PR created by release-please. This automatically publishes to npm with the `latest` tag.

## Preview builds

Unreleased builds are not published to npm. To get an installable build of a pull request:

1. Add the `preview` label to the pull request (needs triage access).
2. The `Preview release` workflow builds the package and publishes it to [pkg.pr.new](https://pkg.pr.new), then comments on the pull request with the install URL.

Each push to a labelled pull request publishes a new preview. Previews are versioned `0.0.0-preview-<sha>`.

### Installing a preview

Use the URL from the pull request comment:

```bash
npm install https://pkg.pr.new/gotrue-js@<pull request number or commit sha>
```

A preview is a URL dependency. npm 12 and newer block those by default, so pass `--allow-remote=root` on that install command.
