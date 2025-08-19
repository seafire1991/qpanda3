常见问题与解答 {#tutorial_faq}
======================================

@tableofcontents

@prev_tutorial{tutorial_linux_cmake}

**Q1: 如果在编译过程中遇到错误提示“Boost 库未找到”，该怎么办？**

A1: 请确保 Boost 库已正确安装，并且 CMake 可以找到它。使用 b2.exe 安装 Boost 时，指定安装路径并将该路径添加到环境变量 PATH 中，示例如下：

```bash
b2.exe --with-graph install --prefix=D:\boost_1_86_0
```

您需要将 `D:\boost_1_86_0` 添加到环境变量 PATH 中。

**Q2: 如果在编译过程中遇到错误，提示 `--include-docstrings` 参数无法识别，怎么办？**

A2: 这是由于 mypy 版本过低导致的，需要重新安装。可以使用以下命令更新 mypy：

```bash
pip uninstall mypy
pip install mypy==1.14.0
```