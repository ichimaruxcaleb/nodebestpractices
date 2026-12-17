# 避免使用 JS `eval` 语句

### 一段话解析

`eval()`、`setTimeout()`、`setInterval()` 和 `new Function()` 是在 Node.js 中经常用到的全局函数，它们可以接收一个表示 JavaScript 表达式、语句或语句序列的字符串参数。使用这些函数的安全隐患在于，不可信的用户输入有可能进入代码执行流程，进而导致服务器沦陷——因为执行用户提供的代码本质上就相当于允许攻击者执行你拥有权限的任意操作。建议重构代码，避免在可能传入并执行用户输入的场景下依赖这些函数。

### 代码示例

```javascript
// 攻击者设法输入的恶意代码示例
const userInput = "require('child_process').spawn('rm', ['-rf', '/'])";

// 执行了恶意代码
eval(userInput);
```

### 其他博主的观点

摘自 [Liran Tal](https://leanpub.com/nodejssecurity) 所著的《Essential Node.js Security》一书：
> 从安全角度来看，`eval()` 函数可能是 JavaScript 中最令人避之不及的特性之一。它会将一个 JavaScript 字符串当作文本来解析，并像真正的 JavaScript 代码一样去执行它。如果再将其与可能流入 `eval()` 的不可信用户输入混在一起，无异于酿成一场灾难，最终可能导致服务器完全失陷。
