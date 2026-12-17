# 使用安全相关的 HTTP 响应头保护应用免受常见攻击

<br/><br/>


### 一段话解释

有一些安全相关的 HTTP 响应头可用于进一步加固你的应用。下文列出了其中最重要的部分，你也可以访问本页底部的链接以获取有关该主题的更多信息。对于 Express，你可以使用 [Helmet](https://www.npmjs.com/package/helmet) 模块轻松设置这些响应头（Koa 可使用 [koa-helmet](https://www.npmjs.com/package/koa-helmet)）。

<br/><br/>

### 目录
- [HTTP Strict Transport Security (HSTS)](#http-strict-transport-security-hsts)
- [Public Key Pinning for HTTP (HPKP)](#public-key-pinning-for-http-hpkp)
- [X-Frame-Options](#x-frame-options)
- [X-XSS-Protection](#x-xss-protection)
- [X-Content-Type-Options](#x-content-type-options)
- [Referrer-Policy](#referrer-policy)
- [Expect-CT](#expect-ct)
- [Content-Security-Policy](#content-security-policy)
- [更多资源](#更多资源)

<br/><br/>

### HTTP Strict Transport Security (HSTS)

HTTP 严格传输安全（HSTS）是一种 Web 安全策略机制，用于保护网站免受[协议降级攻击](https://en.wikipedia.org/wiki/Downgrade_attack)和 [Cookie 劫持](https://www.owasp.org/index.php/Session_hijacking_attack)。它允许 Web 服务器声明浏览器（或其他兼容的用户代理）应仅通过**安全的 HTTPS 连接**与其交互，**绝不**使用不安全的 HTTP 协议。HSTS 策略通过在现有的 HTTPS 连接上使用 `Strict-Transport-Security` 响应头来实现。

`Strict-Transport-Security` 响应头接受以秒为单位的 `max-age` 值，用于告知浏览器仅使用 HTTPS 访问该网站的时长；同时接受 `includeSubDomains` 值，将该严格传输安全规则应用到站点的所有子域名。

响应头示例——启用 HSTS 策略一周，并包含子域名
```
Strict-Transport-Security: max-age=2592000; includeSubDomains
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#hsts)

🔗 [在 MDN Web Docs 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)

<br/><br/>

### Public Key Pinning for HTTP (HPKP)

HTTP 公钥固定（HPKP）是一种安全机制，使 HTTPS 网站能够抵御攻击者使用错误签发或伪造的 SSL/TLS 证书进行的冒充攻击。

HTTPS Web 服务器会返回一组公钥哈希列表，在后续连接中，客户端会期望该服务器在其证书链中使用其中的一个或多个公钥。谨慎使用这一特性，可以大大降低应用用户面临中间人攻击（MITM）以及其他虚假身份认证问题的风险，同时避免引入不必要的风险。

在实施之前，建议先了解一下 `Expect-CT` 响应头，因为它在错误配置恢复方面具有更高的灵活性以及其他[优势](https://groups.google.com/a/chromium.org/forum/m/#!msg/blink-dev/he9tr7p3rZ8/eNMwKPmUBAAJ)。

`Public-Key-Pins` 响应头接受 4 个参数：`pin-sha256` 用于添加经过 SHA256 算法哈希处理的证书公钥（可多次添加以指定不同的公钥）；`max-age` 用于告知浏览器应用该规则的时长；`includeSubDomains` 用于将该规则应用到所有子域名；`report-uri` 用于将公钥固定校验失败的报告发送到指定的 URL。

响应头示例——启用 HPKP 策略一周，包含子域名，将失败报告发送到示例 URL 并允许两个公钥
```
Public-Key-Pins: pin-sha256="d6qzRu9zOECb90Uez27xWltNsj0e1Md7GkYYkVoZWmM="; pin-sha256="E9CZ9INDbd+2eRQozYqqbQ2yXLVKB9+xcprMF+44U1g="; report-uri="http://example.com/pkp-report"; max-age=2592000; includeSubDomains
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#hpkp)

🔗 [在 MDN Web Docs 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Public_Key_Pinning)

<br/><br/>

### X-Frame-Options

`X-Frame-Options` 响应头通过声明是否允许将应用通过 frame 嵌入到其他（外部）页面中的策略，来保护应用免受[点击劫持（Clickjacking）](https://www.owasp.org/index.php/Clickjacking)攻击。

`X-Frame-Options` 允许 3 个参数：`deny` 参数禁止任何方式嵌入该资源；`sameorigin` 参数仅允许在同一主机/同源下嵌入该资源；`allow-from` 参数用于指定允许嵌入该资源的来源主机。

响应头示例——禁止嵌入你的应用
```
X-Frame-Options: deny
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#xfo)

🔗 [在 MDN Web Docs 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)

<br/><br/>

### X-XSS-Protection

该响应头用于启用浏览器中的[跨站脚本（XSS）](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS))过滤器。

它接受 4 个参数：`0` 表示禁用过滤器；`1` 表示启用过滤器并对页面进行自动清理；`mode=block` 表示启用过滤器，并在检测到 XSS 攻击时阻止页面渲染（该参数需要用分号拼接在 `1` 后面）；`report=<domainToReport>` 用于上报违规行为（该参数同样需要拼接在 `1` 后面）。

响应头示例——启用 XSS 保护并将违规行为上报到示例 URL
```
X-XSS-Protection: 1; report=http://example.com/xss-report
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#xxxsp)

🔗 [在 OWASP Secure Headers Project 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection)

<br/><br/>

### X-Content-Type-Options

设置该响应头可防止浏览器[将文件解释为其他类型](https://en.wikipedia.org/wiki/Content_sniffing)，而不是遵循 HTTP 响应头中声明的 Content-Type。

响应头示例——禁止内容嗅探
```
X-Content-Type-Options: nosniff
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#xcto)

🔗 [在 MDN Web Docs 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)


<br/><br/>

### Referrer-Policy

`Referrer-Policy` HTTP 响应头用于控制在发起请求时，`Referer` 请求头中应包含哪些来源引用信息。

它允许 8 个参数：`no-referrer` 参数完全移除 `Referer` 请求头；`no-referrer-when-downgrade` 在协议降级（例如 HTTPS -> HTTP）时移除 `Referer` 请求头；`origin` 参数**仅**将主机源（主机根路径）作为 referrer 发送；`origin-when-cross-origin` 参数在同源访问时发送完整的源 URL，而在其他情况下**仅**发送主机源；`same-origin` 参数仅在同站源请求时发送 referrer 信息，跨域请求时省略；`strict-origin` 参数仅在相同安全级别（HTTPS -> HTTPS）下保留 `Referer` 请求头，发送到安全性较低的目标时省略；`strict-origin-when-cross-origin` 参数在同源目标下发送完整的 referrer URL，在**相同**安全级别的跨域目标下**仅**发送源信息，而在安全性较低的跨域目标下不发送 referrer；`unsafe-url` 参数则在同源或跨域目标下均发送完整的 referrer。

响应头示例——完全移除 `Referer` 请求头
```
Referrer-Policy: no-referrer
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#rp)

🔗 [在 MDN Web Docs 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy)


<br/><br/>

### Expect-CT

服务器使用 `Expect-CT` 响应头向浏览器表明，应对发送该响应头的主机连接进行[证书透明度（Certificate Transparency）](https://www.certificate-transparency.org/)合规性评估。

该响应头接受 3 个参数：`report-uri` 参数用于提供接收 Expect-CT 失败报告的 URL；`enforce` 参数向浏览器发出信号，表明应强制执行证书透明度检查（而非仅上报），并拒绝违反证书透明度的后续连接；`max-age` 参数用于指定浏览器将该主机视为已知 Expect-CT 主机的秒数。

响应头示例——强制执行证书透明度一周并上报到示例 URL
```
Expect-CT: max-age=2592000, enforce, report-uri="https://example.com/report-cert-transparency"
```

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#ect)


<br/><br/>

### Content-Security-Policy

HTTP `Content-Security-Policy` 响应头允许控制用户代理在指定页面上被允许加载哪些资源。除少数例外情况外，策略主要涉及指定服务器源和脚本端点，这有助于防范[跨站脚本攻击（XSS）](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS))。

响应头示例——启用 CSP 并仅允许执行来自同源的脚本
```
Content-Security-Policy: script-src 'self'
```

`Content-Security-Policy` 支持丰富的策略配置，具体可访问下方链接的站点查看。

🔗 [在 OWASP Secure Headers Project 上阅读](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#csp)

🔗 [在 MDN Web Docs 上阅读](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy)


<br/><br/>

### 更多资源

🔗 [OWASP Secure Headers Project](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#tab=Headers)

🔗 [Node.js 安全检查清单（RisingStack）](https://blog.risingstack.com/node-js-security-checklist/)


<br/><br/>
