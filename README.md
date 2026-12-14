# Yes, And... AI 即兴产品发布会

一款适合跨城市团队活动的 AI 即兴产品设计游戏。主持人录入上海与无锡的人员名单，系统随机组成四个跨城市小队，并提供抽题、游戏规则、倒计时、随机点名、主持人录票和冠军 Congratulations 表扬榜。

## 在线使用和安装

直接打开网页版：

**https://irishemin.github.io/ai-improv-game/**

网页打开后，点击左侧的“安装到桌面”，即可将它作为 PWA 安装。Chrome 或 Edge 也可以通过地址栏右侧的安装图标完成安装。安装后可以从桌面或开始菜单启动，并支持离线使用。

## 下载 Windows 桌面版

前往 [GitHub Releases](https://github.com/IrisHeMin/ai-improv-game/releases/latest) 下载：

- `AI-Improv-Game-Portable-*.exe`：免安装版，下载后直接运行。
- `AI-Improv-Game-Setup-*.exe`：安装版，可创建桌面和开始菜单快捷方式。

当前 Windows 包未进行商业代码签名。首次运行时 Microsoft Defender SmartScreen 可能显示提醒，请确认文件来自本仓库的 Releases 页面后，选择“更多信息”并继续运行。

## 游戏流程

1. 录入上海与无锡人员名单，随机组成四个跨城市小队。
2. 每队抽取一个“目标用户＋AI 产品任务”。
3. 独立思考 30 秒。
4. 团队用 3 分钟轮流介绍产品，每次接话以“是的，而且……”开始。
5. 其他团队用 3 分钟进行提问，产品组即兴回答。

## 直接使用网页版

下载仓库后，用浏览器打开 `src/index.html`。网页完全在本地运行，不需要服务器或外部 AI 服务。

## 本地运行桌面版

需要 Node.js 20 或更高版本：

```powershell
npm install
npm start
```

构建 Windows Portable 和 Setup 包：

```powershell
npm run check
npm run dist
```

输出文件位于 `dist\`。

---

# Yes, And... AI Improv Product Launch

A local-first AI product improvisation game for cross-city team activities. It supports participant entry, balanced four-team grouping, prompt drawing, game rules, timers, random speaker selection, host-entered voting, and a Congratulations winner leaderboard.

## Web app and PWA installation

Open the hosted app:

**https://irishemin.github.io/ai-improv-game/**

Select **Install to desktop** in the app, or use the install icon in the Chrome or Edge address bar. The installed PWA can launch from the desktop or Start menu and works offline.

## Windows downloads

Download the latest release from [GitHub Releases](https://github.com/IrisHeMin/ai-improv-game/releases/latest):

- `AI-Improv-Game-Portable-*.exe`: portable edition; no installation required.
- `AI-Improv-Game-Setup-*.exe`: installer with desktop and Start menu shortcuts.

The Windows builds are currently unsigned. Microsoft Defender SmartScreen may show a warning on first launch. Verify that the file came from this repository's Releases page before continuing.

## Development

```powershell
npm install
npm start
npm run check
npm run dist
```

The web experience is available directly at `src/index.html`.

## License

[MIT](LICENSE)
