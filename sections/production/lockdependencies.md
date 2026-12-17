# 锁定依赖版本

<br/><br/>

### 一段话总结

你的代码通常会依赖许多外部包，假设它在本地引入并使用了 momentjs-2.1.4，而在默认情况下，当你部署到生产环境时，npm 可能会拉取 momentjs 2.1.5，而后者不幸引入了一些新的 bug。通过 npm 配置文件以及 `--save-exact=true` 参数，可以指示 npm 严格引用已安装的**精确**版本，这样下次运行 `npm install`（无论是在生产环境，还是在即将交付测试的 Docker 容器中）时，都会拉取完全相同的依赖版本。为此，从 npm 5 版本开始，每次安装依赖时都会生成一个 `package-lock.json` 文件。该锁定文件记录并固定了所有直接依赖和子依赖的精确版本。只要将该文件提交到代码库中，之后任何获取到该应用副本并执行安装的环境，都会安装完全相同版本的依赖。

<br/><br/>

### 代码示例：指示 npm 使用精确版本的 .npmrc 文件

```npmrc
// 在项目目录下保存为 .npmrc 文件
save-exact:true
```

<br/><br/>

### 代码示例：npm 5 依赖锁定文件 – package-lock.json

```json
{
  "name": "package-name",
  "version": "1.0.0",
  "lockfileVersion": 1,
  "dependencies": {
    "cacache": {
      "version": "9.2.6",
      "resolved": "https://registry.npmjs.org/cacache/-/cacache-9.2.6.tgz",
      "integrity": "sha512-YK0Z5Np5t755edPL6gfdCeGxtU0rcW/DBhYhYVDckT+7AFkCCtedf2zru5NRbBLFk6e7Agi/RaqTOAfiaipUfg=="
    },
    "duplexify": {
      "version": "3.5.0",
      "resolved": "https://registry.npmjs.org/duplexify/-/duplexify-3.5.0.tgz",
      "integrity": "sha1-GqdzAC4VeEV+nZ1KULDMquvL1gQ=",
      "dependencies": {
        "end-of-stream": {
          "version": "1.0.0",
          "resolved": "https://registry.npmjs.org/end-of-stream/-/end-of-stream-1.0.0.tgz",
          "integrity": "sha1-1FlucCc0qT5A6a+GQxnqvZn/Lw4="
        }
      }
    }
  }
}
```
