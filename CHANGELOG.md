# Changelog

Pods of aurum-pods (emulators, and PicoPods Web). Until the split of the PicoPods tree their
history was kept in Pod-ium/PicoPods; the libraries' changes are in the
CHANGELOG of hydrogenium-pods.

## Unreleased

### Repository
- Moved here from Pod-ium/PicoPods, with the pods' scripted host tests. Built
  on the libraries of hydrogenium-pods (`picopods_import.cmake`).
- CI (G-host, G-fw, G-web) on pushes and pull requests; release workflow on
  tags `v*` and published releases.
- "Pod test build" workflow (`.github/workflows/pod-test.yml`,
  `tools/package_test.sh`): run by hand from the Actions tab on any branch to
  build the pods for a board and attach them to the `test` pre-release as
  `<pod>-test.uf2` (e.g. `podboy-test.uf2`), for flashing and testing on
  hardware.
- "Pod test build" (`pod-test.yml`): new `picopods_ref` input picks the
  hydrogenium-pods branch/tag/SHA to build the libraries from; empty keeps
  the default (same-named branch when it exists, else the `PICOPODS_REF`
  repository variable / `main`).

### Pods


### PicoPods Web
- The site moved here (`web/`, `tools/build_web.sh`, `pages.yml`). It now
  builds every repository's pods with their own `tools/build_web_pods.sh`
  (hydrogenium-, carbo-, helium- and aurum-pods) and is also attached to
  each release as `picopods-web_<version>.zip`.
- First added in PicoPods (Unreleased): the pods in a browser, with a
  touch PicoCalc keyboard, sound, an IndexedDB SD card and pod files that
  load like cartridges.
- The launcher lists **The Last Bell** (helium-pods) with a description, and
  PodCraft's blurb key is fixed to its build name (`podcraft`), so its
  description shows again.

## PicoPods 1.0.0 (2026-10-24)

- **PodBoy 1.1** (was PicoBoy 1.1): `pods/podboy`, `podboy.uf2`. Rename only.
