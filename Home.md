
### 环境变量

```bash
#选择要使用的 module
MODULES="daed daed-as-default"
```
### 可选软件列表

- <https://github.com/vernesong/OpenClash>
- <https://github.com/MetaCubeX/Clash.Meta>
- <https://github.com/jerrykuku/luci-theme-argon>
- <https://github.com/daeuniverse/daed>
- <https://github.com/xiaorouji/openwrt-passwall>


### 版本支持情况
支持 [OpenWrt](https://openwrt.org/) 和 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 所有版本 

测试过的版本

- immortalwrt/imagebuilder:x86-64-openwrt-23.05.0-rc2
- openwrtorg/imagebuilder:x86-64-22.03.3
- openwrtorg/imagebuilder:rockchip-armv8-22.03.3 (R2S)
- immortalwrtorg/imagebuilder:rockchip-armv8-openwrt-21.02.4 (R2S)
- immortalwrtorg/imagebuilder:x86-64-openwrt-21.02.5

Nanopi 系列推荐使用 ImmortalWrt，因为其对 R2S 的优化更好，比如内存，ImmortalWrt  打了 [DMC patch](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/rockchip/patches-5.15/806-arm64-dts-rockchip-enable-dmc-for-rk3328-boards.patch)，OpenWrt 没有
