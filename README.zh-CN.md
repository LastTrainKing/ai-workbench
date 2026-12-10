# AI Workbench · 中文主页

> **一句话**：一个本地优先的 Windows AI 工作台——把资料变成可检索的知识，把目标拆成可验证的任务，把任务做成可验收的交付物，并把「你点头/摇头」沉淀成下一次的偏好。

**简体中文**（本页） · [English README](README.md)

<p align="center">
  <img src="docs/banner.svg" alt="AI Workbench" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square" alt="Windows">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-async-009688?style=flat-square" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square" alt="React">
  <img src="https://img.shields.io/badge/tests-pytest%20%2B%20vitest%20%2B%20playwright-22C55E?style=flat-square" alt="Tests">
</p>

---

## 30 秒看懂

| 你想知道 | 答案 |
|---|---|
| 它是什么 | 本地优先的个人 AI Agent 工作台，不是聊天壳，也不是数据看板 |
| 解决什么问题 | 资料很多但找不到答案；读完记不住；知道要做却开不了工；做完不知道 AI 到底干了什么 |
| 核心闭环 | 资料 → 知识 → 规划 → 产出 → 机器验证 → 用户验收 → 偏好沉淀 |
| 数据在哪 | 默认全部在本机：PostgreSQL / Redis / Qdrant 以项目级进程运行，模型可以接本地 Ollama |
| 会不会乱动文件 | 每次运行前快照工作区；工具调用过权限闸门；高风险命令必须确认 |
| 怎么装 | GitHub Release 的 `AI-Workbench-Native-Setup.exe`，或从源码启动 |

---

## 它和普通 AI 助手的区别

**模型决定做什么，代码决定有没有做成。**

一步是否成功，看工具返回的真实结果，不看模型自己的评价。`pytest` 退出码是 1，这一步就是失败，不管模型怎么解释。没有这条规则，Agent 框架很容易退化成「模型夸自己」。

**重试是换策略，不是原地循环。**

每次尝试记录「试过什么」，下一次把失败分析注入提示词；连续两次相同工具 + 相同参数会被拒绝执行；单步花费不能超过整轮预算的三分之一。

**偏好是约束，不是任务。**

`任务目标（硬约束） > 长期偏好（软约束） > 默认行为`。偏好不能改变任务目标；做不到的偏好会被明确报告，而不是悄悄丢掉。

**记忆来自交付验收，不来自聊天。**

用户对真实产物的「接受/拒绝 + 理由」才会沉淀；不确定的变成问题，矛盾的也变成问题；每条记忆都能追溯到它来自哪次交付。

---

## 核心能力

- **知识入库**：Markdown / TXT / PDF 上传，扩展名与 MIME 校验、流式大小限制、内容哈希去重，异步完成解析 → 归一化 → 按标题切块 → 向量化 → 入 Qdrant。
- **有依据的 RAG**：查询改写 → 混合检索 → 词法重排 → 预算内上下文装配 → 生成 → 引用抽取；检索不到就明确说「没有找到」，不凭先验知识编答案。
- **文档分析**：摘要、概念、要点、术语、TODO、7 天学习计划、面试题、Markdown 笔记、闪卡；结果落库/落工作区，不只展示。
- **任务规划**：目标 → 阶段 → 任务 → 子任务，带估时、优先级、依赖和可验证的完成标准。
- **工具型 Agent**：11 个类型化工具上的有界 ReAct 循环；Agent 不直接碰数据库，只能调工具，工具调服务，服务调仓储。
- **自主 Agent**：PLAN → EXECUTE → OBSERVE → VERIFY → FIX → RETRY → DONE；每步先声明「怎么算完成」，再用真实工具结果验收；支持暂停、恢复、取消。
- **权限系统**：四级（observe / workspace / system / full control）× 三模式（assist / supervised / autonomous）；拒绝优先于允许；SSH 密钥、浏览器凭据库、项目 `.env` 等保护路径每次加载都会合并回来，配置文件只能加保护、不能删保护。
- **快照、差异与回滚**：运行前快照工作区，运行后记录落盘状态；回滚时如果文件在运行后被用户改过，会报告冲突，而不是静默覆盖。
- **个人上下文**：画像、记忆、偏好、知识库四类分开存；不确定的内容不写入；每次注入都有记录，能回答「它当时到底知道什么」。
- **文档生成**：`document_write` 生成 docx / xlsx / pptx / pdf / md / csv，`document_read` 读回；生成不等于完成，Agent 必须读回并核对页数、行数、大小。
- **Windows 桌面壳**：安装包自带运行时，关闭窗口由 Job Object 保证后端一起退出，不留后台服务。
- **可审计**：每次 AI 运行记录请求、提示词名称与版本、检索来源、工具调用参数与结果、token、延迟、重试和错误分类。

---

## 技术栈

| 层 | 选型 | 为什么 |
|---|---|---|
| 后端 | Python 3.13 · FastAPI · Pydantic v2 | async-first、类型化、自带 OpenAPI |
| ORM / 迁移 | SQLAlchemy 2.0（async）· asyncpg · Alembic | 查询显式、迁移可追踪 |
| 关系库 | PostgreSQL 16 | JSONB、`SKIP LOCKED`、真实约束 |
| 向量库 | Qdrant 1.12 | payload 过滤做租户隔离、HNSW |
| 缓存 / 锁 | Redis 5 | 搜索缓存、提示词缓存、命名空间、锁 |
| 后台任务 | 自建 DB 队列 | Windows 友好、与业务数据同事务 |
| 前端 | React 18 · TypeScript · Vite · Tailwind | 快、类型化、不像 UI 套件 |
| 服务端状态 | TanStack Query · Zustand | 缓存、轮询、少量本地状态 |
| 测试 | Pytest · Vitest · Playwright | 单元 → 集成 → API → E2E |

