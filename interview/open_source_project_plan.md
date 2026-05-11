# 开源项目学习与简历丰富方案（不含微调问答）

## 背景与策略
在时间有限的情况下，最优策略不是从零做新项目，而是：
1. 选成熟开源项目
2. 做有技术含量的二次开发
3. 产出可验证结果（PR、benchmark、文档、demo）
4. 写进简历

关键原则：简历里不写“参与过某项目”，要写“具体改了什么、效果提升多少、证据在哪”。

---

## 下一步项目方向（按优先级）

### 1. LLM 应用平台化（优先级最高）
推荐项目：`langgenius/dify`

目标：补齐工作流编排、插件机制、平台化能力。

可做的二开任务：
- 新增面向运维场景的工具插件（指标/日志检索统一工具）
- 做告警分析工作流模板（输入告警 -> 自动诊断 -> 报告输出）
- 加入评测/回放能力（同输入对比不同 prompt 或模型）

适配原因：你已有 Agent 项目基础，平台化能力是自然进阶。

### 2. 推理服务与性能优化
推荐项目：`vllm-project/vllm`

目标：补齐推理部署与性能工程能力。

可做的二开任务：
- 同模型不同参数基准测试（batch、并发、max tokens）
- 对接 `SuperBizAgent` 推理后端，对比原方案与 vLLM
- 输出复现实验报告（P50/P95 延迟、tokens/s、显存占用）

适配原因：你有 Transformer/nanoGPT/litGPT 基础，这一步把模型理解转化为系统优化能力。

### 3. 观测与评测闭环
推荐项目：`langfuse/langfuse` + `explodinggradients/ragas`

目标：补齐“如何证明 AI 系统有效”的能力。

可做的二开任务：
- 给 SuperBizAgent 接入 trace（检索、工具调用、模型输出）
- 构建最小评测集并跑 RAG 质量指标
- 输出改动前后对比报告

适配原因：能直接补齐“有项目但缺量化指标”的短板。

---

## 当前不建议重投入方向
- 再做功能类似的新 Agent Demo（重复建设，面试增益有限）
- 纯论文复现且无工程落地（对 AI 工程师岗位转化弱）

---

## 8 周执行建议
1. 第 1-3 周：Dify 二开（告警分析工作流 + 插件）
2. 第 4-6 周：vLLM 性能对比实验 + benchmark 报告
3. 第 7-8 周：Langfuse + RAGAS 接入，形成评测闭环报告

每阶段至少输出两类证据：
- 代码证据（仓库/commit/PR）
- 技术证据（一页报告：问题、方案、指标、结论）

---

## 简历结构建议（三段式）
1. `SuperBizAgent`：端到端 Agent/RAG/AIOps 系统设计与落地
2. `vLLM 实战`：推理性能与部署优化能力
3. `Langfuse/RAGAS`：评测与可观测能力

简历写法建议（动作 + 技术 + 结果）：
- 示例：基于 vLLM 重构推理链路，在 xx 并发下将 P95 延迟从 A 降至 B，吞吐提升 C%，测试脚本与报告可复现。

---

## 参考项目链接
- Dify: https://github.com/langgenius/dify
- vLLM: https://github.com/vllm-project/vllm
- Langfuse: https://github.com/langfuse/langfuse
- RAGAS: https://github.com/explodinggradients/ragas
- LangGraph: https://github.com/langchain-ai/langgraph
- RAGFlow: https://github.com/infiniflow/ragflow
