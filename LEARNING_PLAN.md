# UE 源码学习大计划

> 引擎：UE 5.2.1（`D:\UnrealEngine`）· 对照：`D:\graph\SnowEngine`（主）、d3d12book Ssao（最小样例）
> 本文件 = 路线图 + 总览看板。每个主题的过程记录在 [`learning/`](learning/) 下的子文件。
> 建立：2026-11-19。源码锚点按 5.2.1 核对过；引擎换版本时按符号重新搜索，不要信旧行号。

## 1. 使用规则

**平时只讲不写。** 你提问，AI 按 AGENTS.md 的详细讲解模式（中文、对照 SnowEngine、分清线程与 CPU/GPU 边界）解释，不自动改任何记录。

**你说"更新"时才写**，一次做完这四件事：

1. 当前主题子文件的「过程记录」追加一条：日期、这轮讲了哪些知识点、关键符号与锚点、你复述或提问的要点、还没解决的疑问。
2. 子文件「知识点清单」里改对应点的状态。
3. 本文件「看板」对应行：状态、覆盖度、掌握度、最后更新。
4. 主题学完时，把下一个主题改成 `进行中`。全文始终只有一个 `进行中`。

**两个轴，不混用**（同 AGENTS.md）：

- **覆盖度**：源码链路核对到哪一步。AI 只按源码证据填。
- **掌握度**：你懂到哪。`L0` 未接触 · `L1` 知其然 · `L2` 能复述 · `L3` 能独立定位（自己走链路，说清数据归属、线程、生命周期）· `L4` 能迁移（对照 SnowEngine/D3D12，能预测影响、能调试）。
  - 你说"讲明白了 / 懂了" → 知识点记 `☑（自评）`，主题掌握度最多记到 `L2（自评）`。
  - 你答对该主题的校准题、用自己的话复述整条链、或在调试器/代码里用上 → 才升 `L3`/`L4`，并写一行证据。
  - 没有证据时写 `待自评`，不猜。

**知识点状态**：`☐` 未讲 · `◐` 已讲解（AI 已按源码走过）· `☑` 已理解（你确认或有证据）· `⊘` 跳过（注明原因）

**子文件按需建**：主题开始时才建（模板见第 6 节），不预先铺一堆空文件。知识点的定义和源码锚点以本文件第 5 节为准，子文件只记状态和过程。

## 2. 推荐顺序与理由

### 下一步：先 S1 RDG 速通（7 个点，偏小），再进 S2 虚拟纹理

VT 在 5.2.1 里每一步都跑在 RDG 上。不先懂 RDG，VT 每讲一步都要停下来补 RDG：

- `FVirtualTextureSystem::Update(FRDGBuilder&, ...)` — `VirtualTextureSystem.cpp:2747`；渲染器里由 `BeginUpdate` / `EndUpdate` 驱动 — `DeferredShadingRenderer.cpp:2815` / `:2818`
- 页表更新 `FVirtualTextureSpace::ApplyUpdates(System, FRDGBuilder&)` — `VirtualTextureSpace.cpp:346`
- 反馈回读 `FVirtualTextureFeedback::TransferGPUToCPU(FRDGBuilder&, FRDGBuffer*, ...)` — `VirtualTextureFeedback.cpp:215`
- 反馈缓冲 `VirtualTextureFeedbackBegin` / `End` 包住大半个 `Render()` — `DeferredShadingRenderer.cpp:2601` / `:4075`

如果你想直接进 VT，也可以：把 S1 的 1.1–1.6 当作 VT 第一步顺手讲，只是节奏会更碎。

### 为什么 VT 放第二站

它直接建立在你已经会的东西上（Texture2D 上传、描述符、上传堆、回读），又是 UE 里"虚拟化资源"思路最简单的一例：虚拟地址空间 + 页表 + 物理池 + 按需请求。同一套思路后面还会出现三次：

