# Database Design

本项目数据库表结构设计。所有表结构变更必须同步更新此文件并提供迁移脚本。

## 数据库

- 引擎：PostgreSQL 15+ / MySQL 8+
- ORM：待确认
- 迁移工具：Alembic（Python）/ Flyway（Java）/ Prisma Migrate（Node.js）

## 表结构

### 1. users（用户表）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | 用户 ID |
| username | VARCHAR(64) | UNIQUE, NOT NULL | 用户名 |
| password_hash | VARCHAR(256) | NOT NULL | 密码哈希（bcrypt） |
| email | VARCHAR(128) | UNIQUE | 邮箱 |
| phone | VARCHAR(32) | UNIQUE | 手机号 |
| status | TINYINT | DEFAULT 1 | 状态：1=正常 0=禁用 |
| created_at | DATETIME | NOT NULL | 创建时间 |
| updated_at | DATETIME | NOT NULL | 更新时间 |

### 2. sessions（会话表）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | 会话 ID |
| user_id | BIGINT | FK → users.id | 用户 ID |
| refresh_token | VARCHAR(512) | UNIQUE, NOT NULL | 刷新令牌 |
| device_info | TEXT | | 设备信息 |
| expires_at | DATETIME | NOT NULL | 过期时间 |
| created_at | DATETIME | NOT NULL | 创建时间 |

---

> 按需补充更多表。每个表必须说明字段、索引、外键关系。
