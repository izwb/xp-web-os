# Windows XP Web OS 🪟

一个用**单个 HTML 文件**（零依赖、零构建）复刻的 Windows XP 桌面体验，直接在浏览器里运行。

> 双击 `index.html` 即可开机。建议体验完整流程：启动画面 → 登录屏 → 开机音效 → Bliss 草原桌面。

## ✨ 功能

| 应用 | 说明 |
|---|---|
| 🖥️ 命令提示符 | `cd` / `dir` / `type` / `tree` / `ping` 等命令；输入 `python` 进入真正的 Python REPL（Pyodide 懒加载）；输入 `bsod` 触发蓝屏彩蛋 |
| 📝 记事本 | 完整菜单、未保存提示、行列状态栏，打字过多会召唤 Clippy |
| 🎨 画图 | 铅笔 / 刷子 / 喷枪 / 洪水填充 / 形状 / 取色器，28 色调色板，Ctrl+Z 撤销 |
| 🎬 Movie Maker | 从画图逐帧导入 → 时间轴 → 调帧率预览 → 导出真正的 `.webm` 视频 |
| 💻 代码编辑器 | JS 语法高亮、行号、F5 运行并捕获 console 输出 |
| 💣 扫雷 / 🐍 贪吃蛇 | 经典可玩，扫雷带笑脸和 LCD 计时 |
| 🎵 Media Player | WebAudio 合成《致爱丽丝》《欢乐颂》《卡农》+ 频谱可视化 |
| 🌐 Internet Explorer | 2001 年画风 MSN 主页、假搜索引擎、经典"无法显示网页" |
| 📁 资源管理器 | 虚拟文件系统：新建 / 重命名 / 删除 / 回收站还原 |
| ⚙️ 系统 | 计算器、任务管理器、显示属性（5 张壁纸）、模拟时钟、屏保、待机 / 关机 / 重启 |

## 🚀 运行

```bash
# 任选其一
open index.html                    # 直接打开
python3 -m http.server 8000        # 或起个本地服务器
```

> Python 终端功能需要联网（首次从 CDN 加载 Pyodide，约 10MB）。

## 🧩 技术

- 纯 HTML + CSS + 原生 JavaScript，单文件 ~110KB
- 自研窗口管理器（拖动 / 缩放 / 最大化 / 任务栏标签 / z-index 焦点）
- 内存虚拟文件系统（含回收站）
- WebAudio 合成所有系统音效与音乐
- Canvas 实现画图 / 游戏 / 模拟时钟，`MediaRecorder` 导出视频
- [Pyodide](https://pyodide.org/) 提供浏览器内 Python

## 📜 声明

本项目为怀旧致敬的学习用途，与 Microsoft 无关。Windows、Windows XP 为 Microsoft 的商标。
