# 在上线生产环境前扫描整个镜像

<br/><br/>

### 一段话说明

扫描代码中的漏洞固然重要，但它无法覆盖所有潜在威胁。为什么？因为漏洞同样存在于操作系统层面，而应用可能会调用诸如 Shell、Tarball、OpenSSL 等系统二进制文件。此外，在代码扫描之后仍有可能被注入存在漏洞的依赖（即供应链攻击）——因此，在部署到生产环境之前对最终镜像进行扫描非常有必要。这就像端到端（E2E）测试的思路一样：在分别测试完各个独立部分之后，最终检查一下组装好的可交付产物同样很有价值。主流的扫描器大致分为三类：带有缓存漏洞数据库的本地/CI 二进制工具、云端扫描即服务（SaaS），以及在 docker build 过程中直接进行扫描的一类特定工具。第一类最为流行，通常速度也最快——像 [Trivy](https://github.com/aquasecurity/trivy)、[Anchore](https://github.com/anchore/anchore) 和 [Snyk](https://support.snyk.io/hc/en-us/articles/360003946897-Container-security-overview) 等工具都值得一试。大多数 CI 服务商都提供了本地插件，以便与这些扫描器集成。需要注意的是，这类扫描器覆盖面很广，几乎每次扫描都会报出一些结果——建议设置较高的告警阈值，以免被海量结果淹没。

<br/><br/>

### 代码示例 – 使用 Trivy 进行扫描

<details>

<summary><strong>Bash</strong></summary>

```console
$ sudo apt-get install rpm
$ wget https://github.com/aquasecurity/trivy/releases/download/{TRIVY_VERSION}/trivy_{TRIVY_VERSION}_Linux-64bit.deb
$ sudo dpkg -i trivy_{TRIVY_VERSION}_Linux-64bit.deb
$ trivy image [YOUR_IMAGE_NAME]
```

</details>

<br/><br/>

### 报告示例 – Docker 扫描结果（由 Anchore 生成）

![Report examples](../../assets/images/anchore-report.png "Docker scan report")