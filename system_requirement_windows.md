Windows 系统要求 {#tutorial_system_requirement_windows}
===============================

@tableofcontents

@prev_tutorial{tutorial_general_info}
@next_tutorial{tutorial_system_requirement_linux}

列出了在 Windows 上编译和运行该库的系统要求。

- 操作系统：Windows 7 或更高版本
- 编译器：MSVC 2019 或更高版本
- CMake 3.18 或更高版本
- Git（用于克隆库代码）
- 必要的依赖库（如 Boost 图形库、mypy、setuptools 等）

1. **安装 CMake**：下载并安装 [CMake](https://cmake.org/download/)。
   
2. **安装 Visual Studio（或 MinGW）**：
   - 如果使用 Visual Studio，请确保安装了 MSVC 工具链，建议使用 Visual Studio 2019 或更高版本。
   - 如果使用 MinGW，请下载并配置 [MinGW-w64](https://sourceforge.net/projects/mingw-w64/)。
   
3. **安装 Git**：下载并安装 [Git](https://git-scm.com/)，用于克隆代码。