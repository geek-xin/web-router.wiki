# 路由配置说明

每条路由配置保存为一个 JSON 文件。配置文件位于：

```text
config/routes/<id>.json
```

配置读写入口为：

```text
src/main/java/com/geek/webrouter/web/service/impl/RouteConfigServiceImpl.java
```

## 配置示例

```json
{
  "id": "route-20260603234846-4d2deb",
  "name": "测试服务",
  "pathPrefix": "/test",
  "pathPrefixes": ["/test", "/api/test"],
  "targetUrl": "http://localhost:8081",
  "localIp": "127.0.0.1",
  "localPort": 18081,
  "enabled": true
}
```

## 字段说明

| 字段 | 说明 |
|---|---|
| `id` | 内部路由 ID，用作 Gateway 路由 ID 基础值和配置文件名。创建时自动生成。 |
| `name` | 展示名称，可包含中文和符号，不同路由之间不能重复。 |
| `pathPrefixes` | 路径前缀列表，至少包含一项。 |
| `pathPrefix` | 兼容旧配置的单路径字段，与 `pathPrefixes[0]` 同步。 |
| `targetUrl` | 目标服务地址。入参可省略协议，保存前自动补为 `http://`。 |
| `localIp` | 可选本地监听地址。为空时默认 `127.0.0.1`。 |
| `localPort` | 可选本地监听端口。为空表示不启动独立本地端口代理。 |
| `enabled` | 是否启用。禁用后配置文件仍保留，但不会注册 Gateway 路由，也不会启动本地端口代理。 |

## 校验规则

- `id` 只允许英文、数字、下划线和连字符。
- `name` 不能为空，且不能与其他路由重复。
- `pathPrefixes` 至少一项。
- 每个路径前缀必须以 `/` 开头。
- 路径前缀只允许英文、数字、下划线、连字符和 `/`。
- 路径前缀冲突只检查完全相同前缀，不检查父子包含关系。
- `targetUrl` 支持 `host:port` 或 `http(s)://host:port`。
- `targetUrl` 不能与其他路由重复。
- `localPort` 范围为 `1-65535`。
- `localIp` 允许为空、`localhost` 或 IPv4。
- 启用本地端口代理时，`localIp:localPort` 不能与其他启用路由冲突。

## 旧配置兼容

旧版本可能只包含：

```json
{
  "pathPrefix": "/test"
}
```

读取和写回时，系统会保持：

```text
pathPrefix == pathPrefixes[0]
```

新增或修改路由字段时，需要同步处理旧 JSON 兼容。
