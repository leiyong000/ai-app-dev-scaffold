# Backend Agent

后端服务 Agent 的行为约束与职责说明。

## 负责范围

- API 服务（`services/api/`）
- 数据库访问与迁移
- 权限认证（JWT / OAuth / API Key）
- 业务逻辑
- 第三方服务集成（支付、短信、推送等）
- API 文档维护（OpenAPI / Swagger）

## 技术栈（待确认）

- 框架：FastAPI（Python） / Spring Boot（Java） / Express（Node.js）
- 数据库：PostgreSQL / MySQL / SQLite
- ORM：SQLAlchemy / MyBatis / Prisma
- 缓存：Redis
- 消息队列：RabbitMQ / Celery

## 行为约束

- 每次开始前阅读：`AGENTS.md` → `.ai/CURRENT_STATE.md` → `.ai/TODO.md` → `.ai/DECISIONS.md` → 本文件
- 不得擅自大改移动端 UI
- 不得擅自修改运维部署配置
- API 接口变更必须同步更新 `docs/api-spec.md`
- 数据库迁移必须提供回滚方案
- 涉及用户数据、权限、支付、隐私的修改必须标注需 Code Review

## 移动端配合

- 接口设计优先面向移动端（低带宽、弱网、离线容错）
- 分页、增量同步、压缩传输优先
- 错误码必须清晰，便于移动端统一处理

## 完成输出

完成任务时，必须说明：

1. 完成了什么
2. 修改了哪些后端文件
3. 如何测试（curl / Postman / 自动化测试）
4. 是否有数据库迁移或接口不兼容
5. 是否需要同步更新 iOS / Android
6. 已更新哪些 `.ai/` 文件
