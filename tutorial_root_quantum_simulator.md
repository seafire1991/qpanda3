量子模拟器 {#tutorial_quantum_simulator}
=============================================================================

[TOC]

@prev_tutorial{tutorial_circuit_and_program}  
@next_tutorial{tutorial_noise}  

-------------------------------------------------------------------------------------------------------------------------------

# 量子计算中的量子模拟器

量子模拟器在量子计算领域中扮演着重要角色，为研究人员和开发人员提供了有效的工具来模拟和分析量子系统的行为。这些工具不仅有助于理解量子算法和量子系统的特性，还在算法设计和验证中发挥着重要作用，特别是在实际量子计算机尚未广泛普及的情况下。  


## 全振幅量子模拟器

全振幅模拟器可以同时模拟并存储量子态的所有振幅。然而，它受到计算机内存的限制，当量子比特数超过 50 的时候，模拟变得不可行。这类模拟器适用于低比特数、高深度的量子线路，例如谷歌提出的低比特数随机量子线路，以及需要获取完整模拟结果的场景。  

经典计算机对量子线路的模拟对于深入理解量子计算的操作和行为至关重要，这种模拟允许研究人员和开发者评估新的量子算法的复杂性并验证量子设备的有效性。  

全振幅模拟是量子计算中最经典的模拟方案之一，主要用于模拟小规模量子系统。在该模拟方法中，可以精确模拟整个量子系统的状态，从而深入了解系统在不同时间点的演化情况。该方法的核心思想是表示和跟踪量子态的完整振幅信息，使用密度矩阵或纯态向量来描述量子系统的状态。  

对于单个量子比特，它可以被视为一个二能级系统，量子态 \f$|\psi\rangle\f$ 可表示为：

\f[ 
|\psi\rangle = a_0|0\rangle + a_1|1\rangle 
\f]

其中 \f$a_0\f$ 和 \f$a_1\f$ 是复数振幅，满足归一化条件：

\f[ 
|a_0|^2 + |a_1|^2 = 1 
\f]

在这个方程中，\f$∣0 \rangle\f$ 和 \f$∣1\rangle \f$ 是计算基态。量子态也可以表示为：

\f[
|\psi\rangle = a_0 \begin{bmatrix} 1 \\ 0 \end{bmatrix} + a_1 \begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} a_0 \\ a_1 \end{bmatrix} 
\f]

对于一个 \f$n\f$ 量子比特的量子系统，其状态可以由 \f$2^n\f$ 个振幅表示：

\f[ 
|\psi\rangle = a_{0\ldots00}|0\ldots00\rangle + a_{0\ldots01}|0\ldots01\rangle + \ldots + a_{1\ldots11}|1\ldots11\rangle 
\f]

所有振幅参数必须满足归一化条件：

\f[ 
\sum_i |a_i|^2 = 1 
\f]

在量子计算过程中，所有量子逻辑门都以矩阵形式作用于系统。对第 \f$k\f$ 个量子比特应用单量子门 \f$U\f$ 可表示为：

\f[ 
A = I^{\otimes (n-k-1)} \otimes U \otimes I^{\otimes k} 
\f]

其中 \f$I\f$ 是 \f$2×2\f$ 单位矩阵，\f$U\f$ 是 \f$2×2\f$ 酉矩阵。对于双比特门，操作方式类似。

随着量子比特数的增加，所需的量子态振幅数量呈指数级增长。

| **模拟的量子比特数** | **存储所有量子态所需的最小内存（GB）** |
|:------------------:|:----------------------------------:|
| 26                | 1                                  |
| 27                | 2                                  |
| 28                | 4                                  |
| 29                | 8                                  |
| 30                | 16                                 |
| ...               | ...                                |
| 48                | \f$ 2^{22} \f$                     |
| 49                | \f$ 2^{23} \f$                     |
| 50                | \f$ 2^{24} \f$                     |

