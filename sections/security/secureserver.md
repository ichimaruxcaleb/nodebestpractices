# 使用 HTTPS 加密客户端与服务器之间的连接

<br/><br/>


### 一段话解释

使用如 [Let'sEncrypt](https://letsencrypt.org/)（一家提供__免费__ SSL/TLS 证书的证书颁发机构）等服务，可以帮助加密你的应用通信。像 [Express](http://expressjs.com/) 这样的 Node.js 框架（基于核心模块 `https`）支持 SSL/TLS，只需几行代码即可实现。

你也可以在反向代理层配置 SSL/TLS，例如 [NGINX](http://nginx.org/en/docs/http/configuring_https_servers.html) 或 HAProxy。

<br/><br/>

### 代码示例 – 在 Express 框架中启用 SSL/TLS

```javascript
const express = require('express');
const https = require('https');
const app = express();
const options = {
    // 应根据你的实际环境修改证书路径
    cert: fs.readFileSync('./sslcert/fullchain.pem'),
    key: fs.readFileSync('./sslcert/privkey.pem')
};
https.createServer(options, app).listen(443);
```

<br/><br/>
