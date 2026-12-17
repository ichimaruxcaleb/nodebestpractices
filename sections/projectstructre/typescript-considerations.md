# 谨慎且有节制地使用 TypeScript

<br/><br/>

### 一段话解析

TypeScript 赢得了社区的青睐，几乎已成为现代 JavaScript 应用的标准。与纯 JS 相比，它提供了好得多的编码体验，让编辑器能够提供更好的代码补全（甚至对历史上用 JavaScript 编写的库也是如此），并且已被证明能够[预防特定类型的 Bug](https://earlbarr.com/publications/typestudy.pdf)。尽管如此，如果你透过热度仔细审视，TypeScript 实际上带来了两项**彼此独立**的能力：类型安全，以及诸如抽象类、接口、命名空间等高级设计构造。许多团队选择 TypeScript 是为了获得更好的类型安全，却在缺乏合理规划的情况下，_无意中_将其用于面向对象编程（OOP）等其他目的。这些团队会因为“[工具定律（Law of the Instrument）](https://en.wikipedia.org/wiki/Law_of_the_instrument)”而在不知不觉中改变自己的设计风格——这是一种认知偏差，指的是无论手头的工具是否适合当前任务，人们都倾向于去使用它。换句话说，如果工具箱里有“抽象类（abstract class）”，开发者就会去用它。如果团队是有意识地选择上述编码技术，那完全合理且无可厚非。但对于其他团队来说，不妨积极考虑使用经典的 JavaScript 风格——只用普通函数和对象，并辅以基础类型标注即可。后一种方式往往能带来更低的复杂度。

<br/><br/>

### 研究引述：“减少 15% 的 Bug”

摘自研究论文 [To Type or Not to Type](https://earlbarr.com/publications/typestudy.pdf)

> “我们的核心发现是，两种静态类型系统都能发现相当比例的公开 Bug：Flow 0.30 和 TypeScript 2.0 都成功检测出了 15% 的 Bug！”

<br/><br/>

### 博客引述：“TypeScript 总会漏掉 80% 的 Bug”

摘自博文 [The TypeScript tax](https://medium.com/javascript-scene/the-typescript-tax-132ff4cb175b)

> “有人会认为 TypeScript 提供了实时的 Bug 反馈，能让你更早捕获错误，但类型推断、代码检查（lint）和测试同样也能做到……你可能会说这些其他手段也有成本，但由于 TypeScript 总是会漏掉 80% 的 Bug，你无论如何都不能放心地跳过它们，因此这些成本在投资回报率（ROI）算式的两边都会产生，早已计算在内了。”
