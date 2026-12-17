# 应用代码不应负责日志路由

<br/><br/>

### 一段话总结

应用代码不应自行处理日志路由，而应当通过日志工具将日志输出到 `stdout/stderr`。“日志路由”指的是收集日志并将其推送到应用或应用进程之外的其他位置，例如将日志写入文件、数据库等。这么做主要基于两点原因：1）关注点分离；2）[现代应用的 12-Factor 最佳实践](https://12factor.net/logs)。

我们通常会在不同服务之间、以及服务内部的代码模块之间谈论“关注点分离”，但这一原则同样适用于偏“基础设施”的组件。应用代码不应该承担本应由基础设施或运行环境（如今最常见的是容器）负责的工作。如果你在应用代码里硬编码了日志存放位置，日后需要变更时该怎么办？那就不得不修改代码并重新部署。此外，在使用基于容器或云平台的基础设施时，容器会随着性能需求弹性扩缩容而随时启动或销毁，我们根本无法确定日志文件最终会落在哪里。因此，应当由运行环境（容器）来决定日志文件的路由去向。应用本身只需把需要记录的内容输出到 `stdout` / `stderr`，而运行环境则负责配置并采集这些日志流，将其路由到目标存储位置。另外，团队中负责指定或修改日志输出目标的往往不是应用开发人员，而是 DevOps 工程师，他们可能并不熟悉应用代码。将日志路由耦合进应用代码也会阻碍他们灵活地调整配置。

<br/><br/>

### 代码示例 – 反模式：将日志路由与应用程序紧耦合

```javascript
const { createLogger, transports, winston } = require('winston');
/**
   * 引入 `winston-mongodb` 将会暴露
   * `winston.transports.MongoDB`
   */
require('winston-mongodb');
 
// 将日志写入两个不同的文件，应用代码现在必须关心这些文件路径
const logger = createLogger({
  transports: [
    new transports.File({ filename: 'combined.log' }),
  ],
  exceptionHandlers: [
    new transports.File({ filename: 'exceptions.log' })
  ]
});
 
// 将日志写入 MongoDB，应用代码现在必须关心数据库日志传输
winston.add(winston.transports.MongoDB, options);
```
采用这种方式时，应用程序不得不同时处理业务/应用逻辑和日志路由逻辑！

<br/><br/>

### 代码示例 – 更好的日志处理方式 + Docker 示例
在应用程序中：
```javascript
const logger = new winston.Logger({
  level: 'info',
  transports: [
    new (winston.transports.Console)()
  ]
});

logger.log('info', 'Test Log Message with some parameter %s', 'some parameter', { anything: 'This is metadata' });
```
然后，在 Docker 容器的 `daemon.json` 中配置：
```json5
{
  "log-driver": "splunk", // 这里仅以 Splunk 为例，也可以是其他日志存储类型
  "log-opts": {
    "splunk-token": "",
    "splunk-url": "",
    //...
  }
}
```
因此，这个示例的完整链路看起来就是：`日志 -> stdout -> Docker 容器 -> Splunk`

<br/><br/>

### 博客引用："O'Reilly"

摘自 [O'Reilly 博客](https://www.oreilly.com/ideas/a-cloud-native-approach-to-logs)：
 > 当你在固定数量的服务器上运行固定数量的实例时，将日志存储在本地磁盘上似乎是合理的。然而，当你的应用可以从 1 个运行实例动态扩展到 100 个，并且你根本不知道这些实例具体运行在哪台机器上时，你就需要借助云服务商来替你完成这些日志的聚合工作。

<br/><br/>

### 引用："12-Factor"

摘自 [12-Factor 日志最佳实践](https://12factor.net/logs)：
 > 十二要素应用从不关心自身输出流的路由或存储。它不应该尝试写入或管理日志文件。相反，每个运行中的进程只需将其事件流无缓冲地写入 stdout。
 
 > 在预发布或生产环境部署中，每个进程的输出流都会被运行环境捕获，与应用的其他所有流汇集在一起，并路由到一个或多个最终目的地，用于查看和长期归档。这些归档目的地对应用来说既不可见也不可配置，而是完全由运行环境管理。

<br/><br/>

### 示例：以 Docker 和 Splunk 为例的架构概览

![alt text](../../assets/images/logging-overview.png "日志路由架构概览")

<br/><br/>
