# 在沙箱中运行不安全代码

### 一段话解释

根据经验法则，开发者应当只运行自己编写的 JavaScript 文件。抛开理论不谈，实际场景往往需要执行在运行时动态传入的 JavaScript 文件。例如，像 webpack 这样的动态框架会接收自定义 loader，并在构建期间动态执行它们。在可能存在恶意插件的情况下，我们希望将危害降到最低，甚至让整个流程依然能够正常结束——这就要求在沙箱环境中运行插件，在资源、崩溃以及与之共享的信息方面实现完全隔离。可以通过以下三种主要方案实现这种隔离：

- 专用子进程（child process）——这种方式能够快速实现信息隔离，但需要合理管控子进程、限制其执行时间并从错误中恢复
- 云无服务器（Serverless）框架——它满足所有沙箱要求，但动态部署和调用 FaaS 函数并非易事
- 一些 npm 库，如 [sandbox](https://www.npmjs.com/package/sandbox) 和 [vm2](https://www.npmjs.com/package/vm2)，允许仅用一行代码就执行隔离代码。不过这种方案虽然胜在简单，提供的保护能力却较为有限

### 代码示例——使用 Sandbox 库隔离运行代码

```javascript
const Sandbox = require('sandbox');
const s = new Sandbox();

s.run('lol)hai', (output) => {
  console.log(output);
  // output='Syntax error'
});

// 示例 4 - 受限代码
s.run('process.platform', (output) => {
  console.log(output);
  // output=Null
});

// 示例 5 - 无限循环
s.run('while (true) {}', (output) => {
  console.log(output);
  // output='Timeout'
});
```