当量子比特数达到 50 或以上的时候，所需要的内存量变得极其庞大。这一个问题被称为<strong>量子优越性（Quantum Supremacy）</strong>，即量子计算机在某些特定任务上的计算能力超越经典计算机，而经典计算机可能需要数年、数百年甚至更长的时间才能完成相同的任务。

这一现象凸显了量子计算机在某些领域的巨大潜力，因为它们能够解决经典计算机在可行时间内无法解决的问题。

我们使用 [CPUQVM](@ref pyqpanda3.core.core.CPUQVM) 运行全振幅模拟算法。首先，我们构造量子线路，然后使用 [run(prog, shots, noise_model)](@ref pyqpanda3.core.core.CPUQVM.run) 运行它，最后通过 [result](@ref pyqpanda3.core.core.CPUQVM.result) 获取结果。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,P,RX,RY,QProg,measure,CPUQVM
circuit = QCircuit(3)
circuit << H(0)
circuit << P(2, 0.2)
circuit << RX(1, 0.9)
circuit << RX(0, 0.6)
circuit << RX(1, 0.3)
circuit << RY(1, 0.3)
circuit << RY(2, 2.7)
circuit << RX(0, 1.5)

prog = QProg()
prog << circuit
prog << measure(0, 0)
prog << measure(1, 1)
prog << measure(2, 2)

machine = CPUQVM()
machine.run(prog, 1000)
measure_result = machine.result().get_counts()
print(measure_result)
```
@end_toggle

执行后的结果如下：

```python
{'000': 16, '101': 330, '110': 129, '111': 168, '010': 10, '100': 322, '001': 15, '011': 10}
```

此外，还可以传递噪声模型参数。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,P,RX,RY,QProg,measure,CPUQVM
from pyqpanda3.core import NoiseModel,pauli_x_error,GateType
circuit = QCircuit(3)
circuit << H(0)
circuit << P(2, 0.2)
circuit << RX(1, 0.9)
circuit << RX(0, 0.6)
circuit << RX(1, 0.3)
circuit << RY(1, 0.3)
circuit << RY(2, 2.7)
circuit << RX(0, 1.5)

prog = QProg()
prog << circuit
prog << measure(0, 0)
prog << measure(1, 1)
prog << measure(2, 2)

model = NoiseModel()
model.add_all_qubit_quantum_error(pauli_x_error(0.5),GateType.RX)
model.add_all_qubit_quantum_error(pauli_x_error(0.9),GateType.H)

machine = CPUQVM()
machine.run(prog, 1000, model)
print(machine.result().get_counts())
```
@end_toggle

执行后的结果如下：

```python
{'000': 12, '101': 339, '001': 15, '100': 303, '110': 169, '011': 8, '111': 143, '010': 11}
```

`QResult` 的成员函数 [get_prob_dict](@ref pyqpanda3.core.core.QResult.get_prob_dict) 和 [get_prob_list](@ref pyqpanda3.core.core.QResult.get_prob_list) 可以分别以字典或列表的形式检索结果的概率。如果线路中包含测量操作，它们返回转换后的测量结果（这些结果是非确定性的，每次运行可能有所不同）。否则，它们返回理想概率分布的结果（这些结果是确定性的，并在多次运行中保持一致）。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,CNOT,RX,RY,QProg,measure,CPUQVM

circuit = QCircuit(3)
circuit << H(0)
circuit << RY(1, 0.3)
circuit << RY(2, 2.7)
circuit << CNOT(0, 1)
circuit << CNOT(1, 2)

prog = QProg()
prog.append(circuit)

machine = CPUQVM()
machine.run(prog, 1000)
prob_list_result = machine.result().get_prob_list()
prob_dict_result = machine.result().get_prob_dict()
print(prob_list_result)
print(prob_dict_result)

prog.append(measure(0, 0))
prog.append(measure(1, 1))

