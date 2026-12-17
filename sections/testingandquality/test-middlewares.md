# 隔离测试中间件（Middleware）

<br/><br/>

### 一段话解析

许多人回避测试 Middleware，认为它们在系统中占比很小，而且需要启动完整的 Express 服务器。这两个理由都不成立——Middleware 虽然代码量小，但会影响全部或绝大多数请求，而且它们本质上只是接收 `{req,res}` JavaScript 对象的纯函数，非常容易测试。测试 Middleware 函数时，只需直接调用它，并监听（例如使用 [Sinon](https://www.npmjs.com/package/sinon)）其与 `{req,res}` 对象的交互，即可确保该函数执行了正确的操作。而 [node-mock-http](https://www.npmjs.com/package/node-mocks-http) 库则更进一步，能够直接构造 `{req,res}` 对象并追踪其行为。例如，它可以断言设置在 `res` 对象上的 HTTP 状态码是否符合预期（参见下方示例）。

<br/><br/>

### 代码示例：隔离测试中间件

```javascript
// 待测的中间件
const unitUnderTest = require("./middleware");
const httpMocks = require("node-mocks-http");
// Jest 语法，相当于 Mocha 中的 describe() 和 it()
test("A request without authentication header, should return http status 403", () => {
  const request = httpMocks.createRequest({
    method: "GET",
    url: "/user/42",
    headers: {
      authentication: ""
    }
  });
  const response = httpMocks.createResponse();
  unitUnderTest(request, response);
  expect(response.statusCode).toBe(403);
});
```
