# 人性电竞

只有一个按钮的网站：**召唤海神**。

点下按钮：蓄潮 → 闪电破海 → 海神持三叉戟升起 → 「海神已降临」，约 6.5 秒后按钮回归，可再次召唤。

单文件 `index.html`，零依赖，直接打开即可运行。

## 新增其他召唤

底部按钮由 `index.html` 里的 `SUMMONS` 注册表自动生成。追加一个定义即可多一个按钮：

```js
{ id: 'thunder', label: '召唤雷神', accent: '#9fd0ff',
  timeline: { charge: 1.0, rise: 2.5, blessIn: 2.6, blessOut: 6.0, back: 6.2 },
  blessing: { title: '雷神已降临', sub: '副标题' },
  env(t, now, act) { return { dim, storm, flash, shake }; },
  drawBack(now, e) {}, drawSubject(now, e) {}, drawFront(now, e) {} }
```

完整字段说明见 `index.html` 中 `SUMMONS` 上方的注释。
