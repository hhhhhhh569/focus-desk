# Focus Desk · 专注小桌

一个极简的桌面专注计时器：**25 分钟专注 + 5 分钟休息**，配合一个今日任务清单。
纯前端单文件，零依赖、零构建、离线可用，数据只存在你自己的浏览器里。

> 大一周末练手项目 —— 用来熟悉 HTML / CSS / 原生 JavaScript 和 Git 工作流。

🔗 **在线体验**：https://hhhhhhh569.github.io/focus-desk/

## 截图

待补：把 `index.html` 打开后的截图存成 `screenshot.png` 放进项目根目录，然后：

```markdown
![screenshot](screenshot.png)
```

## 功能

- ⏱ **番茄钟**：默认 25 分钟专注 / 5 分钟休息，环形进度条实时显示
- ✅ **今日任务**：添加、勾选完成、删除，完成度计数
- 💾 **本地持久化**：番茄数与任务存在 `localStorage`，刷新不丢
- 📅 **按天重置**：跨天自动清零当日番茄数
- 📦 **零依赖单文件**：不需要 npm，不需要打包，双击就能用

## 使用

```bash
git clone https://github.com/<你的用户名>/focus-desk.git
cd focus-desk
```

然后直接用浏览器打开 `index.html` 即可。

或者用 Python 起一个本地静态服务：

```bash
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 技术栈

| 层 | 选择 | 理由 |
|---|---|---|
| 结构 | 原生 HTML | 不引入框架，先把 DOM 打熟 |
| 样式 | 原生 CSS（CSS 变量 + Flex） | 练布局与主题变量 |
| 逻辑 | 原生 JavaScript（ES5 语法，IIFE 封装） | 不依赖构建工具，任何浏览器都能跑 |
| 存储 | `localStorage` | 免后端，数据完全本地 |

## 项目结构

```
focus-desk/
├── index.html   # 全部代码（结构 + 样式 + 逻辑）
├── README.md
├── LICENSE
└── .gitignore
```

单文件是刻意为之：这是第一个项目，目标是**跑通完整流程**（写代码 → 提交 → 推送 → 写 README），
而不是搭一个工程化的架子。后续版本可以再拆成 `index.html` / `style.css` / `app.js`。

## 后续可以做的事（Roadmap）

- [ ] 把 CSS / JS 拆成独立文件
- [ ] 自定义专注时长（15 / 25 / 45 / 60 分钟）
- [ ] 任务拖拽排序
- [ ] 统计页：本周专注柱状图
- [ ] 换主题（浅色模式）
- [ ] 加音效提示

## License

MIT