| 后续系统 | 对应 VT 的哪一块 | 不同点（推断，到对应阶段核对） |
| :--- | :--- | :--- |
| 虚拟阴影贴图 VSM（S6） | 页表 + 物理页池 | 需要哪些页在 GPU 上直接标记和分配，不走 CPU 回读 |
| Nanite 流送（S5） | 按需请求 page + GPU 反馈 | 流送的是几何 cluster page，不是纹理 tile |
| Lumen Surface Cache（S7c） | 图集里分配/回收页 | 内容由 GPU 捕获 mesh card 生成，不是从磁盘读 |

### 全局光照什么时候做

排在 **S7**，在 S3 场景/可见性、S5 Nanite、S6 光照与阴影之后。Lumen 直接消费这些东西：

- GBuffer、直接光照与阴影（Surface Cache 上的直接光照）← S6
- 距离场（软件追踪）← S7b
- Mesh Card 捕获（Nanite 网格走 `DrawLumenMeshCapturePass`，`NaniteMaterials.cpp:1922`）← S5
- 全程是 RDG + compute ← S1

粗估：S1–S6 共 44 个知识点（不含 S9 穿插）。假设每周 4–5 个点，GI 在第 9–11 周开始。这只是假设节奏，按你的实际速度调整。

## 3. 路线图

```text
S0 已有基础：线程 / InitResource / Texture 上传 / Draw / PSO / 材质预览 / 常量缓冲 / 描述符堆
 └─ S1 RDG 与 Pass 骨架                      ← 进行中（推荐）
     ├─ S2 虚拟纹理 VT（SVT → RVT）            ← 下一个
     ├─ S3 场景表示、可见性与 GPUScene
     │    └─ S4 材质与 Shader 系统·第二轮
     │         └─ S5 Nanite            （流送思路接 S2）
     │              └─ S6 延迟光照与阴影（VSM 页表接 S2，VSM 光栅接 S5）
     │                   └─ S7 全局光照：S7a 传统 GI → S7b 距离场 → S7c Lumen
     └─ S8 后处理与时域（TAA / TSR）       可在 S6 之后任意时间
S9 RHI / D3D12 深层：穿插，在其他阶段碰到 RHI 细节时插入
E  引擎核心（UObject / GC / 模块 / 资源加载 / TaskGraph）：选修，不排期
```

## 4. 看板

`已有链路` = 源码链路已在 Graph 书签或博客里记录过，但还没做掌握度校准。想确认时让 AI 出该链的校准题。
`入口已核对` = 2026-11-19 已在 5.2.1 源码里确认入口文件和符号存在、行号可用，链路本身还没走。

| 阶段 | 主题 | 状态 | 覆盖度 | 掌握度 | 子文件 | 最后更新 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| S0 | 渲染命令：GameThread → TaskGraph → RenderThread | 已有链路 | Graph `render-command`、博客 `render-command-chain` | 待自评 | — | — |
| S0 | 资源初始化 `InitResource` | 已有链路 | Graph `render-target-init`、博客 `init-resource-chain` | 待自评 | — | — |
| S0 | Texture2D 创建与上传 | 已有链路 | Graph `texture2d-create-upload` | 待自评 | — | — |
| S0 | 一次 Draw：MeshDrawCommand → RHI → D3D12 | 已有链路 | Graph `mesh-draw`、`tpviewport-*` | 待自评 | — | — |
| S0 | PSO：查缓存与创建 | 已有链路 | Graph `pso-cache-create` | 待自评 | — | — |
| S0 | 一帧：Tick → 视口 → Slate → 渲染器 | 已有链路 | Graph `frame` | 待自评 | — | — |
| S0 | 材质预览：BasePass PS 入口、图翻译、uniform 表达式 | 已有链路 | AGENTS.md 路线 1–5、Graph `material-shaders` | 待自评 | — | — |
| S0 | D3D12 常量缓冲上传链 | 已完成 | 已核对核心链路 | `L3` | [d3d12-constant-buffer](learning/d3d12-constant-buffer.md) | 2026-11-19 |
| S0 | D3D12 描述符堆与资源寻址 | 已完成 | 已核对核心链路与回收机制 | `L4` | [d3d12-descriptor-heap](learning/d3d12-descriptor-heap.md) | 2026-11-19 |
| S1 | RDG 与 Pass 骨架 | `进行中` | 入口已核对 | 待自评 | [rdg](learning/rdg.md) | 2026-11-19 |
| S2 | 虚拟纹理 VT | 下一个 | 入口已核对 | 待自评 | [virtual-texture](learning/virtual-texture.md) | 2026-11-19 |
| S3 | 场景表示、可见性与 GPUScene | 未开始 | 入口已核对 | 待自评 | — | — |
| S4 | 材质与 Shader 系统·第二轮 | 未开始 | 入口已核对 | 待自评 | — | — |
| S5 | Nanite | 未开始 | 入口已核对 | 待自评 | — | — |
| S6 | 延迟光照与阴影（含 VSM） | 未开始 | 入口已核对 | 待自评 | — | — |
| S7a | 传统与预计算 GI | 未开始 | 部分入口待核对 | 待自评 | — | — |
| S7b | 距离场 | 未开始 | 部分入口待核对 | 待自评 | — | — |
| S7c | Lumen | 未开始 | 入口已核对 | 待自评 | — | — |
| S8 | 后处理与时域 | 未开始 | 入口已核对 | 待自评 | — | — |
| S9 | RHI / D3D12 深层 | 穿插 | 入口已核对 | 待自评 | — | — |
| E | 引擎核心 | 选修 | 待核对 | 待自评 | — | — |

