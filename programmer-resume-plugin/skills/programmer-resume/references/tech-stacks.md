# 技术栈参考 / Tech Stacks Reference

每种技术栈包含: 核心技术关键词、工具链、STAR描述模板、适合的年限段、面试重点。

---

## 1. Java 生态

### 核心技术
- **语言基础**: Java 8/11/17/21, JVM 内存模型, GC 算法与调优, 并发编程 (JUC, AQS, 线程池)
- **框架**: Spring Boot, Spring MVC, Spring Cloud (Gateway/Config/Nacos/Sentinel), MyBatis/MyBatis-Plus, JPA/Hibernate
- **中间件**: Kafka/RocketMQ, Redis (集群/哨兵/分布式锁), Elasticsearch, Zookeeper, Nginx
- **数据库**: MySQL (索引优化/分库分表/主从), TiDB, PostgreSQL, MyCat/ShardingSphere
- **架构**: 微服务, DDD, 高并发/高可用设计, 分布式事务 (Seata)

### 工具链
- Maven/Gradle, Git, Jenkins/GitLab CI, SonarQube
- Docker, Kubernetes, Prometheus + Grafana, ELK
- Arthas, JProfiler, JMH

### STAR 描述模板
- "设计并实现 {模块名}，支撑日均 {X} 万 QPS，P99 延迟控制在 {Y}ms 以内"
- "主导 {系统名} 从单体到微服务的拆分，将发布频率从 月级 提升至 周级"
- "通过 SQL 优化和缓存策略将 {接口/页面} 响应时间从 {A}ms 降至 {B}ms"
- "搭建统一网关层，承载全站 {N}% 流量，实现了限流/降级/鉴权能力"
- "排查并解决 {OOM/死锁/慢查询} 问题，编写 JVM 调优手册推广至团队"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | Java基础、Spring Boot、MySQL、Redis基础、Git |
| 3-5年 | 微服务、高并发、JVM调优、分布式锁、MQ、分库分表 |
| 6-10年 | 架构设计、DDD、全链路压测、多活架构、降本增效 |
| 10年+ | 技术战略、平台化、开源贡献、团队建设 |

### 面试重点提醒
- 集合类源码 (HashMap, ConcurrentHashMap)
- JVM 内存/GC 深度理解
- MySQL 索引 + 事务隔离级别
- Redis 数据结构 + 缓存策略

---

## 2. Python 生态 (纯后端/数据方向)

