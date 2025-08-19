量子线路 {#tutorial_quantum_circuit}  
=============================================================  

[TOC]  

@prev_tutorial{tutorial_circuit_and_program}  
@next_tutorial{tutorial_quantum_program}  

-------------------------------------------------------------------------------------------------------------------------------

# 量子线路  

量子线路（Quantum Circuit），又称量子逻辑线路（Quantum Logic Circuit），是最常见的通用量子计算模型。它们以抽象概念表示作用于量子比特（qubits）的线路，并由多个逻辑门组成。通常，计算结束后需要进行量子测量来读取结果。  
与传统线路通过金属导线传输电压或电流信号不同，量子线路中的“导线”实际上是时间的延续。这意味着量子比特的状态会随着时间自然演化，并按照哈密顿算子（Hamiltonian Operator）的指示进行演化，直到遇到逻辑门并被操作。  
由于组成量子线路的每个量子逻辑门都是<strong>酉矩阵（Unitary Matrix）</strong>，因此整个量子线路本身也是一个大型酉矩阵。  

## 类的初始化  

可以通过以下三种方式初始化量子线路 [QCircuit](@ref pyqpanda3.core.core.QCircuit)： 

1. **默认构造函数**

	@add_toggle_python
	```python
	circuit = QCircuit()
	```
	@end_toggle

2. **指定量子比特数**

	@add_toggle_python
	```python
	circuit = QCircuit(3)  # 创建一个包含 3 个量子比特的线路。
	```
	@end_toggle

3. **拷贝构造函数**

	@add_toggle_python
	```python
	circuit_copy = QCircuit(circuit)
	```
	@end_toggle


## 基本方法

- **获取线路大小**

	使用 [size](@ref pyqpanda3.core.core.QCircuit.size) 方法获取线路大小。示例如下所示：

	@add_toggle_python
	```python
	size = circuit.size()
	```
	@end_toggle

- **添加操作**  

	可以使用 [append](@ref pyqpanda3.core.core.QCircuit.append) 方法或 [<<](@ref pyqpanda3.core.core.QCircuit.__lshift__) 操作符向线路中添加逻辑门或其他线路。示例如下所示：

	@add_toggle_python
	```python
	circuit.append(H(0))  # 添加一个逻辑门
	circuit << H(0)        # 使用操作符重载
	```
	@end_toggle


## 线路管理

- **清空线路**

	使用 [clear](@ref pyqpanda3.core.core.QCircuit.clear) 方法清空线路。示例如下所示：

	@add_toggle_python
	```python
	circuit.clear()
	```
	@end_toggle

- **获取量子比特**  

	使用 [qubits](@ref pyqpanda3.core.core.QCircuit.qubits) 方法获取线路中涉及的量子比特。示例如下所示：

	@add_toggle_python
	```python
	qubits = circuit.qubits()
	```
	@end_toggle

- **目标与控制量子比特**  

	使用 [target_qubits](@ref pyqpanda3.core.core.QCircuit.target_qubits) 获取目标量子比特，使用 [control_qubits](@ref pyqpanda3.core.core.QCircuit.control_qubits) 获取控制量子比特。示例如下所示：

	@add_toggle_python
	```python
	target_qubits = circuit.target_qubits()
	control_qubits = circuit.control_qubits()
	```
	@end_toggle


## 线路属性

- **设置共轭转置属性**  

	使用 [dagger](@ref pyqpanda3.core.core.QCircuit.dagger) 方法设置线路的共轭转置（Dagger）。如果当前线路已是共轭转置状态，则会取消该属性。示例如下所示：

	@add_toggle_python
	```python
	dagger_circuit = circuit.dagger()  # 设置线路的共轭转置版本
	```
	@end_toggle


## 控制操作

- **设置与清除控制量子比特**  

	使用 [control](@ref pyqpanda3.core.core.QCircuit.control) 和 [clear_control](@ref pyqpanda3.core.core.QCircuit.clear_control) 方法设置和清除控制量子比特。示例如下所示：

	@add_toggle_python
	```python
	circuit.control([1, 2])  # 设置控制量子比特
	circuit.clear_control()  # 清除控制量子比特
	```
	@end_toggle


## 线路名称

- **设置和获取线路名称**  

	使用 [set_name](@ref pyqpanda3.core.core.QCircuit.set_name) 和 [name](@ref pyqpanda3.core.core.QCircuit.name) 方法设置和获取线路名称。示例如下所示：

	@add_toggle_python
	```python
	circuit.set_name("Circuit_888")
	name = circuit.name()
	```
	@end_toggle


## 操作与层  

- **列出线路操作**  

	使用 [gate_operations](@ref pyqpanda3.core.core.QCircuit.gate_operations) 方法获取线路中的操作列表。示例如下所示：

	@add_toggle_python
	```python
	operations = circuit.gate_operations()
	```
	@end_toggle

- **计算操作数量**  

	使用 [count_ops](@ref pyqpanda3.core.core.QCircuit.count_ops) 方法统计线路中逻辑门的数量。示例如下所示：

	@add_toggle_python
	```python
	operation_count = circuit.count_ops()
	```
	@end_toggle

- **获取线路深度**  

	使用 [depth](@ref pyqpanda3.core.core.QCircuit.depth) 方法获取线路的深度。示例如下所示：

	@add_toggle_python
	```python
	depth = circuit.depth()
	```
	@end_toggle

- **展开线路**  

	使用 [expand](@ref pyqpanda3.core.core.QCircuit.expand) 方法获取展开后的线路副本。示例如下所示：

	@add_toggle_python
	```python
	expanded_circuit = circuit.expand()
	```
	@end_toggle


## 示例用法  

以下是一个简单示例，演示如何创建 `QCircuit`，添加操作，并获取相关属性：

@add_toggle_python
```python
# 导入QCircuit类
from pyqpanda3.core import QCircuit,H,CNOT

# Create a quantum circuit with 2 qubits
circuit = QCircuit(2)

# 插入门操作
circuit << H(0)  # 将H门作用至第0个量子比特
circuit << CNOT(0,1)  # 在量子比特0,1上作用CNOT门

# 打印线路属性
print("Circuit Size:", circuit.size())
print("Qubits:", circuit.qubits())
print("Operations:", circuit.count_ops(False))
print("Circuit Depth:", circuit.depth(False))
```
@end_toggle  

运行结果：
```python
Circuit Size: 2
Qubits: [0, 1]
Operations: {'CNOT': 1, 'H': 1}
Circuit Depth: 2
```