machine.run(prog, 1000)
prob_list_result = machine.result().get_prob_list()
prob_dict_result = machine.result().get_prob_dict()
print(prob_list_result)
print(prob_dict_result)
```
@end_toggle

如果线路中包含测量节点，则输出测量结果，以字典或列表的形式表示。如果线路中没有测量节点，则输出理想概率分布，以字典或列表的形式表示。

执行后的结果如下：

```python
[0.023446405129712404, 0.0005355593660222884, 0.010630318352576206, 0.46538771715168914, 0.46538771715168914, 0.01063031835257.010630318352576206, 0.0005355593660222884, 0.023446405129712404]

{'000': 0.023446405129712404, '001': 0.0005355593660222884, '010': 0.010630318352576206, '011': 0.46538771715168914, '100': 0.8914, '100': 0.46538771715168914, '101': 0.010630318352576206, '110': 0.0005355593660222884, '111': 0.023446405129712404}

[0.481, 0.496, 0.011, 0.012]

{'00': 0.481, '01': 0.011, '10': 0.012, '11': 0.496}
```



## 基于 GPU 的全振幅量子模拟器

全振幅模拟算法在内部使用大量的并行计算进行加速，在多核计算机上可以实现更高的性能提升。

我们可以使用 [GPUQVM](@ref pyqpanda3.core.core.GPUQVM) 来加速相同线路的量子线路模拟，其用法与 [CPUQVM](@ref pyqpanda3.core.core.CPUQVM) 相同。然而，在使用前必须安装 CUDA 并在计算机上配置 GPU 环境。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,P,RX,RY,QProg,measure,GPUQVM
circuit = QCircuit(3)
circuit << H(0)
circuit << P(2, 0.2)
circuit << RX(1, 0.9)
circuit << RX(0, 0.5)
circuit << RX(1, 0.2)
circuit << RY(1, 0.3)
circuit << RY(2, 2.5)
circuit << RX(0, 1.5)

prog = QProg()
prog << circuit
prog << measure(0, 0)
prog << measure(1, 1)
prog << measure(2, 2)

machine = GPUQVM()
machine.run(prog, 1000)
measure_result = machine.result().get_counts()
print(measure_result)
```
@end_toggle

执行后的输出如下：

```python
{'000': 19, '101': 327, '110': 122, '111': 175, '010': 9, '100': 323, '001': 14, '011': 11}
```


## 部分振幅量子模拟器

部分振幅模拟器依赖于提供低量子比特线路振幅结果的其他模拟器。它们可以模拟更多量子比特，但线路深度会受限。这些模拟器通常用于获取量子态的部分振幅模拟结果。

近年来，半导体量子芯片取得了重大进展。量子霸权理论指出，如果能够构建一个包含 50 个量子比特的设备，它将超越经典计算机的计算能力（即直接模拟 50 个量子比特大约需要 16 PB 的 RAM 来存储完整的向量）。

谷歌和 IBM 团队提出了有效的方法来模拟 49 量子比特以上的低深度线路（例如延迟纠缠门）。

在这里，我们提出了一种优化经典模拟大规模低深度量子线路的方案，该方法可用于大规模采样，已经能够模拟包含 64 量子比特的线路。具体而言，该方法通过将多个受控-Z（CZ）门转换为测量门和单量子比特门，将线路映射到多个附加子线路。这些子线路由两个彼此不纠缠的模块组成，从而将一个 \f$N\f$ 量子比特的模拟问题转化为一组 \f$N/2\f$ 量子比特的线路求解问题。该方法类似于二维网格的<strong>平衡切割</strong>：对于一个 CZ 门，它被拆分为四个子线路，最终通过对所有子线路的结果求和来重建最终状态。


部分振幅量子虚拟机（Partial-Amplitude Quantum Virtual Machine）的基本思想是将一个大规模量子线路拆分成多个小规模量子线路，每个小量子线路使用全振幅算法计算。

