# CITY RP 3D — staging branch

This branch is reserved for the extracted CITY RP 3D project.

## Current state
The project archive is not yet present in this branch. The source package supplied in chat contains 21 files under `city-rp-3d/`, including the frozen V14 legacy copy, extraction modules, tests, and M0 report.

Upload/extract the supplied `city-rp-3d.zip` at the repository root so that this path exists:

`city-rp-3d/3d/package.json`

The original `main` branch is intentionally untouched.

## Validation
After the source folder is added, GitHub Actions runs:

```sh
cd city-rp-3d/3d
npm test
```

This is an M0 extraction/test project, not yet a playable 3D game or Android APK. Three.js/rendering and the remaining gameplay-system extraction are still outstanding according to `3d/docs/M0-extraction-report.md`.
