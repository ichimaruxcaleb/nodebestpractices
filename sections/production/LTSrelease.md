# 在生产环境中使用 Node.js 的 LTS 版本

### 一段话说明

请确保在生产环境中使用 Node.js 的 LTS（Long Term Support，长期支持）版本，以便获得关键的 bug 修复、安全更新和性能改进。

Node.js 的 LTS 版本提供至少 18 个月的支持周期，并以偶数版本号标识（例如 4、6、8）。它们最适合用于生产环境，因为 LTS 发布线专注于稳定性与安全性，而“Current（当前）”发布线的生命周期较短，代码更新也更为频繁。LTS 版本的变更仅限于稳定性方面的 bug 修复、安全更新、可能的 npm 更新、文档更新，以及经验证不会破坏现有应用的部分性能优化。

<br/><br/>

### 延伸阅读

🔗 [Node.js 发布定义（Release definitions）](https://nodejs.org/en/about/releases/)

🔗 [Node.js 发布时间表（Release schedule）](https://github.com/nodejs/Release)

🔗 [重要步骤：Rod Vagg 谈 Node.js 长期支持（Essential Steps: Long Term Support for Node.js by Rod Vagg）](https://medium.com/@nodesource/essential-steps-long-term-support-for-node-js-8ecf7514dbd)
> ……每个版本线内部增量发布的节奏，将由 bug 修复、安全修复以及其他细微但重要的变更的就绪情况来驱动。重点始终在于稳定性，而稳定性同样包括尽可能减少已知 bug 的数量，并在安全隐患出现时及时应对。

<br/><br/>