量子线路拆分的原则如下：当量子线路中出现<strong>跨节点</strong>的双量子比特门时，拆分量子线路。具体而言，线路按照量子比特总数的一半进行拆分。例如，如果总共 10 个量子比特，则边界在量子比特 4 和 5 之间。

当一个双量子比特门的控制比特和目标比特位于边界的两侧时，称其为<strong>跨节点（cross-node）</strong>。例如，在 10 量子比特的情况下，`CNOT(1,5)` 是跨节点门，而 `CNOT(1,4)` 不是。

CZ 门可以转换为测量门和单量子比特门的组合，如下所示：

\f[ 
\mathrm{CZ} = P_0 \otimes I + P_1 \otimes Z 
\f]

其中 \f$I\f$ 为单位矩阵，\f$Z\f$ 为泡利-Z矩阵。

\f[ 
P_0 = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \quad P_1 = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}
\f]

对于其他双量子比特门（如 CR、iSWAP 和 SQiSWAP），它们可以转换为单量子比特门和可拆分的双量子比特门的组合，然后采用类似的拆分方法进行模拟。

我们使用 [PartialAmplitudeQVM](@ref pyqpanda3.core.core.PartialAmplitudeQVM) 来运行全振幅模拟算法。首先构造线路，然后使用 [run(prog)](@ref pyqpanda3.core.core.PartialAmplitudeQVM.run) 运行，最后通过 [get_state_vector(list)](@ref pyqpanda3.core.core.PartialAmplitudeQVM.get_state_vector) 获取结果。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,RX,RY,CNOT,QProg,PartialAmplitudeQVM
circuit = QCircuit(3)
circuit << H(0)
circuit << RY(1, 0.3)
circuit << RY(2, 2.7)
circuit << RX(0, 1.5)
circuit << CNOT(0, 1)
circuit << CNOT(1, 2)

prog = QProg()
prog << circuit

machine = PartialAmplitudeQVM()

