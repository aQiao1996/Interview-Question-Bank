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

## 4、Nginx upstream 负载均衡如何配置
`upstream` 用于定义一组后端服务，Nginx 可以把请求按一定策略转发到不同实例，实现负载均衡和故障摘除。

::: details 详情
### 基本配置

```nginx
upstream api_servers {
  server 10.0.0.1:3000;
  server 10.0.0.2:3000;
}

server {
  location /api/ {
    proxy_pass http://api_servers;
  }
}
```

请求会被转发到 `api_servers` 中的后端。

### 常用参数

可以配置：

- `weight`：权重。
- `max_fails`：失败次数。
- `fail_timeout`：失败判定窗口。
- `backup`：备用节点。
- `down`：临时下线节点。

### 适合场景

适合多个后端实例共同承接流量，例如：

- 多个 Node 服务实例。
- 多台 Java 应用服务器。
- 灰度环境少量节点。
- 临时备用节点。

### 注意事项

- Nginx 开源版健康检查主要依赖被动失败判定。
- 后端服务要有健康检查和监控。
- 上游节点变更后要 reload Nginx。
- 负载均衡不能替代服务自身的限流和熔断。
:::

## 5、Nginx 常见负载均衡策略有哪些
Nginx 常见负载均衡策略包括轮询、加权轮询、最少连接、IP 哈希等。不同策略适合不同流量特征和会话要求。

::: details 详情
### 轮询

默认策略是轮询。

请求会按顺序分发到 upstream 中的后端节点。

适合后端实例性能接近、请求耗时差异不大的场景。

### 加权轮询

```nginx
upstream api {
  server 10.0.0.1:3000 weight=3;
  server 10.0.0.2:3000 weight=1;
}
```

性能更强的节点可以配置更高权重。

### 最少连接

```nginx
upstream api {
  least_conn;
  server 10.0.0.1:3000;
  server 10.0.0.2:3000;
}
```

适合请求耗时差异较大的服务。

### IP 哈希

```nginx
upstream api {
  ip_hash;
  server 10.0.0.1:3000;
  server 10.0.0.2:3000;
}
```

同一客户端 IP 倾向于落到同一后端，适合简单会话保持。

### 注意事项

- IP 哈希可能导致负载不均。
- 会话状态最好外置到 Redis 或数据库。
- 节点权重要结合实际容量调整。
- 策略变更要观察错误率、延迟和节点负载。
:::

## 6、Nginx 如何托管静态资源
Nginx 常用于托管 HTML、CSS、JS、图片等静态资源。核心配置是 `root`、`index`、`try_files` 和缓存响应头。

::: details 详情
### 基本配置

```nginx
server {
  listen 80;
  server_name example.com;
  root /var/www/app/dist;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;
  }
}
```

这类配置常用于部署前端 SPA 或静态文档站。

### root 和 alias

`root` 会把请求 URI 拼到指定目录后面。

`alias` 会把 location 匹配部分替换成指定目录。

`alias` 常用于把某个路径映射到独立目录。

### 缓存设置

带 hash 的静态资源可以设置长缓存：

```nginx
location /assets/ {
  expires 1y;
  add_header Cache-Control "public, immutable";
}
```

HTML 通常不要设置过长缓存。

### 注意事项

- SPA 刷新 404 时通常要配置 `try_files` 回退到 `index.html`。
- 静态资源目录权限要允许 Nginx 读取。
- 不要把源码、环境变量文件暴露到静态目录。
- 缓存策略要配合文件名 hash。
:::

## 7、Nginx 如何开启 gzip 或 brotli 压缩
Nginx 可以通过压缩响应内容减少传输体积，提升页面加载速度。常见压缩方式是 gzip，brotli 压缩率通常更高但需要模块支持。

::: details 详情
### gzip 配置

```nginx
gzip on;
gzip_types text/plain text/css application/javascript application/json image/svg+xml;
gzip_min_length 1024;
gzip_comp_level 5;
```

`gzip_types` 控制哪些类型参与压缩。

