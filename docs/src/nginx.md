# Nginx

这里用于整理 Nginx 相关面试题，后续按反向代理、负载均衡、静态资源、缓存、HTTPS、日志、限流、重写、故障排查等方向追加。

## 1、Nginx 反向代理有什么作用
Nginx 反向代理是指客户端请求先到 Nginx，再由 Nginx 转发到后端服务。它常用于统一入口、负载均衡、静态资源服务、HTTPS 终止和跨域处理。

::: details 详情
### 正向代理和反向代理

- 正向代理代理客户端，服务端不知道真实客户端是谁。
- 反向代理代理服务端，客户端通常不知道后面具体是哪台服务。

常见 Web 部署中，Nginx 多数作为反向代理。

### 基本配置

```nginx
server {
  listen 80;
  server_name example.com;

  location /api/ {
    proxy_pass http://127.0.0.1:3000/;
  }
}
```

访问 `example.com/api/users` 时，请求会被转发到后端服务。

### 常见作用

- 统一对外域名和端口。
- 转发请求到后端服务。
- 做负载均衡。
- 托管静态资源。
- 配置 HTTPS 证书。
- 开启 gzip 或 brotli 压缩。
- 配置缓存。
- 处理跨域响应头。

### 反向代理注意请求头

常见需要传递的头：

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

后端可以通过这些信息识别真实来源和协议。

### 注意事项

- `proxy_pass` 路径末尾是否带 `/` 会影响转发路径。
- 上传大文件要配置请求体大小限制。
- WebSocket 需要额外配置连接升级头。
- 日志、超时、缓存和错误页要结合业务场景配置。
:::

## 2、Nginx 中 server 和 location 是如何匹配的
Nginx 会先根据监听端口和 `server_name` 选择 `server`，再在该 `server` 内根据 URI 匹配 `location`。理解匹配顺序是排查路由错误的基础。

::: details 详情
### server 匹配

Nginx 会先根据 `listen` 端口和请求头里的 `Host` 匹配虚拟主机。

例如：

```nginx
server {
  listen 80;
  server_name example.com;
}
```

如果没有命中具体 `server_name`，请求可能落到默认 server。

### location 匹配

常见匹配类型包括：

- `=`：精确匹配。
- `^~`：前缀匹配，命中后不再走正则。
- `~`：区分大小写正则。
- `~*`：不区分大小写正则。
- 普通前缀匹配。

### 常见误区

多个 location 同时看起来能匹配时，要按 Nginx 的优先级判断，而不是按文件书写顺序简单判断。

正则 location 可能覆盖普通前缀匹配。

### 注意事项

- 默认站点不要随便配置成业务站点。
- `server_name` 要包含实际访问域名。
- location 匹配异常时，先用 `nginx -T` 查看最终加载配置。
- 修改配置后要先 `nginx -t` 再 reload。
:::

## 3、proxy_pass 末尾斜杠有什么影响
`proxy_pass` 末尾是否带 `/` 会影响转发到后端的 URI 拼接方式。这个细节经常导致后端收到的路径和预期不一致。

::: details 详情
### 不带斜杠

```nginx
location /api/ {
  proxy_pass http://127.0.0.1:3000;
}
```

访问 `/api/users` 时，后端通常收到 `/api/users`。

### 带斜杠

```nginx
location /api/ {
  proxy_pass http://127.0.0.1:3000/;
}
```

访问 `/api/users` 时，后端通常收到 `/users`。

也就是说，匹配到的 `/api/` 前缀会被替换掉。

### 什么时候注意

常见场景：

- 前端接口统一带 `/api`。
- 后端服务本身不带 `/api` 前缀。
- 多服务共用一个域名。
- 网关层做路径裁剪。

### 注意事项

- 配置前要明确后端真正期望的路径。
- 修改后要用 curl 验证实际转发路径。
- 配合 rewrite 使用时更要小心路径重复或丢失。
- 线上改路径规则要考虑缓存和客户端版本。
:::
