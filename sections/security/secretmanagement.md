# 将密钥从配置文件中提取出来，或使用 npm 包对其进行加密

### 一段话解释

为 Node.js 应用提供密钥和机密信息访问权限最常见也最安全的方法，是将它们存储在应用运行所在系统的环境变量中。设置完成后，即可通过全局的 `process.env` 对象进行访问。
检验应用是否已将所有配置正确地从代码中抽离的一个试金石是：代码库能否在任何时刻开源，而不会泄露任何凭证。

对于极少数确实需要将机密信息保存在源码控制中的场景，可以使用 [cryptr](https://www.npmjs.com/package/cryptr) 等软件包，使其以加密形式而非明文形式存储。

此外还有多种工具可以利用 git commit 审计提交记录与提交信息，以防意外提交机密信息，例如 [git-secrets](https://github.com/awslabs/git-secrets)。

### 代码示例

访问存储在环境变量中的 API 密钥：

```javascript
    const azure = require('azure');

    const apiKey = process.env.AZURE_STORAGE_KEY;
    const blobService = azure.createBlobService(apiKey);
```

使用 `cryptr` 存储加密后的密钥：

```javascript
const Cryptr = require('cryptr');
const cryptr = new Cryptr(process.env.SECRET);
 
let accessToken = cryptr.decrypt('e74d7c0de21e72aaffc8f2eef2bdb7c1');
 
console.log(accessToken);  // 输出解密后的字符串，该明文未存储在源码控制中
```

### 其他博主的观点

> 环境变量很容易在不同部署之间更改，而无需修改任何代码；与配置文件不同，它们几乎不会被意外提交到代码仓库中；与自定义配置文件或 Java System Properties 等其他配置机制不同，它们是与语言和操作系统无关的通用标准。[摘自：The 12 factor app](https://12factor.net/config)
