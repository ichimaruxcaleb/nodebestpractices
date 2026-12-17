# 保护用户密码安全

### 一段话解释

**务必**对用户密码进行哈希处理，而不是以明文形式存储；根据不同的使用场景，有三种常见的密码哈希方案可供选择。下面列出的所有函数都必须正确实现才能真正提供安全性（最低参数要求请参考下文，或查阅 [IETF 的推荐标准](https://tools.ietf.org/id/draft-whited-kitten-password-storage-00.html#name-kdf-recommendations) 了解各算法的参数配置）。你至少应采用推荐的最低参数；在此基础上提高参数值并结合针对你自身程序的独特配置，能够在密码哈希不幸泄露时有效降低损失。此外，在哈希之前，务必为密码添加[盐（salt）](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/)（可复现的、对特定用户和你的系统均唯一的随机数据）。

  - 对于大多数场景，可以使用广受欢迎的 [`bcrypt`](https://www.npmjs.com/package/bcrypt) 库。（最低要求：`cost:12`，密码长度必须小于 64）
  - 如果希望使用安全性略高一点的原生方案，或需要支持不限长度的密码，可以使用 [`scrypt`](https://nodejs.org/dist/latest-v14.x/docs/api/crypto.html#crypto_crypto_scrypt_password_salt_keylen_options_callback) 函数。（最低要求：`N:32768, r:8, p:1`）
  - 如果需要满足 FIPS 或政府合规要求，请使用原生 `crypto` 模块中较早提供的 [`PBKDF2`](https://nodejs.org/dist/latest-v14.x/docs/api/crypto.html#crypto_crypto_pbkdf2_password_salt_iterations_keylen_digest_callback) 函数。（最低要求：`iterations: 10000, length:{salt: 16, password: 32}`）

（注意：由于 `Math.random()` 具有可预测性，**绝对不要**将其用于任何密码或令牌的生成。详见[进阶部分](#随机性)。）

### 代码示例 - Bcrypt

```javascript
const iterations = 12;
try {
  // 异步生成安全的密码哈希
  const hash = await bcrypt.hash('myPassword', iterations);
  // 将安全哈希存储到用户记录中

  // 将输入的密码与已保存的哈希进行比对
  const match = await bcrypt.compare('somePassword', hash);
  if (match) {
   // 密码匹配
  } else {
   // 密码不匹配
  }
} catch {
  logger.error('could not hash password.')
}
```

### 代码示例 - SCrypt

```javascript
  const outSize = 64;
  const hash = crypto.scryptSync('myUnlimitedPassword','someUniqueUserValueForSalt',outSize).toString('hex');

  // 将安全哈希存储到用户记录中

  // 将输入的密码与已保存的哈希进行比对
  const match = hash === crypto.scryptSync('someUnlimitedPassword','derivedSalt',outSize).toString('hex');

  if (match) {
   // 密码匹配
  } else {
   // 密码不匹配
  }
```

### 代码示例 - PBKDF2（基于口令的密钥派生函数，Crypto Spec v2.1）

```javascript
try {
  const outSize = 64;
  const digest = 'blake2b512';
  const iterations = 12;
  const hash = crypto.pbkdf2Sync('myPassword','someUniqueUserValueForSalt', iterations * 1000, digest, outSize).toString('hex');

  // 将安全哈希存储到用户记录中

  // 将输入的密码与已保存的哈希进行比对
  const match = hash === crypto.pbkdf2Sync('somePassword','derivedSalt', iterations * 1000, digest, outSize).toString('hex');

  if (match) {
   // 密码匹配
  } else {
   // 密码不匹配
  }
} catch {
  logger.error('could not hash password.')
}
```

### 其他博主的观点

摘自 [Max McCarty](https://dzone.com/articles/nodejs-and-password-storage-with-bcrypt) 的博客：
> ……关键不只是选对哈希算法。我曾多次谈到，合适的工具还必须在密码哈希算法中包含“时间”这一必要要素，以及这对试图通过暴力破解密码的攻击者意味着什么。

摘自 [Troy Hunt - HaveIBeenPwned.com 创建者](https://www.troyhunt.com/we-didnt-encrypt-your-password-we-hashed-it-heres-what-that-means/) 的博客：
> 一遍又一遍地说密码是“加密（encrypted）”的，并不会改变事实。它们实际上是 bcrypt 哈希——这方面做得不错，但他们建议所有人都修改密码这一事实，正说明了即使是良好的哈希方案也依然存在风险。

### 进阶内容与参考资料

#### 算法选择

在存储用户密码时，需要根据优先级来权衡几种可选方案。

下面提到的所有算法/函数都必须正确实现才能真正具备安全性。各算法的参数配置请参阅 [IETF 的推荐标准](https://tools.ietf.org/id/draft-whited-kitten-password-storage-00.html#name-kdf-recommendations)。你至少应使用推荐的最低配置；而采用更高的参数值以及特定于你程序的独特组合，可以使相同密码和盐值在你的系统中生成与他人实现不同的哈希结果，从而在密码哈希不幸被窃取时降低部分风险。

第三方依赖库 [`bcrypt`](https://www.npmjs.com/package/bcrypt) 获得了最广泛的支持，在条件允许时应优先使用。使用 `bcrypt` 时，可以指定“轮数（rounds）”来生成安全哈希。该参数决定了工作因子（work factor），即数据被处理的轮次——哈希轮数越多，生成的哈希越安全（尽管会消耗更多的 CPU 时间）。引入哈希轮数可以大幅削弱暴力破解的效率，因为这会显著拖慢密码破解工具每尝试一次所需的时间。

原生 `crypto` 模块内置的 [`scrypt`](https://nodejs.org/dist/latest-v14.x/docs/api/crypto.html#crypto_crypto_scrypt_password_salt_keylen_options_callback) 函数相比 `bcrypt` 略有提升，它支持不限长度的密码，且无需引入额外依赖，但需要更多配置项，且相对较新、经历的安全审查也少于 `bcrypt`。`scrypt` 结合使用了代价因子 `cost`（增加 CPU/内存开销）、块大小 `blockSize`（增加内存开销）以及并行度 `parallelization`（增加将计算拆分为独立操作的开销），共同决定了哈希的安全性、耗时以及最擅长防御的攻击类型。

如果系统必须满足 FIPS 或其他合规性要求，则应使用原生 `crypto` 模块中较早期的 [`PBKDF2`](https://nodejs.org/dist/latest-v14.x/docs/api/crypto.html#crypto_crypto_pbkdf2_password_salt_iterations_keylen_digest_callback) 函数。`PBKDF2` 的 API 与 `bcrypt` 类似，也是通过迭代次数来定义计算强度与耗时。

`Argon2` 预计将在 2021 年内（通过集成进 OpenSSL）进入主流视野，它是[密码哈希竞赛（Password Hashing Competition）](https://password-hashing.net/)的获胜者，也是 [OWASP](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Password_Storage_Cheat_Sheet.md#modern-algorithms) 与 [IETF](https://tools.ietf.org/id/draft-whited-kitten-password-storage-00.html#name-kdf-recommendations) 的首选推荐算法。一旦它被正式合入原生 `crypto` 模块并趋于稳定，就应优先选用 `Argon2`。

#### 加盐（Salting）

无论采用哪种算法或函数，都务必包含一段对你的系统和特定用户均唯一的字符串。例如，可以使用用户名/用户 ID 与应用名称的组合，或者用户邮箱与企业邮箱的组合。不过在选择哈希算法/函数时也需要考虑这一点，因为 BCrypt 将总长度限制在 64 个字符以内，而更复杂的 SCrypt 则允许你使用任意长度的盐值和密码。

##### 为什么要加盐？

加盐会改变最终生成的哈希值，使其与同一密码在其他系统中的哈希结果完全不同。即便某个用户在多个网站使用了相同密码，且其中一个网站的密码哈希在数据泄露事件中被窃取，攻击者也无法将其与你数据库中的哈希值匹配起来。当所有系统都采用加盐哈希时，攻击者几乎不可能识别出跨站点密码复用的规律。

#### 密码长度

如果密码与盐值的总长度必须受限于上限，且你使用了足够好的盐，那么留给用户密码的长度空间就会变得更小。一种可行的变通方案（通常也是一个不错的通用做法）是对密码进行预哈希（pre-hash）。这可能会带来一定的管理维护负担，但如果你能在前端始终如一地使用单一、简单的哈希算法，就可以让预哈希在密码发送到服务端之前将其转换为固定长度的十六进制字符串。这意味着你可以在 API 层实施非常严格的校验——例如，只允许长度恰好为 256 个字符的十六进制字符串——同时依然允许用户输入任意长度和任意字符的密码。（你仍需选用足够可靠的哈希算法，避免意外产生哈希碰撞导致两个不同密码生成相同的哈希；在这一步采用更安全的哈希算法并无坏处，只是耗时稍长一些。）

浏览器端示例代码：`const hash = crypto.subtle.digest('sha-256', password)`;

#### 随机性

在可能的情况下，应将随机数的生成交给所选算法本身去处理。请注意，前文并未提供 `Math.random()` 的替代方案，这是因为你甚至应该避免自己手动调用 `crypto.random()`——“随机性”在计算机上是一种特殊的稀缺资源，滥用它可能会给你的程序乃至同一台机器上的其他程序带来问题。

#### BCrypt/SCrypt 的工作原理

BCrypt 和 SCrypt 都采用了迭代计算，其基本前提是：如果完成一次哈希需要花费你 X 单位的时间和资源，而攻击者暴力破解该哈希需要花费 X 的某个大次方级别成本，那么对哈希结果反复再哈希（套娃式迭代），就会成倍地放大攻击者破解哈希所需投入的资源量级。此外，SCrypt 还提供了块大小（block/chunk size）和并行度（parallelism）参数，旨在为那些试图假设“只需要一定量内存或 CPU 核心就能破解”的攻击者增加“计算硬度（hardness）”，尽管这些参数的实际效力在业界仍存在较大争议。

#### 参考资料

  - IETF - 密码存储建议: https://tools.ietf.org/id/draft-whited-kitten-password-storage-00.html
  - OWASP - 密码存储速查表: https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Password_Storage_Cheat_Sheet.md
  - auth0 - 什么是密码盐（Password Salt）: https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/
  - Troy Hunt - 哈希与加密的区别: https://www.troyhunt.com/we-didnt-encrypt-your-password-we-hashed-it-heres-what-that-means/
  - 密码哈希竞赛（Password Hashing Competition）: https://password-hashing.net/
  
