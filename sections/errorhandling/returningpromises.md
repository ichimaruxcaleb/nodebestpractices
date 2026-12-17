# 返回 Promise

<br/>

### 一段话解释

无论是同步还是异步流程中发生错误，拥有完整的错误调用栈（stacktrace）都至关重要。令人意外的是，如果一个 `async` 函数直接返回了另一个 Promise（例如调用另一个 `async` 函数）而没有使用 `await`，一旦发生错误，调用方函数将不会出现在堆栈跟踪中。这会导致排查错误的人员只能看到残缺的信息——如果错误原因恰恰出在这个调用方函数里，问题就更严重了。V8 引擎有一项名为“零开销异步堆栈跟踪（zero-cost async stacktraces）”的特性，能够保证堆栈跟踪不会在最近的 `await` 处被截断。但由于实现细节非常复杂，当函数（无论是同步还是异步）的返回值本身就是一个 Promise 时，该特性将无法生效。因此，为了避免返回的 Promise 被 reject 时堆栈跟踪出现缺失，我们必须在函数返回 Promise 之前，始终显式地使用 `await` 解析它。

<br/>

### 代码示例（反模式）：调用 async 函数但不使用 await

<details><summary>Javascript</summary>
<p>

```javascript
async function throwAsync(msg) {
  await null // 需要至少 await 一个值才能真正成为异步（见注释 #2）
  throw Error(msg)
}

async function returnWithoutAwait () {
  return throwAsync('missing returnWithoutAwait in the stacktrace')
}

// 👎 堆栈跟踪中不会包含 returnWithoutAwait
returnWithoutAwait().catch(console.log)
```

将输出日志

```
Error: missing returnWithoutAwait in the stacktrace
    at throwAsync ([...])
```
</p>
</details>

### 代码示例：按规范调用并 await

<details><summary>Javascript</summary>
<p>

```javascript
async function throwAsync(msg) {
  await null // 需要至少 await 一个值才能真正成为异步（见注释 #2）
  throw Error(msg)
}

async function returnWithAwait() {
  return await throwAsync('with all frames present')
}

// 👍 堆栈跟踪中将会包含 returnWithAwait
returnWithAwait().catch(console.log)
```

将输出日志

```
Error: with all frames present
    at throwAsync ([...])
    at async returnWithAwait ([...])
```

</p>
</details>

<br/>

### 代码示例（反模式）：函数未标记为 async 却直接返回 Promise

<details><summary>Javascript</summary>
<p>

```javascript
async function throwAsync () {
  await null // 需要至少 await 一个值才能真正成为异步（见注释 #2）
  throw Error('missing syncFn in the stacktrace')
}

function syncFn () {
  return throwAsync()
}

async function asyncFn () {
  return await syncFn()
}

// 👎 syncFn 会从堆栈跟踪中缺失，因为它是同步函数却返回了一个 Promise
asyncFn().catch(console.log)
```

将输出日志

```
Error: missing syncFn in the stacktrace
    at throwAsync ([...])
    at async asyncFn ([...])
```

</p>
</details>

### 代码示例：将返回 Promise 的函数标记为 async

<details><summary>Javascript</summary>
<p>

```javascript
async function throwAsync () {
  await null // 需要至少 await 一个值才能真正成为异步（见注释 #2）
  throw Error('with all frames present')
}

async function changedFromSyncToAsyncFn () {
  return await throwAsync()
}

async function asyncFn () {
  return await changedFromSyncToAsyncFn()
}

// 👍 现在 changedFromSyncToAsyncFn 会出现在堆栈跟踪中
asyncFn().catch(console.log)
```

将输出日志

```
Error: with all frames present
    at throwAsync ([...])
    at changedFromSyncToAsyncFn ([...])
    at async asyncFn ([...])
```

</p>
</details>

<br/>

### 代码示例（反模式 #3）：在期望同步回调的位置直接使用异步回调

<details><summary>Javascript</summary>
<p>

```javascript
async function getUser (id) {
  await null
  if (!id) throw Error('stacktrace is missing the place where getUser has been called')
  return {id}
}

const userIds = [1, 2, 0, 3]

// 👎 堆栈跟踪中会包含 getUser 函数，但无法看出它是在哪里被调用的
Promise.all(userIds.map(getUser)).catch(console.log)
```

将输出日志

```
Error: stacktrace is missing the place where getUser has been called
    at getUser ([...])
    at async Promise.all (index 2)
```

