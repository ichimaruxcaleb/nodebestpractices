# 使用 ORM/ODM 库或其他 DAL 包防止数据库注入漏洞

### 一句话解析

编写数据库逻辑时，你应当警惕可能被潜在攻击者利用的各类注入入口。手动拼接数据库查询语句，或者不对用户请求做数据校验，是最容易引发此类漏洞的做法。不过，只要使用合适的库来校验输入并处理数据库操作，这种情况就很容易避免。在大多数情况下，结合使用诸如 [joi](https://github.com/hapijs/joi) 或 [yup](https://github.com/jquense/yup) 等校验库，以及下面列出的 ORM/ODM，就能保证系统安全稳固。这能确保底层使用参数化查询（parameterized queries）和数据绑定（data bindings），从而对已校验的数据进行恰当的转义和处理，避免敞开不必要的攻击面。此外，许多这类库还能提供诸多实用特性，让开发更加轻松，例如无需手写复杂查询、为基于类型的语言系统提供类型支持，或将数据类型转换为目标格式。总之，**务必**对你准备存储的任何数据进行校验，并使用可靠的数据映射库为你处理这些高风险工作。

### 相关库

- [TypeORM](https://github.com/typeorm/typeorm)
- [sequelize](https://github.com/sequelize/sequelize)
- [mongoose](https://github.com/Automattic/mongoose)
- [Knex](https://github.com/tgriesser/knex)
- [Objection.js](https://github.com/Vincit/objection.js)
- [waterline](https://github.com/balderdashy/waterline)

### 示例 - NoSQL 查询注入

```javascript
// 如下查询
db.balances.find({
  active: true,
  $where: (obj) => obj.credits - obj.debits < userInput
});

// 当 userInput 等于以下字符串时
"(function(){var date = new Date(); do{curDate = new Date();}while(curDate-date<10000); return Math.max();})()"

// 将触发拒绝服务（DoS）攻击

// 另一种用户输入可能会注入其他逻辑，导致数据库泄露敏感数据
```

### 示例 - SQL 注入

```sql
SELECT username, firstname, lastname FROM users WHERE id = 'user input';

SELECT username, firstname, lastname FROM users WHERE id = 'evil'input';
```

### 延伸资源

🔗 [OWASP SQL 注入](https://www.owasp.org/index.php/SQL_Injection)

🔗 [OWASP SQL 注入防御速查表](https://github.com/OWASP/CheatSheetSeries)

🔗 [NoSQL 注入测试](https://www.owasp.org/index.php/Testing_for_NoSQL_injection)

### 其他博主的观点

摘自 [OWASP wiki](https://www.owasp.org/index.php/Testing_for_NoSQL_injection) 中关于 NoSQL 注入风险的说明：

> NoSQL 注入攻击在应用程序中的执行位置可能与传统 SQL 注入不同。SQL 注入通常在数据库引擎内部执行，而 NoSQL 变体则可能根据所使用的 NoSQL API 和数据模型，在应用层或数据库层执行。通常，NoSQL 注入攻击会在攻击字符串被解析、求值或拼接进 NoSQL API 调用的位置触发执行。
