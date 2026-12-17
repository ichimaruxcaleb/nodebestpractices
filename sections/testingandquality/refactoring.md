# 重构

<br/><br/>

### 一段话解析

重构是迭代开发流程中的重要环节。消除重复代码、过长方法、过长参数列表等“代码坏味道”（不良编码实践），能够改善代码质量并提升可维护性。借助静态分析工具，可以帮助你发现这些代码坏味道，并围绕重构建立起规范的流程。将这些工具集成到 CI 构建中，有助于实现质量检查的自动化。如果 CI 集成了 Sonar 或 Code Climate 等工具，一旦检测到代码坏味道就会使构建失败，并告知作者如何修复问题。这类静态分析工具可以与 ESLint 等 Lint 工具形成互补：大多数 Lint 工具侧重于检查单个文件中的代码风格（例如缩进和缺失分号，尽管部分工具也能检出过长函数等代码坏味道），而静态分析工具则专注于在单文件和多文件范围内发现代码坏味道（如重复代码、复杂度分析等）。

<br/><br/>


### Martin Fowler – ThoughtWorks 首席科学家

 摘自《重构：改善既有代码的设计》（Refactoring - Improving the Design of Existing Code）：

 > 重构是一种对既有代码库进行设计改进的可控技术。

<br/><br/>

### Evan Burchard – Web 开发顾问兼作家

 摘自《JavaScript 重构》（Refactoring JavaScript: Turning Bad Code into Good Code）：

 > 无论你使用什么框架、编译为 JS 的语言还是工具库，只要底层 JavaScript 代码质量低劣，Bug 和性能隐患就永远挥之不去。

<br/><br/>

 ### 示例：使用 CodeClimate 进行复杂方法分析（商业工具）

![alt text](../../assets/images/codeanalysis-climate-complex-methods.PNG "Complex methods analysis")

### 示例：使用 CodeClimate 查看代码分析趋势与历史（商业工具）

![alt text](../../assets/images/codeanalysis-climate-history.PNG "Code analysis history")

### 示例：使用 SonarQube 查看代码分析摘要与趋势（商业工具）

![alt text](../../assets/images/codeanalysis-sonarqube-dashboard.PNG "Code analysis history")


<br/><br/>
