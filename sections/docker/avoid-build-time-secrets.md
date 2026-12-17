# 清理构建时密钥，避免将其作为构建参数传入

<br/><br/>

### 一段话说明


Docker 镜像并不是一堆普通文件的简单集合，而是由多个镜像层构成的，这些层会暴露构建阶段发生过的操作。在一个非常常见的场景中，开发者在构建阶段需要用到 npm token（主要用于私有仓库）——很多人会错误地通过构建参数（build-time args）来传入这个 token。这看起来似乎无伤大雅且安全，但实际上该 token 随后可以从开发者本机的 Docker 历史记录、Docker 镜像仓库以及 CI 中被提取出来。攻击者一旦拿到这个 token，就能向组织的私有 npm 仓库写入恶意包。有两种更安全的替代方案：最完美的方式是使用 Docker 的 `--secret` 特性（截至 2020 年 7 月为实验性功能），它允许仅在构建期间挂载密钥文件；第二种方式是结合构建参数使用多阶段构建，先完成构建，再只将必要的文件复制到生产镜像中。后一种方法不会把密钥打包进最终发布的镜像中，但密钥仍会出现在本地 Docker 的历史记录里——不过这对大多数企业来说通常已经足够安全了。

<br/><br/>

### 代码示例 – 使用 Docker 挂载密钥（实验性功能，但已趋于稳定）

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
# syntax = docker/dockerfile:1.0-experimental

FROM node:12-slim

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npm,target=/root/.npmrc npm ci

# 其余配置放在此处
```

</details>

<br/><br/>

### 代码示例 – 使用多阶段构建安全地构建镜像

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim AS build

ARG NPM_TOKEN

WORKDIR /usr/src/app
COPY . /dist

RUN echo "//registry.npmjs.org/:\_authToken=\$NPM_TOKEN" > .npmrc && \
 npm ci --production && \
 rm -f .npmrc


FROM build as prod

COPY --from=build /dist /dist
CMD ["node", "index.js"]

# ARG 和 .npmrc 不会出现在最终镜像中，但仍可在 Docker 守护进程的未打标签（un-tagged）镜像列表中找到——请务必清理它们
```

</details>

<br/><br/>

### 反模式代码示例 – 使用构建参数

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim

ARG NPM_TOKEN

WORKDIR /usr/src/app
COPY . /dist

RUN echo "//registry.npmjs.org/:\_authToken=\$NPM_TOKEN" > .npmrc && \
 npm ci --production && \
 rm -f .npmrc

# 在同一条命令中删除 .npmrc 确实不会将其保存到该镜像层中，但仍可在镜像历史记录中找到

CMD ["node", "index.js"]
```

</details>

<br/><br/>

### 博客摘录：“这些密钥不会保存在最终的 Docker 中”

摘自博客，[Alexandra Ulsh](https://www.alexandraulsh.com/2019/02/24/docker-build-secrets-and-npmrc/?fbclid=IwAR0EAr1nr4_QiGzlNQcQKkd9rem19an9atJRO_8-n7oOZXwprToFQ53Y0KQ)

> 2018 年 11 月，Docker 18.09 为 docker build 引入了全新的 --secret 标志。这使我们能够通过文件将密钥传递给 Docker 构建过程。这些密钥不会保存在最终的 Docker 镜像、任何中间镜像或镜像提交历史记录中。借助构建密钥（build secrets），你现在无需使用构建参数和多阶段构建，就能安全地构建包含私有 npm 包的 Docker 镜像。

```

```
