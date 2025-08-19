Linux 系统要求 {#tutorial_system_requirement_linux}
=============================

@tableofcontents

@prev_tutorial{tutorial_system_requirement_windows}
@next_tutorial{tutorial_windows_cmake}

列出了在 Linux 上编译和运行该库的系统要求。

- 操作系统：Ubuntu 20.04 或更高版本（其他 Linux 发行版也适用，可能需要不同的包管理器）
- 编译器：GCC 9.0 或更高版本，或 Clang
- CMake 3.18 或更高版本
- Git（用于克隆库代码）
- 必要的依赖库（如 Boost 图形库、mypy、setuptools 等）

1. **安装 CMake**：
   在终端中执行以下命令以安装 CMake：
   
   ```bash
   sudo apt update
   sudo apt install cmake
   ```

2. **安装 GCC 或 Clang**：安装 GCC（假设使用 Ubuntu）：

    ```bash
    sudo apt install build-essential
    ```

3. **安装 Git**
   
    ```bash
    sudo apt install git
    ```