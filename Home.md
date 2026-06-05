# web-router Wiki

`web-router` 是一个轻量 Web 路由代理，用于在本机维护多组路径转发规则，并在不重启应用的情况下动态刷新代理配置。

项目基于 Spring Boot 3.5、Spring Cloud Gateway、Reactor Netty 和 Thymeleaf 构建，适合开发、联调、测试环境中统一管理多个后端服务入口。

## 它解决什么问题

- 多个后端服务入口分散，切换和记忆成本高。
- 路由规则修改后需要重启代理服务。
- 单个目标服务需要独立本地监听地址或端口。
- 缺少对代理请求量、访问 IP、最近请求记录的轻量观测。

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 路径前缀转发 | 按一个或多个 `pathPrefixes` 匹配请求并转发到目标服务。 |
| 动态 Gateway 路由 | 启用配置后自动注册 Spring Cloud Gateway 路由，写操作后即时刷新。 |
| 本地端口代理 | 单条路由可选监听独立 `localIp:localPort`，由 Reactor Netty 转发请求。 |
| 本地 JSON 持久化 | 每条路由保存为 `config/routes/<id>.json`，无需数据库。 |
| 管理后台 | 通过 Thymeleaf 页面管理路由配置、查看原始 JSON、复制访问地址。 |
| 请求日志统计 | 记录总请求数、去重 IP、按 IP 聚合、最近请求日志，并支持 SSE 实时推送。 |

## 架构概览

```mermaid
flowchart LR
    Client["浏览器 / curl / 调用方"] --> Gateway["Spring Cloud Gateway\n:8090"]
    Gateway --> DynamicRoutes["DynamicRouteService\n动态路由注册"]
    DynamicRoutes --> Target["目标服务"]

    Admin["管理后台 / 管理 API"] --> RouteService["RouteConfigServiceImpl\n配置读写与校验"]
    RouteService --> JsonFiles["config/routes/*.json"]
    Admin --> DynamicRoutes

    Client --> LocalProxy["LocalPortProxyService\n可选本地端口代理"]
    LocalProxy --> Target

    Gateway --> Logs["ProxyRequestLogService\n统计与最近日志"]
    LocalProxy --> Logs
    Logs --> SSE["日志快照 / SSE"]
```

## 快速入口

- 管理后台：`http://localhost:8090/admin`
- 健康检查：`http://localhost:8090/actuator/health`
- 应用信息：`http://localhost:8090/actuator/info`

## 推荐阅读顺序

1. [快速开始](Getting-Started)
2. [用户指南](User-Guide)
3. [架构与机制](Architecture)
4. [API 参考](API-Reference)
5. [常见问题](Troubleshooting)
6. [开发指南](Development-Guide)

