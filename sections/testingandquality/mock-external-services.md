# 模拟外部 HTTP 服务的响应

<br/><br/>

### 一段话解析

通过拦截所有发出的 HTTP 请求并提供预设的响应，来隔离被测组件，避免实际命中协作方的 HTTP API。Nock 是完成这一任务的优秀工具，它提供了便捷的语法来定义外部服务的行为。隔离测试不仅能消除噪声和性能瓶颈，更重要的是可以模拟各种场景与响应——优秀的飞行模拟器不只是为了描绘晴空万里，而是为了安全地重现风暴与混乱。这一点在微服务架构中尤为重要，测试的焦点应始终集中在单个组件上，而不牵涉其他外部系统。虽然也可以通过测试替身（Mock）来模拟外部服务行为，但更推荐在网络层拦截而不是改动已部署的代码，以保持测试纯正的黑盒特性。隔离测试的缺点是无法及时发现协作组件的变更，也难以察觉两个服务之间的理解偏差——请务必配合少量契约测试或 E2E 测试来弥补这一点。


<br/><br/>

### 代码示例 – 使用 nock 进行简单模拟

```javascript
// 拦截内部或第三方 API 请求并返回预设响应
beforeEach(() => {
  nock("http://localhost/user/").get(`/1`).reply(200, {
    id: 1,
    name: "John",
  });
});
```

### 代码示例 – 在测试内部模拟关键场景

```javascript
// 使用一个不常见的用户 ID（7）并创建对应的拦截器
test("When the user does not exist, return http 404", async () => {
  // Arrange（准备）
  const orderToAdd = {
    userId: 7,
    productId: 2,
    mode: "draft",
  };

  nock("http://localhost/user/").get(`/7`).reply(404, {
    message: "User does not exist",
    code: "nonExisting",
  });

  // Act（执行）
  const orderAddResult = await axiosAPIClient.post("/order", orderToAdd);

  // Assert（断言）
  expect(orderAddResult.status).toBe(404);
});
```

### 代码示例 – 防止请求泄漏到真实的外部网络

```javascript
beforeAll(async () => {
  // ...
  // 确保通过阻止未知调用实现当前组件的隔离
  nock.disableNetConnect();
  // 仅放行发往被测 API 的请求
  nock.enableNetConnect("127.0.0.1");
});
```

### 代码示例 – 确保发出的请求 Schema 正确

```javascript
// 断言应用已使用正确的入参恰当地调用了邮件服务
test("When order failed, send mail to admin", async () => {
  // Arrange（准备）
  // ...
  let emailPayload;
  nock("http://mailer.com")
    .post("/send", (payload) => ((emailPayload = payload), true))
    .reply(202);
  const orderToAdd = {
    userId: 1,
    productId: 2,
    mode: "approved",
  };

  // Act（执行）
  await axiosAPIClient.post("/order", orderToAdd);

  // Assert（断言）
  expect(emailPayload).toMatchObject({
    subject: expect.any(String),
    body: expect.any(String),
    recipientAddress: expect.stringMatching(/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/),
  });
});
```
