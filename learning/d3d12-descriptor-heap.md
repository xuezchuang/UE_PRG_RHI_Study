# S0 D3D12 描述符堆与资源寻址（`SetSRVs` / 离线 vs Online 堆 / GPUVA）

> 计划：[LEARNING_PLAN.md](../LEARNING_PLAN.md) 看板 S0 · 状态：已完成 · 掌握度：`L4`

## 范围

`FD3D12DescriptorCache::SetSRVs`、`FD3D12OfflineDescriptorManager`、`FD3D12SubAllocatedOnlineHeap` / `FD3D12OnlineDescriptorManager`，以及 SnowEngine 对照（`GpuBuffer`、`PixelBuffer`、`ColorBuffer`、`DescriptorHeap`、`DynamicDescriptorHeap`、`Renderer.cpp`）。

## 已确认理解

- 2026-11-19：用户能主动迁移并准确阐述：
  1. `ID3D12Resource::GetGPUVirtualAddress()` 只对 `D3D12_RESOURCE_DIMENSION_BUFFER` 有效，纹理（`TEXTURE1D/2D/3D`）返回 `0`，且 `ID3D12Resource` 没有 `GetCPUVirtualAddress()`，CPU 访问需通过 `Map()`。
  2. 上传堆（频繁 CPU 写入）与默认堆（静态 VB/IB、Root SRV/UAV）拿 GPUVA 的不同用途，并自主核对了 SnowEngine 中 `GpuBuffer` 实际只用到 VB/IB 视图。
  3. 描述符堆 `FLAG_NONE`（仅 CPU Handle，如离线堆、RTV/DSV）与 `FLAG_SHADER_VISIBLE`（CPU + GPU Handle，仅 `CBV_SRV_UAV` / `SAMPLER`）的区别，以及 `CopyDescriptors` 从绑定好资源的离线 `Src` 拷往未绑定资源的可见 `Dest` 的完整逻辑。
  4. 离线槽位随 View 析构通过 `FreeList` 归还，Online Block 需走 `DeferredDelete` 等 GPU Fence 完成后由 EOP `Recycle` 回收。

## 校准问题

`SetSRVs` 末尾为什么必须对 `OutsideCurrentTableRegisterMask` 重新调用 `Cache.Dirty(...)`？

## 卡点 / 存疑

- 无（已全部打通）。

## 关联

- `D:\graph\SnowEngine\Source\Core\DescriptorHeap.cpp`
- `D:\graph\SnowEngine\Source\Model\Renderer.cpp:239`
- `D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12DescriptorCache.cpp:399`
- 后续：S2 VT 的页表纹理与物理图集各自怎么建 SRV

## 过程记录

### 2026-11-19

- 从 `LEARNING_PROGRESS.md` 第 2 节原样迁入（范围、已确认理解、校准问题、卡点、关联）。
