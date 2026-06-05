# 动态 Gateway 转发

动态路由服务位于：

```text
src/main/java/com/geek/webrouter/config/DynamicRouteService.java
```

该服务负责根据当前启用的路由配置注册 Spring Cloud Gateway 路由。

## 刷新时机

以下场景会调用 `refreshAll()`：

- 应用启动后初始化路由。
- 创建路由成功后。
- 更新路由成功后。
- 删除路由成功后。

## 刷新流程

`refreshAll()` 的核心流程：

1. 删除当前已经注册的动态路由。
2. 读取全部配置。
3. 筛选 `enabled=true` 的路由。
4. 为每个路径前缀注册 Gateway 路由。
5. 发布 `RefreshRoutesEvent`。
6. 刷新本地端口代理。

## 多路径前缀路由 ID

一条路由可以配置多个 `pathPrefixes`。

注册 Gateway 路由时：

- 第一个前缀使用基础 `id`。
- 后续前缀使用派生 ID：`<id>__<index>`。

例如：

```json
{
  "id": "route-demo",
  "pathPrefixes": ["/test", "/api/test"]
}
```

会生成：

```text
route-demo
route-demo__1
```

请求日志统计时，派生路由 ID 通常会归并到基础路由 ID。

## Path 谓词规则

路径前缀会转换为 Gateway Path 谓词：

| 配置前缀 | Gateway Path |
|---|---|
| `/` | `/**` |
| `/test` | `/test/**` |
| `/test/api` | `/test/api/**` |

## StripPrefix 规则

Gateway 转发会按路径层级自动添加 `StripPrefix`。

例如：

| 配置前缀 | StripPrefix |
|---|---|
| `/test` | `1` |
| `/test/api` | `2` |

因此请求：

```text
GET /test/api/users
```

如果前缀为 `/test`，转发到目标服务时路径会变成：

```text
/api/users
```

如果前缀为 `/test/api`，转发到目标服务时路径会变成：

```text
/users
```
