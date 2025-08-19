
# 哈密顿量 {#tutorial_hamiltonian}


[TOC]

@prev_tutorial{tutorial_quantum_information}  
@next_tutorial{tutorial_quantum_profiling}



# 简介

哈密顿量，记作 <strong>H</strong> 是<strong>量子力学</strong>和<strong>经典力学</strong>中的一个基本概念。它表示系统的<strong>总能量</strong>，并且是系统中粒子的坐标和动量（或速度）的函数。

在<strong>经典力学</strong>中，哈密顿量由拉格朗日函数进行<strong>勒让德变换（Legendre transformation）</strong>得到，并通过哈密顿方程（Hamilton's equations of motion）描述系统的动力学。哈密顿方程比牛顿运动定律提供了一种更为广泛且更强大的粒子运动描述方法。

在<strong>量子力学</strong>中，哈密顿量对应于<strong>能量算子</strong>，其本征值代表系统可能的能级。描述量子系统随时间演化的<strong>薛定谔方程</strong>可由哈密顿量推导得出。

QPanda3 中使用 `Hamiltonian` 类实现对哈密顿量的抽象。





# 模拟
使用泡利算子模拟哈密顿量。

[API文档链接](@ref pyqpanda3.hamiltonian.Hamiltonian.__init__)


## 构造Hamiltonian对象

### 使用Python字典构造
Python 字典格式示例：`{ "X0 Z1 ":2 + 0j, "X1 Y2 ":3 + 0j, }`。

从包含表示泡利算子的字符串及对应系数的字典构造 `Hamiltonian` 对象。


@add_toggle_python
@snippet samples\python\Hamiltonian.py Method 1 of constructing Hamiltonian
@end_toggle

执行结果如下所示：
```bash
Ham
 { qbit_total = 3, pauli_with_coef_s = { 'X0 Z1 ':2 + 0j, 'X1 Y2 ':3 + 0j, } }
```

### 从Python列表构造

列表格式示例：`[("XXZ", [0, 1, 4], 1 + 2j), ("ZZ", [1, 2], -1 + 1j)]`。

从包含表示泡利算子的字符串、索引和系数的列表构造 `Hamiltonian` 对象。

@add_toggle_python
@snippet samples\python\Hamiltonian.py Method 2 of constructing Hamiltonian
@end_toggle

执行结果如下所示：
```bash
Ham:
 { qbit_total = 5, pauli_with_coef_s = { 'X0 X1 Z4 ':1 + 2j, 'Z1 Z2 ':-1 + 1j, } }
```


### 从PauliOperator对象构造

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Method 3 of constructing Hamiltonian
@end_toggle

执行结果如下所示：
```bash
Ham:
 { qbit_total = 5, pauli_with_coef_s = { 'X0 X1 Z4 ':1 + 2j, 'Z1 Z2 ':-1 + 1j, } }
```

### 从实数矩阵构造

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Generate a Hamiltonian object from a real matrix
@end_toggle

执行结果如下所示：
```bash
op:
 { qbit_total = 2, pauli_with_coef_s = { 'X0 ':0.373 + 0j, 'Y0 ':-0 -0.24026j, 'X0 Z1 ':-0.176981 + 0j, 'Y0 Z1 ':0 + 0.139393j, 'X1 ':0.678529 + 0j, 'Z0 X1 ':0.052562 + 0j, 'Y1 ':-0 -0.164005j, 'Z0 Y1 ':0 + 0.153926j, 'X0 X1 ':0.413656 + 0j, 'Y0 X1 ':-0 -0.134299j, 'X0 Y1 ':0 + 0.0292082j, 'Y0 Y1 ':-0.157953 + 0j, '':0.590014 + 0j, 'Z0 ':0.0761358 + 0j, 'Z1 ':0.142981 + 0j, 'Z0 Z1 ':-0.0352695 + 0j, } }
```




# 运算
支持<strong>加法</strong>、<strong>减法</strong>、<strong>乘法</strong>、<strong>标量数乘</strong>以及<strong>张量积</strong>运算。

