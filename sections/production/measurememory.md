# 测量并监控内存使用情况

<br/><br/>

### 一段话总结

在理想情况下，Web 开发者本不该操心内存泄漏问题。但在现实中，内存问题是 Node 中一个众所周知且必须警惕的常见陷阱。最重要的是，必须持续监控内存使用情况。在开发环境和小型生产站点中，你可以借助 Linux 命令或诸如 `node-inspector`、`memwatch` 等 npm 工具与库进行手动测量。这类手动方式的主要缺点在于需要人工持续盯着监控——而对于严肃的生产环境站点来说，使用功能完善的监控工具（例如 AWS CloudWatch、DataDog 或任何类似的主动监控系统）在发生内存泄漏时及时发出告警，则是绝对必要的。此外，还有一些开发规范有助于预防内存泄漏：避免在全局作用域存储数据、对大小不确定的数据使用流（Stream），以及使用 `let` 和 `const` 限制变量作用域。

<br/><br/>

### 其他博客怎么说

* 摘自博客 [Dynatrace](https://www.dynatrace.com/news/blog/understanding-garbage-collection-and-hunting-memory-leaks-in-node-js/)：
> ……“正如我们已经了解到的，在 Node.js 中，JavaScript 会由 V8 编译为原生代码。生成的原生数据结构与原始代码中的表示形式大相径庭，并完全由 V8 管理。这意味着在 JavaScript 中我们无法主动分配或释放内存。V8 使用一种广为人知的机制——垃圾回收（Garbage Collection）来解决这一问题。”

* 摘自博客 [Dynatrace](http://blog.argteam.com/coding/hardening-node-js-for-production-part-2-using-nginx-to-avoid-node-js-load)：
> ……“尽管这个示例的结果很明显，但排查流程始终是一样的：
每隔一段时间并在分配相当数量的内存之后生成堆快照（Heap Dump）
对比多份堆快照，找出哪些对象的内存占用在持续增长”

* 摘自博客 [Rising Stack](https://blog.risingstack.com/finding-a-memory-leak-in-node-js/)：
> ……“默认情况下，Node.js 最多会尝试使用约 1.5GB 的内存；如果运行在内存更小的系统上，则必须为其设置上限。这是预期行为，因为垃圾回收是一项开销很大的操作。
解决这一问题的方法是在启动 Node.js 进程时添加额外参数：
`node --max_old_space_size=400 server.js --production`”
“为什么垃圾回收开销很大？V8 JavaScript 引擎采用的是 Stop-The-World 垃圾回收机制。在实际运行中，这意味着在进行垃圾回收期间，程序会暂停执行。”
