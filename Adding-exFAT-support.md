## Before 2018.3

- PetaLinux rootfs

  - Add ``IMAGE_INSTALL_append = " fuse-exfat"`` to __petalinux/project-spec/meta-user/recipes-core/images/petalinux-image-full.bbappend__

  - Enable __fuse-exfat__ via ``petalinux-config -c rootfs`` command

- Kernel

  - Enable __CONFIG_FUSE_FS__ option in Linux Kernel

***

## After 2019.2
