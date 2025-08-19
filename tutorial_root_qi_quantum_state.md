量子态 {#tutorial_table_of_content_QI_QuantumState}  
=============================================================================  

[TOC]  

@prev_tutorial{tutorial_variational_quantum_circuit}  
@next_tutorial{tutorial_table_of_content_QI_DensityMatrix}  

-------------------------------------------------------------------------------------------------------------------------------  

# 量子态  

在量子力学中，量子态是描述量子系统状态的基本概念。量子系统的状态主要可以用两种方式表示：<strong>态矢量（State Vector）</strong>和<strong>密度矩阵（Density Matrix）</strong>。  


## 密度矩阵

密度矩阵是量子力学中的一个重要概念，特别适用于描述系统与环境相互作用时的量子态。在本节中，QPanda3 使用 `DensityMatrix` 类来模拟密度矩阵。  

## 态矢量

态矢量是一种数学对象，用于抽象地表示量子态。在量子力学中，系统的状态通常在<strong>希尔伯特空间</strong>中描述，这是一种复向量空间，可用于表示量子态。态矢量是该希尔伯特空间中的一个向量，包含描述量子态所需的全部信息。

QPanda3 使用 `StateVector` 类来模拟态矢量。


- @subpage tutorial_table_of_content_QI_DensityMatrix - %QPanda3 密度矩阵
- @subpage tutorial_table_of_content_QI_StateVector - %QPanda3 态矢量