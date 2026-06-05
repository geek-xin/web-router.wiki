# 管理 API

管理 API 由以下控制器提供：

```text
src/main/java/com/geek/webrouter/web/controller/RouteConfigController.java
```

所有 API 统一返回：

```text
Result<T>
```

## 页面入口

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/` | 重定向到 `/admin` |
| `GET` | `/admin` | 渲染 Thymeleaf 管理后台 |

## 路由配置 API

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/admin/api/routes` | 查询全部路由 |
| `GET` | `/admin/api/routes/{id}` | 查询单条路由 |
| `GET` | `/admin/api/routes/{id}/raw` | 读取原始 JSON 文件内容 |
| `POST` | `/admin/api/routes` | 创建路由，成功后刷新动态路由 |
| `PUT` | `/admin/api/routes/{id}` | 更新路由，成功后刷新动态路由 |
| `DELETE` | `/admin/api/routes/{id}` | 删除路由，成功后刷新动态路由 |

## 创建路由示例

```bash
curl -X POST http://localhost:8090/admin/api/routes \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "测试服务",
    "pathPrefixes": ["/test", "/api/test"],
    "targetUrl": "localhost:8081",
    "localIp": "127.0.0.1",
    "localPort": 18081,
    "enabled": true
  }'
```

## 更新路由示例

```bash
curl -X PUT http://localhost:8090/admin/api/routes/route-20260603234846-4d2deb \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "测试服务",
    "pathPrefixes": ["/test"],
    "targetUrl": "http://localhost:8081",
    "localIp": "127.0.0.1",
    "localPort": 18081,
    "enabled": true
  }'
```

## 删除路由示例

```bash
curl -X DELETE http://localhost:8090/admin/api/routes/route-20260603234846-4d2deb
```

## 成功响应

```json
{
  "success": true,
  "code": 200,
  "message": "success",
  "data": {}
}
```

## 业务错误响应

业务错误通常返回 HTTP 200，但响应体中：

```json
{
  "success": false,
  "code": 400,
  "message": "路由名称不能为空",
  "data": null
}
```

前端 `fetchJson()` 依赖该约定。修改异常语义时必须同步前端逻辑。
