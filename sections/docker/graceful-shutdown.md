# 优雅退出

<br/><br/>

### 一段话解析

在 Kubernetes 等容器化运行时中，容器会频繁地创建和销毁。这不仅发生在抛出错误时，也会发生在诸如迁移容器、使用新版本替换容器等正常场景中。这一过程是通过向进程发送带有 30 秒宽限期的通知（SIGTERM 信号）来实现的。这就对开发者提出了要求：必须确保应用能够及时处理完正在进行的请求并清理资源。否则，成千上万的用户将无法得到响应。在实现层面，退出代码应当等待所有正在进行的请求处理完毕后再清理资源。说起来容易做起来难，实际操作中需要协调多个环节：告知负载均衡器（LoadBalancer）应用已不再准备好接收更多请求（通过健康检查）、等待现有请求完成、避免处理新请求、清理资源，最后在进程退出前记录一些有用的日志信息。如果使用了 Keep-Alive 连接，还必须通知客户端应当建立新的连接——像 [Stoppable](https://github.com/hunterloftis/stoppable) 这样的库可以极大地帮助实现这一点。

<br/><br/>


### 代码示例 – 将 Node.js 作为根进程运行，以便将信号传递给代码（参见 [使用 node 启动](./bootstrap-using-node.md)）

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim

# 构建逻辑写在这里

CMD ["node", "index.js"]
# 上面这行会使 Node.js 成为根进程（PID 1）

```

</details>

<br/><br/>

### 代码示例 – 使用 Tini 进程管理器将信号转发给 Node

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim

# 构建逻辑写在这里

ENV TINI_VERSION v0.19.0
ADD https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini /tini
RUN chmod +x /tini
ENTRYPOINT ["/tini", "--"]

CMD ["node", "index.js"]
# 现在 Node 将作为 Tini 的子进程运行，由 Tini 担任 PID 1

```

</details>

<br/><br/>

### 代码示例反模式 – 使用 npm scripts 启动进程

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim

# 构建逻辑写在这里

CMD ["npm", "start"]
# 现在 Node 将作为 npm 的子进程运行，并且无法接收到信号

```

</details>

<br/><br/>

### 示例 - 退出阶段

摘自博客 [Rising Stack](https://blog.risingstack.com/graceful-shutdown-node-js-kubernetes/)

![alt text](../../assets/images/Kubernetes-graceful-shutdown-flowchart.png "退出阶段")
