# Kinora Effect contributor rules

## Branch and release safety

- Work on `feature/tp-fixes` or another feature branch unless the task explicitly says otherwise.
- Never push to or merge into `main` without explicit approval.
- Keep Android APK workflows artifact-only unless a task explicitly authorizes a release or publication.
- Do not add secrets, keystores, or signing credentials to the repository or GitHub Actions.

## Patch discipline

- The Android builder applies the six EffectCraft patches sequentially with plain `git apply`; every patch must pass `git apply --check` on a clean v0.16.0 source tree before commit.
- Do not rely on fuzz, rejected hunks, or manual edits in generated source.
- Keep TP changes in `android-builder/patches/kinora-touch-pointer.patch` unless another file is directly required.

## Commit discipline

- Make one focused local commit per approved batch.
- Use a clear imperative commit message describing the batch.
- Do not combine CI, behavior changes, and unrelated cleanup in one commit.
- Run `git diff --check` and the relevant tests before committing.

## Android validation

- The Android builder targets Linux x86_64 and arm64-v8a.
- Use `bash android-builder/build-debug.sh -effectcraft` for the unsigned-to-debug-signed local validation path.
- Run the relevant Rust tests with `cargo test -p effectcraft-ui-egui ... --lib` on a clean patched EffectCraft checkout.
- Device behavior, Android lifecycle behavior, GPU backends, and touch accuracy must be marked as unverified unless tested on hardware.

## User-facing changes

- Preserve existing UI layout, colors, typography, and panel order unless explicitly approved.
- Explain known limitations honestly, especially when a feature is simulated or cannot be verified on a physical device.
- Keep public documentation and workflow text in English.
