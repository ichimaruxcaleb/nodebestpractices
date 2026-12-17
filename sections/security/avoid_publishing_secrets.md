# 避免将密钥发布到 npm 仓库

### 一段话解析

应采取预防措施，避免意外将密钥发布到公共 npm 仓库的风险。可以使用 `.npmignore` 文件将特定文件或目录列入黑名单，或者使用 `package.json` 中的 `files` 数组作为白名单。

为了查看 `npm publish` 实际会向仓库发布哪些内容，可以在 `npm publish` 命令中添加 `--dry-run` 标志，从而详细预览生成的 tarball 压缩包内容。

需要注意的是，如果一个项目同时使用了 `.npmignore` 和 `.gitignore` 文件，所有未列在 `.npmignore` 中的文件都会被发布到仓库（即 `.npmignore` 文件会覆盖 `.gitignore`）。这种情况经常造成混淆，并可能导致密钥泄露。开发者可能会更新 `.gitignore` 文件，却忘记同步更新 `.npmignore`，从而导致潜在的敏感文件虽然没有被推送到源码仓库，但仍然被打包进了 npm 包中。

### 代码示例
`.npmignore` 文件示例
```
# 测试
test
coverage

# 构建工具
.travis.yml
.jenkins.yml

# 环境配置
.env
.config

```

`package.json` 中 `files` 数组的用法示例

```json
{ 
  "files" : [
    "dist/moment.js",
    "dist/moment.min.js"
  ]
}
```

### 其他博主的观点

摘自 [Snyk 的 Liran Tal 与 Juan Picado](https://snyk.io/blog/ten-npm-security-best-practices/) 的博客文章：
> ……另一个值得采纳的好做法是利用 `package.json` 中的 `files` 属性，它作为白名单，明确指定要包含在待创建和安装的包中的文件数组（而 ignore 文件则作为黑名单）。`files` 属性和 ignore 文件可以结合使用，以决定哪些文件应被显式包含或排除在包之外。两者同时使用时，`package.json` 中的 `files` 属性优先级高于 ignore 文件。

摘自 [npm 官方博客](https://blog.npmjs.org/post/165769683050/publishing-what-you-mean-to-publish)：
> ……当你运行 `npm publish` 时，npm 会打包当前目录下的所有文件。它会替你决定哪些内容应该包含、哪些应该忽略。为了做出这些决定，它会读取项目目录中多个文件的内容，包括 `.gitignore`、`.npmignore` 以及 `package.json` 中的 `files` 数组。此外，它还会始终包含某些固定文件并忽略另一些固定文件。
