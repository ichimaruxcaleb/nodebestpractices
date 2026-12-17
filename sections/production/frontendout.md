# 将前端资源从 Node.js 中剥离出去

<br/><br/>

### 一段话解释

在传统的 Web 应用中，后端会直接向浏览器提供前端页面和图像资源；在 Node.js 生态里，一种非常常见的做法是使用 Express 的静态文件中间件将静态资源下发给客户端。**但是**——Node.js 并不是传统意义上的 Web 服务器，它采用单线程模型，并不适合同时向大量客户端传输大量文件。相反，你应该考虑使用针对这类任务做了大量优化、吞吐量更高的反向代理（例如 Nginx、HAProxy）、云存储或 CDN（例如 AWS S3、Azure Blob Storage 等）。以 Nginx 这类专用组件为例，它在文件系统和网卡之间建立了直接钩子（hook），并采用多线程方式来最大限度减少多请求之间的相互干扰。

理想方案通常有以下两种形式：

1. 使用反向代理——静态文件依然紧挨着你的 Node.js 应用存放，只是将指向静态文件目录的请求交由前置在 Node.js 应用前的代理服务器（如 Nginx）来处理。采用这种方式时，你的 Node.js 应用仍负责部署静态文件，但不负责对外提供访问服务。前端同事也会很喜欢这种方案，因为它避免了前端触发跨域请求（CORS）。

2. 使用云存储——静态文件**不再**属于 Node.js 应用内容的一部分，而是被上传到 AWS S3、Azure Blob Storage 或其他专为静态资源分发而生的类似服务中。采用这种方式时，Node.js 应用既不负责部署静态文件，也不负责提供访问服务，从而在 Node.js 与前端之间实现了彻底解耦——本来这两部分通常也是由不同团队负责维护的。

<br/><br/>

### 配置示例：用于提供静态文件服务的典型 Nginx 配置

```nginx
# 配置 gzip 压缩
gzip on;
keepalive 64;

# 定义 Web 服务器
server {
listen 80;
listen 443 ssl;

# 处理静态内容
location ~ ^/(images/|img/|javascript/|js/|css/|stylesheets/|flash/|media/|static/|robots.txt|humans.txt|favicon.ico) {
root /usr/local/silly_face_society/node/public;
access_log off;
expires max;
}
```

<br/><br/>

### 其他博客的观点

摘自 [StrongLoop](https://strongloop.com/strongblog/best-practices-for-express-in-production-part-two-performance-and-reliability/) 的博客：

> ……在开发环境中，你可以使用 [res.sendFile()](http://expressjs.com/4x/api.html#res.sendFile) 来提供静态文件。但不要在生产环境中这样做，因为该函数每次处理文件请求都必须从文件系统读取内容，这会带来显著延迟并影响应用的整体性能。需要注意的是，`res.sendFile()` 底层并没有使用 `sendfile` 系统调用（使用它能大幅提升效率）。作为替代，你应该使用专门针对 Express 应用文件服务优化过的 `serve-static` 中间件（或同类方案）。而更好的选择，是使用反向代理来提供静态文件服务；更多信息请参见“使用反向代理”……

<br/><br/>
