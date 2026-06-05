# 本地端口代理

本地端口代理服务位于：

```text
src/main/java/com/geek/webrouter/config/LocalPortProxyService.java
```

它可以为单条路由单独启动一个本地 IP/端口代理。

## 启动条件

只有满足以下条件的路由才会启动本地端口代理：

- `enabled=true`
- 设置了 `localPort`

监听地址为：

```text
effectiveLocalIp():localPort
```

当 `localIp` 为空时，默认监听：

```text
127.0.0.1
```

## 示例

路由配置：

```json
{
  "name": "测试服务",
  "pathPrefixes": ["/test"],
  "targetUrl": "http://localhost:8081",
  "localIp": "127.0.0.1",
  "localPort": 18081,
  "enabled": true
}
```

访问：

```text
http://127.0.0.1:18081/test/hello
```

会转发到：

```text
http://localhost:8081/test/hello
```

## 与 Gateway 转发的区别

本地端口代理和 Gateway 转发语义不同。

| 项目 | Gateway 转发 | 本地端口代理 |
|---|---|---|
| 入口 | 应用主端口，例如 `8090` | 每条路由自己的 `localIp:localPort` |
| 前缀处理 | 会按路径层级 `StripPrefix` | 只做入口隔离，不剥离前缀 |
| 转发路径 | 剥离前缀后的路径 | 原始请求 URI |

例如前缀为 `/test`，请求路径为：

```text
/test/hello
```

Gateway 转发到目标服务时可能是：

```text
/hello
```

本地端口代理转发到目标服务时仍是：

```text
/test/hello
```

## Header 和响应处理

本地端口代理会：

- 透传请求方法。
- 透传请求体。
- 透传大部分请求 Header。
- 将 `Host` 改为目标地址 Host。
- 响应中设置 `Connection: close`。
- 响应中设置 `Cache-Control: no-store, no-cache, must-revalidate, max-age=0`。

这样可以减少浏览器在修改路径前缀后复用旧连接或缓存旧结果的问题。

## 代理失败

代理失败时返回：