`gzip_comp_level` 越高压缩率越高，但 CPU 成本也更高。

### brotli

brotli 通常需要额外模块。

如果环境支持，可以配置：

```nginx
brotli on;
brotli_types text/plain text/css application/javascript application/json image/svg+xml;
```

现代浏览器通常支持 brotli。

### 不适合压缩的内容

一般不需要压缩：

- jpg。
- png。
- webp。
- mp4。
- zip。

这些格式本身已经压缩，再压缩收益很小。

### 注意事项

- 压缩会消耗 CPU。
- 大流量站点要观察 CPU 和响应时间。
- HTTPS 下压缩要注意敏感数据和安全风险。
- 可以优先对文本资源启用压缩。
:::

## 8、Nginx 如何配置 HTTPS
Nginx 配置 HTTPS 需要监听 443、配置证书和私钥，并通常把 HTTP 请求重定向到 HTTPS。证书续期和安全协议配置也要纳入运维。

::: details 详情
### 基本配置

```nginx
server {
  listen 443 ssl http2;
  server_name example.com;

  ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

  location / {
    proxy_pass http://127.0.0.1:3000;
  }
}
```

HTTP 可以跳转到 HTTPS：

```nginx
server {
  listen 80;
  server_name example.com;
  return 301 https://$host$request_uri;
}
```

### 证书来源

常见方式：

- Let's Encrypt。
- 云厂商证书。
- 企业内部 CA。

生产环境要关注证书有效期。

### 注意事项

- 私钥文件权限要严格控制。
- 证书续期后要 reload Nginx。
- 老旧 TLS 协议要逐步禁用。
- 多域名要确认证书覆盖所有 `server_name`。
:::

## 9、Nginx 中 HTTP/2 有什么作用
HTTP/2 可以在一个连接上并发传输多个请求和响应，减少连接开销，提升页面资源加载效率。Nginx 常在 HTTPS 站点中开启 HTTP/2。

::: details 详情
### 基本配置

```nginx
server {
  listen 443 ssl http2;
  server_name example.com;
}
```

新版 Nginx 也可能推荐使用独立的 `http2 on;` 配置方式，具体要看版本。

### 主要收益

HTTP/2 的常见收益：

- 多路复用。
- 头部压缩。
- 减少连接数量。
- 更适合多静态资源页面。

它能减少 HTTP/1.1 下多个连接排队的问题。

### 和 HTTPS 的关系

HTTP/2 标准本身不强制 HTTPS。

但主流浏览器通常只在 HTTPS 下启用 HTTP/2。

因此线上 Web 站点通常把 HTTP/2 和 TLS 一起配置。

### 注意事项

- HTTP/2 不是性能万能药，资源体积和缓存仍然重要。
- 代理后端是否使用 HTTP/2 要单独考虑。
- 开启后要通过浏览器 DevTools 或 curl 验证协议。
- 老客户端兼容性要结合业务用户群体评估。
:::

## 10、Nginx 如何代理 WebSocket
Nginx 代理 WebSocket 时需要支持 HTTP 协议升级，把客户端连接从普通 HTTP 升级为 WebSocket 长连接。

::: details 详情
### 基本配置

```nginx
location /ws/ {
  proxy_pass http://127.0.0.1:3000;
  proxy_http_version 1.1;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection "upgrade";
  proxy_set_header Host $host;
}
```

关键是 `Upgrade` 和 `Connection` 这两个头。

### 超时设置

WebSocket 是长连接，通常要调整超时：

```nginx
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
```

否则连接可能被 Nginx 提前断开。

### 常见问题

常见故障包括：

- 缺少升级头。
- 后端没有支持 WebSocket。
- 代理超时太短。
- 负载均衡后会话不一致。

### 注意事项

- WebSocket 服务要有心跳机制。
- 多实例部署时要考虑消息广播或会话共享。
- 连接数增加会占用更多资源。
- 日志中要区分普通 HTTP 请求和长连接请求。
:::

