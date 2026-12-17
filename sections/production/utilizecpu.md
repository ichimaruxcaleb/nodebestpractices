# 充分利用所有 CPU 核心

<br/><br/>

### 一段话解释

毫不意外，在基本运行模式下，Node 采用的是“单线程 = 单进程 = 单 CPU”架构。花钱买了 4 核或 8 核的强劲服务器却只用到 1 个核心，听起来是不是很疯狂？对于中型应用而言，最快捷的方案是使用 Node 的 Cluster 模块——只需 10 行代码就能为每个逻辑核心派生一个工作进程，并以轮询（round-robin）方式在进程间分发请求。更好的选择是使用 PM2，它为 Cluster 模块包装了简洁的接口和直观的监控界面。虽然这套方案非常适合传统应用，但对于追求极致性能和健壮 DevOps 流程的场景来说可能力有不逮。在这类高阶场景中，可以考虑通过自定义部署脚本复制多个 Node 进程，并交由 Nginx 等专业工具进行负载均衡；或者采用 AWS ECS、Kubernetes 等具备高级进程部署与副本管理能力的容器编排引擎。

<br/><br/>

### 对比：使用 Node Cluster 与 Nginx 进行负载均衡

![使用 Node Cluster 与 Nginx 进行负载均衡的对比](../../assets/images/utilizecpucores1.png "使用 Node Cluster 与 Nginx 进行负载均衡的对比")

<br/><br/>

### 其他博主的观点

* 摘自 [Node.js 官方文档](https://nodejs.org/api/cluster.html#cluster_how_it_works)：
> ... 第二种方案（Node Cluster）在理论上应当具备最佳性能。但在实践中，由于操作系统调度器的不确定性，负载分配往往非常不均衡。曾有观测数据显示，在总共 8 个进程中，超过 70% 的连接都落在了其中两个进程上 ...

* 摘自博客 [StrongLoop](https://strongloop.com/strongblog/best-practices-for-express-in-production-part-two-performance-and-reliability/)：
> ... 集群化（Clustering）是通过 Node 的 cluster 模块实现的。它允许主进程（master）派生工作进程（worker），并在工作进程之间分发传入的连接。不过，相比直接使用该模块，更好的做法是采用那些能为你自动完成这一工作的成熟工具，例如 node-pm 或 cluster-service ...

* 摘自 Medium 文章 [Node.js 进程负载均衡性能对比：cluster 模块、iptables 与 Nginx](https://medium.com/@fermads/node-js-process-load-balancing-comparing-cluster-iptables-and-nginx-6746aaf38272)
> ... Node cluster 实现和配置都很简单，所有逻辑都保留在 Node 生态内部，无需依赖其他软件。只需记住，你的主进程几乎会和工作进程承担同样多的工作量，且请求吞吐率会略低于其他方案 ...
