v0.1.2 {#changelog_0_1_2}
===========================

## 修复的错误  

1. 修复了在连续对线路应用控制操作时，控制语义显示非法量子比特错误的问题。  

2. 修复了对原始线路应用 `dagger` 语义后，再添加量子门，然后再次对线路应用 `dagger` 语义时出现的逻辑错误。  

3. 解决了初始状态准备接口不完整的问题，该问题可能导致算子类的噪声模拟异常（例如 [decoherence_error](@ref pyqpanda3.core.core.decoherence_error)、[amplitude_damping_error](@ref pyqpanda3.core.core.amplitude_damping_error)）。  

4. 修复了在量子程序和量子测量节点中修改 `cbits` 函数时，未能及时更新的问题。

