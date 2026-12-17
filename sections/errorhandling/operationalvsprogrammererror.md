# 区分操作错误（Operational Error）与程序员错误（Programmer Error）

### 一段话解释

区分以下两种错误类型将最大程度减少应用的停机时间，并帮助你避免各种离奇的 Bug：操作错误（Operational errors）是指你清楚发生了什么以及影响范围的情况——例如，由于网络连接问题导致对某个 HTTP 服务的请求失败。另一方面，程序员错误（Programmer errors）是指你完全不知道原因、甚至不知道错误从何而来的情况——例如某段代码试图读取一个 `undefined` 值，或者数据库连接池发生内存泄漏。操作错误相对容易处理——通常记录错误日志就足够了。而一旦出现程序员错误，情况就会变得棘手：应用可能已经处于不一致的状态，此时最好的做法莫过于优雅地重启。

### 代码示例 —— 将错误标记为操作错误（受信任错误）

<details>
<summary><strong>Javascript</strong></summary>

```javascript
// 将错误对象标记为操作错误
const myError = new Error('How can I add new product when no value provided?');
myError.isOperational = true;

// 或者如果你使用了集中式的错误工厂（更多示例请参阅“仅使用内置 Error 对象”这一条）
class AppError {
  constructor (commonType, description, isOperational) {
    Error.call(this);
    Error.captureStackTrace(this);
    this.commonType = commonType;
    this.description = description;
    this.isOperational = isOperational;
  }
};

throw new AppError(errorManagement.commonErrors.InvalidInput, 'Describe here what happened', true);

```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
// 集中式错误工厂（更多示例请参阅“仅使用内置 Error 对象”这一条）
export class AppError extends Error {
  public readonly commonType: string;
  public readonly isOperational: boolean;

  constructor(commonType: string, description: string, isOperational: boolean) {
    super(description);

    Object.setPrototypeOf(this, new.target.prototype); // 恢复原型链

    this.commonType = commonType;
    this.isOperational = isOperational;

    Error.captureStackTrace(this);
  }
}

// 将错误对象标记为操作错误（true）
throw new AppError(errorManagement.commonErrors.InvalidInput, 'Describe here what happened', true);

```
</details>

### 博客摘录：“Programmer errors are bugs in the program”

来自博客 Joyent（关键词“Node.js error handling”搜索排名第 1）

> ……从程序员错误中恢复的最佳方式是立即崩溃。你应该使用一个重启器（restarter）来运行程序，以便在程序崩溃时自动重启。在配置了重启器的前提下，面对偶发的程序员错误，直接崩溃是恢复可靠服务最快的方式……

### 博客摘录：“No safe way to leave without creating some undefined brittle state”

来自 Node.js 官方文档

> ……从 JavaScript 中 `throw` 的工作本质来看，几乎永远没有办法在不泄漏引用或产生某种未定义脆弱状态的情况下安全地“从中断处继续执行”。响应已抛出错误的最安全方式是关闭进程。当然，在一个正常的 Web 服务器中，可能同时打开了许多连接，仅仅因为某人触发了一个错误就粗暴地断开所有连接是不合理的。更好的做法是向触发错误的请求返回错误响应，同时让其他请求在正常时间内完成处理，并停止在该工作进程（worker）中监听新请求。

### 博客摘录：“Otherwise you risk the state of your application”

来自博客 debugable.com（关键词“Node.js uncaught exception”搜索排名第 3）

> ……因此，除非你非常清楚自己在做什么，否则在收到 `uncaughtException` 异常事件后，应该对服务执行优雅重启。否则，你的应用状态或第三方库的状态就有可能变得不一致，从而引发各种诡异的 Bug……

### 博客摘录：“There are three schools of thoughts on error handling”

来自博客：JS Recipes

> ……关于错误处理主要有三大流派：
>1. 让应用崩溃并重启它。
>2. 处理所有可能出现的错误并永不崩溃。
>3. 在两者之间采取平衡的做法。
