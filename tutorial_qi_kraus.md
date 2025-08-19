Kraus {#tutorial_table_of_content_QI_Kraus}  
=============================================================================  

[TOC]  

@prev_tutorial{tutorial_table_of_content_QI_StateVector}  
@next_tutorial{tutorial_table_of_content_QI_Choi}  

-------------------------------------------------------------------------------------------------------------------------------  

# 简介  
量子通道的算子和 Kraus 表示。  

对于一个量子通道  
\f[  
    \mathcal{E}(\rho)=\sum_{i=0}^{K-1} A_{i} \rho A_{i}^{\dagger}  
\f]  

Kraus 表示由一组矩阵  
\f[  
    \left[A_{0}, \ldots, A_{K-1}\right]  
\f]  
给出，使得密度矩阵 \f$ \rho\f$ 的演化由下式表示：  

\f[  
\mathcal{E}(\rho)=\sum_{i=0}^{K-1} A_{i} \rho A_{i}^{\dagger}  
\f]  

一个广义算子映射 \f$\mathcal{G}\f$ 也可以使用广义 Kraus 表示，该表示由两组矩阵  
\f$  
\left[A_{0}, \ldots, A_{K-1}\right]  
\f$ ，\f$\left[B_{0}, \ldots, B_{B-1}\right]  
\f$  
给出，使得  
\f[  
 \mathcal{G}(\rho)=\sum_{i=0}^{K-1} A_{i} \rho B_{i}^{\dagger}  
\f]  

请参考已有文献：C.J. Wood, J.D. Biamonte, D.G. Cory, Tensor networks and graphical calculus for open quantum systems, Quant. Inf. Comp. 15, 0579-0811 (2015).[arXiv:1111.6950 [quant-ph]](https://arxiv.org/abs/1111.6950)

# 在 QPanda3 量子信息模块中  

## 构造 Kraus 对象  

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.__init__)  

### 默认构造函数  
生成一个不包含元素的 Kraus 对象。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Generate a Kraus object without elements
@end_toggle

执行结果如下所示：
```bash  
Kra1: [Kraus:  
[Kraus_left:  
]  
[Kraus_right:  
]  
]  
```  

### 使用二维矩阵数组构造  

从算子列表的二维矩阵数组构造 Kraus 对象。  

生成的 Kraus 对象的左算子列表由输入矩阵数组构造，右算子列表为空。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 2
@end_toggle

执行结果如下所示：
```bash  
Kra2: [Kraus:  
[Kraus_left:  
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]   
]  
[Kraus_right:  
]  
]  
```  

### 从两个算子列表构造  

从包含两个算子列表的二维矩阵数组构造 Kraus 对象。  

生成的 Kraus 对象的左算子列表由第一个输入数组构造。

生成的 Kraus 对象的右算子列表由第二个输入数组构造。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 3
@end_toggle

执行结果如下所示：
```bash  
Kra3: [Kraus:  
[Kraus_left:  
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]   
]  
[Kraus_right:  
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]    
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]    
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
]  
]  
```  

### 从二维矩阵构造

从算子的二维矩阵构造 Kraus 对象。

生成的 Kraus 对象的左算子列表由输入矩阵构造，右算子列表为空。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 4
@end_toggle

执行结果如下所示：
```bash  
Kra4: [Kraus:  
[Kraus_left:  
[ [0+0j ]  
[1+0j ]  
]   
[ [1+0j ]  
[0+0j ]  
]   
]  
[Kraus_right:  
]  
]  
```  

### 从 Kraus 构造

从一个 Kraus 对象生成另一个 Kraus 对象。

第一种拷贝构造方式如下：

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 5
@end_toggle

执行结果如下所示：
```bash
Kra5: [Kraus:  
[Kraus_left:  
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]   
]  
[Kraus_right:  
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]    
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]    
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
]  
]  
```  

第二种拷贝构造方式如下：

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 5_2
@end_toggle

执行结果如下所示：
```bash  
Kra5: [Kraus:  
[Kraus_left:  
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]   
]  
[Kraus_right:  
[ [0+0j -0+-1j]  
[0+1j 0+0j]  
]    
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]    
[ [0+0j 1+0j]  
[1+0j 0+0j]  
]   
]  
]  
```  

### 从 Choi 构造

从 Choi 对象生成另一个 Kraus 对象。

请参考 [Choi](#tutorial_table_of_content_QI_Choi)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 6
@end_toggle

执行结果如下所示：
```bash  
Kra4: [Kraus:  
[Kraus_left:  
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j 1.4142135623731+0j]  
[0+0j 0+0j]  
]   
[ [0+0j 0+0j]  
[1.4142135623731+0j 0+0j]  
]   
]  
[Kraus_right:  
]  
]  
```  

### 从 Chi 构造

从 Chi 对象生成另一个 Kraus 对象。

请参考 [Chi](#tutorial_table_of_content_QI_Chi)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 7
@end_toggle

执行结果如下所示：
```bash  
Kra4: [Kraus:  
[Kraus_left:  
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j 1.4142135623731+0j]  
[0+0j 0+0j]  
]   
[ [0+0j 0+0j]  
[1.4142135623731+0j 0+0j]  
]   
]  
[Kraus_right:  
]  
]  
```  

### 从 SuperOp 构造

从 SuperOp 对象生成另一个 Kraus 对象。

请参考 [SuperOp](#tutorial_table_of_content_QI_SuperOp)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 8
@end_toggle

执行结果如下所示：
```bash  
Kra4: [Kraus:  
[Kraus_left:  
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j 1.4142135623731+0j]  
[0+0j 0+0j]  
]   
[ [0+0j 0+0j]  
[1.4142135623731+0j 0+0j]  
]   
]  
[Kraus_right:  
]  
]  
```  

### 从 PTM 构造

从 PTM 对象生成另一个 Kraus 对象。

请参考 [PTM](#tutorial_table_of_content_QI_PTM)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Constructing a Kraus object 9
@end_toggle

执行结果如下所示：
```bash  
Kra4: [Kraus:  
[Kraus_left:  
[ [1+0j 0+0j]  
[0+0j -1+0j]  
]   
[ [0+0j 1.4142135623731+0j]  
[0+0j 0+0j]  
]   
[ [0+0j 0+0j]  
[1.4142135623731+0j 0+0j]  
]   
]  
[Kraus_right:  
]  
]  
```  

## 获取内部数据

### 输入和输出维度

获取与Kraus对象对应的输入维度 `input_dim` 和输出维度 `output_dim`。

输出维度应等于算子矩阵的行数。输入维度应等于算子矩阵的列数。当前实现要求矩阵必须是方阵，因此输入和输出维度应相等。

[Kraus.get_input_dim的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.get_input_dim)

[Kraus.get_output_dim的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.get_output_dim)


@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Obtain internal data
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
[ [1+0j 0+0j]
[0+0j -1+0j]
] 
[ [0+0j -0+-1j]
[0+1j 0+0j]
] 
]
[Kraus_right:
[ [0+0j -0+-1j]
[0+1j 0+0j]
]  
[ [1+0j 0+0j]
[0+0j -1+0j]
]  
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
]
]

input_dim: 2
output_dim: 2
```

### 左算子列表

获取 Kraus 对象内部的左算子列表。

结果以`list[pyqpanda3.quantum_info.Matrix]`的形式返回。

[Kraus.left的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.left)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Get the list of left operators inside the Kraus object
@end_toggle

执行结果如下所示：
```bash
[[0.+0.j 1.+0.j]
 [1.+0.j 0.+0.j]]
[[ 1.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j]]
[[ 0.+0.j -0.-1.j]
 [ 0.+1.j  0.+0.j]]
```

### 右算子列表

获取 Kraus 对象内部的右算子列表。

结果以 `list[pyqpanda3.quantum_info.Matrix]` 的形式返回。

[Kraus.right的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.right)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Get the list of right operators inside the Kraus object
@end_toggle

执行结果如下所示：
```bash
[[ 0.+0.j -0.-1.j]
 [ 0.+1.j  0.+0.j]]
[[ 1.+0.j  0.+0.j]
 [ 0.+0.j -1.+0.j]]
[[0.+0.j 1.+0.j]
 [1.+0.j 0.+0.j]]
```

## 修改内部数据

### 清除内部数据

[Kraus.clear的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.clear)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Clear internal data
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
]
[Kraus_right:
]
]
```

### 追加Kraus

将另一个 Kraus 对象的内部数据追加到当前 Kraus 对象的内部数据末尾。

另一个 Kraus 对象的矩阵应与当前 Kraus 对象的内部矩阵具有相同的形状。

[Kraus.append的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.append)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Append the internal data of another Kraus object to the end of the internal data of the current Kraus object
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
[ [1+0j 0+0j]
[0+0j -1+0j]
] 
[ [0+0j -0+-1j]
[0+1j 0+0j]
] 
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
[ [1+0j 0+0j]
[0+0j -1+0j]
] 
[ [0+0j -0+-1j]
[0+1j 0+0j]
] 
]
[Kraus_right:
[ [0+0j -0+-1j]
[0+1j 0+0j]
]  
[ [1+0j 0+0j]
[0+0j -1+0j]
]  
[ [0+0j 1+0j]
[1+0j 0+0j]
]  
[ [0+0j -0+-1j]
[0+1j 0+0j]
]  
[ [1+0j 0+0j]
[0+0j -1+0j]
]  
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
]
]
```

### 向左算子列表添加矩阵对象

将矩阵对象中的数据添加到 Kraus 对象内部左算子列表的末尾。

矩阵对象的形状应与当前 Kraus 对象的内部矩阵形状相同。

[Kraus.left_push_back的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.left_push_back)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Add the data in the Matrix object to the end of the internal left operator list of the Kraus object
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
]
[Kraus_right:
]
]
```

### 向右算子列表添加矩阵对象

将矩阵对象中的数据添加到 Kraus 对象内部右算子列表的末尾。

矩阵对象的形状应与当前 Kraus 对象的内部矩阵形状相同。

[Kraus.right_push_back的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.right_push_back)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Add the data in the Matrix object to the end of the internal right operator list of the Kraus object
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
]
[Kraus_right:
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
]
]
```

### 向左算子列表追加numpy.ndarray

将表示二维数组的 `numpy.ndarray` 对象的数据追加到 Kraus 对象内部左算子列表的末尾。

`numpy.ndarray` 对象的形状应与当前 Kraus 对象的内部矩阵形状相同。

[Kraus.left_push_back的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.left_push_back)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Append the data from the numpy.ndarray object representing a two-dimensional array to the end of the internal left operator list within the Kraus object
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
]
[Kraus_right:
]
]
```

