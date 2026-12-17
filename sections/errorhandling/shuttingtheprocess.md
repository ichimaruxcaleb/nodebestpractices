# 当未知错误出现时优雅地退出进程

### 一段话解释

在你的代码某处，会有一个错误处理对象负责决定在抛出错误后该如何应对——如果错误是受信任的（即操作错误，详见第 3 条最佳实践的进一步说明），那么写入日志文件可能就足够了。但如果遇到不熟悉的错误，事情就会变得棘手——这意味着某个组件可能已经处于故障状态，后续所有请求都有可能失败。例如，假设一个有状态的单例令牌签发服务抛出了异常并丢失了内部状态——从这一刻起，它的行为可能会变得不可预测，并导致所有请求失败。在这种情况下，应当终止进程，并使用“进程重启工具”（如 Forever、PM2 等）在干净的状态下重新启动应用。

### 代码示例：决定是否让进程崩溃

<details>
<summary><strong>Javascript</strong></summary>

```javascript
// 假设开发者已将已知的操作错误标记为 error.isOperational=true，详见第 3 条最佳实践
process.on('uncaughtException', (error) => {
  errorManagement.handler.handleError(error);
  if(!errorManagement.handler.isTrustedError(error))
    process.exit(1)
});

// 集中式错误处理器封装了错误处理相关的逻辑
function errorHandler() {
  this.handleError = (error) => {
    return logger.logError(error)
      .then(sendMailToAdminIfCritical)
      .then(saveInOpsQueueIfCritical)
      .then(determineIfOperationalError);
  }

  this.isTrustedError = (error) => {
    return error.isOperational;
  }
}
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
// 假设开发者已将已知的操作错误标记为 error.isOperational=true，详见第 3 条最佳实践
process.on('uncaughtException', (error: Error) => {
  errorManagement.handler.handleError(error);
  if(!errorManagement.handler.isTrustedError(error))
    process.exit(1)
});

// 继承自 Node 原生 Error 的集中式错误对象
export class AppError extends Error {
  public readonly isOperational: boolean;

  constructor(description: string, isOperational: boolean) {
    super(description);
    Object.setPrototypeOf(this, new.target.prototype); // 恢复原型链
    this.isOperational = isOperational;
    Error.captureStackTrace(this);
  }
}

// 集中式错误处理器封装了错误处理相关的逻辑
class ErrorHandler {
  public async handleError(err: Error): Promise<void> {
    await logger.logError(err);
    await sendMailToAdminIfCritical();
    await saveInOpsQueueIfCritical();
    await determineIfOperationalError();
  };

  public isTrustedError(error: Error) {
    if (error instanceof AppError) {
      return error.isOperational;
    }
    return false;
  }
}

export const handler = new ErrorHandler();
```
</details>

### 博客摘录：“The best way is to crash”

来自 Joyent 博客

> ……从程序员错误中恢复的最佳方式是立即崩溃。你应该使用一个重启器（restarter）来运行程序，以便在程序崩溃时自动重启。在配置了重启器的前提下，面对偶发的程序员错误，直接崩溃是恢复可靠服务最快的方式……

### 博客摘录：“There are three schools of thoughts on error handling”

来自博客：JS Recipes

> ……关于错误处理主要有三大流派：
>1. 让应用崩溃并重启它。
>2. 处理所有可能出现的错误并永不崩溃。
>3. 在两者之间采取平衡的做法。

### 博客摘录：“No safe way to leave without creating some undefined brittle state”

来自 Node.js 官方文档

> ……从 JavaScript 中 `throw` 的工作本质来看，几乎永远没有办法在不泄漏引用或产生某种未定义脆弱状态的情况下安全地“从中断处继续执行”。响应已抛出错误的最安全方式是关闭进程。当然，在一个正常的 Web 服务器中，可能同时打开了许多连接，仅仅因为某人触发了一个错误就粗暴地断开所有连接是不合理的。更好的做法是向触发错误的请求返回错误响应，同时让其他请求在正常时间内完成处理，并停止在该工作进程（worker）中监听新请求。
