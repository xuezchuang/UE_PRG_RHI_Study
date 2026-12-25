# S0 D3D12 常量缓冲上传链（`UpdateConstant` → `Version` → `CBVCache`）

> 计划：[LEARNING_PLAN.md](../LEARNING_PLAN.md) 看板 S0 · 状态：已完成 · 掌握度：`L3`

## 范围

`FD3D12ConstantBuffer::UpdateConstant` → `CommitNonComputeShaderConstants` → `SetConstantBuffer` → `FD3D12ConstantBuffer::Version` → `FD3D12FastConstantAllocator::Allocate` → `PipelineState.Common.CBVCache` → `SetRootConstantBuffers`。

## 已确认理解

- 2026-11-19：用户能准确区分 `UpdateConstant`（只写 CPU 侧 `ShadowData`）与 `Version`（Draw 前从上传堆分配 256B 对齐切片并 `Memcpy`，把 `Location.GetGPUVirtualAddress()` 记入 `CBVCache` 并标脏，最终在 `ApplyConstants` 录进 `SetGraphicsRootConstantBufferView`）。

## 校准问题

若连续两次 Draw 之间只改了 PS 的一个松散 `float` 参数，`bDiscardSharedConstants` 为 `false` 时 `TotalUpdateSize` 如何变化？为什么不会只拷贝那 4 个字节？

## 卡点 / 存疑

- 已澄清："动态根签名下 `CBVCache` 存的是 `D3D12_GPU_VIRTUAL_ADDRESS`，仅 `USE_STATIC_ROOT_SIGNATURE` 时才用到 `CBHandles`（CPU 描述符句柄）"。

## 关联

- `graph-bookmarks.json`（`tpviewport-rhi-thread-d3d12`）
- 后续：S1 `1.3 Pass 参数结构`（松散参数怎么变成常量缓冲）

## 过程记录

### 2026-11-19

- 从 `LEARNING_PROGRESS.md` 第 1 节原样迁入（范围、已确认理解、校准问题、卡点）。
