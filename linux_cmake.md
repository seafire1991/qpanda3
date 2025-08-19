Linux 编译环境配置 {#tutorial_linux_cmake}
=================================================

@tableofcontents

@prev_tutorial{tutorial_windows_cmake}
@next_tutorial{tutorial_faq}

1. 打开终端，进入 QPanda3 的根目录。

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
   make
   ```