# xLLM MR #1057 — Review 意见

- 来源：[MR #1057](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057)
- 标题：`feat: support per-rank request buckets for mlu decode graph warmup and replay.`
- 分支：`feat/mlu-designated-graph` → `main`。页面显示 3 个提交、28 个变更文件、1,184 行新增和 589 行删除。
- 当前版本：`e37a8107df72db450bc46b7eba38770dfb02ef1e`。评审发表后，源分支被强制推送。R01–R08 锚定旧版本 `5a938c268e1a55b4ea21f974945cd349157407d7`，页面标为 OutDated。R09–R11 锚定当前版本。
- 页面状态：Open / Reviewing，需 2 人批准。状态检查显示 2 项通过，xLLM 服务 CI 流水线 #9271455 仍在运行。
- 提取时间：2026-11-30 18:02（UTC+08:00）。刷新并展开 Conversation 中的旧讨论，核对 Commits、Files Changed 和讨论时间线接口。
- 筛选与计数：未按作者或解决状态筛选。收录 11 条行级根评论（9 条待解决、2 条标记为无需处理）、3 条回复、0 条独立评审小结，另附 MR 作者说明。Conversation 显示 14，时间线第 2 页为空。
- 以下技术判断来自评审者，未经独立验证。

## 行动索引（导出者摘要）

| 评论 | 类别 | 评审建议 |
| --- | --- | --- |
| R01 | 正确性（无需处理） | 根据实际批次验证每请求 token 数是否一致，再确定投机验证宽度。批次不一致时回退到 eager。 |
| R02 | 正确性（无需处理） | 将配置的全局批量上限传给预热规划器，由规划器计算最大批次。 |
| R03 | P2 | 对齐配置桶、默认桶的预热与在线选桶规则，或在文档和帮助中说明替换语义。 |
| R04 | P2 | 核对 flat 解码在全局容量无法被 DP 数整除时是否需要补预热尾批次。 |
| R05 | P3 | 核对 no_padding 下精确形状的预热命中范围，并说明其余形状的捕获行为。 |
| R06 | P2 | 按评审更正后的触发条件，记录跳过配置桶的信号，并确认生产路径可达性。 |
| R07 | P2 | 为 MLU 配置桶全部超容量、预热批次为零的情况补汇总告警。 |
| R08 | P3 | 补齐预热计划和在线选图在同一配置下的组合测试。 |
| R09 | 正确性 | 核对 grouped graph 对 DFlash2 query 和 chunked prefill 的显式判定，或用测试验证等价性。 |
| R10 | 正确性 | 恢复多 DP rank 路径下 decode flags 与 token 数组的长度校验。 |
| R11 | 正确性 | 让 partial-DP 尾批次比较使用与最后一个已加入批次一致的桶，并补非整除容量测试。 |

## 作者说明 — ext.luolei15｜2026/11/30 17:19:48｜MR 描述

### 描述

为原生 MLU 解码图增加了按每个 DP rank 的请求数配置捕获规格的能力。通过 graph_capture_sizes，可以在服务启动时为常见负载提前捕获计算图，在线解码时复用这些图。该能力覆盖普通解码，以及 MTP、DFlash2 和 DSpark 中已有图执行支持的阶段。

- 配置方式。 命令行接受逗号分隔的正整数，例如 --graph_capture_sizes=10,20，JSON 配置接受整数数组 [10, 20]。在 MLU 上，10 表示每个 DP rank 的 10 个请求。使用该配置需要启用解码图和 padding。
- 启动预热。 显式配置请求桶时，预热器将每个桶乘以 dp_size，换算成要构造的全局请求数，并按批量从大到小预热。超过批量上限或 KV cache 可容纳请求数的规格会被跳过并记录警告。省略配置时，普通解码和投机解码分别使用各自的默认分桶。设置 disable_graph_warmup=true 后，线上仍可按需捕获。
- 在线选图。 普通单 token 解码按最忙 DP rank 的请求数选图，在默认桶和配置桶中选择能容纳该负载的最小桶，再按 TP 要求对齐。负载超过最大配置桶时，继续使用该阶段的默认分桶规则。对于每个请求包含多个 token 的投机验证阶段，规划器会根据每请求的 token 数换算图形状，使 padding 后仍保留完整的请求跨度。
- NPU ACL 预热。 NPU ACL 的 graph_capture_sizes 以每个 DP rank 的 token 行数为单位。预热器根据验证阶段每个请求对应的 token 行数换算请求批量，并处理全局批量无法被 DP 数量整除时可能触及的额外 token 桶。
- 回归覆盖。 分支补充了配置校验、预热容量裁剪、投机验证选桶和 TP 对齐测试，并新增八卡 MLU 用例，覆盖普通解码和 DSpark 对指定请求桶的图回放。

例如，八卡 DP=8、TP=1 时，设置 --graph_capture_sizes=10，容量充足时会用 80 个全局请求预热，每个 rank 分到 10 个。在线普通解码时，如果最忙的 rank 有 9 个请求，就可以复用预热得到的 10 行图。

## R01 — 邓英旭（dengyingxu1）｜2026/11/30 17:29:24｜`mlu_graph_planner.cpp:129`｜无需处理｜旧版本

- 页面锚点：`xllm/core/runtime/mlu_graph_planner.cpp:129`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543156)
- 状态：罗磊标记为无需处理。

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