### 向右算子列表追加numpy.ndarray

将表示二维数组的 `numpy.ndarray` 对象的数据追加到 Kraus 对象内部右算子列表的末尾。

`numpy.ndarray` 对象的形状应与当前 Kraus 对象的内部矩阵形状相同。

[Kraus.right_push_back的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.right_push_back)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Append the data from the numpy.ndarray object representing a two-dimensional array to the end of the internal right operator list within the Kraus object operator list within the Kraus object
@end_toggle

执行结果如下所示：
```bash
Kra3: [Kraus:
[Kraus_left:
]
[Kraus_right:
[ [0+0j 1+0j]
[1+0j 0+0j]
] 
]
]
```

## 量子态的演化

[Kraus.evolve的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.evolve)

### 密度矩阵

对 DensityMatrix 对象进行演化，演化结果以 DensityMatrix 对象的形式返回。

DensityMatrix 对象的维度通过 `dim()` 方法获取，应等于 Kraus 对象的输入维度。

请参阅[密度矩阵](#tutorial_table_of_content_QI_DensityMatrix)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Evolution of quantum states
@end_toggle

执行结果如下所示：
```bash
res: [[1.49794191+0.j         0.19272168+0.17772383j]
 [0.19272168-0.17772383j 1.50205809+0.j        ]]
```

### 态矢量

对 StateVector 对象进行演化，演化结果以 DensityMatrix 对象的形式返回。

StateVector 对象的维度通过 `dim()` 方法获取，应等于 Kraus 对象的输入维度。

请参阅[密度矩阵](#tutorial_table_of_content_QI_DensityMatrix)。

请参阅[状态向量](#tutorial_table_of_content_QI_StateVector)。

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Evolution of the StateVector object is performed, and the result is returned as a DensityMatrix object
@end_toggle

执行结果如下所示：
```bash
res: [[0.5+0.j 0.5+0.j]
 [0.5+0.j 2.5+0.j]]
```

## 布尔函数

### 判等

判断两个 Kraus 对象的内部数据是否相等。

[Kraus.__eq__的API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Kraus.__eq__)

@add_toggle_python
    @snippet samples\python\QuantumInformation\Channel\Kraus.py Determine whether the internal data of two Kraus objects are equal
@end_toggle

执行结果如下所示：
```bash
True
```