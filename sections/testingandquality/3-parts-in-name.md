# 在每个测试名称中包含 3 个部分

<br/><br/>

### 一段话解释

测试报告应当能够向不一定熟悉代码的人员（包括测试人员、负责部署的 DevOps 工程师，以及两年后的你自己）清晰说明当前版本的应用是否满足业务需求。要做到这一点，最好的方式是让测试在需求层面上进行表达，并包含以下 3 个部分：

（1）被测对象是什么？例如 `ProductsService.addNewProduct` 方法

（2）在什么条件和场景下？例如未向该方法传入价格

（3）预期结果是什么？例如新商品未通过审批

<br/><br/>

### 代码示例：包含 3 个部分的测试名称
```javascript
// 1. 被测单元
describe('Products Service', () => {
  describe('Add new product', () => {
    // 2. 测试场景与 3. 预期结果
    it('When no price is specified, then the product status is pending approval', () => {
      const newProduct = new ProductService().add(...);
      expect(newProduct.status).to.equal('pendingApproval');
    });
  });
});
```

<br/><br/>

### 代码示例 – 反面模式：必须通读整个测试代码才能理解其意图
```javascript
describe('Products Service', () => {
  describe('Add new product', () => {
    it('Should return the right status', () => {
      // 嗯，这个测试在检查什么？场景和预期结果分别是什么？
      const newProduct = new ProductService().add(...);
      expect(newProduct.status).to.equal('pendingApproval');
    });
  });
});
```

<br/><br/>

### “正确示例：测试报告形同需求文档”

[摘自 Yoni Goldberg 的博客《30 个 Node.js 测试最佳实践》](https://medium.com/@me_37286/yoni-goldberg-javascript-nodejs-testing-best-practices-2b98924c9347)

![测试报告示例](../../assets/images/test-report-like-requirements.jpeg "测试报告示例")

<br/><br/>
