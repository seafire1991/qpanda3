算子 {#tutorial_operator}  
=============================================================================  

[TOC]  

@prev_tutorial{tutorial_quantum_visualization}  
@next_tutorial{tutorial_table_of_content_PauliOperator}  

-------------------------------------------------------------------------------------------------------------------------------  

# 算子 

在量子领域，算子是一个核心概念，用于表示对物理量的测量或变换的数学操作。算子不仅是解析和计算量子系统特性的关键工具，同时也是量子力学理论形成和发展的基石。  

## 泡利算子 

在本版本中，`QPanda3` 使用 `PauliOperator` 类来模拟基本的泡利算子及其组合。`PauliOperator` 兼容 `QPanda2` 风格的构造方式和 `Qiskit` 风格的构造方式，并支持加法、减法、标量乘法、乘法以及张量积运算。此外，它还支持计算量子程序在指定泡利算子的量子系统上的期望值。  

- @subpage tutorial_table_of_content_PauliOperator - %QPanda3 泡利算子