# 优先使用原生 JS 方法，而非 Lodash 等用户态工具库


<br/><br/>

### 一段话解释
有时，使用原生方法比引入 _lodash_ 或 _underscore_ 更好，因为这类第三方库可能会导致性能下降或占用不必要的空间。
使用原生方法可带来[整体约 50% 的性能提升](https://github.com/Berkmann18/NativeVsUtils/blob/master/analysis.xlsx)，其中涉及的方法包括 `Array.concat`、`Array.fill`、`Array.filter`、`Array.map`、`(Array|String).indexOf`、`Object.find` 等……


<!-- comp here: https://gist.github.com/Berkmann18/3a99f308d58535ab0719ac8fc3c3b8bb-->

<br/><br/>

### 示例：基准测试对比 —— Lodash 与 V8（原生）
下图展示了[多个 Lodash 方法基准测试的平均值](https://github.com/Berkmann18/NativeVsUtils/blob/master/nativeVsLodash.ods)，结果显示 Lodash 方法完成相同任务所需的平均耗时比 V8 原生方法多出 146.23%。

![meanDiag](../../assets/images/sampleMeanDiag.png)

### 代码示例 —— `_.concat`/`Array.concat` 基准测试
```javascript
const _ = require('lodash');
const __ = require('underscore');
const Suite = require('benchmark').Suite;
const opts = require('./utils'); // 参见 https://github.com/Berkmann18/NativeVsUtils/blob/master/utils.js

const concatSuite = new Suite('concat', opts);
const array = [0, 1, 2];

concatSuite.add('lodash', () => _.concat(array, 3, 4, 5))
  .add('underscore', () => __.concat(array, 3, 4, 5))
  .add('native', () => array.concat(3, 4, 5))
  .run({ 'async': true });
```

输出结果如下：

![output](../../assets/images/concat-benchmark.png)

你可以在[这里](https://github.com/Berkmann18/NativeVsUtils/blob/master/index.txt)查看更完整的基准测试列表，或者[运行这个脚本](https://github.com/Berkmann18/NativeVsUtils/blob/master/index.js)查看带有颜色高亮的相同输出。

### 博客引用：“你并不（一定）需要 Lodash/Underscore”

摘自[专注于 Lodash 和 Underscore 的相关仓库](https://github.com/you-dont-need/You-Dont-Need-Lodash-Underscore)。

 > Lodash 和 Underscore 是非常优秀的现代 JavaScript 工具库，在前端开发者中应用广泛。不过，当你的目标运行环境是现代浏览器时，你会发现得益于 ECMAScript5 [ES5] 和 ECMAScript2015 [ES6]，许多方法已经获得了原生支持。如果你希望项目引入更少的依赖，并且明确知道目标运行环境，那么你可能并不需要 Lodash/Underscore。

### 示例：通过代码检查发现非原生方法的使用
有一个 [ESLint 插件](https://www.npmjs.com/package/eslint-plugin-you-dont-need-lodash-underscore)可以检测你本不必使用工具库的地方，并通过警告给出替换建议（参见下例）。<br/>
配置方式是在你的 ESLint 配置文件中添加 `eslint-plugin-you-dont-need-lodash-underscore` 插件：
```json
{
  "extends": [
    "plugin:you-dont-need-lodash-underscore/compatible"
  ]
}
```

### 示例：使用代码检查工具检测非 V8 工具方法的使用
来看下面这个文件：
```js
const _ = require('lodash');
// ESLint 会在上一行标出提示并给出替换建议
console.log(_.map([0, 1, 2, 4, 8, 16], x => `d${x}`));
```
使用 YDNLU 插件后，ESLint 的输出如下所示。
![output](../../assets/images/ydnlu.png)

当然，上面这个例子放到实际代码库里显得不太真实，但你已经能明白它的原理了。
