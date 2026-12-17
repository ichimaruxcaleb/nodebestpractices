[✔]: ../../assets/images/checkbox-small-blue.png

# 常见 Node.js 安全最佳实践

通用安全指南部分包含在许多框架和行业规范中已标准化的最佳实践。例如，使用 SSL/TLS 运行应用程序就是每个环境都应遵循的通用准则和惯例，它能带来显著的安全收益。

## ![✔] 使用 SSL/TLS 加密客户端与服务器之间的连接

**TL;DR:** 在如今拥有[免费 SSL/TLS 证书](https://letsencrypt.org/)且配置简便的时代，你不再需要反复权衡启用安全服务器的利弊——因为安全性提升、现代技术支持以及用户信任等优势，远远超过了相比纯 HTTP 带来的微小性能开销。

**否则：** 当连接未加密时，攻击者可能会实施中间人攻击、窥探用户行为，甚至执行更多恶意操作。

🔗 [**延伸阅读：运行安全的 Node.js 服务器**](./secureserver.md)

<br/><br/>

## ![✔] 安全地比较密钥值与哈希值

**TL;DR:** 在比较密钥值或 HMAC 摘要等哈希值时，应使用 Node.js 自 v6.6.0 起内置提供的 [`crypto.timingSafeEqual(a, b)`](https://nodejs.org/dist/latest-v9.x/docs/api/crypto.html#crypto_crypto_timingsafeequal_a_b) 函数。该方法会比较传入的两个对象，并且即使数据不匹配也会继续完成比较。而默认的相等比较方法在遇到第一个不匹配的字符后就会直接返回，从而使攻击者可以根据操作耗时发起时序攻击（timing attack）。

**否则：** 使用默认的相等比较运算符可能会根据比较两个对象所花费的时间暴露关键信息。

<br/><br/>

## ![✔] 使用 Node.js 生成随机字符串

**TL;DR:** 为 Token 或其他安全敏感场景自行编写伪随机字符串生成函数，其随机性可能远不如你想象的那样可靠，从而使应用面临密码学攻击的风险。当需要生成安全的随机字符串时，请使用 [`crypto.randomBytes(size, [callback])`](https://nodejs.org/api/crypto.html#crypto_crypto_randombytes_size_callback) 函数，它会利用系统提供的可用熵源来生成随机数。

**否则：** 如果不使用密码学安全的方法来生成伪随机字符串，攻击者可能会预测并复现生成结果，从而让你的应用陷入不安全状态。

<br/><br/>

接下来，我们在下文列出了来自 OWASP 项目的一些重要建议。

## ![✔] OWASP A2：失效的身份认证

- 为重要服务和账号启用 MFA/2FA（多因素/双因素认证）
- 定期轮换密码和访问密钥，包括 SSH 密钥
- 在运维管理和应用内用户管理中都强制实施强密码策略（[🔗 OWASP 密码建议](https://www.owasp.org/index.php/Authentication_Cheat_Sheet#Implement_Proper_Password_Strength_Controls.22)）
- 切勿在打包或部署应用时附带任何默认凭据，尤其是管理员账号或你所依赖的外部服务凭据
- 仅使用 OAuth、OpenID 等标准认证方式 — **避免**使用基础认证（Basic Authentication）
- 认证限流：禁止在 _Y_ 时间段内进行超过 _X_ 次的登录尝试（包括找回密码等操作）
- 登录失败时，不要向用户提示究竟是用户名还是密码验证失败，统一返回通用的认证错误即可
- 考虑使用集中式用户管理系统（如 GitHub、AWS、Jenkins 等），避免为每位员工分别管理多个账号，同时也能受益于经过实战检验的用户管理体系

## ![✔] OWASP A5：失效的访问控制

- 遵循[最小权限原则](https://en.wikipedia.org/wiki/Principle_of_least_privilege) — 每个组件和 DevOps 人员都只能访问其工作所必需的信息和资源
- 除账号管理外，**切勿**使用控制台/root（全权限）账号进行操作
- 所有实例/容器都应以角色（Role）或服务账号（Service Account）的身份运行
- 将权限分配给用户组，而不是直接分配给单个用户。在大多数情况下，这能让权限管理更简单、更透明

## ![✔] OWASP A6：安全配置错误

- 对生产环境内部资源的访问必须仅通过内网进行，使用 SSH 或其他受控方式，**绝对不要**直接暴露内部服务
- 限制内网访问范围 — 显式指定哪些资源可以访问其他资源（例如通过网络策略或子网划分）
- 如果使用 Cookie，请将其配置为 "Secure" 模式，确保仅通过 SSL 发送
- 如果使用 Cookie，请将其配置为 "SameSite"，确保只有来自同域的请求才会携带指定的 Cookie
- 如果使用 Cookie，优先启用 "HttpOnly" 配置，防止客户端 JavaScript 代码访问 Cookie
- 为每个 VPC 配置严格且受限的访问规则
- 使用 STRIDE 或 DREAD 等标准安全威胁建模方法对威胁进行优先级排序
- 利用 HTTP(S) 和 TCP 负载均衡器防御 DDoS 攻击
- 定期由专业安全机构执行渗透测试

## ![✔] OWASP A3：敏感数据泄露

- 仅接受 SSL/TLS 连接，并通过响应头强制启用 Strict-Transport-Security（HSTS）
- 将网络划分为多个网段（即子网），并确保每个节点仅具备最少必要的网络访问权限
- 将不需要访问互联网的所有服务/实例归为一组，并显式禁止其任何出站连接（即私有子网）
- 将所有密钥存储在 AWS KMS、HashiCorp Vault 或 Google Cloud KMS 等密钥保管库产品中
- 使用元数据权限控制锁定敏感的实例元数据
- 当数据跨出物理边界传输时，对传输中的数据进行加密
- 不要在日志语句中包含密钥或敏感凭据
- 避免在前端显示明文密码，在后端采取必要的保护措施，且绝不以明文形式存储敏感信息

## ![✔] OWASP A9：使用含有已知安全漏洞的组件

- 扫描 Docker 镜像中的已知漏洞（使用 Docker 官方或其他厂商的扫描服务）
- 启用实例（主机）自动补丁更新与升级，避免运行缺少安全补丁的旧版操作系统
- 为用户同时提供 'id'、'access' 和 'refresh' Token，使 access token 保持较短有效期，并通过 refresh token 进行续期
- 使用 AWS CloudTrail 等服务记录并审计对云服务和管理服务的每一次 API 调用（例如：是谁删除了 S3 存储桶？）
- 运行云服务商提供的安全检查工具（例如 AWS Security Trusted Advisor）


## ![✔] OWASP A10：不足的日志记录与监控

- 对值得注意或可疑的审计事件（如用户登录、新建用户、权限变更等）发出告警
- 对异常数量的登录失败（或找回密码等类似操作）发出告警
- 在每条数据库记录中包含发起更新的时间和用户名

## ![✔] OWASP A7：跨站脚本（XSS）

- 使用在设计上能自动进行 XSS 转义的模板引擎或框架，如 EJS、Pug、React 或 Angular。了解每种机制在 XSS 防护上的局限性，并妥善处理其未覆盖的场景
- 在 HTML 输出中根据上下文（正文、属性、JavaScript、CSS 或 URL）对不可信的 HTTP 请求数据进行转义，可解决反射型和存储型 XSS 漏洞
- 在客户端修改浏览器文档时应用上下文敏感的编码，可防范 DOM 型 XSS
- 启用内容安全策略（CSP）作为缓解 XSS 的纵深防御控制措施

## ![✔] 保护个人身份信息（PII 数据）

- 个人身份信息（PII）是指任何可用于识别特定个人身份的数据
- 在应用程序中通过加密来保护个人身份信息
- 遵守当地的数据隐私法律法规。参考法规：
  - 欧盟：GDPR - https://ec.europa.eu/info/law/law-topic/data-protection_en
  - 印度：https://meity.gov.in/writereaddata/files/Personal_Data_Protection_Bill,2018.pdf
  - 新加坡：https://www.pdpc.gov.sg/Overview-of-PDPA/The-Legislation/Personal-Data-Protection-Act

## ![✔] 提供 security.txt 文件 [生产环境]

**TL;DR:** 在生产环境的网站或 Web 应用的 ```/.well-known``` 目录下（/.well-known/security.txt）或根目录（/security.txt）放置一个名为 ```security.txt``` 的文本文件。```security.txt``` 文件应包含安全研究人员报告漏洞的指引，以及负责接收漏洞报告的联系人/团队联系方式（电子邮箱和/或电话号码）。

**否则：** 你可能无法收到关于漏洞的通知，从而错失及时处置安全漏洞的机会。

🔗 [**延伸阅读：security.txt**](https://securitytxt.org/)
<br/><br/><br/>

## ![✔] 提供 SECURITY.md 文件 [开源项目]

**TL;DR:** 为了向他人说明如何在你的项目中负责任地报告安全漏洞，你可以在代码仓库的根目录、`docs` 目录或 `.github` 目录下添加一个 `SECURITY.md` 文件。`SECURITY.md` 文件应包含安全研究人员报告漏洞的指引，以及负责接收漏洞报告的联系人/团队联系方式（电子邮箱和/或电话号码）。

**否则：** 你可能无法收到关于漏洞的通知，从而错失及时处置安全漏洞的机会。

🔗 [**延伸阅读：SECURITY.md**](https://help.github.com/en/github/managing-security-vulnerabilities/adding-a-security-policy-to-your-repository)

<br/><br/><br/>


<br/><br/><br/>
