# 对 Dockerfile 进行静态检查（Lint）

### 一段话解析

正如我们会对核心应用代码进行 Lint 检查，以遵循最佳实践并在问题爆发前消除隐患和 Bug 一样，我们也应当对 Dockerfile 进行 Lint 检查。对 Dockerfile 进行 Lint 检查意味着只需付出极小的努力，就能提高及时发现生产环境隐患的几率。例如，它可以确保 Dockerfile 中指定的逻辑和指令不存在结构性问题，如尝试从不存在的构建阶段复制文件、从未知的在线仓库复制内容、使用高权限用户（`SUDO`）运行应用等等。开源 Dockerfile 检查工具 [Hadolint](https://github.com/hadolint/hadolint) 既可以手动运行，也可以集成到 CI 流程中，用于检查你的 Dockerfile。Hadolint 是一款专门的 Dockerfile Linter，旨在践行 [Docker 最佳实践](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)。


<br/>

### 代码示例：使用 hadolint 检查 Dockerfile

```bash 
hadolint production.Dockerfile
hadolint --ignore DL3003 --ignore DL3006 <Dockerfile> # 排除特定规则
hadolint --trusted-registry my-company.com:500 <Dockerfile> # 当使用不受信任的 FROM 镜像时发出警告
```

### 其他博主的观点

摘自 [Josh Reichardt](https://thepracticalsysadmin.com/lint-your-dockerfiles-with-hadolint/) 的博客：
> 如果你还没有养成对 Dockerfile 进行 Lint 检查的习惯，现在就应该开始。代码 Lint 检查是软件开发中的常见实践，有助于在问题和 Bug 真正造成影响之前发现、识别并消除它们。对代码进行 Lint 检查的主要好处之一，就是能够在那些棘手的小 Bug 有机会演变成大问题之前将其识别并消灭。

摘自 [Jamie Phillips](https://www.phillipsj.net/posts/hadolint-linting-your-dockerfile/) 的博客：
> 开发中通常会使用 Linter 来帮助团队检测程序错误和风格问题。Hadolint 是一款使用 Haskell 编写、专门面向 Dockerfile 的 Linter。该工具根据 Docker 概述的最佳实践进行校验，并采用了一种巧妙的方式来解析 Dockerfile，非常值得体验。它支持所有主流平台，本教程将利用容器在示例 Dockerfile 上执行 Lint 检查。
<br/>
