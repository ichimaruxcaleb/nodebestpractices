# 不要阻塞 Event Loop

<br/><br/>

Node 主要在单线程上运行 Event Loop，并轮转处理多个队列。高复杂度运算、大型 JSON 解析、对超大数组执行逻辑操作、不安全的正则表达式查询以及大规模 I/O 操作等，都可能导致 Event Loop 停滞。将 CPU 密集型任务卸载到专用服务（例如任务服务器），或者将长耗时任务拆分为小步骤后交给 Worker Pool 处理，都是避免阻塞 Event Loop 的常见做法。

### 示例：阻塞 Event Loop
来看一个来自 [Node Clinic](https://clinicjs.org/documentation/doctor/05-fixing-event-loop-problem) 的示例。
```javascript
function sleep (ms) {
  const future = Date.now() + ms
  while (Date.now() < future);
}

server.get('/', (req, res, next) => {
  sleep(30)
  res.send({})
  next()
})
```

当我们对这个应用进行基准测试时，就能看到由长时间的 `while` 循环引起的延迟。

### 运行基准测试
`clinic doctor --on-port 'autocannon localhost:$PORT' -- node slow-event-loop`

### 测试结果

```
┌─────────┬────────┬────────┬────────┬────────┬───────────┬──────────┬───────────┐
│ Stat    │ 2.5%   │ 50%    │ 97.5%  │ 99%    │ Avg       │ Stdev    │ Max       │
├─────────┼────────┼────────┼────────┼────────┼───────────┼──────────┼───────────┤
│ Latency │ 270 ms │ 300 ms │ 328 ms │ 331 ms │ 300.56 ms │ 38.55 ms │ 577.05 ms │
└─────────┴────────┴────────┴────────┴────────┴───────────┴──────────┴───────────┘
┌───────────┬─────────┬─────────┬─────────┬────────┬─────────┬───────┬─────────┐
│ Stat      │ 1%      │ 2.5%    │ 50%     │ 97.5%  │ Avg     │ Stdev │ Min     │
├───────────┼─────────┼─────────┼─────────┼────────┼─────────┼───────┼─────────┤
│ Req/Sec   │ 31      │ 31      │ 33      │ 34     │ 32.71   │ 1.01  │ 31      │
├───────────┼─────────┼─────────┼─────────┼────────┼─────────┼───────┼─────────┤
```

## Event Loop 示意图
![Event Loop](../../assets/images/event-loop.png "Event Loop")


### “要让你的 Node 服务器保持高速运转，有一条很好的经验法则：_只要在任意时刻与每个客户端相关的工作量都足够‘小’，Node 就会很快_。”
摘自 Node.js 官方文档 - [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/docs/guides/dont-block-the-event-loop/)

> Node.js 可扩展性的秘诀在于，它使用少量的线程来处理大量的客户端请求。
> 如果 Node.js 能用更少的线程完成工作，就可以把更多的系统时间和内存用于服务客户端，而不是消耗在线程的空间与时间开销（如内存占用、上下文切换）上。
> 但正因为 Node.js 只有很少的线程，你必须合理地组织应用结构来善加利用它们。
>
> 要让你的 Node.js 服务器保持高速运转，有一条很好的经验法则：只要在任意时刻与每个客户端相关的工作量都足够“小”，Node.js 就会很快。
> 这条原则同时适用于 Event Loop 上的回调以及 Worker Pool 中的任务。

### “大多数人前几个 Node.js 应用会失败，仅仅是因为缺乏对 Event Loop、错误处理和异步编程等概念的理解”
摘自 Deepal 的博客 - [Event Loop Best Practices — NodeJS Event Loop Part 5](https://blog.insiderattack.net/event-loop-best-practices-nodejs-event-loop-part-5-e29b2b50bfe2)
