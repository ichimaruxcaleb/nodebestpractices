# 理解镜像 tag 与 digest 的区别，并谨慎使用 `:latest` 标签

### 一段话解析

在生产环境中，安全性和稳定性至关重要，此时仅仅追求“便利”通常不是最佳的决策依据。此外，`:latest` 是 Docker 的默认标签。这意味着如果开发者忘记显式指定标签，就会意外地将新版本的镜像推送为 `latest`；而如果系统正好依赖 `latest` 标签作为最新的生产镜像，这可能会导致完全意想不到的严重后果。

### 代码示例：

```bash
$ docker build -t company/image_name:0.1 .
# :latest 镜像未更新
$ docker build -t company/image_name
# :latest 镜像已更新
$ docker build -t company/image_name:0.2 .
# :latest 镜像未更新
$ docker build -t company/image_name:latest .
# :latest 镜像已更新
```

### 其他博主的观点
摘自 [Vladislav Supalov](https://vsupalov.com/docker-latest-tag/) 的博客：
> 有些人以为 `:latest` 总是指向最近推送的镜像版本。事实并非如此。

摘自 [Docker 成功中心](https://success.docker.com/article/images-tagging-vs-digests)
> 

<br/>
