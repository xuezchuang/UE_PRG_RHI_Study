# AGENTS.md

Local instructions for `D:\ue\UE_PRG_RHI_Study`.

This repository is a systematic Unreal Engine source-analysis and RHI learning workspace. Its primary purpose is to study and explain how UE actually works across source layers; the experiment project and browser-readable learning site support that investigation.

## Scope

- UE project: `RPG.uproject`
- Source modules: `Source/`
- RHI and rendering experiments: `Plugins/`, especially `TPViewport` and `D3D12RHIAccess`
- Learning website: `docs/render-notes-site/`
- Learning plan and progress: `LEARNING_PLAN.md` (roadmap + dashboard) and `learning/<topic>.md` (per-topic process records); write only when the user says "更新"
- Existing markdown source notes: `D:\ue\UERenderNotes`
- Unreal Engine source checkout: `D:\UnrealEngine`
- Graph bookmarks (call-chain graph JSON): `graph-bookmarks.json` (local root mappings in `.vs\graph-bookmarks.local.json`)
- Primary D3D12 comparison engine (user-built, UE-inspired): `D:\graph\SnowEngine`
- Minimal D3D12 sample (Frank Luna d3d12book): `D:\graph\d3d12book\Chapter 21 Ambient Occlusion\Ssao`

## UE Source-Analysis Mission

The long-term goal is to research, dissect, and understand Unreal Engine source code. Do not reduce the repository goal to one feature, one plugin, the Material Editor, or BasePass. Material preview rendering is only the current confirmed study topic and one worked end-to-end route.

Source investigations may cover, among other areas:

- engine/editor startup, object systems, modules, worlds, and asset lifecycles
- Slate, UMG, editor viewports, and UI-to-renderer boundaries
- game thread, render thread, RHI thread, task graph, and synchronization
- scene proxies, primitive data, mesh batches, mesh processors, and mesh draw commands
- materials, generated HLSL, shader types, permutations, shader maps, DDC, and shader compilation
- renderer passes, RDG resources/passes, views, scene textures, lighting, shadows, and post processing
- RHI abstractions and D3D12 command lists, descriptors, resource states, root signatures, PSOs, barriers, and GPU submission
- CPU/GPU data ownership, lifetime, caching, invalidation, and update paths

For every source-learning question, identify the exact target and explain only the source chain needed to answer it. Keep quick Q&A in chat; do not create durable records unless asked.

1. the user-visible trigger or the lowest-level entry requested by the user
2. the real callers and callees, with concrete source paths and symbols
3. the important input/output data structures and who owns them
4. lifetime, cache/invalidation behavior, and the executing thread where relevant
5. generated code, compile boundaries, runtime binding, and GPU submission as separate stages
6. what was verified directly in source, what is inferred, and what remains unverified

Do not force unrelated UE questions through the material-preview route below. Use that route only when it is relevant, and add a new focused route when the user explicitly asks to preserve another confirmed investigation.

## UE Explanation Style

- Default UE source-learning answers to detailed teaching mode. A quick sequence of questions does not mean the user wants terse answers.
- Start with the direct answer, then walk the relevant source in order. Define unfamiliar terms, explain what each call does, and connect caller → callee → data passed → resulting effect.
- Make the boundaries explicit: UObject/CPU data vs RHI/GPU resource; GameThread vs RenderThread/RHIThread; command recorded vs submitted vs GPU-complete. Do not describe an asynchronous enqueue or upload as completed work.
- Explain the exact line first, then add only the surrounding call chain needed to understand it. Do not skip intermediate steps or jump to a different subsystem.
- Use small code excerpts or a compact flow when they clarify the mechanism. Compare with SnowEngine/D3D12 when it helps; label source facts, inferences, and runtime behavior separately.
- “详细讲 / 逐行带我看 / 学习模式” explicitly requests this mode. “快速回答 / 简短 / 只说结论” overrides it for that question.
- Keep the explanation in Chinese unless the user asks otherwise. Do not automatically write progress or research notes; documentation is opt-in.