### 回复 — 罗磊（ext.luolei15）｜2026/11/30 17:59:54

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543239)

目前没有混合宽度的处理情况，不进行采纳

## R02 — 邓英旭（dengyingxu1）｜2026/11/30 17:29:24｜`profile_manager.cpp:957`｜无需处理｜旧版本

- 页面锚点：`xllm/core/scheduler/profile/profile_manager.cpp:957`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543157)
- 状态：罗磊标记为无需处理。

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

### 回复 — 罗磊（ext.luolei15）｜2026/11/30 18:00:34

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543242)

目前不建议益处移除这部分上限，防止遗漏批次

导出注：原文保留「益处移除」。

## R03 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:56:30｜`decode_graph_warmup_plan.cpp:92`｜待解决｜旧版本

- 页面锚点：`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:92`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543214)

**[P2] 配置桶一旦非空，预热日程就只剩配置桶；线上却会稳定选到更小的默认桶 —— 那些默认桶永远不会被预热**

`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:92-104`：`global_warmup_batch_sizes`（MLU 的 per-rank 请求数 × dp）非空时，计划把这张表当成**完整**预热日程并直接 `return`，不再生成任何默认请求桶：

```cpp
  const auto& global_sizes = warmup_config.global_warmup_batch_sizes;
  if (!global_sizes.empty()) {
    plan.batch_sizes.reserve(global_sizes.size());
    for (int64_t batch_size : global_sizes) {
      if (batch_size <= 0 || batch_size > max_global_batch_size) {
        LOG(WARNING) << "Skipping decode warmup batch_size=" << batch_size
                     << ", available_global_requests=" << max_global_batch_size;
        continue;
      }
      plan.batch_sizes.emplace_back(static_cast<int32_t>(batch_size));
    }
    return plan;
  }
```

而线上选桶是「默认桶与配置桶取小」（`xllm/core/runtime/mlu_graph_planner.cpp:359-365`）：

```cpp
  if (units_per_request && default_size != size) {
    const auto configured =
        find_request_bucket(requests, config_.configured_request_buckets);
    if (configured) {
      return std::min(default_size, *configured * width);
    }
  }
  return default_size;
```

合起来：**预热只捕获配置桶，线上却会把小于配置桶的负载稳定选到更小的默认桶**，那些默认桶形状从未预热。

后果链（手算）：DP=8、`max_seqs_per_batch=256`、`--graph_capture_sizes=24` → 启动只预热 `24×8 = 192` 个请求（每 rank 24）；一个「最忙 rank 9 请求」的普通单 token decode 会选 `min(lower_bound(9)=12, 24) = 12`，这张 12 行/请求的图从未捕获 → 第一个低负载 decode 步在真实请求路径上现场 capture，等于把预热成本挪到线上；反过来，预热花在 24 上的捕获在低负载阶段也用不到。

