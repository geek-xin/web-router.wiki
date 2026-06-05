# 常见问题

## 管理后台打不开

确认应用是否启动：

```bash
curl http://localhost:8090/actuator/health
```

确认访问地址：

```text
http://localhost:8090/admin
```

默认端口来自：

```text
src/main/resources/application.yml
```

## 新增路由后没有生效

检查：

1. 路由是否 `enabled=true`。
2. `pathPrefixes` 是否以 `/` 开头。
3. `targetUrl` 是否可访问。
4. 创建或更新接口是否返回 `success=true`。
5. 是否调用了动态路由刷新逻辑。

写操作成功后，后台应刷新 Gateway 路由。

## 路径前缀访问不到

确认 Gateway 转发会执行 `StripPrefix`。

例如：

```text
pathPrefixes = ["/test"]
```

请求：

```text
http://localhost:8090/test/hello
```

目标服务收到的路径可能是：

```text
/hello
```

如果目标服务实际需要 `/test/hello`，可以考虑使用本地端口代理，或调整目标服务路径。

## 本地端口代理访问不到

检查：

1. 路由是否 `enabled=true`。
2. 是否配置了 `localPort`。
3. `localIp:localPort` 是否被其他进程占用。
4. 访问路径是否命中当前路由的 `pathPrefixes`。

本地端口代理只允许匹配当前路由 `pathPrefixes` 的请求进入。

## Gateway 和本地端口代理路径不一致

这是预期行为。

- Gateway 会按路径层级 `StripPrefix`。
- 本地端口代理只做入口隔离，不剥离前缀。

例如：

```text
/test/hello
```

Gateway 可能转发为：

```text
/hello
```

本地端口代理会转发为：

```text
/test/hello
```

## 修改 pathPrefixes 后浏览器仍显示旧页面

本地端口代理刷新只影响后续 HTTP 请求。

如果目标系统页面已经加载，但没有重新发起网络请求，`web-router` 无法主动改变页面内已有状态。
