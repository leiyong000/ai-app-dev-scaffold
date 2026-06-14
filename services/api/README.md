# API Service

后端 API 服务目录。

## 推荐技术栈

- 框架：FastAPI（Python）
- 数据库：PostgreSQL
- ORM：SQLAlchemy
- 迁移：Alembic

## 启动方式

```bash
cd services/api
uv run uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

> 实际技术栈以项目决策为准。
