# 避免使用变量加载模块

### 一段话解释

避免使用作为参数传入的路径来 `require`/`import` 其他文件，因为该路径可能来源于用户输入。这条规则同样适用于常规的文件访问（例如 `fs.readFile()`），或其他使用源自用户输入的动态变量访问敏感资源的场景。

### 代码示例

```javascript
// 不安全，因为 helperPath 变量可能已被用户输入修改
const badWayToRequireUploadHelpers = require(helperPath);

// 安全
const uploadHelpers = require('./helpers/upload');
```
