# xLLM MR #1231 — Review 意见

- 来源：[MR #1231](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231) · `perf: fused qwen3.5 gated delta net for mlu.`
- 分支：`perf/mlu-gdn-comm-fusion` → `main`，6 个提交，34 个变更文件。页面当前 head 为 `c5ff1fe799433596f1f1e8ae71525a7eeae10aed`。
- 页面状态：Open / Reviewing。合并需 2 人批准，3 项状态检查已通过，仍在等待人工评审。
- 提取时间：2026-12-11 09:38（UTC+08:00）。收录所有评审者及所有解决状态。
- 收录范围：11 条根评论（10 条待解决的行级意见、1 条独立自动评审小结），0 条回复。Conversation 标签显示 10，时间线第 2 页为空。另附 MR 作者说明。
- 版本差异：10 条行级意见的页面锚点均为 `2466396575` → `c5ff1fe799`。邓英旭的小结自述评审范围为 `701fad0a` → `81164912`。评审意见是否适用于当前 head 尚未独立验证。

## 行动索引（导出者对行级评审意见的摘要）

以下文件均位于 `xllm/core/kernels/mlu/bangc/src/gdn/`。

| 评论 | 评审者 | 标注 | 文件与行号 | 评审建议 |
| --- | --- | --- | --- | --- |
| R01 | 邓英旭 | 可改 | `gdn_fast_oproj.mlu:444` | 合并 T==1 decode 尾段的 SRAM→NRAM 搬运，只执行一次同步。 |
| R02 | 邓英旭 | 可改 | `gdn_592_prim.h:23` | 将共享头中的布局常量、维度参数统一为固定宽度整数。 |
| R03 | 邓英旭 | 可改 | `gdn_common.h:358` | 删除旧内核的 update_conv_cache_parallel 兼容宏。 |
| R04 | 邓英旭 | 可改 | `gdn_fused_ln_inproj.mlu:201` | 给单行 if/else 分支补齐花括号，再统一格式化。 |
| R05 | 邓英旭 | 可改 | `gdn_fused_ln_inproj.mlu:335` | 清理 overlap_stores 恒为 false 时不可达的分支和状态变量。 |
| R06 | 冯艳 | minor | `gdn_common.h:185` | 删除无调用的 compute_beta_g_scalar 和旧别名宏。与 R03 涉及同一宏。 |
| R07 | 冯艳 | minor | `gdn_common.h:21` | 为门类型和数值常量使用有类型的定义，替换 C 风格转换。 |
| R08 | 冯艳 | minor | `gdn_592_prim.h:428` | 将两个权重辅助函数移入命名空间，统一整数类型和转换写法。 |
| R09 | 冯艳 | minor | `gdn_lnip_prologue.h:181` | 调整 LnWideCursor 的类设计，或把方法移为自由函数。 |
| R10 | 冯艳 | minor | `gdn_lnip_prologue.h:31` | 两个头文件共用一组 WRAM/NRAM 内联汇编辅助函数。 |

## 作者说明 — ext.luolei15｜2026/12/10 19:42:23｜MR 描述

MLU Mega GDN.

## R01 — 邓英旭（dengyingxu1）｜2026/12/10 19:55:12｜`gdn_fast_oproj.mlu:444`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565095)

**审记 v2 · C1 · 可改**（正确性 · 分片综合探测）

▸ 原因：T==1 decode 尾段（gdn_fast_oproj.mlu:437-452）逐 tile 发 4 次 64 元素 SRAM2NRAM 并对每个 tile 打一次 sync.pmv.csimd，而共享头 run_epilogue_t1（gdn_oproj_epilogue.h:627-634）对同布局的 `my_nt*1024` 连续字节一次搬完、仅一次屏障。hidden=4096 时每层每 step 多出 2×3 次搬运与 1 次额外 pmv 屏障，直接叠在 decode 关键路径上。

▸ 建议：按 run_epilogue_t1 改写：用一次 __memcpy_async 把 `base~base+my_nt*1024` 搬到 NRAM（p_all），只打一次 sync.pmv.csimd，再在循环内以 `p_all + i*256` 做三次 __bang_add 与 float2bfloat16。

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验

差异摘录（新增行 441–444）

```diff
+        }
+        const float *base = sram_part + static_cast<int64_t>(ti * 4) * 64;
+        __memcpy_async(p0, base + 0 * 64, 64 * 4, SRAM2NRAM);
+        __memcpy_async(p1, base + 1 * 64, 64 * 4, SRAM2NRAM);
```

## R02 — 邓英旭（dengyingxu1）｜2026/12/10 19:55:12｜`gdn_592_prim.h:23`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565096)

**审记 v2 · S1 · 可改**（规范 · 仓库规范与坏味道）

▸ 依据：custom-code-style.md「- **Use fixed-width integers** (`int32_t`, `int64_t`) instead of plain `int`, unless the API you are calling explicitly…」

▸ 原因：新增共享头 gdn_592_prim.h 的布局常量与 LT 投影原语参数仍用裸 int（第 23-29 行 constexpr int kDim/kWramBytes/kLtCount/kLtStride/kLtChunkF32，第 97-192 行 conv_mul_scalar_f32/conv_plain_f32/conv_outer_add_mul_f32/conv_outer_add_only_f32/conv_outer_only_f32 的 int m/int k/int n），而同 MR 的 gdn_fast_oproj.mlu、gdn_fused_ln_inproj.mlu 全部用 int32_t，违背规范且掩盖 32/64 位索引混用。

▸ 建议：将该头所有常量改为 constexpr int32_t，`conv_*` 原语的 m/k/n 及 row_sums_f32 的 rows/width、issue_weights_io0_async 与 finalize_weights_f32 的 Hv 参数统一改为 int32_t，模板参数 Head/TileV 保持 constexpr int32_t 推导。

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验

差异摘录（新增行 20–23）

```diff
+
+namespace gdn592 {
+
+constexpr int kDim = 128;
```

## R03 — 邓英旭（dengyingxu1）｜2026/12/10 19:55:12｜`gdn_common.h:358`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565097)

**审记 v2 · S2 · 可改 · 可能的 Dead Code**（规范 · 仓库规范与坏味道）

▸ 原因：gdn_common.h:358 为「向后兼容旧内核」新增的宏别名 update_conv_cache_parallel 在全仓零调用：唯一调用方 gdn_decode_verify.mlu:1558 直接写 update_conv_cache_fast，本次 MR 又删除了旧内核调用方，兼容层已无使用者，只留下污染宏命名空间的死代码。

▸ 建议：删除 gdn_common.h:358 这行 #define；若仓外确有依赖，改在 CHANGELOG/迁移说明里记录重命名，而不是保留无调用者的宏别名。

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验

差异摘录（新增行 355–358）

```diff
+}
+
+// Keep alias for backward compatibility with older kernels
+#define update_conv_cache_parallel update_conv_cache_fast
```

## R04 — 邓英旭（dengyingxu1）｜2026/12/10 19:55:12｜`gdn_fused_ln_inproj.mlu:201`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565098)

**审记 v2 · S3 · 可改**（规范 · 仓库规范与坏味道）

▸ 依据：custom-code-style.md「**Always use braces `{}`** with `if`, `while`, `for`, even for single-line bodies.」

▸ 原因：新增的 gdn_fused_ln_inproj.mlu 中大量单行 if/else 未加花括号（已核实 201-202、356-357、418-424、428-434、600-601、609-610、710-711、717、756-757、776-777、797-798、835-836），明确违反仓库规范「Always use braces {} with if/while/for, even for single-line bodies」，且 clang-format 不会自动补花括号。

▸ 建议：按规范为上述所有 if/else 分支补上花括号（含 `if (ch == 0) {...} else {...}` 形式），再用 clang-format 20.1.6 以仓库根 .clang-format 统一格式化。

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验

差异摘录（新增行 198–201）

```diff
+
+    const int32_t rem_nram = (kNramBytes - res_save_bytes) - off - 256;
+    int32_t R = rem_nram / (D * 12);
+    if (R > 8) R = 8;
```

## R05 — 邓英旭（dengyingxu1）｜2026/12/10 19:55:12｜`gdn_fused_ln_inproj.mlu:335`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565099)

**审记 v2 · S4 · 可改 · 可能的 Dead Code**（规范 · 仓库规范与坏味道）

▸ 原因：第 335 行常量 overlap_stores 恒为 false，使 360-365 的重叠 residual_out store、368-384 的 pending qkvz store、441-443 的 pending_store_ti 赋值全部不可达；随之 stored_tiles 恒为 0、res_stored 恒为 false，导致 565/572 行 `!res_stored` 恒真、多处 `stored_tiles` 起点恒为 0，约 90 行死代码留在核心 GEMM 内核中，干扰 NRAM/WRAM 布局与同步序列的阅读。

▸ 建议：删除 overlap_stores 及三个死分支，同时删除只写不读的 pending_store_ti/stored_tiles/res_stored，把相关循环起点直接写成字面量；若确需保留重叠 store 能力，改为模板参数并用 CHECK 绑定取值。

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验

差异摘录（新增行 332–335）

```diff
+  int32_t ba_red_off = a_total_bytes + 2 * acc_bytes + tiles_per_core * bf_tile_bytes;
+  int32_t slot3 = 0;
+  // For T > 1, overlap qkvz_out[0..tpc-2] and residual_out stores DURING the GEMM loop!
+  const bool overlap_stores = false;
```

## R06 — 冯艳（fengyan.119）｜2026/12/10 20:43:29｜`gdn_common.h:185`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565202)

【🔵 minor】【🧹 dead-code】

### compute_beta_g_scalar 与 update_conv_cache_parallel 别名宏在全仓无任何调用方

**🔎 问题**

> gdn_common.h:185 的 compute_beta_g_scalar（标量 beta/softplus 版本）在全仓只有定义命中，无调用方；gdn_common.h:358 的 #define update_conv_cache_parallel update_conv_cache_fast 注释写明为旧内核保留兼容，但旧内核入口已在本 MR 中删除，宏同样零引用。未使用的实现与实际使用的路径并存，后续修改门控公式时容易被误改或漏改。

**🔧 修改建议**

删除 gdn_common.h:185 起的 compute_beta_g_scalar 定义和第 358 行的别名宏（update_conv_cache_fast 本身有真实调用方 gdn_decode_verify.mlu:1558，保留）。

**🔬 复现步骤** `🔧 静态检查`

未执行的复现步骤：在仓库根执行 grep -rn compute_beta_g_scalar 与 grep -rn update_conv_cache_parallel，均只有定义/宏行命中，无使用方。

差异摘录（新增行 182–185）

```diff
+}
+
+// Scalar beta and decay calculation
+__mlu_func__ inline void compute_beta_g_scalar(bfloat16_t b_bf16,
```

## R07 — 冯艳（fengyan.119）｜2026/12/10 20:43:29｜`gdn_common.h:21`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565203)

【🔵 minor】【🎨 style】

### gdn_common.h 使用 #define 定义门类型常量且 bf16_to_f32_scalar 使用 C 风格强制转换

**🔎 问题**

> gdn_common.h:35 `uint32_t bits = ((uint32_t)raw) << 16;` 使用 C 风格 cast，违反项目风格"Use static_cast for all type conversions. Never use C-style casts"（custom-code-style-cpp.md §3）。GDN_GATE_SIGMOID/GDN_GATE_SILU（:25-26）是无类型的对象式宏，实际上是一套与 GdnGateType 平行的门类型整数常量，与文件内/项目 enum class 用法不一致且无类型保护；GDN_LOG2E/GDN_EPS 等数值常量同样是全局宏，被 .mlu 设备源包含后在所有翻译单元可见，易与其它头冲突。

**🔧 修改建议**

把 bf16_to_f32_scalar((uint32_t)raw) 改为 `static_cast<uint32_t>(raw)`；`GDN_GATE_*` 改为与 torch_api 共用的 enum class（或至少 constexpr 常量），GDN_LOG2E/GDN_EPS 等数值宏改为命名空间内 constexpr float。

**🔬 复现步骤** `🔧 静态检查`

查看 gdn_common.h:21-35。

差异摘录（新增行 18–21）

```diff
+#include <math.h>
+#include <stdint.h>
+
+#define GDN_LOG2E 1.44269504088896340736f
```

## R08 — 冯艳（fengyan.119）｜2026/12/10 20:43:30｜`gdn_592_prim.h:428`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565204)

【🔵 minor】【🎨 style】

### issue_weights_io0_async/finalize_weights_f32 位于全局命名空间，使用 plain int 参数与 C 风格 size_t 转换

**🔎 问题**

> gdn_592_prim.h:423 关闭 namespace gdn592 后，issue_weights_io0_async（:428，8 个 plain int 参数）与 finalize_weights_f32（:465）落在全局作用域，:447-459 使用 (size_t)Hv C 风格转换。违反项目风格"固定宽度整数（int32_t/int64_t）代替 plain int"与"禁止 C 风格 cast"（custom-code-style-cpp.md §3）；作为被 4 个新增 .mlu 内核包含的共用头，把两个辅助函数暴露到全局命名空间，与文件内其余原语的命名空间组织不一致。

**🔧 修改建议**

把两个函数移回 namespace gdn592（或专门的 gdn 权重加载命名空间），int 参数改 int32_t，三处 (size_t)Hv 改 `static_cast<size_t>(Hv)`；海量调用方（gdn_decode_592.mlu、gdn_fused_dec_oproj.mlu、gdn_mega_gdn.mlu、gdn_verify_2stage_592.mlu）行为不变。

**🔬 复现步骤** `🔧 静态检查`

查看 gdn_592_prim.h:423-490 与调用方 clang 报错/警告（未执行）。

差异摘录（新增行 425–428）

```diff
+// Async parallel weight load on IO0 into disjoint 512B NRAM staging (zero sync
+// stalls!) w_raw_prolog layout: [0..127]=norm_w, [128..191]=A_log,
+// [192..255]=dt_bias
+__mlu_func__ inline void issue_weights_io0_async(float* norm_w_f32,
```

## R09 — 冯艳（fengyan.119）｜2026/12/10 20:43:30｜`gdn_lnip_prologue.h:181`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565205)

【🔵 minor】【🎨 style】

### LnWideCursor 是带 init/ti/advance 成员函数的 struct，违反项目"struct 仅用于数据聚合"规则

**🔎 问题**

> gdn_lnip_prologue.h:181-208 的 LnWideCursor 在 struct 内定义了三个有状态成员函数（init/ti/advance，游标推进逻辑），违反项目 C++ 风格类设计规则：struct 只用于纯数据聚合，需要方法时必须使用 class（custom-code-style-cpp.md §4）。同文件 MatMulPlan/CnnlDevCtx 等按纯数据聚合使用 struct，风格不一致。

**🔧 修改建议**

改为 `class LnWideCursor final`，字段设为 private 并保留 ti()/advance() 访问；或改成纯数据 struct 配两个自由函数。引用方（gdn_mega_gdn.mlu）语义不变。

**🔬 复现步骤** `🔧 静态检查`

查看 gdn_lnip_prologue.h:181-208。

差异摘录（新增行 178–181）

```diff
+  }
+}
+
+struct LnWideCursor {
```

## R10 — 冯艳（fengyan.119）｜2026/12/10 20:43:30｜`gdn_lnip_prologue.h:31`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1231#discussion_r3565206)

【🔵 minor】【♻️ reuse】

### gdn_lnip_prologue.h 与 gdn_oproj_epilogue.h 各自维护一套逐字相同的 WRAM/NRAM 内联汇编辅助函数

**🔎 问题**

> kBankStride（32*1024）、align64、sync_cluster_mv（__sync_cluster_wait 同参数）、ld3d_wram_io0/io1、load_tile64_io0/io1、ld3d_rm_io0/io1 的内联汇编体在 gdn_lnip_prologue.h（namespace gdn_lnip_pro）与 gdn_oproj_epilogue.h（namespace gdn_oproj_epi）中逐字一致，仅前缀不同。对硬件指令封装的任何修正（stride、段数）都必须双处同步；gdn_mega_gdn.mlu 同时包含两个头。满足 reuse 条件：现有符号明确（op_align64/op_ld3d_wram_io0 等）、替换物具体。

**🔧 修改建议**

抽到公共设备辅助头（如 src/gdn/gdn_wram_common.h，命名空间 gdn_wram），两个 prologue/epilogue 头包含它并删除各自本地副本；仓库已有 gdn_common.h 被多内核头共用的先例。

**🔬 复现步骤** `🔧 静态检查`

未执行的复现步骤：diff gdn_lnip_prologue.h:29-179 与 gdn_oproj_epilogue.h:46-110，逐函数比较汇编体一致。

差异摘录（新增行 28–31）

```diff
+
+constexpr int32_t kBankStride = 32 * 1024;
+
+__mlu_func__ __attribute__((always_inline)) int32_t ln_align64(int32_t x) {
```

## 独立自动评审小结 — 邓英旭（dengyingxu1）｜2026/12/10 19:55:12｜MR 时间线｜无解决状态

### 审记 v2 · 本次发现 5 处需关注：5 处可改

```text
┌────────────────────────────────────────────────────────────┐
│ !1231 · perf: fused qwen3.5 gated delta net for mlu.       │
│ head 8116491295 · 12-10 19:55 · 34 文件 +37254 / −11050    │
│                                                            │
│ 正确性  分片综合探测（大diff）候选 9 → 确认 1              │
│ 规范    仓库规范 + 坏味道     候选 9 → 确认 4              │
│ 意图    描述与提交对齐        跳过（描述不足或仅重复标题） │
└────────────────────────────────────────────────────────────┘
```

**已挂到对应代码行**（详见 Diff 行内评论）

▸ **C1 · 可改** `xllm/core/kernels/mlu/bangc/src/gdn/gdn_fast_oproj.mlu:444` — T==1 decode 尾段（gdn_fast_oproj.mlu:437-452）逐 tile 发 4 次 64 元素 SRAM2NRAM 并对每个 tile 打一次 sync.pmv.csimd，而共享头 run_…

▸ **S1 · 可改** `xllm/core/kernels/mlu/bangc/src/gdn/gdn_592_prim.h:23` — 新增共享头 gdn_592_prim.h 的布局常量与 LT 投影原语参数仍用裸 int（第 23-29 行 constexpr int kDim/kWramBytes/kLtCount/kLtStride/kLtCh…

▸ **S2 · 可改 · 可能的 Dead Code** `xllm/core/kernels/mlu/bangc/src/gdn/gdn_common.h:358` — gdn_common.h:358 为「向后兼容旧内核」新增的宏别名 update_conv_cache_parallel 在全仓零调用：唯一调用方 gdn_decode_verify.mlu:1558 直接写 upda…

▸ **S3 · 可改** `xllm/core/kernels/mlu/bangc/src/gdn/gdn_fused_ln_inproj.mlu:201` — 新增的 gdn_fused_ln_inproj.mlu 中大量单行 if/else 未加花括号（已核实 201-202、356-357、418-424、428-434、600-601、609-610、710-711、7…

▸ **S4 · 可改 · 可能的 Dead Code** `xllm/core/kernels/mlu/bangc/src/gdn/gdn_fused_ln_inproj.mlu:335` — 第 335 行常量 overlap_stores 恒为 false，使 360-365 的重叠 residual_out store、368-384 的 pending qkvz store、441-443 的 pen…

**审记说明**

▸ 范围：`701fad0a` → `81164912`（仅静态阅读改动及上下文，未编译、未运行测试；存量问题不在此列）

▸ 复核：所有候选意见均经 diff 锚定与独立源码核验两道闸门（过滤 8 条未通过核验的候选意见，另有 5 条低优先级项因上限折叠，明细见本地报告）

▸ 依据：仓库规范取自 base 提交（`SKILL.md` / `custom-code-style.md` / `AGENTS.md`）；clang-format 等工具检查不在此列

▸ 模式：综合单路探测 + 联合独立源码核验（省 token 模式，每 MR 仅首轮审记 1 次）

▸ diff 超出字符预算，21 个低优先级文件未纳入规范/意图路

▸ 5 个已删除/二进制/子模块/空 diff 文件无须评审

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验 · 只对本次改动负责
