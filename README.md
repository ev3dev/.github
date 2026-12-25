# Shared GitHub workflows for ev3dev

## `debian-package.yml`

Builds a Debian package for `amd64` and `armel` and checks that it installs.
When a tag is pushed, it also publishes the package on archive.ev3dev.org.

Add this to the package's repository as `.github/workflows/package.yml`:

```yaml
name: Package

on:
  push:
    branches: [ev3dev-trixie]
    tags: ['ev3dev-trixie/*']
  pull_request:

permissions:
  contents: read

jobs:
  package:
    uses: ev3dev/.github/.github/workflows/debian-package.yml@v1
    secrets: inherit
```

If the package needs other ev3dev packages, add `with: { use-ev3dev-archive: true }`
to the job.

### Making a release

1. Make sure that the top changelog entry has the version and distribution to
   release. The name there does not matter: the workflow signs the upload.
   If there is a `CMakeLists.txt`, `project(... VERSION ...)` must have the same
   version, on one line.
2. Push a tag with the distribution and version from the changelog, for example
   `ev3dev-trixie/1.4.4`.

### Secrets

Publishing needs `UPLOAD_GPG_KEY` and `UPLOAD_SSH_KEY`, either for the
organization or in the `archive` environment of the package's repository. The
GPG key must be allowed to upload the package on the server.