## 11、Nginx 代理缓存如何配置
Nginx 可以缓存后端响应，减少后端压力并提升访问速度。代理缓存适合读多写少、内容变化不频繁的接口或页面。

::: details 详情
### 基本配置

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=1g inactive=60m;

server {
  location /api/ {
    proxy_cache api_cache;
    proxy_cache_valid 200 10m;
    proxy_pass http://backend;
  }
}
```

`keys_zone` 定义缓存元数据区域，`max_size` 限制缓存大小。

### 缓存 key

可以自定义缓存 key：

```nginx
proxy_cache_key "$scheme$request_method$host$request_uri";
```

如果 key 设计不合理，可能导致不同用户的数据互相污染。

### 适合场景

适合缓存：

- 公共接口。
- 静态页面。
- 图片缩略图。
- 变化不频繁的配置数据。

不适合缓存用户敏感数据。

### 注意事项

- 带 Cookie 或 Authorization 的响应要谨慎缓存。
- 要有缓存失效策略。
- 缓存命中率需要监控。
- 缓存层不能替代后端权限校验。
:::

## 12、Nginx 如何做限流
Nginx 可以通过 `limit_req` 和 `limit_conn` 做请求频率限制和连接数限制，用来保护后端服务，降低突发流量或恶意请求的影响。

::: details 详情
### 请求限流

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

server {
  location /api/ {
    limit_req zone=api_limit burst=20 nodelay;
    proxy_pass http://backend;
  }
}
```

这里按客户端 IP 限制平均每秒 10 个请求。

### 连接数限制

```nginx
limit_conn_zone $binary_remote_addr zone=addr:10m;

location /download/ {
  limit_conn addr 5;
}
```

它限制单个客户端同时连接数量。

### 常见用途

限流常用于：

- 登录接口。
- 短信验证码。
- 下载接口。
- 高成本查询接口。
- 防止简单刷接口。

### 注意事项

- 按 IP 限流时要考虑 NAT 和代理场景。
- 真实客户端 IP 要正确配置 `real_ip_header`。
- 限流策略要区分普通接口和核心接口。
- 限流命中要有日志和监控。
:::

## 13、Nginx 常见超时配置有哪些
Nginx 超时配置用于控制客户端连接、请求体读取、后端连接和后端响应等待时间。合理设置超时可以避免连接长期占用资源。

::: details 详情
### 客户端超时

常见配置：

```nginx
client_header_timeout 10s;
client_body_timeout 30s;
send_timeout 30s;
keepalive_timeout 65s;
```

这些配置影响客户端和 Nginx 之间的连接。

### 后端代理超时

```nginx
proxy_connect_timeout 5s;
proxy_send_timeout 30s;
proxy_read_timeout 30s;
```

- `proxy_connect_timeout`：连接后端超时时间。
- `proxy_send_timeout`：向后端发送请求超时。
- `proxy_read_timeout`：等待后端响应超时。

### 如何设置

要结合接口特征设置：

- 普通 API 通常不应太长。
- 文件上传下载要适当放宽。
- WebSocket 长连接要单独配置。
- 慢查询接口应优先优化后端。

### 注意事项

- 超时过短会误伤正常请求。
- 超时过长会占用连接和内存。
- 504 常和后端响应超时有关。
- 调整超时要配合应用日志和 upstream 响应时间分析。
:::

## 14、Nginx access_log 和 error_log 有什么区别
`access_log` 记录请求访问情况，`error_log` 记录 Nginx 运行和请求处理中的错误。排查线上问题时通常要结合两类日志一起看。

::: details 详情
### access_log

访问日志通常记录：

- 客户端 IP。
- 请求方法和路径。
- 状态码。
- 响应大小。
- User-Agent。
- 请求耗时。
- upstream 耗时。

可以自定义日志格式：

```nginx
log_format main '$remote_addr $request $status $request_time $upstream_response_time';
access_log /var/log/nginx/access.log main;
```

### error_log

错误日志记录：

- 配置错误。
- 连接后端失败。
- 权限问题。
- 文件不存在。
- upstream 超时。

