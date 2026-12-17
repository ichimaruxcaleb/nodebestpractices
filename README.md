[✔]: assets/images/checkbox-small-blue.png

# Node.js 最佳实践

<h1 align="center">
  <img src="assets/images/banner-2.jpg" alt="Node.js 最佳实践"/>
</h1>

<br/>

<div align="center">
  <img src="https://img.shields.io/badge/⚙%20Item%20count%20-%20102%20Best%20Practices-blue.svg" alt="102 项最佳实践"/> <img id="last-update-badge" src="https://img.shields.io/badge/%F0%9F%93%85%20Last%20update%20-%20January%2024%2C%202023-green.svg" alt="最近更新：2024 年 1 月 3 日" /> <img src="https://img.shields.io/badge/ %E2%9C%94%20Updated%20For%20Version%20-%20Node%2022.0.0-brightgreen.svg" alt="已适配 Node 22.0.0"/>
</div>

<br/>

[<img src="assets/images/twitter.svg" width="16" height="16" alt="" />](https://twitter.com/nodepractices/) **在 Twitter 上关注我们！** [**@nodepractices**](https://twitter.com/nodepractices/)

<br/>

# 🎊 2026 版现已推出！

- **🛰 全面更新至 2026**：大量内容修订、全新的推荐库，以及多项新增的最佳实践

- **✨ 轻松聚焦新内容**：之前来过？搜索 `#new` 或 `#updated` 标签即可只看新增与更新内容

- **🔖 想看实际示例？我们准备了起始模板**：访问我们的示例应用与脚手架（测试版）[Practica.js](https://github.com/practicajs/practica)，了解部分最佳实践在项目中的实际落地

<br/><br/>

# 欢迎！首先你需要了解的 3 件事

**1. 你正在阅读数十篇精选 Node.js 文章的精华浓缩 ——** 本仓库汇总并精选了关于 Node.js 最佳实践的顶尖内容，以及由社区协作者撰写的原创指南

**2. 这是目前规模最大的 Node.js 最佳实践合集，且每周都在持续扩充 ——** 目前已收录超过 80 条最佳实践、代码风格指南和架构建议。每天都有新的 Issue 和 Pull Request 提交，让这本“活书籍”保持最新。无论你是修正代码错误、协助翻译，还是提出独到的新想法，我们都非常欢迎你的贡献。请参阅[撰写指南](./.operations/writing-guidelines.md)

**3. 每条最佳实践都附有延伸资料 ——** 大多数条目都包含一个 **🔗阅读更多** 链接，点击即可展开代码示例、精选博客引述及更多细节

<br/><br/>

# 作者：Yoni Goldberg

### 与我一起学习：作为一名技术顾问，我常与全球各地的团队合作，开展工作坊和代码评审等活动。🎉 顺便一提……我刚刚推出了[进阶测试课程（超越基础），限时特惠](https://testjavascript.com/)截止至 8 月 7 日

<br/><br/>

<a id="table-of-contents"></a>

## 目录

<details>
  <summary>
    <a href="#1-project-architecture-practices">1. 项目架构实践 (6)</a>
  </summary>

&emsp;&emsp;[1.1 按业务组件组织项目结构 `#strategic` `#updated`](#-11-structure-your-solution-by-business-components)</br>
&emsp;&emsp;[1.2 对组件进行分层，将 Web 层限制在其边界内 `#strategic` `#updated`](#-12-layer-your-components-with-3-tiers-keep-the-web-layer-within-its-boundaries)</br>
&emsp;&emsp;[1.3 将通用工具封装为独立包，考虑公开发布](#-13-wrap-common-utilities-as-packages-consider-publishing)</br>
&emsp;&emsp;[1.4 使用感知环境、安全且分层的配置 `#updated`](#-14-use-environment-aware-secure-and-hierarchical-config)</br>
&emsp;&emsp;[1.5 选择主框架时全面权衡其影响 `#new`](#-15-consider-all-the-consequences-when-choosing-the-main-framework)</br>
&emsp;&emsp;[1.6 节制且审慎地使用 TypeScript `#new`](#-16-use-typescript-sparingly-and-thoughtfully)</br>

</details>

<details>
  <summary>
    <a href="#2-error-handling-practices">2. 错误处理实践 (12)</a>
  </summary>

&emsp;&emsp;[2.1 使用 Async-Await 或 Promise 处理异步错误](#-21-use-async-await-or-promises-for-async-error-handling)</br>
&emsp;&emsp;[2.2 继承内置的 Error 对象 `#strategic` `#updated`](#-22-extend-the-built-in-error-object)</br>
&emsp;&emsp;[2.3 区分操作型错误与程序员错误 `#strategic` `#updated`](#-23-distinguish-catastrophic-errors-from-operational-errors)</br>
&emsp;&emsp;[2.4 集中处理错误，而非在中间件中处理 `#strategic`](#-24-handle-errors-centrally-not-within-a-middleware)</br>
&emsp;&emsp;[2.5 使用 OpenAPI 或 GraphQL 记录 API 错误](#-25-document-api-errors-using-openapi-or-graphql)</br>
&emsp;&emsp;[2.6 当意外状况发生时优雅退出进程 `#strategic`](#-26-exit-the-process-gracefully-when-a-stranger-comes-to-town)</br>
&emsp;&emsp;[2.7 使用成熟的日志库提升错误可见性 `#updated`](#-27-use-a-mature-logger-to-increase-errors-visibility)</br>
&emsp;&emsp;[2.8 使用你常用的测试框架测试错误流程 `#updated`](#-28-test-error-flows-using-your-favorite-test-framework)</br>
&emsp;&emsp;[2.9 使用 APM 产品发现错误与服务宕机](#-29-discover-errors-and-downtime-using-apm-products)</br>
&emsp;&emsp;[2.10 捕获未处理的 Promise rejection `#updated`](#-210-catch-unhandled-promise-rejections)</br>
&emsp;&emsp;[2.11 快速失败，使用专用校验库验证参数](#-211-fail-fast-validate-arguments-using-a-dedicated-library)</br>
&emsp;&emsp;[2.12 返回前始终 await Promise，避免堆栈跟踪残缺 `#new`](#-212-always-await-promises-before-returning-to-avoid-a-partial-stacktrace)</br>
&emsp;&emsp;[2.13 订阅事件发射器的 'error' 事件 `#new`](#-213-subscribe-to-event-emitters-and-streams-error-event)</br>

</details>

<details>
  <summary>
    <a href="#3-code-patterns-and-style-practices">3. 代码风格实践 (12)</a>
  </summary>

&emsp;&emsp;[3.1 使用 ESLint `#strategic`](#-31-use-eslint)</br>
&emsp;&emsp;[3.2 使用 Node.js 的 ESLint 扩展插件 `#updated`](#-32-use-nodejs-eslint-extension-plugins)</br>
&emsp;&emsp;[3.3 代码块的左花括号放在同一行](#-33-start-a-codeblocks-curly-braces-on-the-same-line)</br>
&emsp;&emsp;[3.4 正确分隔语句](#-34-separate-your-statements-properly)</br>
&emsp;&emsp;[3.5 为函数命名](#-35-name-your-functions)</br>
&emsp;&emsp;[3.6 为变量、常量、函数和类使用一致的命名规范](#-36-use-naming-conventions-for-variables-constants-functions-and-classes)</br>
&emsp;&emsp;[3.7 优先使用 const 而非 let，摒弃 var](#-37-prefer-const-over-let-ditch-the-var)</br>
&emsp;&emsp;[3.8 在文件顶部引入模块，不要在函数内部引入](#-38-require-modules-first-not-inside-functions)</br>
&emsp;&emsp;[3.9 为模块/文件夹设置显式入口 `#updated`](#-39-set-an-explicit-entry-point-to-a-modulefolder)</br>
&emsp;&emsp;[3.10 使用 === 运算符](#-310-use-the--operator)</br>
&emsp;&emsp;[3.11 使用 Async Await，避免回调嵌套 `#strategic`](#-311-use-async-await-avoid-callbacks)</br>
&emsp;&emsp;[3.12 使用箭头函数表达式 (=>)](#-312-use-arrow-function-expressions-)</br>
&emsp;&emsp;[3.13 避免在函数外部产生副作用 `#new`](#-313-avoid-effects-outside-of-functions)</br>

</details>

<details>
  <summary>
    <a href="#4-testing-and-overall-quality-practices">4. 测试与整体质量保障实践 (13)</a>
  </summary>

&emsp;&emsp;[4.1 至少要编写 API（组件）测试 `#strategic`](#-41-at-the-very-least-write-api-component-testing)</br>
&emsp;&emsp;[4.2 每个测试名称应包含 3 个部分 `#new`](#-42-include-3-parts-in-each-test-name)</br>
&emsp;&emsp;[4.3 按 AAA 模式组织测试结构 `#strategic`](#-43-structure-tests-by-the-aaa-pattern)</br>
&emsp;&emsp;[4.4 确保统一 Node 版本 `#new`](#-44-ensure-node-version-is-unified)</br>
&emsp;&emsp;[4.5 避免全局测试夹具和种子数据，按测试按需添加数据 `#strategic`](#-45-avoid-global-test-fixtures-and-seeds-add-data-per-test)</br>
&emsp;&emsp;[4.6 为测试打标签 `#advanced`](#-46-tag-your-tests)</br>
&emsp;&emsp;[4.7 检查测试覆盖率，有助于发现错误的测试模式](#-47-check-your-test-coverage-it-helps-to-identify-wrong-test-patterns)</br>
&emsp;&emsp;[4.8 使用类生产环境进行端到端（E2E）测试](#-48-use-production-like-environment-for-e2e-testing)</br>
&emsp;&emsp;[4.9 使用静态分析工具定期重构](#-49-refactor-regularly-using-static-analysis-tools)</br>
&emsp;&emsp;[4.10 Mock 外部 HTTP 服务的响应 #advanced `#new` `#advanced`](#-410-mock-responses-of-external-http-services)</br>
&emsp;&emsp;[4.11 隔离测试中间件](#-411-test-your-middlewares-in-isolation)</br>
&emsp;&emsp;[4.12 生产环境指定端口，测试环境使用随机端口 `#new`](#-412-specify-a-port-in-production-randomize-in-testing)</br>
&emsp;&emsp;[4.13 测试五种可能的结果 #strategic `#new`](#-413-test-the-five-possible-outcomes)</br>

</details>

<details>
  <summary>
    <a href="#5-going-to-production-practices">5. 生产环境部署实践 (19)</a>
  </summary>

&emsp;&emsp;[5.1. 监控 `#strategic`](#-51-monitoring)</br>
&emsp;&emsp;[5.2. 使用智能日志提升可观测性 `#strategic`](#-52-increase-the-observability-using-smart-logging)</br>
&emsp;&emsp;[5.3. 将尽可能多的工作（如 gzip、SSL）交给反向代理 `#strategic`](#-53-delegate-anything-possible-eg-gzip-ssl-to-a-reverse-proxy)</br>
&emsp;&emsp;[5.4. 锁定依赖版本](#-54-lock-dependencies)</br>
&emsp;&emsp;[5.5. 使用合适的工具保障进程持续运行](#-55-guard-process-uptime-using-the-right-tool)</br>
&emsp;&emsp;[5.6. 充分利用所有 CPU 核心](#-56-utilize-all-cpu-cores)</br>
&emsp;&emsp;[5.7. 创建“维护端点”](#-57-create-a-maintenance-endpoint)</br>
&emsp;&emsp;[5.8. 使用 APM 产品发现未知问题 `#advanced` `#updated`](#-58-discover-the-unknowns-using-apm-products)</br>
&emsp;&emsp;[5.9. 让代码达到生产就绪状态](#-59-make-your-code-production-ready)</br>
&emsp;&emsp;[5.10. 度量并守护内存使用 `#advanced`](#-510-measure-and-guard-the-memory-usage)</br>
&emsp;&emsp;[5.11. 将前端静态资源从 Node 中剥离](#-511-get-your-frontend-assets-out-of-node)</br>
&emsp;&emsp;[5.12. 保持无状态设计 `#strategic`](#-512-strive-to-be-stateless)</br>
&emsp;&emsp;[5.13. 使用自动检测漏洞的工具](#-513-use-tools-that-automatically-detect-vulnerabilities)</br>
&emsp;&emsp;[5.14. 为每条日志语句分配事务 ID `#advanced`](#-514-assign-a-transaction-id-to-each-log-statement)</br>
&emsp;&emsp;[5.15. 设置 NODE_ENV=production](#-515-set-node_envproduction)</br>
&emsp;&emsp;[5.16. 设计自动化、原子化且零停机的部署流程 `#advanced`](#-516-design-automated-atomic-and-zero-downtime-deployments)</br>
&emsp;&emsp;[5.17. 使用 Node.js 的 LTS 版本](#-517-use-an-lts-release-of-nodejs)</br>
&emsp;&emsp;[5.18. 将日志输出到 stdout，避免在应用内指定日志目标 `#updated`](#-518-log-to-stdout-avoid-specifying-log-destination-within-the-app)</br>
&emsp;&emsp;[5.19. 使用 npm ci 安装依赖包 `#new`](#-519-install-your-packages-with-npm-ci)</br>

</details>

<details>
  <summary>
    <a href="#6-security-best-practices">6. 安全最佳实践 (25)</a>
  </summary>

&emsp;&emsp;[6.1. 启用 Linter 安全规则](#-61-embrace-linter-security-rules)</br>
&emsp;&emsp;[6.2. 使用中间件限制并发请求](#-62-limit-concurrent-requests-using-a-middleware)</br>
&emsp;&emsp;[6.3 从配置文件中抽离密钥，或使用专用包对其进行加密 `#strategic`](#-63-extract-secrets-from-config-files-or-use-packages-to-encrypt-them)</br>
&emsp;&emsp;[6.4. 使用 ORM/ODM 库防止查询注入漏洞 `#strategic`](#-64-prevent-query-injection-vulnerabilities-with-ormodm-libraries)</br>
&emsp;&emsp;[6.5. 通用安全最佳实践合集](#-65-collection-of-generic-security-best-practices)</br>
&emsp;&emsp;[6.6. 调整 HTTP 响应头以增强安全性](#-66-adjust-the-http-response-headers-for-enhanced-security)</br>
&emsp;&emsp;[6.7. 持续并自动地排查存在漏洞的依赖 `#strategic`](#-67-constantly-and-automatically-inspect-for-vulnerable-dependencies)</br>
&emsp;&emsp;[6.8. 使用 bcrypt 或 scrypt 保护用户密码/密钥 `#strategic`](#-68-protect-users-passwordssecrets-using-bcrypt-or-scrypt)</br>
&emsp;&emsp;[6.9. 对 HTML、JS 和 CSS 输出进行转义](#-69-escape-html-js-and-css-output)</br>
&emsp;&emsp;[6.10. 校验传入的 JSON Schema `#strategic`](#-610-validate-incoming-json-schemas)</br>
&emsp;&emsp;[6.11. 支持 JWT 黑名单机制](#-611-support-blocklisting-jwts)</br>
&emsp;&emsp;[6.12. 防范针对认证接口的暴力破解攻击 `#advanced`](#-612-prevent-brute-force-attacks-against-authorization)</br>
&emsp;&emsp;[6.13. 以非 root 用户身份运行 Node.js](#-613-run-nodejs-as-non-root-user)</br>
&emsp;&emsp;[6.14. 使用反向代理或中间件限制请求体大小](#-614-limit-payload-size-using-a-reverse-proxy-or-a-middleware)</br>
&emsp;&emsp;[6.15. 避免使用 JavaScript eval 语句](#-615-avoid-javascript-eval-statements)</br>
&emsp;&emsp;[6.16. 防止恶意正则表达式阻塞单线程执行](#-616-prevent-evil-regex-from-overloading-your-single-thread-execution)</br>
&emsp;&emsp;[6.17. 避免使用变量动态加载模块](#-617-avoid-module-loading-using-a-variable)</br>
&emsp;&emsp;[6.18. 在沙箱中运行不安全的代码](#-618-run-unsafe-code-in-a-sandbox)</br>
&emsp;&emsp;[6.19. 处理子进程时格外谨慎 `#advanced`](#-619-take-extra-care-when-working-with-child-processes)</br>
&emsp;&emsp;[6.20. 对客户端隐藏错误详情](#-620-hide-error-details-from-clients)</br>
&emsp;&emsp;[6.21. 为 npm 或 Yarn 配置双因素认证（2FA） `#strategic`](#-621-configure-2fa-for-npm-or-yarn)</br>
&emsp;&emsp;[6.22. 调整会话（Session）中间件设置](#-622-modify-session-middleware-settings)</br>
&emsp;&emsp;[6.23. 明确设置进程应当崩溃的时机以防范 DoS 攻击 `#advanced`](#-623-avoid-dos-attacks-by-explicitly-setting-when-a-process-should-crash)</br>
&emsp;&emsp;[6.24. 防止不安全的重定向](#-624-prevent-unsafe-redirects)</br>
&emsp;&emsp;[6.25. 避免将密钥发布到 npm 仓库](#-625-avoid-publishing-secrets-to-the-npm-registry)</br>
&emsp;&emsp;[6.26. 检查过时的依赖包](#-626-inspect-for-outdated-packages)</br>
&emsp;&emsp;[6.27. 使用 'node:' 协议导入内置模块 `#new`](#-627-import-built-in-modules-using-the-node-protocol)</br>

</details>

<details>
  <summary>
    <a href="#7-draft-performance-best-practices">7. 性能优化实践 (2)（编写中 ✍️）</a>
  </summary>

&emsp;&emsp;[7.1. 不要阻塞 Event Loop](#-71-dont-block-the-event-loop)</br>
&emsp;&emsp;[7.2. 优先使用原生 JS 方法而非 Lodash 等用户态工具库](#-72-prefer-native-js-methods-over-user-land-utils-like-lodash)</br>

</details>

<details>
  <summary>
    <a href="#8-docker-best-practices">8. Docker 最佳实践 (15)</a>
  </summary>

&emsp;&emsp;[8.1 使用多阶段构建打造更精简、更安全的 Docker 镜像 `#strategic`](#-81-use-multi-stage-builds-for-leaner-and-more-secure-docker-images)</br>
&emsp;&emsp;[8.2. 使用 node 命令启动，避免使用 npm start](#-82-bootstrap-using-node-command-avoid-npm-start)</br>
&emsp;&emsp;[8.3. 让 Docker 运行时负责副本伸缩与可用性保障 `#strategic`](#-83-let-the-docker-runtime-handle-replication-and-uptime)</br>
&emsp;&emsp;[8.4. 使用 .dockerignore 防止密钥泄露](#-84-use-dockerignore-to-prevent-leaking-secrets)</br>
&emsp;&emsp;[8.5. 在进入生产环境前清理依赖](#-85-clean-up-dependencies-before-production)</br>
&emsp;&emsp;[8.6. 聪明且优雅地关闭服务 `#advanced`](#-86-shutdown-smartly-and-gracefully)</br>
&emsp;&emsp;[8.7. 同时通过 Docker 与 V8 设置内存限制 `#advanced` `#strategic`](#-87-set-memory-limits-using-both-docker-and-v8)</br>
&emsp;&emsp;[8.8. 规划高效的构建缓存](#-88-plan-for-efficient-caching)</br>
&emsp;&emsp;[8.9. 使用明确的镜像引用，避免使用 latest 标签](#-89-use-explicit-image-reference-avoid-latest-tag)</br>
&emsp;&emsp;[8.10. 优先选择更小的基础 Docker 镜像](#-810-prefer-smaller-docker-base-images)</br>
&emsp;&emsp;[8.11. 清理构建期密钥，避免在构建参数中传入密钥 `#strategic #new`](#-811-clean-out-build-time-secrets-avoid-secrets-in-args)</br>
&emsp;&emsp;[8.12. 对镜像进行多层漏洞扫描 `#advanced`](#-812-scan-images-for-multi-layers-of-vulnerabilities)</br>
&emsp;&emsp;[8.13 清理 NODE_MODULE 缓存](#-813-clean-node_module-cache)</br>
&emsp;&emsp;[8.14. 通用 Docker 实践](#-814-generic-docker-practices)</br>
&emsp;&emsp;[8.15. 对 Dockerfile 进行静态检查 `#new`](#-815-lint-your-dockerfile)</br>

</details>

<br/><br/>

<a id="1-project-architecture-practices"></a>
# `1. 项目架构实践`

<a id="-11-structure-your-solution-by-business-components"></a>
## ![✔] 1.1 按业务组件划分解决方案结构

### `📝 #updated`

**TL;DR：** 系统的根目录应该包含能够代表合理规模业务模块的文件夹或代码仓库。每个组件对应一个产品领域（即限界上下文），例如 `user-component`、`order-component` 等。每个组件都有自己的 API、业务逻辑和逻辑数据库。这样做最大的好处是什么？有了自治的组件后，每次变更的影响范围都更精细、更小——开发者的心智负担、开发摩擦以及对部署的恐惧都会大幅降低，从而显著提升开发速度。这并不要求在物理上完全拆分，既可以通过 Monorepo 实现，也可以采用多仓库（multi-repo）的方式。

```bash
my-system
├─ apps (业务组件)
│  ├─ orders
│  ├─ users
│  ├─ payments
├─ libraries (跨组件通用功能)
│  ├─ logger
│  ├─ authenticator
```

**否则：** 当不同模块或主题的产物混杂在一起时，系统极易演变成高度耦合的“意大利面条式”架构。例如，在“module-a 的 controller 调用 module-b 的 service”这种架构下，模块之间没有清晰的边界——任何代码改动都可能波及其他部分。在这种模式下，开发新功能的工程师很难评估自己改动的范围和影响。因此，大家会害怕破坏其他模块，每次部署也会变得越来越慢、越来越危险。

🔗 [**延伸阅读：按业务组件拆分结构**](./sections/projectstructre/breakintcomponents.md)

<br/><br/>

<a id="-12-layer-your-components-with-3-tiers-keep-the-web-layer-within-its-boundaries"></a>
## ![✔] 1.2 采用三层架构划分组件，将 Web 层限制在其边界内

### `📝 #updated`

**TL;DR：** 每个组件都应该包含“分层（layers）”——为常见职责设立专用目录：存放控制器的 `entry-points`、存放业务逻辑的 `domain`，以及 `data-access`。绝大多数流行架构的核心原则，都是将技术关注点（如 HTTP、数据库等）与纯粹的应用逻辑分离开来，让开发者能够专注于编写更多业务功能，而无需操心底层基础设施问题。将各类职责放进各自的专用文件夹，即所谓的[三层架构模式（3-Tier pattern）](https://en.wikipedia.org/wiki/Multitier_architecture)，是实现这一目标*最简单*的方式。

```bash
my-system
├─ apps (业务组件)
│  ├─ component-a
   │  ├─ entry-points
   │  │  ├─ api # 控制器放在这里
   │  │  ├─ message-queue # 消息消费者放在这里
   │  ├─ domain # 功能与业务流：DTO、服务、业务逻辑
   │  ├─ data-access # 数据库调用（不含 ORM）
```

**否则：** 我们经常看到开发者将 `request`/`response` 等 Web 对象传递给领域/逻辑层的函数——这违背了关注点分离原则，也会让测试代码、定时任务、消息队列等其他调用方日后更难访问这段逻辑代码。

🔗 [**延伸阅读：为应用分层**](./sections/projectstructre/createlayers.md)

<br/><br/>

<a id="-13-wrap-common-utilities-as-packages-consider-publishing"></a>
## ![✔] 1.3 将通用工具封装为独立包，并考虑发布

**TL;DR：** 将所有可复用模块放入一个专用目录（例如 `libraries`），并在其下为每个模块建立各自的目录（例如 `/libraries/logger`）。为模块配置独立的 `package.json` 文件使其成为一个独立包，这有助于增强模块封装性，并支持日后发布到包仓库。在 Monorepo 架构中，可以通过 `npm link` 链接到物理路径、使用 `ts-paths`，或者发布到 npm registry 等包管理仓库后安装的方式来使用这些模块。

```bash
my-system
├─ apps (业务组件)
  │  ├─ component-a
├─ libraries (跨组件通用功能)
│  ├─ logger
│  │  ├─ package.json
│  │  ├─ src
│  │  │ ├─ index.js

```

**否则：** 模块的使用方可能会导入并耦合到模块的内部功能。在根目录放置 `package.json` 后，可以通过设置 `package.json` 的 `main` 或 `exports` 字段，明确指定哪些文件和函数属于公共接口。

🔗 [**延伸阅读：按功能组织结构**](./sections/projectstructre/wraputilities.md)

<br/><br/>

<a id="-14-use-environment-aware-secure-and-hierarchical-config"></a>
## ![✔] 1.4 使用支持环境感知、安全且分层级的配置

### `📝 #updated`

**TL;DR：** 一套完善的配置方案应当确保：(a) 配置项既可以从文件读取，也可以从环境变量读取；(b) 密钥等敏感信息保存在已提交的代码之外；(c) 配置呈层级结构，便于查找；(d) 提供类型支持；(e) 具备校验机制以实现快速失败；(f) 为每个配置项指定默认值。有不少第三方库可以帮助满足上述大部分要求，例如 [convict](https://www.npmjs.com/package/convict)、[env-var](https://github.com/evanshortiss/env-var)、[zod](https://github.com/colinhacks/zod) 等。

**否则：** 设想有一个必填的环境变量未被提供。应用依然成功启动并开始服务请求，部分信息甚至已经持久化到数据库中。随后才发现没有这个必填配置项就无法完成请求，最终使应用处于脏状态。

🔗 [**延伸阅读：配置最佳实践**](./sections/projectstructre/configguide.md)

<br/><br/>

<a id="-15-consider-all-the-consequences-when-choosing-the-main-framework"></a>
## ![✔] 1.5 选择核心框架时全面权衡各项影响

### `🌟 #new`

**TL;DR：** 构建应用和 API 时，使用框架是必不可少的。开发者很容易忽略备选框架或重要考量因素，最终选到一个次优方案。截至 2023/2024 年，我们认为这四个框架值得考虑：[Nest.js](https://nestjs.com/)、[Fastify](https://www.fastify.io/)、[express](https://expressjs.com/) 和 [Koa](https://koajs.com/)。点击下方的延伸阅读查看各框架的详细优缺点对比。简单来说，对于希望采用面向对象编程（OOP）和/或构建无法拆分为更小*自治*组件的大型应用的团队，我们认为 Nest.js 是最佳匹配；而对于具有合理规模组件（例如微服务）、围绕简洁 Node.js 机制构建的应用，我们推荐 Fastify。可在此阅读[完整考量指南](./sections/projectstructre/choose-framework.md)。

**否则：** 由于需要权衡的因素多到令人无所适从，很容易仅凭片面信息做决定，把本质不同的事物放在一起比较。例如，很多人认为 Fastify 只是一个极简 Web 服务器，只适合和 express 对比；但实际上，它是一个功能丰富的框架，拥有众多官方插件，覆盖了大量应用场景。

🔗 [**延伸阅读：选择合适的框架**](./sections/projectstructre/choose-framework.md)

<a id="-16-use-typescript-sparingly-and-thoughtfully"></a>
## ![✔] 1.6 节制且审慎地使用 TypeScript

### `🌟 #new`

**TL;DR：** 缺乏类型安全的编码已不再是可选项，TypeScript 是完成这一任务的最流行选择。请用它来定义变量和函数的返回值类型。但与此同时，它也是一把双刃剑，额外提供的约 50 个关键字和复杂特性可能会极大地*助长*复杂度。建议节制地使用它，主要使用简单类型，仅在真正需要时才动用高级特性。

**否则：** [研究表明](https://earlbarr.com/publications/typestudy.pdf)，使用 TypeScript 可以帮助提前发现约 20% 的 Bug；若不使用它，IDE 中的开发体验也令人难以忍受。但从另一方面来看，另外 80% 的 Bug 并不能通过类型发现。因此，类型语法虽然很有价值，但作用有限。只有高效的测试才能发现包括类型相关 Bug 在内的全谱系问题。它还可能背离初衷：过于复杂的语法特性往往会增加代码复杂度，而复杂度本身既会增加 Bug 数量，也会拉长 Bug 的平均修复时间。

🔗 [**延伸阅读：TypeScript 使用考量**](./sections/projectstructre/typescript-considerations.md)

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="2-error-handling-practices"></a>
# `2. 错误处理实践`

<a id="-21-use-async-await-or-promises-for-async-error-handling"></a>
## ![✔] 2.1 使用 Async-Await 或 Promise 处理异步错误

**TL;DR：** 以回调风格处理异步错误大概是坠入地狱（即“厄运金字塔”）的最快方式。你能给自己的代码带来的最好礼物，就是配合 async-await 使用 Promise——它能让你写出更紧凑、更熟悉的语法（如 try-catch）。

**否则：** Node.js 传统的回调风格 `function(err, response)` 极易导致代码无法维护，因为它将错误处理与常规代码混杂在一起，造成过度嵌套和别扭的编码模式。

🔗 [**延伸阅读：避免使用回调**](./sections/errorhandling/asyncerrorhandling.md)

<br/><br/>

<a id="-22-extend-the-built-in-error-object"></a>
## ![✔] 2.2 扩展内置的 Error 对象

### `📝 #updated`

**TL;DR：** 有些库会直接抛出字符串或某种自定义类型作为错误——这会让错误处理逻辑以及模块间的互操作性变得复杂。相反，应当创建一个继承自内置 Error 对象的应用错误对象/类，并在 reject、throw 或触发错误时使用它。应用错误对象还应添加有用的必要属性，例如错误名称/错误码以及 isCatastrophic。这样一来，所有错误都拥有统一的结构，并支持更好的错误处理。ESLint 中有 `no-throw-literal` 规则用于严格检查这一点（虽然它在原生 JS 中存在一些[局限性](https://eslint.org/docs/rules/no-throw-literal)，但可以通过使用 TypeScript 并配置 `@typescript-eslint/no-throw-literal` 规则来解决）。

**否则：** 在调用某个组件时，如果无法确定会返回哪种类型的错误，正确的错误处理就会变得困难得多。更糟糕的是，使用自定义类型来描述错误可能会导致堆栈追踪（stack trace）等关键错误信息丢失！

🔗 [**延伸阅读：使用内置 Error 对象**](./sections/errorhandling/useonlythebuiltinerror.md)

<br/><br/>

<a id="-23-distinguish-catastrophic-errors-from-operational-errors"></a>
## ![✔] 2.3 区分灾难性错误与业务运行错误

### `📝 #updated`

**TL;DR：** 业务运行错误（Operational errors，例如 API 收到无效输入）指错误影响已被充分理解、能够妥善处理的已知情况。而灾难性错误（也称程序员错误，programmer errors）则是指异常的代码故障，通常要求优雅地重启应用。

**否则：** 你当然可以在每次出现错误时都重启应用，但何必因为一个微小的、可预见的业务运行错误而让大约 5000 名在线用户掉线呢？反过来也不理想——当未知的灾难性问题（程序员错误）发生时却让应用继续运行，可能会导致不可预测的行为。区分这两者能让你根据具体上下文采取审慎且平衡的处理方式。

🔗 [**延伸阅读：业务运行错误 vs 程序员错误**](./sections/errorhandling/operationalvsprogrammererror.md)

<br/><br/>

<a id="-24-handle-errors-centrally-not-within-a-middleware"></a>
## ![✔] 2.4 集中处理错误，而非放在 Middleware 中

**TL;DR：** 日志记录、决定是否崩溃以及监控指标上报等错误处理逻辑，应该封装在一个专用的集中式对象中；当错误发生时，所有入口（例如 API、cron 作业、定时任务）都统一调用它。

**否则：** 不在统一的位置处理错误会导致代码重复，并且很可能导致错误得不到妥善处理。

🔗 [**延伸阅读：集中式错误处理**](./sections/errorhandling/centralizedhandling.md)

<br/><br/>

<a id="-25-document-api-errors-using-openapi-or-graphql"></a>
## ![✔] 2.5 使用 OpenAPI 或 GraphQL 为 API 错误编写文档

**TL;DR：** 让 API 调用方提前知道接口可能会返回哪些错误，以便他们能够妥善处理而不至于崩溃。对于 RESTful API，通常使用 OpenAPI 等文档框架来实现；如果你使用的是 GraphQL，也可以利用 Schema 和注释来说明。

**否则：** API 客户端可能会仅仅因为收到了一个无法理解的错误而选择崩溃并重启。注意：调用你 API 的人可能就是你自己（这在微服务环境中非常典型）。

🔗 [**延伸阅读：在 Swagger 或 GraphQL 中记录 API 错误**](./sections/errorhandling/documentingusingswagger.md)

<br/><br/>

<a id="-26-exit-the-process-gracefully-when-a-stranger-comes-to-town"></a>
## ![✔] 2.6 遇到未知异常时优雅退出进程

**TL;DR：** 当发生未知错误（灾难性错误，见最佳实践 2.3）时，应用的健康状态已无法确定。此时别无选择，必须让错误变得可观测、关闭现有连接并退出进程。任何成熟可靠的运行时框架（如 Docker 容器化服务或云 Serverless 方案）都会接管并负责重启。

**否则：** 当出现陌生的异常时，某些对象可能已处于故障状态（例如一个全局使用的 Event Emitter 因内部故障而不再触发事件），导致之后的所有请求失败或出现失控行为。

🔗 [**延伸阅读：优雅关闭进程**](./sections/errorhandling/shuttingtheprocess.md)

<br/><br/>

<a id="-27-use-a-mature-logger-to-increase-errors-visibility"></a>
## ![✔] 2.7 使用成熟的日志库提升错误可见性

### `📝 #updated`

**TL;DR：** 像 [Pino](https://github.com/pinojs/pino) 或 [Winston](https://github.com/winstonjs/winston) 这样成熟的日志工具，能够通过日志级别、美化着色输出等特性提高错误的可见性。`console.log` 缺乏这些关键特性，应当避免使用。一流的日志库还能以极小的序列化性能开销，在日志条目中附加有用的自定义属性。开发者应当将日志写入 `stdout`，并由基础设施将日志流导入合适的日志聚合器。

**否则：** 在没有查询工具或像样日志查看器的情况下，去翻阅 `console.log` 或手动查看杂乱的文本文件，很可能会让你一直加班到很晚。

🔗 [**延伸阅读：使用成熟的日志库**](./sections/errorhandling/usematurelogger.md)

<br/><br/>

<a id="-28-test-error-flows-using-your-favorite-test-framework"></a>
## ![✔] 2.8 使用你常用的测试框架测试错误流程

### `📝 #updated`

**TL;DR：** 无论是专业的自动化 QA 还是普通的开发者手动测试——都要确保你的代码不仅满足正向场景，还能处理并返回正确的错误。在此基础上，还应模拟未捕获异常等更深层的错误流程，并确保错误处理器能妥善应对（具体代码示例见下方“延伸阅读”部分）。

**否则：** 如果没有测试（无论是自动还是手动），你就无法指望代码能返回正确的错误。而没有有意义的错误，也就谈不上错误处理。

🔗 [**延伸阅读：测试错误流程**](./sections/errorhandling/testingerrorflows.md)

<br/><br/>

<a id="-29-discover-errors-and-downtime-using-apm-products"></a>
## ![✔] 2.9 使用 APM 产品发现错误和停机问题

**TL;DR：** 监控与性能产品（即 APM）会主动监测你的代码库或 API，从而自动高亮展示那些你遗漏的错误、崩溃和慢执行部分。

**否则：** 你可能会在测量 API 性能和停机时间上耗费大量精力，却很可能始终不清楚在真实场景下哪些代码部分最慢，以及它们如何影响用户体验。

🔗 [**延伸阅读：使用 APM 产品**](./sections/errorhandling/apmproducts.md)

<br/><br/>

<a id="-210-catch-unhandled-promise-rejections"></a>
## ![✔] 2.10 捕获未处理的 Promise Rejection

### `📝 #updated`

**TL;DR：** Promise 中抛出的任何异常如果开发者忘记显式处理，都会被静默吞掉并丢弃——哪怕你的代码已经订阅了 `process.uncaughtException`！要解决这一问题，请注册监听 `process.unhandledRejection` 事件。

**否则：** 你的错误会被静默吞掉，不留任何痕迹，仿佛一切正常。

🔗 [**延伸阅读：捕获未处理的 Promise Rejection**](./sections/errorhandling/catchunhandledpromiserejection.md)

<br/><br/>

<a id="-211-fail-fast-validate-arguments-using-a-dedicated-library"></a>
## ![✔] 2.11 快速失败，使用专用库校验参数

**TL;DR：** 对 API 入参进行断言校验，以避免日后极难排查的棘手 Bug。手写校验代码通常很繁琐，除非你使用了现代校验库，如 [ajv](https://www.npmjs.com/package/ajv)、[zod](https://github.com/colinhacks/zod) 或 [typebox](https://github.com/sinclairzx81/typebox)。

**否则：** 设想这样一个场景——你的函数期望接收一个数值参数 “Discount”，但调用方忘记传了；之后你的代码检查 `Discount != 0`（允许的折扣金额大于零），于是便允许用户享受了折扣。天哪，多么糟糕的 Bug，你看出来了吗？

🔗 [**延伸阅读：快速失败**](./sections/errorhandling/failfast.md)

<br/><br/>

<a id="-212-always-await-promises-before-returning-to-avoid-a-partial-stacktrace"></a>
## ![✔] 2.12 返回 Promise 前始终使用 await，避免堆栈追踪不完整

### `🌟 #new`

**TL;DR：** 返回 Promise 时请始终使用 `return await`，以获得完整的错误堆栈追踪（stacktrace）。如果一个函数返回 Promise，该函数必须声明为 `async` 函数，并在返回之前显式 `await` 该 Promise。

**否则：** 返回 Promise 而未进行 await 的函数不会出现在堆栈追踪中。这种缺失的调用栈帧很可能会加大理解引发错误的执行流程的难度，尤其是当异常行为的根因就在那个缺失的函数内部时。

🔗 [**延伸阅读：返回 Promise**](./sections/errorhandling/returningpromises.md)

<br/><br/>

<a id="-213-subscribe-to-event-emitters-and-streams-error-event"></a>
## ![✔] 2.13 订阅 Event Emitter 和 Stream 的 'error' 事件

### `🌟 #new`

**TL;DR：** 与普通函数不同，`try-catch` 语句无法捕获源自 Event Emitter 及其所有继承对象（例如 Stream）的错误。不要使用 `try-catch`，而是订阅 Event Emitter 的 `'error'` 事件，以便你的代码能在上下文中处理该错误。当处理 [EventTarget](https://nodejs.org/api/events.html#eventtarget-and-event-api)（Web 标准版的 Event Emitter）时，不存在 `'error'` 事件，所有错误最终都会进入全局的 `process.on('error')` 事件——在这种情况下，至少要确保根据期望的上下文决定进程是否崩溃。此外，请注意源自*异步*事件处理函数的错误也不会被捕获，除非 Event Emitter 在初始化时传入了 `{captureRejections: true}`。

**否则：** Event Emitter 常用于数据库或消息队列连接等全局及核心应用功能。当这类关键对象抛出错误时，最好的情况也只是进程因未处理异常而崩溃；更糟的是，在某项关键功能已失效的情况下，进程却像僵尸一样继续存活。

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="3-code-patterns-and-style-practices"></a>
# `3. 代码模式与编码风格实践`

<a id="-31-use-eslint"></a>
## ![✔] 3.1 使用 ESLint

**TL;DR：** [ESLint](https://eslint.org) 是检查潜在代码错误和规范编码风格的事实标准，不仅能识别细微的空格缩进问题，还能检测严重的代码反模式（例如开发者在未分类的情况下直接抛出错误）。虽然 ESLint 可以自动修复代码风格问题，但像 [prettier](https://www.npmjs.com/package/prettier) 这样的工具在格式化方面更为强大，可以与 ESLint 配合使用。

**否则：** 开发者会把精力耗费在琐碎的空格与行宽细节上，也可能因为过度纠结项目的代码风格而浪费时间。

🔗 [**延伸阅读：使用 ESLint 和 Prettier**](./sections/codestylepractices/eslint_prettier.md)

<br/><br/>

<a id="-32-use-nodejs-eslint-extension-plugins"></a>
## ![✔] 3.2 使用 Node.js 的 ESLint 扩展插件

### `📝 #updated`

**TL;DR：** 在覆盖原生 JavaScript 的 ESLint 标准规则之上，添加针对 Node.js 的专用插件，例如 [eslint-plugin-node](https://www.npmjs.com/package/eslint-plugin-node)、[eslint-plugin-mocha](https://www.npmjs.com/package/eslint-plugin-mocha)、[eslint-plugin-node-security](https://www.npmjs.com/package/eslint-plugin-security)、[eslint-plugin-require](https://www.npmjs.com/package/eslint-plugin-require)、[/eslint-plugin-jest](https://www.npmjs.com/package/eslint-plugin-jest) 以及其他实用规则。

**否则：** 许多有缺陷的 Node.js 代码模式可能会成为漏网之鱼。例如，开发者可能会用变量作为路径来调用 `require(variableAsPath)` 加载文件，这会让攻击者有机会执行任意 JS 脚本。Node.js 代码检查工具可以尽早发现此类模式并发出警告。

<br/><br/>

<a id="-33-start-a-codeblocks-curly-braces-on-the-same-line"></a>
## ![✔] 3.3 将代码块的左花括号放在同一行

**TL;DR：** 代码块的左花括号应当与起始语句放在同一行。

### 代码示例

```javascript
// 推荐
function someFunction() {
  // 代码块
}

// 避免
function someFunction()
{
  // 代码块
}
```

**否则：** 违背这项最佳实践可能会导致意想不到的结果，详见下方 StackOverflow 讨论：

🔗 [**延伸阅读：** "Why do results vary based on curly brace placement?" (StackOverflow)](https://stackoverflow.com/questions/3641519/why-does-a-results-vary-based-on-curly-brace-placement)

<br/><br/>

<a id="-34-separate-your-statements-properly"></a>
## ![✔] 3.4 正确分隔语句

无论你是否使用分号来分隔语句，了解不当换行或自动分号插入（ASI）的常见陷阱，都能帮助你消除常见的语法错误。

**TL;DR：** 使用 ESLint 来及时发现语句分隔隐患。[Prettier](https://prettier.io/) 或 [Standardjs](https://standardjs.com/) 可以自动解决这些问题。

**否则：** 如上一节所示，JavaScript 解释器会在缺少分号时自动在语句末尾插入分号，或者在本应结束语句的地方认为语句尚未结束，从而导致意外的结果。你可以通过使用赋值语句以及避免使用立即执行函数表达式（IIFE）来规避大多数此类意外错误。

### 代码示例

```javascript
// 推荐
function doThing() {
    // ...
}

doThing()

// 推荐

const items = [1, 2, 3]
items.forEach(console.log)

// 避免 — 会抛出异常
const m = new Map()
const a = [1,2,3]
[...m.values()].forEach(console.log)
> [...m.values()].forEach(console.log)
>  ^^^
> SyntaxError: Unexpected token ...

// 避免 — 会抛出异常
const count = 2 // 这里会尝试执行 2()，但 2 不是函数
(function doSomething() {
  // 执行某些操作
}())
// 在立即执行函数之前或 const 定义之后加上分号，将匿名函数的返回值保存到变量中，或者干脆避免使用 IIFE
```

🔗 [**延伸阅读：** "Semi ESLint rule"](https://eslint.org/docs/rules/semi)
🔗 [**延伸阅读：** "No unexpected multiline ESLint rule"](https://eslint.org/docs/rules/no-unexpected-multiline)

<br/><br/>

<a id="-35-name-your-functions"></a>
## ![✔] 3.5 为函数命名

**TL;DR：** 为所有函数命名，包括闭包和回调函数，避免使用匿名函数。这在对 Node 应用进行性能剖析时尤为有用。为所有函数命名可以让你在查看内存快照时轻松分辨当前关注的对象。

**否则：** 当你发现匿名函数占用了大量内存时，利用核心转储（内存快照）排查线上问题会变得非常棘手。

<br/><br/>

<a id="-36-use-naming-conventions-for-variables-constants-functions-and-classes"></a>
## ![✔] 3.6 为变量、常量、函数和类使用命名规范

**TL;DR：** 常量、变量和函数使用 **_lowerCamelCase_**（小驼峰），类使用 **_UpperCamelCase_**（大驼峰，即首字母同样大写），全局变量或静态变量使用 **_UPPER_SNAKE_CASE_**（全大写蛇形命名）。这有助于你轻松区分普通变量、函数、需要实例化的类以及声明在全局模块作用域中的变量。尽量使用具有描述性的名称，但保持简洁。

**否则：** JavaScript 是世界上唯一允许直接调用构造函数（“Class”）而无需先将其实例化的语言。因此，通过以 UpperCamelCase 开头来区分类/构造函数和普通函数就显得尤为重要。

### 3.6 代码示例

```javascript
// 全局变量名称使用 const/let 关键字和 UPPER_SNAKE_CASE
let MUTABLE_GLOBAL = "mutable value";
const GLOBAL_CONSTANT = "immutable value";
const CONFIG = {
  key: "value",
};

// Node.js/JavaScript 生态中 UPPER_SNAKE_CASE 命名的示例
// JavaScript Math.PI 模块
const PI = 3.141592653589793;

// https://github.com/nodejs/node/blob/b9f36062d7b5c5039498e98d2f2c180dca2a7065/lib/internal/http2/core.js#L303
// Node.js http2 模块
const HTTP_STATUS_OK = 200;
const HTTP_STATUS_CREATED = 201;

// 类名使用 UpperCamelCase
class SomeClassExample {
  // 类的静态属性使用 UPPER_SNAKE_CASE
  static STATIC_PROPERTY = "value";
}

// 函数名使用 lowerCamelCase
function doSomething() {
  // 局部作用域变量名使用 const/let 关键字和 lowerCamelCase
  const someConstExample = "immutable value";
  let someMutableExample = "mutable value";
}
```

<br/><br/>

<a id="-37-prefer-const-over-let-ditch-the-var"></a>
## ![✔] 3.7 优先使用 const 而非 let，摒弃 var

**TL;DR：** 使用 `const` 意味着变量一旦被赋值，就不能再被重新赋值。优先使用 `const` 可以防止你倾向于将同一个变量复用于不同用途，并让代码更加清晰。如果变量确实需要重新赋值（例如在 `for` 循环中），则使用 `let` 来声明。`let` 的另一个重要特性是：用它声明的变量仅在定义它的块级作用域内有效。`var` 是函数作用域而非块级作用域，既然 ES6 已经提供了 `const` 和 `let`，[就不应再使用 `var`](https://hackernoon.com/why-you-shouldnt-use-var-anymore-f109a58b9b70)。

**否则：** 追踪一个频繁被修改的变量会让调试变得极其繁琐。

🔗 [**延伸阅读：JavaScript ES6+: var, let, or const?** ](https://medium.com/javascript-scene/javascript-es6-var-let-or-const-ba58b8dcde75)

<br/><br/>

<a id="-38-require-modules-first-not-inside-functions"></a>
## ![✔] 3.8 在文件顶部引入模块，而非在函数内部引入

**TL;DR：** 在每个文件的开头、所有函数之前和之外引入模块（`require`）。这项简单的最佳实践不仅能让你一眼看出该文件的依赖项，还能避免一些潜在问题。

**否则：** Node.js 是同步执行 `require` 的。如果在函数内部调用 `require`，可能会在更关键的时刻阻塞其他请求的处理。此外，如果被引入的模块或其任何依赖抛出错误并导致服务器崩溃，最好尽早发现这一点；而如果在函数内部按需引入模块，就可能无法在启动时及时暴露问题。

<br/><br/>

<a id="-39-set-an-explicit-entry-point-to-a-modulefolder"></a>
## ![✔] 3.9 为模块/目录设置显式的入口文件

### `📝 #updated`

**TL;DR：** 在开发模块或库时，应设置一个显式的根文件来导出公开且核心的代码，避免调用方代码深入导入内部文件并依赖模块内部结构。在 CommonJS（`require`）中，可以通过目录根目录下的 `index.js` 文件或 `package.json` 的 `main` 字段来实现。在 ESM（`import`）中，如果根目录下存在 `package.json`，可以通过 `"exports"` 字段指定模块的根文件；如果没有 `package.json`，则可以在根目录放置一个 `index.js` 文件来统一重新导出所有公开功能。

**否则：** 显式的根文件就像一个公共“接口”，能够封装内部细节，引导调用方使用公开代码，并便于未来在不破坏契约的前提下进行重构与调整。

### 3.9 代码示例 - 避免调用方与模块结构耦合

```javascript
// 避免：调用方过度依赖模块内部结构

// 调用方代码
const SMSWithMedia = require("./SMSProvider/providers/media/media-provider.js");

// 推荐：显式导出公开函数

// index.js，模块代码
module.exports.SMSWithMedia = require("./SMSProvider/providers/media/media-provider.js");

// 调用方代码
const { SMSWithMedia } = require("./SMSProvider");
```

<br/><br/>

<a id="-310-use-the--operator"></a>
## ![✔] 3.10 使用 `===` 运算符

**TL;DR：** 优先使用严格相等运算符 `===`，而不是宽松的抽象相等运算符 `==`。`==` 会在将两个变量转换为相同类型后再进行比较，而 `===` 不会进行类型转换，两个变量必须类型相同且值相等才会判定为相等。

**否则：** 原本不相等的变量在使用 `==` 比较时可能会返回 `true`。

### 3.10 代码示例

```javascript
"" == "0"; // false
0 == ""; // true
0 == "0"; // true

false == "false"; // false
false == "0"; // true

false == undefined; // false
false == null; // false
null == undefined; // true

" \t\r\n " == 0; // true
```

上述所有语句如果改用 `===`，结果都将返回 `false`。

<br/><br/>

<a id="-311-use-async-await-avoid-callbacks"></a>
## ![✔] 3.11 使用 Async/Await，避免回调函数

**TL;DR：** `async-await` 是表达异步流程最简单的方式，因为它能让异步代码看起来像同步代码一样。`async-await` 还能让代码更加紧凑，并支持使用 `try-catch`。在**绝大多数**场景下，这种写法已经取代了回调函数和原生 Promise 链。在代码中使用它，大概是你能送给代码阅读者的最好礼物。

**否则：** 用回调风格处理异步错误恐怕是通往“地狱”的最快路径——这种风格迫使你到处编写错误检查代码、处理别扭的深层嵌套，并使代码执行流变得难以推理。

🔗[**延伸阅读：** Guide to async-await 1.0](https://github.com/yortus/asyncawait)

<br/><br/>

<a id="-312-use-arrow-function-expressions-"></a>
## ![✔] 3.12 使用箭头函数表达式 (=>)

**TL;DR：** 虽然推荐使用 `async-await` 并尽量避免将函数作为参数传递，但在与接收 Promise 或回调函数的旧式 API 交互时，箭头函数能让代码结构更加紧凑，同时保留外层函数的词法作用域上下文（即 `this`）。

**否则：** 冗长的代码（如 ES5 风格的函数写法）更容易出错，也更难阅读。

🔗 [**延伸阅读：It’s Time to Embrace Arrow Functions**](https://medium.com/javascript-scene/familiarity-bias-is-holding-you-back-its-time-to-embrace-arrow-functions-3d37e1a9bb75)

<br/><br/>

<a id="-313-avoid-effects-outside-of-functions"></a>
## ![✔] 3.13 避免在函数外部产生副作用

### `🌟 #new`

**TL;DR：** 避免将带有副作用的代码（如网络请求或数据库调用）放在函数外部。此类代码会在其他文件 `require` 该文件时立即执行。这些“游离”代码可能在底层系统尚未就绪时就开始运行；即使在运行时最终根本不会用到该模块中的函数，它也会带来性能开销；此外，在函数外部直接发起的数据库或网络调用也更难在测试中进行 Mock。相反，应当将这些代码放入需要显式调用的函数中。如果某些数据库或网络逻辑必须在模块加载时立即执行，请考虑使用工厂模式（Factory Pattern）或揭示模块模式（Revealing Module Pattern）。

**否则：** 典型的 Web 框架会负责配置错误处理器、环境变量和监控系统。如果数据库或网络调用在 Web 框架初始化完成之前就已触发，它们不仅无法被监控捕获，还可能因缺少配置数据而失败。

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="4-testing-and-overall-quality-practices"></a>
# `4. 测试与整体质量实践`

\_我们有专门的测试指南，详见下文。这里的最佳实践列表只是这些指南的简要总结

a. [JavaScript 测试最佳实践](https://github.com/goldbergyoni/javascript-testing-best-practices)
b. [Node.js 测试 - 进阶指南](https://github.com/testjavascript/nodejs-integration-tests-best-practices)
\_

<a id="-41-at-the-very-least-write-api-component-testing"></a>
## ![✔] 4.1 至少要编写 API（组件）测试

**TL;DR:** 由于开发周期紧张，或者“测试项目”失控并最终被废弃，大多数项目根本没有任何自动化测试。因此，应优先从 API 测试入手——它的编写成本最低，却能提供比单元测试更高的覆盖率（你甚至可以使用 [Postman](https://www.getpostman.com/) 等工具无代码地构建 API 测试）。之后，如果你有更多的资源和时间，再继续补充单元测试、数据库测试、性能测试等更高级的测试类型

**否则：** 你可能会花上好几天编写单元测试，结果却发现系统覆盖率只有 20%

<br/><br/>

<a id="-42-include-3-parts-in-each-test-name"></a>
## ![✔] 4.2 每个测试名称都应包含 3 个部分

### `🌟 #new`

**TL;DR:** 让测试从需求层面“开口说话”，使不熟悉代码内部实现的 QA 工程师和开发者也能一目了然。在测试名称中明确说明：被测对象（被测单元）、在什么条件下、以及预期结果是什么

**否则：** 一次部署刚刚失败，一个名为“Add product”的测试挂了。这能告诉你究竟是哪里出了故障吗？

🔗 [**阅读更多：每个测试名称都应包含 3 个部分**](./sections/testingandquality/3-parts-in-name.md)

<br/><br/>

<a id="-43-structure-tests-by-the-aaa-pattern"></a>
## ![✔] 4.3 按 AAA 模式组织测试结构

### `🌟 #new`

**TL;DR:** 使用 3 个清晰分隔的段落来组织你的测试：Arrange（准备）、Act（执行）和 Assert（断言），即 AAA 模式。第一部分包含测试环境与数据准备，接着执行被测单元，最后是断言阶段。遵循这一结构可以确保读者无需消耗脑力去理解测试意图

**否则：** 你每天不仅要花很长时间去理解业务主代码，就连本该最轻松的部分（测试）也同样费脑

🔗 [**阅读更多：按 AAA 模式组织测试结构**](./sections/testingandquality/aaa.md)

<br/><br/>

<a id="-44-ensure-node-version-is-unified"></a>
## ![✔] 4.4 确保 Node 版本统一

### `🌟 #new`

**TL;DR:** 使用工具在不同环境和开发者之间引导或强制使用相同的 Node.js 版本。像 [nvm](https://github.com/nvm-sh/nvm) 和 [Volta](https://volta.sh/) 这样的工具允许在文件中指定项目的版本，这样每位团队成员只需运行一条命令即可与项目版本保持一致。你还可以将该定义同步复制到 CI 和生产运行时中（例如，将指定的版本号复制到 .Dockerfile 构建文件和 CI 配置文件中）

**否则：** 开发者可能会因为使用了与队友不同的 Node.js 版本而遇到或漏掉某个错误。更糟的是，生产运行时可能与执行测试的环境完全不同

<br/><br/>

<a id="-45-avoid-global-test-fixtures-and-seeds-add-data-per-test"></a>
## ![✔] 4.5 避免使用全局测试夹具和种子数据，为每个测试单独添加数据

**TL;DR:** 为了防止测试之间产生耦合并方便理清测试流程，每个测试都应当只添加并操作属于自己的那一组数据库行。每当某个测试需要获取或假设某些数据库数据存在时，它必须显式添加这些数据，并避免修改任何其他记录

**否则：** 设想这样一个场景：部署因为测试失败而中止，团队花费宝贵时间排查后，却得出一个令人沮丧的结论：系统本身运行正常，只是测试之间相互干扰导致构建失败

🔗 [**阅读更多：避免使用全局测试夹具**](./sections/testingandquality/avoid-global-test-fixture.md)

<br/><br/>

<a id="-46-tag-your-tests"></a>
## ![✔] 4.6 为测试打标签

**TL;DR:** 不同的场景需要运行不同的测试：快速的冒烟测试、无 I/O 测试应在开发者保存或提交文件时运行，而完整的端到端测试通常在提交新的 Pull Request 时运行，等等。这可以通过给测试打上诸如 #cold #api #sanity 之类的关键字标签来实现，从而让测试框架按关键字筛选并执行所需的测试子集。例如，在 [Mocha](https://mochajs.org/) 中可以这样只运行 sanity 测试组：mocha --grep 'sanity'

**否则：** 每当开发者做了一点小改动就运行包含数十次数据库查询在内的全部测试，会变得极其缓慢，并打击开发者运行测试的积极性

<br/><br/>

<a id="-47-check-your-test-coverage-it-helps-to-identify-wrong-test-patterns"></a>
## ![✔] 4.7 检查测试覆盖率，这有助于发现错误的测试模式

**TL;DR:** 像 [Istanbul](https://github.com/istanbuljs/istanbuljs)/[NYC](https://github.com/istanbuljs/nyc) 这样的代码覆盖率工具非常实用，原因有三：首先它是免费且开箱即用的（几乎无需额外工作就能获得报告）；其次它有助于及时发现测试覆盖率的下降；最后但同样重要的是，它能揭示测试中的盲区：通过查看彩色的代码覆盖率报告，你可以发现诸如 catch 代码块等从未被测试到的区域（意味着测试只覆盖了正常路径，而没有验证应用在出错时的行为）。建议设置规则：当覆盖率低于特定阈值时使构建失败

**否则：** 就没有任何自动化指标能够在大量代码未被测试覆盖时向你发出警告

<br/><br/>

<a id="-48-use-production-like-environment-for-e2e-testing"></a>
## ![✔] 4.8 使用类生产环境进行 e2e 测试

**TL;DR:** 包含真实数据的端到端（e2e）测试过去一直是 CI 流程中最薄弱的环节，因为它依赖数据库等多个重型服务。请使用尽可能接近真实生产环境的测试环境，例如 a-continue（此处缺少 -continue 内容，需补充。从**否则**部分判断，这里应该提到 docker-compose）

**否则：** 如果没有 docker-compose，团队就必须为包括开发者本机在内的每个测试环境单独维护一套测试数据库，并保持所有数据库同步，以免测试结果在不同环境下出现差异

<br/><br/>

<a id="-49-refactor-regularly-using-static-analysis-tools"></a>
## ![✔] 4.9 使用静态分析工具定期重构

**TL;DR:** 静态分析工具能提供客观的方式来提升代码质量，并让代码保持可维护性。你可以将静态分析工具集成到 CI 构建中，在发现代码坏味道时让构建失败。与普通的 Lint 检查相比，它的主要优势在于能够跨多个文件检查代码质量（例如检测重复代码）、执行高级分析（例如代码复杂度），以及跟踪代码问题的历史变化与改进进度。你可以使用的两个工具示例是 [Sonarqube](https://www.sonarqube.org/)（2,600+ [stars](https://github.com/SonarSource/sonarqube)）和 [Code Climate](https://codeclimate.com/)（1,500+ [stars](https://github.com/codeclimate/codeclimate)）。

**否则：** 如果代码质量低劣，bug 和性能问题就会一直如影随形，再炫酷的新库或最前沿的特性也无法解决

🔗 [**阅读更多：重构！**](./sections/testingandquality/refactoring.md)

<br/><br/>

<a id="-410-mock-responses-of-external-http-services"></a>
## ![✔] 4.10 Mock 外部 HTTP 服务的响应

### `🌟 #new`

**TL;DR:** 使用网络 Mock 工具来模拟通过网络访问的外部协作服务的响应（例如 REST、Graph）。这不仅对于隔离被测组件至关重要，更重要的是能够模拟非正常路径（non-happy path）的流程。像 [nock](https://github.com/nock/nock)（进程内）或 [Mock-Server](https://www.mock-server.com/) 这样的工具允许你仅用一行代码就定义外部服务的特定响应。请记住同时模拟错误、延迟、超时以及生产环境中可能发生的任何其他事件

**否则：** 允许你的组件直接请求真实的外部服务实例，很可能会产生只覆盖正常路径的天真测试，而且这些测试还可能变得不稳定且运行缓慢

🔗 [**阅读更多：Mock 外部服务**](./sections/testingandquality/mock-external-services.md)

<a id="-411-test-your-middlewares-in-isolation"></a>
## ![✔] 4.11 隔离测试你的 Middleware

**TL;DR:** 当某个 Middleware 包含跨越多个请求的庞大逻辑时，非常值得在不启动整个 Web 框架的情况下对其进行隔离测试。通过对 {req, res, next} 对象进行 Stub 和 Spy，可以轻松做到这一点

**否则：** Express Middleware 中的一个 bug === 所有或大多数请求中的 bug

🔗 [**阅读更多：隔离测试 Middleware**](./sections/testingandquality/test-middlewares.md)

<a id="-412-specify-a-port-in-production-randomize-in-testing"></a>
## ![✔] 4.12 在生产环境中指定端口，在测试中随机分配端口

### `🌟 #new`

**TL;DR:** 在针对 API 进行测试时，通常且理想的做法是在测试内部初始化 Web 服务器。在测试中让服务器随机分配端口，可以避免端口冲突。如果你使用的是 Node.js http server（大多数框架底层都使用它），只需要传入端口号 0 即可——这会自动随机分配一个可用端口

**否则：** 指定固定端口会导致两个测试进程无法同时运行。而大多数现代测试运行器默认都会使用多进程并发运行

🔗 [**阅读更多：为测试随机分配端口**](./sections/testingandquality/randomize-port.md)

<a id="-413-test-the-five-possible-outcomes"></a>
## ![✔] 4.13 测试五种可能的结果

### `🌟 #new`

**TL;DR:** 在测试一个业务流程时，请确保覆盖五种潜在的结果类别。每当某个动作被触发（例如 API 调用）时，就会产生相应的反应，并生成有意义的**结果（outcome）**，这些结果都需要进行测试。每个流程都可能有五种结果类型：响应（response）、可见的状态变更（例如数据库）、对外发起的 API 调用、队列中的新消息，以及可观测性调用（例如日志、指标）。请参阅这里的[检查清单](https://testjavascript.com/wp-content/uploads/2021/10/the-backend-checklist.pdf)。每种结果类型都有其独特的挑战和应对技巧——我们对此主题也有一份专门的指南：[Node.js 测试 - 进阶指南](https://github.com/testjavascript/nodejs-integration-tests-best-practices)

**否则：** 设想一下测试向系统添加新产品的场景。人们常常只看到对有效响应进行断言的测试。可如果虽然返回了成功响应，但产品实际上持久化失败了呢？如果添加新产品还需要调用某个外部服务，或者向队列发送一条消息——难道测试不也应该对这些结果进行断言吗？各种分支路径很容易被遗漏，这正是[检查清单派上用场的地方](https://testjavascript.com/wp-content/uploads/2021/10/the-backend-checklist.pdf)

🔗 [**阅读更多：测试五种结果**](./sections/testingandquality/test-five-outcomes.md)

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="5-going-to-production-practices"></a>
# `5. 生产环境实践`

<a id="-51-monitoring"></a>
## ![✔] 5.1. 监控

**TL;DR：** 监控的核心是在客户发现问题之前就提前发现它——显然，这件事怎么重视都不为过。市面上各类方案眼花缭乱，不妨先定义好必须跟踪的基础指标（详情见下文我的建议），再去考量其他锦上添花的功能，最终选出能满足所有需求的方案。无论如何，可观测性的四个层面都必须覆盖：可用性（uptime）、聚焦于用户侧症状及 Event Loop 延迟等 Node.js 技术指标的度量指标（metrics）、基于 OpenTelemetry 的分布式链路追踪，以及日志记录。点击下方的“延伸阅读”即可查看各类方案概览

**否则：** 系统故障 === 客户失望。就是这么简单

🔗 [**延伸阅读：监控！**](./sections/production/monitoring.md)

<br/><br/>

<a id="-52-increase-the-observability-using-smart-logging"></a>
## ![✔] 5.2. 利用智能日志提升可观测性

**TL;DR：** 日志既可能只是一个杂乱无章的调试语句仓库，也可以成为构建精美仪表盘、清晰呈现应用运行全貌的基石。从第一天起就要规划好你的日志平台：包括日志如何采集、存储与分析，从而确保真正能够从中提取出所需的关键信息（例如错误率、跨服务和跨服务器的完整事务追踪等）

**否则：** 你最终只会得到一个难以排查定位的黑盒，最后不得不回头重写所有日志语句，只为补充当时缺少的上下文信息

🔗 [**延伸阅读：利用智能日志提升透明度**](./sections/production/smartlogging.md)

<br/><br/>

<a id="-53-delegate-anything-possible-eg-gzip-ssl-to-a-reverse-proxy"></a>
## ![✔] 5.3. 尽可能将任务（如 gzip、SSL）委托给反向代理处理

**TL;DR：** Node 并不擅长执行 gzip 压缩、SSL 终结（SSL termination）等 CPU 密集型任务。这类工作应当交由 nginx、HAProxy 或云厂商提供的专用基础设施服务来处理

**否则：** 原本就珍贵的单线程将被这些基础设施任务长期占用，无法专心处理核心业务逻辑，应用性能也会随之下降

🔗 [**延伸阅读：尽可能将任务（如 gzip、SSL）委托给反向代理处理**](./sections/production/delegatetoproxy.md)

<br/><br/>

<a id="-54-lock-dependencies"></a>
## ![✔] 5.4. 锁定依赖版本

**TL;DR：** 你的代码在所有环境中都必须保持完全一致；如果没有专门的锁文件，npm 会允许依赖在不同环境之间发生版本漂移。请务必提交 package-lock.json 文件，确保各个环境的依赖完全一致

**否则：** QA 辛苦测试并批准通过的版本，到了生产环境却可能表现出完全不同的行为；更糟糕的是，同一个生产集群中的不同服务器甚至可能运行着不同版本的代码

🔗 [**延伸阅读：锁定依赖版本**](./sections/production/lockdependencies.md)

<br/><br/>

<a id="-55-guard-process-uptime-using-the-right-tool"></a>
## ![✔] 5.5. 使用合适的工具保障进程持续运行

**TL;DR：** 进程在发生故障时必须能够继续提供服务或自动重启。容器化平台（如 Kubernetes）和 Serverless 等现代运行时平台会自动接管这项工作。当应用部署在裸金属服务器上时，则必须借助 [systemd](https://systemd.io/) 等进程管理工具。切忌在会主动监控应用实例的现代平台（如 Kubernetes）中再额外引入自定义的进程管理工具——这样做会对底层基础设施掩盖故障。当底层基础设施无法感知到错误时，它也就无法执行有效的容错措施（例如将实例重新调度到其他节点上）

**否则：** 在缺乏明确策略的情况下同时混用过多工具（如集群管理、Docker、PM2）来运行数十个实例，很容易演变成一场 DevOps 灾难

🔗 [**延伸阅读：使用合适的工具保障进程持续运行**](./sections/production/guardprocess.md)

<br/><br/>

<a id="-56-utilize-all-cpu-cores"></a>
## ![✔] 5.6. 充分利用所有 CPU 核心

**TL;DR：** 在默认的最基础形态下，Node 应用只会运行在单个 CPU 核心上，其余核心则处于闲置状态。你有责任通过复制多份 Node 进程来充分利用所有 CPU。大多数现代运行时平台（如 Kubernetes）允许运行多个应用实例副本，但它们并不会替你核实所有核心是否都已被充分利用——这仍需要你自行负责。如果应用部署在裸金属服务器上，也同样需要由你引入相应的进程多实例方案（例如 systemd）

**否则：** 你的应用很可能只利用了可用计算资源的 25%（！）甚至更少。要知道一台常见的服务器通常至少有 4 个 CPU 核心，而简单直接地部署 Node.js 却只会用到其中 1 个（即便使用了 AWS Beanstalk 这类 PaaS 服务也是如此！）

🔗 [**延伸阅读：充分利用所有 CPU 核心**](./sections/production/utilizecpu.md)

<br/><br/>

<a id="-57-create-a-maintenance-endpoint"></a>
## ![✔] 5.7. 创建“维护接口（maintenance endpoint）”

**TL;DR：** 通过受安全保护的 API 暴露一系列系统相关信息（如内存使用情况、REPL 等）。虽然强烈建议优先依赖成熟且经过实战检验的标准工具，但有些有价值的信息获取和运维操作通过代码实现反而更加便捷

**否则：** 你会发现自己频繁在进行“诊断性部署”——仅仅为了提取一些排查问题所需的信息，就不得不把临时代码发布到生产环境

🔗 [**延伸阅读：创建“维护接口”**](./sections/production/createmaintenanceendpoint.md)

<br/><br/>

<a id="-58-discover-the-unknowns-using-apm-products"></a>
## ![✔] 5.8. 借助 APM 产品发现未知隐患

### `📝 #updated`

**TL;DR：** 考虑为生产技术栈再增加一层安全保障——APM。虽然大多数表面症状及其原因可以通过传统监控手段发现，但在分布式系统中，水下往往还藏着更多不易察觉的问题。应用性能监控产品（即 APM）能够自动超越传统监控的局限，提供更深一层的隐患发现能力与更佳的开发者体验。举几个例子，部分 APM 产品能高亮标出**终端用户侧**加载过慢的事务并直接给出根因线索；此外，当开发者排查错误日志时，APM 还能展示错误发生当下服务器正在忙于处理什么任务，从而提供更完整的上下文

**否则：** 即使你在测量 API 性能和停机时间上投入了大量精力，也很可能始终不知道在真实业务场景下哪部分代码最慢，以及它们究竟如何影响了用户体验

🔗 [**延伸阅读：借助 APM 产品发现错误与停机问题**](./sections/production/apmproducts.md)

<br/><br/>

<a id="-59-make-your-code-production-ready"></a>
## ![✔] 5.9. 让代码达到生产就绪标准

**TL;DR：** 编写代码时就要着眼于最终上线，从第一天起就为生产环境做好规划。这听起来有些笼统，所以我整理了一些与生产运维密切相关的开发实战技巧（点击下方“延伸阅读”）

**否则：** 如果系统本身代码写得一团糟，就算是世界冠军级别的 IT/DevOps 工程师也无力回天

🔗 [**延伸阅读：让代码达到生产就绪标准**](./sections/production/productioncode.md)

<br/><br/>

<a id="-510-measure-and-guard-the-memory-usage"></a>
## ![✔] 5.10. 度量并守护内存使用情况

**TL;DR：** Node.js 在内存管理方面一直颇受争议：V8 引擎对内存使用设有软上限（1.4GB），而且 Node 代码中本身也存在一些已知的内存泄漏路径——因此持续监控 Node 进程的内存状况必不可少。对于小型应用，你可以定期通过 shell 命令检查内存；但对于中大型应用，则建议将内存监控集成到健壮的监控体系中

**否则：** 你的进程内存可能会像[沃尔玛曾遭遇的案例](https://www.joyent.com/blog/walmart-node-js-memory-leak)那样，每天泄漏上百兆字节

🔗 [**延伸阅读：度量并守护内存使用情况**](./sections/production/measurememory.md)

<br/><br/>

<a id="-511-get-your-frontend-assets-out-of-node"></a>
## ![✔] 5.11. 将前端静态资源从 Node 中剥离

**TL;DR：** 请使用专门的基础设施（nginx、S3、CDN）来托管和分发前端内容；受限于单线程模型，Node 在处理大量静态文件时性能会明显受损。这一原则的一个例外是服务端渲染（SSR）场景

**否则：** 你的单一 Node 线程将忙于流式传输成百上千个 HTML/图片/Angular/React 文件，而无法把全部资源集中用于它原本最擅长的任务——提供动态内容服务

🔗 [**延伸阅读：将前端静态资源从 Node 中剥离**](./sections/production/frontendout.md)

<br/><br/>

<a id="-512-strive-to-be-stateless"></a>
## ![✔] 5.12. 尽量保持无状态（Stateless）

**TL;DR：** 将所有类型的_数据_（例如用户会话、缓存、上传的文件）都存储在外部数据存储中。如果应用在进程内部保存状态数据，就会额外增加运维复杂度——例如需要将同一用户的请求路由到固定实例，以及重启进程所带来的更高代价。为了推动并落实无状态架构，大多数现代运行时平台甚至支持定期自动“回收重启（reapp-ing）”应用实例

**否则：** 某一台服务器的故障将直接演变为整个应用的停机，而不是仅仅下线一台异常机器。此外，由于请求强依赖于特定服务器，水平扩容的弹性也将大打折扣

🔗 [**延伸阅读：保持无状态，几乎每天都可以放心重启服务器**](./sections/production/bestateless.md)

<br/><br/>

<a id="-513-use-tools-that-automatically-detect-vulnerabilities"></a>
## ![✔] 5.13. 使用工具自动检测安全漏洞

**TL;DR：** 即便是像 Express 这样备受认可的知名依赖库，也难免会不时曝出已知漏洞，使系统面临安全风险。借助社区和商业安全工具，可以轻松应对这一问题：它们会持续扫描漏洞并（在本地或 GitHub 上）发出告警，部分工具甚至能直接为你打上补丁

**否则：** 如果不借助专用工具，想要让代码远离安全漏洞，你就不得不时刻人工盯紧网上发布的各类新威胁情报。这实在太繁琐了

🔗 [**延伸阅读：使用工具自动检测安全漏洞**](./sections/production/detectvulnerabilities.md)

<br/><br/>

<a id="-514-assign-a-transaction-id-to-each-log-statement"></a>
## ![✔] 5.14. 为每条日志语句分配一个 Transaction ID

**TL;DR：** 为同一次请求产生的所有日志条目分配相同的标识符，例如 transaction-id: uuid()（也常被称为 correlation-id、tracing-id 或 request-context）。这样在日志中排查错误时，就能轻松还原出故障前后到底发生了什么。Node 提供了内置机制 [AsyncLocalStorage](https://nodejs.org/api/async_context.html)，用于在异步调用链路之间持续传递同一上下文。详见文内代码示例

**否则：** 在没有上下文信息的情况下查看生产环境错误日志——不知道此前发生了什么——会让问题分析变得无比困难且耗时

🔗 [**延伸阅读：为每条日志语句分配“TransactionId”**](./sections/production/assigntransactionid.md)

<br/><br/>

<a id="-515-set-node_envproduction"></a>
## ![✔] 5.15. 设置 `NODE_ENV=production`

**TL;DR：** 将环境变量 `NODE_ENV` 设置为“production”或“development”，以标识是否应当启用生产环境优化——部分 npm 包会读取当前环境变量，并针对生产环境对代码进行专门优化

**否则：** 忽略这个看似简单的配置项，在使用诸如 Express 服务端渲染等特定库时，可能会导致性能大幅下降

🔗 [**延伸阅读：设置 NODE_ENV=production**](./sections/production/setnodeenv.md)

<br/><br/>

<a id="-516-design-automated-atomic-and-zero-downtime-deployments"></a>
## ![✔] 5.16. 设计自动化、原子化且零停机的部署流程

**TL;DR：** 研究表明，部署频率越高的团队，发生严重生产故障的概率反而越低。无需高风险手动操作且不中断服务的快速自动化部署，能够显著改善整个发布体验。如今 Docker 与 CI 工具的结合已成为流线型部署的行业标准，建议优先采用这种方案来实现

**否则：** 部署耗时漫长 -> 生产环境停机与人为失误 -> 团队对发布产生畏惧与不自信 -> 部署与新功能交付频率下降

<br/><br/>

<a id="-517-use-an-lts-release-of-nodejs"></a>
## ![✔] 5.17. 使用 Node.js 的 LTS 长期支持版本

**TL;DR：** 确保你使用的是 Node.js 的 LTS（长期支持）版本，以便持续获得关键缺陷修复、安全更新以及性能改进

**否则：** 新近披露的缺陷或漏洞可能会被用于攻击生产环境中运行的应用，同时你的应用也可能失去各类第三方模块的支持，从而变得更难维护

🔗 [**延伸阅读：使用 Node.js 的 LTS 长期支持版本**](./sections/production/LTSrelease.md)

<br/><br/>

<a id="-518-log-to-stdout-avoid-specifying-log-destination-within-the-app"></a>
## ![✔] 5.18. 将日志输出到 stdout，避免在应用内指定日志存储目的地

### `📝 #updated`

**TL;DR：** 日志的输出目的地不应由开发者硬编码在应用代码里，而应当交由应用所处的运行环境来决定。开发者只需通过日志工具将日志写入 `stdout`，再由运行环境（容器、服务器等）把 `stdout` 数据流通过管道转发到合适的目标系统（如 Splunk、Graylog、ElasticSearch 等）。

**否则：** 如果由开发者在代码中写死日志路由，运维人员想要自定义日志去向时就会失去灵活性。除此之外，如果应用尝试直接把日志发往远程目标（例如 ElasticSearch），一旦发生崩溃或异常退出（panic/crash），后续原本能解释故障原因的关键日志将无法送达

🔗 [**延伸阅读：日志路由**](./sections/production/logrouting.md)

<br/><br/>

<a id="-519-install-your-packages-with-npm-ci"></a>
## ![✔] 5.19. 使用 `npm ci` 安装依赖包

**TL;DR：** 运行 `npm ci` 来严格执行依赖的全新安装，确保与 package.json 和 package-lock.json 完全匹配。显然，生产环境代码必须使用与测试阶段完全一致的依赖包版本。虽然 package-lock.json 规定了依赖的精确版本，但当它与 package.json 出现不一致时，`npm install` 命令会以 package.json 作为权威来源；相反，当这两个文件不匹配时，`npm ci` 命令会直接报错退出

**否则：** QA 辛苦测试并批准通过的版本，到了生产环境却可能表现出完全不同的行为；更糟糕的是，同一个生产集群中的不同服务器甚至可能运行着不同版本的代码。

🔗 [**延伸阅读：使用 npm ci**](./sections/production/installpackageswithnpmci.md)

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="6-security-best-practices"></a>
# `6. 安全最佳实践`

<div align="center">
<img src="https://img.shields.io/badge/OWASP%20Threats-Top%2010-green.svg" alt="54 items"/>
</div>

<a id="-61-embrace-linter-security-rules"></a>
## ![✔] 6.1. 启用 Linter 安全规则

<a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20XSS%20-green.svg" alt=""/></a>

**TL;DR：** 使用安全相关的 Linter 插件（例如 [eslint-plugin-security](https://github.com/nodesecurity/eslint-plugin-security)），尽可能早地捕获安全漏洞和隐患——最好在编码阶段就发现。这有助于捕获诸如使用 eval、调用子进程或通过字符串字面量（例如用户输入）导入模块等安全薄弱点。点击下方的“阅读更多”查看会被安全 Linter 捕获的代码示例

**否则：** 开发阶段本可轻松解决的安全隐患，到了生产环境就会演变成严重问题。此外，项目可能无法遵循一致的代码安全规范，从而引入漏洞，或意外将敏感密钥提交到远程仓库

🔗 [**阅读更多：Lint 规则**](./sections/security/lintrules.md)

<br/><br/>

<a id="-62-limit-concurrent-requests-using-a-middleware"></a>
## ![✔] 6.2. 使用中间件限制并发请求

<a href="https://www.owasp.org/index.php/Denial_of_Service" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20DDOS%20-green.svg" alt=""/></a>

**TL;DR：** DoS 攻击非常常见且相对容易实施。请使用外部服务（如云负载均衡器、云防火墙、nginx）、[rate-limiter-flexible](https://www.npmjs.com/package/rate-limiter-flexible) 包或限流中间件（例如 [express-rate-limit](https://www.npmjs.com/package/express-rate-limit)，适用于规模较小且非核心的应用）来实现速率限制

**否则：** 应用可能会遭受攻击并导致拒绝服务，使真实用户遭遇服务降级或无法访问。

🔗 [**阅读更多：实现速率限制**](./sections/security/limitrequests.md)

<br/><br/>

<a id="-63-extract-secrets-from-config-files-or-use-packages-to-encrypt-them"></a>
## ![✔] 6.3 从配置文件中抽离密钥或使用第三方包对其进行加密

<a href="https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A6:Security%20Misconfiguration%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A3-Sensitive_Data_Exposure" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A3:Sensitive%20Data%20Exposure%20-green.svg" alt=""/></a>

**TL;DR：** 切勿将明文密钥存储在配置文件或源码中。相反，应使用诸如 Vault 类产品、Kubernetes/Docker Secrets 等密钥管理系统，或通过环境变量注入。如果万不得已需要将密钥存入代码库，则必须对其进行加密并加以管理（如密钥轮换、过期控制、审计等）。请使用 pre-commit/push 钩子，防止意外提交密钥

**否则：** 即使是私有代码仓库，也可能因误操作而变为公开，届时所有密钥都会暴露。外部人员一旦获得代码库的访问权限，就会间接获得相关系统（数据库、API、服务等）的访问权限。

🔗 [**阅读更多：密钥管理**](./sections/security/secretmanagement.md)

<br/><br/>

<a id="-64-prevent-query-injection-vulnerabilities-with-ormodm-libraries"></a>
## ![✔] 6.4. 使用 ORM/ODM 库防止查询注入漏洞

<a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a>

**TL;DR：** 为防止 SQL/NoSQL 注入及其他恶意攻击，请始终使用能够对数据进行转义或支持命名/索引参数化查询的 ORM/ODM 或数据库库，并负责校验用户输入是否符合预期类型。切勿直接使用 JavaScript 模板字符串或字符串拼接将值注入查询语句，因为这会让应用暴露在各种漏洞风险之下。所有口碑良好的 Node.js 数据访问库（例如 [Sequelize](https://github.com/sequelize/sequelize)、[Knex](https://github.com/tgriesser/knex)、[mongoose](https://github.com/Automattic/mongoose)）都内置了针对注入攻击的防护。

**否则：** 未经校验或未净化的用户输入在使用 MongoDB 进行 NoSQL 操作时可能导致操作符注入；而不使用合适的净化系统或 ORM，则会轻易允许 SQL 注入攻击，造成巨大的漏洞。

🔗 [**阅读更多：使用 ORM/ODM 库防止查询注入**](./sections/security/ormodmusage.md)

<br/><br/>

<a id="-65-collection-of-generic-security-best-practices"></a>
## ![✔] 6.5. 通用安全最佳实践合集

**TL;DR：** 这是一份与 Node.js 无直接关联的安全建议合集——在这方面 Node 的实现与其他语言并无太大差异。点击“阅读更多”即可快速浏览。

🔗 [**阅读更多：常见安全最佳实践**](./sections/security/commonsecuritybestpractices.md)

<br/><br/>

<a id="-66-adjust-the-http-response-headers-for-enhanced-security"></a>
## ![✔] 6.6. 调整 HTTP 响应头以增强安全性

<a href="https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A6:Security%20Misconfiguration%20-green.svg" alt=""/></a>

**TL;DR：** 你的应用应当使用安全响应头，以防止攻击者利用跨站脚本（XSS）、点击劫持等常见攻击及其他恶意手段。借助 [helmet](https://www.npmjs.com/package/helmet) 等模块可以轻松配置这些响应头。

**否则：** 攻击者可能会直接对你的应用用户发起攻击，导致严重的安全漏洞

🔗 [**阅读更多：在应用中使用安全响应头**](./sections/security/secureheaders.md)

<br/><br/>

<a id="-67-constantly-and-automatically-inspect-for-vulnerable-dependencies"></a>
## ![✔] 6.7. 持续自动检查存在漏洞的依赖

<a href="https://www.owasp.org/index.php/Top_10-2017_A9-Using_Components_with_Known_Vulnerabilities" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A9:Known%20Vulnerabilities%20-green.svg" alt=""/></a>

**TL;DR：** 在 npm 生态中，一个项目通常会有大量依赖。随着新漏洞不断被发现，应始终对依赖进行检查。使用 [npm audit](https://docs.npmjs.com/cli/audit) 或 [snyk](https://snyk.io/) 等工具来跟踪、监控并修补存在漏洞的依赖。将这些工具集成到你的 CI 配置中，以便在有漏洞的依赖进入生产环境之前就将其拦截。

**否则：** 攻击者可能会探测出你所使用的 Web 框架，并利用其所有已知漏洞发起攻击。

🔗 [**阅读更多：依赖安全**](./sections/security/dependencysecurity.md)

<br/><br/>

<a id="-68-protect-users-passwordssecrets-using-bcrypt-or-scrypt"></a>
## ![✔] 6.8. 使用 bcrypt 或 scrypt 保护用户密码/密钥

<a href="https://www.owasp.org/index.php/Top_10-2017_A2-Broken_Authentication" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A9:Broken%20Authentication%20-green.svg" alt=""/></a>

**TL;DR：** 密码或密钥（例如 API Key）应使用安全的哈希加盐函数（如 `bcrypt`、`scrypt`，最差也应使用 `pbkdf2`）进行存储。

**否则：** 未使用安全函数存储的密码和密钥极易遭受暴力破解和字典攻击，最终导致泄露。

🔗 [**阅读更多：用户密码**](./sections/security/userpasswords.md)

<br/><br/>

<a id="-69-escape-html-js-and-css-output"></a>
## ![✔] 6.9. 转义 HTML、JS 和 CSS 输出

<a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A7:XSS%20-green.svg" alt=""/></a>

**TL;DR：** 发送到浏览器的不可信数据可能会被执行，而不仅仅是作为内容展示，这通常被称为跨站脚本（XSS）攻击。可以通过使用专门的库将数据显式标记为永远不应被执行的纯内容（即编码、转义），来缓解这一风险

**否则：** 攻击者可能会将恶意 JavaScript 代码存入你的数据库，而这些代码随后会被原封不动地发送给倒霉的客户端

🔗 [**阅读更多：转义输出**](./sections/security/escape-output.md)

<br/><br/>

<a id="-610-validate-incoming-json-schemas"></a>
## ![✔] 6.10. 校验传入的 JSON Schema

<a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A7: XSS%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A8-Insecure_Deserialization" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A8:Insecured%20Deserialization%20-green.svg" alt=""/></a>

**TL;DR：** 校验传入请求的请求体载荷并确保其符合预期，如果不符合则快速失败（fail fast）。为了避免在每个路由中编写繁琐的校验代码，你可以使用轻量级的 JSON 校验方案，例如 [jsonschema](https://www.npmjs.com/package/jsonschema) 或 [joi](https://www.npmjs.com/package/joi)

**否则：** 过于宽松的处理方式会极大地扩大攻击面，并促使攻击者尝试大量输入，直到找到能使应用崩溃的组合

🔗 [**阅读更多：校验传入的 JSON Schema**](./sections/security/validation.md)

<br/><br/>

<a id="-611-support-blocklisting-jwts"></a>
## ![✔] 6.11. 支持将 JWT 加入黑名单

<a href="https://www.owasp.org/index.php/Top_10-2017_A2-Broken_Authentication" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A9:Broken%20Authentication%20-green.svg" alt=""/></a>

**TL;DR：** 使用 JSON Web Token（例如配合 [Passport.js](https://github.com/jaredhanson/passport)）时，默认情况下没有机制可以撤销已签发 Token 的访问权限。一旦你发现某些恶意用户行为，只要他们持有有效 Token，就无法阻止其访问系统。可以通过实现不可信 Token 的黑名单，并在每次请求时进行校验，来缓解这一问题。

**否则：** 过期或遗失的 Token 可能会被第三方恶意用于访问应用并冒充 Token 的所有者。

🔗 [**阅读更多：将 JSON Web Token 加入黑名单**](./sections/security/expirejwt.md)

<br/><br/>

<a id="-612-prevent-brute-force-attacks-against-authorization"></a>
## ![✔] 6.12. 防止针对身份认证的暴力破解攻击

<a href="https://www.owasp.org/index.php/Top_10-2017_A2-Broken_Authentication" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A9:Broken%20Authentication%20-green.svg" alt=""/></a>

**TL;DR：** 一种简单而强大的技巧是使用以下两个指标限制认证尝试次数：

1. 第一项是同一用户唯一 ID/用户名与同一 IP 地址的连续失败尝试次数。
2. 第二项是同一 IP 地址在较长一段时间内的失败尝试次数。例如，如果某个 IP 地址在一天内失败尝试达到 100 次，则将其封禁。

**否则：** 攻击者可以发起无限次的自动化密码尝试，从而获取应用上特权账户的访问权限

🔗 [**阅读更多：登录速率限制**](./sections/security/login-rate-limit.md)

<br/><br/>

<a id="-613-run-nodejs-as-non-root-user"></a>
## ![✔] 6.13. 以非 root 用户身份运行 Node.js

<a href="https://www.owasp.org/index.php/Top_10-2017_A5-Broken_Access_Control" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A5:Broken%20Access%20Access%20Control-green.svg" alt=""/></a>

**TL;DR：** 有一种常见情况是 Node.js 以拥有无限权限的 root 用户身份运行。例如，这是 Docker 容器中的默认行为。建议创建一个非 root 用户，要么将其直接构建进 Docker 镜像中（见下文示例），要么使用 "-u username" 参数启动容器，以该用户的身份运行进程

**否则：** 一旦攻击者设法在服务器上运行脚本，就会获得对本机的无限控制权（例如修改 iptables 并将流量重定向到自己的服务器）

🔗 [**阅读更多：以非 root 用户身份运行 Node.js**](./sections/security/non-root-user.md)

<br/><br/>

<a id="-614-limit-payload-size-using-a-reverse-proxy-or-a-middleware"></a>
## ![✔] 6.14. 使用反向代理或中间件限制请求体大小

<a href="https://www.owasp.org/index.php/Top_10-2017_A8-Insecure_Deserialization" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A8:Insecured%20Deserialization%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20DDOS%20-green.svg" alt=""/></a>

**TL;DR：** 请求体（payload）越大，单线程处理起来就越吃力。攻击者正好可以利用这一点，不需要发送海量请求就能把服务器拖垮（DoS/DDoS 攻击）。应对方式是在边缘层（如防火墙、ELB）限制传入请求的请求体大小，或者配置 [express body parser](https://github.com/expressjs/body-parser)，使其只接受较小的请求体。

**否则：** 你的应用将被迫处理大体积请求，无法顾及其他重要任务，从而引发性能问题，并容易受到 DoS 攻击。

🔗 [**延伸阅读：限制请求体大小**](./sections/security/requestpayloadsizelimit.md)

<br/><br/>

<a id="-615-avoid-javascript-eval-statements"></a>
## ![✔] 6.15. 避免使用 JavaScript eval 语句

<a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A7:XSS%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A4-XML_External_Entities_(XXE)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A4:External%20Entities%20-green.svg" alt=""/></a>

**TL;DR：** `eval` 非常危险，因为它允许在运行时执行自定义 JavaScript 代码。这不仅是性能问题，更是一个严峻的安全隐患——恶意 JavaScript 代码可能通过用户输入流入其中。另一个应当避免的语言特性是 `new Function` 构造函数。此外，也绝不要向 `setTimeout` 和 `setInterval` 传入动态拼接的 JavaScript 代码。

**否则：** 恶意 JavaScript 代码可能会混入传给 `eval` 或其他运行时求值函数的文本中，从而获取页面上完整的 JavaScript 权限。此类漏洞通常会演变为 XSS 攻击。

🔗 [**延伸阅读：避免使用 JavaScript eval 语句**](./sections/security/avoideval.md)

<br/><br/>

<a id="-616-prevent-evil-regex-from-overloading-your-single-thread-execution"></a>
## ![✔] 6.16. 防止恶意正则表达式（Evil RegEx）使单线程执行过载

<a href="https://www.owasp.org/index.php/Denial_of_Service" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20DDOS%20-green.svg" alt=""/></a>

**TL;DR：** 正则表达式虽然方便，但对整个 JavaScript 应用——尤其是 Node.js 平台——构成实实在在的威胁。用户输入的一段待匹配文本，可能需要消耗惊人的 CPU 周期才能完成匹配。低效的正则处理甚至可能导致一个仅校验 10 个单词的请求就将整个 Event Loop 阻塞长达 6 秒，并让 CPU 飙升甚至直接过载 🔥。因此，建议优先使用 [validator.js](https://github.com/chriso/validator.js) 等第三方校验库来替代手写正则，或者使用 [safe-regex](https://github.com/substack/safe-regex) 检测存在漏洞的正则模式。

**否则：** 编写不当的正则表达式很容易遭受正则表达式拒绝服务攻击（ReDoS），从而彻底阻塞 Event Loop。例如，知名的 `moment` 包就曾在 2017 年 11 月被发现存在恶意 RegEx 相关漏洞。

🔗 [**延伸阅读：防范恶意正则表达式**](./sections/security/regex.md)

<br/><br/>

<a id="-617-avoid-module-loading-using-a-variable"></a>
## ![✔] 6.17. 避免使用变量动态加载模块

<a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A7:XSS%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A4-XML_External_Entities_(XXE)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A4:External%20Entities%20-green.svg" alt=""/></a>

**TL;DR：** 避免通过参数传入的路径来 `require`/`import` 其他文件，因为该路径可能来源于用户输入。这条原则同样适用于通过源自用户输入的动态变量来访问文件（例如 `fs.readFile()`）或其他敏感资源。[eslint-plugin-security](https://www.npmjs.com/package/eslint-plugin-security) 检查工具能够及时捕获此类模式并提前发出警告。

**否则：** 恶意用户输入可能会流向用于加载文件的参数，进而导致应用加载被篡改的文件（例如事先上传到文件系统中的恶意文件）或读取服务器上已有的系统文件。

🔗 [**延伸阅读：安全加载模块**](./sections/security/safemoduleloading.md)

<br/><br/>

<a id="-618-run-unsafe-code-in-a-sandbox"></a>
## ![✔] 6.18. 在沙箱中运行不安全的代码

<a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A7:XSS%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A4-XML_External_Entities_(XXE)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A4:External%20Entities%20-green.svg" alt=""/></a>

**TL;DR：** 当需要在运行时执行外部提供的代码（例如插件）时，请务必使用某种“沙箱”执行环境，将主代码与插件隔离开来并加以保护。这可以通过独立进程（如 `cluster.fork()`）、Serverless 环境或专门提供沙箱能力的 npm 包来实现。

**否则：** 恶意插件可以通过死循环、内存过载以及访问敏感的进程环境变量等无数种方式发起攻击。

🔗 [**延伸阅读：在沙箱中运行不安全的代码**](./sections/security/sandbox.md)

<br/><br/>

<a id="-619-take-extra-care-when-working-with-child-processes"></a>
## ![✔] 6.19. 操作子进程时务必格外谨慎

<a href="https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A7:XSS%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a> <a href="https://www.owasp.org/index.php/Top_10-2017_A4-XML_External_Entities_(XXE)" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A4:External%20Entities%20-green.svg" alt=""/></a>

**TL;DR：** 尽量避免使用子进程；如果确实必须使用，务必对输入进行校验和消毒（sanitize），以防范 Shell 注入攻击。优先使用 `child_process.execFile`，它在设计上只会携带一组参数执行单个命令，不会进行 Shell 参数展开。

**否则：** 毫无防备地使用子进程，可能会因未经过滤的恶意用户输入传入系统命令而导致远程命令执行或 Shell 注入攻击。

🔗 [**延伸阅读：谨慎使用子进程**](./sections/security/childprocesses.md)

<br/><br/>

<a id="-620-hide-error-details-from-clients"></a>
## ![✔] 6.20. 向客户端隐藏错误详情

<a href="https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A6:Security%20Misconfiguration%20-green.svg" alt=""/></a>

**TL;DR：** Express 内置的错误处理器默认会隐藏错误详情。不过，你很可能会使用自定义 `Error` 对象来实现自己的错误处理逻辑（这也是许多人推崇的最佳实践）。如果这样做，请确保不要把整个 `Error` 对象直接返回给客户端，因为其中可能包含敏感的应用内部信息。

**否则：** 堆栈跟踪（stack trace）中包含的信息可能会泄露服务器文件路径、使用的第三方模块以及其他应用内部工作流程等敏感细节，从而被攻击者利用。

🔗 [**延伸阅读：向客户端隐藏错误详情**](./sections/security/hideerrors.md)

<br/><br/>

<a id="-621-configure-2fa-for-npm-or-yarn"></a>
## ![✔] 6.21. 为 npm 或 Yarn 配置双因素认证（2FA）

<a href="https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A6:Security%20Misconfiguration%20-green.svg" alt=""/></a>

**TL;DR：** 开发链路中的每一个环节都应受到 MFA（多因素认证）的保护。如果攻击者设法获取了某位开发者的密码，npm/Yarn 就会成为他们极佳的突破口。利用开发者的凭证，攻击者可以向被众多项目和服务广泛安装的库中注入恶意代码；如果该库公开发布在网络上，影响范围甚至会波及整个互联网。在 npm 中启用双因素认证（2FA），几乎能彻底杜绝攻击者篡改你的包代码的机会。

**否则：** [你听说过那位密码被盗的 eslint 开发者吗？](https://medium.com/@oprearocks/eslint-backdoor-what-it-is-and-how-to-fix-the-issue-221f58f1a8c8)

<br/><br/>

<a id="-622-modify-session-middleware-settings"></a>
## ![✔] 6.22. 修改 Session 中间件默认设置

<a href="https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A6:Security%20Misconfiguration%20-green.svg" alt=""/></a>

**TL;DR：** 每种 Web 框架和技术栈都有其已知的弱点——告诉攻击者我们在用什么 Web 框架，无异于给他们帮了大忙。使用 Session 中间件的默认设置，就像暴露 `X-Powered-By` 响应头一样，会让你的应用面临针对特定模块和框架的劫持攻击。请尽量隐藏任何能够识别并暴露技术栈（例如 Node.js、Express）的信息。

**否则：** Cookie 可能会通过不安全的连接传输，攻击者也可能通过 Session 标识推断出 Web 应用底层使用的框架，进而利用特定模块的已知漏洞。

🔗 [**延伸阅读：Cookie 与 Session 安全**](./sections/security/sessions.md)

<br/><br/>

<a id="-623-avoid-dos-attacks-by-explicitly-setting-when-a-process-should-crash"></a>
## ![✔] 6.23. 明确设定进程何时应当崩溃，以防范 DoS 攻击

<a href="https://www.owasp.org/index.php/Denial_of_Service" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20DDOS%20-green.svg" alt=""/></a>

**TL;DR：** 当错误未被处理时，Node 进程就会崩溃。许多最佳实践甚至建议，即便捕获并处理了错误，也应当主动退出进程。例如在 Express 中，除非你用 `catch` 子句包裹路由，否则任何异步错误都会导致进程崩溃。这就为攻击者留下了可乘之机：一旦他们摸清什么输入会让进程崩溃，就可以反复发送同样的请求。这个问题没有立竿见影的特效药，但有几种手段可以缓解：每当进程因未处理错误而崩溃时发出最高级别告警；校验输入，避免因无效用户输入导致进程崩溃；为所有路由包裹错误捕获逻辑，并考虑当错误源自单个请求内部时（而非全局性异常）不要直接让整个进程崩溃。

**否则：** 不妨合理推测一下：在众多 Node.js 应用中，如果我们尝试对所有 POST 请求发送空的 JSON 请求体，很可能会有相当一部分应用直接崩溃。到那时，攻击者只需不断重发同一个请求，就能轻而易举地让应用瘫痪。

<br/><br/>

<a id="-624-prevent-unsafe-redirects"></a>
## ![✔] 6.24. 防范不安全的重定向

<a href="https://www.owasp.org/index.php/Top_10-2017_A1-Injection" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A1:Injection%20-green.svg" alt=""/></a>

**TL;DR：** 未对用户输入进行校验的重定向，可能被攻击者用来发起钓鱼诈骗、窃取用户凭证以及实施其他恶意行为。

**否则：** 一旦攻击者发现你没有校验外部传入的用户输入，他们就可以在论坛、社交媒体和其他公开场所发布精心构造的链接，诱骗用户点击。

🔗 [**延伸阅读：防范不安全的重定向**](./sections/security/saferedirects.md)

<br/><br/>

<a id="-625-avoid-publishing-secrets-to-the-npm-registry"></a>
## ![✔] 6.25. 避免将密钥发布到 npm 仓库

<a href="https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20OWASP%20Threats%20-%20A6:Security%20Misconfiguration%20-green.svg" alt=""/></a>

**TL;DR：** 务必采取预防措施，避免意外将密钥发布到公共 npm 仓库。可以通过 `.npmignore` 文件忽略指定的文件或目录，或者在 `package.json` 中使用 `files` 数组作为发布白名单。

**否则：** 项目的 API 密钥、密码或其他机密信息将暴露在外，任何看到它们的人都可以加以滥用，进而造成经济损失、身份冒充等其他风险。

🔗 [**延伸阅读：避免发布密钥**](./sections/security/avoid_publishing_secrets.md)

<br/><br/>

<a id="-626-inspect-for-outdated-packages"></a>
## ![✔] 6.26 检查过时的依赖包

**TL;DR：** 使用你趁手的工具（例如 `npm outdated` 或 [npm-check-updates](https://www.npmjs.com/package/npm-check-updates)）来检测已安装的过时依赖包，并将这项检查接入 CI 流水线，甚至在严重情况下直接让构建失败。例如，当某个已安装依赖包落后 5 个补丁提交（如本地版本为 1.3.1 而仓库最新版本为 1.3.8），或者已被作者标记为弃用（deprecated）时，就视为严重情况——直接中止构建并阻止部署该版本。

**否则：** 你的生产环境将会运行那些已被作者明确标记为存在风险的依赖包。

<br/><br/>

<a id="-627-import-built-in-modules-using-the-node-protocol"></a>
## ![✔] 6.27. 使用 'node:' 协议导入内置模块

### `🌟 #new`

<a href="https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/" target="_blank"><img src="https://img.shields.io/badge/%E2%9C%94%20A06:2021 – Vulnerable and Outdated Components-green.svg" alt=""/></a>

**TL;DR：** 使用 `'node:'` 协议语法来 `import` 或 `require` Node.js 内置模块：

```javascript
import { functionName } from "node:module"; // 注意 'node:' 前缀
```

例如：

```javascript
import { createServer } from "node:http";
```

这种写法可以确保不会与全局 npm 包产生歧义，并让阅读代码的人一眼看出这里引用的是值得信赖的官方内置模块。你可以通过 ESLint 规则 ['prefer-node-protocol'](https://github.com/sindresorhus/eslint-plugin-unicorn/blob/main/docs/rules/prefer-node-protocol.md) 来强制执行这一规范。

**否则：** 不带 `'node:'` 前缀的导入语法会给[拼写劫持攻击（typosquatting）](https://en.wikipedia.org/wiki/Typosquatting)敞开大门——开发者一旦不小心拼错模块名（例如把 `'events'` 错写成 `'event'`），就可能引入专为诱骗用户安装而构造的恶意包。

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="7-draft-performance-best-practices"></a>
# `7. 草案：性能最佳实践`

## 我们的贡献者正在完善本章节。[想加入吗？](https://github.com/goldbergyoni/nodebestpractices/issues/256)

<br/><br/>

<a id="-71-dont-block-the-event-loop"></a>
## ![✔] 7.1. 不要阻塞 Event Loop

**TL;DR：** 避免执行 CPU 密集型任务，因为它们会阻塞以单线程为主的 Event Loop；请根据具体场景，将这类任务卸载到专用线程、进程，甚至是其他技术栈中。

**否则：** Event Loop 一旦被阻塞，Node.js 将无法处理其他请求，从而导致并发用户遇到延迟。**3000 名用户都在等待响应，内容明明已经准备就绪，却因为一个请求阻塞了服务器，导致所有结果都无法返回。**

🔗 [**延伸阅读：不要阻塞 Event Loop**](./sections/performance/block-loop.md)

<br /><br /><br />

<a id="-72-prefer-native-js-methods-over-user-land-utils-like-lodash"></a>
## ![✔] 7.2. 优先使用原生 JS 方法，而非 Lodash 等用户态工具库

**TL;DR：** 相比原生方法，使用 `lodash` 和 `underscore` 这类工具库往往代价更高，不仅会引入不必要的依赖，性能也更慢。
请记住，随着新版 V8 引擎以及新 ES 标准的推出，原生方法得到了大幅优化，如今的性能比工具库高出约 50%。

**否则：** 你将不得不维护性能更差的项目，而实际上你原本只需使用**现成**的原生能力，或者多写几行代码，就能省去引入更多文件与依赖的麻烦。

🔗 [**延伸阅读：优先使用原生方法而非用户态工具库**](./sections/performance/nativeoverutil.md)

<br/><br/><br/>

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

<a id="8-docker-best-practices"></a>
# `8. Docker 最佳实践`

🏅 非常感谢 [Bret Fisher](https://github.com/BretFisher)，以下许多最佳实践都源自他的经验分享

<br/><br/>

<a id="-81-use-multi-stage-builds-for-leaner-and-more-secure-docker-images"></a>
## ![✔] 8.1 使用多阶段构建，打造更精简、更安全的 Docker 镜像

**TL;DR：** 使用多阶段构建，仅复制运行所需的生产环境产物。许多构建期依赖和文件在应用运行时并不需要。借助多阶段构建，这些资源只在构建阶段使用，而最终的运行时环境只保留必需内容。多阶段构建是消除镜像臃肿与安全隐患的简便方法。

**否则：** 体积更大的镜像会拉长构建和分发耗时，仅在构建阶段使用的工具可能包含安全漏洞，仅用于构建阶段的密钥也有可能遭到泄露。

### 多阶段构建 Dockerfile 示例

```dockerfile
FROM node:14.4.0 AS build

COPY . .
RUN npm ci && npm run build


FROM node:slim-14.4.0

USER node
EXPOSE 8080

COPY --from=build /home/node/app/dist /home/node/app/package.json /home/node/app/package-lock.json ./
RUN npm ci --production

CMD [ "node", "dist/app.js" ]
```

🔗 [**延伸阅读：使用多阶段构建**](./sections/docker/multi_stage_builds.md)

<br /><br /><br />

<a id="-82-bootstrap-using-node-command-avoid-npm-start"></a>
## ![✔] 8.2. 使用 `node` 命令启动，避免使用 `npm start`

**TL;DR：** 使用 `CMD ['node','server.js']` 来启动应用，避免使用不会向代码透传操作系统信号的 npm 脚本。这样可以避免子进程管理、信号处理、优雅停机（graceful shutdown）以及产生僵尸进程等问题。

更新：[从 npm 7 开始，npm 官方表示](https://docs.npmjs.com/cli/v7/using-npm/changelog#706-2020-10-27)已支持透传信号。我们会持续关注并据此更新内容。

**否则：** 如果信号无法传递，你的代码就永远收不到停机通知，从而失去正常收尾的机会，很可能导致正在处理的请求和/或数据丢失。

[**延伸阅读：使用 node 命令启动容器，避免使用 npm start**](./sections/docker/bootstrap-using-node.md)

<br /><br /><br />

<a id="-83-let-the-docker-runtime-handle-replication-and-uptime"></a>
## ![✔] 8.3. 让 Docker 运行时接管副本扩展与可用性保障

**TL;DR：** 使用 Docker 运行时编排器（例如 Kubernetes）时，直接启动 Node.js 进程即可，不要在中间再套一层进程管理器或自定义的进程复制代码（例如 PM2、Cluster 模块）。运行时平台拥有最充分的数据与全局视野来做调度决策——它最清楚需要多少个进程、如何分布它们，以及发生崩溃时该如何处置。

**否则：** 因资源不足而持续崩溃的容器会被进程管理器无限重启；如果让 Kubernetes 感知到这一情况，它就能把容器重新调度到资源更充裕的节点实例上。

🔗 [**延伸阅读：让 Docker 编排器负责重启与复制进程**](./sections/docker/restart-and-replicate-processes.md)

<br/><br /><br />

<a id="-84-use-dockerignore-to-prevent-leaking-secrets"></a>
## ![✔] 8.4. 使用 .dockerignore 防止密钥泄露

**TL;DR：** 添加 `.dockerignore` 文件，过滤掉常见的敏感配置文件和开发产物。这样既能防止密钥泄露到镜像中，还能顺带大幅缩短构建时间。此外，请避免递归复制所有文件，而应明确指定需要复制到 Docker 中的内容。

**否则：** `.env`、`.aws`、`.npmrc` 等常见的个人敏感文件，将会暴露给所有有权访问该镜像（例如 Docker 镜像仓库）的人。

🔗 [**延伸阅读：使用 .dockerignore**](./sections/docker/docker-ignore.md)

<br /><br /><br />

<a id="-85-clean-up-dependencies-before-production"></a>
## ![✔] 8.5. 在进入生产环境前清理开发依赖

**TL;DR：** 虽然构建和测试生命周期中往往需要用到开发依赖（Dev-Dependencies），但最终交付到生产环境的镜像应当足够精简，不含任何开发依赖。这样能确保镜像中只包含必要的代码，并将潜在的攻击面（attack surface）降至最低。在使用多阶段构建（参见对应条目）时，可以先安装全部依赖，最后再运行 `npm ci --production`。

**否则：** 许多臭名昭著的 npm 安全事件正是发生在开发依赖包中（例如 [eslint-scope](https://eslint.org/blog/2018/07/postmortem-for-malicious-package-publishes)）。

🔗 延伸阅读：[移除开发依赖](./sections/docker/install-for-production.md)

<br /><br /><br />

<a id="-86-shutdown-smartly-and-gracefully"></a>
## ![✔] 8.6. 智能且优雅地停机

**TL;DR：** 监听并处理进程的 SIGTERM 事件，清理所有现存连接与资源，同时确保正在处理的请求能够正常完成响应。在容器化的 Docker 运行时中，容器关闭并不是罕见事件，而是日常运维中频繁发生的常规操作。要实现优雅停机，需要编写周全的编排代码来协调多个动态环节：负载均衡器、keep-alive 长连接、HTTP 服务器以及其他资源。

**否则：** 进程直接粗暴终止，意味着成千上万的用户请求得不到响应，只能失望而归。

🔗 [**延伸阅读：优雅停机**](./sections/docker/graceful-shutdown.md)

<br /><br /><br />

<a id="-87-set-memory-limits-using-both-docker-and-v8"></a>
## ![✔] 8.7. 同时通过 Docker 与 V8 设置内存限制

**TL;DR：** 务必同时通过 Docker 和 JavaScript 运行时参数来配置内存限制。Docker 的限制用于做出合理的容器调度决策，而 V8 的 `max-old-space` 参数则用于按时触发 GC 并避免内存利用率不足。实践上，可将 V8 的老生代内存上限设置为略低于容器的内存限制。

**否则：** 没有 Docker 内存定义，平台就无法做出合理的扩缩容决策，也难以防止个别容器耗尽其他同宿主机服务的资源；而不同时设置 V8 的限制，应用又会无法充分利用容器资源——在没有显式配置的情况下，进程往往只用到宿主机约 50%–60% 的资源就会崩溃。

🔗 [**延伸阅读：仅通过 Docker 设置内存限制**](./sections/docker/memory-limit.md)

<br /><br /><br />

<a id="-88-plan-for-efficient-caching"></a>
## ![✔] 8.8. 规划高效的缓存策略

**TL;DR：** 如果配置得当，基于缓存重新构建整个 Docker 镜像几乎可以瞬间完成。应把改动频率最低的指令放在 Dockerfile 顶部，而将频繁变动的指令（例如应用代码）放在底部。

**否则：** 即使只做微小的改动，Docker 构建也会变得非常耗时，并消耗大量资源。

🔗 [**延伸阅读：利用缓存缩短构建时间**](./sections/docker/use-cache-for-shorter-build-time.md)

<br /><br /><br />

<a id="-89-use-explicit-image-reference-avoid-latest-tag"></a>
## ![✔] 8.9. 使用明确的镜像引用，避免使用 `latest` 标签

**TL;DR：** 请显式指定镜像摘要（digest）或带版本号的标签，切勿引用 `latest`。开发者常误以为指定 `latest` 标签就能拉取到镜像仓库中最新的镜像，但事实并非如此。使用镜像摘要能够确保服务的每一个实例都运行着完全一致的代码。

此外，引用镜像标签意味着基础镜像随时可能发生变化，因此无法依靠标签来实现确定性的安装。如果需要保证构建结果的确定性，应使用 SHA256 摘要来精确引用某个镜像。

**否则：** 带有破坏性变更的新版基础镜像可能会被直接部署到生产环境，从而导致应用出现意外行为。

🔗 [**延伸阅读：理解镜像标签并谨慎使用 "latest" 标签**](./sections/docker/image-tags.md)

<br /><br /><br />

<a id="-810-prefer-smaller-docker-base-images"></a>
## ![✔] 8.10. 优先选择体积更小的 Docker 基础镜像

**TL;DR：** 体积庞大的镜像会增加漏洞暴露面并消耗更多资源。采用更精简的 Docker 镜像（例如 Slim 和 Alpine Linux 变体）可以有效缓解这一问题。

**否则：** 镜像的构建、推送和拉取都会耗时更长，恶意攻击者还可能利用镜像中潜藏的未知攻击向量，同时也会浪费更多计算和存储资源。

🔗 [**延伸阅读：优先使用更小的镜像**](./sections/docker/smaller_base_images.md)

<br /><br /><br />

<a id="-811-clean-out-build-time-secrets-avoid-secrets-in-args"></a>
## ![✔] 8.11. 清理构建期密钥，避免在构建参数（args）中传入密钥

### `🌟 #new`

**TL;DR：** 避免密钥从 Docker 构建环境中泄露。Docker 镜像通常会在 CI 和镜像仓库等多个环境中流转，而这些环境的隔离和清理程度往往不如生产环境严格。一个典型反例是将 npm token 作为构建参数传入 Dockerfile：该 token 在构建完成后仍会长期残留在镜像中，使攻击者能够无限期访问私有 npm 仓库。要规避这一风险，可以通过多阶段构建先复制 `.npmrc` 等密钥文件再将其清除（注意：构建历史记录也必须一并清理），或者使用 Docker BuildKit 的 secret 特性，做到零痕迹构建。

**否则：** 任何有权访问 CI 和 Docker 镜像仓库的人，都会顺带拿到公司宝贵的机密凭据。

🔗 [**延伸阅读：清理构建期密钥**](./sections/docker/avoid-build-time-secrets.md)

<br /><br /><br />

<a id="-812-scan-images-for-multi-layers-of-vulnerabilities"></a>
## ![✔] 8.12. 对镜像进行多层漏洞扫描

**TL;DR：** 除了检查代码依赖中的漏洞之外，还应对交付到生产环境的最终镜像进行整体扫描。Docker 镜像扫描器不仅会检查代码依赖，还会覆盖操作系统二进制文件。这种端到端（E2E）的安全扫描覆盖面更广，可以验证在构建过程中没有被恶意植入危险内容。因此，建议将其作为部署前的最后一步。目前已有不少免费和商业扫描工具，它们大多也提供了 CI/CD 插件。

**否则：** 即使你的应用代码本身完全没有漏洞，依然可能因为底层常用的操作系统级二进制组件（如 OpenSSL、TarBall）存在已知漏洞而遭到入侵。

🔗 [**延伸阅读：在上线前扫描整个镜像**](./sections/docker/scan-images.md)

<br /><br /><br />

<a id="-813-clean-node_module-cache"></a>
## ![✔] 8.13 清理 NODE_MODULE 缓存

**TL;DR：** 在容器中安装完依赖后，请清理本地缓存。由于 Docker 镜像是不可变的，之后不会再发生增量安装，因此没必要为了加速“未来安装”而把依赖缓存多保留一份。仅需一行命令，就能省下数十 MB 的空间（通常可缩减镜像体积的 10%–50%）。

**否则：** 交付到生产环境的镜像会因为这些永远用不上的缓存文件而多出 30% 的体积。

🔗 [**延伸阅读：清理 NODE_MODULE 缓存**](./sections/docker/clean-cache.md)

<br /><br /><br />

<a id="-814-generic-docker-practices"></a>
## ![✔] 8.14. 通用 Docker 实践

**TL;DR：** 这里汇总了一些并非专门针对 Node.js 的 Docker 建议——在这方面，Node.js 的实现方式与其他语言并无太大差异。点击下方延伸阅读即可快速浏览。

🔗 [**延伸阅读：通用 Docker 实践**](./sections/docker/generic-tips.md)

<br/><br /><br />

<a id="-815-lint-your-dockerfile"></a>
## ![✔] 8.15. 对 Dockerfile 进行静态检查（Lint）

### `🌟 #new`

**TL;DR：** 对 Dockerfile 进行静态检查（Lint）是识别其中不符合最佳实践问题的重要步骤。借助专业的 Docker Linter 检查潜在缺陷，能够轻松发现性能和安全方面的改进空间，从而省下大量排查耗时，并避免生产代码引入安全隐患。

**否则：** Dockerfile 编写者可能会一时疏忽，把 Root 留作生产环境运行用户，甚至使用了来自未知源仓库的镜像。而这些问题，原本只需一个简单的 Linter 就能轻松避免。

🔗 [**延伸阅读：对 Dockerfile 进行静态检查**](./sections/docker/lint-dockerfile.md)

<br/><br /><br />

<p align="right"><a href="#table-of-contents">⬆ 返回顶部</a></p>

# 里程碑

为了维护本指南并使其保持最新，我们在社区的协助下持续更新和完善这些准则与最佳实践。如果你想为本项目做贡献，可以关注我们的[里程碑](https://github.com/goldbergyoni/nodebestpractices/milestones)并加入工作组。

<br/><br/>

## 指导委员会

以下是指导委员会成员——他们通力合作为项目提供指导并规划未来方向。此外，每位委员会成员都负责一个在我们的 [GitHub Projects](https://github.com/goldbergyoni/nodebestpractices/projects) 中跟踪的项目。

<img align="left" width="100" height="100" src="assets/images/members/yoni.png"/>

[Yoni Goldberg](https://github.com/goldbergyoni)
<a href="https://twitter.com/goldbergyoni"><img src="assets/images/twitter.svg" width="16" height="16"></img></a>
<a href="https://goldbergyoni.com"><img src="assets/images/web.svg" width="16" height="16"></img></a>

独立 Node.js 顾问，长期为美国、欧洲和以色列的客户提供大型 Node.js 应用架构与开发咨询。上述许多最佳实践最初发表于 [goldbergyoni.com](https://goldbergyoni.com)。可通过 [@goldbergyoni](https://github.com/goldbergyoni) 或 [me@goldbergyoni.com](mailto:me@goldbergyoni.com) 联系 Yoni。

<br/>

<a id="josh-hemphill" href="https://github.com/josh-hemphill" target="_blank"><img src="assets/images/members/josh-hemphill.png" align="left" width="100" height="100" alt="Josh Hemphill" loading="lazy"/></a>

[Josh Hemphill](https://github.com/josh-hemphill)
<a href="https://twitter.com/spooklogical"><img src="assets/images/twitter.svg" width="16" height="16"></img></a>
<a href="https://www.linkedin.com/in/joshuahemphill/"><img src="assets/images/linkedin.svg" width="16" height="16"></img></a>
<a href="https://joshuahemphill.com"><img src="assets/images/web.svg" width="16" height="16"></img></a>

全栈软件工程师 / 开发者，专注于安全、DevOps/DevSecOps 与 ERP 集成。

<br/>

<a id="raz-luvaton" href="https://github.com/rluvaton" target="_blank"><img src="assets/images/members/raz-luvaton.jpg" align="left" width="100" height="100" alt="Raz Luvaton" loading="lazy"/></a>

[Raz Luvaton](https://github.com/rluvaton)
<a href="https://twitter.com/rluvaton"><img src="assets/images/twitter.svg" width="16" height="16"></img></a>
<a href="https://www.linkedin.com/in/rluvaton/"><img src="assets/images/linkedin.svg" width="16" height="16"></img></a>

全栈开发者，知道如何退出 Vim，热爱架构、虚拟化与安全技术。

<br/>

## 参与贡献

如果你一直想为开源项目做贡献，现在就是好机会！更多详情请参阅[贡献指南](.operations/CONTRIBUTING.md)。

## Contributors ✨

Thanks goes to these wonderful people who have contributed to this repository!

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/kevinrambaud"><img src="https://avatars1.githubusercontent.com/u/7501477?v=4" width="100px;" alt="Kevin Rambaud"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kevin Rambaud</b></sub></a><br /><a href="#content-kevinrambaud" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/mfine15"><img src="https://avatars1.githubusercontent.com/u/1286554?v=4" width="100px;" alt="Michael Fine"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Michael Fine</b></sub></a><br /><a href="#content-mfine15" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://squgeim.github.io"><img src="https://avatars0.githubusercontent.com/u/4996818?v=4" width="100px;" alt="Shreya Dahal"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Shreya Dahal</b></sub></a><br /><a href="#content-squgeim" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://matheusrocha89.com"><img src="https://avatars1.githubusercontent.com/u/3718366?v=4" width="100px;" alt="Matheus Cruz Rocha"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Matheus Cruz Rocha</b></sub></a><br /><a href="#content-matheusrocha89" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://bityog.github.io/Portfolio/"><img src="https://avatars2.githubusercontent.com/u/28219178?v=4" width="100px;" alt="Yog Mehta"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Yog Mehta</b></sub></a><br /><a href="#content-BitYog" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://kudapara.co.zw"><img src="https://avatars3.githubusercontent.com/u/13519184?v=4" width="100px;" alt="Kudakwashe Paradzayi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kudakwashe Paradzayi</b></sub></a><br /><a href="#content-kudapara" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.t1st3.com/"><img src="https://avatars1.githubusercontent.com/u/1469638?v=4" width="100px;" alt="t1st3"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>t1st3</b></sub></a><br /><a href="#content-t1st3" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/mulijordan1976"><img src="https://avatars0.githubusercontent.com/u/33382022?v=4" width="100px;" alt="mulijordan1976"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>mulijordan1976</b></sub></a><br /><a href="#content-mulijordan1976" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/matchai"><img src="https://avatars0.githubusercontent.com/u/4658208?v=4" width="100px;" alt="Matan Kushner"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Matan Kushner</b></sub></a><br /><a href="#content-matchai" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://fabiothiroki.github.io"><img src="https://avatars2.githubusercontent.com/u/670057?v=4" width="100px;" alt="Fabio Hiroki"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Fabio Hiroki</b></sub></a><br /><a href="#content-fabiothiroki" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://james.sumners.info/"><img src="https://avatars1.githubusercontent.com/u/321201?v=4" width="100px;" alt="James Sumners"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>James Sumners</b></sub></a><br /><a href="#content-jsumners" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/_DanGamble"><img src="https://avatars2.githubusercontent.com/u/7152041?v=4" width="100px;" alt="Dan Gamble"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Dan Gamble</b></sub></a><br /><a href="#content-dan-gamble" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/trainorpj"><img src="https://avatars3.githubusercontent.com/u/13276704?v=4" width="100px;" alt="PJ Trainor"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>PJ Trainor</b></sub></a><br /><a href="#content-trainorpj" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/reod"><img src="https://avatars0.githubusercontent.com/u/3164299?v=4" width="100px;" alt="Remek Ambroziak"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Remek Ambroziak</b></sub></a><br /><a href="#content-reod" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://ca.non.co.il"><img src="https://avatars0.githubusercontent.com/u/1829789?v=4" width="100px;" alt="Yoni Jah"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Yoni Jah</b></sub></a><br /><a href="#content-yonjah" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/hazolsky"><img src="https://avatars1.githubusercontent.com/u/1270790?v=4" width="100px;" alt="Misha Khokhlov"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Misha Khokhlov</b></sub></a><br /><a href="#content-hazolsky" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://plus.google.com/+ЕвгенийОрехов/"><img src="https://avatars3.githubusercontent.com/u/8045060?v=4" width="100px;" alt="Evgeny Orekhov"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Evgeny Orekhov</b></sub></a><br /><a href="#content-EvgenyOrekhov" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/gediminasml"><img src="https://avatars3.githubusercontent.com/u/19854105?v=4" width="100px;" alt="-"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>-</b></sub></a><br /><a href="#content-gediminasml" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://hisaac.net"><img src="https://avatars3.githubusercontent.com/u/923876?v=4" width="100px;" alt="Isaac Halvorson"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Isaac Halvorson</b></sub></a><br /><a href="#content-hisaac" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.vedrankaracic.com"><img src="https://avatars3.githubusercontent.com/u/2808092?v=4" width="100px;" alt="Vedran Karačić"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Vedran Karačić</b></sub></a><br /><a href="#content-vkaracic" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/lallenlowe"><img src="https://avatars3.githubusercontent.com/u/10761165?v=4" width="100px;" alt="lallenlowe"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>lallenlowe</b></sub></a><br /><a href="#content-lallenlowe" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/nwwells"><img src="https://avatars2.githubusercontent.com/u/1039473?v=4" width="100px;" alt="Nathan Wells"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Nathan Wells</b></sub></a><br /><a href="#content-nwwells" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/paulovitin"><img src="https://avatars0.githubusercontent.com/u/125503?v=4" width="100px;" alt="Paulo Reis"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Paulo Reis</b></sub></a><br /><a href="#content-paulovitin" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://snap.simpego.ch"><img src="https://avatars2.githubusercontent.com/u/1989646?v=4" width="100px;" alt="syzer"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>syzer</b></sub></a><br /><a href="#content-syzer" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://sancho.dev"><img src="https://avatars0.githubusercontent.com/u/3763599?v=4" width="100px;" alt="David Sancho"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>David Sancho</b></sub></a><br /><a href="#content-davesnx" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://apiforge.it"><img src="https://avatars0.githubusercontent.com/u/4929965?v=4" width="100px;" alt="Robert Manolea"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Robert Manolea</b></sub></a><br /><a href="#content-pupix" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://jumptoglide.com"><img src="https://avatars2.githubusercontent.com/u/708395?v=4" width="100px;" alt="Xavier Ho"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Xavier Ho</b></sub></a><br /><a href="#content-spaxe" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.ocular-rhythm.io"><img src="https://avatars0.githubusercontent.com/u/2738518?v=4" width="100px;" alt="Aaron"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Aaron</b></sub></a><br /><a href="#content-ocularrhythm" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://septa97.me"><img src="https://avatars2.githubusercontent.com/u/13742634?v=4" width="100px;" alt="Jan Charles Maghirang Adona"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jan Charles Maghirang Adona</b></sub></a><br /><a href="#content-septa97" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.cakeresume.com/allenfang"><img src="https://avatars2.githubusercontent.com/u/5351390?v=4" width="100px;" alt="Allen"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Allen</b></sub></a><br /><a href="#content-AllenFang" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/leonardovillela"><img src="https://avatars3.githubusercontent.com/u/8650543?v=4" width="100px;" alt="Leonardo Villela"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Leonardo Villela</b></sub></a><br /><a href="#content-leonardovillela" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://michalzalecki.com"><img src="https://avatars1.githubusercontent.com/u/3136577?v=4" width="100px;" alt="Michał Załęcki"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Michał Załęcki</b></sub></a><br /><a href="#content-MichalZalecki" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.wealthbar.com"><img src="https://avatars1.githubusercontent.com/u/156449?v=4" width="100px;" alt="Chris Nicola"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Chris Nicola</b></sub></a><br /><a href="#content-chrisnicola" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/aecorredor"><img src="https://avatars3.githubusercontent.com/u/9114987?v=4" width="100px;" alt="Alejandro Corredor"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Alejandro Corredor</b></sub></a><br /><a href="#content-aecorredor" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/cwar"><img src="https://avatars3.githubusercontent.com/u/272843?v=4" width="100px;" alt="cwar"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>cwar</b></sub></a><br /><a href="#content-cwar" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/keyfoxth"><img src="https://avatars3.githubusercontent.com/u/10647132?v=4" width="100px;" alt="Yuwei"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Yuwei</b></sub></a><br /><a href="#content-keyfoxth" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://bigcodenerd.org"><img src="https://avatars3.githubusercontent.com/u/10895594?v=4" width="100px;" alt="Utkarsh Bhatt"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Utkarsh Bhatt</b></sub></a><br /><a href="#content-utkarshbhatt12" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/duartemendes"><img src="https://avatars2.githubusercontent.com/u/12852058?v=4" width="100px;" alt="Duarte Mendes"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Duarte Mendes</b></sub></a><br /><a href="#content-duartemendes" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://jasonkim.ca"><img src="https://avatars2.githubusercontent.com/u/103456?v=4" width="100px;" alt="Jason Kim"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jason Kim</b></sub></a><br /><a href="#content-serv" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Max101"><img src="https://avatars2.githubusercontent.com/u/2124249?v=4" width="100px;" alt="Mitja O."style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Mitja O.</b></sub></a><br /><a href="#content-Max101" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://sandromiguel.com"><img src="https://avatars0.githubusercontent.com/u/6423157?v=4" width="100px;" alt="Sandro Miguel Marques"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Sandro Miguel Marques</b></sub></a><br /><a href="#content-SandroMiguel" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/GabeKuslansky"><img src="https://avatars3.githubusercontent.com/u/9855482?v=4" width="100px;" alt="Gabe"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Gabe</b></sub></a><br /><a href="#content-GabeKuslansky" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="http://ripper234.com/"><img src="https://avatars1.githubusercontent.com/u/172282?v=4" width="100px;" alt="Ron Gross"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ron Gross</b></sub></a><br /><a href="#content-ripper234" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.thecodebarbarian.com"><img src="https://avatars2.githubusercontent.com/u/1620265?v=4" width="100px;" alt="Valeri Karpov"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Valeri Karpov</b></sub></a><br /><a href="#content-vkarpov15" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://sergiobernal.com"><img src="https://avatars3.githubusercontent.com/u/20087388?v=4" width="100px;" alt="Sergio Bernal"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Sergio Bernal</b></sub></a><br /><a href="#content-imsergiobernal" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ntelkedzhiev"><img src="https://avatars2.githubusercontent.com/u/7332371?v=4" width="100px;" alt="Nikola Telkedzhiev"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Nikola Telkedzhiev</b></sub></a><br /><a href="#content-ntelkedzhiev" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/vitordagamagodoy"><img src="https://avatars0.githubusercontent.com/u/26370059?v=4" width="100px;" alt="Vitor Godoy"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Vitor Godoy</b></sub></a><br /><a href="#content-vitordagamagodoy" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.manishsaraan.com/"><img src="https://avatars2.githubusercontent.com/u/19797340?v=4" width="100px;" alt="Manish Saraan"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Manish Saraan</b></sub></a><br /><a href="#content-manishsaraan" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/uronly14me"><img src="https://avatars2.githubusercontent.com/u/5186814?v=4" width="100px;" alt="Sangbeom Han"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Sangbeom Han</b></sub></a><br /><a href="#content-uronly14me" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://blackmatch.github.io"><img src="https://avatars3.githubusercontent.com/u/12443954?v=4" width="100px;" alt="blackmatch"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>blackmatch</b></sub></a><br /><a href="#content-blackmatch" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://simmsreeve.com"><img src="https://avatars3.githubusercontent.com/u/5173131?v=4" width="100px;" alt="Joe Reeve"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Joe Reeve</b></sub></a><br /><a href="#content-ISNIT0" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/BusbyActual"><img src="https://avatars2.githubusercontent.com/u/14985016?v=4" width="100px;" alt="Ryan Busby"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ryan Busby</b></sub></a><br /><a href="#content-BusbyActual" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://jsdecorator.com"><img src="https://avatars3.githubusercontent.com/u/4482199?v=4" width="100px;" alt="Iman Mohamadi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Iman Mohamadi</b></sub></a><br /><a href="#content-ImanMh" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/HeeL"><img src="https://avatars1.githubusercontent.com/u/287769?v=4" width="100px;" alt="Sergii Paryzhskyi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Sergii Paryzhskyi</b></sub></a><br /><a href="#content-HeeL" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/kapilepatel"><img src="https://avatars3.githubusercontent.com/u/25738473?v=4" width="100px;" alt="Kapil Patel"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kapil Patel</b></sub></a><br /><a href="#content-kapilepatel" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/justjavac"><img src="https://avatars1.githubusercontent.com/u/359395?v=4" width="100px;" alt="迷渡"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>迷渡</b></sub></a><br /><a href="#content-justjavac" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/hozefaj"><img src="https://avatars1.githubusercontent.com/u/2084833?v=4" width="100px;" alt="Hozefa"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Hozefa</b></sub></a><br /><a href="#content-hozefaj" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/el-ethan"><img src="https://avatars3.githubusercontent.com/u/10249884?v=4" width="100px;" alt="Ethan"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ethan</b></sub></a><br /><a href="#content-el-ethan" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/milkdeliver"><img src="https://avatars2.githubusercontent.com/u/3108407?v=4" width="100px;" alt="Sam"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Sam</b></sub></a><br /><a href="#content-milkdeliver" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ArlindXh"><img src="https://avatars0.githubusercontent.com/u/19508764?v=4" width="100px;" alt="Arlind"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Arlind</b></sub></a><br /><a href="#content-ArlindXh" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ttous"><img src="https://avatars0.githubusercontent.com/u/19815440?v=4" width="100px;" alt="Teddy Toussaint"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Teddy Toussaint</b></sub></a><br /><a href="#content-ttous" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://ardern.io"><img src="https://avatars2.githubusercontent.com/u/2419690?v=4" width="100px;" alt="Lewis"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Lewis</b></sub></a><br /><a href="#content-LewisArdern" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://gabriellidenor.com/"><img src="https://avatars2.githubusercontent.com/u/765963?v=4" width="100px;" alt="Gabriel Lidenor "style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Gabriel Lidenor </b></sub></a><br /><a href="#content-GabrielLidenor" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/animir"><img src="https://avatars3.githubusercontent.com/u/4623196?v=4" width="100px;" alt="Roman"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Roman</b></sub></a><br /><a href="#content-animir" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Francozeira"><img src="https://avatars1.githubusercontent.com/u/47419763?v=4" width="100px;" alt="Francozeira"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Francozeira</b></sub></a><br /><a href="#content-Francozeira" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/invvard"><img src="https://avatars0.githubusercontent.com/u/7305493?v=4" width="100px;" alt="Invvard"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Invvard</b></sub></a><br /><a href="#content-Invvard" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://romulogarofalo.github.io/"><img src="https://avatars1.githubusercontent.com/u/18492592?v=4" width="100px;" alt="Rômulo Garofalo"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Rômulo Garofalo</b></sub></a><br /><a href="#content-romulogarofalo" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://thoqbk.github.io/"><img src="https://avatars0.githubusercontent.com/u/1491103?v=4" width="100px;" alt="Tho Q Luong"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Tho Q Luong</b></sub></a><br /><a href="#content-thoqbk" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Qeneke"><img src="https://avatars2.githubusercontent.com/u/20271568?v=4" width="100px;" alt="Burak Shen"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Burak Shen</b></sub></a><br /><a href="#content-Qeneke" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.happy-css.com"><img src="https://avatars0.githubusercontent.com/u/2950505?v=4" width="100px;" alt="Martin Muzatko"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Martin Muzatko</b></sub></a><br /><a href="#content-MartinMuzatko" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/autoboxer"><img src="https://avatars3.githubusercontent.com/u/2757601?v=4" width="100px;" alt="Jared Collier"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jared Collier</b></sub></a><br /><a href="#content-autoboxer" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://hiltonmeyer.com"><img src="https://avatars3.githubusercontent.com/u/4545860?v=4" width="100px;" alt="Hilton Meyer"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Hilton Meyer</b></sub></a><br /><a href="#content-bikingbadger" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://kr.vuejs.org"><img src="https://avatars0.githubusercontent.com/u/1451365?v=4" width="100px;" alt="ChangJoo Park(박창주)"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>ChangJoo Park(박창주)</b></sub></a><br /><a href="#content-ChangJoo-Park" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/MasahiroSakaguchi"><img src="https://avatars0.githubusercontent.com/u/16427431?v=4" width="100px;" alt="Masahiro Sakaguchi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Masahiro Sakaguchi</b></sub></a><br /><a href="#content-MasahiroSakaguchi" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/TheHollidayInn"><img src="https://avatars1.githubusercontent.com/u/1253400?v=4" width="100px;" alt="Keith Holliday"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Keith Holliday</b></sub></a><br /><a href="#content-TheHollidayInn" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.coreycleary.me"><img src="https://avatars3.githubusercontent.com/u/1485356?v=4" width="100px;" alt="coreyc"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>coreyc</b></sub></a><br /><a href="#content-coreyc" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://maxcubing.wordpress.com"><img src="https://avatars0.githubusercontent.com/u/8260834?v=4" width="100px;" alt="Maximilian Berkmann"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Maximilian Berkmann</b></sub></a><br /><a href="#content-Berkmann18" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/DouglasMV"><img src="https://avatars3.githubusercontent.com/u/32845487?v=4" width="100px;" alt="Douglas Mariano Valero"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Douglas Mariano Valero</b></sub></a><br /><a href="#content-DouglasMV" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/marcelosdm"><img src="https://avatars0.githubusercontent.com/u/18266600?v=4" width="100px;" alt="Marcelo Melo"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Marcelo Melo</b></sub></a><br /><a href="#content-marcelosdm" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/mperk_"><img src="https://avatars0.githubusercontent.com/u/3465794?v=4" width="100px;" alt="Mehmet Perk"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Mehmet Perk</b></sub></a><br /><a href="#content-mperk" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ryanouyang"><img src="https://avatars2.githubusercontent.com/u/360426?v=4" width="100px;" alt="ryan ouyang"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>ryan ouyang</b></sub></a><br /><a href="#content-ryanouyang" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/shabeer-mdy"><img src="https://avatars0.githubusercontent.com/u/26842535?v=4" width="100px;" alt="Shabeer"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Shabeer</b></sub></a><br /><a href="#content-shabeer-mdy" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/halfzebra"><img src="https://avatars1.githubusercontent.com/u/3983879?v=4" width="100px;" alt="Eduard Kyvenko"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Eduard Kyvenko</b></sub></a><br /><a href="#content-halfzebra" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://deyvisonrocha.com"><img src="https://avatars2.githubusercontent.com/u/686067?v=4" width="100px;" alt="Deyvison Rocha"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Deyvison Rocha</b></sub></a><br /><a href="#content-deyvisonrocha" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="http://twitter.com/georgemamer"><img src="https://avatars1.githubusercontent.com/u/20108934?v=4" width="100px;" alt="George Mamer"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>George Mamer</b></sub></a><br /><a href="#content-georgem3" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/leimonio"><img src="https://avatars0.githubusercontent.com/u/1969742?v=4" width="100px;" alt="Konstantinos Leimonis"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Konstantinos Leimonis</b></sub></a><br /><a href="#content-leimonio" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Zybax"><img src="https://avatars3.githubusercontent.com/u/22094453?v=4" width="100px;" alt="Oliver Lluberes"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Oliver Lluberes</b></sub></a><br /><a href="#translation-Zybax" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://stackoverflow.com/story/tiendq"><img src="https://avatars2.githubusercontent.com/u/815910?v=4" width="100px;" alt="Tien Do"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Tien Do</b></sub></a><br /><a href="#content-tiendq" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://singh1114.github.io/"><img src="https://avatars0.githubusercontent.com/u/11356398?v=4" width="100px;" alt="Ranvir Singh"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ranvir Singh</b></sub></a><br /><a href="#content-singh1114" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/collierrgbsitisfise"><img src="https://avatars3.githubusercontent.com/u/13496126?v=4" width="100px;" alt="Vadim Nicolaev"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Vadim Nicolaev</b></sub></a><br /><a href="#content-collierrgbsitisfise" title="Content">🖋</a> <a href="#translation-collierrgbsitisfise" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/germangamboa95"><img src="https://avatars3.githubusercontent.com/u/28633849?v=4" width="100px;" alt="German Gamboa Gonzalez"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>German Gamboa Gonzalez</b></sub></a><br /><a href="#content-germangamboa95" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/AbdelrahmanHafez"><img src="https://avatars3.githubusercontent.com/u/19984935?v=4" width="100px;" alt="Hafez"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Hafez</b></sub></a><br /><a href="#content-AbdelrahmanHafez" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://linkedin.com/in/chandiran-dmc"><img src="https://avatars3.githubusercontent.com/u/42678579?v=4" width="100px;" alt="Chandiran"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Chandiran</b></sub></a><br /><a href="#content-chandiran-dmc" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/VinayaSathyanarayana"><img src="https://avatars2.githubusercontent.com/u/16976677?v=4" width="100px;" alt="VinayaSathyanarayana"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>VinayaSathyanarayana</b></sub></a><br /><a href="#content-VinayaSathyanarayana" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.kimkern.de"><img src="https://avatars1.githubusercontent.com/u/2671139?v=4" width="100px;" alt="Kim Kern"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kim Kern</b></sub></a><br /><a href="#content-kiwikern" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://kennethfreitas.github.io/"><img src="https://avatars2.githubusercontent.com/u/55669043?v=4" width="100px;" alt="Kenneth Freitas"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kenneth Freitas</b></sub></a><br /><a href="#content-kennethfreitas" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/songe"><img src="https://avatars2.githubusercontent.com/u/1531561?v=4" width="100px;" alt="songe"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>songe</b></sub></a><br /><a href="#content-songe" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://ksed.dev"><img src="https://avatars1.githubusercontent.com/u/30693707?v=4" width="100px;" alt="Kirill Shekhovtsov"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kirill Shekhovtsov</b></sub></a><br /><a href="#content-Ksedline" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/SerzN1"><img src="https://avatars0.githubusercontent.com/u/2534649?v=4" width="100px;" alt="Serge"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Serge</b></sub></a><br /><a href="#content-SerzN1" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/keyrwinz"><img src="https://avatars3.githubusercontent.com/u/21241761?v=4" width="100px;" alt="keyrwinz"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>keyrwinz</b></sub></a><br /><a href="#content-keyrwinz" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/nDmitry"><img src="https://avatars0.githubusercontent.com/u/2134568?v=4" width="100px;" alt="Dmitry Nikitenko"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Dmitry Nikitenko</b></sub></a><br /><a href="#content-nDmitry" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://bushuai.cc"><img src="https://avatars0.githubusercontent.com/u/1875256?v=4" width="100px;" alt="bushuai"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>bushuai</b></sub></a><br /><a href="https://github.com/goldbergyoni/nodebestpractices/pulls?q=is%3Apr+reviewed-by%3Abushuai" title="Reviewed Pull Requests">👀</a> <a href="#content-bushuai" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://stackoverflow.com/users/1348195/benjamin-gruenbaum"><img src="https://avatars2.githubusercontent.com/u/1315533?v=4" width="100px;" alt="Benjamin Gruenbaum"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Benjamin Gruenbaum</b></sub></a><br /><a href="#content-benjamingr" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/byeze"><img src="https://avatars1.githubusercontent.com/u/7424138?v=4" width="100px;" alt="Ezequiel"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ezequiel</b></sub></a><br /><a href="#translation-byeze" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/juaoose"><img src="https://avatars3.githubusercontent.com/u/994594?v=4" width="100px;" alt="Juan José Rodríguez"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Juan José Rodríguez</b></sub></a><br /><a href="#translation-juaoose" title="Translation">🌍</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/OrBin"><img src="https://avatars1.githubusercontent.com/u/6897234?v=4" width="100px;" alt="Or Bin"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Or Bin</b></sub></a><br /><a href="#content-OrBin" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/andreoav07"><img src="https://avatars2.githubusercontent.com/u/508827?v=4" width="100px;" alt="Andreo Vieira"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Andreo Vieira</b></sub></a><br /><a href="#content-andreoav" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/mikicho"><img src="https://avatars1.githubusercontent.com/u/11459632?v=4" width="100px;" alt="Michael Solomon"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Michael Solomon</b></sub></a><br /><a href="#content-mikicho" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/jimmycallin"><img src="https://avatars0.githubusercontent.com/u/2225828?v=4" width="100px;" alt="Jimmy Callin"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jimmy Callin</b></sub></a><br /><a href="#content-jimmycallin" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.linkedin.com/in/siddharthofficial/"><img src="https://avatars2.githubusercontent.com/u/26025955?v=4" width="100px;" alt="Siddharth"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Siddharth</b></sub></a><br /><a href="#content-w01fS" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://ryansmith.tech/"><img src="https://avatars0.githubusercontent.com/u/1578766?v=4" width="100px;" alt="Ryan Smith"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ryan Smith</b></sub></a><br /><a href="#content-ryan3E0" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://de.linkedin.com/in/tom-boettger"><img src="https://avatars2.githubusercontent.com/u/49961674?v=4" width="100px;" alt="Tom Boettger"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Tom Boettger</b></sub></a><br /><a href="#content-bttger" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/jormaechea"><img src="https://avatars3.githubusercontent.com/u/5612500?v=4" width="100px;" alt="Joaquín Ormaechea"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Joaquín Ormaechea</b></sub></a><br /><a href="#translation-jormaechea" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/dfrzuz"><img src="https://avatars3.githubusercontent.com/u/71859096?v=4" width="100px;" alt="dfrzuz"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>dfrzuz</b></sub></a><br /><a href="#translation-dfrzuz" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/victor-homyakov"><img src="https://avatars1.githubusercontent.com/u/121449?v=4" width="100px;" alt="Victor Homyakov"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Victor Homyakov</b></sub></a><br /><a href="#content-victor-homyakov" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://joshuahemphill.com"><img src="https://avatars3.githubusercontent.com/u/46608115?v=4" width="100px;" alt="Josh"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Josh</b></sub></a><br /><a href="#content-josh-hemphill" title="Content">🖋</a> <a href="#security-josh-hemphill" title="Security">🛡️</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/alec-francis"><img src="https://avatars2.githubusercontent.com/u/32949882?v=4" width="100px;" alt="Alec Francis"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Alec Francis</b></sub></a><br /><a href="#content-alec-francis" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/arjun6610"><img src="https://avatars1.githubusercontent.com/u/61268891?v=4" width="100px;" alt="arjun6610"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>arjun6610</b></sub></a><br /><a href="#content-arjun6610" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/jan-osch"><img src="https://avatars2.githubusercontent.com/u/11651780?v=4" width="100px;" alt="Jan Osch"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jan Osch</b></sub></a><br /><a href="#content-jan-osch" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/thiagotrs"><img src="https://avatars2.githubusercontent.com/u/32005779?v=4" width="100px;" alt="Thiago Rotondo Sampaio"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Thiago Rotondo Sampaio</b></sub></a><br /><a href="#translation-thiagotrs" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Alexsey"><img src="https://avatars0.githubusercontent.com/u/6392013?v=4" width="100px;" alt="Alexsey"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Alexsey</b></sub></a><br /><a href="#content-Alexsey" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/13luismb"><img src="https://avatars1.githubusercontent.com/u/32210483?v=4" width="100px;" alt="Luis A. Acurero"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Luis A. Acurero</b></sub></a><br /><a href="#translation-13luismb" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://lromano97.github.io/"><img src="https://avatars1.githubusercontent.com/u/22394847?v=4" width="100px;" alt="Lucas Romano"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Lucas Romano</b></sub></a><br /><a href="#translation-lromano97" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/denisecase"><img src="https://avatars0.githubusercontent.com/u/13016516?v=4" width="100px;" alt="Denise Case"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Denise Case</b></sub></a><br /><a href="#content-denisecase" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://stackoverflow.com/story/elektronik"><img src="https://avatars3.githubusercontent.com/u/1078554?v=4" width="100px;" alt="Nick Ribal"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Nick Ribal</b></sub></a><br /><a href="#content-elektronik2k5" title="Content">🖋</a> <a href="https://github.com/goldbergyoni/nodebestpractices/pulls?q=is%3Apr+reviewed-by%3Aelektronik2k5" title="Reviewed Pull Requests">👀</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/0xflotus"><img src="https://avatars3.githubusercontent.com/u/26602940?v=4" width="100px;" alt="0xflotus"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>0xflotus</b></sub></a><br /><a href="#content-0xflotus" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://www.dijonkitchen.org/"><img src="https://avatars3.githubusercontent.com/u/11434205?v=4" width="100px;" alt="Jonathan Chen"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jonathan Chen</b></sub></a><br /><a href="#content-dijonkitchen" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/dilansri"><img src="https://avatars2.githubusercontent.com/u/5089728?v=4" width="100px;" alt="Dilan Srilal"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Dilan Srilal</b></sub></a><br /><a href="#content-dilansri" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://vectree.ru"><img src="https://avatars3.githubusercontent.com/u/4215285?v=4" width="100px;" alt="vladthelittleone"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>vladthelittleone</b></sub></a><br /><a href="#translation-vladthelittleone" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.nikolaso.com"><img src="https://avatars0.githubusercontent.com/u/60047271?v=4" width="100px;" alt="Nik Osvalds"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Nik Osvalds</b></sub></a><br /><a href="#content-nosvalds" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/kdaniel21"><img src="https://avatars0.githubusercontent.com/u/39854385?v=4" width="100px;" alt="Daniel Kiss"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Daniel Kiss</b></sub></a><br /><a href="https://github.com/goldbergyoni/nodebestpractices/commits?author=kdaniel21" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://twitter.com/forresst17"><img src="https://avatars2.githubusercontent.com/u/163352?v=4" width="100px;" alt="Forresst"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Forresst</b></sub></a><br /><a href="#content-forresst" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/svenheden"><img src="https://avatars1.githubusercontent.com/u/76098?v=4" width="100px;" alt="Jonathan Svenheden"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Jonathan Svenheden</b></sub></a><br /><a href="#content-svenheden" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/AustrisC"><img src="https://avatars2.githubusercontent.com/u/12381652?v=4" width="100px;" alt="AustrisC"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>AustrisC</b></sub></a><br /><a href="#content-AustrisC" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/cisco0808"><img src="https://avatars0.githubusercontent.com/u/60251188?v=4" width="100px;" alt="kyeongtae kim"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>kyeongtae kim</b></sub></a><br /><a href="#translation-cisco0808" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://keybase.io/651z9pz968v2accj"><img src="https://avatars.githubusercontent.com/u/65741741?v=4" width="100px;" alt="007"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>007</b></sub></a><br /><a href="#content-6gx7iycn53ioq2e8apk1j1ypwov4giui" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.anediaz.com"><img src="https://avatars.githubusercontent.com/u/17216937?v=4" width="100px;" alt="Ane Diaz de Tuesta"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Ane Diaz de Tuesta</b></sub></a><br /><a href="#translation-anediaz" title="Translation">🌍</a> <a href="#content-anediaz" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://yukioh.net"><img src="https://avatars.githubusercontent.com/u/23182489?v=4" width="100px;" alt="YukiOta"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>YukiOta</b></sub></a><br /><a href="#translation-YukiOta" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.yeovilhospital.co.uk/"><img src="https://avatars.githubusercontent.com/u/43814140?v=4" width="100px;" alt="Frazer Smith"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Frazer Smith</b></sub></a><br /><a href="#content-Fdawgs" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/rluvaton"><img src="https://avatars.githubusercontent.com/u/16746759?v=4" width="100px;" alt="Raz Luvaton"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Raz Luvaton</b></sub></a><br /><a href="#content-rluvaton" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/YA21"><img src="https://avatars.githubusercontent.com/u/37298463?v=4" width="100px;" alt="Yuta Azumi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Yuta Azumi</b></sub></a><br /><a href="#content-YA21" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/andrewjbarbour"><img src="https://avatars.githubusercontent.com/u/77080074?v=4" width="100px;" alt="andrewjbarbour"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>andrewjbarbour</b></sub></a><br /><a href="#content-andrewjbarbour" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://MasujimaRyohei.jp"><img src="https://avatars.githubusercontent.com/u/17163541?v=4" width="100px;" alt="mr"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>mr</b></sub></a><br /><a href="#content-MasujimaRyohei" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/kubanac95"><img src="https://avatars.githubusercontent.com/u/16191931?v=4" width="100px;" alt="Aleksandar"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Aleksandar</b></sub></a><br /><a href="#content-kubanac95" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://vincentjonathan.com"><img src="https://avatars.githubusercontent.com/u/32597776?v=4" width="100px;" alt="Owl"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Owl</b></sub></a><br /><a href="#content-SuspiciousLookingOwl" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/yedidyas"><img src="https://avatars.githubusercontent.com/u/36074789?v=4" width="100px;" alt="Yedidya Schwartz"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Yedidya Schwartz</b></sub></a><br /><a href="#content-yedidyas" title="Content">🖋</a> <a href="#example-yedidyas" title="Examples">💡</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ariel-diaz"><img src="https://avatars.githubusercontent.com/u/20423540?v=4" width="100px;" alt="ari"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>ari</b></sub></a><br /><a href="#content-ariel-diaz" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="http://www.koenigthomas.de/"><img src="https://avatars.githubusercontent.com/u/7080389?v=4" width="100px;" alt="Thomas König"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Thomas König</b></sub></a><br /><a href="#content-Vispercept" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/coocos"><img src="https://avatars.githubusercontent.com/u/1397804?v=4" width="100px;" alt="Kalle Lämsä"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kalle Lämsä</b></sub></a><br /><a href="#content-coocos" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://math.cat"><img src="https://avatars.githubusercontent.com/u/10328430?v=4" width="100px;" alt="Wyatt"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Wyatt</b></sub></a><br /><a href="#content-ZhyMC" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://libkhadir.fr"><img src="https://avatars.githubusercontent.com/u/45130488?v=4" width="100px;" alt="KHADIR Tayeb"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>KHADIR Tayeb</b></sub></a><br /><a href="#content-tkhadir" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/shankarregmi"><img src="https://avatars.githubusercontent.com/u/7703345?v=4" width="100px;" alt="Shankar Regmi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Shankar Regmi</b></sub></a><br /><a href="#content-shankarregmi" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/codebyshubham"><img src="https://avatars.githubusercontent.com/u/10389723?v=4" width="100px;" alt="Shubham"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Shubham</b></sub></a><br /><a href="#content-codebyshubham" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://lucalves.me/"><img src="https://avatars.githubusercontent.com/u/17712401?v=4" width="100px;" alt="Lucas Alves"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Lucas Alves</b></sub></a><br /><a href="#content-lucalves" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/benjaminudoh10"><img src="https://avatars.githubusercontent.com/u/9018331?v=4" width="100px;" alt="Benjamin"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Benjamin</b></sub></a><br /><a href="#content-benjaminudoh10" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.yjoer.com"><img src="https://avatars.githubusercontent.com/u/47742486?v=4" width="100px;" alt="Yeoh Joer"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Yeoh Joer</b></sub></a><br /><a href="#content-yjoer" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://blog.miigon.net"><img src="https://avatars.githubusercontent.com/u/16161991?v=4" width="100px;" alt="Miigon"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Miigon</b></sub></a><br /><a href="#content-Miigon" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://brainstorage.me/Egregor2011"><img src="https://avatars.githubusercontent.com/u/3630318?v=4" width="100px;" alt="Rostislav Bogorad"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Rostislav Bogorad</b></sub></a><br /><a href="#content-Egregor2011" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Flouse"><img src="https://avatars.githubusercontent.com/u/1297478?v=4" width="100px;" alt="Flouse"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Flouse</b></sub></a><br /><a href="#content-Flouse" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://taranttini.com"><img src="https://avatars.githubusercontent.com/u/6922125?v=4" width="100px;" alt="Tarantini Pereira"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Tarantini Pereira</b></sub></a><br /><a href="#content-taranttini" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/kzmat"><img src="https://avatars.githubusercontent.com/u/34614358?v=4" width="100px;" alt="Kazuki Matsuo"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kazuki Matsuo</b></sub></a><br /><a href="#content-kzmat" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/burkybang"><img src="https://avatars.githubusercontent.com/u/927886?v=4" width="100px;" alt="Adam Smith"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Adam Smith</b></sub></a><br /><a href="#content-burkybang" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://codekodo.tistory.com"><img src="https://avatars.githubusercontent.com/u/33795856?v=4" width="100px;" alt="Dohyeon Ko"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Dohyeon Ko</b></sub></a><br /><a href="#content-k906506" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/vlad99902"><img src="https://avatars.githubusercontent.com/u/67615003?v=4" width="100px;" alt="Vladislav Legkov"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Vladislav Legkov</b></sub></a><br /><a href="#content-vlad99902" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://kerolloz.github.io"><img src="https://avatars.githubusercontent.com/u/36763164?v=4" width="100px;" alt="Kerollos Magdy"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Kerollos Magdy</b></sub></a><br /><a href="#content-kerolloz" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.linkedin.com/in/erez-lieberman-b90b7219/"><img src="https://avatars.githubusercontent.com/u/3277260?v=4" width="100px;" alt="Erez Lieberman"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Erez Lieberman</b></sub></a><br /><a href="#content-erezLieberman" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.linkedin.com/in/breno-macedo-ernani-de-s%C3%A1-110223158/"><img src="https://avatars.githubusercontent.com/u/48841329?v=4" width="100px;" alt="Breno Macedo"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Breno Macedo</b></sub></a><br /><a href="#content-breno404" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/JFernando122"><img src="https://avatars.githubusercontent.com/u/40414805?v=4" width="100px;" alt="Fernando Flores"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Fernando Flores</b></sub></a><br /><a href="#translation-JFernando122" title="Translation">🌍</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://www.linkedin.com/in/rafaelconcept/"><img src="https://avatars.githubusercontent.com/u/43880669?v=4" width="100px;" alt="Rafael Brito"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Rafael Brito</b></sub></a><br /><a href="#translation-rafaelconcept" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://emiliano-peralta-portfolio.vercel.app/"><img src="https://avatars.githubusercontent.com/u/63617637?v=4" width="100px;" alt="Emiliano Peralta"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Emiliano Peralta</b></sub></a><br /><a href="#translation-emiperalta" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://lannex.github.io"><img src="https://avatars.githubusercontent.com/u/7369541?v=4" width="100px;" alt="Shin, SJ"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Shin, SJ</b></sub></a><br /><a href="#content-lannex" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.benjaminforster.com"><img src="https://avatars.githubusercontent.com/u/12589522?v=4" width="100px;" alt="Benjamin Forster"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Benjamin Forster</b></sub></a><br /><a href="#content-e-e-e" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/DanieleFedeli"><img src="https://avatars.githubusercontent.com/u/37077048?v=4" width="100px;" alt="Daniele Fedeli"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Daniele Fedeli</b></sub></a><br /><a href="#content-DanieleFedeli" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/djob195"><img src="https://avatars.githubusercontent.com/u/17146669?v=4" width="100px;" alt="djob195"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>djob195</b></sub></a><br /><a href="#content-djob195" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/antspk"><img src="https://avatars.githubusercontent.com/u/78955792?v=4" width="100px;" alt="antspk"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>antspk</b></sub></a><br /><a href="#content-antspk" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://jjy0821.tistory.com/"><img src="https://avatars.githubusercontent.com/u/88075341?v=4" width="100px;" alt="정진영"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>정진영</b></sub></a><br /><a href="#content-jjy821" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/kkk-cashwalk"><img src="https://avatars.githubusercontent.com/u/91455122?v=4" width="100px;" alt="kkk-cashwalk"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>kkk-cashwalk</b></sub></a><br /><a href="#content-kkk-cashwalk" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apainintheneck"><img src="https://avatars.githubusercontent.com/u/42982186?v=4" width="100px;" alt="apainintheneck"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>apainintheneck</b></sub></a><br /><a href="#content-apainintheneck" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/koyanyaroo"><img src="https://avatars.githubusercontent.com/u/9715368?v=4" width="100px;" alt="Fajar Budhi Iswanda"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Fajar Budhi Iswanda</b></sub></a><br /><a href="#content-koyanyaroo" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/jutiger"><img src="https://avatars.githubusercontent.com/u/97490806?v=4" width="100px;" alt="이주호"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>이주호</b></sub></a><br /><a href="#content-jutiger" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/MisterSingh"><img src="https://avatars.githubusercontent.com/u/44462019?v=4" width="100px;" alt="Singh"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Singh</b></sub></a><br /><a href="#content-MisterSingh" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Alex-Dumitru"><img src="https://avatars.githubusercontent.com/u/43738450?v=4" width="100px;" alt="Alex Dumitru"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Alex Dumitru</b></sub></a><br /><a href="#content-Alex-Dumitru" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/lykhatskyi"><img src="https://avatars.githubusercontent.com/u/18104686?v=4" width="100px;" alt="Anton Lykhatskyi"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Anton Lykhatskyi</b></sub></a><br /><a href="#content-lykhatskyi" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/EverythingAvailable"><img src="https://avatars.githubusercontent.com/u/81002379?v=4" width="100px;" alt="sangwonlee"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>sangwonlee</b></sub></a><br /><a href="#content-EverythingAvailable" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/euberdeveloper"><img src="https://avatars.githubusercontent.com/u/33126163?v=4" width="100px;" alt="Eugenio Berretta"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Eugenio Berretta</b></sub></a><br /><a href="#content-euberdeveloper" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/soranakk"><img src="https://avatars.githubusercontent.com/u/3930307?v=4" width="100px;" alt="soranakk"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>soranakk</b></sub></a><br /><a href="#content-soranakk" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/backend-joonyoung"><img src="https://avatars.githubusercontent.com/u/94430145?v=4" width="100px;" alt="고준영"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>고준영</b></sub></a><br /><a href="#content-backend-joonyoung" title="Content">🖋</a> <a href="https://github.com/goldbergyoni/nodebestpractices/commits?author=backend-joonyoung" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/GuilhermePortella"><img src="https://avatars.githubusercontent.com/u/59876059?v=4" width="100px;" alt="Guilherme Portella "style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Guilherme Portella </b></sub></a><br /><a href="#content-GuilhermePortella" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.youtube.com/channel/UCBxzOQd2v9wWfiMDrf_RQ7A"><img src="https://avatars.githubusercontent.com/u/18497570?v=4" width="100px;" alt="André Esser"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>André Esser</b></sub></a><br /><a href="#content-Esser50K" title="Content">🖋</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ShiChenCong"><img src="https://avatars.githubusercontent.com/u/22486446?v=4" width="100px;" alt="Scc"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Scc</b></sub></a><br /><a href="#translation-ShiChenCong" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.mauroaccornero.it"><img src="https://avatars.githubusercontent.com/u/1875822?v=4" width="100px;" alt="Mauro Accornero"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>Mauro Accornero</b></sub></a><br /><a href="#content-mauroaccornero" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/no-yan"><img src="https://avatars.githubusercontent.com/u/63000297?v=4" width="100px;" alt="no-yan"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>no-yan</b></sub></a><br /><a href="#content-no-yan" title="Content">🖋</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/hodbauer"><img src="https://avatars.githubusercontent.com/u/17808632?v=4" width="100px;" alt="hodbauer"style="max-width:100px;min-width:100px;" /><br /><sub style="white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"><b>hodbauer</b></sub></a><br /><a href="translation-hodbauer" title="Translation">🌍</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

### Steering Committee Emeriti

[Bruno Scheufler](https://github.com/BrunoScheufler)
<a href="https://brunoscheufler.com/"><img src="assets/images/web.svg" width="16" height="16"></img></a>

💻 full-stack web engineer, Node.js & GraphQL enthusiast

<br/>

<img align="left" width="100" height="100" src="assets/images/members/kyle.png"/>

[Kyle Martin](https://github.com/js-kyle)
<a href="https://twitter.com/kylemartin_93"><img src="assets/images/twitter.svg" width="16" height="16"></img></a>
<a href="https://www.linkedin.com/in/kylemartinnz"><img src="assets/images/linkedin.svg" width="16" height="16"></img></a>

Full Stack Developer & Site Reliability Engineer based in New Zealand, interested in web application security, and architecting and building Node.js applications to perform at global scale.

<br/>

<img align="left" width="100" height="100" src="assets/images/members/kevyn.png"/>

[Kevyn Bruyere](https://github.com/kevynb)
<a href="https://www.linkedin.com/in/kevynbruyere/"><img src="assets/images/linkedin.svg" width="16" height="16"></img></a>

Independent full-stack developer with a taste for Ops and automation.

<br/>

<img align="left" width="100" height="100" src="assets/images/members/sagir.png"/>

[Sagir Khan](https://github.com/sagirk)
<a href="https://twitter.com/sagir_k"><img src="assets/images/twitter.svg" width="16" height="16"></img></a>
<a href="https://linkedin.com/in/sagirk"><img src="assets/images/linkedin.svg" width="16" height="16"></img></a>
<a href="https://sagirk.com"><img src="assets/images/web.svg" width="16" height="16"></img></a>

Deep specialist in JavaScript and its ecosystem — React, Node.js, TypeScript, GraphQL, MongoDB, pretty much anything that involves JS/JSON in any layer of the system — building products using the web platform for the world’s most recognized brands. Individual Member of the Node.js Foundation.
