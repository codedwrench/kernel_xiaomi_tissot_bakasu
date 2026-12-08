This is a fork of
https://github.com/Evolution-X-Devices/kernel_xiaomi_tissot (cnb)

The goal is to add BakaSU (latest main), SUSFS (2.4.0) and NoMount (2.3.1).
- https://bakasu.org/
- https://gitlab.com/simonpunk/susfs4ksu/
- https://github.com/maxsteeel/nomount

And to overclock this device a little bit

### Sources for SUSFS patches

- https://github.com/SlamZDank/Aigis-Kernel-A32/
  - 0002-a32-kernel-hooks.patch (more of the BakaSU Documentation used here)
  - 0003-bakasu-kernel-hooks.patch
- https://gitlab.com/simonpunk/susfs4ksu/ (gki-android12-5.10)
- https://github.com/MetoisTaken/Lokum-Kernel_tissot/commit/5ea669370655a5300d82af835b3250edda9e92f2 (for overclock)
- https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/blob/mainline/Patches/Patch/susfs_patch_to_4.19.patch