错误级别包括 debug、info、notice、warn、error、crit 等。

### 排查方式

常见思路：

- access_log 看请求是否进来。
- status 看返回状态码。
- request_time 看是否慢。
- error_log 看具体失败原因。

### 注意事项

- 高流量站点要控制日志量。
- 日志中不要记录敏感信息。
- 日志轮转要配置好，避免磁盘打满。
- upstream 相关字段对排查后端问题很有帮助。
:::

## 15、Nginx 中 rewrite 和 return 有什么区别
`rewrite` 用于按规则重写 URI，`return` 用于直接返回状态码或跳转地址。简单重定向优先用 `return`，复杂路径改写才考虑 `rewrite`。

::: details 详情
### return

常见 HTTPS 跳转：

```nginx
server {
  listen 80;
  server_name example.com;
  return 301 https://$host$request_uri;
}
```

`return` 语义清晰，执行成本低。

### rewrite

`rewrite` 可以按正则改写路径：

```nginx
rewrite ^/old/(.*)$ /new/$1 last;
```

它适合复杂路径迁移或兼容旧 URL。

### 常见 flag

常见 flag 包括：

- `last`：重新进行 location 匹配。
- `break`：停止当前 rewrite 处理。
- `redirect`：临时重定向。
- `permanent`：永久重定向。

### 注意事项

- 简单跳转不要滥用 rewrite。
- rewrite 规则过多会增加理解和排查成本。
- 永久重定向会被浏览器缓存，配置前要谨慎。
- 改 URL 规则要考虑 SEO 和历史链接兼容。
:::

## 16、前端 SPA 刷新 404 如何用 Nginx 解决
前端 SPA 使用 History 路由时，浏览器刷新子路径会直接请求服务器。如果服务器没有对应文件，就可能返回 404，通常需要用 `try_files` 回退到 `index.html`。

::: details 详情
### 问题原因

例如前端路由是：

```txt
/user/123
```

用户刷新时，浏览器会向 Nginx 请求 `/user/123`。

但静态目录里通常没有这个文件。

### 常见配置

```nginx
server {
  root /var/www/app/dist;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;
  }
}
```

如果找不到真实文件，就返回 `index.html`，再由前端路由接管。

### 静态资源不能误回退

如果 JS 或 CSS 资源缺失，不应总是返回 HTML。

可以给静态资源单独配置：

```nginx
location /assets/ {
  try_files $uri =404;
}
```

### 注意事项

- 只对 SPA 页面路径回退到 `index.html`。
- 静态资源缺失应该返回 404，方便排查。
- VitePress、Vue Router、React Router 都可能遇到类似问题。
- 如果站点部署在子路径，还要配置正确的 base。
:::

## 17、Nginx 如何获取真实客户端 IP
当 Nginx 前面还有负载均衡、CDN 或反向代理时，`$remote_addr` 可能是上一层代理 IP。需要通过转发头和 realip 模块还原真实客户端 IP。

::: details 详情
### 常见请求头

常见头包括：

```nginx
X-Real-IP
X-Forwarded-For
```

代理转发时通常会设置：

```nginx
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

### realip 配置

如果信任上一层代理，可以配置：

```nginx
set_real_ip_from 10.0.0.0/8;
real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

这样 Nginx 可以从指定请求头中取真实 IP。

### 安全风险

不能无条件信任客户端传来的 `X-Forwarded-For`。

攻击者可以伪造这个头。

只有来自可信代理的头才应该被采信。

### 注意事项

- `set_real_ip_from` 要配置可信代理网段。
- CDN 场景要同步 CDN 的出口 IP 段。
- 日志格式要记录真实 IP 和代理链路。
- 限流和风控依赖真实 IP 时尤其要谨慎。
:::

## 18、Nginx proxy_buffering 有什么作用
`proxy_buffering` 控制 Nginx 是否缓冲后端响应。开启后 Nginx 会先读取后端响应到缓冲区，再发送给客户端，可以降低后端连接占用，但会影响流式响应。

::: details 详情
### 默认行为

