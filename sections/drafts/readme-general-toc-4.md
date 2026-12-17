<!--- # Node.js Best Practices -->
<!--- ![Node.js Best Practices](../../assets/images/banner-2.jpg) -->
<h1 align="center">
  <img src="../../assets/images/banner-4.jpg" alt="Node.js Best Practices" />
</h1>

<img src="https://img.shields.io/badge/⚙%20Item%20count%20-%2053%20Best%20practices-blue.svg" alt="53 items"/> <img src="https://img.shields.io/badge/%F0%9F%93%85%20Last%20update%20-%206%20days%20ago-green.svg" alt="Last update: 7 days ago"/> <img src="https://img.shields.io/badge/%E2%9C%94%20Updated%20For%20Version%20-%20Node%208.4-brightgreen.svg" alt="Updated for Node v.8.4"/>

<!--- ![Node.js Best Practices](../../assets/images/banner-1.png) -->

# 欢迎来到 Node.js 最佳实践

欢迎来到最全面的 Node.js 最佳实践合集，据我们了解，它也是所有编程语言中规模最大的最佳实践集合（超过 53 项内容）。以下内容汇集自所有高评价的书籍和文章，并持续更新——阅读本文档，你可以放心不会遗漏任何重要技巧。请随时参与其中，我们非常欢迎通过 PR、Issue 或 Gitter 进行讨论。

## 目录
* [项目设置实践 (18)](#项目设置实践)
* [代码风格实践 (11) ](#代码风格实践)
* [错误处理实践 (14) ](#错误处理实践)
* [上线生产实践 (21) ](#上线生产实践)
* [测试实践 (9) ](#部署实践)
* [安全实践 (8) ](#安全实践)

<br/><br/>
# `项目设置实践`

## ![](../../assets/images/checkbox-sm.png) 1. 按功能划分解决方案结构（“微服务”）

**TL&DR：** 大型应用最糟糕的陷阱在于庞大的代码库中存在数百个依赖关系，拖慢开发者引入新功能的速度。将系统拆分为小单元可以确保每个单元保持简单且极易维护。这种策略将复杂度提升到了更高层级——即设计跨组件的交互方式。

**否则：** 仅修改少数几个对象来开发新功能时，就需要评估这些变更可能会如何影响几十个依赖方，每次部署都会让人提心吊胆。

🔗 [**了解更多：按功能划分结构*](../errorhandling/asyncerrorhandling.md)

<br/><br/>

## ![](../../assets/images/checkbox-sm.png) 2. 对应用进行分层，将 Express 限制在其边界之内

**TL&DR：** 常见的问题是 Express API 将 Express 对象（`req`、`res`）传递给业务逻辑层和数据层，有时甚至传递给每一个函数——这会导致应用依赖 Express 且只能通过 Express 访问。如果你的代码需要通过测试控制台或 CRON 定时任务来调用该怎么办？相反，你应该创建自己的上下文对象，将用户角色等横切关注点属性注入到其他层中，或者使用如 continuation-local-storage 这类“线程级变量”库。

**否则：** 应用只能通过 Express 访问，并且需要编写复杂的测试 Mock。

🔗 [**了解更多：按功能划分结构*](../errorhandling/asyncerrorhandling.md)

<br/><br/>

## ![](../../assets/images/checkbox-sm.png) 3. 使用 Node 专用插件配置 ESLint

**TL&DR：** 监控是在客户发现问题之前先一步发现问题的博弈——显然应当对此给予前所未有的重视。市场上的方案琳琅满目，因此不妨先从定义必须跟踪的基础指标开始（我建

**否则：** 最终你会得到一个难以推理的黑盒，然后不得不开始重写所有日志语句来补充额外信息。

🔗 [**了解更多：按功能划分结构*](../errorhandling/asyncerrorhandling.md)



<br/><br/>

## 其余 15 条内容将在此处展示

<br/><br/><br/>
# `代码风格实践`

## ![](../../assets/images/checkbox-sm.png) 1. 使用 async-await

**TL&DR：** 监控是在客户发现问题之前先一步发现问题的博弈——显然应当对此给予前所未有的重视。市场上的方案琳琅满目，因此不妨先从定义必须跟踪的基础指标开始（我建

**否则：** 最终你会得到一个难以推理的黑盒，然后不得不开始重写所有日志语句来补充额外信息。

🔗 [**了解更多：按功能划分结构*](../errorhandling/asyncerrorhandling.md)

<br/><br/>

## ![](../../assets/images/checkbox-sm.png) 2. 拆分为小型的类或对象

**TL&DR：** 监控是在客户发现问题之前先一步发现问题的博弈——显然应当对此给予前所未有的重视。市场上的方案琳琅满目，因此不妨先从定义必须跟踪的基础指标开始（我建

**否则：** 最终你会得到一个难以推理的黑盒，然后不得不开始重写所有日志语句来补充额外信息。

🔗 [**了解更多：按功能划分结构*](../errorhandling/asyncerrorhandling.md)

<br/><br/><br/>
# `错误处理实践`
<p align="right"><a href="#目录">⬆ 返回顶部</a></p>

## <img src="../../assets/images/checkbox-sm.png"/> 使用 async-await 处理异步错误

**TL;DR：** 用回调风格处理异步错误可能是通往地狱的最快途径（即所谓的“回调地狱” / pyramid of doom）。你能送给代码最好的礼物，就是改用成熟的 Promise 库或 `async-await`，它们能提供像 `try-catch` 一样紧凑且熟悉的语法。

**否则：** Node.js 的回调风格 `function(err, response)` 很容易写出难以维护的代码，因为它将错误处理与常规业务逻辑混杂在一起，导致过度嵌套和别扭的编码模式。

🔗 [**使用 async-await 处理异步错误**](../errorhandling/asyncerrorhandling.md)

<br/><br/>

## <img src="../../assets/images/checkbox-sm.png"/> 使用 async-await 处理异步错误

**TL;DR：** 用回调风格处理异步错误可能是通往地狱的最快途径（即所谓的“回调地狱” / pyramid of doom）。你能送给代码最好的礼物，就是改用成熟的 Promise 库或 `async-await`，它们能提供像 `try-catch` 一样紧凑且熟悉的语法。

**否则：** Node.js 的回调风格 `function(err, response)` 很容易写出难以维护的代码，因为它将错误处理与常规业务逻辑混杂在一起，导致过度嵌套和别扭的编码模式。

🔗 [**使用 async-await 处理异步错误**](../errorhandling/asyncerrorhandling.md)



<br/><br/><br/>
# `上线生产实践`


<br/><br/><br/>
# `部署实践`


<br/><br/><br/>
# `安全实践`
