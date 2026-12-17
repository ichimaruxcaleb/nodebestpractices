# 将所有可能的工作（例如静态资源、gzip 压缩）交给反向代理

<br/><br/>

### 一段话解释

在使用 Express 时，人们很容易照搬惯例，直接用它丰富的中间件来处理各类网络任务，例如静态文件服务、gzip 压缩编码、请求限流、SSL 终结（SSL termination）等。但这会严重拖垮性能——由于 Node.js 采用单线程模型，这类任务会让 CPU 长时间处于繁忙状态（请记住，Node.js 的执行模型针对的是短耗时任务或异步 I/O 任务）。更好的做法是交给专精网络任务的专业工具——最常用的是 Nginx 和 HAProxy，各大云厂商也都在使用它们来减轻 Node.js 进程的入站流量负载。

<br/><br/>

### Nginx 配置示例：使用 Nginx 压缩服务端响应

```nginx
# 配置 gzip 压缩
gzip on;
gzip_comp_level 6;
gzip_vary on;

# 配置上游服务器（upstream）
upstream myApplication {
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
    keepalive 64;
}

# 定义 Web 服务器
server {
    # 配置监听端口、SSL 及错误页面
    listen 80;
    listen 443 ssl;
    ssl_certificate /some/location/sillyfacesociety.com.bundle.crt;
    error_page 502 /errors/502.html;

    # 处理静态内容
    location ~ ^/(images/|img/|javascript/|js/|css/|stylesheets/|flash/|media/|static/|robots.txt|humans.txt|favicon.ico) {
    root /usr/local/silly_face_society/node/public;
    access_log off;
    expires max;
}
```

<br/><br/>

### 其他博客的观点

* 摘自 [Mubaloo](http://mubaloo.com/best-practices-deploying-node-js-applications) 的博客：
> ……人们很容易掉进这个陷阱——你看到像 Express 这样的包，心想“太棒了！我们开始吧”——于是埋头写代码，做出了一个能满足你需求的应用。这非常出色，老实说，你已经赢下了这场战役的大半。但如果你把应用上传到服务器并让它直接监听 HTTP 端口，你就会输掉整场战争，因为你忘了一件极其关键的事：Node 并不是一个 Web 服务器。**一旦有任何规模的流量涌入你的应用，你就会发现各种问题接踵而至：连接被丢弃、资源停止响应，最坏的情况下服务器直接崩溃。你所做的，是试图让 Node 去处理那些经过实战检验的成熟 Web 服务器本就非常擅长的复杂工作。何必重复造轮子呢？**
> **哪怕只是处理一个请求、一张图片，别忘了这部分被占用的内存本可以用于读取数据库或处理复杂业务逻辑等重要任务；你为什么要为了图方便而自废武功呢？**

* 摘自 [Argteam](http://blog.argteam.com/coding/hardening-node-js-for-production-part-2-using-nginx-to-avoid-node-js-load) 的博客：
> 尽管 Express.js 通过某些 Connect 中间件内置了静态文件处理能力，但你绝不应在生产环境使用它。**Nginx 在处理静态文件方面表现得要好得多，能够防止非动态内容的请求阻塞我们的 Node 进程**……
