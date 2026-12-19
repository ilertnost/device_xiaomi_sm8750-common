# Xiaomi 15 (dada) common device tree

Common device tree, source patches and local manifests for the Xiaomi 15
(dada, SM8750). The patch set is shared by both branches:

- `lineage-24.0` — vanilla LineageOS 24;
- `evox-cnb` — Evolution X CinnamonBun.

Use `patches/dada-patches.xml` from the branch you are building.

## Patches

Changes to other projects are carried as `git format-patch` files under
`patches/<project>/`, where `<project>` is the project path with `/` replaced
by `_`. If the path itself contains an underscore (`external/rust/rutabaga_gfx`),
the directory has a `.project` file with the real path.

A project's patch numbers form one sequence; the patches are applied on top of
the project's manifest revision (`refs/remotes/m/*`) by `apply-patches.sh`.
Projects that already contain the patches are left alone, as are projects with
other local changes, which are reported instead. `repo sync` drops the applied
commits; the next `source build/envsetup.sh` applies them again.

`device/xiaomi/dada/vendorsetup.sh` runs the script on every
`source build/envsetup.sh` when `.repo/local_manifests/dada.xml` is the
patch-based `dada-patches.xml`.

### Layout

```
patches/
    apply-patches.sh
    dada-patches.xml
    <project>/NNNN-description.patch
```

| Project | Patches | Purpose |
|---|---:|---|
| `frameworks/av` | 2 | camera stream sizes, audiopolicy VoIP output |
| `frameworks/native` | 1 | SF protected client target for camera layers |
| `external/crosvm` | 2 | Android.bp visibility for vendor/platform |
| `external/rust/rutabaga_gfx` | 1 | Android.bp visibility |
| `packages/modules/Virtualization` | 1 | display client AIDL for the platform |
| `hardware/xiaomi` | 10 | fingerprint, MiSys, IR, powershare, sensors, touchfeature, Euicc |
| `hardware/qcom-caf/sm8750/display/hal` | 5 | getDisplayAttributes, xiaomi_rgb_notifier, panel size, display UAPI headers, SMMU proxy UAPI |
| `hardware/qcom-caf/sm8750/display/core` | 3 | getDisplayAttributes, light sensor, panel size |
| `hardware/qcom-caf/sm8750/display/intf` | 1 | display attributes by hardware composer |
| `frameworks/base` | 1 | aptX Adaptive mapped to the offload codec list |
| `platform_testing` | 1 | drop `BluetoothInstrumentationTests` from continuous tests |
| `vendor/qcom/opensource/interfaces` | 1 | btconfigstore HIDL visible to `com.android.bt` |
| `vendor/st/opensource/keymaster` | 1 | drop ST KeyMint/Weaver modules duplicated by Xiaomi ODM prebuilts |

30 patches in total.

### Applying the patches

Run these commands from the root of your Android source tree.

Automatically:

```bash
source build/envsetup.sh
```

Manually:

```bash
bash device/xiaomi/sm8750-common/patches/apply-patches.sh \
    device/xiaomi/sm8750-common/patches
```

The script:

- takes the base commit of every project from `refs/remotes/m/`;
- applies all patches of the project in a temporary index and compares the
  result with the working tree;
- leaves a tree that already matches alone;
- applies the patches with `git am` (author and date preserved) to a clean
  checkout of the base; when the full context does not match, retries with
  `-C1`;
- reports and leaves untouched anything else (local changes, unfinished
  am/rebase/merge/cherry-pick).

### Manifest

`dada-patches.xml` does not fork the framework projects: `frameworks/av`,
`frameworks/native`, the CAF display projects, `vendor/qcom/opensource/interfaces`,
`external/crosvm`, `external/rust/rutabaga_gfx` and
`packages/modules/Virtualization` come from the host manifest (LineageOS,
DerpFest, ...) and get the patches on top. The patches are generated against
LineageOS 24 / AOSP (state of 2026-12-15).

The manifest still lists the projects the host does not provide or that have
to be a specific tree:

- `hardware/xiaomi` — upstream LineageOS (`b520cc28`) plus the 10 patches;
- `vendor/qcom/opensource/crosvm-gunyah` — Qualcomm's qcrosvm launcher from
  `xiaomi-dada` (not in the host manifest, no local changes);
- `hardware/dolby` — `ilertnost` fork with HyperOS blobs;
- `packages/modules/Bluetooth` — `ilertnost` fork on top of AOSPA `calcite`
  with the 9 build fixes (`ilertnost/android_packages_modules_Bluetooth`,
  branch `lineage-24.0`).

Device/vendor changes are committed in their own trees (`device/xiaomi/dada`,
`device/xiaomi/sm8750-common`, `vendor/xiaomi/dada`, `vendor/xiaomi/sm8750-common`).

Switching to the patch-based manifest:

```bash
mv .repo/local_manifests/dada.xml .repo/local_manifests/dada.xml.bak
cp device/xiaomi/sm8750-common/patches/dada-patches.xml \
   .repo/local_manifests/dada.xml
repo sync -j4
source build/envsetup.sh
```

### Adding a patch

From the root of your Android source tree, commit the change locally, then
export it:

```bash
git -C frameworks/av format-patch -1 --no-signature --zero-commit \
    --output-directory device/xiaomi/sm8750-common/patches/frameworks_av
```

The number must be the next one in the project directory. If the project path
contains `_`, create a `.project` file next to the patches with the real path:

```bash
printf '%s\n' 'external/rust/rutabaga_gfx' \
    > device/xiaomi/sm8750-common/patches/external_rust_rutabaga_gfx/.project
```

Checks:

```bash
bash -n device/xiaomi/sm8750-common/patches/apply-patches.sh
for p in device/xiaomi/sm8750-common/patches/*/*.patch; do
    sed '/^$/q' "$p" | grep -q '^From: .* <.*>$' || echo "no From: $p"
done
```
