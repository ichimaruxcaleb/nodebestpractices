# 移除开发依赖

<br/><br/>

### 一段话解析

开发依赖（devDependencies）会大幅增加容器的攻击面（即潜在的安全漏洞）以及容器体积。例如，一些影响最深远的 npm 安全事件就源自开发依赖，如 [eslint-scope](https://eslint.org/blog/2018/07/postmortem-for-malicious-package-publishes)，或波及开发依赖包，如 [被 nodemon 使用的 event-stream](https://snyk.io/blog/a-post-mortem-of-the-malicious-event-stream-backdoor/)。出于这些原因，最终交付到生产环境的镜像应当安全且精简。在运行 `npm install` 时加上 `--production` 参数是一个很好的开始，不过运行 `npm ci` 会更加安全，因为它可以确保执行全新安装并强制检查锁文件（lock file）的存在。清理本地缓存还可以额外节省数十 MB 的空间。通常我们需要在容器内使用开发依赖进行测试或调试——在这种情况下，[多阶段构建](./multi_stage_builds.md)可以帮助你区分不同阶段的依赖集合，确保最终镜像中仅保留生产环境所需的依赖。

<br/><br/>

### 代码示例 – 仅安装生产环境依赖

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci --production && npm cache clean --force

# 其余指令写在这里
```

</details>

<br/><br/>

### 代码示例 – 通过多阶段构建安装生产环境依赖

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:14.8.0-alpine AS build

COPY --chown=node:node package.json package-lock.json ./
# ✅ 安全安装
RUN npm ci
COPY --chown=node:node src ./src
RUN npm run build


# 运行时阶段
FROM node:14.8.0-alpine

COPY --chown=node:node --from=build package.json package-lock.json ./
COPY --chown=node:node --from=build node_modules ./node_modules
COPY --chown=node:node --from=build dist ./dist

# ✅ 清理开发依赖包
RUN npm prune --production

CMD [ "node", "dist/app.js" ]
```

</details>


<br/><br/>

### 代码示例反模式 – 在单阶段 Dockerfile 中安装所有依赖

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
# 下方存在两个错误：安装了开发依赖，且在 npm install 后未删除缓存
RUN npm install

# 其余指令写在这里
```

</details>

<br/><br/>

### 博客引用：“npm ci 比常规安装更加严格”

摘自 [npm 官方文档](https://docs.npmjs.com/cli/ci.html)

> 该命令与 `npm-install` 类似，但它专门用于自动化环境，如测试平台、持续集成（CI）和部署——或者任何你希望确保对依赖项执行全新安装的场景。通过跳过某些面向用户的特性，它的速度可以显著快于常规的 `npm install`。此外，它也比常规安装更加严格，这有助于捕获大多数 npm 用户因本地环境增量安装而导致的错误或不一致问题。
