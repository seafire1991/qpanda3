量子信息 {#tutorial_quantum_information}
=============================================================================

[TOC]

@prev_tutorial{tutorial_variational_quantum_circuit}
@next_tutorial{tutorial_hamiltonian}

-------------------------------------------------------------------------------------------------------------------------------

# 量子信息

在当前版本中，QPanda3 提供了量子信息的抽象和模拟，例如量子态和量子通道，并提供了一些工具以便于研究人员分析和处理相关信息。

## 量子态

在量子力学中，量子态是一个基本概念，用来描述量子系统的状态。量子系统的状态可以通过两种主要方式来表示：态矢量和密度矩阵。

## 量子通道

在量子信息和量子计算领域，量子通道是量子系统可能经历的变换的数学表示。它们对于描述量子态的演化、量子信息的传输以及各种量子操作至关重要。在当前版本中，QPanda3 通过五个类实现了五种量子通道的表示—Kraus、Choi、SuperOp、Chi 和 PTM。

## 分析工具

在当前版本中，QPanda3 提供了计算海林格距离、海林格散度和 KL 散度的工具。

## 其他

QPanda3 提供了 Unitary 类来获取对应量子线路 QCircuit 的酉矩阵。

QPanda3 使用 Matrix 类提供了一个复数矩阵的抽象，支持获取转置矩阵、伴随矩阵和 L2 范数的功能。

- @subpage tutorial_table_of_content_QI_QuantumState - %QPanda3 量子态
- @subpage tutorial_table_of_content_QI_QuantumChannel - %QPanda3 量子通道
- @subpage tutorial_table_of_content_QI_QuantumAnalysis - %QPanda3 量子分析
- @subpage tutorial_table_of_content_QI_Unitary  - %QPanda3 酉矩阵
- @subpage tutorial_table_of_content_QI_Matrix  - %QPanda3 矩阵