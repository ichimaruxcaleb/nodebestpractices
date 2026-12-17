# 利用缓存缩短构建时间

## 一段话解释

Docker 镜像是由多层（layer）组合而成的，Dockerfile 中的每条指令都会创建一个镜像层。如果指令完全相同，或者对于 `COPY`、`ADD` 指令而言所使用的文件完全一致，Docker 守护进程就可以在多次构建之间复用这些层。⚠️ 如果某一层无法命中缓存，其后的所有层也都会随之失效。因此，指令的顺序至关重要。合理编排 Dockerfile 的结构以减少构建中的变动部分非常关键：变更频率最低的指令应放在顶部，而频繁变动的部分（例如应用代码）则应放在底部。此外，耗时较长的操作指令也应尽量靠近顶部，以确保仅在确实必要时才执行（除非该指令在每次构建 Docker 镜像时都会发生变化）。如果配置得当，基于缓存重新构建整个 Docker 镜像几乎可以在瞬间完成。

![Docker 镜像层](../../assets/images/docker_layers_schema.png)

*图片来源：[Digging into Docker layers](https://medium.com/@jessgreb01/digging-into-docker-layers-c22f948ed612)，作者：jessgreb01*

### 规则

#### 避免使用每次都会变化的 LABEL

如果在 Dockerfile 顶部包含带有构建号的 label，每次构建都会导致缓存失效

```Dockerfile
# 文件开头
FROM node:10.22.0-alpine3.11 as builder

# 不要在这里这样做！
LABEL build_number="483"

#... Dockerfile 的其余部分
```

#### 编写完善的 .dockerignore 文件

[**参考：.dockerignore 的重要性**](./docker-ignore.md)

`.dockerignore` 可以避免复制测试结果报告、日志或临时文件等会破坏缓存逻辑的文件。

#### 优先安装“系统”包

建议创建一个包含所需全部系统包的基础 Docker 镜像。如果你**确实**需要使用 `apt`、`yum`、`apk` 等工具安装系统包，这应当成为最先执行的指令之一。你肯定不希望每次构建 Node 应用时都重新安装 make、gcc 或 g++。
**切勿仅为了图方便而安装软件包，这可是生产环境应用。**

#### 先仅添加 package.json 和锁文件（lockfile）

```Dockerfile
COPY "package.json" "package-lock.json" "./"
RUN npm ci
```

lockfile 和 package.json 很少变动。先复制它们可以让 `npm install` 步骤保持在缓存中，从而节省宝贵时间。

### 然后再复制源码并运行构建步骤（如需要）

```Dockerfile
COPY . .
RUN npm run build
```

## 示例

### 基础示例：node_modules 需要操作系统依赖
```Dockerfile
# 创建 Node 镜像版本别名
FROM node:10.22.0-alpine3.11 as builder

RUN apk add --no-cache \
    build-base \
    gcc \
    g++ \
    make

USER node
WORKDIR /app
COPY "package.json" "package-lock.json" "./"
RUN npm ci --production
COPY . "./"


FROM node as app

USER node
WORKDIR /app
COPY --from=builder /app/ "./"
RUN npm prune --production

CMD ["node", "dist/server.js"]
```


### 包含构建步骤的示例（例如使用 TypeScript 时）
```Dockerfile
# 创建 Node 镜像版本别名
FROM node:10.22.0-alpine3.11 as builder

RUN apk add --no-cache \
    build-base \
    gcc \
    g++ \
    make

USER node
WORKDIR /app
COPY "package.json" "package-lock.json" "./"
RUN npm ci
COPY . .
RUN npm run build


FROM node as app

USER node
WORKDIR /app
# 仅复制所需文件
COPY --from=builder /app/node_modules node_modules
COPY --from=builder /app/package.json .
COPY --from=builder /app/dist dist
RUN npm prune --production

CMD ["node", "dist/server.js"]
```

## 相关链接

Docker 官方文档：https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#leverage-build-cache