Nginx 默认通常会开启代理缓冲。

后端响应会先进入内存缓冲区，必要时写入临时文件。

这对普通接口和页面响应比较友好。

### 常见配置

```nginx
proxy_buffering on;
proxy_buffers 8 16k;
proxy_buffer_size 16k;
```

这些配置会影响缓冲区大小。

### 什么时候关闭

以下场景可能需要关闭：

- SSE。
- 流式下载。
- 实时日志输出。
- AI 流式返回。

配置示例：

```nginx
proxy_buffering off;
```

### 注意事项

- 关闭 buffering 会增加后端连接占用时间。
- 开启 buffering 可能导致客户端不能及时收到流式数据。
- 大响应要关注临时文件目录和磁盘 IO。
- 是否开启要结合响应类型和实时性要求判断。
:::

## 19、Nginx 上传文件大小限制如何配置
Nginx 默认会限制请求体大小，上传文件过大时可能返回 413。可以通过 `client_max_body_size` 调整允许的最大请求体大小。

::: details 详情
### 基本配置

```nginx
server {
  client_max_body_size 50m;
}
```

也可以放在 `http`、`server` 或 `location` 作用域。

不同作用域的生效范围不同。

### 常见报错

上传超限时常见状态码：

```txt
413 Request Entity Too Large
```

这说明请求体超过了 Nginx 允许的最大大小。

### 相关配置

上传大文件还可能需要关注：

- `client_body_timeout`
- `proxy_read_timeout`
- `proxy_send_timeout`
- 后端服务自身上传限制。

Nginx 放开后，后端也可能继续限制。

### 注意事项

- 不要无限放大上传限制。
- 上传接口要做鉴权和文件类型校验。
- 大文件上传建议使用分片上传或对象存储直传。
- 修改后要用真实文件大小验证链路。
:::

## 20、Nginx 如何平滑重载配置
Nginx 支持平滑重载配置，可以在不中断已有连接的情况下加载新配置。常用流程是先检查配置，再执行 reload。

::: details 详情
### 检查配置

修改配置后先执行：

```bash
nginx -t
```

如果语法错误，不要 reload。

这一步能避免错误配置影响线上流量。

### 平滑重载

常见命令：

```bash
nginx -s reload
```

或：

```bash
systemctl reload nginx
```

reload 后，master 进程会加载新配置，并逐步让旧 worker 退出。

### 和 restart 的区别

`reload` 更温和，适合配置变更。

`restart` 会停止再启动服务，风险更高，可能短暂影响连接。

生产环境优先使用 reload。

### 注意事项

- reload 前必须 `nginx -t`。
- 修改证书后通常也需要 reload。
- reload 不会修复错误业务配置。
- 高风险变更要先备份旧配置并准备回滚。
:::

## 21、Nginx 502 和 504 通常如何排查
502 通常表示 Nginx 连接后端失败或后端返回异常，504 通常表示 Nginx 等待后端响应超时。排查要同时看 Nginx 日志、后端状态和网络连通性。

::: details 详情
### 502 常见原因

常见原因包括：

- 后端服务没启动。
- upstream 地址或端口错误。
- 后端进程崩溃。
- 连接被拒绝。
- Unix socket 权限错误。
- 后端返回非法响应。

先确认 Nginx 能否连上后端。

### 504 常见原因

常见原因包括：

- 后端接口太慢。
- 数据库或第三方接口阻塞。
- `proxy_read_timeout` 太短。
- 后端线程池或连接池耗尽。
- 网络抖动。

504 更偏向“等太久没有响应”。

### 排查命令

常用命令：

```bash
nginx -t
tail -f /var/log/nginx/error.log
curl -I http://127.0.0.1:3000/health
ss -lntp
```

也要查看后端应用日志。

### 注意事项

- 不要只靠调大超时掩盖慢接口。
- 502/504 要结合 upstream 响应时间分析。
- 发布后突然出现要优先回看配置、端口和健康检查。
- 生产排查要保留日志和现场再重启。
:::

