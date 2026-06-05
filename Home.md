# web-router

`web-router` 是一个轻量级 Web 路由代理，基于 Spring Boot 3.5、Spring Cloud Gateway、Reactor Netty 和 Thymeleaf 构建。

它通过本地 JSON 文件维护路由配置，支持在管理后台动态增删改查路由，并即时刷新 Gateway 路由和本地端口代理，无需重启应用。

## 核心能力

- 按一个或多个路径前缀转发请求到目标服务。
- 支持每条路由配置多个 `pathPrefixes`。
- 支持为单条路由启动独立本地 IP/端口代理。
- 支持管理后台增删改查配置。
- 支持请求统计、最近请求日志和 SSE 实时日志推送。
- 使用本地 JSON 文件持久化配置。

## 适用场景

- 本地开发时统一代理多个后端服务。
- 为不同目标服务临时配置访问入口。
- 给单个服务单独暴露本地代理端口。
- 观察路由请求量、来源 IP 和最近请求记录。

## 快速入口

- 管理后台：`http://localhost:8090/admin`
- 健康检查：`http://localhost:8090/actuator/health`
- 应用信息：`http://localhost:8090/actuator/info`

## 文档导航

- [快速开始](Quick-Start)
- [路由配置说明](Route-Configuration)
- [动态 Gateway 转发](Dynamic-Gateway-Routing)
- [本地端口代理](Local-Port-Proxy)
- [管理 API](Admin-API)
- [请求日志](Request-Logs)
- [开发指南](Development-Guide)
- [常见问题](Troubleshooting)