docs 的承诺是相反的：`docs/src/content/docs/zh/features/graph_mode.md:82` 写「预热和线上执行均从默认桶和配置桶中选择能容纳当前负载的最小桶」——预热侧并不成立（代码是「配置桶替换预热日程」）。

建议：预热批次取「配置桶 ∪ 小于最小配置桶的那几个默认桶值」（至少线性覆盖到最小配置桶），并在启动日志里打印「配置桶未覆盖、但线上仍会选到的默认桶」；若设计就是「配置桶替换预热日程」，请把 docs 与 `--graph_capture_sizes` 的 help 文本改成这一语义，并说明低负载区间会走懒捕获。

验证：加一个 DP=8、`graph_capture_sizes={24}`、capacity ≥ 192 的用例，断言计划里出现能映射到 12 行图的批次（或断言 docs 语义已改成「替换」）。

页面在锚点处显示的差异摘录

```diff
+  DecodeGraphWarmupPlan plan;
   plan.warmup_config = warmup_config;
-
+  const auto& global_sizes = warmup_config.global_warmup_batch_sizes;
```

## R04 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:56:30｜`decode_graph_warmup_plan.cpp:33`｜待解决｜旧版本

- 页面锚点：`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:33`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543215)

**[P2] REQUESTS 轨容量裁剪用 `floor(capacity/dp)` 截断、没有 partial-DP 尾批次：容量非 dp 整数倍且 floor 恰好压在桶边界时，最忙 rank 那一档永远预热不到**

`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:27-40`：REQUESTS 轨只保留「每 rank 装得下 `floor(capacity/dp_size)` 个请求」的桶，再整表乘回 `dp_size`：

```cpp
std::vector<int32_t> get_balanced_warmup_batches(int32_t configured_limit,
                                                 int32_t capacity,
                                                 int32_t dp_size,
                                                 bool speculative) {
  auto batches = runtime::get_decode_graph_request_buckets(
      configured_limit / dp_size, speculative);
  batches.erase(
      std::upper_bound(batches.begin(), batches.end(), capacity / dp_size),
      batches.end());
  for (int32_t& batch : batches) {
    batch *= dp_size;
  }
  return batches;
}
```

同文件的 token 轨（`:71-77`）显式补了「partial DP 批次能多到的那一档」，并写了注释说明原因；REQUESTS 轨缺同样的处理。

后果链（手算）：DP=8、`max_concurrent_requests=70`（`warmup_decode_for_graph` 取 `min(max_seqs_per_batch, max_concurrent_requests)`）→ per-rank 上界 `floor(70/8)=8` → 桶表 `{1,2,4,8}`、全局 `{8,16,32,64}`；满负载 70 请求时最忙 rank 有 `ceil(70/8)=9` 个请求，线上默认桶 `lower_bound(9)=12` → 需要「每 rank 12 请求」的图，而预热最大只到每 rank 8。注意这个缺口只在 floor 恰好落在桶边界时出现：若 floor 是 25 这类非边界值，计划顶桶 25 会被线上表抬到 32，反而覆盖了 ceil 档。

grouped 路径确实无法平衡预热 partial DP（各 rank token 数必须相等）；但 flat 普通 decode（`q_max_seq_len==1`，key 用最忙 rank 的 `max_tokens`）可以像 token 轨那样补一个 `capacity` 尾批次。

建议：REQUESTS 分支在 `capacity % dp_size != 0` 且「多一个请求会跨到新的请求桶」时追加 `capacity` 尾批次（仅 flat 有资格）；或在注释里写明「grouped 不允许 partial DP，故 REQUESTS 轨故意不补、flat 的顶档缺口已知」。

