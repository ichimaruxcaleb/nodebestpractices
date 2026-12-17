# 同时使用 Docker 和 V8 设置内存限制

<br/><br/>

### 一段话说明

内存限制告诉进程/容器允许使用的最大内存量——超出此数值的请求或使用会触发进程被终止（OOMKill）。应用这一实践可以有效避免单个组件独占所有资源，导致其他组件无资源可用。内存限制还能让运行时将容器调度到合适的实例上——将消耗 500MB 内存的容器调度到仅剩 300MB 可用内存的实例上必然会导致故障。有两个不同的途径可以配置该限制：V8 参数（`--max-old-space-size`）和 Docker 运行时，两者缺一不可。请务必始终配置 Docker 运行时限制，因为它拥有更全局的视角来做出正确的健康决策：有了这个限制，运行时就知道如何扩缩容以及分配更多资源；它还能更合理地判断何时终止进程——如果某个容器出现短暂的内存突增而宿主机实例能够承受，Docker 会让容器继续运行；此外，运维人员还可以通过 Docker 配置诸如内存交换（swap）等各类生产环境内存参数。不过仅靠 Docker 还不够——如果不设置 V8 的 `--max-old-space-size`，JavaScript 运行时在接近内存上限时不会积极触发垃圾回收，而且可能仅使用宿主机 50-60% 的内存就会崩溃。因此，请将 V8 的内存限制设置为 Docker 内存限制的 75-100%。

<br/><br/>

### 代码示例 – 使用 Docker 设置内存限制

<details>
<summary><strong>Bash</strong></summary>

```bash
docker run --memory 512m my-node-app
```

</details>

<br/><br/>

### 代码示例 – 使用 Kubernetes 和 V8 设置内存限制

<details>
<summary><strong>Kubernetes deployment yaml</strong></summary>

```yml
apiVersion: v1
kind: Pod
metadata:
  name: my-node-app
spec:
  containers:
  - name: my-node-app
    image: my-node-app
    resources:
      requests:
        memory: "400Mi"
      limits:
        memory: "500Mi"
    command: ["node index.js --max-old-space-size=350"]
```

</details>

<br/><br/>

### Kubernetes 文档：“如果您未指定内存限制”

摘自 [K8S 文档](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/)

> 容器对其使用的内存量没有上限。容器可以使用其运行所在节点上的所有可用内存，这反过来可能会触发 OOM Killer。此外，在发生 OOM Kill 时，没有资源限制的容器被终止的概率更高。

<br/><br/>

### Docker 文档：“它会抛出 OOME 并开始终止进程”

摘自 [Docker 官方文档](https://docs.docker.com/config/containers/resource_constraints/)

> 切勿让正在运行的容器消耗过多宿主机的内存，这一点非常重要。在 Linux 宿主机上，如果内核检测到没有足够的内存来执行重要的系统功能，就会抛出 OOME（Out Of Memory Exception，内存溢出异常），并开始终止进程以释放内存。

<br/><br/>

### Node.js 文档：“V8 将在垃圾回收上花费更多时间”

摘自 [Node.js 官方文档](https://nodejs.org/api/cli.html#cli_max_old_space_size_size_in_megabytes)

> 设置 V8 老生代内存区的最大内存大小。随着内存消耗接近该限制，V8 将花费更多时间进行垃圾回收，以尝试释放未使用的内存。在拥有 2GB 内存的机器上，建议将其设置为 1536（1.5GB），以便为其他用途留出部分内存并避免使用交换空间（swapping）。