# 由 Docker 编排器负责重启与复制进程

<br/><br/>

### 一段话说明

像 Kubernetes 这样的 Docker 运行时编排器非常擅长针对容器的健康状况与调度位置做出决策：它们会负责最大化容器数量、跨可用区均衡分布，并在决策时综合考虑集群中的诸多因素。不用说，它们也能识别出故障进程（即容器）并在合适的位置重新启动它们。尽管如此，仍有人倾向于使用自定义代码或本地工具来复制 Node 进程以利用多核 CPU，或在进程失败时重启进程（例如 Cluster 模块、PM2）。这些本地工具并不具备集群级别的全局视角和数据。举例来说，当实例资源可以容纳 3 个容器且有 2 个区域（region）或可用区（zone）时，Kubernetes 会负责将容器分散部署到各个可用区中。这样一来，即使某个可用区或区域发生故障，应用依然能够保持运行。相反，如果使用本地工具来重启进程，Docker 编排器就无法感知这些错误，也就无法做出诸如将容器重新调度到新实例或新可用区等明智决策。

<br/><br/>

### 代码示例 – 直接调用 Node.js，不使用中间管理工具

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim

# 此处放置构建逻辑

CMD ["node", "index.js"]
```

</details>

<br/><br/>

### 反模式代码示例 – 使用进程管理器

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim

# 此处放置构建逻辑

CMD ["pm2-runtime", "index.js"]
```

</details>