machine.run(prog)
measure_result = machine.get_state_vector(["0","1","2"])
print(measure_result)
```
@end_toggle

执行后的结果如下：

```python
[(0.11203780214230272-0.1043740198556836j), (0.01693285765754904-0.015774590250509563j), (0.07543963588749045-0.0702792977322559j)]
```

### 密度矩阵模拟器

对于混合态（Mixed States），使用状态向量难以完全表示系统的量子态，而是采用<strong>密度矩阵（Density Matrix）</strong>来表示：

\f[
\rho = \sum_{i}^{n} p_i |\varphi_i\rangle \langle \varphi_i|
\f]

对于纯态（Pure States），密度矩阵形式简化为：

\f[
\rho = |\varphi\rangle \langle \varphi|
\f]

对于前面提到的混合态，其密度矩阵表示如下：

\f[
\rho = \frac{1}{2} |0\rangle \langle 0| + \frac{1}{2} |1\rangle \langle 1| 
= \frac{1}{2} 
\begin{bmatrix}
1 & 0 \\  
0 & 1
\end{bmatrix}
\f]

对于纯态 \f$ |\psi\rangle = \frac{1}{\sqrt{2}}|0\rangle + \frac{1}{\sqrt{2}}|1\rangle \f$，其密度矩阵为：

\f[
\rho = |\psi\rangle \langle \psi| 
= \frac{1}{2} 
\begin{bmatrix}
1 & 1 \\  
1 & 1
\end{bmatrix}
\f]

从密度矩阵可以看出，不同的量子态具有不同的表示方式。

对于纯态，\f$  \text{tr}(\rho^2) = 1 \f$，而对于混合态，\f$  \text{tr}(\rho^2) < 1 \f$。其中 \f$  \text{tr}(A) \f$ 代表矩阵 \f$  A \f$ 的<strong>迹（Trace）</strong>，即矩阵对角线元素之和。


### 酉矩阵逻辑门与密度矩阵表示

对于一般的酉矩阵，我们可以使用密度矩阵来表示系统状态的演化：

\f[
\rho' = U \rho U^{\dagger}
\f]

使用密度矩阵，我们可以表示测量结果，其中测得结果 \f$ m \f$ 的概率为：

\f[
p(m) = \text{tr}(M_m^{\dagger} M_m \rho)
\f]

其中，\f$ M_m \f$ 是测量算符，也称为投影算符。例如，如果我们的计算基是 \f$ |0\rangle \f$，则投影算符为 \f$ |0\rangle \langle 0| \f$。因此，测得 \f$ |0\rangle \f$ 的概率为：

\f[
p(|0\rangle) = \text{tr}(|0\rangle \langle 0| |0\rangle \langle 0| \rho)
\f]


### 混合态与纯态的示例计算

使用前面定义的混合态和纯态，我们可以计算测量结果如下：

<strong>混合态</strong>：

\f[
p(|0\rangle) = \text{tr}\left( 
\frac{1}{2} 
\begin{bmatrix}
1 & 0 \\  
0 & 0
\end{bmatrix}
\begin{bmatrix}
1 & 0 \\  
0 & 0
\end{bmatrix}
\begin{bmatrix}
1 & 0 \\  
0 & 1
\end{bmatrix}
\right)
= \frac{1}{2}
\f]

<strong>纯态</strong>：

\f[
p(|0\rangle) = \text{tr}\left( 
\frac{1}{2} 
\begin{bmatrix}
1 & 0 \\  
0 & 0
\end{bmatrix}
\begin{bmatrix}
1 & 0 \\  
0 & 0
\end{bmatrix}
\begin{bmatrix}
1 & 1 \\  
1 & 1
\end{bmatrix}
\right)
= \frac{1}{2}
\f]

密度矩阵提供了一种替代方法来表示量子态。密度矩阵模拟器可用于计算量子态的密度矩阵、量子态概率分布、模拟噪声量子线路及计算哈密顿量的期望值等任务。

我们使用 [DensityMatrixSimulator](@ref pyqpanda3.core.core.DensityMatrixSimulator) 来模拟量子态的密度矩阵。首先，我们构造线路，然后像之前一样使用 [run(prog)](@ref pyqpanda3.core.core.DensityMatrixSimulator.run) 运行线路。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,RX,CP,CZ,QProg,DensityMatrixSimulator
circuit = QCircuit(2)
circuit << H(0)
circuit << H(1)
circuit << RX(0, 1.5)
circuit << CZ(0, 1)
circuit << CP(1, 0, 0.22)

prog = QProg()
prog << circuit

machine = DensityMatrixSimulator()

machine.run(prog)
density_matrix = machine.density_matrix()
print(density_matrix)

reduced_density_matrix = machine.reduced_density_matrix([0])
print(reduced_density_matrix)
```
@end_toggle

`density_matrix` 用于获取整个系统演化后的密度矩阵，而 `reduced_density_matrix` 用于获取子系统的密度矩阵。执行后的输出如下：

```python
#density_matrix
[[ 0.25      +0.j          0.25      +0.j          0.25      +0.j
  -0.24397436+0.05455741j]
 [ 0.25      +0.j          0.25      +0.j          0.25      +0.j
  -0.24397436+0.05455741j]
 [ 0.25      +0.j          0.25      +0.j          0.25      +0.j
  -0.24397436+0.05455741j]
 [-0.24397436-0.05455741j -0.24397436-0.05455741j -0.24397436-0.05455741j
   0.25      +0.j        ]]

#reduced_density_matrix
[[0.5       +0.j         0.00602564+0.05455741j]
 [0.00602564-0.05455741j 0.5       +0.j        ]]
```


密度矩阵模拟器还支持传递额外的噪声模型参数。

