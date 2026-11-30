# xLLM MR #1057 — Review 意见

- 来源：[MR #1057](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057)
- 标题：`feat: support per-rank request buckets for mlu decode graph warmup and replay.`
- 分支：`feat/mlu-designated-graph` → `main`。页面显示 3 个提交、28 个变更文件、1,184 行新增和 589 行删除。
- 当前版本：`5a938c268e1a55b4ea21f974945cd349157407d7`。两条行级评论均锚定该版本。
- 页面状态：Open / Review Required，需 2 人批准。状态检查显示 2 项通过，xLLM 服务 CI 流水线 #9271455 仍在运行。
- 提取时间：2026-11-30 17:40（UTC+08:00）。通过已登录的 Chrome 刷新读取页面，并核对 Conversation、Commits、Files Changed 和页面的讨论接口。
- 筛选与计数：未按作者或解决状态筛选。收录 2 条行级根评论（均待解决）、0 条回复、0 条独立评审小结，另附 MR 作者说明。Conversation 显示 2，讨论接口第 2 页为空。
- 以下技术判断来自评审者，未经独立验证。

## 行动索引（导出者摘要）

| 评论 | 类别 | 评审建议 |
| --- | --- | --- |
| R01 | 正确性 | 根据实际批次验证每请求 token 数是否一致，再确定投机验证宽度。批次不一致时回退到 eager。 |
| R02 | 正确性 | 将配置的全局批量上限传给预热规划器，由规划器计算最大批次。 |

## 作者说明 — ext.luolei15｜2026/11/30 17:19:48｜MR 描述

### 描述

为原生 MLU 解码图增加了按每个 DP rank 的请求数配置捕获规格的能力。通过 graph_capture_sizes，可以在服务启动时为常见负载提前捕获计算图，在线解码时复用这些图。该能力覆盖普通解码，以及 MTP、DFlash2 和 DSpark 中已有图执行支持的阶段。

- 配置方式。 命令行接受逗号分隔的正整数，例如 --graph_capture_sizes=10,20，JSON 配置接受整数数组 [10, 20]。在 MLU 上，10 表示每个 DP rank 的 10 个请求。使用该配置需要启用解码图和 padding。
- 启动预热。 显式配置请求桶时，预热器将每个桶乘以 dp_size，换算成要构造的全局请求数，并按批量从大到小预热。超过批量上限或 KV cache 可容纳请求数的规格会被跳过并记录警告。省略配置时，普通解码和投机解码分别使用各自的默认分桶。设置 disable_graph_warmup=true 后，线上仍可按需捕获。
- 在线选图。 普通单 token 解码按最忙 DP rank 的请求数选图，在默认桶和配置桶中选择能容纳该负载的最小桶，再按 TP 要求对齐。负载超过最大配置桶时，继续使用该阶段的默认分桶规则。对于每个请求包含多个 token 的投机验证阶段，规划器会根据每请求的 token 数换算图形状，使 padding 后仍保留完整的请求跨度。
- NPU ACL 预热。 NPU ACL 的 graph_capture_sizes 以每个 DP rank 的 token 行数为单位。预热器根据验证阶段每个请求对应的 token 行数换算请求批量，并处理全局批量无法被 DP 数量整除时可能触及的额外 token 桶。
- 回归覆盖。 分支补充了配置校验、预热容量裁剪、投机验证选桶和 TP 对齐测试，并新增八卡 MLU 用例，覆盖普通解码和 DSpark 对指定请求桶的图回放。

例如，八卡 DP=8、TP=1 时，设置 --graph_capture_sizes=10，容量充足时会用 80 个全局请求预热，每个 rank 分到 10 个。在线普通解码时，如果最忙的 rank 有 9 个请求，就可以复用预热得到的 10 行图。

## R01 — 邓英旭（dengyingxu1）｜2026/11/30 17:29:24｜`mlu_graph_planner.cpp:129`｜待解决

- 页面锚点：`xllm/core/runtime/mlu_graph_planner.cpp:129`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543156)

**1. 正确性 — flat verify width derived from num_speculative_tokens ignores actual per-request widths**
位置：`xllm/core/runtime/mlu_graph_planner.cpp:129-146`

get_flat_verify_query_width returns num_speculative_tokens+1 whenever step.params.meta.num_speculative_tokens > 0, before checking that the execution batch is uniform. For a non-uniform num_scheduled_tokens batch (some requests shorter than the verify width), this width is used to compute request buckets and padded token counts in select_graph_bucket, which can produce a padded layout that does not correspond to the actual request shapes.

建议Validate uniformity of num_scheduled_tokens (or derive the width from the batch) before trusting meta.num_speculative_tokens; fall back to std::nullopt / eager when the batch is not uniform.

页面在锚点处显示的差异摘录

```diff
-      world_size % dp_size != 0) {
+int32_t get_tp_size(const xllm::runtime::Options& options) {
+  const int32_t world_size = options.world_size();
+  const int32_t dp_size = options.dp_size();
```

## R02 — 邓英旭（dengyingxu1）｜2026/11/30 17:29:24｜`profile_manager.cpp:957`｜待解决

- 页面锚点：`xllm/core/scheduler/profile/profile_manager.cpp:957`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543157)

**2. 正确性 — max_decode_batch_size clamped to last warmup batch before plan is built, dropping configured capacity**
位置：`xllm/core/scheduler/profile/profile_manager.cpp:957-960`

When global_warmup_batch_sizes is nonempty, max_decode_batch_size is overwritten with global_sizes.back(). That value is then passed as configured_max_global_batch_size to build_decode_graph_warmup_plan and used for warmup_capacity, so the planner can no longer see the full configured limit when computing balanced batches; the clamp is applied from the plan's own output rather than the configured limit.

建议Do not clamp max_decode_batch_size from the plan output; pass the configured limit to the planner and let it derive the largest batch.

页面在锚点处显示的差异摘录

```diff
                                       .acl_graph_decode_batch_size_limit())),
             static_cast<uint32_t>(std::max<int32_t>(1, options_.dp_size()))));
   }
+  const auto& warmup_config = decode_graph_warmup_plan_.warmup_config;
```
