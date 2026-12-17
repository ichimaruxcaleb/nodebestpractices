# 防止恶意正则表达式使单线程执行过载

### 一句话解析

使用正则表达式（RegEx）的固有风险在于解析文本和匹配给定模式所需的计算资源。对于以单线程 Event Loop 为核心的 Node.js 平台而言，执行正则表达式模式匹配这类 CPU 密集型操作会导致应用程序失去响应。
应尽可能避免使用正则表达式，或者将这类校验交给 [validator.js](https://github.com/chriso/validator.js) 等专用库，亦或使用 [safe-regex](https://github.com/substack/safe-regex) 检查正则表达式模式是否安全。

以下为 [OWASP 列举的](https://www.owasp.org/index.php/Regular_expression_Denial_of_Service_-_ReDoS)部分存在漏洞的正则表达式示例：
* (a|aa)+
* ([a-zA-Z]+)*

<br/><br/>

### 代码示例 – 检测指数级耗时正则并用 validator 替代正则

```javascript
const saferegex = require('safe-regex');
const emailRegex = /^([a-zA-Z0-9])(([\-.]|[_]+)?([a-zA-Z0-9]+))*(@){1}[a-z0-9]+[.]{1}(([a-z]{2,3})|([a-z]{2,3}[.]{1}[a-z]{2,3}))$/;

// 应输出 false，因为 emailRegex 容易受到 ReDoS 攻击
console.log(saferegex(emailRegex));

// 用 validator 替代正则表达式模式：
const validator = require('validator');
console.log(validator.isEmail('liran.tal@gmail.com'));
```

<br/><br/>

### 书籍摘录：“存在漏洞的正则表达式通常会对重复捕获组再次应用重复匹配”

摘自 Liran Tal 所著《[Essential Node.js Security](https://leanpub.com/nodejssecurity)》一书：
> 程序员经常使用正则表达式来校验用户输入是否符合预期条件。存在漏洞的正则表达式，通常是指对一个本身带有重复匹配的捕获组再次应用了重复限定符，而待匹配的字符串由符合该模式的后缀加上不匹配该捕获组的字符组成。
