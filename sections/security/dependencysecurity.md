# 持续且自动地检查存在漏洞的依赖项

### 一段话解析

由于开发便捷且高效，大多数 Node.js 应用高度依赖来自 npm 或 Yarn 这两大主流包仓库的大量第三方模块。然而，这种便利性带来的隐患是，你可能会在不知情的情况下将已知或未知的安全漏洞引入应用中——这一风险的重要性也体现在它被列入了 OWASP 十大关键 Web 应用安全风险清单。

目前已有多种工具可以帮助识别 Node.js 应用中已被社区披露存在漏洞的第三方依赖包，从而降低将它们引入项目的风险。这些工具可以通过 CLI 在本地定期运行，也可以直接集成到应用的构建流程中。

### 目录

- [NPM audit](#npm-audit)
- [Snyk](#snyk)
- [Greenkeeper](#greenkeeper)
- [更多资源](#更多资源)

### NPM Audit

`npm audit` 是随 NPM@6 引入的全新 CLI 工具。

运行 `npm audit` 会生成一份安全漏洞报告，其中包含受影响的包名、漏洞严重程度与描述、依赖路径等信息；如果已有可用补丁，还会给出用于修复漏洞的执行命令。

![npm audit example](../../assets/images/npm-audit.png)

🔗 [延伸阅读：NPM 博客](https://docs.npmjs.com/getting-started/running-a-security-audit)

### Snyk

Snyk 提供了功能丰富的 CLI 工具以及 GitHub 集成。在此基础上，Snyk 更进一步：除了通知漏洞之外，当已知漏洞的补丁发布时，它还会自动创建新的 Pull Request 来修复漏洞。

只要提供 GitHub 仓库地址或 npm 模块 URL，Snyk 功能强大的网站还支持对依赖进行即时评估。你也可以直接搜索存在漏洞的 npm 包。

Snyk GitHub 集成自动创建的 Pull Request 输出示例：
![snyk GitHub example](../../assets/images/snyk.png)

🔗 [延伸阅读：Snyk 官网](https://snyk.io/)

🔗 [延伸阅读：用于检测 npm 包和 GitHub 模块的 Snyk 在线工具](https://snyk.io/test)

### Greenkeeper

Greenkeeper 是一项提供实时依赖更新的服务，通过始终使用最新且已打补丁的依赖版本，让应用程序更加安全。

Greenkeeper 会监控仓库 `package.json` 文件中指定的 npm 依赖，并在每次依赖更新时自动创建一个工作分支。随后会运行仓库的 CI 测试套件，以暴露更新后的依赖版本在应用中可能引发的任何破坏性变更（breaking changes）。如果由于依赖更新导致 CI 失败，它会在仓库中创建一个清晰简明的 Issue 以便处理，列出当前版本与目标更新版本，以及新版本的相关信息和提交历史。

Greenkeeper GitHub 集成自动创建的 Pull Request 输出示例：

![synk github example](../../assets/images/greenkeeper.png)
🔗 [延伸阅读：Greenkeeper 官网](https://greenkeeper.io/)

### 更多资源

🔗 [Rising Stack 博客：Node.js 依赖风险](https://blog.risingstack.com/controlling-node-js-security-risk-npm-dependencies/)

🔗 [NodeSource 博客：提升 npm 安全性](https://nodesource.com/blog/how-to-reduce-risk-and-improve-security-around-npm)
