# 快速失败（Fail fast），使用专用库校验参数

### 一段话简述

我们都知道，检查参数并快速失败（Fail fast）对于避免隐藏 Bug 非常重要（参见下方的反模式代码示例）。如果还不了解，可以阅读有关显式编程（explicit programming）和防御性编程（defensive programming）的资料。但在实际开发中，我们往往因为编写校验代码太繁琐而选择回避（例如校验包含 email 和日期等字段的层级化 JSON 对象）——而 Joi 和 Validator 这类库可以把这项枯燥的任务变得轻而易举。

### 维基百科：防御性编程

防御性编程是一种旨在提升软件和源代码质量的方法，具体体现在：提升整体质量——减少软件中的 Bug 和问题数量；提高源代码的可理解性——源代码应当清晰易读，以便在代码审查中获得认可；让软件在面对非预期的输入或用户操作时，依然能够以可预测的方式运行。

### 代码示例：使用 ‘Joi’ 校验复杂的 JSON 输入

```javascript
const memberSchema = Joi.object().keys({
 password: Joi.string().regex(/^[a-zA-Z0-9]{3,30}$/),
 birthyear: Joi.number().integer().min(1900).max(2013),
 email: Joi.string().email()
});

function addNewMember(newMember) {
 // 断言校验放在最前面
 Joi.assert(newMember, memberSchema); // 如果校验失败则抛出异常
 // 其他业务逻辑
}
```



### 反模式：不做校验会引发棘手的 Bug

<details>
<summary><strong>Javascript</strong></summary>

```javascript
// 如果折扣为正数，则重定向用户去打印他的折扣券
function redirectToPrintDiscount(httpResponse, member, discount) {
    if (discount != 0) {
        httpResponse.redirect(`/discountPrintView/${member.id}`);
    }
}

redirectToPrintDiscount(httpResponse, someMember);
// 忘记传入参数 discount，为什么用户还是被重定向到了折扣页面？
```
</details>

<details>
<summary><strong>Typescript</strong></summary>

```typescript
// 如果折扣为正数，则重定向用户去打印他的折扣券
function redirectToPrintDiscount(httpResponse: Response, member: Member, discount: number) {
  if (discount != 0) {
    httpResponse.redirect(`/discountPrintView/${member.id}`);
  }
}

redirectToPrintDiscount(httpResponse, someMember, -12);
// 传入了负数参数 discount，为什么用户还是被重定向到了折扣页面？
```
</details>

### 博客引用：“你应该立即抛出这些错误”

摘自 Joyent 博客

 > 一种退化情况（degenerate case）是有人调用了一个异步函数，却没有传入回调函数。你应该立即抛出这些错误，因为此时程序已经处于损坏状态，而最佳的调试方式是在出错位置至少获取到一个堆栈跟踪（stack trace），理想情况下还能拿到一份 core 文件。为此，我们建议在函数开头对所有参数的类型进行校验。
