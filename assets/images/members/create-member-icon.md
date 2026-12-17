## 如何创建带颜色边框的新头像图标

如需为自己在核心委员会（Committee）或协作者（Collaborators）栏目中创建新头像，请按照以下步骤及模板操作：

1. 将模板中的 `[USERNAME]` 替换为你的 GitHub 用户名。
2. 按以下对应关系替换 `[BORDER_COLOR]`：
   - 核心委员会（Committee）：`#33cd32`
   - 协作者（Collaborators）：`#0efeff`
3. 将代码粘贴到一个扩展名为 `.svg` 的文本文件中。
4. 使用你喜欢的、支持 SVG 的图像编辑器打开该文件，然后导出为 PNG 格式（如果提供透明背景选项，请启用透明背景）。

<br />

```svg
<svg
  width="400"
  height="400"
  xmlns="http://www.w3.org/2000/svg"
>
  <clipPath id="clipCircle">
    <circle r="200" cx="200" cy="200" />
  </clipPath>
  <image
    clip-path="url(#clipCircle)"
    width="400" height="400"
    href="https://avatars.githubusercontent.com/[USERNAME]">
  </image>
  <circle
    r="197"
    cx="200"
    cy="200"
    stroke="[BORDER_COLOR]"
    stroke-width="6"
    fill="none"
  />
</svg>
```

#### 已验证可用的图像编辑器

- [Inkscape](https://inkscape.org/)
- [GIMP](https://www.gimp.org/)
