# Windows 开发C、C++ 最佳实践

## 构建、编译

- MSYS2 提供的 UCRT64
- CMake + Ninja （不建议用 make）

## 依赖管理

- vcpkg （微软）
- Conan （JFrog）：在 UCRT64 终端里通过 pacman 安装 Conan，无需额外配置 Python 环境
- MSYS2 pacman （库版本受 MSYS2 仓库限制）
- CMake FetchContent（从 Git 拉取源码并编译）

## 代码编辑

- Visual Studio Code、C/C++ 插件（推荐 UCRT64）
