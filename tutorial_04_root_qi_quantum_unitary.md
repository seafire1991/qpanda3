酉矩阵 {#tutorial_table_of_content_QI_Unitary}
=============================================================================

[TOC]

@prev_tutorial{tutorial_table_of_content_QI_KL_divergence}
@next_tutorial{tutorial_table_of_content_QI_Matrix}

-------------------------------------------------------------------------------------------------------------------------------
# 应用

## 量子线路的矩阵
获取量子线路 QCircuit 的酉矩阵。

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Unitary.__init__)


@add_toggle_python
    @snippet samples\python\QuantumInformation\Unitary.py Obtain the unitary matrix of the quantum circuit QCircuit
@end_toggle

执行结果如下所示：
```bash
[[0.        +0.j         1.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [1.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         1.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         1.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         1.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  0.53761923-0.84318774j 0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.53761923-0.84318774j]]
```

# 获取内部数据

## 获取 numpy.ndarray 形式的数据中
获取内部数据，结果将作为 `numpy.ndarray` 对象返回。

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Unitary.ndarray)


@add_toggle_python
    @snippet samples\python\QuantumInformation\Unitary.py Obtain internal data
@end_toggle

执行结果如下所示：
```bash
U [[0.        +0.j         1.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [1.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         1.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         1.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         1.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  0.53761923-0.84318774j 0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.53761923-0.84318774j]]
arr: [[0.        +0.j         1.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [1.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         1.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         1.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         1.        +0.j         0.        +0.j
  2.        +0.j         0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  0.53761923-0.84318774j 0.        +0.j        ]
 [0.        +0.j         0.        +0.j         0.        +0.j
  1.        +0.j         0.        +0.j         0.        +0.j
  2.        +0.j         0.53761923-0.84318774j]]
```

# 判等

判断两个 Unitary 对象的内部数据是否相等。

[API文档链接](@ref pyqpanda3.quantum_info.quantum_info.Unitary.__eq__)


@add_toggle_python
    @snippet samples\python\QuantumInformation\Unitary.py Determine whether the internal data of two Unitary objects are equal
@end_toggle

执行结果如下所示：
```bash
U2==U: True
```