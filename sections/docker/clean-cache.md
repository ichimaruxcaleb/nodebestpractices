# 清理 NODE_MODULE 缓存

<br/><br/>

### 一段话说明

Node 包管理器（npm 和 Yarn）会在本地缓存已安装的包，以便后续需要相同依赖库的项目无需再从远程仓库拉取。虽然这会产生重复副本并占用更多存储空间，但在通常会反复安装相同包的本地开发环境中，这样做物有所值。然而在 Docker 容器里，这种存储空间的增加毫无意义，因为依赖只会在构建时安装一次。只需用一行代码清除该缓存，就能为镜像瘦身数十 MB。在执行清理时，要确保它不会因为缓存问题以非零状态码退出而导致 CI 构建失败——通过加上 `--force` 标志即可避免这一问题。

*请注意，如果你使用的是多阶段构建，且在最后一个阶段不再安装新包，则此做法不适用*

<br/><br/>

### 代码示例 – 清理缓存

<details>
<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci --production && npm cache clean --force

# 其余配置放在此处
```

</details>