## Working Rules

- Read this file before changing the project.
- **先看图（Graph 书签 JSON）**：回答 UE 源码调用链、渲染或 RHI 问题时（尤其是用户附带了 Graph 书签截图或提问图中节点时），先直接读取根目录的 `graph-bookmarks.json`（路径根映射如 `engine` 见 `.vs\graph-bookmarks.local.json`），对照 `chains[]` 里的 `nodes`、`edges`、`evidence`、`threads` 和 `note` 理清已有链路与未核对断点，再去源码里核实细节。
- Treat Unreal generated folders as build/runtime output: `Binaries/`, `Intermediate/`, `DerivedDataCache/`, `.vs/`, and `Saved/`.
- Do not make broad formatting-only changes to UE C++ or shader files.
- Preserve existing user edits in plugins and content folders unless the user explicitly asks to change them.
- For RHI/D3D12 work, trace the actual call path and data ownership before patching.
- For shader changes, include the affected `.usf` or C++ binding path in the report.
- For web-note work, keep it static and easy to open locally unless the user asks for a framework.

## Learning Progress Notes (Opt-in)

The study roadmap and dashboard live in `LEARNING_PLAN.md`; each started topic has its own process record in `learning/<topic>.md`. Read the plan's dashboard when resuming across conversations or when asked "what next". Its section 1 holds the update procedure, section 5 the knowledge points and source anchors per stage, section 6 the topic-file template.

- Write to these files only when the user says "更新" (or otherwise explicitly asks). One update: append a dated entry to the current topic's 过程记录, change the knowledge-point statuses, update the dashboard row, and move `进行中` to the next topic when one is finished.
- Create a topic file only when that topic starts; knowledge-point definitions and anchors stay in the plan, the topic file records status and process.

Do not create or update a mastery ledger or durable research note for ordinary UE questions. Answer directly in chat; write notes only when the user explicitly asks.

### Two axes, never conflate them

- 覆盖度 (coverage): how far the source chain is actually verified. The agent sets it from source evidence only.
- 掌握度 (mastery): how well the user understands it. Only user evidence may raise it: the user restates the chain in their own words, answers a calibration question, predicts behavior that is then checked, applies it in the debugger or code, or asks a question that presupposes the previous step.

Explaining something well does not raise mastery. If the restatement is partial or wrong, record the gap and keep or lower the level. Every mastery change needs a date and one line of evidence. When nothing has been calibrated yet, write `待自评`; never guess a level.

### Levels

`L0` 未接触 · `L1` 知其然 (result/purpose only) · `L2` 能复述 (order and symbols, still needs notes) · `L3` 能独立定位 (walks the chain unaided and states data ownership, thread, lifetime) · `L4` 能迁移 (compares SnowEngine/D3D12, predicts impact, debugs with it)

### Entry contract

- The table in `LEARNING_PLAN.md` is the dashboard; each topic file in `learning/` is authoritative for that topic. Update both in the same edit.
- Each topic file keeps: 范围 (one line for what the chain covers), 知识点清单, 已确认理解 (with evidence), 校准问题 (a question that separates L2 from L3), 卡点/存疑, 关联, 过程记录.
- When the user only says they understood ("懂了 / 讲明白了"), mark the point `☑（自评）` and cap topic mastery at `L2（自评）`; L3/L4 need the evidence listed under "Two axes".
- Keep exactly one topic marked `进行中` so a new session can resume without re-asking.
- Keep the files scannable; long explanations belong in the blog post, not here.

### Answering "what next"

For "what next" or when resuming, read the dashboard in `LEARNING_PLAN.md` and continue from the `进行中` topic. For any other UE question, answer directly from the source and current conversation without consulting the plan, and never update it unless the user says "更新".

## Current Confirmed Study Topic

The current worked topic is the material preview sphere in the Material Editor. For this topic, the target is **not** the Slate painting of the material graph nodes. The user wants to start at the low-level shader entry, establish data and compilation semantics, and then connect that path upward to the preview viewport.

