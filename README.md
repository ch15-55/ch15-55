# ch15-55 · Go 后端

西安电子科技大学 · 软件工程 · 2028 届

我最近在做两个 Go 项目。[**AgentBox**](https://github.com/ch15-55/AgentBox) 让 Agent 分多轮执行 Python 代码，[**RouteCache**](https://github.com/yang0w0/ict-industry-education-innovation/tree/publish/routecache-gateway-v3.0.0) 让大模型少算重复请求。

![AgentBox 会话创建 P50 降低 96.95%，RouteCache 首字延迟 P99 降低 68.03%，两组独立测试](latency.svg)

### [AgentBox](https://github.com/ch15-55/AgentBox)　有状态的 Python 执行沙箱

第一轮执行 `x = 100`，下一轮直接运行 `print(x + 50)`，就能收到 `150`。每个会话独占一个 Docker 容器。同一会话同时收到两段代码时，按提交顺序执行，避免互相改写解释器状态。

我把解释器启动和握手移到请求到达之前。本地单并发下，冷启动和预热各测 300 次，**创建会话的 P50 从 218.37 ms 降至 6.66 ms**。算上第一段代码的执行时间，P50 从 228.27 ms 降至 20.32 ms。

[容器分配](https://github.com/ch15-55/AgentBox/blob/main/pool.go#L155) · [排队与取消](https://github.com/ch15-55/AgentBox/blob/main/execution.go#L120) · [压测报告](https://github.com/ch15-55/AgentBox/blob/main/benchmarks/reports/review.md) · [2,400 轮稳定性测试](https://github.com/ch15-55/AgentBox/blob/main/benchmarks/reports/stability.md)

### [RouteCache Gateway](https://github.com/yang0w0/ict-industry-education-innovation/tree/publish/routecache-gateway-v3.0.0)　大模型推理网关

“保留 7 天”和“保留一周”可以是同一个条件，换成“保留 8 天”就不能照搬答案了。我们先检索候选答案，再核对事实和语义。需要重新推理时，网关结合 KV 缓存前缀和排队情况选择实例。

团队用五张 GPU、27B 模型和 32K 上下文做了同义改写测试。每秒 11 个请求，重复比例 50%，直连和网关各 6,600 条。**首字延迟 P99 降低 68.03%**。只看两边都实际执行推理的 4,062 对请求，平均每个输出 token 的耗时从 104.18 ms 降至 44.75 ms。

[语义缓存](https://github.com/yang0w0/ict-industry-education-innovation/tree/publish/routecache-gateway-v3.0.0/internal/cache) · [前缀跟踪](https://github.com/yang0w0/ict-industry-education-innovation/tree/publish/routecache-gateway-v3.0.0/internal/prefix) · [路由策略](https://github.com/yang0w0/ict-industry-education-innovation/tree/publish/routecache-gateway-v3.0.0/internal/routing)