刻意没用：LangChain（provider / retriever / agent / tool 四层自己拥有更好推理）、Celery（Windows 适配差，DB 队列够用）、组件库（视觉识别是本项目的一部分）。

---

## 两种运行方式

这两种方式**不是同一个产品**，先选清楚：

### A. Windows 原生桌面版（发布形态）

从 GitHub Release 运行 `AI-Workbench-Native-Setup.exe`。安装包自带 PostgreSQL / Redis / Qdrant 二进制，以项目级进程启动；不注册 Windows 服务，不改系统设置。用户数据在 `%LOCALAPPDATA%\AI Workbench Data`，卸载程序不会删掉你的工作。

从源码运行：

```bat
:: 1. 三个引擎（约 485 MB，故意不入库；每个 clone 只下一次）
powershell -ExecutionPolicy Bypass -File scripts\fetch-runtime.ps1

:: 2. 依赖
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r backend\requirements-dev.txt

:: 3. 启动
.venv\Scripts\python.exe desktop-native\main.py
```

构建安装包（PyInstaller + NSIS，约 20 分钟）：

```bat
.venv\Scripts\python.exe desktop-native\build_native.py
.venv\Scripts\python.exe scripts\build_native_installer.py --build
```

### B. Web 技术栈（旧路径，仍可用）

FastAPI 后端 + `frontend/` Web 客户端，适合开发和调 API，**不是安装包发布的那一个**。

```bat
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r backend\requirements-dev.txt
cd frontend && npm install && cd ..
start.bat
```

打开 <http://127.0.0.1:5173>，演示账号 `demo / demo1234`。

启动器会按真实就绪状态串行等待：PostgreSQL 用 `pg_isready` + `SELECT 1`，Redis 用 `PING`，Qdrant 用 `/healthz`，API 用 `/api/v1/health`，前端用 `GET /`；端口监听不算就绪。失败会写 `.runtime\logs\startup-error.log`，不静默吞掉。

---

## 项目结构

```text
ai-workbench/
├─ backend/
│  └─ app/
│     ├─ api/             HTTP 路由与请求校验
│     ├─ services/        用例与事务边界
│     ├─ repositories/    唯一发 SQL 的层
│     ├─ models/          SQLAlchemy 模型
│     ├─ ai/              providers / prompt registry / RAG / agent / tracing
│     ├─ worker/          PostgreSQL 队列与后台任务
│     └─ infrastructure/  PostgreSQL / Redis / Qdrant / 本地存储
├─ frontend/              React + TypeScript Web 客户端
├─ desktop-native/        Qt 6 / QML 原生客户端与安装包构建
├─ docs/                  架构、权限、Agent、RAG、部署、面试题
├─ scripts/               启动、停止、运行时下载、安装包脚本
├─ tools/                 截图、布局检查、页面加载检查
└─ screenshots/           真机截图（非 mockup）
```

---

## 验证与边界

**已验证**
- 后端 `pytest`、前端 `vitest`、端到端 `playwright`。
- 原生壳 31 项检查、投影 108 条断言、19 页 × 3 种尺寸布局检查、20 页 QML 加载检查。
- 启动就绪探针、关闭窗口后进程树退出、回滚冲突检测。

**边界（如实标注）**
- **Windows only**：安装包、自带运行时和验收运行都是 Windows；没有 macOS / Linux 的发布声明。
- **UI 形态**：当前构建用 WebView2 渲染界面，迁移到原生 Qt 6 / QML 是未完成的发布阻塞项（RF-01，见 `docs/archive/RELEASE-FREEZE-ISSUES.md`）。
- **Docker 路径**：compose 文件已提供并 review，但开发机没有 Docker，未实际执行；其余路径在本机 PostgreSQL 16.4 / Redis 5 / Qdrant 1.12.4 上跑过。
- **截图不是主要证据**：无头环境报告 0 个字体族，截图只作补充；主要证据是投影断言。

---

## 文档索引

| 文档 | 内容 |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | 认知 / 行动 / 交付三层，以及边界为什么在这里 |
| [AGENT.md](AGENT.md) | Agent 循环、恢复、重试如何真正换策略 |
| [DELIVERABLE.md](DELIVERABLE.md) | 交付模型、机器验证与用户验收的区别 |
| [MEMORY.md](MEMORY.md) | 记住什么、什么时候记、为什么记得很少 |
| [WORKSPACE.md](WORKSPACE.md) | Agent 的工作目录与固定布局 |
| [docs/autonomous-agent.md](docs/autonomous-agent.md) | 自主 Agent 的状态、限制与实现 |
| [docs/permissions.md](docs/permissions.md) | 权限模型与默认值 |
| [docs/architecture.md](docs/architecture.md) | 长版架构，以及每个决定背后的 bug |
| [docs/interview.md](docs/interview.md) | 20 个问题与真实实现 |
| [RETRIEVAL.md](RETRIEVAL.md) | 检索层 1.6 ms / 15.5× 的测量口径 |

---

## 许可

以仓库根目录 [`LICENSE`](LICENSE) 为准。第三方运行时（PostgreSQL / Redis / Qdrant）遵循各自许可证；模型服务遵循你选择的 provider 条款。
