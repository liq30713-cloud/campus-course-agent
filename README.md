# Campus Course Agent · 校园课程智能助手

面向学生课程查询、课程资料问答与学习计划管理的 Web 应用，目前已具备账号和用户管理相关代码，正在向课程业务与 AI 助手功能扩展。

## 当前进度

| 模块 | 状态 | 当前实现 |
| --- | --- | --- |
| 登录与注册 | 已有代码 | 注册、bcrypt 密码处理、JWT 登录、前端 Token 保存与请求携带 |
| 身份与权限 | 已有代码 | 当前用户身份解析、管理员接口校验、前端登录路由守卫 |
| 用户管理 | 已有代码 | 用户列表分页与搜索、创建、编辑、删除 |
| 个人信息 | 已有代码 | 个人资料读取与修改、密码修改 |
| 文件服务 | 已有代码 | 文件上传接口、扩展名和大小限制、静态文件访问 |
| 接口组织 | 已有代码 | API 与 Service 分层、统一响应、异常处理、Vite 开发代理 |
| 课程与课表 | 待开发 | 尚无课程、课表查询及学习计划业务实现 |
| AI Agent | 待开发 | 尚未接入大模型、RAG、FastMCP、ReAct Agent 或 SSE |

## 后续实现目标

- [ ] 建立课程、课表和学习计划数据模型，完成业务接口与页面。
- [ ] 使用 FastMCP 封装课表查询和学习计划保存等工具。
- [ ] 接入大模型与 ReAct Agent，按需调用工具查询实时课程信息。
- [ ] 将课程资料分块、向量化并存入 ChromaDB，实现有资料依据的 RAG 问答。
- [ ] 依据登录身份约束个人课表和学习计划访问，补充跨账号隔离测试。
- [ ] 使用 SSE 展示流式回答，完善错误提示与对话交互。
- [ ] 补充接口与核心流程测试、演示截图和部署说明。

## 当前技术栈

Python · FastAPI · SQLAlchemy · MySQL · Pydantic · JWT · bcrypt · Vue 3 · Element Plus · Axios · Vite

FastMCP、ReAct Agent、ChromaDB 和 SSE 属于后续计划，尚未集成。

## 目录

```text
backend/app/api/        HTTP 接口
backend/app/services/   业务处理
backend/app/models/     数据模型
backend/app/schemas/    请求与响应结构
backend/app/common/     统一响应与异常处理
frontend/src/           页面、API 调用、布局与路由
```

## 初次使用

本仓库不发布原有本地 SQL 数据文件。创建空数据库后，由后端模型创建表，启动前后端后通过注册页面创建学生账号；没有预置管理员账号。管理员功能需在自己的开发数据库中将指定测试用户的 role 设置为 admin 后体验。

前端默认使用相对路径，并通过 Vite 将 `/api` 和 `/uploads` 转发到 `http://127.0.0.1:8000`，本地开发不必额外设置前端环境变量。

## 本地启动

需要 MySQL 8、Python 3.12+，以及满足 `frontend/package.json` 中 engines 要求的 Node.js。

1. 在 MySQL 中创建一个空数据库，将数据库连接信息写入后端配置。
2. 配置并启动后端（macOS / Linux）：

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# 编辑 .env，填写自己的数据库连接和随机 JWT 密钥
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Windows 可使用 `.venv\Scripts\activate` 激活虚拟环境。后端启动时根据模型创建缺失的表；接口文档位于 `http://127.0.0.1:8000/docs`。

3. 在另一个终端启动前端：

```bash
cd frontend
npm ci
npm run dev
```

前端地址以 Vite 终端输出为准，通常为 `http://localhost:5173`。

## 配置与数据

仓库仅提供 `.env.example` 配置示例，不包含本地 `.env`、真实数据库数据、上传文件、依赖目录和构建产物。请在本地配置数据库密码和 JWT 密钥。

## 进度说明

以上进度根据 2026-12-08 的代码整理；“已实现”表示已有对应代码，不代表已完成全部联调、自动化测试或生产部署验证。后续目标尚未实现，具体技术选型可能随开发调整。