## 22、Nginx 中 root 和 alias 有什么区别
`root` 和 `alias` 都可以映射静态文件目录，但路径拼接方式不同。`root` 会把 URI 拼到目录后面，`alias` 会用指定目录替换 location 匹配部分。

::: details 详情
### root

```nginx
location /images/ {
  root /var/www;
}
```

访问：

```txt
/images/a.png
```

实际查找：

```txt
/var/www/images/a.png
```

### alias

```nginx
location /images/ {
  alias /data/static/;
}
```

访问：

```txt
/images/a.png
```

实际查找：

```txt
/data/static/a.png
```

### 常见场景

`root` 适合站点根目录。

`alias` 适合把某个 URL 前缀映射到完全不同的物理目录。

### 注意事项

- `alias` 配合前缀 location 时，目录末尾通常要带 `/`。
- `alias` 和 `try_files` 一起用时要特别小心路径。
- 静态资源 404 时要先确认实际映射路径。
- 不要把敏感目录通过 `alias` 暴露出去。
:::

## 23、Nginx default_server 有什么作用
`default_server` 用于指定某个监听地址和端口上的默认虚拟主机。当请求没有匹配到任何 `server_name` 时，会落到默认 server。

::: details 详情
### 基本配置

```nginx
server {
  listen 80 default_server;
  server_name _;
  return 444;
}
```

这个 server 会接住没有命中其他域名的请求。

### 匹配逻辑

Nginx 会先按 `listen` 找到对应端口，再根据 `Host` 匹配 `server_name`。

如果没有匹配成功，就使用该端口上的默认 server。

如果没有显式配置 `default_server`，通常会使用该端口第一个加载的 server。

### 常见用途

默认 server 常用于：

- 拒绝未知域名访问。
- 避免请求误落到业务站点。
- 返回固定错误页。
- 作为安全兜底入口。

### 注意事项

- 不要让默认 server 指向核心业务站点。
- 多个配置文件加载顺序可能影响默认 server。
- 一个 listen 地址端口只能有一个默认 server。
- 排查串站问题时要看 `nginx -T` 的最终配置。
:::

## 24、Nginx master 和 worker 进程模型是什么
Nginx 使用 master/worker 多进程模型。master 负责管理配置和 worker 生命周期，worker 负责真正处理客户端连接和请求。

::: details 详情
### master 进程

master 进程主要负责：

- 读取和校验配置。
- 启动 worker。
- 接收 reload、stop 等信号。
- 管理 worker 进程。

master 不直接处理普通业务请求。

### worker 进程

worker 进程负责：

- 接收连接。
- 读取请求。
- 转发请求。
- 返回响应。
- 写日志。

每个 worker 通常是单线程事件循环模型，可以处理大量连接。

### 常见配置

```nginx
worker_processes auto;
events {
  worker_connections 10240;
}
```

`worker_processes auto` 会按 CPU 核数自动设置 worker 数量。

### 注意事项

- worker 数量不是越多越好。
- 最大连接数受 worker 数量、worker_connections 和系统文件描述符限制。
- reload 时 master 会启动新 worker，再让旧 worker 平滑退出。
- CPU 密集型逻辑不适合放在 Nginx 层处理。
:::

## 25、Nginx 为什么能处理高并发
Nginx 能处理高并发，核心原因是事件驱动、非阻塞 IO 和多 worker 进程模型。它不为每个连接创建一个线程，因此连接管理成本较低。

::: details 详情
### 事件驱动

Nginx worker 使用事件循环处理连接。

当网络事件就绪时再处理读写，不会在等待 IO 时阻塞整个 worker。

这让单个 worker 可以同时管理大量连接。

### 非阻塞 IO

Nginx 通过非阻塞 IO 和系统事件通知机制减少线程切换。

Linux 下常见机制是 epoll。

相比一个连接一个线程的模型，它更适合高并发连接场景。

### 关键配置

常见配置包括：

```nginx
worker_processes auto;
events {
  worker_connections 10240;
  use epoll;
}
```

还要配合系统文件描述符限制。

