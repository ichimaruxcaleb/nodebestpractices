# 将通用工具封装为 npm 包

<br/><br/>

### 一段话解析

当项目规模开始增长、部署在不同服务器上的多个组件需要复用相似的工具代码时，你就应该开始管理这些依赖了——如何只维护 1 份工具代码，同时让多个消费方组件都能使用并部署它？嗯，正好有这么一个工具，它叫 npm……首先用你自己的代码封装第三方工具包，使其在未来更易于替换，并将自己的代码发布为私有 npm 包。这样一来，你所有的代码库都可以直接导入该代码，并免费享受到依赖管理工具带来的便利。你可以通过[私有模块（private modules）](https://docs.npmjs.com/private-modules/intro)、[私有仓库（private registry）](https://npme.npmjs.com/docs/tutorials/npm-enterprise-with-nexus.html)或[本地 npm 包（local npm packages）](https://medium.com/@arnaudrinquin/build-modular-application-with-npm-local-modules-dfc5ff047bcc)来发布仅供内部使用的 npm 包，而无需对外公开。

<br/><br/>

### 在不同环境与组件之间共享你自己的通用工具

![跨环境与组件共享通用工具](../../assets/images/Privatenpm.png "跨环境与组件共享通用工具")
