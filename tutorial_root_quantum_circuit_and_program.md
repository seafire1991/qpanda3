量子线路与量子程序 {#tutorial_circuit_and_program}  
=============================================================  

[TOC]  

@prev_tutorial{tutorial_quantum_gate}  
@next_tutorial{tutorial_quantum_simulator}  

---

# 量子程序与线路教程简介  

量子线路（Quantum Circuits）或量子逻辑线路是量子计算的基础模型。与使用金属导线传输信号的传统线路不同的是，量子线路依赖于量子比特（qubits）的演化来运行。这种演化由哈密顿算子（Hamiltonian Operator）控制，直至量子比特与逻辑门发生作用。  

## 量子线路  

本质上，量子线路由多个量子逻辑门（Quantum Logic Gates）组成，每个门都可以用酉矩阵（Unitary Matrix）表示。这意味着，每个逻辑门在数学上都是一个保持量子态范数的矩阵。当这些门组合在一起时，它们形成一个更大的酉矩阵，用于描述整个线路的运算。量子线路不仅可以对量子比特进行操作，还能测量其状态，从而在计算结束后读取结果。  

## 量子程序  

量子编程（Quantum Programming）指的是编写和构建操作序列，以操控量子线路中的量子比特。由于量子算法通常包含经典计算部分，未来的量子计算将趋向于<strong>混合架构（Hybrid Architecture）</strong>。这种架构结合了经典计算（用于控制和非量子任务）与量子设备（用于执行量子计算），形成高效的计算模式。  

在此背景下，QPanda3 将量子线路的编程视为经典程序执行的一部分。这意味着构建和操控量子程序的过程被整合进一个更广泛的经典计算框架中，从而确保经典计算与量子计算的无缝交互。  

## 动态线路

动态线路在经典的量子程序中引入了分支和循环等流程控制特性，从而使得量子程序可以表现更加复杂的演算逻辑。

- @subpage tutorial_quantum_circuit - 量子线路  
- @subpage tutorial_quantum_program - 量子程序
- @subpage tutorial_dynamic_circuit - 动态线路