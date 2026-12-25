# S1 RDG 与 Pass 骨架

> 计划：[LEARNING_PLAN.md](../LEARNING_PLAN.md) 第 5 节 S1 · 状态：`进行中` · 掌握度：待自评

## 范围

一帧的 `FRDGBuilder` 从构造、`AddPass` 录制、`Compile`（依赖 / 剔除 / barrier / 别名）到 `Execute` 落到 `FRHICommandList`，以及写一个最小全局 shader pass。

## 知识点清单

锚点见计划第 5 节 S1。

| # | 知识点 | 状态 | 日期 | 证据 / 备注 |
| :--- | :--- | :--- | :--- | :--- |
| 1.1 | 一帧一个 Builder（录制期 vs 执行期） | ☐ | | |
| 1.2 | RDG 资源（句柄、延迟分配、external / extraction） | ☐ | | |
| 1.3 | Pass 参数结构（绑定表 + 依赖声明） | ☐ | | |
| 1.4 | AddPass 与常用封装 | ☐ | | |
| 1.5 | Compile：依赖、剔除、barrier、transient 别名 | ☐ | | |
| 1.6 | Execute → ExecutePass → FRHICommandList | ☐ | | |
| 1.7 | 全局 shader 与 Render() 地图 | ☐ | | |

## 已确认理解

- 待自评

## 校准问题

`AddPass` 之后 lambda 何时、在哪个线程执行？某个 pass 的输出既没被后续 pass 读、也没被 extract，会怎样？为什么 RDG 能替你插 barrier，而 SnowEngine 要手写？

## 卡点 / 存疑

- （暂无）

## 关联

- 参考：`D:\ue\UERenderNotes\chapters\03-rdg.md`
- 前置：S0 常量缓冲链（[d3d12-constant-buffer](d3d12-constant-buffer.md)）、S0 一次 Draw 链（Graph `mesh-draw`）
- 后续：S2 VT（`FVirtualTextureSystem::Update`、`ApplyUpdates`、`TransferGPUToCPU` 都收 `FRDGBuilder&`）
- 可插入：S9 `9.2 资源状态与屏障`（讲 1.5 时）

## 过程记录

### 2026-11-19

- 建立文件。按计划推荐，S1 设为 `进行中`，VT 排在下一个。还没开始讲。
