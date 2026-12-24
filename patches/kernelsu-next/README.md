# KernelSU-Next driver patches

The `msm8998-oneplus-k` kernel builds the KernelSU-Next driver from an external
checkout that the tree reaches through the gitignored `drivers/kernelsu`
symlink, so driver sources are not committed here. What the tree does require
is the glue below: the SUSFS integration the driver lacks at the pinned commit.

## Status

This integration is provisional and experimental. Local device validation does
not establish upstream support for this KernelSU-Next and SUSFS pairing: neither
the driver glue nor the 4.19 SUSFS host implementation is certified by
KernelSU-Next or by the SUSFS project.

## Provenance

- Driver: <https://github.com/KernelSU-Next/KernelSU-Next>, canonical
  `legacy` history, pinned at
  `e5f5ec998de88b9fc43c62cff8f7ae12d3f4800a`. This driver declares supercall
  UAPI 6. The released `v3.4.2` manager and ksud use UAPI 5 and are incompatible
  with this driver. Use a matching UAPI-6 manager and daemon before deploying
  this kernel. Always clone the canonical repository, never a fork.
- Glue: `0001-susfs-glue.patch` - 10 files, +250 lines, 94 deletions: the
  SUSFS Kconfig block, the init and setuid hooks, the SID caches, the supercall
  dispatch, and the `sepolicy.c` insert paths. It is the single record of the
  driver adaptation; no copy is kept under `drivers/`.
- Clean guard: `0002-kbuild-guard-hook-check.patch` - 1 file: skip the
  hook-presence error when `CONFIG_KSU` is unset, because the kernel clean
  target includes `Kbuild` without loading `.config`; a build with
  `CONFIG_KSU=y` still fails unless a hook is selected.

## Userspace compatibility

The daemon checks the kernel supercall UAPI before post-fs-data, services and
boot-completed processing. A mismatch prevents those stages from running.
Updating the kernel alone does not update the installed daemon.

The upstream userspace revision
`b810f4c6e78bbde8fba7a5f5d2d9c609634092ab` declares UAPI 6. It is a candidate
for compatibility testing. Its manager signature, daemon installation and
runtime behavior require separate validation.

This legacy driver includes preinit sources, but the manual-hook integration
does not establish support for the preinit runner or the symbol-lookup ioctl.
Verify those capabilities independently before relying on them.

## Kernel coupling

The patch requires a kernel at or after `d1575e817b6` ("selinux: accept caller
`gfp` for policy inserts"). That commit threads an explicit `gfp_t` through
`hashtab_insert()` and the avtab insert helpers, so the prototypes are four
arguments (`security/selinux/ss/hashtab.h`, `avtab.h`). The patch's `sepolicy.c`
insert sites pass `GFP_ATOMIC`, because KernelSU mutates the live policy with
the policy rwlock write side held, which disables preemption for the whole run.
The policy-copy path passes `GFP_KERNEL`, because that copy runs where sleeping
is allowed. On an older kernel this patch does not build (three-argument calls
against the four-argument prototypes), and the pre-`d1575e817b6` shape
reintroduces
`sleeping function called from invalid context` at
`security/selinux/ss/hashtab.c:47`. The two sides travel together: the kernel
commit alone leaves the driver without its matching adaptation, and the patch
alone lands on a tree that cannot hold it.
- SUSFS host implementation: the `susfs: backport v2.3.0 kernel-side support
  for 4.19` commit of this branch. It is a third-party adaptation for non-GKI
  kernels, adapted from `JackA1ltman/NonGKI_Kernel_Build_2nd` at `dcd7896`,
  file `Patches/Patch/susfs_patch_to_4.19.patch`; as that commit records, it
  is "not a simonpunk non-GKI release and not an upstream-certified pairing
  with KernelSU-Next". The canonical SUSFS project source is
  <https://github.com/simonpunk/susfs4ksu>, whose `kernel-4.19` branch stops at
  v1.5.5 and cannot supply the v2 API.

## Why the host adaptation is a prerequisite

The glue calls the SUSFS v2 host API (`susfs_init`, `susfs_extra_works`,
`susfs_start_sdcard_monitor_fn`, `susfs_add_sus_path_loop`, `SUSFS_MAGIC`,
`susfs_enable_log`). Only the v2.3.0 backport in this tree defines those, so a
tree without it cannot link the glued driver; the patch is meaningful only
together with that commit.

## Preparation

Run from the kernel tree root, on a clean tree with no `KernelSU-Next` checkout.

```sh
set -eu

test ! -e KernelSU-Next
git clone https://github.com/KernelSU-Next/KernelSU-Next.git KernelSU-Next
git -C KernelSU-Next checkout --detach \
    e5f5ec998de88b9fc43c62cff8f7ae12d3f4800a

test "$(git -C KernelSU-Next rev-parse HEAD)" = \
    e5f5ec998de88b9fc43c62cff8f7ae12d3f4800a

test -z "$(git -C KernelSU-Next status --porcelain)"

(cd patches/kernelsu-next && sha256sum -c SHA256SUMS)

for patch in patches/kernelsu-next/0001-susfs-glue.patch \
             patches/kernelsu-next/0002-kbuild-guard-hook-check.patch
do
    git -C KernelSU-Next apply --check "$PWD/$patch"
    git -C KernelSU-Next apply "$PWD/$patch"
done

git -C KernelSU-Next -c diff.suppressBlankEmpty=true \
    diff --binary -- kernel/Kbuild |
    cmp - patches/kernelsu-next/0002-kbuild-guard-hook-check.patch
git -C KernelSU-Next diff --binary -- . ':(exclude)kernel/Kbuild' |
    cmp - patches/kernelsu-next/0001-susfs-glue.patch

if [ ! -e drivers/kernelsu ] && [ ! -L drivers/kernelsu ]; then
    ln -s ../KernelSU-Next/kernel drivers/kernelsu
fi

test "$(readlink -f drivers/kernelsu)" = \
    "$(readlink -f KernelSU-Next/kernel)"
```

Build separately:

```sh
~/scripts/build_kernel -s msm8998-4-19 -b msm8998-oneplus-k -k -p
```

Tagged builds substitute the selected `msm8998-oneplus-k-*` tag for the branch
argument. The sanctioned build does not apply the glue itself: `build_kernel`
only adds `KSU_DEFINED=1` to the make variables and never clones, resets, or
patches the driver checkout, so a prepared checkout is an input to the build,
not something the build produces.