@add_toggle_python
```python
from pyqpanda3.core import QCircuit,H,RX,CP,CNOT,QProg,DensityMatrixSimulator
from pyqpanda3.core import NoiseModel,pauli_x_error,pauli_z_error,GateType

circuit = QCircuit(2)
circuit << H(0)
circuit << CNOT(0, 1)
circuit << RX(0, 0.8)
circuit << RX(0, 1.2)
circuit << RX(0, 3.6)
circuit << CP(0, 1, 4.9)

prog = QProg()
prog << circuit

machine = DensityMatrixSimulator()

machine.run(prog)
density_matrix = machine.density_matrix()
print(density_matrix)

model = NoiseModel()
model.add_all_qubit_quantum_error(pauli_x_error(0.6), GateType.RX)
model.add_all_qubit_quantum_error(pauli_z_error(0.9), GateType.H)
model.add_all_qubit_quantum_error(pauli_z_error(0.66), GateType.RX)

machine.run(prog, model)
density_matrix = machine.density_matrix()
print(density_matrix)
```
@end_toggle

执行后的输出如下：

```python
#density_matrix
[[ 0.44389147+0.00000000e+00j  0.        -1.57816659e-01j 
   0.        -1.57816659e-01j  0.08279125+4.36102334e-01j]
 [-0.        +1.57816659e-01j  0.05610853+0.00000000e+00j 
   0.05610853+0.00000000e+00j -0.15504739+2.94347591e-02j]
 [-0.        +1.57816659e-01j  0.05610853+0.00000000e+00j
   0.05610853+0.00000000e+00j -0.15504739+2.94347591e-02j]
 [ 0.08279125-4.36102334e-01j -0.15504739-2.94347591e-02j
  -0.15504739-2.94347591e-02j  0.44389147+1.38777878e-17j]]

#density_matrix with noise
[[ 4.26306051e-04+0.j          0.00000000e+00+0.01459354j
  -0.00000000e+00+0.01459354j  7.95113517e-05+0.00041883j]
 [-0.00000000e+00-0.01459354j  4.99573694e-01-0.j
   4.99573694e-01-0.j          1.43374574e-02-0.00272187j]
 [ 0.00000000e+00-0.01459354j  4.99573694e-01-0.j
   4.99573694e-01+0.j          1.43374574e-02-0.00272187j]
 [ 7.95113517e-05-0.00041883j  1.43374574e-02+0.00272187j
   1.43374574e-02+0.00272187j  4.26306051e-04+0.j        ]]
```


## 稳定器与Clifford模拟器

叠加（Superposition）和纠缠（Entanglement）是量子优势的典型来源。然而，当系统中的量子比特数 \f$ N \f$ 增加的时候，量子态系数的数量会随着 \f$ N \f$ 指数级增长。这使得使用经典计算机进行传统的全振幅模拟变得不可能，这一问题被称为<strong>指数墙（Exponential Wall）</strong>。

根据<strong>Gottesman-Knill 定理</strong>，我们知道对于由特定门集构成的稳定子（Stabilizer）线路，模拟可以在<strong>多项式时间（Polynomial Time）</strong>内完成。这意味着，在某些由特定逻辑门构成的线路中，可以<strong>打破量子计算的指数优势</strong>，从而使用经典模拟进行量子线路计算，并验证量子计算机的结果。此外，在未来的容错量子计算机中，错误纠正需要冗余资源，而当前的量子模拟框架尚无法处理大规模量子线路的错误纠正需求。

为了解决这一问题，我们可以采取不同的方法：利用<strong>稳定子（Stabilizer）</strong>和对应的<strong>Clifford 门集模拟器</strong>，可以高效地利用其<strong>多项式时间可模拟性</strong>来研究基于 Pauli 噪声的容错量子计算。此外，为了扩展至更通用的量子计算，我们可以将稳定子的理论属性应用于<strong>Clifford+T</strong>模拟。使用<strong>Clifford+T</strong>模拟器，我们可以在<strong>非 Clifford 逻辑门较少</strong>的情况下模拟大规模量子线路（因为 Clifford+T 可以逼近任何逻辑门）。


