# 架构与机制

## 配置存储

路由配置由 `RouteConfigServiceImpl` 读写，保存为本地 JSON 文件：

```text
config/routes/<id>.json
```

注意事项：

- `config/routes` 是运行时目录，受应用启动工作目录影响。
- 文件名来自路由 `id`。
- 不应绕过 `resolveFilePath()` 直接拼接任意文件路径。
- `listAll()` 按文件最后修改时间倒序返回。

## 动态 Gateway 路由

动态路由由 `DynamicRouteService` 管理。

刷新流程：

1. 删除当前已注册的动态路由。
2. 读取全部路由配置。
3. 筛选 `enabled=true` 的配置。
4. 为每个 `pathPrefixes` 项注册一条 Gateway 路由。
5. 发布 `RefreshRoutesEvent`。
6. 刷新本地端口代理。

### 多路径前缀 routeId

一条路由可以配置多个 `pathPrefixes`。

注册 Gateway 路由时：

- 第 1 条使用基础 `id`。
- 后续前缀使用 `<id>__<index>`。

例如：

```text
route-demo
route-demo__1
route-demo__2
```

请求日志展示和统计通常会归并到基础路由 ID。

### Path 与 StripPrefix

| 配置前缀 | Gateway Path | StripPrefix |
| --- | --- | --- |
| `/` | `/**` | `0` |
| `/test` | `/test/**` | `1` |
| `/test/api` | `/test/api/**` | `2` |

## 本地端口代理

本地端口代理由 `LocalPortProxyService` 管理。

启动条件：

- 路由 `enabled=true`。
- 设置了 `localPort`。

监听地址：

```text
effectiveLocalIp():localPort
```

`localIp` 为空时默认使用：

```text
127.0.0.1
```

本地端口代理使用 Reactor Netty `HttpServer` + `HttpClient`，会：

- 透传请求方法。
- 透传请求体。
- 透传大部分请求 Header。
- 将 `Host` 改为目标地址 Host。
- 在响应中设置 `Connection: close`。
- 在响应中设置 `Cache-Control: no-store, no-cache, must-revalidate, max-age=0`。

代理失败时返回：

```text
HTTP 502
Proxy request failed
```

## 请求日志链路

请求日志由 `ProxyRequestLogService` 维护。

记录入口：

- `ProxyRequestLogFilter`：记录 Gateway 代理请求。
- `LocalPortProxyService`：记录本地端口代理请求。

暴露入口：

- `ProxyRequestLogController`：日志快照和 SSE API。

统计内容：

- 总请求数。
- 去重 IP 数。
- 按 IP 请求次数排序。
- 最近 100 条请求日志。