> 适用于: Python 后端开发、数据平台、爬虫/自动化、运维工具。不包含 AI/ML 相关内容 — AI 方向见 [Python + AI 应用开发](#3-python--ai-应用开发)。

### 核心技术
- **语言基础**: Python 3.x, asyncio, GIL 理解, 装饰器/生成器/元类, 类型注解, 内存管理
- **Web 框架**: Django/DRF, FastAPI, Flask, Tornado, Sanic
- **数据处理**: Pandas, NumPy, Polars, PySpark
- **爬虫/自动化**: Scrapy, Playwright/Selenium, 反爬对抗, Celery + Redis/RabbitMQ, Airflow, Prefect
- **测试**: pytest, unittest, mock, coverage, hypothesis
- **数据库**: PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, ClickHouse

### 工具链
- Poetry/PDM/uv, Ruff/mypy/black, pre-commit
- Docker, K8s, GitHub Actions/GitLab CI
- Sentry, Prometheus + Grafana, ELK
- Gunicorn/uWSGI, Nginx, Traefik

### STAR 描述模板
- "使用 FastAPI 重构 {服务名}，QPS 提升 {X}%，内存占用降低 {Y}%，P99 延迟从 {A}ms 降至 {B}ms"
- "开发 {爬虫/ETL} 系统，日均处理 {X} 条数据，数据准确率 > {Y}%，反爬对抗持续迭代"
- "设计并实现 {API 网关/数据平台}，服务 {N} 个业务线，日均调用量 {M}，可用性 {S}%"
- "将 {系统名} 从同步改为异步架构，并发能力提升 {X} 倍，资源占用降低 {Y}%"
- "搭建 {自动化测试/CI/CD} 流程，将回归测试时间从 {A} 小时缩短至 {B} 分钟"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | Python基础、Django/Flask、SQL、Git、Linux基础、RESTful API |
| 3-5年 | FastAPI、异步编程、数据库优化、Docker、CI/CD、系统设计 |
| 6-10年 | 系统架构、数据处理Pipeline、性能优化、分布式系统、技术选型 |
| 10年+ | 技术战略、数据平台架构、高可用架构、团队建设 |

### 面试重点提醒
- Python 内存管理 / GIL 深度理解
- 异步编程 (asyncio, async/await, 事件循环)
- 数据库优化实战 (索引策略、查询优化、连接池)
- Web 框架原理 (中间件、依赖注入、请求生命周期)
- 分布式系统基础 (CAP、一致性、消息队列)

---

## 3. Python + AI 应用开发

> 适用于: 基于 Python 生态的 LLM 应用、RAG 系统、AI Agent、智能客服、AI SaaS 产品。

### 核心技术
- **LLM 框架**: LangChain, LlamaIndex, Semantic Kernel, Dify, Coze, DSPy
- **RAG**: 向量数据库 (Milvus/Pinecone/Weaviate/Qdrant/Chroma), Embedding (text-embedding-3, BGE, Jina), 分块策略 (Semantic/Recursive), 重排序 (Cohere/ColBERT/bge-reranker)
- **Agent**: ReAct, Function Calling/Tool Use, Multi-Agent (AutoGen/CrewAI/Agno), 记忆管理 (短期/长期/摘要)
- **Prompt Engineering**: Chain-of-Thought, Few-shot, System Prompt 设计与版本管理, A/B 测试
- **推理服务**: FastAPI + vLLM/Ollama/TGI, 流式输出 SSE/WebSocket, Token 计量与计费, 模型网关
- **评估与监控**: RAGAS, LangSmith, DeepEval, Langfuse, Helicone, Braintrust

### 工具链
- Python 3.10+, Poetry/uv, pytest, pre-commit
- Docker, Docker Compose, K8s, GPU 调度
- Monitoring: Langfuse, Helicone, Prometheus

### STAR 描述模板
- "构建基于 RAG 的 {客服/知识库/搜索} 系统，问答准确率 {X}%，日均处理 {Y} 次查询，幻觉率降低 {Z}%"
- "设计 Multi-Agent 框架解决 {场景}，任务完成率较单 Agent 提升 {X}%，工具调用成功率 {Y}%"
- "搭建 LLM 推理服务 (vLLM/TGI)，支持 {N} 个模型并行部署，GPU 利用率从 {A}% 提升至 {B}%"
- "开发 AI ChatBot 产品，服务 {N} 家企业客户，月活 {X} 万，Token 成本优化 {Z}%"
- "建立 Prompt 迭代和评测体系，将 {任务} 的完成率从 {A}% 提升至 {B}%"
- "设计混合检索策略 (BM25 + Dense + Rerank)，召回率提升 {X}%，MRR 提升 {Y}%"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | Python、LLM API 调用、Prompt工程、简单 RAG、向量数据库基础 |
| 3-5年 | Agent 设计、RAG 全链路优化、推理部署、产品化落地 |
| 6-10年 | AI 平台架构、多模态、垂直行业 AI 解决方案、成本优化体系 |

### 面试重点提醒
- RAG 完整链路 (chunking → embedding → retrieval → rerank → generation)
- Agent 的 Tool Use 机制与安全边界
- Transformer 核心原理 (Attention, Position Encoding)
- 幻觉缓解策略 (Grounding, RAG, Guardrails)
- LLM 推理优化 (KV Cache, Continuous Batching, Quantization)

---

## 4. Java + AI 应用开发

> 适用于: 基于 Java/Spring 生态的 AI 应用、企业级 AI 中台、智能业务系统集成。

### 核心技术
- **AI 框架**: Spring AI, LangChain4j, Semantic Kernel (Java), Quarkus + AI
- **LLM 接入**: OpenAI/Azure/通义千问/文心 等 API 集成, Ollama 本地部署
- **RAG**: Spring AI + PGVector/Elasticsearch/Redis Stack, ETL Pipeline (Spring Batch)
- **Agent**: Spring AI Function Calling, LangChain4j Agent, Multi-Agent 编排
- **向量数据库**: Milvus, Pgvector, Elasticsearch, Redis Stack, Weaviate
- **推理服务**: 模型网关 (Spring Cloud Gateway), 流式输出 SSE (WebFlux), Token 计费
- **企业集成**: Spring Boot + AI, 微服务 AI 中台, AI 服务治理 (限流/降级/鉴权)

### 工具链
- Java 17/21, Spring Boot 3.x, Spring Cloud, Maven/Gradle
- Docker, K8s, GitHub Actions/Jenkins
- Prometheus + Grafana, ELK

### STAR 描述模板
- "基于 Spring AI + LangChain4j 构建企业 RAG 知识库，覆盖 {N} 个业务线，问答准确率 {X}%，日均调用 {Y} 万次"
- "设计 AI 服务网关，实现多模型路由、Token 计费和流式输出代理，支撑 {M} 个业务方接入"
- "将传统搜索升级为 AI 语义搜索，基于 Elasticsearch + Embedding，召回率提升 {X}%，用户满意度提升 {Y}%"
- "开发智能客服系统，使用 Function Calling 对接 {CRM/工单/订单} 系统，问题自助解决率 {Z}%"
- "搭建 Agent 编排平台，通过流程化编排实现 {场景} 自动化，人工介入率降低 {Y}%"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | Java基础、Spring Boot、LLM API调用、简单RAG |
| 3-5年 | Spring AI/LangChain4j、RAG全链路、Agent设计、AI网关 |
| 6-10年 | AI中台架构、多模型治理、垂直行业AI方案、平台化 |

### 面试重点提醒
- Spring AI 与 LangChain4j 的架构对比
- 企业级 AI 应用的安全与治理 (Prompt注入防御、数据隔离)
- RAG 在 Java 生态的落地选型 (PGVector vs Elasticsearch vs Milvus)
- 高并发下的 LLM 调用策略 (队列、缓存、降级)
- WebFlux/Reactor 在流式输出中的应用

---

## 5. C++ 生态

### 核心技术
- **语言基础**: C++11/14/17/20/23, 智能指针, 移动语义, RAII, 模板元编程, SFINAE/Concepts
- **标准库**: STL 源码级理解, Boost
- **方向一 - 后端/基础设施**: Linux 系统编程, epoll/io_uring, 多线程/协程, gRPC, Protobuf
- **方向二 - 游戏开发**: Unreal Engine, Cocos2d-x, 图形学 (OpenGL/Vulkan/DirectX), 物理引擎
- **方向三 - 量化/金融**: 低延迟系统设计, SIMD, Lock-free 数据结构, FPGA 联合开发
- **方向四 - 客户端**: Qt, wxWidgets, CEF/Electron 内嵌

### 工具链
- CMake/Bazel/xmake, GDB/LLDB, Valgrind/sanitizers
- perf/火焰图, VTune

### STAR 描述模板
- "设计无锁 {数据结构/队列}，将 {场景} 下的延迟从 {A}μs 降至 {B}μs"
- "对 {渲染管线/网络层} 进行重构，帧率提升 {X}%，内存占用降低 {Y}MB"
- "实现 {协议解析/编解码器}，处理 {X}Gbps 实时数据流"
- "移植 {系统/引擎} 到 {ARM/RISC-V/嵌入式平台}，保持核心性能不降低"
- "排查和修复 {内存泄漏/竞态条件/未定义行为}，覆盖率提升至 {X}%"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | C++基础、STL、数据结构算法、Linux基础、多线程基础 |
| 3-5年 | 现代C++(14/17)、设计模式、性能优化、系统编程 |
| 6-10年 | 架构设计、领域专精(游戏/量化/基础设施)、团队指导 |
| 10年+ | 跨领域架构、开源项目Commit权限、行业标准/提案 |

### 面试重点提醒
- 虚函数表/多重继承/对象模型
- 移动语义与完美转发
- 多线程同步 (mutex, condition_variable, atomic)
- 内存模型 (memory order)

---

## 6. 嵌入式

### 核心技术
- **MCU/DSP**: STM32, ESP32, TI C2000/C6000, ARM Cortex-M, RISC-V MCU
- **Linux 嵌入式**: Yocto/Buildroot, 内核裁剪, 设备树, 字符/块/网络驱动
- **RTOS**: FreeRTOS, RT-Thread, Zephyr, μC/OS
- **通信协议**: I2C/SPI/UART/CAN/Ethernet/USB, BLE/WiFi/Zigbee/LoRa/NB-IoT
- **硬件**: 原理图阅读, 示波器/逻辑分析仪, PCB Layout 基础认知

### 工具链
- Keil/IAR/STM32CubeIDE, GCC交叉编译, OpenOCD/J-Link
- Git, CI/CD for embedded

### STAR 描述模板
- "基于 {MCU型号} 开发 {产品名} 固件，实现 {功能}，功耗控制在 {X}μA (待机)"
- "移植 {RTOS名} 到 {硬件平台}，管理 {N} 个任务，系统稳定性 7×24h 无故障"
- "开发 {通信协议} 驱动，解决 {兼容性/速率/干扰} 问题，数据传输成功率 > {Y}%"
- "优化 Bootloader 和 OTA 方案，固件升级成功率从 {A}% 提升至 {B}%"
- "主导 {产品} 通过 EMC/安规认证，整改项从 {N} 降至 0"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | C语言、MCU裸机编程、外设驱动、原理图阅读 |
| 3-5年 | RTOS、Linux驱动、通信协议栈、低功耗设计 |
| 6-10年 | 系统架构、量产经验、认证合规、团队带领 |
| 10年+ | 技术总监/CTO、产品定义、行业标准参与 |

### 面试重点提醒
- 中断/定时器/DMA 深度理解
- 内存管理 (栈溢出、内存池、碎片)
- 常见总线协议时序 (I2C：可能考察时钟拉伸)
- 实时性保障 (优先级反转及解决方案)

---

## 7. C# 生态

### 核心技术
- **语言基础**: C# 7/8/9/10/11/12, .NET Core/.NET 5-8, ASP.NET Core, LINQ, async/await
- **后端**: ASP.NET Core Web API, Minimal API, gRPC, SignalR
- **桌面**: WPF/WinForms, MAUI/Avalonia, WinUI
- **游戏**: Unity, Godot (C# binding)
- **数据库**: SQL Server, PostgreSQL, Entity Framework Core / Dapper

### 工具链
- Visual Studio/Rider, NuGet, MSBuild
- Azure DevOps/GitHub Actions

### STAR 描述模板
- "使用 ASP.NET Core 重构 {系统名}，吞吐量提升 {X}%，内存占用降低 {Y}%"
- "开发 {WPF/WinUI} 桌面应用，服务 {N} 家企业客户"
- "基于 Unity 开发 {游戏/VR应用}，{平台} 下载量 {X} 万"
- "设计并实现 {ERP/WMS/业务系统} 核心模块，支撑 {Y} 人并发使用"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | C#基础、.NET、ASP.NET Core、EF Core、SQL |
| 3-5年 | 微服务、高性能优化、跨平台、CI/CD |
| 6-10年 | 架构设计、SaaS 化、安全合规、团队指导 |

### 面试重点提醒
- async/await 内部实现 (状态机)
- LINQ 延迟执行
- .NET GC 代际回收 (与 Java GC 对比)
- ASP.NET Core 中间件管道

---

## 8. 大模型训练

### 核心技术
- **深度学习框架**: PyTorch, DeepSpeed, Megatron-LM, FSDP, JAX
- **训练范式**: 预训练 (Pre-training), SFT (Supervised Fine-Tuning), RLHF/DPO/PPO, LoRA/QLoRA
- **分布式**: 数据并行/模型并行/流水线并行/序列并行, ZeRO-1/2/3, NCCL
- **数据处理**: 数据清洗/去重, 质量过滤, 合成数据 (Evol-Instruct/Self-Instruct), 数据混合
- **模型架构**: Transformer (GPT/Llama/Qwen/DeepSeek), MoE, 长上下文扩展 (RoPE/PI/NTK)
- **推理部署**: vLLM, TensorRT-LLM, llama.cpp, 量化 (GPTQ/AWQ/GGUF)

### 工具链
- Slurm/Kubernetes, Wandb/MLflow, NCCL/NVLink

### STAR 描述模板
- "参与 {模型名} 的 {规模}B 参数预训练，负责 {数据处理/训练稳定性/评估}，训练吞吐达到 {X} TFLOPs/GPU"
- "设计数据清洗 Pipeline，从 {Y}TB 原始数据中筛选 {Z}TB 高质量数据，将下游任务均分提升 {N} 个百分点"
- "基于 {基座模型} 进行 SFT，在 {Benchmark} 上提升 {X} 分"
- "实现 {DPO/LoRA} 训练方案，将训练成本降低 {Y}%，保持效果不低于 {SFT基线}"
- "部署 {模型名} 推理服务，优化 latency 从 {A}ms 到 {B}ms，throughput 提升 {C}×"

### 年限分组建议
| 级别 | 预期关键词 |
|------|-----------|
| 0-2年 | PyTorch、Transformer原理、SFT/LoRA、数据处理基础 |
| 3-5年 | 分布式训练、RLHF/DPO、大规模数据处理、模型评估 |
| 6-10年 | 预训练全流程、MoE架构、训练基础设施、团队领导 |

### 面试重点提醒
- Attention 公式与 KV Cache 推导
- ZeRO 三阶段区别
- RLHF vs DPO 的优劣
- 常见的训练不稳定原因及解决 (Loss Spike/Gradient Norm等)
- 学习率调度策略 (Cosine/Warmup/Constant)

---

## 9. 前端 (选配/混合方向)

### 核心技术
- **语言**: TypeScript, ES6+, HTML5/CSS3
- **框架**: React (Next.js, Remix), Vue (Nuxt), Svelte, Angular
- **状态管理**: Zustand/Pinia/Redux, React Query/SWR
- **构建**: Vite, Webpack, Turbopack, esbuild
- **跨端**: React Native, Flutter, 小程序 (微信/支付宝/抖音), Electron/Tauri

### STAR 描述模板
- "主导 {App/Web} 前端架构升级至 {技术方案}，首屏加载时间从 {A}s 降至 {B}s"
- "搭建组件库，覆盖 {N} 个业务模块，开发效率提升 {Y}%"
- "实现 {复杂交互/可视化} 功能，服务 {Z} 万 DAU"

---

## 技术栈交叉匹配

| 主要方向 | 推荐搭配 | 适用场景 |
|---------|---------|---------|
| Java (纯后端) | Spring Boot, K8s, Kafka, Redis, MySQL | 互联网后端、金融、企业系统 |
| Python (纯后端/数据) | FastAPI, Django, Docker, Airflow | 数据平台、爬虫、自动化运维 |
| Python + AI 应用 | LangChain, LlamaIndex, VectorDB, vLLM | LLM产品、RAG系统、AI Agent |
| Java + AI 应用 | Spring AI, LangChain4j, PGVector, WebFlux | 企业AI中台、智能业务系统 |
| C++ | Protobuf, Linux, gRPC, CMake | 基础设施、量化、游戏引擎 |
| 嵌入式 | C, RTOS, Linux Kernel, ARM | IoT、汽车电子、工控 |
| C# | .NET Core, Azure, SQL Server, Unity | 企业软件、ERP、游戏 |
| 大模型训练 | PyTorch, DeepSpeed, Slurm, NCCL | AI Lab、云厂商、基座模型 |
| 前端 | React/Vue, TypeScript, Vite, 小程序 | Web/移动端/跨平台

---

## JD 关键词反查 (帮助用户优化简历针对特定岗位)

当用户提供目标 JD 关键词时，检查以下技术词覆盖:

| JD 常见词 | 对应要写进简历的技术 |
|----------|-------------------|
| 高并发/高可用 | 分布式锁、限流降级、多级缓存、主从/多活 |
| 性能优化 | JVM调优/Profiling、慢SQL优化、缓存策略、CDN |
| 架构/微服务 | Spring Cloud/K8s、DDD、事件驱动、CQRS |
| 大数据 | Spark/Flink/Hadoop、数据仓库、实时计算 |
| AI 落地 (Python) | LangChain/LlamaIndex、RAG/Agent、向量数据库、推理优化 |
| AI 落地 (Java) | Spring AI/LangChain4j、AI网关、PGVector、模型治理 |
| DevOps | CI/CD、容器化、监控告警、IaC |
| 团队管理 | 招聘标准、梯队搭建、技术评审、OKR管理 |
| 0→1 | 技术选型、MVP快速验证、技术债管理 |