### 原理介绍

对于一个量子态 \f$ |\psi\rangle \f$（通常指纯态），如果存在酉矩阵 \f$ U \f$，使得：

\f[
U|\psi\rangle = |\psi\rangle
\f]

则称 \f$ |\psi\rangle \f$ <strong>被</strong> \f$ U \f$ <strong>稳定</strong> ，\f$ U \f$ 是 \f$ |\psi\rangle \f$ 的<strong>稳定子（Stabilizer）</strong>。例如：

\f[
Z|0\rangle = |0\rangle
\f]

显然，一个量子态可以具有多个稳定子。当有多个稳定子时，这些稳定子的乘积也是稳定子：

\f[
Z_1 Z_2 X_1 X_2 |\psi\rangle = Z_1 Z_2 |\psi\rangle = |\psi\rangle
\f]

这种<strong>封闭的乘法运算</strong>表明稳定子形成了一个<strong>集合（Group）</strong>。

对于一个量子态 \f$ |\psi\rangle \f$，如果酉变换集合 \f$ S \f$ 中的每个元素都是 \f$ |\psi\rangle \f$ 的稳定子，则整个 \f$ S \f$ 称为 \f$ |\psi\rangle \f$ 的<strong>Stabilizer 群</strong>。

通常，我们关注的稳定子是<strong>Pauli 矩阵</strong> \f$ \{ X, Y, Z, I \} \f$。由此形成的酉变换集合称为<strong>Pauli 集合</strong>，其定义如下：

\f[
\text{Stab}(|\psi\rangle) = \{ P \in \mathcal{P}_n : P|\psi\rangle = |\psi\rangle \}
\f]

其中，Pauli 集合 \f$ \mathcal{P}_n \f$ 是作用于 \f$ n \f$ 量子比特的 Pauli 算符的集合，并且相位系数为 \f$ \pm 1 \f$ 或 \f$ \pm i \f$：

\f[
\mathcal{P}_n = \{ i^{\gamma} X(a) Z(b) : \gamma \in \{ 0, 1, 2, 3 \}, a, b \in \{0, 1\}^n \}
\f]

如果 \f$ P^{(1)}, \dots, P^{(m)} \in \mathcal{P}_n \f$ 是 Pauli 集合的独立元素，那么我们可以利用 Pauli 集合的特殊性质得到：

\f[
\begin{matrix}
\text{Stab}(|00\rangle) = \{ I, Z_1, Z_2, Z_1 Z_2 \} = \langle Z_1, Z_2 \rangle \\  
\text{Stab}(|++\rangle) = \{ I, X_1, X_2, X_1 X_2 \} = \langle X_1, X_2 \rangle \\  
\text{Stab}\left( \frac{|00\rangle + |11\rangle}{\sqrt{2}} \right) = \{ I, X_1 X_2, Z_1 Z_2, -Y_1 Y_2 \} = \langle X_1 X_2, Z_1 Z_2 \rangle \\  
\text{Stab}(|0^n\rangle) = \{ Z(a) : a \in \{0, 1\}^n \} = \langle Z_1, \dots, Z_n \rangle  
\end{matrix}
\f]

问题在于如何构造<strong>Stabilizer 群</strong>。在这里，我们需要提到，当<strong>Clifford群</strong>中的元素作用于 Pauli 群时，它们会引发一种变换：

\f[
\mathbf{P|\psi\rangle = |\psi\rangle} \Longleftrightarrow \left( \mathbf{UPU^{\dagger}} \right) \mathbf{U|\psi\rangle = U|\psi\rangle}
\f]

当我们将集合写为 \f$ P = i^{\gamma} X(a) Z(b) \f$ 时，<strong>Clifford 群</strong>的作用如下：

