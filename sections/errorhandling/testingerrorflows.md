# 使用你喜欢的测试框架测试错误流程

### 一段话解释

测试“正常（happy）”路径并不比测试失败路径更重要。良好的测试代码覆盖率要求对异常路径进行充分测试，否则就无法确信异常确实得到了正确处理。所有主流单元测试框架（如 [Mocha](https://mochajs.org/) 和 [Chai](http://chaijs.com/)）都支持异常测试（见下方代码示例）。如果你觉得为每个内部函数和异常都编写测试过于繁琐，至少可以只针对 REST API 的 HTTP 错误进行测试。

### 代码示例：使用 Mocha 和 Chai 确保抛出正确的异常

<details>
<summary><strong>Javascript</strong></summary>

```javascript
describe("Facebook chat", () => {
  it("Notifies on new chat message", () => {
    const chatService = new chatService();
    chatService.participants = getDisconnectedParticipants();
    expect(chatService.sendMessage.bind({ message: "Hi" })).to.throw(ConnectionError);
  });
});
```

</details>

### 代码示例：确保 API 返回正确的 HTTP 错误状态码并正确记录日志

<details>
<summary><strong>Javascript</strong></summary>

```javascript
test("When exception is throw during request, Then logger reports the mandatory fields", async () => {
  // 准备 (Arrange)
  const orderToAdd = {
    userId: 1,
    productId: 2,
  };

  sinon
    .stub(OrderRepository.prototype, "addOrder")
    .rejects(new AppError("saving-failed", "Order could not be saved", 500));
  const loggerDouble = sinon.stub(logger, "error");

  // 执行 (Act)
  const receivedResponse = await axiosAPIClient.post("/order", orderToAdd);

  // 断言 (Assert)
  expect(receivedResponse.status).toBe(500);
  expect(loggerDouble.lastCall.firstArg).toMatchObject({
    name: "saving-failed",
    status: 500,
    stack: expect.any(String),
    message: expect.any(String),
  });
});
```

</details>

### 代码示例：确保未捕获的异常也能得到处理

<details>
<summary><strong>Javascript</strong></summary>

```javascript
test("When unhandled exception is throw, Then the logger reports correctly", async () => {
  // 准备 (Arrange)
  await api.startWebServer();
  const loggerDouble = sinon.stub(logger, "error");
  const errorToThrow = new Error("An error that wont be caught 😳");

  // 执行 (Act)
  process.emit("uncaughtException", errorToThrow);

  // 断言 (Assert)
  expect(loggerDouble.calledWith(errorToThrow));
});
```

</details>
