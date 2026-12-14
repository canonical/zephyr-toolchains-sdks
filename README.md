# Zephyr Toolchain SDKs for Workshop

This is a **monorepository** of [Workshop](https://ubuntu.com/workshop/docs/)
SDKs that provide the Zephyr cross-compiler toolchains built from the
[zephyrproject-rtos/sdk-ng](https://github.com/zephyrproject-rtos/sdk-ng)
releases. Each subdirectory is a self-contained `sdkcraft` project that packages
one toolchain (or the SDK NG bundle) for a specific target architecture.

Every toolchain here needs the *companion* `zephyr-sdk-ng` SDK, which brings the
base directory tree structure for the toolchain installation directory

The base SDK is maintained separately in [`canonical/zephyr-sdk`](https://github.com/canonical/zephyr-sdk) and is **not**
part of this monorepo. Connect a toolchain from this repo to the base SDK to
target a specific architecture.

---

## Repository layout

Each directory is an independent SDK with its own `sdkcraft.yaml`, `README.md`,
`tests/`, and `renovate.json` is centralised at the repository root. All
toolchains track the same upstream `sdk-ng` release, so they are versioned and
released together (see [Versioning and branches](#versioning-and-branches)).

`zephyr-sdk-ng` is the SDK NG *bundle* (the minimal SDK NG distribution that
exposes the per-architecture toolchain mount points). The remaining directories
are the per-architecture toolchains:

| SDK directory | Target triple |
| --- | --- |
| [`zephyr-sdk-ng`](zephyr-sdk-ng/) | `sdk-ng bundle (minimal)` |
| [`zephyr-amd64-sdk`](zephyr-amd64-sdk/) | `x86_64-zephyr-elf` |
| [`zephyr-arc-sdk`](zephyr-arc-sdk/) | `arc-zephyr-elf` |
| [`zephyr-arc64-sdk`](zephyr-arc64-sdk/) | `arc64-zephyr-elf` |
| [`zephyr-arm-sdk`](zephyr-arm-sdk/) | `arm-zephyr-eabi` |
| [`zephyr-arm64-sdk`](zephyr-arm64-sdk/) | `aarch64-zephyr-elf` |
| [`zephyr-microblazeel-sdk`](zephyr-microblazeel-sdk/) | `microblazeel-zephyr-elf` |
| [`zephyr-mips-sdk`](zephyr-mips-sdk/) | `mips-zephyr-elf` |
| [`zephyr-nios2-sdk`](zephyr-nios2-sdk/) | `nios2-zephyr-elf` |
| [`zephyr-riscv64-sdk`](zephyr-riscv64-sdk/) | `riscv64-zephyr-elf` |
| [`zephyr-sparc-sdk`](zephyr-sparc-sdk/) | `sparc-zephyr-elf` |
| [`zephyr-xtensa-amd-acp-6-0-adsp-sdk`](zephyr-xtensa-amd-acp-6-0-adsp-sdk/) | `xtensa-amd_acp_6_0_adsp_zephyr-elf` |
| [`zephyr-xtensa-dc233c-sdk`](zephyr-xtensa-dc233c-sdk/) | `xtensa-dc233c_zephyr-elf` |
| [`zephyr-xtensa-espressif-esp32-sdk`](zephyr-xtensa-espressif-esp32-sdk/) | `xtensa-espressif_esp32_zephyr-elf` |
| [`zephyr-xtensa-espressif-esp32s2-sdk`](zephyr-xtensa-espressif-esp32s2-sdk/) | `xtensa-espressif_esp32s2_zephyr-elf` |
| [`zephyr-xtensa-espressif-esp32s3-sdk`](zephyr-xtensa-espressif-esp32s3-sdk/) | `xtensa-espressif_esp32s3_zephyr-elf` |
| [`zephyr-xtensa-intel-ace15-mtpm-sdk`](zephyr-xtensa-intel-ace15-mtpm-sdk/) | `xtensa-intel_ace15_mtpm_zephyr-elf` |
| [`zephyr-xtensa-intel-ace30-ptl-sdk`](zephyr-xtensa-intel-ace30-ptl-sdk/) | `xtensa-intel_ace30_ptl_zephyr-elf` |
| [`zephyr-xtensa-intel-tgl-adsp-sdk`](zephyr-xtensa-intel-tgl-adsp-sdk/) | `xtensa-intel_tgl_adsp_zephyr-elf` |
| [`zephyr-xtensa-mtk-mt8195-adsp-sdk`](zephyr-xtensa-mtk-mt8195-adsp-sdk/) | `xtensa-mtk_mt8195_adsp_zephyr-elf` |
| [`zephyr-xtensa-nxp-imx-adsp-sdk`](zephyr-xtensa-nxp-imx-adsp-sdk/) | `xtensa-nxp_imx_adsp_zephyr-elf` |
| [`zephyr-xtensa-nxp-imx8m-adsp-sdk`](zephyr-xtensa-nxp-imx8m-adsp-sdk/) | `xtensa-nxp_imx8m_adsp_zephyr-elf` |
| [`zephyr-xtensa-nxp-imx8ulp-adsp-sdk`](zephyr-xtensa-nxp-imx8ulp-adsp-sdk/) | `xtensa-nxp_imx8ulp_adsp_zephyr-elf` |
| [`zephyr-xtensa-nxp-rt500-adsp-sdk`](zephyr-xtensa-nxp-rt500-adsp-sdk/) | `xtensa-nxp_rt500_adsp_zephyr-elf` |
| [`zephyr-xtensa-nxp-rt600-adsp-sdk`](zephyr-xtensa-nxp-rt600-adsp-sdk/) | `xtensa-nxp_rt600_adsp_zephyr-elf` |
| [`zephyr-xtensa-nxp-rt700-hifi1-sdk`](zephyr-xtensa-nxp-rt700-hifi1-sdk/) | `xtensa-nxp_rt700_hifi1_zephyr-elf` |
| [`zephyr-xtensa-nxp-rt700-hifi4-sdk`](zephyr-xtensa-nxp-rt700-hifi4-sdk/) | `xtensa-nxp_rt700_hifi4_zephyr-elf` |
| [`zephyr-xtensa-sample-controller-sdk`](zephyr-xtensa-sample-controller-sdk/) | `xtensa-sample_controller_zephyr-elf` |
| [`zephyr-xtensa-sample-controller32-sdk`](zephyr-xtensa-sample-controller32-sdk/) | `xtensa-sample_controller32_zephyr-elf` |

---

## Versioning and branches

Branches come in three kinds:

| Branch | Kind | Toolchain source | Store track |
|---|---|---|---|
| `main` | latest upstream | the newest released `sdk-ng` tarballs | `latest/<risk>` by manual dispatch only (`edge`, `beta`, `candidate`) |
| `0.16.9`, `0.17.4`, `1.0.1` | upstream (`X.Y.Z`) | `sdk-ng` release tarballs of that version | `<branch>` |
| `24.04`, `26.04`, `26.10` | Canonical (`YY.MM`) | `~arctic-tern/zephyr-toolchain-<branch>` PPA | `<branch>.0` |

`main` follows the most recent `sdk-ng` release (Renovate keeps it current). When
a line needs a specific `sdk-ng` version, an upstream branch named after that
version is cut from `main` and stays pinned to it.

A Canonical branch is cut from the upstream branch of the `sdk-ng` version it
uses and contains it as an ancestor (`0.16.9` in `24.04`, `1.0.1` in `26.04` and
`26.10`). What it adds on top is the PPA source. Upstream changes
reach a Canonical line by merge. Canonical lines do not depend on each other, so
a newer `sdk-ng` version can go to one line only. History is never rewritten.

Every SDK on a branch shares one `version:`: the upstream `sdk-ng` version. On a
Canonical branch it is the upstream version the PPA package was built from,
because the build looks the package up with `startswith(version + "-")`.

The [`reusable-guard.yml`](https://github.com/canonical/zephyr-toolchains-sdks/blob/main/.github/workflows/reusable-guard.yml) workflow runs
in the build workflow on every pull request and in the upload workflow before any
upload. It fails when an
upstream branch or `main` mentions `launchpad.net` or `arctic-tern` in an
`sdkcraft.yaml`, hook or shell script, when a Canonical branch mentions any PPA
other than its own, and on any other branch name.

### Layout differs by `sdk-ng` major version

| | `0.x` (`0.16.9`, `0.17.4`) | `1.x` (`1.0.1`, `main`) |
| --- | --- | --- |
| Toolchain asset | `toolchain_linux-x86_64_<triple>.tar.xz` | `toolchain_gnu_linux-x86_64_<triple>.tar.xz` |
| Mount point in `zephyr-sdk-ng` | `$SDK/zephyr-sdk/<triple>` | `$SDK/zephyr-sdk/gnu/<triple>` |
| `zephyr-nios2-sdk` | present | removed (no upstream asset) |

Because of this, merging one version branch into another conflicts in every SDK.
Use the cherry-pick procedure below to carry a change across versions.

### Working with branches

Merge pull requests that link or forward-port Canonical branches with a **merge
commit**. A squash or rebase creates a new commit and breaks the ancestry.

**Linking a new Canonical branch (one time).** Cut the branch from the existing
PPA-based tree, then record the upstream branch with
`git merge -s ours <upstream>`. A normal merge would fast-forward and replace the
PPA content with upstream content. Check afterwards that
`git diff <old tip> HEAD -- '*/sdkcraft.yaml'` is empty.

**Forward-porting an upstream change into a Canonical branch.**

```bash
git switch -c forward-port/1.0.1-into-26.04 origin/26.04
git merge --no-ff origin/1.0.1
```

If the toolchain source block conflicts, keep the Canonical (PPA) side. If the
upstream change bumps `version:`, wait until the PPA has published that version.
Open the pull request against `26.04`.

**Changes that apply to every version** (for example a new `build-base`). Open a
pull request against `main` and squash-merge it, then cherry-pick the resulting
commit onto each branch that needs it and open one pull request per branch:

```bash
sha=<squash commit on main>
for b in 1.0.1 0.17.4 0.16.9 24.04 26.04 26.10; do
  git switch -c "port/$b" "origin/$b" \
    && git cherry-pick -x "$sha" \
    && git push origin "port/$b" \
    || { echo "resolve $b by hand"; break; }
  git switch -
done
```

A conflict usually means a version-specific difference (see the layout table).
Resolve it on that branch before continuing with the next one.

Renovate runs on `main` and on the upstream branches, not on Canonical branches.
It opens one grouped pull request per branch that bumps every SDK to the matching
`sdk-ng` release.

---

## Continuous integration

The CI logic lives once, in reusable workflows on `main`. Every branch carries only two thin
caller workflows that own the triggers and call the reusable ones by path and ref
(`canonical/zephyr-toolchains-sdks/.github/workflows/<file>@main`):

| On every branch | Calls, on `main` | Runs on |
| --- | --- | --- |
| [`build.yml`](.github/workflows/build.yml) | [`reusable-build.yml`](https://github.com/canonical/zephyr-toolchains-sdks/blob/main/.github/workflows/reusable-build.yml) | Pull requests |
| [`upload.yml`](.github/workflows/upload.yml) | [`reusable-upload.yml`](https://github.com/canonical/zephyr-toolchains-sdks/blob/main/.github/workflows/reusable-upload.yml) | Push, manual run |

[`reusable-guard.yml`](https://github.com/canonical/zephyr-toolchains-sdks/blob/main/.github/workflows/reusable-guard.yml) is called by both.

The workflows in [`.github/workflows`](.github/workflows) discover the SDK
directories dynamically, so **adding or removing a toolchain requires no
workflow changes** — the `zephyr-sdk` base SDK is the only directory excluded.

- [`build.yml`](.github/workflows/build.yml) — on a pull request against a
  branch listed above, runs the guard, discovers the SDK directories that
  changed and runs `sdkcraft pack` (plus `sdkcraft test`) for each of them as a
  build matrix. Shared changes (CI or `renovate.json`) rebuild every SDK.
- [`upload.yml`](.github/workflows/upload.yml) — on a push to an upstream
  (`X.Y.Z`) or Canonical (`YY.MM`) branch that changes a `zephyr-*/` directory
  (or a manual `workflow_dispatch`), runs the guard, then builds and uploads
  **every** SDK. A push that touches only CI, the README or `renovate.json`
  uploads nothing. It fans out over the
  directories and calls the shared
  [`canonical/sdkcraft-actions`](https://github.com/canonical/sdkcraft-actions)
  `upload.yml` reusable workflow with a per-directory `subdirectory` input,
  releasing each SDK to the track named after the branch it runs from:
  `<branch>` (upstream) or `<branch>.0` (Canonical). A push publishes at
  `stable`. A manual run from the Actions tab picks a risk (`edge`, `beta` or
  `candidate`) instead. `main` never uploads on push; run the workflow
  manually from `main` to release every SDK to `latest/<risk>`.
- [`renovate.yml`](.github/workflows/renovate.yml) /
  [`renovate-check.yml`](.github/workflows/renovate-check.yml) — run Renovate
  and validate the root `renovate.json`.

---

## Dependency updates (Renovate)

A single [`renovate.json`](renovate.json) at the repository root governs the
whole monorepo. Its custom managers scan in **every** subdirectory
the inline `version: "…"` field of each `sdkcraft.yaml`,
resolving each against `zephyrproject-rtos/sdk-ng` GitHub releases. Updates are
grouped into one pull request per base branch. `main` takes the newest release;
`packageRules` constrain each upstream branch to its release line
(`0.17.*` → `^0.17.`, `1.0.*` → `^1.0.`, `0.16.*` → `^0.16.`).
The base `zephyr-sdk` directory is excluded via `ignorePaths`.

---

## Adding a new toolchain SDK

1. Create a new `zephyr-<target>-sdk/` directory containing a `sdkcraft.yaml`
   (with an inline `version:` field), a `README.md`, and a `tests/` directory.
2. Point the toolchain part at the matching `sdk-ng` release asset, for example
   on `main` and the `1.x` branches:

   ```yaml
   parts:
     toolchain:
       plugin: dump
       source: https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v${CRAFT_PROJECT_VERSION}/toolchain_gnu_linux-x86_64_<target>.tar.xz
       source-type: tar
   ```

   The `0.x` branches use `toolchain_linux-x86_64_<target>.tar.xz` (see
   [Layout differs by `sdk-ng` major version](#layout-differs-by-sdk-ng-major-version)).
   Also add the matching plug to `zephyr-sdk-ng/sdkcraft.yaml`.

3. CI and Renovate pick the directory up automatically on the next run. No
   workflow or `renovate.json` edits are required.

---

## Reference workshop

A minimal workshop that connects the base SDK, the SDK NG bundle, and the `arm`
toolchain from this repo:

```yaml
# workshop.yaml
name: zephyr-firmware
base: ubuntu@24.04
sdks:
  - name: uv
    channel: latest/stable
  - name: zephyr
    channel: 4.4/stable
  - name: zephyr-sdk-ng
    channel: 26.04.0/stable
  - name: zephyr-arm
    channel: 26.04.0/stable
connections:
  - plug: zephyr:sdk-ng
    slot: zephyr-sdk-ng:sdk-ng
  - plug: zephyr-sdk-ng:arm
    slot: zephyr-arm:toolchain
  - plug: zephyr:venv
    slot: uv:venv
```

See each SDK's own `README.md` for target-specific details and the
[base Zephyr SDK README](https://github.com/canonical/zephyr-sdk) for the full
firmware build workflow.

---

## Documentation and guidance

- [Zephyr official documentation](https://docs.zephyrproject.org/latest/)
- [Workshop documentation](https://ubuntu.com/workshop/docs/)

---

## Community and support

- Zephyr community: [Zephyr GitHub](https://github.com/zephyrproject-rtos/zephyr)
- Zephyr community forum: [Zephyr Discord](https://chat.zephyrproject.org/)
- Workshop forum: [Discourse](https://discourse.ubuntu.com/)
- Please review our
  [Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct) before
  participating.

---

## Contributions

All contributions, including code, documentation updates, and issue reports,
are welcome!

- See each SDK's `CONTRIBUTING.md` for guidelines.
- Open issues or pull requests on the official repository.

---

## License and copyright

Copyright 2025 Canonical Ltd.

The Zephyr RTOS and the Zephyr SDK toolchains are licensed under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