验证：DP=8、capacity=70 的 flat 普通 decode 用例，断言预热完成后「最忙 rank 9 请求」直接 REPLAY、不新增 capture。

页面在锚点处显示的差异摘录

```diff
+                                                 bool speculative) {
+  auto batches = runtime::get_decode_graph_request_buckets(
+      configured_limit / dp_size, speculative);
+  batches.erase(
```

## R05 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:56:33｜`mlu_graph_planner.cpp:342`｜待解决｜旧版本

- 页面锚点：`xllm/core/runtime/mlu_graph_planner.cpp:342`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543216)

**[P3] no_padding 下预热按请求桶捕获、线上按精确 shape 选图：只有请求数恰好等于某个桶值时才命中**

`xllm/core/runtime/mlu_graph_planner.cpp:342-344` 的第一步就是：no_padding 直接返回真实请求数，不查任何桶表。

```cpp
  if (config_.options.enable_graph_mode_decode_no_padding()) {
    return size;
  }
```

而预热侧（`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:151-158`）在 `enable_graph_mode_decode_no_padding=true` 时**仍然**生成请求桶批次，并把 `speculative` 参数强制成 `speculative && !no_padding`（no_padding 下恒为 false —— 这个开关参数在 no_padding 语义里是空转的）：

```cpp
  switch (warmup_config.capture_size_unit) {
    case GraphCaptureSizeUnit::REQUESTS_PER_DP_RANK:
      plan.batch_sizes = get_balanced_warmup_batches(
          no_padding ? max_global_batch_size : configured_limit,
          max_global_batch_size,
          dp_size,
          speculative && !no_padding);
      return plan;
```

后果链：`--enable_graph_mode_decode_no_padding=true` + `--enable_graph=true` + 默认开启的 warmup（不能配 `graph_capture_sizes`，配了会被 `validate()` 拒绝）→ 计划生成每 rank `1,2,4,8,12,16,24,32` 的请求桶 → 预热精确捕获这 7 个请求数；线上请求数在 1..32 之间连续取值，只有恰好等于桶值的那些能命中，其余全部在真实请求路径上 capture。启动预热的捕获时间与常驻显存换来的命中率很低。

补充说明：这条不匹配**不是本 MR 引入的**——旧的 compatibility / MTP token 日程同样只覆盖桶值。本 MR 的新事实是：这段调度被重写成请求桶，并新写了一个在 no_padding 下恒 false 的参数。

建议：no_padding 时跳过请求桶预热（或只保留必要的桶值），或让 no_padding 也走按桶 padding；至少在启动日志里写明「no_padding 下预热只覆盖桶值，其余请求数会懒捕获」。

验证：一个 no_padding + `enable_graph` + warmup 的用例，把「预热捕获的形状集合」与「live 对 1..32 逐个请求数产生的 key 集合」放进同一断言。

导出注：原文列出 8 个桶值，同段写作「这 7 个请求数」。

页面在锚点处显示的差异摘录

```diff
+    int64_t size,
+    std::optional<int64_t> units_per_request,
+    bool speculative) const {
+  if (config_.options.enable_graph_mode_decode_no_padding()) {
```

## R06 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:56:33｜`mlu_graph_planner.cpp:147`｜待解决｜旧版本

- 页面锚点：`xllm/core/runtime/mlu_graph_planner.cpp:147`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543217)

**[P2] flat 路径推不出请求宽度时，配置桶被静默跳过：designated graph 没生效，日志里也看不出来**

`xllm/core/runtime/mlu_graph_planner.cpp:147-153`：flat 路径的每请求宽度只能从 `execution_batch` 反推，`num_reqs<=0`、`num_tokens != step.tokens`、`num_scheduled_tokens` 长度不符、或宽度不均一，任一成立就返回 `nullopt`。

```cpp
  const auto& batch = step.params.execution_batch;
  if (batch.num_reqs <= 0 || batch.num_tokens != step.tokens ||
      batch.num_scheduled_tokens.size() !=
          static_cast<size_t>(batch.num_reqs) ||
      step.tokens % batch.num_reqs != 0) {
    return std::nullopt;
  }
```

