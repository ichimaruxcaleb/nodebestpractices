# 在生产环境中使用 npm ci 安装依赖包

<br/><br/>

### 一段话总结

当你按照[**锁定依赖版本**](./lockdependencies.md)锁定了依赖后，还需要确保生产环境中使用的正是这些完全一致的依赖包版本。

使用 `npm ci` 安装依赖包不仅能做到这一点，还提供了更多保障：
* 如果 `package.json` 与 `package-lock.json` 不一致（正常情况下应当一致），或者缺少 lock 文件，命令会直接报错失败
* 如果当前已存在 `node_modules` 目录，它会在安装前自动将其删除
* 速度更快！根据[官方发布博客](https://blog.npmjs.org/post/171556855892/introducing-npm-ci-for-faster-more-reliable)，安装速度接近原来的两倍

### 适用场景

使用 `npm ci` 可以确保 CI 环境或 QA 测试环境所使用的依赖包版本与后续部署到生产环境的版本完全一致。
此外，如果有人出于某种原因没有通过 CLI 命令，而是直接手动编辑修改了 `package.json`，导致 `package.json` 与 `package-lock.json` 之间出现差异，命令也会直接抛出错误。

### npm 官方说明

摘自 [npm ci 官方文档](https://docs.npmjs.com/cli/ci.html)：
> 该命令与 `npm-install` 类似，但它专为自动化环境（如测试平台、持续集成和自动化部署）而设计，也适用于任何需要确保以全新、干净的状态安装依赖的场景。

[宣布发布 `ci` 命令的官方博客](https://blog.npmjs.org/post/171556855892/introducing-npm-ci-for-faster-more-reliable)：
> 该命令大幅提升了持续集成/持续部署（CI/CD）流程中构建的性能与可靠性，为在工作流中使用 CI/CD 的开发者带来了稳定且快速的体验。

[npmjs: dependencies 与 devDependencies](https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file)：
>    "dependencies"：应用在生产环境中运行所需的依赖包。
>    "devDependencies"：仅在本地开发和测试阶段所需的依赖包。

<br/><br/>
