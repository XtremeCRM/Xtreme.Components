# Releasing

Every package carries the same version (lockstep SemVer). A release is one tag.

## When to release

By hand, on demand. Nothing depends on a release happening: XtremeCRM, the app these controls
grew up in, builds this library from source at a pinned commit of `main` and never waits for
nuget.org (see [Developing against XtremeCRM](../README.md#developing-against-xtremecrm)). So
`main` normally runs ahead of the latest package.

Cut a release when the community should have what is on `main`: a fix someone asked for, a new
control, a breaking change that needs announcing, or simply a worthwhile batch of
`[Unreleased]` notes.

## Between releases

Every change that lands on `main` carries its own notes, so a release is never an archaeology
job:

- an entry under `## [Unreleased]` in `CHANGELOG.md` (a **Breaking** entry with a migration
  note for a breaking change);
- new public members in the project's `PublicAPI.Unshipped.txt`;
- a bumped `-uno7.N` suffix when `src/Xtreme.WinUI.TableView` changed (see below).

`<Version>` in `Directory.Build.props` does not move between releases.

## One-time setup (nuget.org Trusted Publishing)

Done once by the nuget.org account owner; nothing is stored in the repository.

1. On nuget.org: **Account → Trusted Publishing → Add policy**: repository owner `XtremeCRM`,
   repository `Xtreme.Components`, workflow `publish.yml`, environment `nuget`.
2. On GitHub: **Settings → Environments → New environment** named `nuget` (add required
   reviewers if a manual gate is wanted).
3. On GitHub: **Settings → Variables → Repository variable** `NUGET_USER` = the nuget.org
   account name that owns the policy.
4. Optional: request the `Xtreme.Components` ID prefix reservation on nuget.org. Publishing
   does not depend on it; it only stops squatters.

## Cutting a release

1. Bump `<Version>` in `Directory.Build.props`.
2. Move the `[Unreleased]` notes in `CHANGELOG.md` into a `## [<version>] - <date>` section
   and update the compare links at the bottom.
3. Open a PR with those two changes; let CI go green; merge to `main`.
4. Tag the merge commit and push the tag:

   ```bash
   git tag v<version> <merge-sha>
   git push origin v<version>
   ```

`publish.yml` then: validates (tag on `main`, tag matches `<Version>`, CHANGELOG section
exists, CI green for that commit) → packs every project with `IsPackable` → attests build
provenance → exchanges the OIDC token for a short-lived NuGet key → pushes `.nupkg` and
`.snupkg` → creates the GitHub release with the CHANGELOG section as notes.

A `workflow_dispatch` run with `dry-run` left on validates and packs only, for checking a
release before tagging it.

## Xtreme.WinUI.TableView (the WinUI.TableView fork)

`src/Xtreme.WinUI.TableView` is upstream WinUI.TableView built for Uno 7 (see its `UPSTREAM.md`).
It is the one package NOT on the lockstep version: its `<Version>` in its own csproj is the
upstream version plus `-uno7.N`. `publish.yml` packs it with everything else on every release and
pushes with `--skip-duplicate`, so a given fork version reaches nuget.org once and later releases
leave it alone. Bump the `-uno7.N` suffix whenever its sources change, or nuget.org keeps the old
build under that version.

It ships under the same nuget.org account and Trusted Publishing policy as the other packages. The
first release that carries it creates the `Xtreme.WinUI.TableView` ID.

## Pre-release policy

- `0.x-preview.N` until the Docking layout document and the Scheduler item model stop changing
  shape. Breaking changes are allowed but every one gets a **Breaking** entry in the CHANGELOG
  with a migration note.
- `1.0.0` adds `PublicAPI.Shipped.txt` baselines so later breaks are a visible diff.
