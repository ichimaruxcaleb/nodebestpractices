# 使用 Async-Await 或 Promise 进行异步错误处理

### 一段话简述

回调函数（Callback）的可扩展性很差，因为大多数开发者并不习惯这种方式。它会迫使你到处检查错误，陷入令人头疼的代码嵌套中，并使代码流程难以理解。像 BlueBird、async 和 Q 这样的 Promise 库提供了一套标准的代码风格，使用 `return` 和 `throw` 来控制程序流程。尤其是它们支持备受欢迎的 try-catch 错误处理风格，从而让主代码路径不必在每个函数中都显式处理错误。

### 代码示例 – 使用 Promise 捕获错误

```javascript
return functionA()
  .then(functionB)
  .then(functionC)
  .then(functionD)
  .catch((err) => logger.error(err))
  .then(alwaysExecuteThisFunction)
```


### 代码示例 - 使用 async/await 捕获错误

```javascript
async function executeAsyncTask () {
  try {
    const valueA = await functionA();
    const valueB = await functionB(valueA);
    const valueC = await functionC(valueB);
    return await functionD(valueC);
  }
  catch (err) {
    logger.error(err);
  } finally {
    await alwaysExecuteThisFunction();
  }
}
```

### 反模式代码示例 – 回调风格的错误处理

<details>
<summary><strong>Javascript</strong></summary>

```javascript
getData(someParameter, function(err, result) {
    if(err !== null) {
        // 执行某些操作，例如调用传入的回调函数并传递错误
        getMoreData(a, function(err, result) {
            if(err !== null) {
                // 执行某些操作，例如调用传入的回调函数并传递错误
                getMoreData(b, function(c) {
                    getMoreData(d, function(e) {
                        if(err !== null ) {
                            // 你明白我的意思了吧？
                        }
                    })
                });
            }
        });
    }
});
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
getData(someParameter, function(err: Error | null, resultA: ResultA) {
  if(err !== null) {
    // 执行某些操作，例如调用传入的回调函数并传递错误
    getMoreData(resultA, function(err: Error | null, resultB: ResultB) {
      if(err !== null) {
        // 执行某些操作，例如调用传入的回调函数并传递错误
        getMoreData(resultB, function(resultC: ResultC) {
          getMoreData(resultC, function(err: Error | null, d: ResultD) {
            if(err !== null) {
              // 你明白我的意思了吧？
            }
          })
        });
      }
    });
  }
});
```
</details>

### 博客引用：“我们在 Promise 上遇到了问题”

摘自博客 pouchdb.com

 > ……事实上，回调还有更致命的问题：它剥夺了调用栈（stack），而这是我们在编程语言中通常认为理所当然的基础能力。没有调用栈的情况下编写代码，就像驾驶一辆没有刹车踏板的汽车：直到你伸脚去踩却发现刹车不在时，才会意识到自己有多需要它。Promise 的全部意义就在于把我们转向异步编程后丢失的语言基础还给我们：`return`、`throw` 以及调用栈。但你必须知道如何正确使用 Promise，才能真正发挥它的优势。

### 博客引用：“Promise 方式更加紧凑”

摘自博客 gosquared.com

 > ………Promise 的写法更加紧凑、清晰，编写起来也更快。如果任何操作中出现错误或异常，都会由单个 `.catch()` 处理器统一处理。有了这个集中处理所有错误的地方，你就不需要为工作流中的每一步都编写错误检查代码。

### 博客引用：“Promise 是 ES6 原生特性，可与生成器配合使用”

摘自博客 StrongLoop

 > ….回调的错误处理体验非常糟糕，而 Promise 要好得多。将 Express 内置的错误处理与 Promise 结合起来，可以显著降低出现未捕获异常的概率。Promise 是 ES6 原生特性，既可以与生成器（generator）配合使用，也可以通过 Babel 等编译器支持 async/await 等 ES7 提案。

### 博客引用：“你习惯的那些常规流程控制结构全都失效了”

摘自 Benno 的博客

 > ……关于基于回调的异步编程，最“精彩”的一点就是你习惯的几乎所有常规流程控制结构都完全失效了。不过，其中我觉得破坏得最彻底的是异常处理。JavaScript 提供了相当熟悉的 `try…catch` 结构来处理异常。异常机制的优势在于能够沿着调用栈向上快速传递错误，但如果错误发生在不同的调用栈上，它就完全派不上用场了……
