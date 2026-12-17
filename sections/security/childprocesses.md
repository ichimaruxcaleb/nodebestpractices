# 谨慎使用子进程

### 一段话解析

子进程虽然功能强大，但使用时务必保持谨慎。如果无法完全避免传入用户输入，就必须对其进行严格的净化处理（sanitize）。
未经净化的输入直接执行系统级逻辑会带来无穷的隐患，从远程代码执行到敏感系统数据泄露，甚至造成数据丢失。准备工作检查清单可以参考以下几条：

- 尽可能避免在子进程中使用用户输入；如果无法避免，必须对其进行校验和净化
- 通过用户/用户组身份限制父进程和子进程的权限
- 在隔离环境中运行进程，以防其他防护措施失效时产生意外的副作用

### 代码示例：未净化的子进程执行带来的危险

```javascript
const { exec } = require('child_process');

...

// 举例来说，假设一个脚本接收两个参数，其中一个是未经净化的用户输入
exec('"/path/to/test file/someScript.sh" --someOption ' + input);

// -> 想象一下，如果用户只需输入类似 '&& rm -rf --no-preserve-root /' 的内容会发生什么
// 你将面临一个不堪设想的“惊喜”
```

### 更多资源

摘自 Node.js 子进程[官方文档](https://nodejs.org/dist/latest-v8.x/docs/api/child_process.html#child_process_child_process_exec_command_options_callback)：

> 切勿将未经净化的用户输入传递给此函数。任何包含 shell 元字符的输入都可能被用来触发任意命令执行。
