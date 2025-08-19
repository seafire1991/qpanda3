泡利算子  {#tutorial_table_of_content_PauliOperator}
=============================================================================

[TOC]

@prev_tutorial{tutorial_quantum_visualization}
@next_tutorial{tutorial_variational_quantum_circuit}

-------------------------------------------------------------------------------------------------------------------------------

# 简介

泡利算子是量子力学中的一个重要概念，具有广泛的应用前景。泡利算子的数学形式是一个矩阵，通常表示为 \f$S = (Sx, Sy, Sz)\f$，其中 \f$Sx\f$、\f$Sy\f$、\f$Sz\f$ 分别代表自旋在 \f$x\f$、\f$y\f$、\f$z\f$ 方向上的分量。这四个分量（包括一个单位矩阵）可以方便地应用于量子力学中的计算和推导。

具体来说，泡利算子是一组 \f$2×2\f$ 的酉矩阵，也是厄米矩阵（Hermitian matrices）。这四个分量分别对应以下<strong>量子逻辑门</strong>：
- <strong>X 门</strong>（\f$x\f$ 方向分量）
- <strong>Y 门</strong>（\f$y\f$ 方向分量）
- <strong>Z 门</strong>（\f$z\f$ 方向分量）
- <strong>I（单位矩阵）</strong>

为了区分 X、Y、Z 门与这四个门的组合，我们将这四个门称为<strong>基本泡利算子</strong>，而将这四个门的组合<strong>泡利算子的组合</strong>。

泡利算子的组合可以用于表达复杂的物理概念，例如，<strong>哈密顿量</strong>可以使用基本泡利算子的组合进行模拟。

在下文中，我们使用 \f$\sigma_X\f$ \f$\sigma_Y\f$ \f$\sigma_Z\f$ \f$\sigma_f\f$ 分别表示 X、Y、Z 和 I 对应的矩阵。


# 酉矩阵

泡利算子在标准基下的酉矩阵表示如下：

\f[
\sigma_X=
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
\f]


\f[
\sigma_Y=
\begin{bmatrix}
0 & -i \\
i & 0
\end{bmatrix}
\f]

\f[
\sigma_Z=
\begin{bmatrix}
1 & 0 \\
0 & -1
\end{bmatrix}
\f]

\f[
\sigma_I=
\begin{bmatrix}
1 & 0 \\
0 & 1
\end{bmatrix}
\f]


# 矩阵乘法

基本泡利运算子之间的矩阵乘法操作。下面的 \f$ = \f$ 表示数学公式中的等号

## 自乘运算（XX、YY、ZZ）
泡利算子自乘的结果为单位矩阵：

\f[
\sigma_X\sigma_X=\sigma_I
\f]

\f[
\sigma_Y\sigma_Y=\sigma_I
\f]

\f[
\sigma_Z\sigma_Z=\sigma_I
\f]


## 与单位矩阵相乘（X/Y/Z 和 I）
泡利算子与单位矩阵相乘时，其值不变：

\f[
\sigma_X\sigma_I=\sigma_I\sigma_X=\sigma_X
\f]

\f[
\sigma_Y\sigma_I=\sigma_I\sigma_Y=\sigma_Y
\f]

\f[
\sigma_Z\sigma_I=\sigma_I\sigma_Z=\sigma_Z
\f]


## 泡利算子之间的乘法（X/Y/Z 之间的乘法）

\f[
\sigma_X\sigma_Y=i\sigma_Z
\f]

\f[
\sigma_Y\sigma_X=-i\sigma_Z
\f]

\f[
\sigma_X\sigma_Z=-i\sigma_Y
\f]

\f[
\sigma_Z\sigma_X=i\sigma_Y
\f]

\f[
\sigma_Y\sigma_Z=i\sigma_X
\f]

\f[
\sigma_Z\sigma_Y=-i\sigma_X
\f]


# 泡利算子的模拟

QPanda3 使用 `PauliOperator` 类来模拟<strong>基本泡利算子及其组合</strong>。为了模拟泡利算子作用于量子系统的方式，`PauliOperator` 类会为每个基本泡利算子分配一个量子比特索引。在 QPanda3 中，每个 `PauliOperator` 对象都可以通过 `QCircuit` 量子线路进行等效表达。


## X/Y/Z/I 的模拟
使用 `PauliOperator` 模拟基本泡利算子。

[API 文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.__init__)

### 模拟泡利X

@add_toggle_python
@snippet samples\python\Operator\PauliOperator.py Example of testing simulation of puali X using PauliOperator
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 1, pauli_with_coef_s = { 'X0 ':1 + 0j, } }
```


### 模拟泡利 Y

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing simulation of puali Y using PauliOperator
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 1, pauli_with_coef_s = { 'Y0 ':1 + 0j, } }
```

