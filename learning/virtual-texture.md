# S2 虚拟纹理 VT（Virtual Texturing）

> 计划：[LEARNING_PLAN.md](../LEARNING_PLAN.md) 第 5 节 S2 · 状态：下一个 · 掌握度：待自评

## 范围

先 SVT（流送 VT）：材质采样 → feedback 写入 → GPU→CPU 回读 → 请求收集 → 生产与上传 → 页表更新 → 正确 mip 可采样，跨哪些线程和帧。再 RVT（运行时 VT，GPU 现画）。

原记录的两条路线都包含在内：路线 A（材质 / Shader 侧 VT 采样与 Feedback 写入）= 2.4–2.6；路线 B（`FVirtualTextureSystem` / `FVirtualTextureSpace` / `FVirtualTexturePhysicalSpace` 与 Tile 上传 / Feedback 回读）= 2.2、2.7–2.10。

## 知识点清单

锚点见计划第 5 节 S2。

| # | 知识点 | 状态 | 日期 | 证据 / 备注 |
| :--- | :--- | :--- | :--- | :--- |
| 2.1 | 动机与概念（mip 流送 vs tile；软件页表 vs D3D12 Reserved Resource） | ☐ | | |
| 2.2 | 资源与对象（Space / PhysicalSpace / PagePool / Allocator） | ☐ | | |
| 2.3 | 生产者（`IVirtualTexture`、`FUploadingVirtualTexture`） | ☐ | | |
| 2.4 | 材质翻译（`TextureSample` → `AcquireVTStackIndex`） | ☐ | | |
| 2.5 | Shader 两步采样（页表 → 物理图集） | ☐ | | |
| 2.6 | Feedback 写入 | ☐ | | |
| 2.7 | GPU→CPU 回读 | ☐ | | |
| 2.8 | 请求收集（`GatherRequests`） | ☐ | | |
| 2.9 | 生产与上传（`ProducePageData`、chunk / transcode） | ☐ | | |
| 2.10 | 页表更新与驱逐（`ApplyUpdates`、LRU） | ☐ | | |
| 2.11 | 线程与延迟（兜底 mip、隔几帧可见） | ☐ | | |
| 2.12 | RVT（选修：Adaptive VT、Lightmap VT） | ☐ | | |

## 已确认理解

- 待自评（刚完成普通纹理与 RHI 描述符基础准备，准备切入 VT）。

## 校准问题

一个像素第一次采样到未驻留的 page，这一帧显示什么？从 feedback 写入到这个 page 真正可采样，经过哪几步、跨哪几个线程、大约隔几帧？

## 卡点 / 存疑

- 待开始。

## 关联

- 前置：S1 RDG（[rdg](rdg.md)）；S0 Texture2D 创建与上传（Graph `texture2d-create-upload`）；S0 描述符堆（[d3d12-descriptor-heap](d3d12-descriptor-heap.md)）
- 对照：`ReadbackBuffer` 与局部纹理上传（`UpdateTexture2D` / `CopyTextureRegion`），对照 SnowEngine
- 后续复用同一思路：S5 Nanite 流送、S6 VSM、S7c Lumen Surface Cache
- 可插入：S9 `9.3 提交`（讲 2.7 回读的 fence 时）

## 过程记录

### 2026-11-19

- 从 `LEARNING_PROGRESS.md` 第 3 节迁入：原"范围：待定（路线 A / 路线 B）"已并入上面的范围；"已确认理解"、"卡点"、"关联"原文保留。
- 按计划推荐，先做 S1 RDG，VT 标为下一个。
