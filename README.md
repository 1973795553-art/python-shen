# Python神 · 全球 Python 水平下降 1 万倍

一个用 Electron + React + Monaco 手搓的桌面 galgame。**全世界最后一行能跑的代码，在你手里。**

> 🌐 **下载页（推荐）**：<https://1973795553-art.github.io/python-shen/>
> 💾 **直接下载安装包**：<https://github.com/1973795553-art/python-shen/releases/latest/download/PythonShen_4.1.13_setup.exe>

![首屏](docs/assets/hero.webp)

---

## 这东西是什么

2026 年，全球 Python 水平下降 1 万倍。`print()` 成了禁术，`for` 循环是传说。
你是被裁掉的前端，手里只有一台还没断网的旧笔记本——以及一本别人看不懂的手册。

游戏按集推进：每一集先看剧情，再写代码。代码真的会跑、真的会判题。

- **8 集主线 + DLC**，24 道题，难度分三档
- **本地真实执行**：代码在你机器上的 Python 里跑，逐条用例判题，超时/越界/死循环都有中文解释
- **7 位角色**的立绘与图鉴，说话的人有头像，旁白用鲸鱼
- **六种结局**，按分数和通关难度解锁
- **全文速查表**：输入 `for`、`切片`、`try` 就能查到语法和例子
- **液态玻璃界面**：同比缩放转场，开合不卡顿；深浅双主题、字号与模糊可调
- **一键热更新**：点一下，下载完自动安装重启

## 系统要求

| 项 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11（x64） |
| 磁盘 | 约 150 MB 安装后 ~500 MB |
| Python | **可选**。启动时自动探测，没有会在顶部提示一键安装官方 Python 3 |
| 网络 | 只有检查更新时需要 |

安装包没有代码签名，Windows SmartScreen 可能提示「未知发布者」——点「更多信息 → 仍要运行」。

## 截图

| 章节对话 | 章节封面 |
| --- | --- |
| ![](docs/assets/shot-story.jpg) | ![](docs/assets/hero.webp) |
| **速查表** | **下载页** |
| ![](docs/assets/shot-cheat.png) | <https://1973795553-art.github.io/python-shen/> |

## 从源码构建

```bash
npm install
npm run build        # 编译主进程 + 渲染层
npm run dist         # 打 NSIS 安装包（输出到 release/）
```

开发：

```bash
npm run dev          # Vite + Electron 热重载
```

> 如果 `electron .` 报 `Cannot read properties of undefined`，先清掉环境变量 `ELECTRON_RUN_AS_NODE`。

## 项目结构

```
electron/            主进程：窗口、IPC、Python 探测、判题、更新下载
src/renderer/        React 界面：路由、页面、液态玻璃组件、Monaco 编辑器
src/styles/          Token、液态玻璃、动效调度器（单一 rAF 弹簧）
content/             全部内容 JSON（章节、向导、速查、剧情、DLC）
resources/runtime/   判题沙盒 judge.py + FastAPI 最小实现 fastapi_mock.py
docs/                GitHub Pages 下载页
```

判题器是一个独立的 Python 沙盒：白名单模块、禁危险内建、行数与输出上限、超时保护，题目和用例全在 `content/chapters.json` 里。

## 更新日志

### v4.1.13
- 对画框左上角显示说话人名字（旁白 / 苏晚 / 王腾 / 周岚 / 夜枭 / 零 / 你）
- 对画框左侧圆形头像随说话人切换（旁白用鲸鱼头像）
- 速查页搜索栏与液态玻璃对齐修正
- 热更新改为直接下载安装，不再跳转网页

### v4.1.10 — v4.1.12
- 实现应用内热更新：下载进度条 → 自动静默安装 → 重启
- 任务栏与窗口图标嵌入赛博鲸鱼
- 检查更新下方增加 GitHub 主页入口

### v4.1.0 — v4.1.9
- Electron 重写：液态玻璃界面、同比缩放转场、Monaco 编辑器补全
- 章节内容、向导、速查表、六结局全部迁移到 JSON
- 人物图鉴、就业路线推荐页

## 许可

代码 MIT。剧情、立绘与音乐版权归原作者所有，仅供学习交流。