### 模拟泡利 Z

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing simulation of puali Z using PauliOperator
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 1, pauli_with_coef_s = { 'Z0 ':1 + 0j, } }
```

### 模拟单位矩阵 I

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing simulation of puali I using PauliOperator
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_totql = 1, paulis = [ 'I', ], coefs = [ 1 + 0j, ] }
```


## 对泡利算子组合的模拟
对基本泡利算子的组合进行模拟  


[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.__init__)  


### 通过Python字典创建  
从包含表示泡利算子的字符串和系数的字典构造 `PauliOperator` 对象。

例如 `{"X0 Z1":2,"X1 Y2":3}`。

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Method 1 of constructing PauliOperator
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 3, paulis = [ 'XZI', 'IXY', ], coefs = [ 2 + 0j, 3 + 0j, ] }
```

### 通过Python列表创建
从表示泡利算子的字符串、索引和系数的列表构造 `PauliOperator` 对象。

例如 `[("XXZ", [0, 1, 4], 1 + 2j), ("ZZ", [1, 2], -1 + 1j)]`。

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Method 2 of constructing PauliOperator
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 5, paulis = [ 'XXIIZ', 'IZZII', ], coefs = [ 1 + 2j, -1 + 1j, ] }
```

### 通过实数矩阵创建  
从一个实数矩阵构造 `PauliOperator` 对象。

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Generate a PauliOperator object from a real matrix
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 2, pauli_with_coef_s = { 'X0 ':0.373 + 0j, 'Y0 ':-0 -0.24026j, 'X0 Z1 ':-0.176981 + 0j, 'Y0 Z1 ':0 + 0.139393j, 'X1 ':0.678529 + 0j, 'Z0 X1 ':0.052562 + 0j, 'Y1 ':-0 -0.164005j, 'Z0 Y1 ':0 + 0.153926j, 'X0 X1 ':0.413656 + 0j, 'Y0 X1 ':-0 -0.134299j, 'X0 Y1 ':0 + 0.0292082j, 'Y0 Y1 ':-0.157953 + 0j, '':0.590014 + 0j, 'Z0 ':0.0761358 + 0j, 'Z1 ':0.142981 + 0j, 'Z0 Z1 ':-0.0352695 + 0j, } }
```




# 运算  
加法、减法、乘法、标量数乘及张量积运算。

## 描述  

为了方便描述，这里约定一些术语，这些术语将在下边的介绍中使用。

### PauliOperator的项
在 `PauliOperator({"X0 Z1":2+1.j,"X1 Y2":3+1.j})` 语句中，`"X0 Z1"` 和 `"X1 Y2"` 被称为 `PauliOperator` 对象的项。

### 等价性  

PauliOperator 项的等价性定义如下：

* <strong>必要条件 1</strong>：两个 PauliOperator 项对应的量子系统必须相同，即量子系统中的比特必须完全一致。  
* <strong>必要条件 2</strong>：两个 PauliOperator 项对量子系统的作用必须相同。  


示例：  

* `"X0 Z1"` 等价于 `"X0 Z1"`，前提是它们对应的量子系统相同，均包含索引为 0 和 1 的比特，且其他比特也相同。  
* `"X1 Y2"` 等价于 `"I0 X1 Y2"`，前提是它们对应的量子系统相同，均包含索引为 0、1 和 2 的比特，且其他比特也相同。  

### 系数
PauliOperator项的系数。  

在 `PauliOperator({“X0 Z1”:2+1.j,”X1 Y2”:3+1.j})` 中，`2+1.j` 被称为 `“X0 Z1”` 的系数，`3+1.j` 被称为 `“X1 Y2”` 的系数。  



## 加法  

[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.__add__)

### 使用规则

__PauliOperator + PauliOperator__

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Addition of PauliOperator
@end_toggle

执行结果如下所示：
```bash
H3: { qbit_total = 2, pauli_with_coef_s = { 'X0 Y1 ':3 + 0j, } }
```

### 计算规则  

* 如果项相同，则对应项的系数相加。  
* 如果项不同，则保留不同的项及其系数。  
* 如果某项的系数为 0，则删除该项。  



## 减法  

[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.__sub__)  

### 使用规则

__PauliOperator - PauliOperator__

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Subtraction of PauliOperator
@end_toggle

执行结果如下所示：
```bash
H3: { qbit_total = 2, pauli_with_coef_s = { 'X0 Y1 ':-1 + 0j, } }
```

### 计算规则  

* 如果项相同，则对应项的系数相减。  
* 如果项不同，则保留不同的项及其系数。  
* 如果某项的系数为 0，则删除该项。  



## 标量数乘  

[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.__mul__)

### 使用规则

__PauliOperator * Complex__

__Complex * PauliOperator__

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Scalar multiplication of PauliOperator
@end_toggle

执行结果如下所示：
```bash
H4:
 { qbit_total = 2, pauli_with_coef_s = { 'X0 Y1 ':4.4 + 1j, } }