*附注*：表面上看，`Promise.all (index 2)` 似乎能帮助定位调用 `getUser` 的位置，但由于 [V8 中的另一个完全不同的 Bug](https://bugs.chromium.org/p/v8/issues/detail?id=9023)，`(index 2)` 实际上来自 V8 内部。

</p>
</details>

### 代码示例：在传入期望同步回调的位置前，将异步回调包装在一个外层 async 函数中

<details><summary>Javascript</summary>
<p>

*注 1*：如果你能控制调用该回调的函数代码，只需将那个函数改为 `async` 并在调用回调前加上 `await` 即可。下面我们假设你无法修改调用回调的代码（或出于向后兼容等原因无法修改它）。

*注 2*：很多时候，在期望同步回调的地方使用异步回调根本无法正常工作。这里的讨论并非关于如何修复本身就无法运行的代码，而是关于在代码已经按预期运行的情况下，如何修复堆栈跟踪缺失的问题。

```javascript
async function getUser (id) {
  await null
  if (!id) throw Error('with all frames present')
  return {id}
}

const userIds = [1, 2, 0, 3]

// 👍 现在下面这一行会出现在堆栈跟踪中
Promise.all(userIds.map(async id => await getUser(id))).catch(console.log)
```

将输出日志

```
Error: with all frames present
    at getUser ([...])
    at async ([...])
    at async Promise.all (index 2)
```

在这里，得益于 `map` 中显式的 `await`，`at async ([...])` 这一行的末尾会精确指向调用 `getUser` 的位置。

*附注*：如果包裹 `getUser` 的 `async` 函数在 `return` 前缺少 `await`（反模式 #1 + 反模式 #3），那么堆栈跟踪中就只会剩下一帧：

```javascript
[...]

// 👎 反模式 1 + 反模式 3 —— 堆栈跟踪中仅剩一帧
Promise.all(userIds.map(async id => getUser(id))).catch(console.log)
```

将输出日志

```
Error: [...]
    at getUser ([...])
```

</p>
</details>

<br/>

## 深入解析

在 V8 的实现中，同步函数的堆栈跟踪机制与异步函数的堆栈跟踪机制截然不同：同步堆栈跟踪基于运行 Node.js 的操作系统所提供的**调用栈（stack）**（与大多数编程语言一致）。当一个 `async` 函数执行时，一旦它遇到第一个 `await`，操作系统**调用栈**就会将其弹出。因此，异步堆栈跟踪实际上是操作系统**调用栈**与被拒绝的 **Promise 解析链（promise resolution chain）**的结合体。零开销异步堆栈跟踪实现只会在 Promise 被 `await` 时才会扩展**Promise 解析链**<span>[¹](#1)</span>。由于只有 `async` 函数才能使用 `await`，如果在调用某个同步函数之后执行了任何异步操作，那么该同步函数必然会从异步堆栈跟踪中消失<span>[²](#2)</span>。

### 权衡取舍

每次使用 `await` 都会在事件循环（Event Loop）中创建一个新的微任务（microtask），因此在代码中添加更多 `await` 会带来一定的性能开销。然而，与网络或数据库带来的性能开销相比，这种差异[微乎其微](https://colin-scott.github.io/personal_website/research/interactive_latency.html)，所以在开发 Web 服务器或 CLI 工具时，除非是每次请求或命令都会频繁经过的极热路径代码，否则完全不需要考虑额外 `await` 的开销。因此，去掉 `return await` 中的 `await` 应该是最后才去寻找明显性能提升的地方，绝对不应该在初期就过早优化。


### 为什么过去 return await 被视为反模式

目前有很多[优秀的文章](https://jakearchibald.com/2017/await-vs-return-vs-return-await/)解释了为什么永远不应该在 `try` 代码块之外使用 `return await`，甚至还有一条专门禁止它的 [ESLint 规则](https://eslint.org/docs/rules/no-return-await)。原因在于，从 Node.js 0.10 借助转译器支持 async/await（以及 Node.js 7.6 提供原生支持）开始，一直到 Node.js 10 引入并在 Node.js 12 默认开启“零开销异步堆栈跟踪”之前，对于 `try` 代码块之外的任何代码，`return await` 与 `return` 的效果是完全等价的。在其他一些 ECMAScript 引擎中可能至今依然如此。这就是为什么在返回 Promise 前先将其解析是针对 Node.js 的最佳实践，而不一定适用于所有 ECMAScript 环境。

### 注释：

1. 异步堆栈跟踪实现如此棘手的另一个原因是：堆栈跟踪必须在同一个事件循环周期（tick）内以同步方式构建完成 <span id="a1">[¹](#1)</span>
2. 如果 `throwAsync` 中没有 `await`，代码会在同一个事件循环阶段（phase）内同步执行完毕。这是一种退化情形：此时操作系统的**调用栈**尚未被清空，即使不显式 `await` 函数结果，堆栈跟踪也是完整的。而在常见的 Promise 用法中通常会包含异步操作，从而导致部分堆栈跟踪信息丢失
3. 对于复杂的 Promise 用法（例如同一个 Promise 在多个不同位置被多次 `await`），零开销异步堆栈跟踪仍然无法生效

### 参考资料：
  <span id="1">1. </span>[关于 V8 零开销异步堆栈跟踪的博客文章](https://v8.dev/blog/fast-async)
  <br/>

  <span id="2">2. </span>[包含本文所述实现细节的零开销异步堆栈跟踪设计文档](
    https://docs.google.com/document/d/13Sy_kBIJGP0XT34V1CV3nkWya4TwYx9L3Yv45LdGB6Q/edit
  )
  <br/>