\f[
U_j P U_j^{\dagger} = i^{\gamma} X^{a_1} Z^{b_1} \otimes \ldots \otimes X^{a_{j-1}} Z^{b_{j-1}} \otimes U X^{a_j} Z^{b_j} U^{\dagger} \otimes X^{a_{j+1}} Z^{b_{j+1}} \otimes \ldots \otimes X^{a_n} Z^{b_n}
\f]

可以发现：

\f[
U_j P U_j^{\dagger} = P_{\text{new}}
\f]

这在下图中得到了说明：

| **量子逻辑门** | **输入**     | **输出**     | | **量子逻辑门** | **输入**     | **输出**     |
| :-----------: | :-----------: | :-----------:  | | :-----------: | :-----------: | :-----------:  |
| \f$ CNOT \f$  | \f$ X_1 \f$   | \f$ X_1X_2 \f$ | | \f$ X \f$     | \f$ X \f$     | \f$ X \f$      |
| ^             | \f$ X_2 \f$   | \f$ X_2 \f$    | | ^             | \f$ Z \f$     | \f$ -Z \f$     |
| ^             | \f$ Z_1 \f$   | \f$ Z_1 \f$    | | \f$ Y \f$     | \f$ X \f$     | \f$ -X \f$     |
| ^             | \f$ Z_2 \f$   | \f$ Z_1Z_2 \f$ | | ^             | \f$ Z \f$     | \f$ -Z \f$     |
| \f$ H \f$     | \f$ X \f$     | \f$ Z \f$      | | \f$ Z \f$     | \f$ X \f$     | \f$ -X \f$     |
| ^             | \f$ Z \f$     | \f$ X \f$      | | ^             | \f$ Z \f$     | \f$ Z \f$      |
| \f$ S \f$     | \f$ X \f$     | \f$ Y \f$      | | | | |
| ^             | \f$ Z \f$     | \f$ Z \f$      |^|^|^|^|

在这里，我们可以看到 \f$ Y \f$ 的变换被去除了，因为 \f$ Y = IXZ \f$。

因此， \f$ |\psi\rangle \rightarrow U|\psi\rangle \f$ 等价于追踪稳定子的演化。这使我们能够获得系统的完整动力学信息。

\f[
S \rightarrow U S U^{\dagger}
\f]

通过将量子门演化问题转化为更新量子态的稳定子集合问题，使用<strong>稳定子</strong>模拟量子线路的核心思想是使用<strong>稳定子集合</strong>来表示量子态，而不是传统模拟器中使用的幅度。

换句话说，对于由特定门集组成的稳定子线路，只要线路由Clifford量子逻辑门集及其派生集中的门组成：\f$ H, S, X, Y, Z, CNOT, CY, CZ, \text{SWAP} \f$，我们就可以在多项式时间内模拟大型量子线路。

我们使用 [Stabilizer](@ref pyqpanda3.core.core.Stabilizer) 来运行大比特 Clifford 线路。其用法与其他模拟器相同；在通过 [run(prog, shots, noise_model)](@ref pyqpanda3.core.core.Stabilizer.run) 运行后，我们通过 [result](@ref pyqpanda3.core.core.Stabilizer.result) 获取结果。

@add_toggle_python
```python
from pyqpanda3.core import random_qcircuit,measure,QProg,Stabilizer
prog = QProg()
prog << random_qcircuit([0,1,2,3,4,5 ], 20, ["H","X","Y","Z","S","CZ","CNOT","SWAP"])
prog << measure(0,0)
prog << measure(1,1)
prog << measure(2,2)

machine = Stabilizer()

machine.run(prog,1000)
measure_result = machine.result().get_counts()
print(measure_result)
```
@end_toggle

<strong>Stabilizer</strong> 支持最多 5000 量子比特的 Clifford 线路模拟，示例输出如下：

```python
{'011': 239, '001': 260, '010': 257, '000': 244}
```
