# 创建运维端点

<br/><br/>

### 一段话解释

运维端点（maintenance endpoint）是一个内置在应用代码中的高安全性 HTTP API，供运维或生产团队用于监控和暴露维护功能。例如，它可以返回进程的堆转储（heap dump，即内存快照）、报告是否存在内存泄漏，甚至允许直接执行 REPL 命令。当常规的 DevOps 工具（监控产品、日志系统等）无法采集某些特定类型的信息，或者你未采购/部署这类工具时，就需要这样一个端点。黄金法则是使用专业的外部工具来监控和维护生产环境，因为它们通常更健壮、更准确。话虽如此，通用工具仍有可能无法提取专属于 Node.js 或你当前应用的特定信息——例如，如果你想在 GC 刚完成一个周期的瞬间生成内存快照，许多 npm 库都能轻松实现，但常见的监控工具往往缺乏这一功能。务必将该端点设为私有，并仅限管理员访问，因为它很容易成为 DDoS 攻击的目标。

<br/><br/>

### 代码示例：通过代码生成堆转储

```javascript
const heapdump = require('heapdump');

// 检查请求是否已获授权
function isAuthorized(req) {
    // ...
}

router.get('/ops/heapdump', (req, res, next) => {
    if (!isAuthorized(req)) {
        return res.status(403).send('You are not authorized!');
    }

    logger.info('About to generate heapdump');

    heapdump.writeSnapshot((err, filename) => {
        console.log('heapdump file is ready to be sent to the caller', filename);
        fs.readFile(filename, 'utf-8', (err, data) => {
            res.end(data);
        });
    });
});
```

<br/><br/>

### 推荐资源

[让你的 Node.js 应用做好生产准备（幻灯片）](http://naugtur.pl/pres3/node2prod)

▶ [让你的 Node.js 应用做好生产准备（视频）](https://www.youtube.com/watch?v=lUsNne-_VIk)

![Getting your Node.js app production ready](../../assets/images/createmaintenanceendpoint1.png "Getting your Node.js app production ready")
