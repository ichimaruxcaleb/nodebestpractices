# 使用负载均衡器或中间件限制并发请求

### 一段话解释

应在应用中实施限流（Rate Limiting），以保护 Node.js 应用不被同时涌入的大量请求压垮。限流最好交由专门的服务（例如 nginx）来执行，不过也可以通过 [rate-limiter-flexible](https://www.npmjs.com/package/rate-limiter-flexible) 包来实现，或者针对 Express.js 应用使用 [express-rate-limiter](https://www.npmjs.com/package/express-rate-limit) 等中间件。

  ### 代码示例：使用 [rate-limiter-flexible](https://www.npmjs.com/package/rate-limiter-flexible) 的纯 Node.js 应用

  ```javascript
 const http = require('http');
 const IoRedis = require('ioredis');
 const { RateLimiterRedis } = require('rate-limiter-flexible');
 
 const redisClient = new IoRedis({ enableOfflineQueue: false });

 // 每秒最多 20 次请求
 const rateLimiter = new RateLimiterRedis({
   storeClient: redisClient,
   points: 20,
   duration: 1,
   blockDuration: 2, // 如果每秒消耗超过 20 个点数，则封禁 2 秒
 });

 http.createServer(async (req, res) => {
    try {
    const rateLimiterRes = await rateLimiter.consume(req.socket.remoteAddress);
    // 在此处编写应用逻辑

    res.writeHead(200);
    res.end();
    } catch {
    res.writeHead(429);
    res.end('Too Many Requests');
    }
 })
   .listen(3000);
 ```

你可以在[文档中找到更多示例](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example)。

### 代码示例：针对特定路由的 Express 限流中间件

使用 [express-rate-limiter](https://www.npmjs.com/package/express-rate-limit) npm 包

```javascript
const RateLimit = require('express-rate-limit');
// 若应用位于代理之后，此设置至关重要，可确保客户端 IP 正确传递给 req.ip
app.enable('trust proxy'); 
 
const apiLimiter = new RateLimit({
  windowMs: 15*60*1000, // 15 分钟
  max: 100,
});
 
// 仅对以 /user/ 开头的请求生效
app.use('/user/', apiLimiter);
```

### 其他博主的观点

摘自 [NGINX 博客](https://www.nginx.com/blog/rate-limiting-nginx/)：
> 限流可用于安全防护，例如减缓暴力破解密码的攻击速度。通过将传入请求速率限制在真实用户的典型水平，它有助于抵御 DDoS 攻击，并（结合日志记录）识别出成为攻击目标的 URL。更普遍地说，它用于保护上游应用服务器免于同时被过多的用户请求压垮。
