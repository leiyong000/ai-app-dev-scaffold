# API Specification

本项目后端 API 接口契约文档。所有 API 变更必须同步更新此文件。

## 基础信息

- Base URL（开发）：`http://localhost:8000`
- Base URL（生产）：`https://api.example.com`
- 认证方式：JWT Bearer Token
- 数据格式：JSON

## 通用响应格式

### 成功响应

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

### 错误响应

```json
{
  "code": 1001,
  "message": "错误描述",
  "data": null
}
```

### 错误码约定

| Code | 含义 |
|---|---|
| 0 | 成功 |
| 1001 | 参数错误 |
| 1002 | 认证失败 |
| 1003 | 权限不足 |
| 1004 | 资源不存在 |
| 1005 | 服务器内部错误 |

## 接口列表

### 1. 用户认证

#### POST /api/v1/auth/login

登录接口。

**请求体：**

```json
{
  "username": "string",
  "password": "string"
}
```

**响应：**

```json
{
  "code": 0,
  "data": {
    "access_token": "string",
    "refresh_token": "string",
    "expires_in": 3600
  }
}
```

#### POST /api/v1/auth/refresh

刷新 Token。

#### POST /api/v1/auth/register

用户注册。

### 2. 用户信息

#### GET /api/v1/users/me

获取当前用户信息。需携带 Authorization Header。

#### PUT /api/v1/users/me

更新当前用户信息。

---

> 更多接口请按需补充。每个接口必须包含：方法、路径、请求参数、响应格式、错误码。
