# 快速开始

## 环境要求

- JDK 17 或更高版本
- Maven 3.8 或更高版本
- Git

## 启动应用

在项目根目录执行：

```bash
mvn spring-boot:run
```

默认服务端口为：

```text
8090
```

访问管理后台：

```text
http://localhost:8090/admin
```

## 运行测试

```bash
mvn test
```

## 路由配置目录

路由配置默认保存在应用启动工作目录下：

```text
config/routes
```

每条路由对应一个 JSON 文件：

```text
config/routes/<route-id>.json
```

例如：

```text
config/routes/route-20260603234846-4d2deb.json
```

## 创建第一条路由

可以通过管理后台创建路由，也可以通过 API 创建：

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

保存时，`targetUrl` 会自动归一化为带协议的地址，例如：

```text
http://localhost:8081
```

## 验证转发

假设目标服务运行在：

```text
http://localhost:8081
```

并且路由前缀为：

```text
/test
```

则可以通过 Gateway 访问：

```text
http://localhost:8090/test/xxx
```

如果配置了本地端口代理 `127.0.0.1:18081`，也可以访问：

```text