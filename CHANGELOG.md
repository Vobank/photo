# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

No version has been tagged or released yet. The roadmap ([docs/roadmap.md](docs/roadmap.md)) gates the
0.1 milestone on an end-to-end run on an RTX 40 card, which is still open, so everything below is listed
as unreleased. Pushing a `v*` tag builds the Windows and Linux packages and drafts a GitHub release
(see `.github/workflows/release.yml`).

## [Unreleased]

### Added
- Generation (2026-11-08 to 2026-11-09): pinned ComfyUI v0.44.0 engine with a locked CUDA 13.0 environment;
  app server with job queue, model catalog and engine supervision; one-click installers for Windows and Linux
  and a browser setup wizard (language, storage drive, models); launchers and update scripts; studio, gallery,
  models and settings views; 12 interface languages with right-to-left support; live previews.
- Reference pictures, variations, styles and prompt enhancement (2026-11-09).
- Automatic mode: the look and the model are picked from the request, shown under every picture, and the
  default model and style (2026-11-09; see `docs/auto-mode.md`).
- Editing (2026-11-10): edit pictures with words, inside a selection or as a whole; photo editor with brush,
  rectangle and lasso selections; editing guide and the evidence behind it (`docs/editing.md`).
- Maximum quality mode (undistilled Klein) and Enlarge 2x with a tiled detail pass (2026-11-10).
- Release workflow that packages the tracked files plus the prebuilt UI on version tags (2026-11-09).
- README (English and Russian), roadmap, contributing guide and security policy.
- CI for lint, type check and tests of the backend on Linux and Windows, with actions pinned to commit SHAs;
  an opt-in end-to-end generation test on a real GPU.

### Changed
- Default output quality raised to about 2.4 MP with crisper, cleaner photos (2026-11-10).
- Realism improvements for people in photos; the translation step keeps every person's gender and age
  (2026-11-10; see `docs/realism.md`).
- Frontend: large results are scaled to fit the canvas; the mouse wheel scrolls the result strip sideways.
- Route handlers run on the event loop.

### Fixed
- Each download is locked so the app and the CLI never write the same `.part` file.
- The CLI forces UTF-8 stdio so status marks no longer crash legacy Windows code pages.
- A Windows-only process creation flag now type-checks on Linux.
- Tests no longer depend on the CI runner's free disk space.
