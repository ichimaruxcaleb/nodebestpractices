# 使用成熟的日志库以提高错误可见性

### 一段话说明

我们都很喜欢用 `console.log`，但在严肃的生产项目中，必须使用像 [Pino][pino]（一个专注于性能的新兴选择）这样可靠且具备持久化能力的日志库。高性能日志工具可以帮助定位错误和潜在问题。日志记录的最佳实践包括：

1. 使用不同的日志级别（`debug`、`info`、`error`）频繁记录日志。
2. 记录日志时，将上下文信息作为 JSON 对象一并输出。
3. 使用日志查询 API（许多日志库内置）或日志查看软件监控并过滤日志。
4. 通过 [Splunk][splunk] 等运维智能工具对外暴露并整理分析日志语句。

[pino]: https://www.npmjs.com/package/pino
[splunk]: https://www.splunk.com/

### 代码示例

```JavaScript
const pino = require('pino');

// 集中管理的 logger 对象
const logger = pino();

// 在业务代码中使用 logger 记录日志
logger.info({ anything: 'This is metadata' }, 'Test Log Message with some parameter %s', 'some parameter');
```

### 博客引用：“日志库需求”

摘自 StrongLoop 博客（Alex Corbatchev 于 2014 年 6 月 24 日发表的《Comparing Winston and Bunyan Node.js Logging》）：

> 让我们明确一下（对日志库的）几项核心需求：
> 1. 为每行日志加上时间戳。这一点不言自明——你必须能够判断每条日志是什么时候产生的。
> 2. 日志格式应当同时易于人类阅读和机器解析。
> 3. 支持配置多个目标输出流。例如，你可以把跟踪日志写入一个文件，但当遇到错误时，除了写入同一文件，还同时写入错误日志文件并发送邮件告警。

### Winston 去哪了？

想了解为什么传统热门日志库（如 Winston）可能未包含在当前的推荐最佳实践列表中，请参阅 [#684][#684]。

[#684]: https://github.com/goldbergyoni/nodebestpractices/issues/684
