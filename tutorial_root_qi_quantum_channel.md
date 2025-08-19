量子通道 {#tutorial_table_of_content_QI_QuantumChannel}
=============================================================================

[TOC]

@prev_tutorial{tutorial_table_of_content_QI_StateVector}  
@next_tutorial{tutorial_table_of_content_QI_Kraus}  

---

# 量子通道

在量子信息与量子计算领域，量子通道是描述量子系统可能经历的转变的数学表示。它们对于描述量子态的演化、量子信息的传输以及各种量子操作至关重要。在当前版本中，QPanda3 通过五个类实现了五种量子通道表示，即 Kraus、Choi、SuperOp、Chi 和 PTM。

## Kraus

Kraus 表示，也称为算子和表示，是描述量子系统中噪声现象的一种有用方式。

## Choi

Choi 表示，也叫 Choi-Jamiolkowski 同构，是将量子通道表示为矩阵的一种方式。

## SuperOp

SuperOp 表示，也叫 Liouville 超算子表示，是将量子通道表示为作用在向量化密度矩阵上的线性映射的一种方式。

## Chi

Chi 表示是另一种将量子通道表示为矩阵的方式。在这种表示法中，Chi 表示法对于分析量子通道的某些性质（例如它们的纠缠破坏特性）以及在某些实验设置中执行量子过程层析非常有用。

## PTM

PTM 是描述量子通道对输入量子态影响的矩阵。具体而言，它表示量子通道如何将输入量子态的泡利算子映射到输出量子态的泡利算子。

- @subpage tutorial_table_of_content_QI_Kraus - %QPanda3 Kraus
- @subpage tutorial_table_of_content_QI_Choi - %QPanda3 Choi
- @subpage tutorial_table_of_content_QI_SuperOp - %QPanda3 SuperOp
- @subpage tutorial_table_of_content_QI_Chi - %QPanda3 Chi
- @subpage tutorial_table_of_content_QI_PTM - %QPanda3 PTM

