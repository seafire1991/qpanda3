Chi  {#tutorial_table_of_content_QI_Chi}  
=============================================================================  

[TOC]  

@prev_tutorial{tutorial_table_of_content_QI_SuperOp}  
@next_tutorial{tutorial_table_of_content_QI_PTM}  

-------------------------------------------------------------------------------------------------------------------------------  

# 简介  

量子通道的 Chi 矩阵表示。

\f$n\f$ 量子比特的量子通道 \f$\mathcal{E}\f$ 的 Chi 矩阵表示为矩阵 χ，使得密度矩阵 \f$\rho\f$ 的演化遵循以下公式： 

\f[  
\mathcal{E}(\rho)=\frac{1}{2^{n}} \sum_{i, j} \chi_{i, j} P_{i} \rho P_{j}  
\f]  

其中
\f[  
\left[P_{0}, P_{1}, \ldots, P_{4^{n}-1}\right]  
\f]  
是按照字典序排列的 \f$n\f$ 量子比特泡利基。Chi 矩阵与 Choi 表示之间通过 Choi 矩阵转换到泡利基得到。此外，定义中的  
\f[  
\frac{1}{2^{n}}  
\f]  
是一个归一化因子，用于缩放泡利基使其正交归一化。  

请参考已有文献：C.J. Wood, J.D. Biamonte, D.G. Cory, Tensor networks and graphical calculus for open quantum systems, Quant. Inf. Comp. 15, 0579-0811 (2015).[arXiv:1111.6950 [quant-ph]](https://arxiv.org/abs/1111.6950)。




# 在 QPanda3 量子信息模块中

QPanda3 使用 Chi 类实现对 Chi 矩阵的抽象。

## 构造 Chi 对象  

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Chi.__init__)  

### 从 Choi 构造  
从 Choi 对象生成一个 Chi 对象。请参考 [Choi](#tutorial_table_of_content_QI_Choi)。 

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Chi.py Generate another Chi object from a Choi object
@end_toggle

执行结果如下所示：
```bash  
chi: [[0.+0.j 0.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 2.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 2.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 0.+0.j 2.+0.j]]  
```  

### 从 Chi 构造
从一个Chi对象生成另外一个 Chi 对象。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Chi.py Generate another Chi object from a Chi object
@end_toggle

执行结果如下所示：
```bash  
chi2: [[0.+0.j 0.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 2.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 2.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 0.+0.j 2.+0.j]]  
```  

### 从 SuperOp 构造  
从 SuperOp 对象生成 Chi 对象。请参考 [SuperOp](#tutorial_table_of_content_QI_SuperOp)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Chi.py Generate another Chi object from a SuperOp object
@end_toggle

执行结果如下所示：
```bash  
chi: [[0.+0.j 0.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 2.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 2.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 0.+0.j 2.+0.j]]  
```  

### 从 Kraus 构造  
从 Kraus 对象生成 Chi 对象。请参考 [Kraus](#tutorial_table_of_content_QI_Kraus)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Chi.py Generate another Chi object from a Kraus object
@end_toggle

执行结果如下所示：
```bash  
chi: [[0.+0.j 0.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 2.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 2.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 0.+0.j 2.+0.j]]  
```  

### 从 PTM 构造  
从 PTM 对象生成 Chi 对象。请参考 [PTM](#tutorial_table_of_content_QI_PTM)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Chi.py Generate another Chi object from a PTM object
@end_toggle

执行结果如下所示：
```bash  
chi: [[0.+0.j 0.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 2.+0.j 0.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 2.+0.j 0.+0.j]  
 [0.+0.j 0.+0.j 0.+0.j 2.+0.j]]  
```  

## 获取内部数据  

### 输入与输出维度  
获取量子通道的输入维度 `input_dim` 和输出维度 `output_dim`。

[获取`input_dim`的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Chi.get_input_dim)

[获取`output_dim`的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Chi.get_output_dim)

@add_toggle_python
@snippet samples\python\QuantumInformation\Channel\Chi.py Generate another Obtain the input dimension input_dim and output dimension output_dim of the quantum channel
@end_toggle

执行结果如下所示：
```bash  
input_dim: 2  
output_dim: 2  
```  

## 量子态的演化  

[Chi.evolve的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Chi.evolve) 

### 对密度矩阵的演化

对 `DensityMatrix` 对象进行演化，并返回演化后的 `DensityMatrix` 对象。密度矩阵的维度由 `dim` 方法获取，并应与 Chi 对象的输入维度相等。请参考[密度矩阵](#tutorial_table_of_content_QI_DensityMatrix)。

@add_toggle_python
@snippet samples\python\QuantumInformation\Channel\Chi.py Evolution of a DensityMatrix object, and the evolution result is returned as a DensityMatrix object
@end_toggle

执行结果如下所示：
```bash  
res: [[ 1.30727832+0.j         -0.38338527+0.17772383j]  
 [-0.38338527-0.17772383j  1.69272168+0.j        ]]  
```  

### 对态矢量的演化  

对 `StateVector` 对象进行演化，并返回演化后的 `DensityMatrix` 对象。`StateVector` 对象的维度由 `dim()` 方法获取，并应该与 Chi 对象的输入维度相等。请参考[密度矩阵](#tutorial_table_of_content_QI_DensityMatrix)和[态矢量](#tutorial_table_of_content_QI_StateVector)。

@add_toggle_python
@snippet samples\python\QuantumInformation\Channel\Chi.py Evolution of the StateVector object is performed, and the result is returned as a DensityMatrix object
@end_toggle

执行结果如下所示：
```bash  
res: [[1.+0.j 0.+0.j]  
 [0.+0.j 2.+0.j]]  
```  

## 布尔函数  

### 判等
判断两个 `Chi` 对象的内部数据是否相等。

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Chi.__eq__)

@add_toggle_python
@snippet samples\python\QuantumInformation\Channel\Chi.py Determine whether the internal data of two Chi objects are equal
@end_toggle

执行结果如下所示：
```bash  
True  
```  