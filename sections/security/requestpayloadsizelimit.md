# 使用反向代理或中间件限制请求载荷大小

### 一句话解析

解析请求体（例如 JSON 编码的载荷）是一项相当耗费性能的操作，对于较大的请求尤为如此。
在 Web 应用中处理入站请求时，应当限制其载荷（payload）的大小。如果不对请求体/载荷大小加以限制，入站请求可能会导致应用性能急剧下降，甚至因拒绝服务（DoS）中断或其他意外副作用而崩溃。
许多主流的请求体解析中间件方案（例如 Express 已内置的 `body-parser` 包）都提供了用于限制请求载荷大小的选项，使开发者能够轻松实现这一功能。如果你的反向代理或 Web 服务器软件支持，也可以直接在其中配置请求体大小限制。以下是使用 `express` 和/或 `nginx` 限制请求大小的示例。

### `express` 示例代码

```javascript
const express = require('express');

const app = express();

app.use(express.json({ limit: '300kb' })); // body-parser 默认的请求体大小限制为 100kb

// 包含 json 请求体的请求
app.post('/json', (req, res) => {

    // 检查请求载荷的 content-type 是否为 json，因为 body-parser 不会主动校验 content-type
    if (!req.is('json')) {
        return res.sendStatus(415); // -> 若请求不包含 JSON 请求体，则返回 Unsupported Media Type（415）
    }

    res.send('Hooray, it worked!');
});

app.listen(3000, () => console.log('Example app listening on port 3000!'));
```

🔗 [**Express 关于 express.json() 的文档**](http://expressjs.com/en/4x/api.html#express.json)

### `nginx` 示例配置

```nginx
http {
    ...
    # 将所有入站请求的请求体大小限制为 1 MB
    client_max_body_size 1m;
}

server {
    ...
    # 将此特定 server 块下的入站请求体大小限制为 1 MB
    client_max_body_size 1m;
}

location /upload {
    ...
    # 将此路由下的入站请求体大小限制为 1 MB
    client_max_body_size 1m;
}
```

🔗 [**Nginx 关于 client_max_body_size 的文档**](http://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)
