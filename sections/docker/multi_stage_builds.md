# 使用多阶段构建

### 一段话说明

多阶段构建允许将构建环境和运行环境的特定细节分离开来，例如可用的二进制文件、暴露的环境变量，甚至底层的操作系统。将 Dockerfile 拆分为多个阶段有助于减小最终镜像和容器的体积，因为你只会打包运行应用真正需要的内容。有时你需要包含仅在构建阶段才用得到的工具，比如 TypeScript CLI 等开发依赖。你可以在构建阶段安装它们，并在运行阶段仅使用最终的构建产物。这同样意味着你的镜像体积会大幅缩减，因为某些依赖不会被复制过去。你可能还需要在构建阶段暴露某些不应出现在运行时中的环境变量（参见[避免构建期密钥](./avoid-build-time-secrets.md)），例如用于与特定服务通信的 API Key 和密钥。在最终阶段，你可以只复制预先构建好的资源（如 build 目录）或仅限生产环境的依赖（你也可以在后续步骤中再拉取这些依赖）。

### 示例

假设目录结构如下：

```
- Dockerfile
- src/
    - index.ts
- package.json
- yarn.lock
- .dockerignore
- docs/
  - README.md
```

你的 [.dockerignore](../docker/docker-ignore.md) 会预先过滤掉构建和运行应用时不需要的文件。


sections/docker/docker-ignore.md
```
# 不复制现有的 node_modules，我们会在构建时重新拉取
node_modules

# 文档体积较大，Docker 镜像中不需要它们
docs
```

#### 多阶段 Dockerfile

由于 Docker 常用于持续集成（CI）环境，建议使用 `npm ci` 命令（而非 `npm install`）。它速度更快、校验更严格，并且仅使用 `package-lock.json` 中指定的版本，从而减少不一致的情况。更多信息请参阅[此处](https://docs.npmjs.com/cli/ci.html#description)。本示例使用 yarn 作为包管理器，与 `npm ci` 等效的命令是 [`yarn install --frozen-lockfile`](https://classic.yarnpkg.com/en/docs/cli/install/)。

```dockerfile
FROM node:14.4.0 AS build

COPY --chown=node:node . .
RUN yarn install --frozen-lockfile && yarn build


FROM node:14.4.0

USER node
EXPOSE 8080

# 从上一阶段复制构建结果
COPY --chown=node:node --from=build /home/node/app/dist /home/node/app/package.json /home/node/app/yarn.lock ./
RUN yarn install --frozen-lockfile --production

CMD [ "node", "dist/app.js" ]
```

#### 使用不同基础镜像的多阶段 Dockerfile

```dockerfile
FROM node:14.4.0 AS build

COPY --chown=node:node . .
RUN yarn install --frozen-lockfile && yarn build


# 运行时使用精简的基础镜像
FROM node:14.4.0-alpine

USER node
EXPOSE 8080

# 从上一阶段复制构建结果
COPY --chown=node:node --from=build /home/node/app/dist /home/node/app/package.json /home/node/app/yarn.lock ./
RUN yarn install --frozen-lockfile --production

CMD [ "node", "dist/app.js" ]
```

#### 使用不同基础镜像的完整多阶段 Dockerfile

我们的 Dockerfile 将包含两个阶段：第一阶段使用功能完整的 Node.js Docker 镜像构建应用；第二阶段基于精简的 Alpine 镜像运行应用。我们只把构建产物复制到第二阶段，然后再安装生产环境依赖。

```dockerfile
# 从功能完整的 Node.js 基础镜像开始
FROM node:14.4.0 AS build

USER node
WORKDIR /home/node/app

# 复制依赖配置并安装所有依赖
COPY --chown=node:node package.json yarn.lock ./

RUN yarn install --frozen-lockfile

# 复制源代码（及其他相关文件）
COPY --chown=node:node src ./src

# 构建代码
RUN yarn build


# 运行时阶段
FROM node:14.4.0-alpine

# 设置非 root 用户并暴露 8080 端口
USER node
EXPOSE 8080

WORKDIR /home/node/app

# 复制依赖配置并仅安装生产依赖
COPY --chown=node:node package.json yarn.lock ./
RUN yarn install --frozen-lockfile --production

# 从上一阶段复制构建结果
COPY --chown=node:node --from=build /home/node/app/dist ./dist

CMD [ "node", "dist/app.js" ]
```