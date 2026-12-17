# 捕获未处理的 Promise 拒绝（Rejection）

<br/><br/>

### 一段话简述

在现代 Node.js/Express 应用中，绝大多数代码都在 Promise 中运行——无论是在 `.then` 处理器、函数回调还是 `catch` 块中。令人意外的是，如果开发者忘记添加 `.catch` 子句，在这些地方抛出的错误并不会被 `uncaughtException` 事件处理器捕获，而是直接悄无声息地消失。较新版本的 Node 在出现未处理的拒绝（unhandled rejection）时会输出警告信息，虽然这有助于发现问题，但显然不是妥善的错误处理方式。最直接的解决方案是牢记在每个 Promise 调用链中都添加 `.catch` 子句，并将错误转发给集中式错误处理器。然而，仅靠开发者的自觉性来维系错误处理策略未免过于脆弱。因此，强烈建议配置一个优雅的兜底机制，即订阅 `process.on('unhandledRejection', callback)`——这样可以确保任何未在局部处理的 Promise 错误都能得到妥善处理。

<br/><br/>

### 代码示例：这些错误不会被任何错误处理器捕获（除非监听了 unhandledRejection）

```javascript
DAL.getUserById(1).then((johnSnow) => {
  // 这个错误会直接消失
  if(johnSnow.isAlive === false)
      throw new Error('ahhhh');
});
```

<br/><br/>

### 代码示例：捕获未处理及被拒绝的 Promise

<details>
<summary><strong>Javascript</strong></summary>

```javascript
process.on('unhandledRejection', (reason, p) => {
  // 捕获到一个未处理的 Promise rejection，
  // 既然下面已经配置了用于未处理错误的兜底处理器，
  // 直接将其抛出并交由它处理即可
  throw reason;
});

process.on('uncaughtException', (error) => {
  // 收到一个从未被处理过的错误，现在对其进行处理并决定是否需要重启进程
  errorManagement.handler.handleError(error);
  if (!errorManagement.handler.isTrustedError(error))
    process.exit(1);
});
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
process.on('unhandledRejection', (reason: string, p: Promise<any>) => {
  // 捕获到一个未处理的 Promise rejection，
  // 既然下面已经配置了用于未处理错误的兜底处理器，
  // 直接将其抛出并交由它处理即可
  throw reason;
});

process.on('uncaughtException', (error: Error) => {
  // 收到一个从未被处理过的错误，现在对其进行处理并决定是否需要重启进程
  errorManagement.handler.handleError(error);
  if (!errorManagement.handler.isTrustedError(error))
    process.exit(1);
});
```
</details>

<br/><br/>

### 博客引用：“只要有可能犯错，总有一天就会犯错”

摘自 James Nelson 的博客

 > 我们来测试一下你的理解。你认为下面哪几段代码会在控制台打印出错误？

```javascript
Promise.resolve('promised value').then(() => {
  throw new Error('error');
});

Promise.reject('error value').catch(() => {
  throw new Error('error');
});

new Promise((resolve, reject) => {
  throw new Error('error');
});
```

> 我不知道你怎么想，但我的答案是它们都会打印出错误。然而现实情况是，许多现代 JavaScript 环境对这三段代码都不会打印任何错误。人性的弱点在于，只要有可能犯错，迟早就会犯错。记住这一点，显然我们应该把系统设计得让失误造成的伤害尽可能小——这意味着默认就应该处理错误，而不是丢弃它们。
