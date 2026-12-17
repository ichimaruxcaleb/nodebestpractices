# 采用 Linter 安全规则

### 一段话解释

适用于 ESLint 和 TSLint 的安全插件（例如 [eslint-plugin-security](https://github.com/nodesecurity/eslint-plugin-security) 和 [tslint-config-security](https://www.npmjs.com/package/tslint-config-security)）基于多种已知漏洞提供代码安全检查，例如不安全的正则表达式、`eval()` 的不安全使用，以及在应用中访问文件系统时使用非字面量文件名等。借助 [pre-git](https://github.com/bahmutov/pre-git) 等 Git Hook，还可以在代码推送到远程仓库之前在源码管理层面进一步强制执行各类规则，其中之一便是检查是否有密钥被误提交到版本控制中。

### `eslint-plugin-security` 示例

以下是 `eslint-plugin-security` 可检测出的部分不安全编码实践规则示例：

`detect-pseudoRandomBytes`

```javascript
const insecure = crypto.pseudoRandomBytes(5);
```

`detect-non-literal-fs-filename`

```javascript
const path = req.body.userinput;
fs.readFile(path);
```

`detect-eval-with-expression`

```javascript
const userinput = req.body.userinput;
eval(userinput);
```

`detect-non-literal-regexp`

```javascript
const unsafe = new RegExp('/(x+x+)+y/)');
```

在包含上述不安全代码实践的 Node.js 项目中运行 `eslint-plugin-security` 的示例：

![nsp 检查示例](../../assets/images/eslint-plugin-security.png)

### 其他博主的观点

摘自 [Adam Baldwin](https://www.safaribooksonline.com/blog/2014/03/28/using-eslint-plugins-node-js-app-security/) 的博客：
> Lint 检查不必仅仅是一个用来强制执行空白符、分号或 eval 语句等繁琐规范的工具。ESLint 提供了一个强大的框架，能够消除代码中各种潜在的危险模式（例如正则表达式、输入验证等）。我认为它提供了一种强大的新工具，值得具备安全意识的 JavaScript 开发者纳入考虑。
