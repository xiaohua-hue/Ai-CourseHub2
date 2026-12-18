# AI-CourseHub

> 智能软件专业课程智能学习平台

四门递进课程 + AI 知识地图 + AI 教学能力中台。当前处于**第一阶段：能学习**。

## 项目定位

**核心闭环**：学知识 → 看可视化 → 问AI → 做实验 → 做练习 → AI诊断 → 个性化推荐 → 项目实践

**四门课程**（递进关系，不是四个独立网站）：

人工智能通识课 → 机器学习 → 神经网络与深度学习 → 大模型技术与应用

**最终形态 1+4+6**：1 个平台 + 4 个课程中心 + 6 个 AI 核心引擎（知识/RAG、认知/知识图谱、教学/Teaching Agent、实验/AI Lab、推荐/Adaptive Learning、交互/Digital Human）。

## 技术栈

| 层 | 选型 |
|---|---|
| 前端 | Vue 3 + Vite + TypeScript + Pinia + Element Plus + ECharts |
| 后端 | Python 3.12 + FastAPI + SQLAlchemy 2 + SQLite + JWT |
| 部署 | Docker Compose（nginx + uvicorn） |
| CI | GitHub Actions |

## git 规范

- 分支：main（可演示）/ dev（集成）/ feature/姓名-功能
- 禁止直接推 main，PR 至少一人 review
- 提交信息：feat: ... / fix: ... / docs: ...
- study.db 不进 Git，每人本地用 seed.py 重建