## 说明
为了便于说明，这里约定了一些表述方式。这些表述方式与 `PauliOperator` 相同，将用于下边的运算规则说明。请参考 [PauliOperator](#tutorial_table_of_content_PauliOperator)。


## 加法
[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.__add__)

### 使用规则

**Hamiltonian + Hamiltonian**

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Hamiltonian + Hamiltonian
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 2, pauli_with_coef_s = { 'X0 Y1 ':3 + 0j, } }
```

### 运算规则
- <strong>相同项</strong>：相同项合并为一项，合并得到的项的系数由被合并项的系数相加得到。
- <strong>不同项</strong>：保留不同项及其系数。  
- <strong>系数为 0 的项</strong>：删除该项。  


## 减法
[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.__sub__)


### 使用规则

**Hamiltonian - Hamiltonian**

@add_toggle_python
@snippet samples\python\Hamiltonian.py Hamiltonian - Hamiltonian
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 2, pauli_with_coef_s = { 'X0 Y1 ':3 + 0j, } }
```

### 运算规则
- <strong>相同项</strong>：相同项合并为一项，合并得到的项的系数由被合并项的系数相减得到。  
- <strong>不同项</strong>：保留不同项及其系数。  
- <strong>系数为 0 的项</strong>：删除该项。  


## 标量乘法
[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.__mul__)


### 使用规则

**Hamiltonian * Complex**

**Complex * Hamiltonian**

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Hamiltonian * Hamiltonian
@end_toggle

执行结果如下所示：
```bash
H4:
 { qbit_total = 2, pauli_with_coef_s = { 'X0 Y1 ':4.4 + 1j, } }
```

### 运算规则
- 所有系数乘以一个复数。
- 系数为 0 的项删除。


## 乘法
[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.__matmul__)


### 使用规则

**Hamiltonian * Hamiltonian**

@add_toggle_python
    @snippet samples\python\Hamiltonian.py eg2 Hamiltonian * Hamiltonian
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 2, pauli_with_coef_s = { 'X1 ':0 -1j, } }
```


### 运算规则

#### 单项与单项相乘

将仅包含单个项的 `Hamiltonian` 对象与另一个仅包含单个项的 `Hamiltonian` 对象相乘。

- 合并为一个项。

    @add_toggle_python
        @snippet samples\python\Hamiltonian.py Consolidated into 1 item Hamiltonian * Hamiltonian
    @end_toggle 

    执行结果如下所示：
    ```bash
    H3:
    { qbit_total = 4, pauli_with_coef_s = { 'X0 Y1 X2 Y3 ':1 + 0j, } }
    ```

- 相同量子比特上的泡利算子可以演化，项的系数可能在演化过程中发生变化。

    @add_toggle_python
        @snippet samples\python\Hamiltonian.py Hamiltonian * Hamiltonian evolution
    @end_toggle

    执行结果如下所示：
    ```bash
    H3:
    { qbit_total = 2, pauli_with_coef_s = { 'Y0 Y1 ':0 -1j, } }
    ```

- 如果某项的系数为 0，则删除该项。


#### 多项与多项相乘

多项 `Hamiltonian` 对象与多项 `Hamiltonian` 对象相乘。

- 遵循类似于多项式乘法的分配率。

    @add_toggle_python
        @snippet samples\python\Hamiltonian.py Apply the allocation rate in a manner akin to polynomial multiplication
    @end_toggle

    执行结果如下所示：
    ```bash
    H3:
    { qbit_total = 1, pauli_with_coef_s = { 'Y0 ':2.64 -2.31j, 'X0 ':2.42 + 2.52j, } }
    ```

- 应用加法规则、单项乘法规则和张量积运算规则。


## 张量积

[API文档链接](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.tensor)

### 使用规则

**Hamiltonian tensor Hamiltonian**

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Hamiltonian tensor Hamiltonian
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 4, pauli_with_coef_s = { 'X0 Y1 X2 Y3 ':1 + 0j, } }
```

### 运算规则
量子系统 Q1 对应哈密顿量 H1 的泡利算子字符串，其量子比特编号为 \f$0...n-1\f$，其中 `A1` 作用于 Q1 的 `k1` 号量子比特。  

量子系统 Q2 对应哈密顿量 H2 的泡利算子字符串，其量子比特编号为 \f$0...m-1\f$，其中 `A2` 作用于 Q2 的 `k2` 号量子比特。  

执行 `H3 = H1.tensor(H2)` 之后，量子系统 Q3 对应哈密顿量 H3，其量子比特编号为 \f$0...(m+n-1)\f$，其中 `A1` 作用于 Q3 的 `k1` 号量子比特，`A2` 作用于 Q3 的 `(n+k2)` 号量子比特。  

继续应用加法、乘法和标量数乘运算规则。

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Hamiltonian tensor Hamiltonian Rules of operation
@end_toggle

