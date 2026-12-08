# GDShare 1.6.0 — Android64 build configuration

Configured target:
- Geometry Dash Android 2.2091 (declared in `mod.json`)
- Geode 6.0.0 (declared in `mod.json`)
- Android64 / ARM64 only

## Build with GitHub Actions

1. Upload the contents of this folder to the root of a GitHub repository.
2. Open the repository's **Actions** tab and enable workflows if prompted.
3. Select **Build GDShare Android64** and press **Run workflow**.
4. Open the completed run and download the artifact named `GDShare-Android64-2.2091-Geode6`.
5. The artifact should contain the `.geode` package if compilation and packaging succeed.

The workflow uses the official `geode-sdk/build-geode-mod` action and uploads its build output. It does not guarantee that GDShare's source or dependencies compile against the selected Geode SDK; check the Actions log for compiler/dependency errors.

## Important

This is a build configuration, not a precompiled or verified `.geode` mod. The source and dependencies still need a successful build and an in-game test on Geometry Dash 2.2091 with Geode 6.0.0.