Treat each UE question as its own target unless the user explicitly asks to continue a prior chain. Do not infer or track mastery.

- Engine source root: `D:\UnrealEngine`
- Verified engine version: UE 5.2.1 (`D:\UnrealEngine\Engine\Build\Build.version`)
- Primary D3D12 comparison engine: `D:\graph\SnowEngine`. The user reports understanding ~90% of its D3D12 side, so it is the preferred "known side" of UE analogies. See "Comparison Engine: SnowEngine" below.
- Minimal D3D12 sample for smallest-case comparisons: `D:\graph\d3d12book\Chapter 21 Ambient Occlusion\Ssao`
- Treat line numbers below as UE 5.2.1 navigation anchors. If the engine checkout changes, search the named symbol again instead of trusting the old line number.

### General Research Behavior

- Do not begin with a broad scan of the entire engine when the target is already known. Start from confirmed symbols and follow their real callers, callees, generated includes, bindings, and data owners.
- Do not delegate or launch parallel exploratory agents for a documented route by default. Keep each call chain coherent in one investigation. Delegate only when the user explicitly asks, or when a genuinely independent unknown cannot be resolved efficiently on the main path.
- For explanation or call-chain requests, remain read-only unless the user explicitly requests implementation.
- Distinguish verified source facts from inference and from unverified runtime behavior.
- Explain source in terms of control flow, data flow, ownership, lifetime, thread, and CPU/GPU boundary instead of listing filenames without their relationships.
- When shader code is involved, do not confuse a shared HLSL entry name with a single compiled shader binary; material, vertex-factory, light-map, feature, and permutation defines can produce many binaries.
- Preferred explanation method for rendering/RHI topics is comparison-first: anchor the explanation in the SnowEngine equivalent the user already understands (render layers, root signatures, descriptor heaps, constant buffers, PSOs), then show how UE generalizes it (RHI abstraction layer, mesh pass processors, RDG, shader permutations, thread split). Explicitly name what UE has that SnowEngine deliberately omits instead of presenting the two as identical.

## Comparison Engine: SnowEngine

`D:\graph\SnowEngine` is a UE-inspired C++/DirectX 12 engine and editor the user built as a learning project (rendering pipeline, reflection/object system, Slate-style editor, Blueprint-style scripting). The user understands ~90% of its D3D12 side, so it is the primary baseline when dissecting UE by comparison; the Frank Luna Ssao sample stays the minimal-case reference.

