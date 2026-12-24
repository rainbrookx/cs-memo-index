# Windows 开发环境：C、C++.md

## Step 1 - 安装 MSYS2

安装 MSYS2 完成后，如果需要可以配置镜像源。启动 `MSYS2 UCRT64`，执行命令：

```bash
pacman -Sy && pacman -Syu
pacman -S mingw-w64-ucrt-x86_64-toolchain
```

## Step 2 - 安装 vcpkg

[教程：在 Visual Studio Code 中通过 CMake 安装和使用包](https://learn.microsoft.com/zh-cn/vcpkg/get_started/get-started-vscode)

需要指定 triplet，vcpkg 默认用了 `x64-windows`，它依赖 Visual Studio；当前教程编译器是 MSYS2 UCRT64 的 MinGW，所以要改成 `x64-mingw-dynamic`，并且把 host triplet 也设成 MinGW。

```pwsh
# 以这种方式设置环境变量只会影响当前终端会话。 若要使这些更改在所有会话中永久存在，请通过“Windows 环境变量”面板进行设置。
$env:VCPKG_DEFAULT_TRIPLET = "x64-mingw-dynamic"
$env:VCPKG_DEFAULT_HOST_TRIPLET = "x64-mingw-dynamic"
```

### 经典模式

```pwsh
vcpkg install fmt
```