### 注意事项

- 高并发不等于后端也能扛住。
- 静态资源和代理请求压力模型不同。
- 长连接会占用连接数。
- 性能调优要结合 CPU、内存、连接数和 upstream 响应时间。
:::

## 26、Nginx 如何配置跨域 CORS
Nginx 可以通过添加 CORS 响应头处理浏览器跨域请求。常见配置包括允许来源、方法、请求头，以及对预检请求的处理。

::: details 详情
### 基本响应头

```nginx
add_header Access-Control-Allow-Origin "https://example.com" always;
add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;
```

这些响应头告诉浏览器当前跨域访问是否被允许。

### 预检请求

对 `OPTIONS` 请求可以直接返回：

```nginx
if ($request_method = OPTIONS) {
  return 204;
}
```

预检请求通过后，浏览器才会发送正式请求。

### 携带 Cookie

如果跨域请求要携带 Cookie：

```nginx
add_header Access-Control-Allow-Credentials "true" always;
```

此时 `Access-Control-Allow-Origin` 不能使用 `*`。

### 注意事项

- 不要为了省事给所有来源都放开。
- CORS 是浏览器策略，不是服务端权限控制。
- 后端接口仍然要做鉴权。
- 多环境域名要维护白名单，避免误放生产接口。
:::

## 27、Nginx 常见安全响应头有哪些
Nginx 可以统一添加安全响应头，降低点击劫持、MIME 嗅探、明文传输和部分 XSS 风险。它适合作为 Web 安全防护的一部分。

::: details 详情
### 常见配置

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-XSS-Protection "0" always;
```

这些头可以统一加在 server 或 location 中。

### CSP

内容安全策略可以限制资源来源：

```nginx
add_header Content-Security-Policy "default-src 'self'" always;
```

CSP 很强，但配置不当也容易影响业务资源加载。

### HSTS

HTTPS 站点可以配置：

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

它会要求浏览器后续优先使用 HTTPS。

### 注意事项

- 安全响应头不能替代应用层安全编码。
- CSP 上线前最好先用 Report-Only 观察。
- HSTS 配错可能导致 HTTP 回退困难。
- 不同业务页面可能需要不同安全策略。
:::

## 28、Nginx 如何配置防盗链
Nginx 可以通过检查 `Referer` 请求头限制图片、视频、压缩包等静态资源被第三方站点直接引用。常用指令是 `valid_referers` 和 `$invalid_referer`。

::: details 详情
### 基本配置

```nginx
location ~* \.(jpg|jpeg|png|gif|webp|mp4|zip)$ {
  valid_referers none blocked server_names *.example.com;

  if ($invalid_referer) {
    return 403;
  }
}
```

`valid_referers` 用来声明允许的来源。

`$invalid_referer` 为真时，说明来源不在允许范围内。

### 参数含义

- `none`：允许没有 Referer 的请求，比如用户直接访问资源地址。
- `blocked`：允许 Referer 被代理或安全软件隐藏的请求。
- `server_names`：允许当前 server_name。
- `*.example.com`：允许指定域名及子域名。

### 替代处理

不一定只能返回 403，也可以返回默认图片：

```nginx
if ($invalid_referer) {
  rewrite ^ /assets/images/forbidden.png break;
}
```

也可以配合 CDN 的防盗链能力实现。

### 注意事项

- Referer 可以被伪造，防盗链不是强鉴权。
- 移动 App、隐私浏览器或代理环境可能没有 Referer。
- 重要资源应使用签名 URL、鉴权或临时链接。
- 防盗链规则要先灰度，避免误伤搜索引擎和合法业务入口。
:::

## 29、Nginx 如何做 IP 黑白名单
Nginx 可以用 `allow` 和 `deny` 指令实现 IP 访问控制，常用于后台入口、管理接口、内网资源和临时封禁。

::: details 详情
### 白名单配置

只允许指定 IP 访问：

```nginx
location /admin/ {
  allow 10.0.0.0/8;
  allow 192.168.1.10;
  deny all;

  proxy_pass http://admin_backend;
}
```

前面的 `allow` 命中后放行，最后的 `deny all` 拒绝其他来源。

### 黑名单配置

拒绝指定 IP：

```nginx
location / {
  deny 203.0.113.10;
  deny 203.0.113.0/24;
  allow all;

  proxy_pass http://app_backend;
}
```

### 匹配顺序

`allow` 和 `deny` 按配置顺序匹配。

一旦命中规则，就不再继续向下判断。

所以白名单通常写成：

```nginx
allow trusted_ip;
deny all;
```

### 代理场景

如果 Nginx 前面还有 CDN 或负载均衡，直接看到的可能是代理 IP。

这时要配合真实 IP 配置：

```nginx
set_real_ip_from 10.0.0.0/8;
real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

