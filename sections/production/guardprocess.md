# 使用合适的工具守护进程并在故障时重启

<br/><br/>

### 一段话总结

最基本的原则是，Node 进程必须受到守护，并在发生故障时自动重启。简单来说，对于小型应用和不使用容器的项目，[PM2](https://www.npmjs.com/package/pm2) 这样的工具非常适合，因为它们配置简单、具备自动重启能力，并且与 Node 集成了丰富的功能。熟悉 Linux 的开发者也可能会使用 systemd，将 Node 作为系统服务运行。而对于使用 Docker 或其他容器技术的应用，情况会更复杂一些，因为容器通常会配合集群管理与编排工具（例如 [AWS ECS](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)、[Kubernetes](https://kubernetes.io/) 等）来部署、监控和自愈容器。既然已经有了包括容器重启在内的强大集群管理功能，为什么还要引入 PM2 这类工具呢？这并没有一个绝对的标准答案。在容器内保留 PM2（尤其是专为容器设计的版本 [pm2-docker](https://www.npmjs.com/package/pm2-docker)）作为第一层进程守护确实有充分理由——重启进程的速度要快得多，而且还能提供面向 Node 的特性，例如在宿主容器请求优雅重启时向代码发出信号。而另一些团队则倾向于避免增加不必要的层级。总而言之，没有哪一种方案适合所有场景，重要的是了解各种可选方案及其适用边界。

<br/><br/>

### 其他博客怎么说

* 摘自 [Express 生产环境最佳实践](https://expressjs.com/en/advanced/best-practice-performance.html)：
> ……在开发环境中，你通常只是在命令行中用 `node server.js` 或类似方式直接启动应用。**但在生产环境中这样做无异于埋下灾难的隐患。一旦应用崩溃，它就会一直处于离线状态**，直到你手动重启为止。为了确保应用在崩溃后能够自动重启，请使用进程管理器。进程管理器就像应用的“容器”，能够简化部署、提供高可用性，并让你在运行时管理应用。

* 摘自 Medium 博客文章 [Understanding Node Clustering](https://medium.com/@CodeAndBiscuits/understanding-nodejs-clustering-in-docker-land-64ce2306afef#.cssigr5z3)：
> ……《理解 Docker 环境下的 Node.js 集群》：“Docker 容器是精简、轻量的虚拟环境，旨在将进程简化到最基础的形态。自行管理和协调资源的进程不再那么有价值。**相反，Kubernetes、Mesos 和 Cattle 等管理栈普及了这样一种理念：这些资源应当在基础设施层面统一管理**。CPU 和内存资源由‘调度器’分配，网络资源则由管理栈提供的负载均衡器管理。”