```

### 计算规则

* 每个系数都乘以一个复数。
* 如果某项的系数为 0，则删除该项。



## 乘法  

[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.__mul__)  


### 使用规则

__PauliOperator * PauliOperator__

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Multiplication of PauliOperator
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 2, pauli_with_coef_s = { '':1 + 0j, } }
```

### 计算规则

#### 单项PauliOperator相乘
单项 PauliOperator 相乘是指两个仅包含单个项的 `PauliOperator` 对象相乘。

- 合并为一个项。

    @add_toggle_python
        @snippet samples\python\Operator\PauliOperator.py Example of testing Multiplication of PauliOperator(Consolidated into 1 item)
    @end_toggle

    执行结果如下所示：
    ```bash
    H3:
    { qbit_total = 4, pauli_with_coef_s = { 'X0 Y1 X2 Y3 ':1 + 0j, } }
    ```

- 作用于相同量子比特的泡利算子可能会演化，并且项的系数在演化过程中可能发生变化。

    @add_toggle_python
        @snippet samples\python\Operator\PauliOperator.py Example of testing Multiplication of PauliOperator(Pauli operators on the same qubit can evolve and the coefficients of the terms may be changed during the evolution)
    @end_toggle

    执行结果如下所示：
    ```bash
    H3:
    { qbit_total = 2, pauli_with_coef_s = { 'Y0 Y1 ':0 -1j, } }
    ```

- 如果某项的系数为 0，则删除该项。


#### 多项PauliOperator相乘
多项PauliOperator相乘是指两个多项 `PauliOperator` 对象相乘。

- 遵循类似于多项式乘法的分配率。

    @add_toggle_python
        @snippet samples\python\Operator\PauliOperator.py Example of testing Multi-term PauliOperator object multiply Multi-term PauliOperator object(Apply the allocation rate in a manner akin to polynomial multiplication)
    @end_toggle

    执行结果如下所示：
    ```bash
    H3:
    { qbit_total = 1, pauli_with_coef_s = { 'Y0 ':2.64 -2.31j, 'X0 ':2.42 + 2.52j, } }
    ```

- 依次应用加法、单项乘法及张量积运算的规则。 

## 张量积  

[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.tensor)  


### 使用规则

**PauliOperator tensor PauliOperator**

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Tensor product
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 4, pauli_with_coef_s = { 'X0 Y1 X2 Y3 ':1 + 0j, } }
```

### 计算规则  

量子系统 Q1 对应的 Pauli 算子字符串 H1 作用于量子比特 \f$0...n-1\f$，其中算子 A1 作用于 Q1 的 k1 号比特。  

量子系统 Q2 对应的 Pauli 算子字符串 H2 作用于量子比特 \f$0...m-1\f$，其中算子 A2 作用于 Q2 的 k2 号比特。  

执行 `H3 = H1.tensor(H2)` 后，量子系统 Q3 对应的比特编号为 \f$0...(m+n-1)\f$，其中 A1 作用于 Q3 的 k1 号比特，A2 作用于 Q3 的 (n+k2) 号比特。  

继续应用加法、乘法和标量数乘的运算规则。

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing Tensor product example
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 7, pauli_with_coef_s = { 'Z0 Y3 Y6 ':1 + 0j, } }
```

# 应用  

## 计算期望值  

### 在CPUQVM上计算  

