# xLLM MR #1152 — Review 意见

- 来源：[MR #1152](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1152) · `feat: support qwen4 request state and mtp graph replay on mlu.`
- 分支：`feat/qwen3.8-flash-next-framework` → `main`，5 个提交，30 个变更文件。当前 head 为 `c0f1529ab02c5a69e43b1a9e1d2bf399398e79f5`，3 条行级意见均锚定该版本。
- 页面状态：Open / Reviewing，合并需 2 人批准，3 项状态检查已通过。
- 提取时间：2026-12-08 09:38（UTC+08:00）。未按评审者或解决状态筛选。
- 收录范围：4 条根评论（1 条独立自动评审小结、3 条待解决的行级意见），0 条回复。另附 MR 作者说明。Conversation 标签显示 3，时间线第 2 页为空。

## 行动索引（导出者对冯艳评审建议的摘要）

| 评论 | 位置 | 评审建议 |
| --- | --- | --- |
| R01 | `kv_cache.cpp:337` | 移除仅在测试中调用的槽位重置接口，改由测试直接构造脏槽位。 |
| R02 | `model_args.h:220` | 移除 4 个尚无消费者的配置属性，待对应实现合入时再添加。 |
| R03 | `model_registry.h:61` | 移除尚无注册方的 `QWEN4` 枚举值及对应的图回放分支。 |

## 作者说明 — ext.luolei15｜2026/12/07 21:33:17｜MR 描述

为 Qwen3.8 Flash Next（代码中的 qwen4_exp）补齐 MLU 推理所需的框架支持，使 PLE 请求状态能够随 KV Cache 分配和传输，并支持多 Token 预测（MTP）的验证与图回放。

### 主要改动

- PLE 请求状态：统一描述每层的 token 历史、卷积状态和有效长度。缓存估算与实际分配使用同一份规格，并计入推测解码所需的检查点。请求槽位复用时可单独重置，Prefill/Decode 分离部署时可随 KV Cache 传输。
- MTP 与 MLU 图回放：为 qwen4_exp 接入展开式验证，按 hc_mult × hidden_size 计算 MTP 隐藏状态宽度。图回放支持独立的状态读写索引，并在批次缩小时清理填充区域。
- 预热与性能测量：对启用 PLE 的模型，在待测请求上实际执行前缀 prefill，生成后续解码所需的历史状态。每个批次规格的解码图由首个真实解码请求捕获。
- 多模态适配：Qwen VL 封装向语言模型转发请求状态初始化和图元数据；Qwen4 视频预处理按模型配置进行采样和缩放，缺失帧率时按 24 FPS 处理。同时修复 Qwen2-VL 序列长度向量与视觉层引用参数不匹配导致的 MLU 编译错误。

### 验证结果

- `python setup.py build --device mlu` 编译通过。
- 分支新增的 18 项 CTest 全部通过，覆盖状态容量与槽位复用、跨 rank 传输规划、MTP 图回放、预热和视频预处理。
- Qwen2 视觉注意力的前向计算与 SmoothQuant 回归测试均通过，共 2 项。

## 独立自动评审小结 — 邓英旭（dengyingxu1）｜2026/12/07 21:51:59｜MR 级评论，无解决状态

### 审记 v2 · 本次未发现问题

```text
┌────────────────────────────────────────────────────────────────┐
│ !1152 · feat: support qwen4 request state and mtp graph repla… │
│ head c0f1529ab0 · 12-07 21:51 · 30 文件 +1094 / −41            │
│                                                                │
│ 正确性  分片正确性（大diff）  候选 0 → 确认 0                  │
│ 规范    仓库规范 + 坏味道     候选 1 → 确认 0                  │
│ 意图    描述与提交对齐        候选 0 → 确认 0                  │
└────────────────────────────────────────────────────────────────┘
```

经独立源码复核，未在本次改动范围内发现需要修改的实质问题。

**审记说明**

▸ 范围：`184f2913` → `c0f1529a`（仅静态阅读改动及上下文，未编译、未运行测试；存量问题不在此列）

▸ 复核：所有候选意见均经 diff 锚定与独立源码核验两道闸门（过滤 1 条未通过核验的候选意见，明细见本地报告）

▸ 依据：仓库规范取自 base 提交（`SKILL.md` / `custom-code-style.md` / `AGENTS.md`）；clang-format 等工具检查不在此列

▸ 正确性路：本次 diff 较大，已自动按分片并行探测核心代码并完成独立核验

xLLM 三路审记 v2 · Haiku 5.5 · 第 1 轮 · 独立源码核验 · 只对本次改动负责

## R01 — 冯艳（fengyan.119）｜2026/12/07 22:43:18｜`kv_cache.cpp:337`｜待解决

位置：`xllm/core/framework/kv_cache/kv_cache.cpp:337`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1152#discussion_r3555893)

【🔵 minor】【🧹 dead-code】

### KVCache::reset_request_state_slot 只有测试调用方

**🔎 问题**

> 全仓检索显示 reset_request_state_slot 仅被 tests/core/framework/kv_cache/kv_cache_test.cpp:1859 调用，声明 (kv_cache.h:74) 与定义 (kv_cache.cpp:337) 均为本 MR 新增；slot 回收、请求结束等生产路径均未调用。该只被测试使用的公开接口会误导读者以为 slot 复用的状态重置已接入框架生命周期。

**🔧 修改建议**

删除 kv_cache.h 中的声明与 kv_cache.cpp 中的定义，并改写测试直接对 get_request_state 返回的张量执行 fill_ 构造脏 slot 场景；待真实 slot 复用路径接入时再随生产消费者添加该接口。

**🔬 复现步骤**

未执行（静态结论）：对 head 全仓字面搜索 reset_request_state_slot，仅三处命中（声明、定义、一处测试调用）。

差异摘录

```diff
+void KVCache::reset_request_state_slot(int64_t slot) const {
+  if (request_states_.empty()) {
+    return;
+  }
+  CHECK_GE(slot, 0);
+  CHECK_LT(slot, request_state_slots());
+  for (const auto& [role, state] : request_states_) {
+    state.tensor.select(0, slot).fill_(state.initial_value);
+  }
+}
```

## R02 — 冯艳（fengyan.119）｜2026/12/07 22:43:18｜`model_args.h:220`｜待解决

位置：`xllm/core/framework/model/model_args.h:220`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1152#discussion_r3555894)

【🔵 minor】【🧹 dead-code】

### 新增的 heads_per_ngram/split_ngram_parts/qsa_head_dim/linear_output_gate 没有任何消费者

**🔎 问题**

> model_args.h:220/221/223/224 新增四个 PROPERTY，全仓字面检索各仅命中声明行：无 args loader、层实现、KV 估算、内核、测试或 Python 模型读取；反射层只是暴露机制且仓内同样无 Python 消费者。它们以默认值进入 ModelArgs 公共配置面却完全未被使用。

**🔧 修改建议**

删除这四个 PROPERTY 声明，待对应的 QSA / gated-residual 实现合入时与其消费者一起添加。

**🔬 复现步骤**

未执行（静态结论）：对 head 全仓搜索四个符号，均仅 model_args.h 声明一处命中。

差异摘录

```diff
+  PROPERTY(int64_t, heads_per_ngram) = 8;
+  PROPERTY(int64_t, split_ngram_parts) = 128;
+  PROPERTY(int64_t, ple_conv_kernel_size) = 4;
+  PROPERTY(int64_t, qsa_head_dim) = 0;
+  PROPERTY(std::string, linear_output_gate) = "silu";
```

## R03 — 冯艳（fengyan.119）｜2026/12/07 22:43:18｜`model_registry.h:61`｜待解决

位置：`xllm/models/model_registry.h:61`。[源讨论](http://xingyun.jd.com/codingRoot/xLLM_AI/xllm/merges/1152#discussion_r3555895)

【🔵 minor】【🧹 dead-code】

### MtpReplayFamily::QWEN4 没有任何注册方赋值，对应 canonical_model 分支不可达

**🔎 问题**

> model_registry.h:61 新增枚举 QWEN4，mlu_graph_executor_impl.cpp:933 相应新增比较分支，但全仓 register_mtp_capabilities 调用点均只设置 GLM5/QWEN35，仓内也不存在 qwen4 MTP 模型实现或测试设置该 family；未注册名经 get_mtp_capabilities 返回默认 NONE，分支在当前代码下永远无法进入。

**🔧 修改建议**

本 MR 内无 qwen4 MTP 注册落点：删除 QWEN4 枚举值与 executor 中的对应分支；待 qwen4 MTP 能力注册落地时随注册代码一并添加 replay_family = QWEN4。

**🔬 复现步骤**

未执行（静态结论）：对 head 全仓搜索 QWEN4、replay_family、register_mtp_capabilities 调用点，均无 QWEN4 赋值方。

差异摘录

```diff
+  QWEN4,
```
