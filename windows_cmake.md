Windows 编译环境配置 {#tutorial_windows_cmake}
=================================================

@tableofcontents

@prev_tutorial{tutorial_system_requirement_linux}
@next_tutorial{tutorial_linux_cmake}

在 Windows 上，您可以使用 CMake 来配置并生成编译文件。

1. 打开 **命令提示符** 或 **PowerShell**，然后进入 QPanda3 的根目录。

2. 创建构建目录：

   ```bash
   mkdir build
   cd build
   ```

3. 使用 CMake 配置项目：

    ```bash
    cmake ..
    ```

4. 编译项目：

    ```bash
    cmake --build . --config Release
    ```