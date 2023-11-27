
## 版本支持情况

理论上支持 [OpenWrt](https://openwrt.org/) 和 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 所有版本

测试过的版本

- immortalwrt/imagebuilder:x86-64-openwrt-23.05.1
- immortalwrt/imagebuilder:x86-64-openwrt-23.05.0-rc2
- openwrtorg/imagebuilder:x86-64-22.03.3
- openwrt/imagebuilder:rockchip-armv8-22.03.3 (R2S)
- immortalwrt/imagebuilder:rockchip-armv8-openwrt-21.02.4 (R2S)
- immortalwrt/imagebuilder:x86-64-openwrt-21.02.5

Nanopi 系列推荐使用 ImmortalWrt，因为其对 R2S 的优化更好，比如内存，ImmortalWrt  打了 [DMC patch](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/rockchip/patches-5.15/806-arm64-dts-rockchip-enable-dmc-for-rk3328-boards.patch)，OpenWrt 没有

## 避免生成不需要的格式

比如只需要 squashfs-combined-efi.img.gz 格式，则可以把其他的都关掉，在 .env 中添加如下

```
CONFIG_TARGET_ROOTFS_EXT4FS=n
CONFIG_QCOW2_IMAGES=n
CONFIG_ISO_IMAGES=n
CONFIG_TARGET_IMAGES_PAD=n
CONFIG_VDI_IMAGES=n
CONFIG_VMDK_IMAGES=n
CONFIG_VHDX_IMAGES=n
CONFIG_GRUB_IMAGES=n
CONFIG_GRUB_CONSOLE=n
```