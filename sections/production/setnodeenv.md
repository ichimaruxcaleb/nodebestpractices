# 设置 NODE_ENV = production

<br/><br/>

### 一段话解释

进程环境变量是一组提供给任意运行中程序的键值对，通常用于配置目的。虽然你可以使用任意环境变量，但 Node 约定使用名为 `NODE_ENV` 的变量来标识当前是否处于生产环境。借助这一标识，各组件可以在开发阶段提供更丰富的诊断信息，例如禁用缓存或输出详细日志。所有现代部署工具（Chef、Puppet、CloudFormation 等）都支持在部署过程中设置环境变量。

<br/><br/>

### 代码示例：设置并读取 NODE_ENV 环境变量

```shell script
// 在启动 Node 进程前于 bash 中设置环境变量
$ NODE_ENV=development
$ node
```

```javascript
// 在代码中读取环境变量
if (process.env.NODE_ENV === 'production')
    useCaching = true;
```

<br/><br/>

### 其他博主的观点

摘自博客 [dynatrace](https://www.dynatrace.com/blog/the-drastic-effects-of-omitting-node_env-in-your-express-js-applications/)：
> ...在 Node.js 中，约定使用名为 NODE_ENV 的变量来设置当前运行模式。实际上，框架会读取 NODE_ENV，若未设置则默认使用 ‘development’。我们可以清晰地看到，将 NODE_ENV 设置为 production 后，Node.js 能够处理的请求数提升了约三分之二，同时 CPU 使用率甚至略有下降。*我要再次强调：将 NODE_ENV 设置为 production 能让你的应用快 3 倍！*

![NODE_ENV=production](../../assets/images/setnodeenv1.png "NODE_ENV=production")

<br/><br/>


摘自 Snyk 博客 [使用 Docker 容器化 Node.js Web 应用的 10 个最佳实践](https://snyk.io/blog/10-best-practices-to-containerize-nodejs-web-applications-with-docker/#:~:text=Some%20frameworks%20and,As%20an%20example)：
> ...部分框架和库只有在 NODE_ENV 环境变量设为 production 时，才会启用适用于生产环境的优化配置。姑且不论框架采用这种做法是否恰当，了解这一点都非常重要。

<br/><br/>
