PTM {#tutorial_table_of_content_QI_PTM}
=============================================================================

[TOC]

@prev_tutorial{tutorial_table_of_content_QI_Chi}
@next_tutorial{tutorial_table_of_content_QI_HellingerDistance}

---

# 简介

量子通道的 PTM 矩阵表示。

\f$n\f$ 量子比特量子通道 \f$\mathcal{E}\f$ 的 PTM 表示是一个 \f$n\f$ 量子比特的超算子 \f$\mathcal{R}\f$，它是相对于泡利基向量化定义的，而不是列向量化。PTM 的元素

\f[
\mathcal{R} 
\f]

由以下公式给出：

\f[ 
R_{i,j} = \frac{1}{2^{n}} \operatorname{Tr}\left[P_{i} \mathcal{E}\left(P_{j}\right)\right] 
\f]

其中

\f[
\left[P_{0}, P_{1}, \ldots, P_{4^{n}-1}\right] 
\f]

是按照字典顺序排列的 \f$\mathcal{n}\f$ 量子比特泡利基。


相对于 PTM 的密度矩阵 \f$\rho\f$ 的演化由下式给出：

\f[
\left.|\mathcal{E}(\rho)\rangle_{P} = S_{P}|\rho\rangle\right\rangle_{P}
\f]

请参考已有文献：C.J. Wood, J.D. Biamonte, D.G. Cory, Tensor networks and graphical calculus for open quantum systems, Quant. Inf. Comp. 15, 0579-0811 (2015).[arXiv:1111.6950 [quant-ph]](https://arxiv.org/abs/1111.6950)。





# 在 QPanda3 量子信息模块中

## 构造 PTM 对象

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.PTM.__init__)

### 从Choi构造

从 Choi 对象生成一个 PTM 对象。请参考 [Choi](#tutorial_table_of_content_QI_Choi)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Generate another PTM object from a Choi object
@end_toggle

执行结果如下所示：
```bash
ptm: [[ 3.+0.j  0.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j -1.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j  0.+0.j -1.+0.j]]
```

### 从Chi构造

从 Chi 对象生成一个 PTM 对象。请参考 [Chi](#tutorial_table_of_content_QI_Chi)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Generate another PTM object from a Chi object
@end_toggle

执行结果如下所示：
```bash
ptm: [[ 3.+0.j  0.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j -1.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j  0.+0.j -1.+0.j]]
```

### 从 SuperOp 构造

从 SuperOp 对象生成一个 PTM 对象。请参考 [SuperOp](#tutorial_table_of_content_QI_SuperOp)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Generate another PTM object from a SuperOp object
@end_toggle

执行结果如下所示：
```bash
ptm: [[ 3.+0.j  0.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j -1.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j  0.+0.j -1.+0.j]]
```

### 从 Kraus 构造

从 Kraus 对象生成一个 PTM 对象。请参考 [Kraus](#tutorial_table_of_content_QI_Kraus)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Generate another PTM object from a Kraus object
@end_toggle

执行结果如下所示：
```bash
ptm: [[ 3.+0.j  0.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j -1.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j  0.+0.j -1.+0.j]]
```

### 从 PTM 构造

从 PTM 对象生成另一个 PTM 对象。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Generate another PTM object from a PTM object
@end_toggle

执行结果如下所示：
```bash
ptm2: [[ 3.+0.j  0.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j  0.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j -1.+0.j  0.+0.j]
 [ 0.+0.j  0.+0.j  0.+0.j -1.+0.j]]
```

## 获取内部数据

### 输入和输出维度

获取量子通道的输入维度 `input_dim` 和输出维度 `output_dim`。

[PTM.get_input_dim的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.PTM.get_input_dim)

[PTM.get_output_dim的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.PTM.get_output_dim)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Obtain the input dimension input_dim and output dimension output_dim of the quantum channel
@end_toggle

执行结果如下所示：
```bash
input_dim: 2
output_dim: 2
```


## 量子态的演化

[PTM.evolve的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.PTM.evolve)

### 密度矩阵

`DensityMatrix` 对象的演化，演化结果以 `DensityMatrix` 对象的形式返回。`DensityMatrix` 的维度通过成员方法 `dim` 获取，应等于 PTM 对象的输入维度。请参阅[密度矩阵](#tutorial_table_of_content_QI_DensityMatrix)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Evolution of a DensityMatrix object, and the evolution result is returned as a DensityMatrix object
@end_toggle

执行结果如下所示：
```bash
res: [[ 1.30727832+0.j         -0.38338527+0.17772383j]
 [-0.38338527-0.17772383j  1.69272168+0.j        ]]
```

### 态矢量

`StateVector` 对象的演化，演化结果以 `DensityMatrix` 对象的形式返回。`StateVector` 对象的维度通过成员方法 `dim` 获取，应等于 PTM 对象的输入维度。请参阅[密度矩阵](#tutorial_table_of_content_QI_DensityMatrix)和[态矢量](#tutorial_table_of_content_QI_StateVector)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Evolution of the StateVector object is performed, and the result is returned as a DensityMatrix object
@end_toggle

执行结果如下所示：
```bash
res: [[1.+0.j 0.+0.j]
 [0.+0.j 2.+0.j]]
```

## 布尔函数

### 判等

判断两个 PTM 对象的内部数据是否相等。

[PTM.__eq__的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.PTM.__eq__)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\PTM.py Determine whether the internal data of two PTM objects are equal
@end_toggle

执行结果如下所示：
```bash
True
```