量子程序 {#tutorial_quantum_program}
=============================================================

[TOC]

@prev_tutorial{tutorial_quantum_circuit}
@next_tutorial{tutorial_dynamic_circuit}

-------------------------------------------------------------------------------------------------------------------------------
# QProg

量子编程用于编写和构建量子程序，通常被理解为一系列操作的序列。由于量子算法中也包含经典计算，业界普遍认为，在不久的将来出现的量子计算机将是混合结构，由两个主要部分组成，其中一部分是负责执行经典计算和控制的经典计算机；另一部分是负责执行量子计算的量子设备。QPanda3 将量子程序的编程过程视为经典程序执行的一部分，整个外围主机程序必须包含创建量子程序的部分。


## 构造函数

可以使用多个构造函数创建 [QProg](@ref pyqpanda3.core.core.QProg) 实例：

1. **默认构造函数**

  @add_toggle_python
  ```python
  prog = QProg()
  ```
  @end_toggle

2. **带量子比特数量的构造函数**

  @add_toggle_python
  ```python
  prog = QProg(qubits_num)
  ```
  @end_toggle

3. **拷贝构造函数**

  @add_toggle_python
  ```python
  prog_copy = QProg(prog)
  ```
  @end_toggle

4. **基于量子线路的构造函数**

  @add_toggle_python
  ```python
  circuit = QCircuit()
  prog = QProg(circuit)
  ```
  @end_toggle


## 成员函数

以下函数可用于操作和查询 `QProg` 实例：

- **追加操作**

  你可以追加量子门、量子线路或测量操作：
  @add_toggle_python
  ```python
  prog.append(H(0))
  prog.append(QCircuit())
  prog.append(measure(0,0))
  ```
  @end_toggle

- **运算符重载**

  你可以使用 `<<` 运算符追加节点：
  @add_toggle_python
  ```python
  prog << H(0) << QCircuit() << measure(0,0)
  ```
  @end_toggle

- **查询属性**

  使用 [qubits_num](@ref pyqpanda3.core.core.QProg.qubits_num) 和 [cbits_num](@ref pyqpanda3.core.core.QProg.cbits_num) 函数获取量子比特和经典比特的数量：
  @add_toggle_python
  ```python
  num_qubits = prog.qubits_num()
  num_cbits = prog.cbits_num()
  ```
  @end_toggle

- **获取量子比特和经典比特**

  使用 [qubits](@ref pyqpanda3.core.core.QProg.qubits) 和 [cbits](@ref pyqpanda3.core.core.QProg.cbits) 函数检索量子比特和经典比特的列表：
  @add_toggle_python
  ```python
  qubits = prog.qubits()
  cbits = prog.cbits()
  ```
  @end_toggle

- **获取操作**
  
  使用 [operations](@ref pyqpanda3.core.core.QProg.operations) 函数检索程序中的所有操作：
  @add_toggle_python
  ```python
  operations = prog.operations()
  ```
  @end_toggle

- **量子门操作**
  
  使用 [gate_operations](@ref pyqpanda3.core.core.QProg.gate_operations) 函数获取量子门操作列表，参数的含义是是否仅获取双量子比特门：
  @add_toggle_python
  ```python
  gates = prog.gate_operations(only_q2=False)
  ```
  @end_toggle

- **统计操作数**
  
  使用 [count_ops](@ref pyqpanda3.core.core.QProg.count_ops) 函数统计程序中的操作数，参数的含义是是否仅统计双量子比特门：
  @add_toggle_python
  ```python
  count = prog.count_ops(only_q2=False)
  ```
  @end_toggle

- **计算程序深度**
  
  使用 [depth](@ref pyqpanda3.core.core.QProg.depth) 函数获取程序的深度，参数的含义是是否仅计算双量子比特门：
  @add_toggle_python
  ```python
  depth = prog.depth(only_q2=False)
  ```
  @end_toggle

- **扁平化与转换为量子线路**

  使用 [flatten](@ref pyqpanda3.core.core.QProg.flatten) 和 [to_circuit](@ref pyqpanda3.core.core.QProg.to_circuit) 函数将程序扁平化或转换为量子线路：
  @add_toggle_python
  ```python
  flat_prog = prog.flatten()
  circuit = prog.to_circuit()
  ```
  @end_toggle

- **清空程序**

  使用 [clear](@ref pyqpanda3.core.core.QProg.clear) 函数清除程序中的所有操作：
  @add_toggle_python
  ```python
  prog.clear()
  ```
  @end_toggle

- **转指令文件**

  使用 [to_instruction](@ref pyqpanda3.core.core.QProg.to_instruction) 函数将程序转成本源量子云芯片支持的指令文件。
使用该接口需要保证量子程序中已经全部是芯片的基础指令（RPhi、CZ、Measure和ECHO）。
to_instruction有三个参数，第一个参数是指定的芯片后端，第二个参数是转指令过程中qubit的偏移量，第三个参数是是否使用pattern对指令进行分层。
  @add_toggle_python
    ```python
    from pyqpanda3.core import *
    all_qbits = list(range(10))
    circuit = random_qcircuit(all_qbits, 10, ["RPHI", "CZ"])

    prog_1 = QProg()
    prog_1 << circuit
    for i in all_qbits:
        prog_1 << measure(i, i)

    json = prog_1.to_instruction(backend,0,False)
    print(json)
    ```
  @end_toggle

## 示例用法

以下是一个创建量子程序、运行量子程序并测量结果的简单示例：

@add_toggle_python
@snippet samples/python/circuit_and_program.py QProg Example
@end_toggle

运行结果：
```python
          ┌─┐               ┌─┐
q_0:  |0>─┤H├ ───*── ───────┤M├ ────────── ────────── ───────
          └─┘ ┌──┴─┐        └╥┘        ┌─┐
q_1:  |0>──── ┤CNOT├ ───*────╫─ ───────┤M├ ────────── ───────
              └────┘ ┌──┴─┐  ║         └╥┘        ┌─┐
q_2:  |0>──── ────── ┤CNOT├──╫─ ───*────╫─ ───────┤M├ ───────
                     └────┘  ║  ┌──┴─┐  ║         └╥┘  ┌─┐
q_3:  |0>──── ────── ────────╫─ ┤CNOT├──╫─ ───*────╫─ ─┤M├───
                             ║  └────┘  ║  ┌──┴─┐  ║   └╥┘┌─┐
q_4:  |0>──── ────── ────────╫─ ────────╫─ ┤CNOT├──╫─ ──╫─┤M├
                             ║          ║  └────┘  ║    ║ └╥┘
 c :   / ════════════════════╩══════════╩══════════╩════╩══╩═
                              0          1          2    3  4


{'00000': 0.478515625, '11111': 0.521484375}
```
