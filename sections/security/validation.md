# 验证传入的 JSON Schema

### 一段话解释

输入验证的核心在于非常明确地界定应用愿意接收什么样的数据载荷（payload），并在输入偏离预期时快速失败（fail fast）。这能够最大限度地缩小攻击面，使攻击者无法再尝试使用不同结构、取值和长度的载荷进行试探。在实践中，它能有效防范诸如 DDoS（当输入定义清晰时代码不容易崩溃）以及不安全反序列化（JSON 中不会出现意外内容）等攻击。虽然验证逻辑可以通过代码编写或依赖类和类型系统（TypeScript、ES6 类）来实现，但社区似乎越来越青睐基于 JSON 的 Schema，因为它们允许在不编写验证代码的情况下声明复杂规则，还能与前端共享这些预期契约。JSON-Schema 是一项新兴标准，已获得众多 npm 库和工具的支持（例如 [jsonschema](https://www.npmjs.com/package/jsonschema)、[Postman](http://blog.getpostman.com/2017/07/28/api-testing-tips-from-a-postman-professional/)），同时拥有优雅语法的 [joi](https://www.npmjs.com/package/@hapi/joi) 也非常受欢迎。通常仅靠 JSON 语法无法覆盖所有验证场景，此时自定义代码或现成的验证框架（如 [validator.js](https://github.com/chriso/validator.js/)）就能派上用场。无论选择哪种语法，都务必尽可能早地执行验证——例如，使用 Express 中间件在请求传递给路由处理函数之前就对请求体进行校验。

### 示例 - JSON-Schema 验证规则

```json
{
    "$schema": "http://json-schema.org/draft-06/schema#",
    "title": "Product",
    "description": "A product from Acme's catalog",
    "type": "object",
    "properties": {
        "name": {
            "description": "Name of the product",
            "type": "string"
        },
        "price": {
            "type": "number",
            "exclusiveMinimum": 0
        }
    },
    "required": ["id", "name", "price"]
}
```


### 示例 - 使用 JSON-Schema 验证实体

```javascript
const JSONValidator = require('jsonschema').Validator;

class Product {

  validate() {
    const v = new JSONValidator();

    return v.validate(this, schema);
  }

  static get schema() {
    // 定义 JSON-Schema，参见上文示例
  }
}

```

### 示例 - 使用验证器中间件

```javascript
// validator 是一个通用中间件，它接收需要验证的实体，
// 并在请求体载荷校验失败时负责返回 HTTP 400（Bad Request）状态码
router.post('/' , **validator(Product.validate)**, async (req, res, next) => {
    // 此处编写路由处理逻辑
});

```



### 其他博主的观点

摘自 [Gergely Nemeth](https://nemethgergely.com/blog/nodejs-security-overview) 的博客：
> 验证用户输入是保障应用安全最重要事项之一。未能正确执行输入验证，可能会使你的应用和用户暴露在多种攻击风险之下，包括命令注入、SQL 注入或存储型跨站脚本攻击（XSS）。<br/>

要验证用户输入，你可以选择的最佳库之一是 joi。Joi 是一个面向 JavaScript 对象的对象 Schema 描述语言和验证器。
