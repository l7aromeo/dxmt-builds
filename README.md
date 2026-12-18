# dxmt-builds

Recent builds of [DXMT](https://github.com/3Shain/dxmt), copied unchanged
from its own CI so that [Cuvee](https://github.com/l7aromeo/cuvee) can
download them without a GitHub sign-in. GitHub serves a CI run's files only
to signed-in callers; a release's files it serves to anyone.

## What is here

One release per successful build of DXMT's `main` branch, for the six
newest builds:

- tagged `run-<run id>`, the id of DXMT's CI run;
- titled `dxmt-<short commit>`, the commit it was built from;
- holding `clang-release-x86_64-windows-cross.zip` and
  `clang-release-x86-windows-cross.zip`, plus
  `clang-release-arm64ec-windows-cross.zip` when the run built it (the arm64
  side, for CrossOver's arm64 bottles), byte for byte the files DXMT's CI
  lists for that run. A release published without the arm64 build gets it
  added while DXMT still keeps it; once DXMT's copy expires, the release
  stays with the first two.

Nothing is built or changed here. The [workflow](.github/workflows/mirror.yml)
checks DXMT on a schedule (asked for every 30 minutes; GitHub starts
scheduled runs hours apart, so a new build can take up to a day), downloads
the builds it does not hold yet, and publishes a release only after
GitHub's SHA-256 of each copy matches
the one DXMT's CI lists; an arm64 build added later is checked the same
way and removed if it differs. Cuvee checks the same digests against DXMT's own
list before it offers a build, so a file that differs is never offered.

## Licence

DXMT is free software under the GNU Lesser General Public License 2.1. Each
release links the commit its files were built from, which is their source.
