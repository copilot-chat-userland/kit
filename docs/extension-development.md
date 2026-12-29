# Developing an extension

What every provider extension shares: the kit submodule and the release
pipeline. Each extension's development page covers its own architecture, live
checks, and anything it does differently.

## Shared kit

`src/kit/` is this repository as a git submodule. It compiles and tests with the
extension (`npm test` runs the kit's colocated tests too), so a fresh clone
needs `git clone --recurse-submodules` or `git submodule update --init`.

- Change shared behavior in the kit repository, push it, then run
  `git submodule update --remote src/kit` in the extension and commit the bump.
- Keep provider quirks (auth, dialect extensions, cost tables, usage domains)
  in the extension; configure kit modules through their options instead of
  editing them in place.
- Dependabot proposes kit bumps weekly; CI checks out submodules.

The [README](../README.md#workflow) has the commands for adding the kit to a
new extension and pinning a tagged version.

## Release workflow

User-visible changes include a Changeset:

```bash
npm run changeset
```

Changesets maintains a version pull request on `main`. Merging it publishes the
extension to the Visual Studio Marketplace with trusted publishing (GitHub
Actions OIDC, no stored token) and attaches the VSIX to a GitHub release.
Existing version tags prevent duplicate publication, and the version command
synchronizes the lockfile.

The package contains compiled runtime files, Marketplace metadata, the
changelog, license, README, and icon. Source, tests, maps, repository
automation, docs, secrets, and local artifacts are excluded by `.vscodeignore`.

`npm run release` validates and publishes from a local checkout when
`VSCE_PAT` is set.
