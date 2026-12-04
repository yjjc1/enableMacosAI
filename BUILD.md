# 从源码编译 RegionSpoof.kext

这个 fork 已将源码目标改为 `TA/A`，但仓库自带的 `RegionSpoof.kext` 仍是上游预编译包，不能直接安装。
**首次安装前必须在目标 Mac 上重编**；安装器会检查内嵌版本标记并拒绝旧包。之后换 macOS 大版本、或修改源码时也需要重编。
前提:装好 Command Line Tools(`xcode-select --install`)。在仓库根目录执行:

```bash
SDK="$(xcrun --show-sdk-path)"
KH="$SDK/System/Library/Frameworks/Kernel.framework/Headers"

# 1) 编译 kext 主体
xcrun clang++ -arch arm64e -isysroot "$SDK" -I"$KH" \
  -DKERNEL -DKERNEL_PRIVATE -DDRIVER_PRIVATE -DAPPLE -DNeXT \
  -fno-builtin -fno-common -fapple-kext -mkernel \
  -std=c++17 -fno-rtti -fno-exceptions -fno-stack-protector -O2 \
  -c src/RegionSpoof.cpp -o /tmp/RegionSpoof.o

# 2) 编译 kmod 入口（提供链接必需的 _kmod_info 符号）
xcrun clang -arch arm64e -isysroot "$SDK" -I"$KH" \
  -DKERNEL -DKERNEL_PRIVATE -DAPPLE \
  -fno-builtin -fno-common -fapple-kext -mkernel -O2 \
  -c src/kmod_info.c -o /tmp/kmod_info.o

# 3) 链接
xcrun clang++ -arch arm64e -isysroot "$SDK" -nostdlib -fapple-kext \
  -Xlinker -kext -lkmod -lkmodc++ -lcc_kext \
  -o /tmp/RegionSpoof /tmp/RegionSpoof.o /tmp/kmod_info.o

# 4) 组装 bundle + ad-hoc 签名 + 改属主
rm -rf RegionSpoof.kext
mkdir -p RegionSpoof.kext/Contents/MacOS
cp src/Info.plist   RegionSpoof.kext/Contents/Info.plist
cp /tmp/RegionSpoof RegionSpoof.kext/Contents/MacOS/RegionSpoof
sudo codesign -f -s - RegionSpoof.kext
sudo chown -R 0:0 RegionSpoof.kext
```

编好后先核对目标标记，再用 `sudo ./install.sh` 安装(安装 / 验证 / 卸载见 [README](README.md))：

```bash
/usr/bin/strings RegionSpoof.kext/Contents/MacOS/RegionSpoof | /usr/bin/grep -F 'RegionSpoof: region-info=TA/A'
```

应能看到 `TA/A`。未重编的旧包会被安装器拦下。

> 说明:`-fapple-kext -mkernel` 走 kext 专用 ABI;`-lkmod -lkmodc++ -lcc_kext` + `-Xlinker -kext`
> 是 kext 必需的链接库。`codesign -s -` 是 ad-hoc 签名(因此**必须 Permissive / 完整关 SIP** 才能加载;
> 想在 SIP-on 下用,把 `-s -` 换成你的 Developer-ID,并走 Reduced Security)。

# 编译 perapp-zh 的系统设置代理（可选）

仓库自带预编译的 `perapp-zh/SettingsZH.app` 与 `perapp-zh/lshandler`（arm64，ad-hoc 签名）。
只有想自行审计 / 修改时才需要重编（同样需要 Command Line Tools）：

```bash
cd perapp-zh
mkdir -p SettingsZH.app/Contents/MacOS
swiftc -O -target arm64-apple-macos14.0 -o SettingsZH.app/Contents/MacOS/SettingsZH settings-zh-agent.swift
cp SettingsZH-Info.plist SettingsZH.app/Contents/Info.plist
codesign -f -s - SettingsZH.app
swiftc -O -target arm64-apple-macos14.0 -o lshandler lshandler.swift
```

> `-target` 不能省：beta 工具链默认把二进制的最低系统版本设成 SDK 版本，可能比当前系统还新，
> LaunchServices 会以 `-10825` 拒绝启动。`perapp-zh.sh settings` 在缺预编译文件时也会用同样的命令自动编译。
