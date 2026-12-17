# 使用 OpenAPI 规范（原名 Swagger）或 GraphQL 为 API 错误编写文档

### 一段话简述

REST API 使用 HTTP 状态码来返回结果，因此 API 的使用者不仅必须了解 API 的数据结构（Schema），还绝对有必要了解可能出现的错误——这样调用方才能捕获错误并得体地处理它。例如，你的 API 文档可以提前说明：当客户名称已存在时（假设该 API 用于注册新用户），接口会返回 HTTP 状态码 409，这样调用方就能针对该场景呈现最佳的用户体验。OpenAPI（曾用名 Swagger）是一项用于定义 API 文档 Schema 的标准，并提供了丰富的工具生态，让你可以轻松地在线生成文档，请参见下方截图。

如果你已经在 API 端点中采用了 GraphQL，那么你的 Schema 本身就已经对错误的格式（[详见规范](https://facebook.github.io/graphql/June2018/#sec-Errors)）以及客户端工具应如何处理错误提供了严格的保证。此外，你还可以补充基于注释的文档说明。

### GraphQL 错误示例

> 本示例使用星球大战 API（[SWAPI](https://graphql.org/swapi-graphql)）。

```graphql
# 因为 id 无效而应当失败
{
  film(id: "1ZmlsbXM6MQ==") {
    title
  }
}
```

```json
{
  "errors": [
    {
      "message": "No entry in local cache for https://swapi.co/api/films/.../",
      "locations": [
        {
          "line": 2,
          "column": 3
        }
      ],
      "path": [
        "film"
      ]
    }
  ],
  "data": {
    "film": null
  }
}
```

### 博客引用：“你必须告诉调用方可能会发生哪些错误”

摘自 Joyent 博客，在关键词“Node.js logging”搜索排名第 1

 > 我们已经讨论过如何处理错误，但当你在编写一个新函数时，如何把错误传递给调用该函数的代码呢？…如果你不知道可能会发生什么错误，或者不知道它们代表什么含义，那么你的程序只能凭运气正确运行。因此，如果你在编写一个新函数，就必须告诉调用方可能会发生哪些错误以及这些错误分别意味着什么…

### 实用工具：Swagger 在线文档生成器

![Swagger API Scheme](../../assets/images/swaggerDoc.png "API error handling")
