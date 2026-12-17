# 防止不安全的重定向

### 一段话解释

在 Node.js 和/或 Express 中实现重定向时，务必在服务端执行输入校验。
如果攻击者发现你没有校验来自外部、由用户提供的输入，他们就可能通过在论坛、社交媒体和其他公共场所发布特制链接来利用这一漏洞，诱导用户点击。

示例：使用用户输入的不安全 Express 重定向
```javascript
const express = require('express');
const app = express();

app.get('/login', (req, res, next) => {

  if (req.session.isAuthenticated()) {
    res.redirect(req.query.url);
  }

}); 
```

避免不安全重定向的建议修复方案是不要依赖用户输入。如果必须使用用户输入，可以使用安全重定向白名单来避免暴露漏洞。

示例：安全重定向白名单
```javascript
const whitelist = { 
  'https://google.com': 1 
};

function getValidRedirect(url) { 
    // 检查 url 是否以单个斜杠开头
  if (url.match(/^\/(?!\/)/)) { 
    // 拼接我们的域名以确保安全
    return 'https://example.com' + url; 
  } 
    // 否则对照白名单进行检查
  return whitelist[url] ? url : '/'; 
}

app.get('/login', (req, res, next) => {

  if (req.session.isAuthenticated()) {
    res.redirect(getValidRedirect(req.query.url));
  }

}); 
```


### 其他博主的观点

摘自 [NodeSwat](https://blog.nodeswat.com/unvalidated-redirects-b0a2885720db) 的博客：
> 幸运的是，缓解这一漏洞的方法非常直接——不要将未经校验的用户输入作为重定向的依据。

摘自 [Hailstone](https://blog.hailstone.io/how-to-prevent-unsafe-redirects-in-node-js/) 的博客：
> 然而，如果服务端重定向逻辑不校验传入 url 参数的数据，你的用户最终可能会跳转到一个看起来与你的网站一模一样（examp1e.com），但实际上服务于网络犯罪黑客的网站！