## 5. 各阶段知识点

写法：`编号 名称`：要讲清什么 — 关键符号（锚点）— 对照。路径省略前缀时：`.cpp` 在 `Engine\Source\Runtime\<模块>\Private\` 下，`.ush/.usf` 在 `Engine\Shaders\Private\` 下。

### S1 RDG 与 Pass 骨架（7 点）

目标：看懂任何一个 `AddPass`，知道资源何时分配、barrier 谁来插、lambda 何时执行。后面所有阶段都靠它。

- `1.1 一帧一个 Builder`：录制期与执行期分开 — `RenderViewFamilies_RenderThread`（`Renderer/SceneRendering.cpp:4328`）在 `:4353` 构造 `FRDGBuilder`，传进 `FDeferredShadingSceneRenderer::Render(FRDGBuilder&)`（`DeferredShadingRenderer.cpp:2411`）— 对照：SnowEngine 直接往 command list 录，没有"先建图后执行"。
- `1.2 RDG 资源`：`GraphBuilder.CreateTexture/CreateBuffer` 只建描述和句柄（`FRDGTextureRef` / `FRDGBufferRef`），真实 RHI 资源到执行期才从池或 transient 分配；`RegisterExternalTexture`、`QueueTextureExtraction`、`ConvertToExternalTexture` 让跨帧资源进出图 — 对照：SnowEngine `RenderBuffer\` 手工持有。
- `1.3 Pass 参数结构`：`BEGIN_SHADER_PARAMETER_STRUCT`、`SHADER_PARAMETER_RDG_TEXTURE`、`SHADER_PARAMETER_RDG_BUFFER_UAV`、`RENDER_TARGET_BINDING_SLOTS`（`RenderCore/Public/ShaderParameterMacros.h`）。同一个结构既是 shader 绑定表，又是 RDG 依赖声明 — 接回 S0 常量缓冲：松散参数怎么变成常量缓冲。
- `1.4 AddPass`：只存 lambda、参数和标志（Raster / Compute / AsyncCompute / Copy / NeverCull）；常用封装在 `RenderCore/Public/RenderGraphUtils.h`（`FComputeShaderUtils::AddPass`、`AddCopyTexturePass`、`AddClearUAVPass`）。
- `1.5 Compile`：`FRDGBuilder::Compile`（`RenderCore/RenderGraphBuilder.cpp:1239`）建依赖、剔除没人用的 pass、合并 render pass、规划 transient 别名；`CollectPassBarriers`（`:2984`）算每个 pass 前后的资源状态转换 — 对照：SnowEngine 手写 `ResourceBarrier`。
- `1.6 Execute`：`FRDGBuilder::Execute`（`:1691`）→ `SetupPassResources`（`:2168`）→ `ExecutePass`（`:2871`）→ lambda 拿到 `FRHICommandList`，回到你熟悉的 RHI 录制 → D3D12。并行执行和 async compute 只到"知道有"。
- `1.7 全局 shader 与 Render() 地图`：`FGlobalShader` / `IMPLEMENT_GLOBAL_SHADER`（`RenderCore/Public/GlobalShader.h`）写一个最小 compute pass；鸟瞰 `Render()` 的 pass 顺序：PrePass（`DepthRendering.cpp:488`）→ BasePass（`BasePassRendering.cpp:951`）→ Lights（`LightRendering.cpp:1205`）→ … → `AddPostProcessingPasses`（`PostProcess/PostProcessing.cpp:201`）。只建地图，后面阶段逐个展开。

校准题：`AddPass` 之后 lambda 何时、在哪个线程执行？某个 pass 的输出既没被后续 pass 读、也没被 extract，会怎样？为什么 RDG 能替你插 barrier，而 SnowEngine 要手写？
动手（可选）：在 `Plugins/TPViewport` 里加一个 RDG compute pass，写一张贴图再显示出来。
参考：`D:\ue\UERenderNotes\chapters\03-rdg.md`

### S2 虚拟纹理 VT（12 点）

目标：一个 VT 像素从材质采样、写反馈、CPU 收请求、生产上传、改页表到最终采到正确 mip，整条链跨哪些线程和帧。先 SVT（流送 VT，数据来自磁盘/DDC），再 RVT（运行时 VT，GPU 现画）。

- `2.1 动机与概念`：mip 流送的粒度是整张 mip（`Engine/Streaming/StreamingManagerTexture.cpp` 的 `FRenderAssetStreamingManager::UpdateResourceStreaming`，`:1663`），VT 的粒度是 tile；虚拟地址、页表、物理图集、tile border — 对照：D3D12 Tiled/Reserved Resource（`UpdateTileMappings`）。UE 的 VT 走软件页表（页表纹理 + 物理图集纹理），这一点在 2.2 时到源码里确认。
- `2.2 资源与对象`：`FVirtualTextureSpace`（页表纹理，`Renderer/VT/VirtualTextureSpace.cpp`）、`FVirtualTexturePhysicalSpace`（物理池纹理）+ `FTexturePagePool`（`TexturePagePool.cpp:23`）、`FTexturePageMap`、`FVirtualTextureAllocator`、`IAllocatedVirtualTexture` ← `FVirtualTextureSystem::AllocateVirtualTexture`（`VirtualTextureSystem.cpp:599`）。谁拥有、在哪个线程创建。
- `2.3 生产者`：`IVirtualTexture` / `FVirtualTextureProducer`；SVT 的生产者 `FUploadingVirtualTexture`（`Engine/VT/UploadingVirtualTexture.cpp`）；资产侧 `UTexture2D` 开 VT 后的构建数据（`VirtualTextureBuiltData.cpp`）。
- `2.4 材质翻译`：`FHLSLMaterialTranslator::TextureSample`（`Engine/Materials/HLSLMaterialTranslator.cpp:6096`）遇到 VT 纹理 → `AcquireVTStackIndex`（调用处 `:6541`、`:6557`）→ 生成代码里的 VT stack — 接回 S0 材质路线。
- `2.5 Shader 两步采样`：`TextureComputeVirtualMipLevel`（`VirtualTextureCommon.ush:250`）→ `TextureLoadVirtualPageTable`（`:413` 起几个重载）→ `TextureVirtualSample`（`:756`）：先查页表拿物理坐标，再采物理图集。
- `2.6 Feedback 写入`：`StoreVirtualTextureFeedback`（`VirtualTextureCommon.ush:44`）/ `FinalizeVirtualTextureFeedback`（`:54`）写 `RWBuffer<uint>`；View UB 里 `VirtualTextureFeedbackShift/Mask/Stride/JitterOffset`（`Renderer/SceneRendering.cpp:1812–1818`）决定每 N×N 像素抽一个；缓冲由 `VirtualTextureFeedbackBegin`（`DeferredShadingRenderer.cpp:2601`）/ `End`（`:4075`）和 `FVirtualTextureFeedbackBuffer::Begin`（`VirtualTextureFeedbackBuffer.cpp:72`）管理。
- `2.7 GPU→CPU 回读`：`SubmitVirtualTextureFeedbackBuffer`（`VirtualTextureFeedbackBuffer.cpp:126`）→ `FVirtualTextureFeedback::TransferGPUToCPU`（`VirtualTextureFeedback.cpp:215`）→ 几帧后 `Map`（`:243`）— 对照：D3D12 readback heap + fence。
- `2.8 请求收集`：`FVirtualTextureSystem::Update`（`:2747`）/ `EndUpdate`（`:2710`）→ `GatherRequests`（`:1368`）/ `GatherRequestsTask`（`:1498`）：feedback → 去重页列表（`UniquePageList.h`）→ 请求列表（`UniqueRequestList.h`：load / map / lock）→ 优先级与每帧上限。
- `2.9 生产与上传`：`FUploadingVirtualTexture::ProducePageData`（`UploadingVirtualTexture.cpp:134`）；数据从 DDC/磁盘 chunk 来（`VirtualTextureChunkManager.cpp`、`VirtualTextureUploadCache.cpp`、`VirtualTextureTranscodeCache.cpp`）→ 写进物理池 → finalizer — 对照：上传堆 + `CopyTextureRegion`。
- `2.10 页表更新与驱逐`：`FTexturePagePool` 的 LRU 分配、`EvictPages`（`TexturePagePool.cpp:105`）、`Free`（`:295`）→ `FVirtualTextureSpace::QueueUpdate`（`VirtualTextureSpace.cpp:164`）→ `ApplyUpdates`（`:346`）用 RDG pass 写页表纹理。
- `2.11 线程与延迟`：GameThread（资产/组件）、RenderThread（Update）、TaskGraph（gather / produce 任务）、IO、GPU（feedback、页表写入）各做什么；未驻留时用哪个 mip 兜底（locked 页、常驻低 mip）；从请求到可见隔几帧。
- `2.12 RVT`：`URuntimeVirtualTexture`（`Engine/VT/RuntimeVirtualTexture.cpp`）、`FRuntimeVirtualTextureProducer`（`Renderer/VT/RuntimeVirtualTextureProducer.cpp`）、`RuntimeVirtualTextureRender.cpp`：生产者是 GPU 现画；地形混合是典型用法。选修：Adaptive VT（`AdaptiveVirtualTexture.cpp`）、Lightmap VT（`Engine/VT/LightmapVirtualTexture.cpp`）。

校准题：一个像素第一次采样到未驻留的 page，这一帧显示什么？从 feedback 写入到这个 page 真正可采样，经过哪几步、跨哪几个线程、大约隔几帧？
动手（可选）：项目设置开 Virtual Texture 支持，把一张大贴图转成 VT；控制台 `r.VT.Residency.Show 1`、`r.VT.ListPhysicalPools`、`r.VT.DumpPoolUsage`、`r.VT.Verbose 1`（均在 `VirtualTextureSystem.cpp` 注册）；RenderDoc 抓帧看页表纹理和物理图集。

### S3 场景表示、可见性与 GPUScene（6 点）

目标：一个 Primitive 从 GameThread 组件到 GPU 上的实例数据和缓存的 draw command，谁拥有、何时失效。Nanite 的前置。

- `3.1 组件 → 代理`：`FScene::AddPrimitive`（`Renderer/RendererScene.cpp:2002`）→ `AddPrimitiveSceneInfo_RenderThread`（`:1760`）→ 批量 `UpdateAllPrimitiveSceneInfos`（`:5255`）；`FPrimitiveSceneProxy` 与 `FPrimitiveSceneInfo` 各管什么、何时销毁。
- `3.2 缓存的 MeshDrawCommand`：`FPrimitiveSceneInfo::CacheMeshDrawCommands`（`PrimitiveSceneInfo.cpp:298`）静态路径，对比每帧 `GetDynamicMeshElements` 动态路径；何时失效 — 接回 S0 mesh-draw 链。
- `3.3 可见性`：`FSceneRenderer::ComputeViewVisibility`（`SceneVisibility.cpp:4630`）：视锥、距离、遮挡；relevance 决定进哪些 pass。
- `3.4 HZB 与遮挡`：`BuildHZB`（`SceneTextureReductions.cpp:106`）及其消费者（遮挡剔除、Nanite、屏幕空间追踪）。
- `3.5 GPUScene`：`FGPUScene::Update`（`GPUScene.cpp:1670`）/ `UpdateInternal`（`:653`）把 primitive / instance 数据传进 GPU buffer — 对照：SnowEngine 每物体常量缓冲。
- `3.6 Instance Culling 与间接绘制`：`Renderer/InstanceCulling/`、`FInstanceCullingContext::SubmitDrawCommands`（`InstanceCullingContext.cpp:1385`，书签里已有）。GPU-driven 的起点。

校准题：一个静态网格从拖进关卡到第一次出现在 BasePass，经过哪些对象（Component → Proxy → SceneInfo → 缓存 MDC → GPUScene 槽位），各在哪个线程？换材质和改材质实例参数，各让哪些缓存失效？

### S4 材质与 Shader 系统·第二轮（6 点）

第一轮 = S0 材质预览路线（BasePass PS 入口、图翻译、uniform 表达式）。第二轮补齐"一张材质为什么会变成几百个 shader"。

- `4.1 Vertex Factory`：`FVertexFactory`、`FLocalVertexFactory`、`IMPLEMENT_VERTEX_FACTORY_TYPE`、`LocalVertexFactory.ush`；VS 怎么拿到顶点。Nanite 有自己的 VF（S5）。
- `4.2 排列`：`ShouldCompilePermutation`、`ModifyCompilationEnvironment`、`FShaderPermutationDomain`；一张 `FMaterialShaderMap` = 材质 × VF × shader 类型 × 排列。
- `4.3 编译管线`：`FShaderCompilingManager`（`Engine/ShaderCompiler/ShaderCompiler.cpp`）→ `ShaderCompileWorker` 进程（`Engine\Source\Programs\ShaderCompileWorker`）→ 结果回填 shader map；DDC key 怎么算、何时命中。
- `4.4 打包与运行时加载`：`RenderCore/ShaderCodeLibrary.cpp`（cook 后的 shader 库）、PSO 预缓存（`Engine/PSOPrecache.cpp`）— 接回 S0 PSO 链。
- `4.5 着色模型与 GBuffer 编码`：材质输出 → `DeferredShadingCommon.ush` 里的 GBuffer 打包（衔接 S6）。
- `4.6（选修）Strata`：5.2.1 源码目录叫 `Renderer/Strata`（对外名称 Substrate，实验性）。

校准题：给材质加一个 Static Switch，再拿去给 Skeletal Mesh 用，分别会多编哪些 shader？哪些修改编辑器只更新 uniform、不重新编译？
参考：`UERenderNotes\chapters\01-material-system.md`、`02-shader-compilation.md`、`02-shader-compile-worker.md`

### S5 Nanite（7 点）

- `5.1 离线构建`：`Engine\Source\Developer\NaniteBuilder` — cluster、cluster group、简化生成 LOD DAG、按 page 打包。
- `5.2 运行时资源与流送`：`Engine/Rendering/NaniteStreamingManager.cpp` — 常驻根 page，其余按 GPU 请求流入（对照 S2 VT）。
- `5.3 剔除`：`Nanite::CullRasterize`（`Renderer/Nanite/NaniteCullRaster.cpp:3460`、`:3880` 两个重载）— instance 剔除 → 层级剔除 → cluster 剔除；两遍遮挡（上一帧 HZB + 本帧补测）。shader：`Nanite/NaniteClusterCulling.usf`。
- `5.4 光栅`：硬件光栅 vs 软件光栅（compute 写可见性缓冲），`Nanite/NaniteRasterizer.usf`；可编程光栅（masked / WPO）。
- `5.5 可见性缓冲 → 材质`：`EmitDepthTargets`（`NaniteMaterials.cpp:1392`）→ `DrawBasePass`（`:1085`）：按材质分类着色，输出进 GBuffer。
- `5.6 与其他系统的接口`：VSM（`RenderVirtualShadowMapsNanite`，`VirtualShadowMapArray.cpp:2586`）、Lumen card 捕获（`DrawLumenMeshCapturePass`，`NaniteMaterials.cpp:1922`）。
- `5.7 调试`：视口 Nanite 可视化模式（Triangles / Clusters / Overdraw 等）、RenderDoc 看可见性缓冲。

校准题：Nanite 为什么把"光栅"和"材质着色"拆开？软件光栅在什么条件下比硬件快？一个 cluster 从 page 不在显存到画出来要几步？
参考：`UERenderNotes\chapters\09-nanite.md`

### S6 延迟光照与阴影（6 点）

- `6.1 GBuffer 与 SceneTextures`：`Renderer/SceneTextures.cpp`、`DeferredShadingCommon.ush`（编码 / 解码）。
- `6.2 直接光照`：`RenderLights`（`LightRendering.cpp:1205`）→ `DeferredLightPixelShaders.usf`；光源排序、light grid（`LightGridInjection.cpp`）。
- `6.3 传统阴影`：`ShadowSetup.cpp`（建 `FProjectedShadowInfo`）→ `ShadowDepthRendering.cpp`（画深度）→ `ShadowRendering.cpp`（投影 / 过滤）；CSM、点光 cube、PCF。
- `6.4 虚拟阴影贴图 VSM`：`FVirtualShadowMapArray::Initialize`（`VirtualShadowMaps/VirtualShadowMapArray.cpp:434`）→ `BuildPageAllocations`（`:1201`）→ `RenderVirtualShadowMapsNanite`（`:2586`）/ `NonNanite`（`:2708`）；缓存 `VirtualShadowMapCacheManager.cpp`。与 S2 页表对照。
- `6.5 屏幕空间补充`：SSAO（`CompositionLighting/PostProcessAmbientOcclusion.cpp`）、contact shadow。
- `6.6（选修）`：天空大气 `SkyAtmosphereRendering.cpp`、体积雾 `VolumetricFog.cpp`、半透明 `TranslucentRendering.cpp`。

校准题：同一盏方向光，开 / 关 VSM 时阴影深度各画到哪里、页怎么分配、哪些帧可以复用缓存？
参考：`UERenderNotes\chapters\05-lighting.md`、`06-shadows.md`

### S7 全局光照（13 点，分三段）

**S7a 传统与预计算 GI（4 点）**

- `7a.1 光照贴图`：烘焙结果怎么进 BasePass — `LightMapRendering.cpp`；BasePass 按 lightmap policy 分支（`FBasePassMeshProcessor::Process`，`BasePassRendering.cpp:1699`，材质路线里见过）。
- `7a.2 体积光照贴图、天光、反射捕获`：入口待核对。
- `7a.3 屏幕空间`：SSGI / SSR（`ScreenSpaceRayTracing.cpp`）、降噪（`ScreenSpaceDenoise.cpp`）。
- `7a.4 汇合点`：`RenderDiffuseIndirectAndAmbientOcclusion`（`IndirectLightRendering.cpp:891`）— 按设置选 Lumen / SSGI / 其他。

**S7b 距离场（3 点）**

- `7b.1 Mesh SDF 构建与存储`：入口待核对。
- `7b.2 Global Distance Field`：`GlobalDistanceField.cpp`（clipmap、增量更新）。
- `7b.3 DFAO 与 DF 阴影`：`DistanceFieldAmbientOcclusion.cpp`、`DistanceFieldLightingShared.h`。

**S7c Lumen（6 点）**

- `7c.1 Lumen 场景`：`BeginUpdateLumenSceneTasks`（`Lumen/LumenSceneRendering.cpp:2225`）、`UpdateLumenScene`（`:2677`）— mesh card、Surface Cache 图集分配（`LumenSurfaceCache.cpp`）、card 捕获。
- `7c.2 Surface Cache 光照`：`RenderLumenSceneLighting`（`LumenSceneLighting.cpp:202`）— card 上的直接光 + radiosity 间接光。
- `7c.3 追踪`：屏幕追踪 → mesh SDF → global SDF → 硬件光追（`Renderer/RayTracing/`）的回退关系。
- `7c.4 Final Gather`：Screen Probe Gather（`LumenScreenProbeGather.cpp`）、Radiance Cache（`LumenRadianceCache.cpp`）、时域滤波。
- `7c.5 反射`：`LumenReflections.cpp`。
- `7c.6 调试`：`r.Lumen.Visualize`（`LumenVisualize.cpp:24`）、视口 Lumen 可视化。

校准题（S7c）：一个像素的间接漫反射，从 Surface Cache 到最终 SceneColor 依次经过哪些数据结构？换成纯软件追踪、关掉 Nanite 时哪一步变了？
参考：`UERenderNotes\chapters\08-lumen.md`

### S8 后处理与时域（4 点）

- `8.1 链路总顺序`：`AddPostProcessingPasses`（`PostProcess/PostProcessing.cpp:201`）。
- `8.2 Tonemap / Bloom / 自动曝光`。
- `8.3 TAA 与 TSR`：`PostProcess/TemporalAA.cpp`、`PostProcess/TemporalSuperResolution.cpp` — 历史帧、重投影、速度缓冲、抖动。
- `8.4（选修）景深、运动模糊`。

参考：`UERenderNotes\chapters\07-postprocess.md`、`10-tsr.md`

### S9 RHI / D3D12 深层（7 点，穿插）

你最熟的一侧，不单独排期。建议插入时机：S1 讲 barrier 时插 9.2；S2 讲回读时插 9.3；S5 讲间接绘制时插 9.5。

- `9.1 显存分配`：`D3D12RHI/D3D12Allocation.cpp`（buddy / pool、placed vs committed）；与 RDG transient 别名的关系。
- `9.2 资源状态与屏障`：RHI transition → D3D12 barrier；`D3D12Resources.cpp` 状态跟踪；RDG `CollectPassBarriers` 怎么落到这里。
- `9.3 提交`：`D3D12Submission.cpp` — `RHISubmitCommandLists`（`:199`）→ `SubmitPayloads`（`:295`）→ 提交线程 `ProcessSubmissionQueue`（`:332`）；fence 与 GPU 完成。
- `9.4 RHI 线程与并行翻译`：`RHI/RHICommandList.cpp`、`FRHICommandListImmediate`、并行 command list。
- `9.5 Async compute`：队列与跨队列同步。
- `9.6 PSO 预缓存与 pipeline file cache`：接 S0 PSO 链、S4.4。
- `9.7 GPU 调试`：GPU breadcrumbs、`-d3ddebug`、PIX / RenderDoc 抓 UE 帧。

### E 引擎核心（选修，不排期，入口待核对）

`E.1` UObject 反射与 UHT · `E.2` GC · `E.3` 模块与插件加载 · `E.4` 资源加载（异步加载、包）· `E.5` TaskGraph / UE::Tasks 与线程模型（接 S0 render-command 链）

## 6. 子文件模板

新主题开始时，在 `learning/<主题id>.md` 按下面建：

```markdown
# <阶段> <主题名>

> 计划：[LEARNING_PLAN.md](../LEARNING_PLAN.md) 第 5 节 <阶段> · 状态：<状态> · 掌握度：<等级或 待自评>

## 范围
一行说清这条链覆盖什么。

## 知识点清单
| # | 知识点 | 状态 | 日期 | 证据 / 备注 |
| :--- | :--- | :--- | :--- | :--- |
| x.1 | ... | ☐ | | |

## 已确认理解
- 日期：你复述 / 答题 / 调试中证明了什么（没有就写 待自评）

## 校准问题
区分 L2 和 L3 的那道题；答过就记日期和结果。

## 卡点 / 存疑
- ...

## 关联
Graph 书签链 id、博客 post id、SnowEngine 对照文件。

## 过程记录
### YYYY-MM-DD
- 讲了：...
- 关键符号：...
- 你的复述 / 问题：...
- 遗留：...
```
