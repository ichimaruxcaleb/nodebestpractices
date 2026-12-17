# 向客户端隐藏错误详情

### 一段话解释

在生产环境中应避免向客户端暴露应用的错误详情，因为这可能会泄露服务器文件路径、所使用的第三方模块以及应用内部工作流等敏感信息，从而被攻击者利用。
Express 自带一个内置错误处理器，负责处理应用中可能遇到的任何错误。这个默认的错误处理中间件函数会被添加到中间件函数栈的末尾。
如果你将错误传递给 `next()` 且没有在自定义错误处理器中处理它，Express 内置错误处理器就会接管并将错误连同堆栈跟踪（stack trace）一起返回给客户端。当 `NODE_ENV` 设置为 `development` 时会出现这种行为；而当 `NODE_ENV` 设置为 `production` 时，则不会返回堆栈跟踪，仅返回 HTTP 响应状态码。

### 代码示例：Express 错误处理器

```javascript
// 生产环境错误处理器
// 不向用户泄露堆栈跟踪
app.use((err, req, res, next) => {
    res.status(err.status || 500);
    res.render('error', {
        message: err.message,
        error: {}
    });
});
```

### 延伸阅读

🔗 [Express.js 错误处理文档](https://expressjs.com/en/guide/error-handling.html)
