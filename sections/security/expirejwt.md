# 支持 JWT 黑名单机制

### 一段话解释

从设计上讲，JWT（JSON Web Token）是完全无状态的，因此一旦签发方签署了有效令牌，应用就可以将其验证为真实有效。这会带来一个安全隐患：如果令牌泄露，只要签发方提供的签名与应用的预期一致，该签名就会持续有效，导致泄露的令牌仍可被使用且无法吊销。
因此，在使用 JWT 进行身份验证时，应用应当维护一份已过期或已吊销令牌的黑名单，以便在需要吊销令牌时保障用户安全。

### `express-jwt-blacklist` 示例

下面是在使用 `express-jwt` 的 Node.js 项目中集成 `express-jwt-blacklist` 的示例。请注意，切勿使用 `express-jwt-blacklist` 的默认存储设置（内存缓存），而应使用 Redis 等外部存储，以便在多个 Node.js 进程之间同步吊销令牌。

```javascript
const jwt = require('express-jwt');
const blacklist = require('express-jwt-blacklist');

blacklist.configure({
  tokenId: 'jti',
  strict: true,
  store: {
    type: 'memcached',
    host: '127.0.0.1',
    port: 11211,
    keyPrefix: 'mywebapp:',
    options: {
      timeout: 1000
    }
  }
});

app.use(jwt({
  secret: 'my-secret',
  isRevoked: blacklist.isRevoked
}));

app.get('/logout', (req, res) => {
  blacklist.revoke(req.user)
  res.sendStatus(200);
});
```

### 其他博主的观点

摘自 [Marc Busqué](http://waiting-for-dev.github.io/blog/2017/01/25/jwt_secure_usage/) 的博客：
> ……在 JWT 之上增加一层吊销机制，即便这意味着会失去其无状态特性。
