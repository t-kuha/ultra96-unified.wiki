## 

- PetaLinux rootfs:

  - __Before 2018.3__: Add ``IMAGE_INSTALL_append = " fuse-exfat"`` to __petalinux/project-spec/meta-user/recipes-core/images/petalinux-image-full.bbappend__
  - __After 2019.2__: Add ``CONFIG_fuse-exfat`` to __petalinux/project-spec/meta-user/conf/user-rootfsconfig__

  - Enable __fuse-exfat__ via ``petalinux-config -c rootfs`` command

- Linux Kernel:

  - Enable __CONFIG_FUSE_FS__ option in Linux Kernel
