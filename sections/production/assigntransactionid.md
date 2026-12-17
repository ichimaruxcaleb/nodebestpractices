# 为每条日志语句分配“TransactionId”

<br/><br/>

### 一段话说明

典型的日志就像一个汇集了所有组件和请求日志记录的大仓库。一旦发现某条可疑日志或错误，要想匹配出属于同一个具体流程（例如用户“John”尝试购买商品）的其他日志就会变得非常棘手。在微服务环境中，一个请求/事务往往横跨多台主机，这使得问题更加关键也更具挑战性。要解决这一问题，可以为来自同一个请求的所有日志条目分配一个唯一的事务标识符（TransactionId），这样当你发现某一行日志时，只需复制该 ID 就能检索出具有相同事务 ID 的所有日志。不过在 Node 中实现这一点并不直接，因为单线程要同时服务所有请求——可以考虑使用能够在请求级别对数据进行分组的库（参见下一部分的代码示例）。在调用其他微服务时，可以通过诸如 `"x-transaction-id"` 之类的 HTTP 请求头传递该事务 ID，以保持同一上下文。

<br/>

### 代码示例：使用 [async-local-storage](https://nodejs.org/api/async_hooks.html#async_hooks_class_asynclocalstorage) 在请求函数之间以及服务之间共享 TransactionId

 **什么是 async-local-storage？** 你可以将其视为线程本地存储（Thread Local Storage）在 Node 中的替代方案。
 它本质上是用于 Node 中异步调用链的存储机制。你可以点击[这里](https://www.freecodecamp.org/news/async-local-storage-nodejs/)了解更多信息。

```javascript
const express = require('express');
const { AsyncLocalStorage } = require('async_hooks');
const uuid = require('uuid/v4');

const asyncLocalStorage = new AsyncLocalStorage();

// 设置传入请求的 TransactionId
const transactionIdMiddleware = (req, res, next) => {
    // asyncLocalStorage.run 的第一个参数用于初始化存储状态，第二个参数是可以访问该存储的函数
    asyncLocalStorage.run(new Map(), () => {
        // 尝试从请求头提取 TransactionId，若不存在则生成一个新的
        const transactionId = req.headers['transactionId'] || uuid();

        // 将 TransactionId 存入 store
        asyncLocalStorage.getStore().set('transactionId', transactionId);
        
        // 在回调函数内部调用 next()，确保后续所有中间件都在同一个 AsyncLocalStorage 上下文中运行
        next();
    });
};

const app = express();
app.use(transactionIdMiddleware);

// 设置传出请求的 TransactionId
app.get('/', (req, res) => {
    // 一旦在中间件中初始化了 TransactionId，就可以在请求流程的任意位置读取它
    const transactionId = asyncLocalStorage.getStore().get('transactionId');

    try {
        // 将 TransactionId 添加到请求头，以便传递给下游服务
        const response = await axios.get('https://externalService.com/api/getAllUsers', headers: {
        'x-transaction-id': transactionId
        });
    } catch (err) {
        // 错误会被传递给错误处理中间件，无需手动透传 TransactionId
        next(err);
    }

    logger.info('externalService was successfully called with TransactionId header');

    res.send('OK');
});

// 错误处理中间件调用 logger
app.use(async (err, req, res, next) => {
    await logger.error(err);
});

// logger 现在可以为每条日志附加 TransactionId，从而使同一请求的日志具有相同的值
class logger {
    error(err) {
        console.error(`${err} ${asyncLocalStorage.getStore().get('transactionId')}`);
    }

    info(message) {
        console.log(`${message} ${asyncLocalStorage.getStore().get('transactionId')}`);
    }
}
```
<br/>

<details>
<summary><strong>代码示例：使用辅助库简化语法</strong></summary>

使用 [cls-rtracer](https://www.npmjs.com/package/cls-rtracer)（一个基于 async-local-storage 构建的库，提供 Express 与 Koa 中间件以及 Fastify 与 Hapi 插件）在当前请求的函数间共享 TransactionId

```javascript
const express = require('express');
const rTracer = require('cls-rtracer');

const app = express();

app.use(rTracer.expressMiddleware());

app.get('/getUserData/{id}', async (req, res, next) => {
    try {
        const user = await usersRepo.find(req.params.id);

        // 在 logger 内部即可直接获取 TransactionId，无需手动传参
        logger.info(`user ${user.id} data was fetched successfully`);

        res.json(user);
    } catch (err) {
        // 将错误传递给中间件
        next(err);
    }
})

// 错误处理中间件调用 logger
app.use(async (err, req, res, next) => {
    await logger.error(err);
});

// logger 现在可以为每条日志附加 TransactionId，从而使同一请求的日志具有相同的值
class logger {
    error(err) {
        console.error(`${err} ${rTracer.id()}`);
    }
    
    info(message) {
        console.log(`${message} ${rTracer.id()}`);
    }
}
```
<br/>

在微服务之间共享 TransactionId

```javascript
// 只需覆盖默认中间件配置，cls-tracer 即可将 TransactionId 写入服务传出请求的请求头，并从传入请求头中提取 TransactionId
app.use(rTracer.expressMiddleware({
    // 将 TransactionId 添加到请求头
    echoHeader: true,
    // 读取请求头中的 TransactionId
    useHeader: true,
    // TransactionId 请求头名称
    headerName: 'x-transaction-id'
}));

const axios = require('axios');

// 现在外部服务会自动在请求头中收到当前的 TransactionId
const response = await axios.get('https://externalService.com/api/getAllUsers');
```
</details>
<br/>

**注意：使用 async-local-storage 有两点限制：**
1. 需要 Node v.14 及以上版本。
2. 它基于 Node 中名为 `async_hooks` 的底层机制，目前仍处于实验阶段，因此你可能会担心性能问题。即便存在性能损耗，通常也微乎其微，但仍应结合自身业务情况加以权衡。

<br/>

<details>
<summary><strong>代码示例——不依赖 async-local-storage 的典型 Express 配置</strong></summary>

```javascript
// 收到新请求时，开启一个新的隔离上下文并设置事务 ID。以下示例使用 npm 库 continuation-local-storage 来隔离请求

const { createNamespace } = require('continuation-local-storage');
const session = createNamespace('my session');

router.get('/:id', (req, res, next) => {
    session.set('transactionId', 'some unique GUID');
    someService.getById(req.params.id);
    logger.info('Starting now to get something by id');
});

// 现在任何其他服务或组件都可以访问按请求隔离的上下文数据
class someService {
    getById(id) {
        logger.info('Starting to get something by id');
        // 其他业务逻辑写在这里
    }
}

// logger 现在可以为每条日志附加事务 ID，从而使同一请求的日志具有相同的值
class logger {
    info (message) {
        console.log(`${message} ${session.get('transactionId')}`);
    }
}
```
</details>

<br/><br/>

### 正例：带有 TransactionId 的日志——可作为过滤条件，仅查看单个请求流程
![alt text](https://i.ibb.co/YjJwgbN/logs-with-transaction-id.jpg "Logs with transaction id")
<br/><br/>

### 反例：没有 TransactionId 的日志——无法通过过滤查看单个流程，你必须自己在周围所有的“噪音”中分辨哪些日志是相关的
![alt text](https://i.ibb.co/PFgVNfn/logs-withtout-transaction-id.jpg "Logs with transaction id")

<br/><br/>

### 博客引用：“关联 ID（Correlation ID）的概念很简单：它是一个在给定事务的所有请求、消息和响应中共用的值。凭借这份简单，你能获得强大的追踪能力。”

摘自 [rapid7](https://blog.rapid7.com/2016/12/23/the-value-of-correlation-ids/)

> 在过去，事务行为发生在单个域内并按步骤依次执行，追踪请求与响应的行为是件很简单的事。然而如今，发往某个特定域的一个请求，可能会触发从起始域发往其他域的大量后续异步请求。举个例子，你向 Expedia 发送了一个请求，但在后台，Expedia 会将你的请求作为消息转发给消息代理（message broker），随后该消息会被酒店、航空公司和租车机构分别消费，而它们也会以异步方式返回响应。于是问题来了：当你的一个请求被传递到众多处理方之间时，我们该如何追踪这笔事务？答案就是：使用关联 ID（Correlation ID）。
