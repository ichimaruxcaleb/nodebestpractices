# 集中处理错误，而非在中间件中处理

### 一段话简述

如果没有一个专门负责错误处理的对象，出现不一致的错误处理方式的概率就会大大增加：Web 请求中抛出的错误，可能会与启动阶段抛出的错误以及定时任务抛出的错误采用不同的处理逻辑，这会导致某些类型的错误得不到妥善处理。这个单一的错误处理器对象负责让错误可见，例如将其写入格式良好的日志系统、通过监控产品（如 [Prometheus](https://prometheus.io/)、[CloudWatch](https://aws.amazon.com/cloudwatch/)、[DataDog](https://www.datadoghq.com/) 和 [Sentry](https://sentry.io/)）上报指标，以及决定进程是否应当崩溃退出。大多数 Web 框架都提供了错误捕获中间件机制——一个常见错误就是把具体的错误处理代码直接写在这个中间件里。这样做会导致你无法在定时任务、消息队列订阅器以及未捕获异常（uncaught exceptions）等不同场景中复用同一个处理器。因此，错误中间件应当只负责捕获错误，并将其转发给集中式错误处理器。典型的错误处理流程如下：某个模块抛出错误 -> API 路由捕获错误 -> 将错误传递给负责捕获错误的中间件（或其他请求级错误捕获机制） -> 调用集中式错误处理器。

### 代码示例 – 典型的错误处理流程

<details>
<summary><strong>Javascript</strong></summary>

```javascript
// DAL 层，不在这里处理错误
DB.addDocument(newCustomer, (error, result) => {
  if (error)
    throw new Error('Great error explanation comes here', other useful parameters)
});

// API 路由代码，捕获同步和异步错误并转发给中间件
try {
  customerService.addNew(req.body).then((result) => {
    res.status(200).json(result);
  }).catch((error) => {
    next(error)
  });
}
catch (error) {
  next(error);
}

// 错误处理中间件，将处理逻辑委托给集中式错误处理器
app.use(async (err, req, res, next) => {
  await errorHandler.handleError(err, res); // 错误处理器会发送响应
});

process.on("uncaughtException", error => {
  errorHandler.handleError(error);
});

process.on("unhandledRejection", (reason) => {
  errorHandler.handleError(reason);
});
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
// DAL 层，不在这里处理错误
DB.addDocument(newCustomer, (error: Error, result: Result) => {
  if (error)
    throw new Error('Great error explanation comes here', other useful parameters)
});

// API 路由代码，捕获同步和异步错误并转发给中间件
try {
  customerService.addNew(req.body).then((result: Result) => {
    res.status(200).json(result);
  }).catch((error: Error) => {
    next(error)
  });
}
catch (error) {
  next(error);
}

// 错误处理中间件，将处理逻辑委托给集中式错误处理器
app.use(async (err: Error, req: Request, res: Response, next: NextFunction) => {
  await errorHandler.handleError(err, res);
});

process.on("uncaughtException", (error:Error) => {
  errorHandler.handleError(error);
});

process.on("unhandledRejection", (reason) => {
  errorHandler.handleError(reason);
});
```
</details>


### 代码示例 – 在专用对象中处理错误

<details>
<summary><strong>Javascript</strong></summary>

```javascript
module.exports.handler = new errorHandler();

function errorHandler() {
  this.handleError = async (error, responseStream) => {
    await logger.logError(error);
    await fireMonitoringMetric(error);
    await crashIfUntrustedErrorOrSendResponse(error, responseStream);
  };
}
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
class ErrorHandler {
  public async handleError(error: Error, responseStream: Response): Promise<void> {
    await logger.logError(error);
    await fireMonitoringMetric(error);
    await crashIfUntrustedErrorOrSendResponse(error, responseStream);
  };
}

export const handler = new ErrorHandler();
```
</details>


### 代码示例 – 反模式：在中间件中直接处理错误

<details>
<summary><strong>Javascript</strong></summary>

```javascript
// 中间件直接处理了错误，那定时任务和测试中的错误由谁来处理？
app.use((err, req, res, next) => {
  logger.logError(err);
  if (err.severity == errors.high) {
    mailer.sendMail(configuration.adminMail, 'Critical error occured', err);
  }
  if (!err.isOperational) {
    next(err);
  }
});
```
</details>


<details>
<summary><strong>Typescript</strong></summary>

```typescript
// 中间件直接处理了错误，那定时任务和测试中的错误由谁来处理？
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  logger.logError(err);
  if (err.severity == errors.high) {
    mailer.sendMail(configuration.adminMail, 'Critical error occured', err);
  }
  if (!err.isOperational) {
    next(err);
  }
});
```
</details>

 ### 图解：错误处理参与者与流程
![alt text](../../assets/images/error-handling-flow.png "Error handling flow")


### 博客引用：“有时底层除了把错误传播给调用方外做不了任何有意义的事”

摘自 Joyent 博客，在关键词“Node.js error handling”搜索排名第 1

> …你可能会在调用栈的多个层级上重复处理同一个错误。之所以会发生这种情况，是因为底层除了把错误传播给调用方之外，无法做出任何有意义的处理，而调用方又继续向上传播给它的调用方，依此类推。通常只有最顶层的调用方才知道恰当的应对措施是什么——无论是重试操作、向用户报错，还是采取其他处理方式。但这并不意味着你应该把所有错误都汇报给同一个顶层回调函数，因为那个回调函数本身并不知道错误是在什么上下文中发生的…

### 博客引用：“单独处理每一个错误会导致大量重复代码”

摘自 JS Recipes 博客，在关键词“Node.js error handling”搜索排名第 17

> ……仅在 Hackathon Starter 的 `api.js` 控制器中，就出现了超过 79 处错误对象。如果单独处理每一个错误，将会造成海量的代码重复。你能做的次优且非常实用的选择，就是将所有错误处理逻辑委托给一个 Express 中间件…

### 博客引用：“数据库代码中不应该出现 HTTP 错误”

摘自 Daily JS 博客，在关键词“Node.js error handling”搜索排名第 14

> ……你应该在错误对象中设置实用的属性，并且保持这些属性的用法一致。此外，不要把不同层级的关注点混为一谈：数据库代码中不应该出现 HTTP 错误。对于浏览器端开发者而言也是如此：Ajax 错误可以出现在与服务器通信的代码中，但不应出现在处理 Mustache 模板的代码里…
