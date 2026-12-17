# 使用 .dockerignore 防止密钥泄露

<br/><br/>

### 一段话说明

Docker build 命令会通过虚拟网络将本地文件复制到构建上下文环境中。务必小心——开发环境和 CI 目录中往往包含 `.npmrc`、`.aws`、`.env` 等敏感文件及密钥。如果处理不当，Docker 镜像就可能把这些密钥打包进去，并暴露在不安全的环境（例如 Docker 镜像仓库、合作伙伴服务器）中。在更理想的实践中，Dockerfile 应当明确声明要复制哪些文件；在此基础上，还应添加一个 `.dockerignore` 文件作为最后一道安全防线，过滤掉不必要的目录和潜在的密钥文件。这样做还能加快构建速度——排除生产环境用不到的常见开发目录（例如 `.git`、测试结果、IDE 配置），构建器就能更充分地利用缓存并获得更高的性能。

<br/><br/>

### 代码示例 – 适用于 Node.js 的优秀默认 .dockerignore

<details>

<summary><strong>.dockerignore</strong></summary>

```
**/node_modules/
**/.git
**/README.md
**/LICENSE
**/.vscode
**/npm-debug.log
**/coverage
**/.env
**/.editorconfig
**/.aws
**/dist
```

</details>

<br/><br/>

### 反模式代码示例 – 递归复制所有文件

<details>

<summary><strong>Dockerfile</strong></summary>

```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
# 下面这行会复制所有文件
COPY . .

# 其余配置放在此处

```

</details>