`nullopt` 让 `select_graph_bucket` 的整个配置桶分支被 `if (units_per_request && default_size != size)` 短路（`:359-365`），选择直接落回默认 token 桶。

后果链：MTP flat verify 出现混合宽度（`num_scheduled_tokens.front() != back()`）→ 宽度不可知 → 配置桶完全不参与，该步按默认 token 桶选形状（例：27 行 → 32 行，`tests/core/runtime/mlu_graph_planner_test.cpp:350-356` 已钉住「混合宽度 → 32 行」）。用户配了 `--graph_capture_sizes`、也按 docs 开了 padding，但这一整类步骤永远用不到它；唯一的痕迹是捕获日志里的 `padded_num_tokens=32`，没有任何「配置桶被跳过」的可观测信号。

建议：在 `units_per_request` 为空的路径上加一个 WARNING 或 counter（例如 `mlu_graph_configured_bucket_skipped{reason=width_unknown}`），并在 docs 里写明配置桶只对「宽度可推知」的步骤生效。

验证：构造混合宽度用例，断言产生一条可观测日志/counter。

页面在锚点处显示的差异摘录

```diff
+      options.enable_graph_mode_decode_no_padding()) {
+    return 1;
+  }
+  const auto& batch = step.params.execution_batch;
```

### 回复 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:58:05

[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543226)

**补充 / 更正（captain 复核源码后）**：这条的触发条件比我上面写的窄，补正一处，避免误导读代码的人。

`get_flat_verify_query_width`（`xllm/core/runtime/mlu_graph_planner.cpp:138-146`）在 `meta.num_speculative_tokens > 0` 时**先**返回 `num_speculative_tokens + 1`，并不会检查 batch 是否均匀；只有 `meta.num_speculative_tokens == 0` 且 `enable_speculative_decode() && !enable_graph_mode_decode_no_padding()` 时，才会走「从 `execution_batch` 反推宽度 + 均匀性检查 → `nullopt`」那一段（`:147-161`）。

所以更准确的说法是：

- `meta.num_speculative_tokens > 0`（MTP / DFlash2 的 flat verify 步）时，混合宽度**不会**让 `units_per_request` 为空；它会用一个**与真实请求形状无关**的宽度去算桶与 padded 布局——这是另一条独立问题（dengyingxu1 的 1 号意见，`:129-146`），本条不重复。
- 只有 `meta.num_speculative_tokens == 0`、开启投机解码、且 batch 宽度不均一时，才会出现「`units_per_request` 为空 → 配置桶整段不参与」；此时回退也不是「token 桶」，而是**以宽度 1 走默认请求桶**、若落空再用 `get_decode_graph_token_bucket(size, false)`（`select_graph_bucket`，`:346-357`）。
- 单测里的混合宽度用例（`mlu_graph_planner_test.cpp` 的 `FlatMtpVerifyUsesBusiestRankRequestCount` 末段）正是 `meta == 0` 的构造，所以这条路径可在单测触发；**生产路径上的可达性需要作者确认**。

原建议仍然成立（只是范围收窄）：当 `units_per_request` 为空、配置桶因此不参与时，留一条可观测信号（日志 / counter / `eager_reason`），并在 docs 里写明配置桶只对「宽度可推知」的步生效。

## R07 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:56:33｜`engine_utils.cpp:89`｜待解决｜旧版本

- 页面锚点：`xllm/core/distributed_runtime/engine_utils.cpp:89`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543218)

**[P2] MLU 上配置桶全部超出容量时会变成「零预热」，而既有的 not-reachable 告警在 MLU 上永不触发**

`xllm/core/distributed_runtime/engine_utils.cpp:89-101` 把 per-rank 请求数乘 `dp_size` 得到全局批次，之后才交给计划：

