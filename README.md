# Programmer Resume Generator（程序员简历生成器）

一个 Claude Code 技能插件skill，面向程序员的智能简历生成工具。覆盖 **Java、Python、C++、嵌入式、C#、AI 应用开发、大模型训练、前端、云原生、数据工程** 等多个技术方向。

## 功能特性

| 特性 | 说明 |
|------|------|
| 🎯 **8+ 技术方向** | Java/Python/C++/嵌入式/C#/AI应用/大模型训练/前端/云原生/数据工程 |
| 🎓 **在校/在职分流** | 自动识别状态，在校生写项目经历，在职写工作经历，互不冗余 |
| 📊 **经验分层模板** | 校招→初级(0-2年)→中级(3-5年)→高级(6-10年)→专家(10+年) 五级自动匹配 |
| 📄 **一页铁律** | 所有简历强制控制在一页 A4，通过删减而非缩小字号来控制 |
| 📥 **导入 Word 模板** | 支持读取 .doc/.docx/.md 简历，在原基础上优化修改 |
| 🌐 **中英双语** | 支持纯中文、纯英文、中英双语三种输出 |
| 📏 **STAR 法则** | 每条经历带量化数据（QPS、延迟、召回率、用户量等） |
| 🔑 **JD 关键词反查** | 根据目标 JD 自动检查简历技术词覆盖 |

## 安装

```bash
# 方式一：直接从 GitHub 安装
claude plugins install https://github.com/你的用户名/programmer-resume-plugin

# 方式二：本地安装（开发调试）
# 将本仓库克隆到 ~/.claude/plugins/programmer-resume-plugin/
git clone https://github.com/你的用户名/programmer-resume-plugin.git \
  ~/.claude/plugins/programmer-resume-plugin/
```

## 使用方式

安装后，在 Claude Code 中输入以下任一触发词即可启动：

- `帮我写简历`
- `生成一份程序员简历`
- `create a resume`
- `write a CV`

### 交互流程

1. **第一轮** — 确认在校/在职状态、工作年限、目标岗位、学历
2. **第二轮** — 选择是否导入现有简历模板、填写联系信息、选择技术栈
3. **第三轮** — 填写工作经历（在职）或项目经历（在校）、额外亮点、语言偏好

### 导入现有简历

```
用户：帮我写简历，修改我现有的简历
Claude：请提供简历文件路径
用户：D:\简历\我的简历.docx
Claude：读取模板 → 保留结构 → 让用户补充/修改 → 生成新版本
```

## 支持的技术方向

| 方向 | 核心技术栈 |
|------|-----------|
| **Java 后端** | Spring Boot, Spring Cloud, MyBatis, Kafka, Redis, MySQL, JVM 调优 |
| **Java + AI 应用** | Spring AI, LangChain4j, PGVector, WebFlux SSE, AI 网关 |
| **Python 后端/数据** | Django, FastAPI, Pandas, Scrapy, Celery, Airflow |
| **Python + AI 应用** | LangChain, LlamaIndex, RAG, Agent, vLLM, 向量数据库 |
| **C++** | Modern C++, STL, Boost, Qt, gRPC, Linux 系统编程 |
| **嵌入式** | C, RTOS, ARM, Linux 驱动, 通信协议, 低功耗设计 |
| **C#** | .NET Core, ASP.NET, Unity, WPF, Entity Framework |
| **大模型训练** | PyTorch, DeepSpeed, RLHF/DPO, LoRA, 分布式训练, vLLM |
| **前端** | React, Vue, TypeScript, Next.js, 小程序, Electron |

## 简历结构

```
个人信息 → 教育背景 → 专业技能 → 工作经历/项目经历（二选一） → 其他（可选）
```

- 工作经历和项目经历**严格互斥**，不会同时出现
- "其他"板块在空间不够时自动省略

## 输出格式

每次生成同时输出两个文件：

- `.doc` — Word 可直接打开编辑，排版完整
- `.md` — Markdown 版本，方便版本管理和在线预览

## 文件结构

```
programmer-resume-plugin/
├── .claude-plugin/
│   └── plugin.json
├── README.md
└── skills/
    └── programmer-resume/
        ├── SKILL.md                  # 主技能定义
        └── references/
            ├── tech-stacks.md        # 8 大技术栈详解
            └── templates.md          # 5 级经验模板
```

## 示例

### 在校生简历
> "我是xx大学计算机大三学生，帮我写一份 Java+AI 方向的实习简历"
>
> → 自动选择校招模板，侧重教育背景和项目经历

### 在职简历
> "3 年 Java 后端，最近 1 年转 AI 应用开发，帮我生成简历"
>
> → 自动选择中级模板，侧重工作经历和技术栈演进

### 导入修改
> "帮我优化这份简历：D:\简历\我的简历.docx"
>
> → 读取原文件，保留结构，补充缺失内容，优化排版

## 许可

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request 来扩展技术栈覆盖或改进模板。
