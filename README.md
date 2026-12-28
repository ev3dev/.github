# Shared GitHub workflows for ev3dev

## `debian-package.yml`

Builds a Debian package for `armel` (the EV3) and checks that it installs.
When a tag is pushed, it also publishes the package on archive.ev3dev.org.

Add this to the package's repository as `.github/workflows/package.yml`:

```yaml
name: Package

on:
  push:
    branches: [ev3dev-trixie]
    tags: ['ev3dev-trixie/*']
  pull_request:
  workflow_dispatch: # dry run of a release

permissions:
  contents: read

jobs:
  package:
    uses: ev3dev/.github/.github/workflows/debian-package.yml@v1
    with:
      dry-run: ${{ github.event_name == 'workflow_dispatch' }}
    secrets: inherit
```

If the package needs other ev3dev packages, add `use-ev3dev-archive: true`
under `with:`.

Add `cross-build: true` under `with:` to compile the package on an x86 machine.
This is faster, because some of GitHub's ARM machines cannot run programs for the
EV3 without emulation. It does not run the package's own tests. Tools that run
during the build may need `:any` or `:native` in `Build-Depends`.

If the package needs upstream tarballs (`3.0 (quilt)` in `debian/source/format`),
add `upstream-tarballs: true` under `with:`. This makes them with
`gbp export-orig`. The repository needs `upstream-tag` and `pristine-tar = True`
in `debian/gbp.conf`, a `pristine-tar` branch, and a tag for each upstream
version.

Two more options are for forks of large Debian packages. `build-profiles` turns
off parts of the package, for example `stage1 nodoc nocheck`. `test-packages`
lists the packages to install as a test. Use it if some of the packages cannot
be installed together. By default, all of them are installed.

### Making a release

1. Make sure that the top changelog entry has the version and distribution to
   release. The name there does not matter: the workflow signs the upload.
   If there is a `CMakeLists.txt`, `project(... VERSION ...)` must have the same
   version, on one line.
2. Optional: start the workflow by hand from the Actions tab for a dry run. It
   does everything except uploading the package.
3. Push a tag with the distribution and version from the changelog, for example
   `ev3dev-trixie/1.4.4`.

## `upload.yml`

The part of `debian-package.yml` that publishes the package. Use it for packages
that are built in another way, such as the kernel. The job before it must upload
an artifact named `package` with the `.changes` file and everything that the file
lists:

```yaml
  publish:
    if: github.ref_type == 'tag' || github.event_name == 'workflow_dispatch'
    needs: build
    uses: ev3dev/.github/.github/workflows/upload.yml@v1
    with:
      distribution: trixie
      dry-run: ${{ github.event_name == 'workflow_dispatch' }}
    secrets: inherit
```

## Secrets

Publishing needs `UPLOAD_GPG_KEY` and `UPLOAD_SSH_KEY`, either for the
organization or in the `archive` environment of the package's repository. The
GPG key must be allowed to upload the package on the server.
