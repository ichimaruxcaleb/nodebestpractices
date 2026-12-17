# 使用工具自动检测存在漏洞的依赖项

<br/><br/>

### 一段话解释

现代 Node.js 应用通常包含数十个甚至上百个依赖包。只要你使用的任何一个依赖存在已知安全漏洞，你的应用同样会处于风险之中。
以下工具可以自动检查依赖项中的已知安全漏洞：

- [npm audit](https://docs.npmjs.com/cli/audit) - npm 内置的安全审计命令
- [snyk](https://snyk.io/) - 持续发现并修复依赖项中的漏洞

<br/><br/>

### 其他博客的观点

摘自 [StrongLoop](https://strongloop.com/strongblog/best-practices-for-express-in-production-part-one-security/) 博客：

> ……使用包管理工具来管理应用依赖既强大又方便。但你使用的第三方包可能包含严重的安全漏洞，进而影响你的应用。你的应用安全性取决于依赖链中“最薄弱的一环”。幸运的是，有两个实用的工具可以帮助你检查所使用的第三方包：nsp 和 requireSafe。这两个工具的功能大致相同，同时使用或许有些多余，但在安全问题上，“小心驶得万年船”永远是至理名言……
