# xLLM MR #1288 — Review 意见

- 来源：[MR #1288](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1288) · `feat: support per-chunk bounded swa replay on mlu.`
- 分支：`feat/mlu-v41-swa-replay-main` → `main`，5 个提交，28 个变更文件。当前 head 为 `207ae5783ddf9f1202cc2035e8fe9f1cfe0aca6e`。
- 页面状态：Open / Reviewing。3 项状态检查已通过，合并需 2 人批准，页面显示仍在等待人工评审。
- 提取时间：2026-12-16 11:42（UTC+08:00）。收录所有评审者及所有处理状态。
- 收录范围：5 条根评论（4 条待解决的行级意见、1 条独立自动评审小结），0 条回复。Conversation 标签显示 4，时间线第 2 页为空。另附 MR 作者说明。
- 评审版本：4 条行级意见均锚定在 `0510e95e` → `207ae578`，与小结所列范围一致。

## 行动索引（导出者对评审意见的摘要）

| 意见 | 评审标注 | 位置 | 评审建议 |
| --- | --- | --- | --- |
| C1 | 应修 | `llm_request_factory.cpp:353` | 按采样 slot 的位置校验，允许采样点全部位于保留窗口内的长 prompt。 |
| C2 | 可改 | `deepseek_v41_unified_attention_test.cpp:200` | 调整测试数据或直接检查参与归约的键数，使断言能区分 127 和 128 个有效键。 |
| S1 | 可改 | `deepseek_v41_attention_cp_test.cpp:105` | 清空 raw 计数后验证回退分支并重算期望值，或删除未被读取的赋值。 |
| S2 | 参考 | `deepseek_v41_metadata.cpp:449` | 让压缩元数据与前缀回放共用按 ratio 计算池化前缀的函数。 |

## 作者说明 — ext.luolei15｜2026/12/15 20:11:46｜MR 描述

### Documentation

- clarify mixed prefill and SWA prefix replay limits.

### Feature

- enable DeepSeek V4.1 SWA compaction on mixed MLU steps.
- enable DeepSeek V4.1 SWA prefix replay on MLU.
- support per-chunk bounded SWA replay for DeepSeek V4.1 on MLU.

## C1 — 邓英旭（dengyingxu1）｜2026/12/16 00:52:53｜`xllm/core/framework/request/llm_request_factory.cpp:353`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1288#discussion_r3572517)

**审记 v2 · C1 · 应修**（正确性 · 分片综合探测）


▸ 原因：新增校验只比较 prompt 总长度与 window_size，完全忽略 sample_slots 的 token_position，而 bounded replay 只丢弃 chunk 前段、保留末尾 window 行（deepseek_v41_metadata.cpp:248-260）。于是在 enable_swa_bounded_replay 的 MLU native / NPU python 上，任何超过一个窗口的 prompt 即使采样 slot 落在必然保留的尾部窗口内也被整请求拒绝，属既有可用请求的行为回退，提示文案「beyond one window」也与实际语义不符。

▸ 建议：改为按 slot 位置判定：仅当 std::any_of(sp.sample_slots, token_position &lt; prompt_len - window) 成立时才拒绝，否则放行；文案同步改为「不保留窗口之前的位置」。

<sub>xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验</sub>

差异摘录（新增行 350–353）

```diff
+  if (!sp.sample_slots.empty() &&
+      uses_dsv41_swa_compaction(model_args_->model_type()) &&
+      local_prompt_tokens.size() >
+          static_cast<size_t>(model_args_->window_size())) {
```

## C2 — 邓英旭（dengyingxu1）｜2026/12/16 00:52:54｜`tests/core/layers/mlu/deepseek_v41_unified_attention_test.cpp:200`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1288#discussion_r3572518)

**审记 v2 · C2 · 可改**（正确性 · 分片综合探测）


▸ 原因：该断言对 off-by-one 没有鉴别力：容差 0.01 远大于 128/129−127/128≈6e-5，且输出张量为 bf16（第 192 行），0.99 附近量化步长约 4e-3，即使把容差收紧到 1e-4 也区分不出活跃 ring 行数是 127 还是 128，注释描述的「另一 query 有 127 个活跃行」并未被真正验证。

▸ 建议：改为可分辨的构造：让 ring 各行取不同值（如按行递增），使 127 个键与 128 个键的 softmax 结果差远超 bf16 最小步长，或直接断言参与归约的键数/权重和，而不仅收紧容差。

<sub>xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验</sub>

差异摘录（新增行 197–200）

```diff
+        m,
+        /*ratio=*/1);
+    EXPECT_NEAR(output[0][0][0].item<float>(), 0.5, 0.01);
+    EXPECT_NEAR(output[1][0][0].item<float>(), 128.0 / 129.0, 0.01);
```

## S1 — 邓英旭（dengyingxu1）｜2026/12/16 00:52:54｜`tests/core/layers/mlu/deepseek_v41_attention_cp_test.cpp:105`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1288#discussion_r3572519)

**审记 v2 · S1 · 可改 · 可能的 Dead Code**（规范 · 仓库规范与坏味道）


▸ 原因：deepseek_v41_attention_cp_test.cpp:105 的 dp_global_token_nums = {384, 1} 只写不读：上一行只把 raw_dp_global_token_nums\[1] 置 0 而未清空，plan_swa_replay（deepseek_v41_metadata.cpp:281-283）在 raw 非空时一律取 raw，因此用例想覆盖的「无 raw 计数、带 dummy 行」回退分支从未执行，末尾 dp_counts=={128,0} 断言仍由 raw 路径满足。

▸ 建议：在赋 dp_global_token_nums 前调用 raw_dp_global_token_nums.clear() 并据此重算期望 dp_counts 以真正覆盖回退分支；若不打算覆盖该分支，直接删除这行写入以免给出已覆盖的错觉。

<sub>xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验</sub>

差异摘录（新增行 102–105）

```diff
+    input.attention.host.q_seq_lens = {0};
+  }
+  input.parallel.raw_dp_global_token_nums[1] = 0;
+  input.parallel.dp_global_token_nums = {384, 1};
```

## S2 — 邓英旭（dengyingxu1）｜2026/12/16 00:52:54｜`xllm/core/layers/mlu/deepseek_v41/deepseek_v41_metadata.cpp:449`｜待解决

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1288#discussion_r3572520)

**审记 v2 · S2 · 参考 · 可能的 Duplicated Code**（规范 · 仓库规范与坏味道）


▸ 原因：deepseek_v41_metadata.cpp:449 与既有 prepare_compress_metadata 的 90-92 行是同一「按 ratio 取整的池化前缀累加」公式的第二份手写实现，仅把区间下界由 begins\[seq] 换成 starts\[seq]；两处必须同步维护，一旦起点对齐或取整规则改动，compressor 输出行数与 replay 行映射会静默错位且无编译期提示。

▸ 建议：在匿名命名空间抽出按 per-seq \[start, end) 计算 ratio 池化前缀的辅助函数（如 accumulate_pooled_prefix(starts, ends, ratio)），让 prepare_compress_metadata 与 prepare_prefix_replay 共同调用。

<sub>xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验</sub>

差异摘录（新增行 446–449）

```diff
+        floors[seq] ? std::min(end, floors[seq] + window) : begins[seq];
+    for (int32_t ratio : {1, 2}) {
+      auto& values = offsets[ratio - 1];
+      values[seq + 1] = values[seq] + end / ratio - starts[seq] / ratio;
```

## 自动评审小结 — 邓英旭（dengyingxu1）｜2026/12/16 00:52:54｜MR 总体评论｜无处理状态

### 审记 v2 · 本次发现 4 处需关注：1 处应修 · 2 处可改 · 1 处参考

```text
┌────────────────────────────────────────────────────────────┐
│ !1288 · feat: support per-chunk bounded swa replay on mlu. │
│ head 207ae5783d · 12-16 00:52 · 28 文件 +844 / −66         │
│                                                            │
│ 正确性  分片综合探测（大diff）候选 6 → 确认 2              │
│ 规范    仓库规范 + 坏味道     候选 4 → 确认 2              │
│ 意图    描述与提交对齐        候选 0 → 确认 0              │
└────────────────────────────────────────────────────────────┘
```

**已挂到对应代码行**（详见 Diff 行内评论）

▸ **C1 · 应修** `xllm/core/framework/request/llm_request_factory.cpp:353` — 新增校验只比较 prompt 总长度与 window_size，完全忽略 sample_slots 的 token_position，而 bounded replay 只丢弃 chunk 前段、保留末尾 window…

▸ **C2 · 可改** `tests/core/layers/mlu/deepseek_v41_unified_attention_test.cpp:200` — 该断言对 off-by-one 没有鉴别力：容差 0.01 远大于 128/129−127/128≈6e-5，且输出张量为 bf16（第 192 行），0.99 附近量化步长约 4e-3，即使把容差收紧到 1e-4 也…

▸ **S1 · 可改 · 可能的 Dead Code** `tests/core/layers/mlu/deepseek_v41_attention_cp_test.cpp:105` — deepseek_v41_attention_cp_test.cpp:105 的 dp_global_token_nums = {384, 1} 只写不读：上一行只把 raw_dp_global_token_nums\[…

▸ **S2 · 参考 · 可能的 Duplicated Code** `xllm/core/layers/mlu/deepseek_v41/deepseek_v41_metadata.cpp:449` — deepseek_v41_metadata.cpp:449 与既有 prepare_compress_metadata 的 90-92 行是同一「按 ratio 取整的池化前缀累加」公式的第二份手写实现，仅把区间下界由…

**审记说明**

▸ 范围：`0510e95e` → `207ae578`（仅静态阅读改动及上下文，未编译、未运行测试；存量问题不在此列）

▸ 复核：所有候选意见均经 diff 锚定与独立源码核验两道闸门（过滤 6 条未通过核验的候选意见，明细见本地报告）

▸ 依据：仓库规范取自 base 提交（`SKILL.md` / `custom-code-style.md` / `AGENTS.md`）；clang-format 等工具检查不在此列

▸ 模式：综合单路探测 + 联合独立源码核验（省 token 模式，每 MR 仅首轮审记 1 次）

<sub>xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验 · 只对本次改动负责</sub>
