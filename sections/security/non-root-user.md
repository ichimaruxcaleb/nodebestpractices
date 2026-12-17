# 以非 root 用户身份运行 Node.js

### 一句话解析

根据“最小权限原则（Principle of least privilege）”，用户或进程只能访问其完成任务所必需的信息和资源。一旦让攻击者获得 root 权限，就会打开各种恶意操作的大门，例如将流量路由到其他服务器。在实践中，大多数 Node.js 应用并不需要 root 权限，也不应以该权限运行。不过，有两种常见场景可能会促使开发者使用 root：

- 为了绑定特权端口（例如 80 端口），Node.js 必须以 root 身份运行
- Docker 容器默认以 root 身份运行（！）。建议让 Node.js Web 应用监听非特权端口，并借助 nginx 等反向代理将来自 80 端口的入站流量转发到你的 Node.js 应用。构建 Docker 镜像时，对安全性要求高的应用应使用其他非 root 用户来运行容器。大多数 Docker 集群（如 Swarm、Kubernetes）都支持以声明式配置来设置安全上下文（security context）

### 代码示例 - 以非 root 用户构建 Docker 镜像

```dockerfile
FROM node:latest

COPY package.json .
RUN npm install
COPY . .
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```

<br/><br/>

### 博客摘录：“默认情况下，Docker 以 root 身份运行容器”

摘自 [eyalzek](https://github.com/nodejs/docker-node/blob/master/docs/BestPractices.md#non-root-user) 在 docker-node 仓库中的文档：
> 默认情况下，Docker 会以 root 身份运行容器，这在容器内部可能带来安全隐患。只要条件允许，你都应该以非特权用户身份运行容器。node 镜像为此提供了 `node` 用户。可以通过以下方式使用 `node` 用户运行 Docker 镜像：`"-u 'node'"`

<br/><br/>

### 博客摘录：“攻击者将完全控制你的机器”

摘自 [Olivier Lalonde](http://syskall.com/dont-run-node-dot-js-as-root/) 的博客《Don't run Node.js as root》：
> 确实如此，如果你以 root 身份运行服务器，一旦服务器因代码中的漏洞被攻破，攻击者就会完全控制你的机器。这意味着攻击者甚至可能抹除整个磁盘，或造成更严重的后果。另一方面，如果你的服务器仅以普通用户的权限运行，攻击者能做的操作就会受到这些权限的限制。

<br/><br/>

### 博客摘录：“如果需要在 80 或 443 端口运行应用，可以使用端口转发”

摘自 [Deepal Jayasekara](https://jsblog.insiderattack.net/developing-secure-node-js-applications-a-broad-guide-286afdec69ce) 的博客《Developing Secure Node.js Applications — A Broad Guide》：
> 永远不要以 root 身份运行 Node.js。如果攻击者设法控制了你的应用，以 root 身份运行 Node.js 会让事态恶化。在这种情况下，攻击者也会一并获得 root 权限，从而可能引发灾难性后果。如果你需要让应用在 80 或 443 端口上对外提供服务，可以使用 iptables 做端口转发，或者在前端放置 nginx、apache 等代理服务器，将来自 80 或 443 端口的请求路由到你的应用。
