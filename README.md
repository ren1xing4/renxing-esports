# 人性电竞

只有一个按钮的网站：**召唤海神**。

- 点一下（短按）：蓄潮 → 闪电破海 → 海神持三叉戟升起 → 「海神已降临」，约 6.5 秒后按钮回归，可再次召唤。
- 按住不放（长按约 0.42 秒）：按钮上方会「蹦」出一张彩蛋图像（`assets/hold-seagod.jpg`），松手后收回，不会误触发召唤。鼠标、触摸、空格键均可。

主体是单文件 `index.html`（零依赖），另带 `assets/` 里的一张彩蛋图片；完整克隆仓库后直接打开 `index.html` 即可运行。

## 新增其他召唤

底部按钮由 `index.html` 里的 `SUMMONS` 注册表自动生成。追加一个定义即可多一个按钮：

```js
{ id: 'thunder', label: '召唤雷神', accent: '#9fd0ff',
  timeline: { charge: 1.0, rise: 2.5, blessIn: 2.6, blessOut: 6.0, back: 6.2 },
  blessing: { title: '雷神已降临', sub: '副标题' },
  hold: { image: 'assets/xxx.jpg', alt: '长按彩蛋' },   // 可选：长按按钮蹦出的图
  env(t, now, act) { return { dim, storm, flash, shake }; },
  drawBack(now, e) {}, drawSubject(now, e) {}, drawFront(now, e) {} }
```

完整字段说明见 `index.html` 中 `SUMMONS` 上方的注释。