```cpp
    case GraphCaptureSizeUnit::REQUESTS_PER_DP_RANK: {
      const auto& local_sizes = execution_config.graph_capture_sizes();
      auto& global_sizes = warmup_config.global_warmup_batch_sizes;
      global_sizes.reserve(local_sizes.size());
      for (int32_t requests_per_rank : local_sizes) {
        global_sizes.emplace_back(static_cast<int64_t>(requests_per_rank) *
                                  options.dp_size());
      }
```

计划里超上限的条目只打 per-item WARNING 并 `continue`（`decode_graph_warmup_plan.cpp:96-100`）；当全部条目都超限时 `batch_sizes` 为空，`profile_manager.cpp:981-984` 的 INFO 行只显示 `batch_count=0`（容易被跳过，没有 ERROR 级提示）。

更关键的是：`profile_manager.cpp:985-993` 那条「Some effective graph_capture_sizes … are not reachable」告警的判据是 `warmup_config.graph_capture_sizes`，而 **MLU 的这个字段恒为空**（MLU 的尺寸走 `global_warmup_batch_sizes`）——这条既有告警在 MLU 上永远不会触发。

后果链：DP=8、`--graph_capture_sizes=10`、`max_concurrent_requests=79`（或任意使 `capacity < 80` 的容量）→ 全局批次 80 > 79，被跳过 → 零预热，线上照旧懒捕获；日志里没有任何 ERROR/汇总告警说明「一条都没预热成」。

建议：把 not-reachable 告警的判据改成 `global_warmup_batch_sizes`（或两张表取并），并在 `batch_count == 0` 且配置非空时打一条 ERROR 级提示（明确 `prewarmed=0`）。

验证：`capacity=79`、`graph_capture_sizes={10}`、`dp=8` 的用例，断言出现一条包含 `prewarmed=0` 的 ERROR/WARNING（或 NPU 语义下 `EXPECT_DEATH`）。

页面在锚点处显示的差异摘录

```diff
-  warmup_config.graph_capture_sizes = runtime::get_decode_graph_capture_sizes(
-    options, static_cast<int64_t>(options.num_speculative_tokens()) + 1);
+  switch (warmup_config.capture_size_unit) {
+    case GraphCaptureSizeUnit::REQUESTS_PER_DP_RANK: {
```

## R08 — 马晓龙（maxiaolong.maxwell）｜2026/11/30 17:56:34｜`mlu_graph_dp_collective_test.cpp:398`｜待解决｜旧版本

- 页面锚点：`tests/core/runtime/mlu_graph_dp_collective_test.cpp:398`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543219)

**[P3] 三条组合契约没有测试钉住：配置桶×默认桶取小、partial-DP 容量、no_padding 预热命中率**

先说已有的保护：`tests/core/runtime/mlu_graph_planner_test.cpp:339-342` 与 `:377-381` 已经断言 `live.key == captured.key`（flat MTP verify 的两例，用 `is_graph_warmup=true` 合成预热请求），所以「预热侧与 live 侧形状一致」不是完全没测。

缺的是**同一配置下的组合**。8 卡用例（`tests/core/runtime/mlu_graph_dp_collective_test.cpp:398-402`）直接调 `build_decode_graph_warmup_plan(..., 200)`，`allocatable_sequences` 用默认 `INT32_MAX`，绕过了 `ProfileManager::warmup_decode_for_graph` 里的容量测量、并发裁剪与「capacity 不是 dp 倍数」的真实条件：

```cpp
      const auto plan = build_decode_graph_warmup_plan(
          build_decode_graph_warmup_config(options),
          /*configured_max_global_batch_size=*/200,
          size);
      CHECK(plan.batch_sizes == std::vector<int32_t>({80, 96, 192}));
```

于是「计划产出的形状集合」与「live 对给定负载选中的形状」在同一配置下没有任何断言对齐，任何一侧单独改动都能同时通过两边测试。

