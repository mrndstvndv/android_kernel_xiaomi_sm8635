# Peridot GKI Kernel Build

**Date:** June 27, 2026
**Source:** LineageOS lineage-23.2 branch (android14-6.1)
**Version:** Linux 6.1.170

## Build Config
```
make ARCH=arm64 LLVM=1 gki_defconfig vendor/pineapple_GKI.config vendor/peridot_GKI.config
make -j2 ARCH=arm64 LLVM=1 Image
```

## What was built
- `arch/arm64/boot/Image` - GKI kernel image
- `.config` - Full merged kernel configuration

## AnyKernel3
Flashable zip at `peridot-gki-kernel.zip` (AnyKernel3 packaged)
