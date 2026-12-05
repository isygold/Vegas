# Contributing to VEGAS

VEGAS is an Adreno-tuned fork of DXVK, built on GPLAsync, for Android emulation
(Star Emulator / Winlator). Upstream chain:

    doitsujin/dxvk  ->  ishitatsuyuki/GPLAsync  ->  VEGAS

Contributions are welcome from anyone actually running this on a Snapdragon
device. The tier table in the README was tuned from real hardware reports, and
it stays correct only if people keep sending them.

## Before you start

- **The profile-off rule.** With `dxvk.enableStarProfile = False`, VEGAS must
  behave like stock DXVK. Any change that alters behaviour with the profile
  disabled is a bug in the change, not a feature.
- **Licence.** zlib/libpng, see `LICENSE`. Opening a pull request means you
  agree your contribution ships under the same terms.
- **Pace.** This is a one-maintainer project. A review can take a week or two.
  Silence is not a rejection; a nudge on the PR is fine.

## The most useful things you can send

1. **A bug report with a log.** One well-formed report fixes more than ten
   "it doesn't work" comments.
2. **A test result.** "Build X on Adreno 650, Mesa 25.1, game Y: frametimes
   went from A to B" is directly useful, even with no code attached.
3. **Code** for a specific, described problem.
4. **Documentation** fixes, especially anything wrong for your device.

## Reporting a bug

Open an issue containing:

| Item | Example |
|---|---|
| Device / SoC | Pixel 7, Tensor G2 — or Redmi Note 12, SM6375 |
| GPU and VEGAS tier | Adreno 730, Tier 3 |
| Android version | 14 |
| Driver | Turnip (Mesa 25.1) or Qualcomm blob (version) |
| Container | Winlator 9.0 / Star Emulator 1.x |
| VEGAS build | from the log header, e.g. `vegas-2.7.3.0-a1b2c3d` |
| Config | your `dxvk.conf`, with paths redacted |
| Log | run with `DXVK_LOG_LEVEL=info`, attach `vegas_d3d11.log` / `vegas_dxgi.log` |

Two questions decide where the bug actually lives, so answer them up front:

1. **Does it still happen with `dxvk.enableStarProfile = False`?**
   Yes -> likely upstream DXVK, GPLAsync, or the driver. No -> it is a VEGAS
   feature bug, and this repo is the right place.
2. **Does it happen with another DXVK build on the same game and driver?**
   Yes -> game or driver. No -> VEGAS-specific.

`DXVK_HUD=devinfo,fps` in the issue is worth more than a paragraph of
description.

## Building

Requirements: Linux (WSL works), Meson >= 0.58, Ninja, MinGW-w64 for both
`x86_64` and `i686`, `glslang`, `pkg-config`. CI uses a Fedora 44 container.

```bash
git clone --recursive https://github.com/isygold/Vegas.git
cd Vegas

# Both architectures, the same path CI takes (version is free-form)
./package-release.sh <version> build --no-package --64-only

# Or drive Meson directly with the bundled cross files
meson setup --cross-file build-win64.txt --buildtype release build-win64
ninja -C build-win64
```

Output DLLs: `d3d9.dll`, `d3d10core.dll`, `d3d11.dll`, `dxgi.dll`.

Submodules are required: clone with `--recursive`, or run
`git submodule update --init --recursive` if you forgot.

**There is no Android NDK cross-build in this repository.** The `.wcp` package
for Star Emulator is produced by the **WCP Build** workflow
(Actions -> WCP Build -> Run workflow); its `version_name` input becomes
`vegas-<version>-<sha>` in `profile.json`. Do not add a local Android build path
to the docs unless you also add the cross file it needs.

**Hardware testing is not optional for rendering changes.** There is no
emulator substitute for an Adreno GPU; state which device and driver you used.

## Code style

Match upstream DXVK so patches stay reviewable against it:

- 4 spaces, no tabs.
- `m_` prefix for members, `PascalCase` types, `camelCase` methods,
  `Dxvk*` / `D3D9*` / `D3D11*` / `Dxgi*` naming.
- Keep the diff to the change. Do not reformat, rename or reorder unrelated
  code in the same PR: it hides the real change and it will be split on request.
- Comments say *why*, naming the game or driver that forced the workaround.

## Rules specific to VEGAS

1. **Gate it.** New behaviour goes behind `dxvk.enableStarProfile`
   (default `Auto`) and stays inert on non-Adreno hardware.
2. **Make it tier-aware.** Read the tier from the KGSL classifier rather than
   tuning one GPU. Tier 1 (Adreno 5xx / low-end 6xx) must stay in a
   conservative budget: no frame generation, capped VRAM.
3. **Keep the hot path clean.** No per-frame or per-shader heap allocation or
   logging. Log once per run and summarise (see commit `1e2b208`).
4. **Config options are API.** Add them to `DxgiOptions`, document them in both
   `dxvk.conf` and `vegas/dxvk.conf`, and use the `vegas.*` prefix for
   VEGAS-specific features.
5. **Nothing new inside the DLLs** that downloads, phones home, or bundles a
   vendor blob.
6. **Do not flip a default to `True`** to make a feature visible. Defaults stay
   `Auto`.

## Pull requests

- Branch from `vegas`. One logical change per PR.
- Subject under 72 characters, imperative ("Fix ...", "Add ...").
- Body: why, which Adreno tier and game you tested, and before/after frametimes
  for anything performance-related.
- Say which of x64/x32 you built. CI builds both; a PR that builds only one will
  be asked to fix it.
- Draft PRs are encouraged for anything large. Open early.
- A reviewer may ask for a log or a reproduction. That is normal.
- Merged contributions are credited in the release notes of the build that
  contains them.

## What gets declined

- A fix buried in a reformat or a rename wave.
- New dependencies, especially anything that pulls a network fetch or a new
  build tool into `meson.build`.
- Anti-cheat circumvention, DRM workarounds, or anything aimed at multiplayer
  games.
- Enabling the BCn->ASTC transcoder by default without a real encoder. The
  simplified one is deferred in the README for quality reasons; that decision
  stands until someone brings `ispc_texcomp` or equivalent.
- Rewriting upstream licence headers.

## Conduct

See `CODE_OF_CONDUCT.md`.

## Where the project lives

- Source: `isygold/Vegas`, branch `vegas` (this repo).
- Downloads and release notes: `isygold/vegas-releases`.
- Upstream: `doitsujin/dxvk`, `ishitatsuyuki/GPLAsync`.
- Sibling forks worth reading: `pythonlover02/dxvk-sarek` (panDXVK).