建议：补一个参数化用例，复用测试文件里已有的 `RecordingProfileEngine::decode_batch_sizes()`，把 plan 批次与 live 选择放进同一断言，最少覆盖三种组合：
1. `graph_capture_sizes={24}` + live 最忙 rank 9 请求（对应第一条 finding 的默认桶未被预热）；
2. `capacity=70 / dp=8` + live 每 rank 9 请求（对应 partial-DP 截断）；
3. `enable_graph_mode_decode_no_padding=true` + warmup 开关（预热形状与 live 精确 shape 的命中率）。

页面在锚点处显示的差异摘录

```diff
+    MluGraphExecutorImpl executor(&model, args, device, options);
+    executor.set_dp_process_group(&group);
+    if (!skip_warmup) {
+      const auto plan = build_decode_graph_warmup_plan(
```

## R09 — 邓英旭（dengyingxu1）｜2026/11/30 18:02:15｜`mlu_graph_planner.cpp:260`｜待解决｜当前版本

- 页面锚点：`xllm/core/runtime/mlu_graph_planner.cpp:260`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543244)

**1. 正确性 — Grouped layout no longer checks cache slots for graph_requires_cache_slots**
位置：`xllm/core/runtime/mlu_graph_planner.cpp:260-262`

get_input_layout now uses config.capabilities.graph_requires_cache_slots inside the grouped branch, but the original code passed cache_slots_required from the caller. The new call site path is consistent, but the removed early check in supports_grouped_graph dropped the `is_dflash2_query` / chunked-prefill guard; the decode-only filter is now implicit. Verify DFlash2 chunked prefill grouped inputs are still rejected when not decode.

建议Re-add an explicit batch_forward_type check (decode, or DFlash2 query, or spec-verify chunked prefill) in supports_grouped_graph, or assert the equivalence in a test.

页面在锚点处显示的差异摘录

```diff
-         params.num_accepted_tokens.numel() != layout.num_reqs)))) {
-    return std::nullopt;
-  }
   if (!grouped) {
```

## R10 — 邓英旭（dengyingxu1）｜2026/11/30 18:02:15｜`mlu_graph_planner.cpp:175`｜待解决｜当前版本

- 页面锚点：`xllm/core/runtime/mlu_graph_planner.cpp:175`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543245)

**2. 正确性 — decode_flags size check removed from ordinary graph support**
位置：`xllm/core/runtime/mlu_graph_planner.cpp:175-178`

The condition previously required dp_is_decode.size() == token_nums.size() for dp_size>1. That check is now gone, so a malformed dp_is_decode vector shorter than dp_global_token_nums will pass and later be indexed out of bounds in the decode-flag loop.

建议Restore `decode_flags.size() != token_nums.size()` in the dp_size>1 guard.

页面在锚点处显示的差异摘录

```diff
   const auto& token_nums = params.parallel.dp_global_token_nums;
   const auto& decode_flags = params.parallel.dp_is_decode;
   if (options.dp_size() > 1 &&
```

## R11 — 邓英旭（dengyingxu1）｜2026/11/30 18:02:15｜`decode_graph_warmup_plan.cpp:139`｜待解决｜当前版本

- 页面锚点：`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:139`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1057#discussion_r3543246)

**3. 正确性 — Sequence-count-from-tokens conversion may skip valid warmup sizes**
位置：`xllm/core/scheduler/profile/decode_graph_warmup_plan.cpp:139`

In get_padded_token_warmup_batches the loop sets requests = last_requests + 1 where last_requests is clamped by max_local_requests but last_bucket is the unclamped bucket; when the clamped value is used for the partial-DP tail check, last_bucket may differ from the bucket of max_local_requests+1, causing either a duplicate or a missing final warmup entry for capacity % dp_size != 0.

建议Compute the tail comparison from the same clamped bucket used for the last emitted entry, and add a unit test with capacity not divisible by dp_size.

页面在锚点处显示的差异摘录

```diff
-  // plan does not depend on a device build macro. A backend must not opt in
-  // until its graph keying and MTP replay behavior are covered by tests.
-  if (!Platform::supports_mtp_decode_graph_warmup()) {
+  if (dp_size <= 0 || max_global_batch_size < dp_size) {
```
