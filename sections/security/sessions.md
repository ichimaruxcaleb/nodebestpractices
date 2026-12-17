# 修改会话中间件的默认配置

<br/><br/>


### 一段话解释

许多流行的会话中间件在开箱即用时，并未启用符合最佳实践的安全 Cookie 设置。对这些默认配置进行调整，可以减少诸如会话劫持（session hijacking）和会话识别（session identification）等攻击威胁，从而为用户和应用提供更强的保护。

最常被保留为默认值的设置是会话名称 `name` —— 在 `express-session` 中默认为 `connect.sid`。攻击者可以利用这一信息识别 Web 应用底层所使用的框架以及特定模块的已知漏洞。将此值修改为非默认值，可以增加攻击者判断系统所用会话机制的难度。

此外，在 `express-session` 中，`cookie.secure` 选项的默认值为 `false`。将其修改为 `true` 可以限制 Cookie 仅通过 HTTPS 传输，从而有效防范中间人攻击（man-in-the-middle）。

<br/><br/>


### 代码示例：设置安全的 Cookie 选项

```javascript
// 使用 express-session 中间件
app.use(session({  
  secret: 'youruniquesecret', // 用于对存储在 Cookie 中的 session ID 进行签名的密钥字符串
  name: 'youruniquename', // 设置唯一名称以替换默认的 connect.sid
  cookie: {
    httpOnly: true, // 禁止客户端脚本读取 Cookie，降低 XSS 攻击风险
    secure: true, // 仅通过 HTTPS 发送 Cookie
    maxAge: 60000*60*24 // 设置 Cookie 的过期时间（单位：毫秒）
  }
}));
```

<br/><br/>


### 其他博主的观点

摘自 [NodeSource 博客](http://nodesource.com/blog/nine-security-tips-to-keep-express-from-getting-pwned/)：
> ...Express 的默认 Cookie 设置安全性并不高。可以手动收紧这些配置，从而同时提升应用和用户的安全性。*

<br/><br/>
