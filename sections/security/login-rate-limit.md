# 防止针对身份认证的暴力破解攻击

### 一句话解析

如果像 `/login` 或 `/admin` 这类高权限路由未设置速率限制而直接暴露在外，应用程序就会面临密码字典暴力破解攻击的风险。采用限流策略来限制对这类路由的请求，可以根据请求属性（如 IP）或请求体参数（如用户名/电子邮箱地址）限制允许的尝试次数，从而有效阻止此类攻击得逞。

### 代码示例：按用户名与 IP 组合统计连续失败的认证尝试次数，并按 IP 地址统计总失败次数

使用 [rate-limiter-flexible](https://www.npmjs.com/package/rate-limiter-flexible) npm 包。

创建两个限流器：
1. 第一个限流器统计连续失败次数，按用户名与 IP 组合最多允许 10 次失败。
2. 第二个限流器在每天失败 100 次后，将该 IP 地址封禁一天。

```javascript
const maxWrongAttemptsByIPperDay = 100;
const maxConsecutiveFailsByUsernameAndIP = 10;

const limiterSlowBruteByIP = new RateLimiterRedis({
  storeClient: redisClient,
  keyPrefix: 'login_fail_ip_per_day',
  points: maxWrongAttemptsByIPperDay,
  duration: 60 * 60 * 24,
  blockDuration: 60 * 60 * 24, // 每天错误尝试达到 100 次后封禁 1 天
});

const limiterConsecutiveFailsByUsernameAndIP = new RateLimiterRedis({
  storeClient: redisClient,
  keyPrefix: 'login_fail_consecutive_username_and_ip',
  points: maxConsecutiveFailsByUsernameAndIP,
  duration: 60 * 60 * 24 * 90, // 自首次失败起将次数保存 90 天
  blockDuration: 60 * 60, // 封禁 1 小时
});
```

完整示例请参见 [rate-limiter-flexible 包的 Wiki](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#login-endpoint-protection)。

### 其他博主的观点

摘自 [Liran Tal](https://leanpub.com/nodejssecurity) 所著《Essential Node.js Security》一书：
> 攻击者可能会发起暴力破解攻击，通过 POST 请求或你开放的其他 RESTful API，向 REST 端点发送大量用户名/密码组合。这种字典攻击非常直接且容易实施，并且可能会针对登录之外的 API 其他部分或页面路由发起。
