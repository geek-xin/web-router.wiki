# 快速开始

## 环境要求

- JDK 21
- Maven 3.9+
- Git

## 启动应用

在项目根目录执行：

```bash
mvn test
mvn spring-boot:run
```

默认服务地址：

```text
http://127.0.0.1:8090
```

启动后访问：

- 管理后台：<http://localhost:8090/admin>
- 健康检查：<http://localhost:8090/actuator/health>

`GET /` 会自动重定向到 `/admin`。

## 创建第一条路由

可以在管理后台新增路由，也可以直接调用 API：

```bash
curl -X POST http://localhost:8090/admin/api/routes \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "测试服务",
    "pathPrefixes": ["/test"],
    "targetUrl": "localhost:8081",
    "localIp": "127.0.0.1",
    "localPort": 18081,
    "enabled": true
  }'
```

保存时，`targetUrl` 会自动归一化为带协议的 URL：

```text
http://localhost:8081
```

## 验证 Gateway 转发

假设目标服务运行在：

```text
http://localhost:8081
```

路由前缀为：

```text
/test
```

通过 Gateway 访问：

```bash
curl http://localhost:8090/test/hello
```

目标服务收到的路径是：

```text
/hello
```

这是因为 Gateway 会按路径层级执行 `StripPrefix`。

## 验证本地端口代理

如果路由配置了：

```json
{
  "localIp": "127.0.0.1",
  "localPort": 18081
}
```

可以访问：

```bash
curl http://127.0.0.1:18081/test/hello
```

本地端口代理不会剥离路径前缀，目标服务收到的路径仍是：

```text
/test/hello
```

## 配置文件位置

路由配置保存在应用启动工作目录下：

```text
config/routes/<id>.json
```

例如：

```text
config/routes/route-20260603234846-4d2deb.json
```

