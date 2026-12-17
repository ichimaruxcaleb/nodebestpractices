# 按照 AAA 模式组织测试

<br/><br/>

### 一段话解释
我们在测试中面临的最大挑战是精力有限——生产代码本身就已经让我们忙得不可开交了。因此，测试代码必须保持极其简单和易于理解。阅读测试用例时，不应感觉像在读命令式代码（如循环、继承），而应更像 HTML 那样具有声明式的阅读体验。为此，请遵循 AAA 约定，让读者的大脑能够毫不费力地解析测试意图。此外还有一些类似风格的模式，例如 XUnit 的“Setup（准备）、Exercise（执行）、Verify（验证）、Teardown（清理）”。AAA 指的是以下三个步骤：

第 1 个 A - Arrange（准备）：使系统进入测试目标场景的所有准备工作代码，可能包括实例化被测单元的构造函数、插入数据库记录、对对象进行 mock/stub 以及其他前置准备代码

第 2 个 A - Act（执行）：执行被测单元，通常只需 1 行代码

第 3 个 A - Assert（断言）：确认返回结果符合预期，通常只需 1 行代码


<br/><br/>

### 代码示例：使用 AAA 模式组织的测试
```javascript
describe.skip('Customer classifier', () => {
    test('When customer spent more than 500$, should be classified as premium', () => {
        // Arrange（准备）
        const customerToClassify = {spent:505, joined: new Date(), id:1}
        const DBStub = sinon.stub(dataAccess, 'getCustomer')
            .reply({id:1, classification: 'regular'});

        // Act（执行）
        const receivedClassification = customerClassifier.classifyCustomer(customerToClassify);

        // Assert（断言）
        expect(receivedClassification).toMatch('premium');
    });
});
```

<br/><br/>

### 代码示例 – 反面模式：缺乏分层、混成一团，难以理解
```javascript
test('Should be classified as premium', () => {
    const customerToClassify = {spent:505, joined: new Date(), id:1}
    const DBStub = sinon.stub(dataAccess, 'getCustomer')
        .reply({id:1, classification: 'regular'});
    const receivedClassification = customerClassifier.classifyCustomer(customerToClassify);
    expect(receivedClassification).toMatch('premium');
});
```

<br/><br/>

### “在每个测试中包含 6 个部分”

[摘自 Yoni Goldberg 的博客《30 个 Node.js 测试最佳实践》](https://medium.com/@me_37286/yoni-goldberg-javascript-nodejs-testing-best-practices-2b98924c9347)

![测试报告示例](../../assets/images/6-parts-in-test.jpg "测试报告示例")

<br/><br/>

### “让测试读者能够快速判断测试正在验证什么行为非常重要”
摘自书籍 [XUnit Patterns](http://xunitpatterns.com/Four%20Phase%20Test.html)：

> 让测试读者能够快速判断测试正在验证什么行为非常重要。当被测系统（SUT）的不同行为混在一起调用时——有的用于设置 SUT 的测试前状态（fixture），有的用于执行 SUT，还有的用于验证 SUT 的测试后状态——就会让人非常困惑。清晰地划分出这四个阶段，能让测试的意图一目了然。

<br/><br/>

### “一个实用的技巧 […] 是先写 Assert，这是一个非常好的起点。”
摘自 Bill Wake 的文章 [Arrange, Act, Assert](https://xp123.com/articles/3a-arrange-act-assert/)（该文章首次观察并命名了这一模式）：

> **从哪里开始写？**
>
> 你可能会认为先写 Arrange 是最自然的选择，因为它在代码最前面。
当我在系统性地梳理一个对象的各项行为时，我可能会先写 Act 那一行。
>
> 但我从 Jim Newkirk 那里学到一个非常有用的技巧：先写 Assert 是一个极佳的起点。当你明确知道自己想测试某个新行为时，“断言优先（Assert First）”能让你从这样一个问题出发：“假设它运行成功了，我该如何判断？”有了 Assert 之后，你就可以采用 Industrial Logic 所说的“框架优先（Frame First）”方法，并借助 IDE 来“填补空白”。

<br/><br/>

### “一旦习惯了这种模式，你就能更轻松地阅读和理解测试”
摘自书籍 [Unit Testing, Principles, Practices, and Patterns](https://freecontent.manning.com/making-better-unit-tests-part-1-the-aaa-pattern/)
> 3A 模式简单明了，为测试套件中的所有测试提供了统一的结构。这种统一结构正是它最大的优势之一：一旦习惯了这种模式，你就能更轻松地阅读和理解测试，进而降低整个测试套件的维护成本。
