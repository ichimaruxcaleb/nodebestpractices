# 监控！

<br/><br/>

### 一段话解释

从最基本的层面来说，监控意味着当生产环境出现问题时，你能够*轻松*察觉——例如通过邮件或 Slack 收到告警通知。真正的挑战在于挑选一套既能满足需求、又不会让预算捉襟见肘的工具组合。建议先明确保障系统健康状态必须关注的核心指标：CPU、服务器内存、Node 进程内存（小于 1.4GB）、最近一分钟的错误数、进程重启次数以及平均响应时间。之后，再考虑你可能希望引入的进阶功能并将其列入清单。这类高阶监控功能包括：数据库性能分析（DB profiling）、跨服务链路追踪（即衡量完整业务事务耗时）、前端监控集成、向自定义 BI 客户端暴露原始数据、Slack 通知等。

要实现这些高阶特性，往往需要繁琐的配置，或者采购 Datadog、NewRelic 等商业产品。遗憾的是，即便只是实现基础监控也并非易事——因为部分指标属于硬件层面（如 CPU），另一些则源自 Node 进程内部（如内部错误），因此几乎所有开箱即用的工具都需要额外配置才能覆盖全面。例如，云厂商提供的监控方案（如 [AWS CloudWatch](https://aws.amazon.com/cloudwatch/)、[Google StackDriver](https://cloud.google.com/stackdriver/)）能直接呈现硬件指标，却无法洞察应用内部行为；另一方面，像 ElasticSearch 这类基于日志的方案默认又缺乏硬件视图。解决之道是在现有方案基础上补齐缺失的指标。例如一种常见做法是将应用日志发送到 [Elastic Stack](https://www.elastic.co/products)，同时配置额外的采集代理（如 [Beat](https://www.elastic.co/products)）来上报硬件相关信息，从而获得完整的监控视图。

<br/><br/>

### 监控示例：AWS CloudWatch 默认仪表盘（难以提取应用内部指标）

![AWS CloudWatch 默认仪表盘：难以提取应用内部指标](../../assets/images/monitoring1.png)

<br/><br/>

### 监控示例：StackDriver 默认仪表盘（难以提取应用内部指标）

![StackDriver 默认仪表盘：难以提取应用内部指标](../../assets/images/monitoring2.jpg)

<br/><br/>

### 监控示例：使用 Grafana 作为可视化原始数据的 UI 层

![使用 Grafana 作为可视化原始数据的 UI 层](../../assets/images/monitoring3.png)

<br/><br/>

### 其他博主的观点

摘自博客 [Rising Stack](https://blog.risingstack.com/node-js-performance-monitoring-with-prometheus/)：

> …我们建议你为所有服务监控以下信号：
> 错误率（Error Rate）：因为错误直接面向用户，会立刻影响你的客户。
> 响应时间（Response time）：因为延迟直接影响客户体验和业务指标。
> 吞吐量（Throughput）：流量数据有助于你结合上下文理解错误率和延迟上升的原因。
> 饱和度（Saturation）：它反映服务的“负载饱满度”。如果 CPU 使用率已达 90%，系统还能承受更多流量吗？…
