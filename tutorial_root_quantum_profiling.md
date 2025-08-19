量子性能分析 {#tutorial_quantum_profiling}
===============

[TOC]

@prev_tutorial{tutorial_hamiltonian}  
@next_tutorial{tutorial_qcloud_service}

---

# 性能分析模块教程

本教程介绍了用于量子线路性能分析的功能，包括 [draw_circuit_features](@ref pyqpanda3.profiling.profiling.draw_circuit_features) 和 [draw_circuit_profile](@ref pyqpanda3.profiling.profiling.draw_circuit_profile)。这些函数可帮助用户有效地可视化线路特性和性能指标。


## 概述

量子线路是复杂的结构，通常需要进行详细分析，以理解其性能特征。[Profiling](@ref pyqpanda3.profiling.profiling) 模块提供了工具，通过雷达图（Radar Chart）展示线路特性，并通过性能概述（Performance Profile）可视化执行时间。


## draw_circuit_features

[draw_circuit_features](@ref pyqpanda3.profiling.profiling.draw_circuit_features) 通过生成雷达图来可视化量子线路的特性。它计算与线路结构和行为相关的多个指标，包括<strong>连通性（Connectivity）</strong>、<strong>活动性（Liveness）</strong>、<strong>并行度（Parallelism）</strong>、<strong>纠缠度（Entanglement）</strong>和<strong>关键深度（Critical Depth）</strong>。


## draw_circuit_profile

[draw_circuit_profile](@ref pyqpanda3.profiling.profiling.draw_circuit_profile) 生成量子线路的性能概述，展示单个量子门的执行时间。此功能有助于识别性能瓶颈并优化线路执行效率。


## 示例用法

@add_toggle_python
@snippet samples/python/profiling.py Profiling sample
@end_toggle

运行后，将生成以下两张图像：

![量子线路特性图](images/profiling/profiling_1.png){html: width=50%, latex: width=10cm}

![量子线路性能图](images/profiling/profiling_2.png){html: width=30%, latex: width=5cm}


@note  
- 在使用 `draw_circuit_profile` 之前，需要先安装 **Graphviz** 库。
