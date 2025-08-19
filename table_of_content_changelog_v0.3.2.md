v0.3.2 {#changelog_0_3_2}
===========================

## 新功能和重要的更新

1. 新增对MS门的支持。该逻辑门将用于未来与基于离子阱的转译进行集成。
```python
from pyqpanda3.core import MS,CPUQVM,QProg,QCircuit
from pyqpanda3.quantum_info import Unitary

cir = QCircuit()
cir << MS(0,1)
mat = Unitary(cir).ndarray()
print('mat of MS:',mat)
prog = QProg()
prog << cir
print('prog ir:',prog.originir())
qvm = CPUQVM()
qvm.run(prog,1)
stv = qvm.result().get_state_vector()
print('stv:',stv)
```
输出结果
```bash
mat of MS: [[0.70710678+0.j         0.        +0.j         0.        +0.j
  0.        -0.70710678j]
 [0.        +0.j         0.70710678+0.j         0.        -0.70710678j
  0.        +0.j        ]
 [0.        +0.j         0.        -0.70710678j 0.70710678+0.j
  0.        +0.j        ]
 [0.        -0.70710678j 0.        +0.j         0.        +0.j
  0.70710678+0.j        ]]
prog ir: QINIT 2
CREG 1
MS q[0],q[1]

stv: [(0.7071067811865476+0j), 0j, 0j, -0.7071067811865476j]
```

2. 增加对[分支](#branch_qprog_id)类型动态量子线路和[循环](#loop_qprog_id)类型动态量子线路的支持

3. 新增接口，允许用户[获得PauliOperator类对象中的内部数据](#pauli_operator_reveal_internal_data)

4. 新增接口，允许用户[获得用于模拟哈密顿量的泡利算子](#hamiltonian_pauli_operator)

5. 优化OriginBIS内部实现

6. OriginIR 部分新增自定义门（`QGATE`）转译功能
   
7. OriginIR 部分新增动态线路（`QIF` 和 `QWHILE`）转译功能

8. OpenQASM 部分新增动态线路（`if`）转译功能