### 注意事项

- IP 黑白名单适合做入口限制，不适合替代登录鉴权。
- 真实 IP 配置只能信任自己的代理层。
- 动态封禁大量 IP 时，通常交给 WAF、防火墙或网关系统。
- 修改访问控制规则后要先用 `nginx -t` 校验。
:::

## 30、Nginx 499 状态码是什么
499 是 Nginx 自定义状态码，表示客户端在 Nginx 返回响应之前主动关闭了连接。它不是标准 HTTP 状态码，常出现在 access_log 中。

::: details 详情
### 常见原因

常见原因包括：

- 用户刷新页面或关闭浏览器。
- 前端请求超时后主动 abort。
- 移动端网络切换导致连接断开。
- 客户端网关或代理提前断开。
- 后端响应太慢，客户端等不及了。

### 和 504 的区别

`504 Gateway Timeout` 通常表示 Nginx 等后端响应超时。

`499` 表示客户端先断开连接。

也就是说，499 的直接触发方是客户端，504 的直接触发方是网关超时。

### 排查思路

可以从日志中观察请求耗时：

```nginx
log_format main '$remote_addr $request '
                '$status $request_time '
                '$upstream_status $upstream_response_time';
```

如果大量 499 的 `request_time` 很长，通常说明后端响应慢或接口超时设置不合理。

如果 `request_time` 很短，可能是客户端取消请求、页面重复请求或网络问题。

### 处理方式

- 优化后端接口耗时。
- 检查前端请求超时时间。
- 避免页面频繁重复触发同一接口。
- 调整 `proxy_read_timeout` 等超时配置。
- 对长耗时任务改为异步任务或轮询查询。

### 注意事项

- 499 不一定是服务端错误。
- 大量 499 仍然值得关注，因为它可能暴露用户等待时间过长。
- 排查时要结合 upstream 响应时间、客户端日志和链路追踪。
:::

## 31、Nginx 如何配置 HSTS
HSTS 是 HTTP Strict Transport Security，用来告诉浏览器后续访问该站点时强制使用 HTTPS。Nginx 可以通过 `Strict-Transport-Security` 响应头配置。

::: details 详情
### 基本配置

```nginx
server {
  listen 443 ssl http2;
  server_name example.com;

  add_header Strict-Transport-Security "max-age=31536000" always;
}
```

`max-age` 表示浏览器记住这个规则的时间，单位是秒。

### 包含子域名

如果希望所有子域名也强制 HTTPS：

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

这要求所有子域名都已经正确支持 HTTPS。

### preload

进一步可以配置：

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

`preload` 表示希望加入浏览器内置的 HSTS 预加载列表。

一旦加入预加载列表，用户首次访问前也会被强制使用 HTTPS。

### 为什么要加 always

`always` 表示即使响应是 4xx 或 5xx，也添加该响应头。

这样可以保证浏览器尽可能稳定地接收到 HSTS 策略。

### 注意事项

- 首次上线可以先设置较短的 `max-age`。
- 确认 HTTPS、证书续期和所有子域名都稳定后，再增加时间。
- `includeSubDomains` 和 `preload` 风险较高，不能随便开启。
- HSTS 只对浏览器有效，不能替代服务端 HTTP 到 HTTPS 的重定向。
:::