执行结果如下所示：
```bash
H3:
 { qbit_total = 7, pauli_with_coef_s = { 'Z0 Y3 Y6 ':1 + 0j, } }
```


# 应用

## 计算期望值
在指定哈密顿量的量子系统上运行量子程序并计算期望值。

### 在 CPUQVM 上计算
在 CPUQVM 上计算量子程序在指定哈密顿量下的期望值。


@add_toggle_python
    @snippet samples\python\Hamiltonian.py Calculate the expectation on CPUQVM
@end_toggle

执行结果如下所示：
```bash
without I:
 { qbit_total = 3, pauli_with_coef_s = { 'X0 Z1 ':2 + 0j, 'X1 Y2 ':3 + 0j, } }
res: 0.0
res2: 0.0
Warrning! This interface will be deprecated in the future. Please use the new interface expval_hamiltonian (a global interface exported by pyqpanda3.core).
```

### 在 GPUQVM 上计算
在 GPUQVM 上计算量子程序在指定哈密顿量下的期望值。

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Calculate the expectation on GPUQVM
@end_toggle

执行结果如下所示：
```bash
without I:
 { qbit_total = 3, pauli_with_coef_s = { 'X0 Z1 ':2 + 0j, 'X1 Y2 ':3 + 0j, } }
res2: 0.0
```

### 在 QPU 上计算
在 QPU 上计算量子程序在指定哈密顿量下的期望值。请参考[量子云服务（Quantum Cloud Service）](#tutorial_qcloud_service)了解更多关于 originqc 云服务的信息。

[API文档链接](@ref pyqpanda3.qcloud.QCloudBackend.expval_hamiltonian)

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Calculate the expectation on QPU
@end_toggle

执行结果如下所示：
```bash
res: -0.6217999999999999
```

@note 结果的数值可能会有波动。

### 在 originqc 云端的全振幅模拟器上计算
在 originqc 云端的全振幅模拟器上计算量子程序在指定哈密顿量下的期望值。请参考[量子云服务（Quantum Cloud Service）](#tutorial_qcloud_service)了解更多关于 originqc 云服务的信息。

[API文档链接](@ref pyqpanda3.qcloud.QCloudBackend.expval_hamiltonian)

@add_toggle_python
    @snippet samples\python\Hamiltonian.py Calculate the expectation on Full Amplitude Simulator in originqc's cloud
@end_toggle

执行结果如下所示：
```bash
res: -3.1
```




# 其它

## 获取对应的矩阵

[API doc for pyqpanda3.hamiltonian.Hamiltonian.matrix](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.matrix)

@add_toggle_python
```python
from pyqpanda3.hamiltonian import Hamiltonian
 
# prepare Hamiltonian object
op = Hamiltonian(pauli_with_coef_s = {
    'X0 ':0.373 + 0j, 'Y0 ':-0 -0.24026j, 'X0 Z1 ':-0.176981 + 0j, 'Y0 Z1 ':0 + 0.139393j,
    'X1 ':0.678529 + 0j, 'Z0 X1 ':0.052562 + 0j, 'Y1 ':-0 -0.164005j, 'Z0 Y1 ':0 + 0.153926j,
    'X0 X1 ':0.413656 + 0j, 'Y0 X1 ':-0 -0.134299j, 'X0 Y1 ':0 + 0.0292082j, 'Y0 Y1 ':-0.157953 + 0j,
    '':0.590014 + 0j, 'Z0 ':0.0761358 + 0j, 'Z1 ':0.142981 + 0j, 'Z0 Z1 ':-0.0352695 + 0j, }
)
# Generate a matrix from a Hamiltonian object.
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

## 获取用于模拟哈密顿量的泡利算子{#hamiltonian_pauli_operator}

[API doc for pyqpanda3.hamiltonian.Hamiltonian.pauli_operator](@ref pyqpanda3.hamiltonian.hamiltonian.Hamiltonian.pauli_operator)

```python
from pyqpanda3.hamiltonian import Hamiltonian

ham = Hamiltonian({ "X0 Z1 ":2 + 0j, "X1 Y2 ":3 + 0j, })
pauli = ham.pauli_operator()
cir_coef_s = pauli.to_qcircuits()
for cir,coef in cir_coef_s:
    print('coef:',coef)
    print('cir:',cir.originir())
```
输出结果为
```bash
coef: (2+0j)
cir: QINIT 3
CREG 1
X q[0]
Z q[1]
I q[2]

coef: (3+0j)
cir: QINIT 3
CREG 1
I q[0]
X q[1]
Y q[2]
```