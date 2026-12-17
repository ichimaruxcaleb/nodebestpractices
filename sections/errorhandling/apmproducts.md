# 使用 APM 产品发现错误和宕机


### 一段话解释

异常（Exception）!= 错误（Error）。传统的错误处理通常假定异常是由代码本身的问题引起的，但应用错误还可能表现为慢代码路径、API 宕机、计算资源不足等多种形式。这正是 APM（应用性能管理）产品的用武之地——它们只需极少的配置，就能帮你主动发现大量“潜藏”的问题。APM 产品的常见功能包括：当 HTTP API 返回错误时触发告警、检测 API 响应时间是否低于特定阈值、识别“代码坏味道（code smells）”、监控服务器资源、提供包含 IT 指标的运维智能仪表盘等众多实用特性。大多数厂商都提供免费套餐。

### 维基百科对 APM 的定义

在信息技术与系统管理领域，应用性能管理（Application Performance Management，简称 APM）是指对软件应用程序的性能与可用性进行监控和管理。APM 致力于检测并诊断复杂的应用性能问题，以维持预期的服务水平。APM 是“将 IT 指标转化为业务意义（即业务价值）”的过程。以下是主要的产品与细分领域。

### 了解 APM 市场

APM 产品主要分为三大领域：

1. 网站或 API 监控 —— 通过 HTTP 请求持续监控服务可用性与性能的外部服务。通常几分钟即可完成配置。代表产品包括：[Pingdom](https://www.pingdom.com/)、[Uptime Robot](https://uptimerobot.com/) 和 [New Relic](https://newrelic.com/application-monitoring)

2. 代码插桩（Code instrumentation） —— 需要在应用程序中嵌入探针（agent）的产品类别，用于实现慢代码检测、异常统计、性能监控等功能。代表产品包括：New Relic、App Dynamics

3. 运维智能仪表盘 —— 这类产品专注于为运维团队提供关键指标与精选监控视图，帮助他们轻松掌握应用的整体运行性能。通常需要聚合多种信息来源（应用日志、数据库日志、服务器日志等），并进行前期的仪表盘设计工作。代表产品包括：[Datadog](https://www.datadoghq.com/)、[Splunk](https://www.splunk.com/)、[Zabbix](https://www.zabbix.com/)



 ### 示例：UpTimeRobot.Com – 网站监控仪表盘
![网站监控仪表盘](../../assets/images/uptimerobot.jpg "网站监控仪表盘")

 ### 示例：AppDynamics.Com – 结合代码插桩的端到端监控
![结合代码插桩的端到端监控](../../assets/images/app-dynamics-dashboard.png "结合代码插桩的端到端监控")
