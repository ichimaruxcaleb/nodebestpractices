# 避免使用全局测试夹具和种子数据，按测试分别添加数据

<br/><br/>

### 一段话解释

遵循测试的黄金法则——让测试用例保持极度简单，每个测试都应当只添加并操作属于自己的那一组数据库行记录，以避免测试间的耦合，并让测试流程易于推理。在现实中，许多测试人员为了提升执行性能，往往会在运行测试前预先向数据库填充数据（即所谓的“测试夹具 / test fixture”），从而违背了这一原则。虽然性能确实是一个值得关注的问题——但可以通过其他方式缓解（例如使用内存数据库，参见“组件测试”要点）；相比之下，测试复杂度上升带来的痛苦要大得多，理应优先考虑。在实践中，应让每个测试用例显式地添加自己所需的数据库记录，并只操作这些记录。如果性能确实成为关键瓶颈，一种折中方案是仅对不会修改数据的测试套件（例如查询类测试）预先填充种子数据。

<br/><br/>

### 代码示例：每个测试只操作自己的一组数据
```javascript
it('When updating site name, get successful confirmation', async () => {
  // Arrange - 测试添加全新的记录，并仅针对该记录进行操作
  const siteUnderTest = await SiteService.addSite({
    name: 'siteForUpdateTest'
  });

  // Act
  const updateNameResult = await SiteService.changeName(siteUnderTest, 'newName');

  // Assert
  expect(updateNameResult).to.be(true);
});
```

<br/><br/>

### 代码示例 – 反面模式：测试彼此不独立，且假设某些预配置数据已经存在
```javascript
before(() => {
  // Arrange - 向数据库中添加站点和管理员数据。数据在哪里？在外部——位于某个外部 JSON 文件或迁移框架中
  await DB.AddSeedDataFromJson('seed.json');
});

it('When updating site name, get successful confirmation', async () => {
  // Arrange - 我知道名为 'portal' 的站点存在——因为我在种子文件里见过它
  const siteToUpdate = await SiteService.getSiteByName('Portal');

  // Act
  const updateNameResult = await SiteService.changeName(siteToUpdate, 'newName');

  // Assert
  expect(updateNameResult).to.be(true);
});

it('When querying by site name, get the right site', async () => {
  // Act - 我知道名为 'portal' 的站点存在——因为我在种子文件里见过它
  const siteToCheck = await SiteService.getSiteByName('Portal');

  // Assert
  expect(siteToCheck.name).to.be.equal('Portal'); // 失败！上一个测试修改了这个名称 :[
});
```
