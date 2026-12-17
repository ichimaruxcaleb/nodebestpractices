# 仅使用内置的 Error 对象

### 一段话说明

JavaScript 本身的宽松特性加上多样化的控制流方式（如 EventEmitter、回调函数、Promise 等），导致开发者抛出错误的方式五花八门——有人直接抛出字符串，有人则定义自己的自定义类型。使用 Node.js 内置的 `Error` 对象有助于在自有代码与第三方库之间保持统一性，同时也能保留堆栈跟踪（StackTrace）等关键信息。抛出异常时，通常建议附带额外的上下文属性，例如错误名称以及关联的 HTTP 状态码。为了兼顾这种统一性与良好的实践，可以考虑为 `Error` 对象扩展额外属性，但注意不要过度设计。通常较好的做法是只继承一次内置的 `Error` 对象，创建一个用于所有应用级错误的 `AppError`，并将区分不同错误种类所需的数据作为参数传入，而无需为每种错误情况分别继承 `Error`（例如 `DbError`、`HttpError` 等）。参见下面的代码示例。

### 代码示例 —— 正确做法

```javascript
// 从常规函数（同步或异步）中抛出 Error
if(!productToAdd)
    throw new Error('How can I add new product when no value provided?');

// 从 EventEmitter 中“抛出” Error
const myEmitter = new MyEmitter();
myEmitter.emit('error', new Error('whoops!'));

// 从 Promise 中“抛出” Error
const addProduct = async (productToAdd) => {
  try {
    const existingProduct = await DAL.getProduct(productToAdd.id);
    if (existingProduct !== null) {
      throw new Error('Product already exists!');
    }
  } catch (err) {
    // ...
  }
}
```

### 代码示例 —— 反模式

```javascript
// 直接抛出字符串会丢失堆栈跟踪信息及其他重要的数据属性
if(!productToAdd)
    throw ('How can I add new product when no value provided?');
```

### 代码示例 —— 更好的做法

<details>
<summary><strong>Javascript</strong></summary>

```javascript
// 继承自 Node.js Error 的集中式错误对象
function AppError(name, httpCode, description, isOperational) {
    Error.call(this);
    Error.captureStackTrace(this);
    this.name = name;
    // ...在此赋值其他属性
};

AppError.prototype = Object.create(Error.prototype);
AppError.prototype.constructor = AppError;

module.exports.AppError = AppError;

// 调用方抛出异常
if(user == null)
    throw new AppError(commonErrors.resourceNotFound, commonHTTPErrors.notFound, 'further explanation', true)
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
// 继承自 Node.js Error 的集中式错误对象
export class AppError extends Error {
  public readonly name: string;
  public readonly httpCode: HttpCode;
  public readonly isOperational: boolean;

  constructor(name: string, httpCode: HttpCode, description: string, isOperational: boolean) {
    super(description);

    Object.setPrototypeOf(this, new.target.prototype); // 恢复原型链

    this.name = name;
    this.httpCode = httpCode;
    this.isOperational = isOperational;

    Error.captureStackTrace(this);
  }
}

// 调用方抛出异常
if(user == null)
    throw new AppError(commonErrors.resourceNotFound, commonHTTPErrors.notFound, 'further explanation', true)
```
</details>

*关于 TypeScript 中 `Object.setPrototypeOf` 的说明：https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-2.html#support-for-newtarget*

### 博客引用：“我看不出定义大量不同错误类型的价值”

摘自 Ben Nadel 的博客（关键词“Node.js error object”搜索排名第 5）：

> ……“就个人而言，我看不出定义大量不同类型错误对象（相对于只用一种）有什么价值——JavaScript 这门语言本身并不倾向于基于构造函数的错误捕获方式。因此，通过对象属性来区分错误，远比通过构造函数类型来区分要容易得多……”

### 博客引用：“字符串不是错误”

摘自 devthought.com 博客（关键词“Node.js error object”搜索排名第 6）：

> ……传递字符串而不是 Error 对象会降低模块之间的互操作性。这会破坏那些可能执行 `instanceof Error` 检查或希望获取更多错误信息的 API 的契约。正如我们所见，在现代 JavaScript 引擎中，Error 对象除了保存传给构造函数的消息外，还拥有许多非常有用的属性……

### 博客引用：“继承 Error 并不会带来太多价值”

摘自 machadogj 博客：

> ……我觉得 `Error` 类的一个问题在于它并不那么容易继承。当然，你可以继承它并创建自己的错误类，如 `HttpError`、`DbError` 等。不过，除非你正在处理类型相关的需求，否则这样做既耗时又不会带来太多额外价值（相比仅继承一次创建 `AppError` 而言）。很多时候，你只是想附加一条消息并保留内部错误，或者有时想通过参数来扩展错误信息，仅此而已……

### 博客引用：“Node.js 抛出的所有 JavaScript 和系统错误都继承自 Error”

摘自 Node.js 官方文档：

> ……Node.js 抛出的所有 JavaScript 错误和系统错误都继承自标准 JavaScript `Error` 类（或者是它的实例），并保证至少提供该类上的所有属性。通用的 JavaScript `Error` 对象本身并不指明错误发生的具体原因。`Error` 对象会捕获“堆栈跟踪（stack trace）”，详细记录代码中实例化该 `Error` 的位置，并可提供错误文本描述。Node.js 生成的所有错误（包括所有系统错误和 JavaScript 错误）都将是 `Error` 类的实例或继承自 `Error` 类……