使用 CPUQVM 计算量子程序在指定泡利算子的量子系统上的期望值。

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Example of testing alculate the expectation of running quantum programs on quantum systems with Pauli operators
@end_toggle

执行结果如下所示：
```bash
without I:
 { qbit_total = 3, pauli_with_coef_s = { 'X0 Z1 ':2 + 0j, 'X1 Y2 ':3 + 0j, } }
res: 0.0
res2: 0.0
Warrning! This interface will be deprecated in the future. Please use the new interface expval_pauli_operator (a global interface exported by pyqpanda3.core).
```

### 在GPUQVM上计算

使用 GPUQVM 计算量子程序在指定泡利算子的量子系统上的期望值。

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Calculate expectation using GPUQVM
@end_toggle

执行结果如下所示：
```bash
without I:
 { qbit_total = 3, pauli_with_coef_s = { 'X0 Z1 ':2 + 0j, 'X1 Y2 ':3 + 0j, } }
res2: 0.0
```

### 在 QPU 上计算  

使用QPU计算量子程序在指定泡利算子的量子系统上的期望值。

请参考 [量子云服务](#tutorial_qcloud_service) 了解 `originqc` 的云服务。

[QCloudBackend.expval_pauli_operator API 文档](@ref pyqpanda3.qcloud.QCloudBackend.expval_pauli_operator)

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Calculate the expectation on QPU
@end_toggle

执行结果如下所示：
```bash
res: -0.6217999999999999
```

@note 结果的数值会有所波动。

### 在 originqc 云的全振幅模拟器上计算  

使用 `originqc` 云的全振幅模拟器计算量子程序在指定泡利算子的量子系统上的期望值。

请参考 [量子云服务](#tutorial_qcloud_service) 了解 `originqc` 的云服务。

[QCloudBackend.expval_pauli_operator API 文档](@ref pyqpanda3.qcloud.QCloudBackend.expval_pauli_operator)

@add_toggle_python
    @snippet samples\python\Operator\PauliOperator.py Calculate the expectation on Full Amplitude Simulator in originqc's cloud
@end_toggle

执行结果如下所示：
```bash
res: -3.1
```

# 其它

## 获取对应的矩阵

[API doc for pyqpanda3.hamiltonian.PauliOperator.matrix](@ref pyqpanda3.hamiltonian.hamiltonian.PauliOperator.matrix)

@add_toggle_python
```python
from pyqpanda3.hamiltonian import PauliOperator
 
# prepare PauliOperator object
op = PauliOperator(pauli_with_coef_s = {
    'X0 ':0.373 + 0j, 'Y0 ':-0 -0.24026j, 'X0 Z1 ':-0.176981 + 0j, 'Y0 Z1 ':0 + 0.139393j,
    'X1 ':0.678529 + 0j, 'Z0 X1 ':0.052562 + 0j, 'Y1 ':-0 -0.164005j, 'Z0 Y1 ':0 + 0.153926j,
    'X0 X1 ':0.413656 + 0j, 'Y0 X1 ':-0 -0.134299j, 'X0 Y1 ':0 + 0.0292082j, 'Y0 Y1 ':-0.157953 + 0j,
    '':0.590014 + 0j, 'Z0 ':0.0761358 + 0j, 'Z1 ':0.142981 + 0j, 'Z0 Z1 ':-0.0352695 + 0j, }
)
# Generate a matrix from a PauliOperator object.
mat = op.matrix()
print('mat:\n',mat)
```
@end_toggle

执行结果如下所示：
```bash
mat:
[[0.7738613+0.j 0.296886 +0.j 0.74117  +0.j 0.6766998+0.j]
[0.095152 +0.j 0.6921287+0.j 0.0921958+0.j 0.943898 +0.j]
[0.721012 +0.j 0.4192102+0.j 0.5584383+0.j 0.929634 +0.j]
[0.4665182+0.j 0.308036 +0.j 0.170328 +0.j 0.3356277+0.j]]
```

## 获取内部数据{#pauli_operator_reveal_internal_data}

### 方式1
```python
from pyqpanda3.hamiltonian import PauliOperator,Hamiltonian
from pyqpanda3.core import QCircuit
pauli_op = PauliOperator([("XYZ", [0, 1, 4], 1 + 2j), ("ZZ", [1, 2], -1 + 1j)] )

def retrieve_internal_data_level_by_level(op:PauliOperator):
    for term in op.terms():
        # term 对应("XXZ", [0, 1, 4], 1 + 2j)或("ZZ", [1, 2], -1 + 1j)
        # 当term对应("XXZ", [0, 1, 4], 1 + 2j)时，coef对应1+2j,paulis对应{"XXZ", [0, 1, 4]}
        coef = term.coef()
        print('coef:',coef)
        paulis = term.paulis()
        for pauli_ in paulis:
            # 当pauli_对应 Z，4时，qbit是4,pauli_char是'Z',is_Z()返回True,gate是作用在索引为4的Z门
            qbit = pauli_.qbit()
            print('qbit:',qbit)
            pauli_char = pauli_.pauli_char()
            print('pauli_char:', pauli_char)
            if pauli_.is_I():
                print('is I')
            elif pauli_.is_X():
                print('is pauli X')
            elif pauli_.is_Y():
                print('is pauli Y')
            else:
                print('is pauli Z')
            gate = pauli_.to_qgate()
            cir = QCircuit()
            cir << gate
            print('cir ir:\n',cir.originir())

retrieve_internal_data_level_by_level(pauli_op)
```
输出结果
```bash
coef: (1+2j)
qbit: 0
pauli_char: X
is pauli X
cir ir:
 QINIT 1
CREG 1
X q[0]

qbit: 1
pauli_char: Y
is pauli Y
cir ir:
 QINIT 2
CREG 1
Y q[1]

qbit: 4
pauli_char: Z
is pauli Z
cir ir:
 QINIT 5
CREG 1
Z q[4]

coef: (-1+1j)
qbit: 1
pauli_char: Z
is pauli Z
cir ir:
 QINIT 2
CREG 1
Z q[1]

qbit: 2
pauli_char: Z
is pauli Z
cir ir:
 QINIT 3
CREG 1
Z q[2]
```
### 方式2
```python
from pyqpanda3.hamiltonian import PauliOperator,Hamiltonian
from pyqpanda3.core import QCircuit
pauli_op = PauliOperator([("XYZ", [0, 1, 4], 1 + 2j), ("ZZ", [1, 2], -1 + 1j)] )

def to_qcircuit(op:PauliOperator):
    for term in op.terms():
        coef = term.coef()
        print('coef:', coef)
        cir = term.to_qcircuit()
        print('cir ir:\n',cir.originir())

to_qcircuit(pauli_op)
```
输出结果
```bash
coef: (1+2j)
cir ir:
 QINIT 5
CREG 1
X q[0]
Y q[1]
I q[2]
I q[3]
Z q[4]

coef: (-1+1j)
cir ir:
 QINIT 5
CREG 1
I q[0]
Z q[1]
Z q[2]
I q[3]
I q[4]

```
### 方式3
```python
from pyqpanda3.hamiltonian import PauliOperator,Hamiltonian
from pyqpanda3.core import QCircuit
pauli_op = PauliOperator([("XYZ", [0, 1, 4], 1 + 2j), ("ZZ", [1, 2], -1 + 1j)] )

def to_qcircuits(op:PauliOperator):
    cir_with_coef_s = op.to_qcircuits()
    for cir,coef in cir_with_coef_s:
        print('coef:',coef)
        print('cir ir:\n',cir.originir())

to_qcircuits(pauli_op)
```
输出结果
```bash
coef: (1+2j)
cir ir:
 QINIT 5
CREG 1
X q[0]
Y q[1]
I q[2]
I q[3]
Z q[4]

coef: (-1+1j)
cir ir:
 QINIT 5
CREG 1
I q[0]
Z q[1]
Z q[2]
I q[3]
I q[4]
```

### 方式4

```python
from pyqpanda3.hamiltonian import PauliOperator,Hamiltonian
from pyqpanda3.core import QCircuit
pauli_op = PauliOperator([("XYZ", [0, 1, 4], 1 + 2j), ("ZZ", [1, 2], -1 + 1j)] )

def to_hamiltonian_pq2(op:PauliOperator):
    data = op.to_hamiltonian_pq2()
    print(data)

to_hamiltonian_pq2(pauli_op)
```
输出结果
```bash
[({0: 'X', 1: 'Y', 2: 'I', 3: 'I', 4: 'Z'}, (1+2j)), ({0: 'I', 1: 'Z', 2: 'Z', 3: 'I', 4: 'I'}, (-1+1j))]
```