# UE 源码与 RHI 学习进度记录

> 本文件用于跨对话持久化已掌握的知识点、已验证的源码链路理解以及下一阶段学习目标。
> 级别定义：`L0` 未接触 · `L1` 知其然 · `L2` 能复述 · `L3` 能独立定位 · `L4` 能迁移（能对照 SnowEngine / D3D12 底层并自主排查）

## 进度总览

| 主题 | 状态 | 覆盖度 | 掌握度 | 最后更新 |
| :--- | :--- | :--- | :--- | :--- |
| D3D12 常量缓冲上传链（`UpdateConstant` → `Version` → `CBVCache`） | 已完成 | 已核对核心链路 | `L3` | 2026-11-19 |
| D3D12 描述符堆与资源寻址（`SetSRVs` / 离线 vs Online 堆 / GPUVA） | 已完成 | 已核对核心链路与回收机制 | `L4` | 2026-11-19 |
| 虚拟纹理（Virtual Texturing: Page Table / Physical Pool / Feedback） | `进行中` | 待开始 | `L0` | 2026-11-19 |

---

## 详细记录

### 1. D3D12 常量缓冲上传链（`UpdateConstant` → `Version` → `CBVCache`）

- **范围**：`FD3D12ConstantBuffer::UpdateConstant` → `CommitNonComputeShaderConstants` → `SetConstantBuffer` → `FD3D12ConstantBuffer::Version` → `FD3D12FastConstantAllocator::Allocate` → `PipelineState.Common.CBVCache` → `SetRootConstantBuffers`。
- **已确认理解**：
  - 2026-11-19：用户能准确区分 `UpdateConstant`（只写 CPU 侧 `ShadowData`）与 `Version`（Draw 前从上传堆分配 256B 对齐切片并 `Memcpy`，把 `Location.GetGPUVirtualAddress()` 记入 `CBVCache` 并标脏，最终在 `ApplyConstants` 录进 `SetGraphicsRootConstantBufferView`）。
- **校准问题**：若连续两次 Draw 之间只改了 PS 的一个松散 `float` 参数，`bDiscardSharedConstants` 为 `false` 时 `TotalUpdateSize` 如何变化？为什么不会只拷贝那 4 个字节？
- **卡点/存疑**：已澄清“动态根签名下 `CBVCache` 存的是 `D3D12_GPU_VIRTUAL_ADDRESS`，仅 `USE_STATIC_ROOT_SIGNATURE` 时才用到 `CBHandles`（CPU 描述符句柄）”。
- **关联**：`graph-bookmarks.json` (`tpviewport-rhi-thread-d3d12`)。

### 2. D3D12 描述符堆与资源寻址（`SetSRVs` / 离线 vs Online 堆 / GPUVA）

- **范围**：`FD3D12DescriptorCache::SetSRVs`、`FD3D12OfflineDescriptorManager`、`FD3D12SubAllocatedOnlineHeap` / `FD3D12OnlineDescriptorManager`，以及 SnowEngine 对照（`GpuBuffer`、`PixelBuffer`、`ColorBuffer`、`DescriptorHeap`、`DynamicDescriptorHeap`、`Renderer.cpp`）。
- **已确认理解**：
  - 2026-11-19：用户能主动迁移并准确阐述：
    1. `ID3D12Resource::GetGPUVirtualAddress()` 只对 `D3D12_RESOURCE_DIMENSION_BUFFER` 有效，纹理（`TEXTURE1D/2D/3D`）返回 `0`，且 `ID3D12Resource` 没有 `GetCPUVirtualAddress()`，CPU 访问需通过 `Map()`。
    2. 上传堆（频繁 CPU 写入）与默认堆（静态 VB/IB、Root SRV/UAV）拿 GPUVA 的不同用途，并自主核对了 SnowEngine 中 `GpuBuffer` 实际只用到 VB/IB 视图。
    3. 描述符堆 `FLAG_NONE`（仅 CPU Handle，如离线堆、RTV/DSV）与 `FLAG_SHADER_VISIBLE`（CPU + GPU Handle，仅 `CBV_SRV_UAV` / `SAMPLER`）的区别，以及 `CopyDescriptors` 从绑定好资源的离线 `Src` 拷往未绑定资源的可见 `Dest` 的完整逻辑。
    4. 离线槽位随 View 析构通过 `FreeList` 归还，Online Block 需走 `DeferredDelete` 等 GPU Fence 完成后由 EOP `Recycle` 回收。
- **校准问题**：`SetSRVs` 末尾为什么必须对 `OutsideCurrentTableRegisterMask` 重新调用 `Cache.Dirty(...)`？
- **卡点/存疑**：无（已全部打通）。
- **关联**：`D:\graph\SnowEngine\Source\Core\DescriptorHeap.cpp`、`D:\graph\SnowEngine\Source\Model\Renderer.cpp:239`、`D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12DescriptorCache.cpp:399`。

### 3. 虚拟纹理（Virtual Texturing）

- **范围**：待定（可选路线 A：材质/Shader VT 采样与 Feedback 写入；路线 B：`FVirtualTextureSystem` / `FVirtualTextureSpace` / `FVirtualTexturePhysicalSpace` 与 Tile 上传/Feedback 回读）。
- **已确认理解**：`待自评`（刚完成普通纹理与 RHI 描述符基础准备，准备切入 VT）。
- **校准问题**：待学习后校准。
- **卡点/存疑**：待开始。
- **关联**：后续可结合 `ReadbackBuffer` 与局部纹理上传（`UpdateTexture2D` / `CopyTextureRegion`）对照 SnowEngine。
