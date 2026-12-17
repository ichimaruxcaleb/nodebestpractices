# 使用 ESLint 和 Prettier


### 对比 ESLint 与 Prettier

如果你使用 ESLint 来检查这段代码，它只会提示你代码行过长（具体取决于你的 `max-len` 配置）。而 Prettier 会自动为你格式化代码。

```javascript
foo(reallyLongArg(), omgSoManyParameters(), IShouldRefactorThis(), isThereSeriouslyAnotherOne(), noWayYouGottaBeKiddingMe());
```

```javascript
foo(
  reallyLongArg(),
  omgSoManyParameters(),
  IShouldRefactorThis(),
  isThereSeriouslyAnotherOne(),
  noWayYouGottaBeKiddingMe()
);
```

来源：[https://github.com/prettier/prettier-eslint/issues/101](https://github.com/prettier/prettier-eslint/issues/101)

### 集成 ESLint 和 Prettier

ESLint 和 Prettier 在代码格式化功能上有所重叠，但可以借助 [prettier-eslint](https://github.com/prettier/prettier-eslint)、[eslint-plugin-prettier](https://github.com/prettier/eslint-plugin-prettier) 和 [eslint-config-prettier](https://github.com/prettier/eslint-config-prettier) 等包轻松结合使用。想进一步了解它们之间的区别，可查看[这里](https://stackoverflow.com/questions/44690308/whats-the-difference-between-prettier-eslint-eslint-plugin-prettier-and-eslint)的说明。