Verified layout of the D3D12 rendering core (paths below are relative to `D:\graph\SnowEngine\Source\snowEngine\Engine\Rendering\Core\DirectX\RenderingPipeline\`):

- Pipeline orchestration: `RenderingPipeline.cpp/.h`, `RenderingPipelineType.cpp/.h`
- Root signatures: `RootSignature\` (`DirectXRootSignature.h`, `DefaultDirectXRootSignature.h`, `SSAODirectXRootSignature.h`, `DirectXRootSignatureType.h`)
- PSO: `PipelineState\DirectXPipelineState.cpp/.h`
- Descriptor heaps: `DescriptorHeap\DirectXDescriptorHeap.cpp/.h`
- Per-frame constant buffers: `ConstantBuffer\ConstantBufferViews.cpp/.h`
- Render layers (per draw category): `RenderLayer\` (`RenderLayerManage`, `OpaqueRenderLayer`, `OpaqueSkinnedRenderLayer`, `AlphaTestRenderLayer`, `TransparentRenderLayer`, `SSAORenderLayer`, `OpaqueShadowRenderLayer`, `SelectRenderLayer`, editor-handle layers)
- Render targets / buffers: `RenderBuffer\` (`DepthBuffer`, `NormalBuffer`, `AmbientBuffer`, `NoiseBuffer`, `SampleVolumeBuffer`)
- AO variants: `AmbientOcclusion\` (MiniEngine SSAO, HBAO+, screen-space)
- Geometry / vertex construction: `Geometry\`, `..\Buffer\ConstructBuffer.cpp/.h`
- HLSL: `D:\graph\SnowEngine\Shaders\` (`PBR.hlsl`, `BRDF.hlsl`, `Material.hlsl`, `Light.hlsl`, `Shadow.hlsl`, `NormalBuffer.hlsl`, `AO\`, per-editor-tool shaders)

Starting-point mappings; verify the actual call sites before asserting them in a report:

```text
SnowEngine RenderLayer / RenderLayerManage   ~ UE FMeshPassProcessor draws + FDeferredShadingSceneRenderer pass sequence
SnowEngine RootSignature (hand-built)         ~ UE FD3D12RootSignature (cached, layout/parameter-driven)
SnowEngine DirectXPipelineState               ~ UE D3D12 PSO creation + pipeline cache
SnowEngine DirectXDescriptorHeap              ~ UE D3D12 descriptor heap managers and view creation
SnowEngine ConstantBufferViews                ~ UE uniform buffers / constant-buffer update path
SnowEngine RenderBuffer (Depth/Normal/...)    ~ UE pooled render targets and FRDGTexture graph resources
SnowEngine RenderingPipeline                  ~ UE FDeferredShadingSceneRenderer::Render
SnowEngine Shaders/*.hlsl per technique       ~ UE .usf/.ush templates + generated material code + permutations
```

Key asymmetries to call out when comparing (do not paper over these):

- SnowEngine calls D3D12 directly; UE inserts the platform-agnostic RHI layer (`FRHIResource` and friends) plus the render-thread/RHI-thread split.
- SnowEngine shaders are hand-written per technique; UE generates HLSL from material graphs and multiplies binaries via vertex factory, feature level, quality, and permutation defines.
- SnowEngine owns render targets manually per technique; UE routes allocation through the render-target pool and RDG (transient aliasing, automatic barriers, pass/resource culling).

## Current Route: Material Preview and BasePass

Follow this order unless the user narrows the question to one layer.

### 1. BasePass pixel-shader entry and material output

- BasePass PS registration: `D:\UnrealEngine\Engine\Source\Runtime\Renderer\Private\BasePassRendering.cpp:126`
- Shared shader file: `D:\UnrealEngine\Engine\Shaders\Private\BasePassPixelShader.usf`
- The registered HLSL entry point is `MainPS`, not `FPixelShaderInOut_MainPS`.
- `MainPS` is defined by `PixelShaderOutputCommon.ush` and calls the BasePass body `FPixelShaderInOut_MainPS`.
- `BasePassPixelShader.usf` includes the virtual generated file `/Engine/Generated/Material.ush`.
- Continue through `CalcMaterialParameters` / `CalcMaterialParametersEx`, generated `CalcPixelMaterialInputs`, `FPixelMaterialInputs.BaseColor`, and `GetMaterialBaseColor`.

Primary anchors:

- `D:\UnrealEngine\Engine\Shaders\Private\BasePassPixelShader.usf:64`
- `D:\UnrealEngine\Engine\Shaders\Private\BasePassPixelShader.usf:757`
- `D:\UnrealEngine\Engine\Shaders\Private\BasePassPixelShader.usf:2194`
- `D:\UnrealEngine\Engine\Shaders\Private\PixelShaderOutputCommon.ush:12`
- `D:\UnrealEngine\Engine\Shaders\Private\PixelShaderOutputCommon.ush:136`
- `D:\UnrealEngine\Engine\Shaders\Private\MaterialTemplate.ush:3107`

Use this mental model:

```text
MainPS
  -> FPixelShaderInOut_MainPS
  -> CalcMaterialParameters[Ex]
  -> generated CalcPixelMaterialInputs
  -> FPixelMaterialInputs.BaseColor / Metallic / Roughness / ...
  -> BasePass lighting and MRT/GBuffer output
```

`FPixelMaterialInputs` is a stable material-output interface. It is not proof that every material uses one fixed GPU-side storage structure.

### 2. Material graph translation and shader-map compilation

- Start at `FMaterial::BeginCompileShaderMap` in `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialShared.cpp:3050`.
- Follow `Translate`, `HLSLMaterialTranslator`, `GetMaterialShaderCode`, `UniformExpressionSet.CreateBufferStruct`, and `FMaterialShaderMap::Compile`.
- The generated material code is mapped to `/Engine/Generated/Material.ush` and combined with pass shader templates and permutation defines.
- `BeginCompileShaderMap` performs real material shader-map generation/compilation. It is not the equivalent of `SsaoApp::BuildRootSignature`.
- DDC may supply existing results, so entering this function does not prove that DXC compiled every job from scratch.

Primary anchors:

- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialShared.cpp:2992`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialShared.cpp:3007`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialShared.cpp:3050`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialShared.cpp:3078`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialShared.cpp:3102`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\HLSLMaterialTranslator.cpp:2258`

### 3. BaseColor parameter data ownership

Keep these node types separate:

- `Vector Parameter`: translated to a numeric uniform expression; its default/runtime value is supplied through the material uniform/preshader path rather than normally becoming a literal pixel-shader instruction.
- `Constant3Vector`: translated as an HLSL literal and can be constant-folded into compiled shader code.
- `Static Switch Parameter`: changes compile-time code/permutations and therefore selects or produces different shaders.
- Dynamic material-instance parameter updates: update runtime uniform data and do not call `BeginCompileShaderMap` merely to change the value.

Trace the screenshot's `Vector Parameter` through:

```text
UMaterialExpressionVectorParameter::Compile
  -> FMaterialCompiler::VectorParameter
  -> HLSLMaterialTranslator::NumericParameter
  -> FMaterialUniformExpressionNumericParameter
  -> UniformExpressionSet / material preshader
  -> Material.PreshaderBuffer
  -> material uniform buffer creation or update
  -> FMaterialShader::GetShaderBindings
```

Primary anchors:

- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialExpressions.cpp:8497`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\HLSLMaterialTranslator.cpp:4464`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialUniformExpressions.cpp:27`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialUniformExpressions.cpp:737`
- `D:\UnrealEngine\Engine\Source\Runtime\Engine\Private\Materials\MaterialRenderProxy.cpp:357`
- `D:\UnrealEngine\Engine\Source\Runtime\Renderer\Private\ShaderBaseClasses.cpp:356`

Changing a parameter default on the base `UMaterial` can still trigger a conservative shader-map refresh because the compiled material resource also carries uniform layout, defaults, preshader metadata, and shader references. Do not describe that editor refresh as proof that the vector value itself was baked into DXIL.

### 4. Preview sphere to renderer

The confirmed upper path begins in the Material Editor:

```text
SMaterialEditor3DPreviewViewport::Construct
  -> create FAdvancedPreviewScene
  -> SetPreviewAsset(EditorSphere)
  -> create UMaterialEditorMeshComponent / UStaticMeshComponent
  -> SetPreviewMaterial
  -> PreviewMeshComponent->OverrideMaterials.Add
  -> MarkRenderStateDirty
  -> FMaterialEditorViewportClient::Draw
  -> FEditorViewportClient::Draw
  -> build FSceneViewFamily / FSceneView
  -> FRendererModule::BeginRenderingViewFamily
  -> FSceneRenderer::CreateSceneRenderer
  -> FDeferredShadingSceneRenderer::Render
```

Primary anchors:

- `D:\UnrealEngine\Engine\Source\Editor\MaterialEditor\Private\SMaterialEditorViewport.cpp:118`
- `D:\UnrealEngine\Engine\Source\Editor\MaterialEditor\Private\SMaterialEditorViewport.cpp:234`
- `D:\UnrealEngine\Engine\Source\Editor\MaterialEditor\Private\SMaterialEditorViewport.cpp:267`
- `D:\UnrealEngine\Engine\Source\Editor\MaterialEditor\Private\SMaterialEditorViewport.cpp:331`
- `D:\UnrealEngine\Engine\Source\Editor\MaterialEditor\Private\SMaterialEditorViewport.cpp:431`
- `D:\UnrealEngine\Engine\Source\Editor\UnrealEd\Private\EditorViewportClient.cpp:3940`
- `D:\UnrealEngine\Engine\Source\Editor\UnrealEd\Private\EditorViewportClient.cpp:4118`
- `D:\UnrealEngine\Engine\Source\Runtime\Renderer\Private\SceneRendering.cpp:3917`
- `D:\UnrealEngine\Engine\Source\Runtime\Renderer\Private\SceneRendering.cpp:4527`
- `D:\UnrealEngine\Engine\Source\Runtime\Renderer\Private\DeferredShadingRenderer.cpp:2411`

Next connect the renderer to BasePass mesh commands. Verified anchors (UE 5.2.1, re-checked 2026-10-26):

- `FDeferredShadingSceneRenderer::RenderBasePass` — `BasePassRendering.cpp:951`
- `FBasePassMeshProcessor::AddMeshBatch` — `BasePassRendering.cpp:1834` (entry; filters on `MeshBatch.bUseForMaterial` and the material's rendering-thread shader map)
- `FBasePassMeshProcessor::Process` — `BasePassRendering.cpp:1699` (per lightmap-policy branch; calls `GetBasePassShaders`, then builds the draw command)
- `BuildMeshDrawCommands` — called from `Process` at `BasePassRendering.cpp:1817`
- `FMeshMaterialShader::GetShaderBindings` — reached through `BuildMeshDrawCommands`, not directly from `Process`

### 5. D3D12 Root Signature and PSO boundary

Keep shader compilation, parameter binding, Root Signature creation, and PSO creation as separate stages. The Frank Luna mappings below are the minimal-case version; for the same boundary against the user's own engine, use the SnowEngine mappings in "Comparison Engine: SnowEngine".

- Frank Luna sample: `SsaoApp::BuildRootSignature` describes the binding ABI for `b0`, `b1`, `t0 space1`, and descriptor tables. It does not translate a material graph or compile its HLSL.
- UE analogue: material shader compilation produces bytecode and binding metadata; D3D12RHI later obtains/creates a cached Root Signature and uses it in a graphics PSO.

UE anchors:

- `D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12RootSignature.cpp:419`
- `D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12RootSignature.cpp:449`
- `D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12RootSignature.cpp:457`
- `D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12RootSignature.cpp:674`
- `D:\UnrealEngine\Engine\Source\Runtime\D3D12RHI\Private\D3D12Pipelinestate.cpp:25`

D3D12 book comparison anchors:

- `D:\graph\d3d12book\Chapter 21 Ambient Occlusion\Ssao\Shaders\Common.hlsl`: `MaterialData`, `gMaterialData`, `cbPerObject`, and `cbPass`
- `D:\graph\d3d12book\Chapter 21 Ambient Occlusion\Ssao\Shaders\Default.hlsl`: material lookup and VS/PS use
- `D:\graph\d3d12book\Chapter 21 Ambient Occlusion\Ssao\FrameResource.h`: CPU-side `MaterialData`
- `D:\graph\d3d12book\Chapter 21 Ambient Occlusion\Ssao\SsaoApp.cpp`: `BuildRootSignature`, material SRV binding, object CBV binding, and draw

When explaining the comparison, use this mapping as a starting point, then verify the actual call sites:

```text
D3D12 book MaterialData / gMaterialData
  ~ UE material uniform expressions / preshader buffer / material uniform buffer

D3D12 book Default.hlsl::PS
  ~ UE MainPS -> FPixelShaderInOut_MainPS -> generated material evaluation

D3D12 book BuildRootSignature
  ~ UE D3D12RHI Root Signature creation, downstream of material compilation
```

## Render Learning Website

The local learning site lives at:

- `docs/render-notes-site/index.html`

The main site is web-first, not a Markdown reader:

- `docs/render-notes-site/learning-data.js` contains curated modules, routes, source maps, labs, and terms
- `docs/render-notes-site/app.js` renders the single-page learning UI
- `D:\ue\UERenderNotes` is raw reference material only

The site is intentionally single-page:

- left navigation switches between learning modes
- module links jump into curated topic pages
- search covers modules, source areas, labs, and terms
- browser hashes preserve deep links

## UE Source Research Blog

`docs/ue-research.html` is a single-file static blog (no framework, no dependencies, opens directly over `file://`) that records verified source call chains. Structure:

- Hash routing: `#/` is the home page (post list with thread path and section outline, one search box over posts and every bookmark with copy buttons, tag filter, recording rules; `/` focuses search). `#/post/<id>` is the article view (call-chain overview drawn as thread lanes, numbered sections with bookmark panels, typed notes, prev/next, reading progress bar). `#/post/<id>/<anchor>` scrolls to `flow`, `sec-N`, `notes`, or a bookmark row `m-<section>-<row>`, which flashes. On wide screens a left tree lists all posts and expands the current one into its sections with scroll-spy; narrow screens get a collapsible 本页目录 instead. Legacy `#tab-*` hashes redirect to the corresponding post.
- Content is data-driven: each investigation is one object in the `POSTS` array near the top of the `<script>` — `id`, `title`, `navTitle`, `date`, `tags`, `excerpt`, `lead`, `flow`, `sections` (name, `chip` = thread class `t-game|t-graph|t-render|t-rhi|t-logic` + label, `src`, keynote, `rows`), `notes`. The format comment right above `SITE`/`POSTS` is the reference; everything below the data is renderer code.
- `flow` is an ordered array: `{ lane: 'gt'|'tg'|'rt'|'rhi'|'lg', sub? }` starts a thread lane, `{ cross, href?, go? }` marks a thread boundary, and each step is `{ d (depth), x (code, or an array for a chained call), at ('File:line'), c, key, row | sec | href }`. A step links to its bookmark by `row` (row symbol), `sec` (section index), `href` (another post), or automatically when `at` equals a row's `file:line`. Tree guides (`├ └ │`) are computed from `d`. A legacy string `flow` still renders as a `<pre>`.
- `notes` items are strings or `{ k: 'fact'|'link'|'compare'|'infer', h?, t }`; `infer` shows a dashed 推断 · 未验证 badge. A row can carry `v: '推断'` to show the same marker. Rows whose path is under `SITE.project` get a 本项目 badge automatically; the displayed directory is derived from the row's absolute path.
- Color encodes threads only (GameThread green, TaskGraph violet, RenderThread cyan, RHI rose, logic amber). Type: Bahnschrift for titles/numbers/lane labels, Segoe UI + Noto Sans SC for prose, Cascadia Mono for symbols and paths — all local Windows fonts, no downloads.
- Existing posts: `render-command-chain` (ENQUEUE_RENDER_COMMAND -> TGraphTask -> lock-free queue -> RenderThread) and `init-resource-chain` (`Resource->InitResource()` end to end, from the TPViewport trigger to `FHZBOcclusionTester::InitDynamicRHI`, plus Update/Release lifecycle).

Documentation rule:

- Written source notes are opt-in. Add or update `POSTS` only when the user explicitly asks for a durable record; ordinary Q&A stays in chat.
- For any requested note, preserve the row format and distinguish source-verified facts from inference or unverified runtime behavior.
- The theme follows the OS until the toggle is used; the choice is stored in localStorage (`uer-theme`). Keep everything static and dependency-free.

## Verification

For web-note changes:

For web-note changes:

- Open `http://127.0.0.1:4177/` from `docs/render-notes-site/`
- Check learning-route navigation, module jumps, search, and browser console errors
- For `docs/ue-research.html`: open it directly over `file://`, or serve `docs/` (the `docs` entry in `.claude/launch.json` serves it on port 4178). Check home search, overview-step → bookmark jumps, copy buttons, both themes, phone width, and the console

For UE code changes:

- Prefer a targeted build or editor repro when feasible
- If a full UE build is too heavy, state exactly what static checks were done
