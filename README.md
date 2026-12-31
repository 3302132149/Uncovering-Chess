© 2026 3302132149(小杰). All rights reserved.
# Game - 揭棋小游戏

纯净无广中国象棋揭棋小游戏，单文件 HTML5 网页，无框架、无构建工具、无后端依赖，浏览器打开即玩。

## 🎮 在线试玩
👉 [点击开始游戏](https://3302132149.github.io/Uncovering-Chess/)

## ✨ 特点
- 单文件 `index.html`，完全离线可运行
- 纯原生 JavaScript，无 React/Vue
- 内嵌 AI：Web Worker + 极大值 Alpha-Beta 搜索 + 迭代加深 + 静态搜索 + 着法排序
- SVG 棋盘 + DOM 棋子，支持翻面、滑行、震动等动画
- 内置完整象棋规则引擎，支持暗子按格位走法
- localStorage 保存棋局、战绩、难度与执子偏好
- 零外部请求，全部资源内嵌

## 🛠️ 技术栈
| 层次 | 技术 |
| --- | --- |
| 页面结构 | HTML5 单文件，样式和脚本全部内嵌到页面中 |
| 样式 | CSS3：Grid、Flex、媒体查询、渐变、@keyframes、CSS 变量 |
| 棋盘绘制 | 内联 SVG（viewBox 900×1000）绘制九路十行网格、九宫斜线、楚河汉界 |
| 棋子渲染 | DOM 绝对定位的圆形棋子，按百分比坐标落在交叉点上 |
| 走子规则 | 原生 JavaScript 实现的象棋规则引擎：马腿、象眼、九宫、飞将、炮架，以及暗子按格位走法 |
| AI | Web Worker（Blob 动态创建）+ 极大值 Alpha-Beta 搜索 + 迭代加深 + 吃子静态搜索（quiescence）+ 着法排序 |
| 动画 | requestAnimationFrame 逐帧 tween，使用缓动函数控制滑行、翻面、震动、消散 |
| 特效 | CSS keyframes 实现将军/绝杀弹窗、光晕、屏幕轻震 |
| 存储 | localStorage 保存未完成棋局、战绩、难度与执子偏好 |
| 部署 | 静态托管，无服务器计算，AI 全在浏览器本地运行 |

## 📦 本地运行
下载 `index.html`，双击用浏览器打开即可。
![暗棋小游戏截图](./Uncovering-Chess.png)
