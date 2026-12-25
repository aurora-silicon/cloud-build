# cloud-build

Build-only builds for Aurora Silicon work on cloud arm64 runners, so they do
not load the shared buildbox. One `workflow_dispatch` workflow,
[`build.yml`](.github/workflows/build.yml), builds from any ref of an
`aurora-silicon` repository and returns the result as a workflow artifact (kept
7 days). It publishes, signs and pushes nothing, holds no secrets and runs with
a read-only token.

| target | default source | output |
| --- | --- | --- |
| `kernel` | `aurora-silicon/linux` | `Image-<krel>.gz`, `modules-<krel>.tar.zst`, `dtbs-<krel>.tar.zst`, `config-`, `System.map-`, `Module.symvers-`, `build-info.txt`, `SHA256SUMS` |
| `mesa` | `aurora-silicon/mesa` | `mesa-overlay-<sha12>-fc<44\|45>-aarch64.tar.zst` (Aurora AGX Gallium + Borealis Vulkan, `/usr` prefix, release, `b_ndebug=true`), `build-info.txt`, `SHA256SUMS` |
| `fex` | `aurora-silicon/fex` | `libarm64ecfex.dll`, `libwow64fex.dll`, `libarm64ecfex.so`, `libwow64fex.so`, `fex-wine-<sha12>-aarch64.tar.zst` (plus optional native ARM64 unit tests), `build-info.txt`, `SHA256SUMS` |
| `wine` | `aurora-silicon/wine` | `ntdll.so` (ARM64 Unix library), `build-info.txt`, `SHA256SUMS` |

Inputs:

- `ref`: commit SHA, branch or tag in the source repository (required).
- `repo`: another `aurora-silicon/<name>` source, for example a fork branch mirror.
- `config`: kernel: `fleet` (default: `aurora_defconfig asahi.config`, the release
  configuration) or any make config targets, such as `defconfig asahi.config`.
  Mesa: the Fedora release to build in, `44` (default) or `45`. The Mac's Fedora
  release must match, because the overlay links that release's LLVM.
  FEX: `wine` (default: ARM64EC + WOW64 Wine DLLs and UnixLib `.so`), `wine-test`
  (Wine kit plus native ARM64 `api_tests` and `fexcore_apitests`), or `test`
  (native ARM64 unit tests only).
  Wine: `ntdll` (default: ARM64 Unix `dlls/ntdll/ntdll.so` from
  `aurora-silicon/wine`) or `ge-proton11-9` (exact `Aurora-Proton11-9`
  ABI-matching `dlls/ntdll/ntdll.so` using `proton/` patches from
  `aurora-silicon/aurora-steam-native`).
- `extra`: kernel: extra make variables (`KEY=VALUE`); Mesa: extra meson
  options (`-Dname=value`); FEX: extra CMake options (`-DNAME=VALUE`); Wine:
  extra `./configure` options (`ntdll`) or extra `proton/*.patch` filenames
  (`ge-proton11-9`).
- `runner` selects GitHub-hosted `ubuntu-24.04-arm` by default. Select
  `namespace-profile-linux-arm64-8x16` when the Namespace app is enabled for
  this repository. Both use the same toolchain and compiler caches.
- `label`: free text for the run name, such as your lane name.

The kernel job uses the toolchain pins (LLVM, Rust, bindgen, pahole) from the
source tree's `.github/workflows/kernel-release.yml`, or the fleet defaults in
this workflow when the tree has none.

For the release build of the fleet configuration (with the QEMU module smoke
test), use `linux`'s own `kernel-release.yml` with `publish=none`;
`cloud-build.sh` does that with the `release` target.

## From the buildbox

`work/swarm/tools/cloud-build.sh` on the store dispatches a build, waits for it,
and downloads the artifact. Run it with `-h` for the options.

```sh
cloud-build.sh linux <sha|branch> kernel            # fleet config
cloud-build.sh linux <sha> kernel --config "defconfig asahi.config"
cloud-build.sh linux --src <worktree> kernel        # uncommitted changes too
cloud-build.sh mesa <sha|branch> mesa --fedora 44
```

A ref that is not on GitHub yet (a local commit or a dirty worktree, `--src`)
is pushed to a temporary `cloud-build/<sha12>` branch of the source repository,
which is deleted after the build. In `linux` that branch name triggers no
workflow.
