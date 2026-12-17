# 保持无状态，几乎每天都可以销毁并重建服务器

<br/><br/>

### 一段话解释

你是否遇到过这样的严重线上问题：某台服务器缺少了某些配置或数据？这通常是因为应用不必要地依赖了某个未包含在部署包中的本地资源。许多成熟的产品会把服务器视作“凤凰”——周期性地销毁并浴火重生，且不会造成任何业务损伤。换句话说，服务器只是一段时间内运行你代码的硬件载体，之后就会被替换。
这种做法能够：

- 通过动态增减服务器实现弹性扩缩容，而不会产生任何副作用。
- 简化运维工作，无需再逐台排查和评估每台服务器的状态。

<br/><br/>

### 代码示例：反面模式

```javascript
// 典型错误 1：将用户上传的文件保存在服务器本地
const multer = require('multer'); // 用于处理 multipart 文件上传的 Express 中间件
const upload = multer({ dest: 'uploads/' });

app.post('/photos/upload', upload.array('photos', 12), (req, res, next) => {});

// 典型错误 2：将认证会话（passport）存储在本地文件或内存中
const FileStore = require('session-file-store')(session);
app.use(session({
    store: new FileStore(options),
    secret: 'keyboard cat'
}));

// 典型错误 3：将信息保存在全局对象上
Global.someCacheLike.result = { somedata };
```

<br/><br/>

### 其他博客的观点

摘自 [Martin Fowler](https://martinfowler.com/bliki/PhoenixServer.html) 的博客：
> ……有一天我幻想着创办一项面向运维的认证服务。认证考核的方式是：我和一位同事走进公司的数据中心，拿着棒球棒、电锯和水枪去破坏核心生产服务器。评分标准取决于运维团队需要多长时间才能把所有应用重新恢复运行。这听起来像个荒唐的幻想，但其中蕴含着真知灼见。虽然你应该收起棒球棒，但定期在虚拟层面“烧毁”你的服务器是个好主意。服务器就应该像凤凰一样，定期从灰烬中重生……

<br/><br/>
