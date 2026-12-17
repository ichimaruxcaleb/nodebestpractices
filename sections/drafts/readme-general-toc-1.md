<!--- # Node.js Best Practices -->
<!--- ![Node.js Best Practices](../../assets/images/banner-2.jpg) -->
<h1 align="center">
  <img src="../../assets/images/banner-2.jpg" alt="Node.js Best Practices" />
</h1>

<img src="https://img.shields.io/badge/⚙%20Item%20count%20-%2053%20Best%20practices-blue.svg" alt="53 items"/> <img src="https://img.shields.io/badge/%F0%9F%93%85%20Last%20update%20-%206%20days%20ago-green.svg" alt="Last update: 7 days ago"/> <img src="https://img.shields.io/badge/%E2%9C%94%20Updated%20For%20Version%20-%20Node%208.4-brightgreen.svg" alt="Updated for Node v.8.4"/>

<!--- ![Node.js Best Practices](../../assets/images/banner-1.png) -->

# 欢迎来到 Node.js 最佳实践

欢迎来到最全面的 Node.js 最佳实践合集。以下内容汇集自各大高排名书籍与技术文章并持续更新——阅读本指南时，你可以放心不会遗漏任何重要技巧。请不必拘束，我们非常欢迎通过 PR、Issue 或 Gitter 一起交流讨论。

## 目录

* [项目搭建实践 (18)](#项目搭建实践)
* [代码风格实践 (11)](#代码风格实践)
* [错误处理实践 (14)](#错误处理实践)
* [生产环境实践 (21)](#生产环境实践)
* [测试实践 (9)](#部署实践)
* [安全实践 (8)](#安全实践)


<br/><br/>
# `项目搭建实践`

## ✔ 1. 按功能划分项目结构（“微服务”）

**TL&DR：** 大型应用最糟糕的陷阱，就是拥有一个包含数百个依赖的庞大代码库，导致开发者每次集成新功能时都被拖慢脚步。将其拆分为小单元，可以确保每个单元保持简单且易于维护。这种策略会把复杂度上移到更高层级——也就是跨组件交互的设计。

**否则：** 开发新功能时只修改少数几个对象，就需要评估这些改动会如何影响几十个依赖方，每次部署都会让人提心吊胆。

🔗 [**了解更多：按功能划分结构***](../errorhandling/asyncerrorhandling.md)

<br/><br/>

## ✔ 2. 为应用分层，把 Express 限制在自身边界内

**TL&DR：** 经常能看到 Express API 把 Express 对象（`req`、`res`）一路传给业务逻辑层和数据层，有时甚至传给每一个函数——这会让你的应用强依赖于 Express，只能通过 Express 来调用。万一你的代码需要被测试控制台或 CRON 定时任务调用怎么办？正确做法是自行创建一个包含用户角色等横切关注点属性的上下文对象并注入其他层，或者使用 continuation local storage 这类“线程级变量”库。

**否则：** 应用只能通过 Express 访问，并且需要编写复杂的测试 Mock。

🔗 [**了解更多：按功能划分结构***](../errorhandling/asyncerrorhandling.md)

<br/><br/>

## ✔ 3. 配置带有 Node 专用插件的 ESLint

**TL&DR：** 监控是一场赶在客户之前发现问题的博弈——这显然应当被赋予前所未有的重要性。市场上的方案琳琅满目，因此建议从定义必须跟踪的基础指标开始（我的建

**否则：** 你最终会得到一个难以推理排查的黑盒，然后不得不回头重写所有日志语句来补充额外信息。

🔗 [**了解更多：按功能划分结构***](../errorhandling/asyncerrorhandling.md)


<br/><br/><br/>

# `代码风格实践`


<br/><br/><br/>

# `错误处理实践`

<p align="right"><a href="#目录">⬆ 返回顶部</a></p>

## ✔ 使用 async-await 处理异步错误

* **TL;DR：** 用回调风格处理异步错误恐怕是通往地狱最快的方式（即所谓的“回调金字塔”）。你能送给代码最好的礼物，就是改用成熟的 Promise 库或 `async-await`，它们能提供像 `try-catch` 一样紧凑且熟悉的语法。

* **否则：** Node.js 的回调风格 `function(err, response)` 很容易把代码引向难以维护的境地，因为它把错误处理和正常业务代码混在一起，导致过度嵌套和别扭的编码模式。

🔗 [**使用 async-await 处理异步错误**](../errorhandling/asyncerrorhandling.md)

<br/><br/><br/>

# `生产环境实践`

<br/><br/><br/>

# `部署实践`

<br/><br/><br/>

# `安全实践`
