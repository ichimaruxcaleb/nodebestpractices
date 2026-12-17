# 在生产环境中指定端口，在测试环境中随机分配端口

<br/><br/>

### 一段话解析

编写组件测试或集成测试时，应该由测试代码在同一进程中启动 Web 服务器——这为使用 Mock、测试覆盖率等众多实用的测试特性敞开了大门。在多进程测试运行器中，会同时启动多个 Web 服务器实例；如果这些实例都尝试监听同一个端口，就会发生端口冲突。因此，仅在测试环境中让服务器随机分配端口，即可避免此类冲突。这只需传入一个[临时端口（ephemeral port）](https://en.wikipedia.org/wiki/Ephemeral_port)（即数字 `0`）即可轻松实现，操作系统会自动分配一个可用端口。

<br/><br/>

### 代码示例 – 面向可测试性启动 Web 服务器

```javascript
// api-under-test.js
const initializeWebServer = async () => {
  return new Promise((resolve, reject) => {
    // 生产环境使用固定端口，测试环境使用 0（临时端口）
    const webServerPort = process.env.PORT ? process.env.PORT : 0;
    expressApp = express();
    connection = expressApp.listen(webServerPort, () => {
      // 无需指定端口
      resolve(expressApp);
    });
  });
};

// test.js
beforeAll(async () => {
  expressApp = await initializeWebServer(); // 无需指定端口
});
```
