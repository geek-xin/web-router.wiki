# 请求日志

请求日志用于统计代理请求量、访问 IP 和最近请求记录，并支持 SSE 实时推送。

## 相关文件

| 文件 | 说明 |
|---|---|
| `ProxyRequestLogFilter` | 记录 Spring Cloud Gateway 代理请求 |
| `LocalPortProxyService` | 记录本地端口代理请求 |
| `ProxyRequestLogService` | 维护内存统计、最近请求日志和 SSE 事件流 |
| `ProxyRequestLogController` | 暴露管理端日志 API |

## 统计口径

系统维护以下统计：

- 总请求数。
- 去重 IP 数。
- 按 IP 请求次数排序。
- 最近请求日志。

多路径前缀派生路由 ID 会归并到基础路由 ID。

例如：

```text
route-demo
route-demo__1
route-demo__2
```

统计展示时通常归并为：

```text
route-demo
```

## 请求日志 API

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/admin/api/proxy-logs` | 全部路由日志快照 |
| `GET` | `/admin/api/proxy-logs/routes/{routeId}` | 指定路由日志快照 |
| `GET` | `/admin/api/proxy-logs/stream` | 全部路由请求日志 SSE 流 |
| `GET` | `/admin/api/proxy-logs/routes/{routeId}/stream` | 指定路由请求日志 SSE 流 |

## 查看全部日志快照

```bash
curl http://localhost:8090/admin/api/proxy-logs
```

## 查看指定路由日志

```bash
curl http://localhost:8090/admin/api/proxy-logs/routes/route-20260603234846-4d2deb
```

## 订阅 SSE 日志流

```bash
curl http://localhost:8090/admin/api/proxy-logs/stream
```

指定路由：

```bash
curl http://localhost:8090/admin/api/proxy-logs/routes/route-20260603234846-4d2deb/stream
```

## 注意事项

- 日志统计保存在内存中，应用重启后会清空。
- 最近请求日志最多保留 100 条。
- 修改请求日志逻辑时，需要同时考虑 Gateway 转发和本地端口代理两条路径，避免统计口径不一致。
