<a id="top"></a>

**中文** | [English](./README_en.md) | [日本語](./README_ja.md)

[<img src="./assets/readme/hero.png" width="100%" alt="done灯：做完一件事按一下，灯亮一下、响一声；晚上 11 点把一天收成一张好看的日报">](https://github.com/LearnPrompt/done-lamp/releases/latest)

# done灯

**Agent 干得更快了，做完的感觉却不见了。** done灯 是一盏住在 macOS 菜单栏里的小灯。做完一件事按一下，它亮一下、响一声，把这一刻记进今天。晚上 11 点，散在各个 Agent 和窗口里的交付收成一页日报。不用先列清单，不用计时，也不会持续录屏。

[![下载 macOS 0.4.5](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-macOS%200.4.5-B0590E?style=flat-square&logo=apple&logoColor=white)](https://github.com/LearnPrompt/done-lamp/releases/download/v0.4.5/done-lamp-0.4.5.dmg) [![macOS 14+](https://img.shields.io/badge/macOS-14%2B-111111?style=flat-square)](#安装) [![Apple Silicon + Intel](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-111111?style=flat-square)](#安装) [![已公证](https://img.shields.io/badge/Apple-%E5%B7%B2%E5%85%AC%E8%AF%81-111111?style=flat-square)](./INSTALL.md#安装包校验) [![Release](https://img.shields.io/github/v/release/LearnPrompt/done-lamp?label=release&color=555555&style=flat-square)](https://github.com/LearnPrompt/done-lamp/releases/latest) [![Issues](https://img.shields.io/badge/%E5%8F%8D%E9%A6%88-issues-lightgrey?style=flat-square)](https://github.com/LearnPrompt/done-lamp/issues)

## 目录

- [安装](#安装)
- [为什么要一盏灯](#为什么要一盏灯)
- [🔆 按一下就算做完](#-按一下就算做完)
- [📋 今天做过的都在这](#-今天做过的都在这)
- [🗒️ 晚上 11 点收成一页日报](#️-晚上-11-点收成一页日报)
- [🔌 软件和硬件怎么连起来](#-软件和硬件怎么连起来)
- [记录多少你说了算](#记录多少你说了算)
- [桌宠](#桌宠)
- [隐私](#隐私)
- [我为什么想做这盏灯](#我为什么想做这盏灯)
- [早期设计稿](#早期设计稿)
- [反馈](#反馈)
- [关于与许可](#关于与许可)

## 安装

1. [下载 done-lamp-0.4.5.dmg](https://github.com/LearnPrompt/done-lamp/releases/download/v0.4.5/done-lamp-0.4.5.dmg)，双击打开。
2. 把 `done灯.app` 拖进应用程序，再从应用程序启动。升级前先退出旧版。
3. 想马上试，首次引导里选仅记录就行，不需要模型。引导里有一步会请求屏幕录制权限，仅记录用不到，可以不授权，或者直接点跳过并仅记录。

完整步骤见 [INSTALL.md](./INSTALL.md)，每版改了什么见 [CHANGELOG](./CHANGELOG.md)。

| 项目 | 信息 |
| --- | --- |
| 版本 | `0.4.5 (18)` · 正式版候选 |
| 能装在哪 | macOS 14.0 或更高版本 |
| 支持的 Mac | Apple Silicon 与 Intel，一个安装包都能用 |
| 签名与公证 | Developer ID 签名，已通过 Apple 公证并装订凭据 |
| 下载文件 | `done-lamp-0.4.5.dmg` · 约 26.0 MB |

首次升级到本版需要手动安装；之后可在应用内检查和安装新版本，自动检查可在设置中关闭。升级后记录和设置都会保留。这版改了什么，看 [CHANGELOG](./CHANGELOG.md) 或 [Release 页面](https://github.com/LearnPrompt/done-lamp/releases/tag/v0.4.5)。

## 为什么要一盏灯

**没写进 Todo 也算。** 做完再按。临时处理掉的事、Agent 突然交付的结果，都配拥有一个勾。

**完成感先到，文字后补。** 声音和亮灯不等 AI，按下的那一秒就有反馈。识别在后台跑，失败了完成时间也不会丢。

**截图去哪你说了算。** 可以只记时间，不截图、不发送任何内容；也可以交给本机 Ollama、Codex 或你自己配置的模型 API。

**晚上有一张好看的日报。** 23:00 自动把一天的完成瞬间按时间排好（需要 done灯 在运行）。导出成图有手帐、像素、奶油三种样式，上面站着的是你自己选的桌宠，直接发小红书也不丢人。

## 🔆 按一下就算做完

<p align="center">
  <img src="./assets/readme/press.gif" width="720" alt="按下 done灯，桌宠亮起，今天页多出一条记录">
</p>

Agent 交付了，或者你自己终于做完一件事。短按桌宠，或者按 `⌃⌥⇧⌘D`，灯亮一下、响一声，这件事落进今天。按错了就长按约 2 秒撤销。键盘上有 F18、F19 键的话，F18 同样是记录，F19 是撤销。

## 📋 今天做过的都在这

<p align="center">
  <img src="./assets/readme/today.png" width="460" alt="done灯 今天页，示例数据">
</p>

每一次按下都会留下一个时间点，识别出的内容随时可以改。只记完成的那一刻，不推断你花了多久。

## 🗒️ 晚上 11 点收成一页日报

<p align="center">
  <img src="./assets/readme/report-journal.png" width="32%" alt="done灯 日报导出：手帐样式，示例数据">
  <img src="./assets/readme/report-pixel.png" width="32%" alt="done灯 日报导出：像素样式，示例数据">
  <img src="./assets/readme/report-cream.png" width="32%" alt="done灯 日报导出：奶油样式，示例数据">
</p>

一天的完成瞬间按上午、下午、晚上排好，一键导出成 3:4 竖图，记录多的日子图会长一些。手帐像一页贴满胶带的本子，像素像游戏里的任务存档，奶油最干净好读。图上的小家伙跟着你的桌宠走，换了桌宠，日报也跟着换。要贴进周报或者飞书，也可以导出 Markdown。 样式在 App 的日报页里就能挑，挑之前能先看到预览。

<sub>本页截图全部使用示例数据。</sub>

## 🔌 软件和硬件怎么连起来

<p align="center">
  <img src="./assets/readme/early/interaction-storyboard.jpg" width="100%" alt="done灯 交互连环画：做完、按下、亮灯、后台识别、晚上看日报">
</p>

一次完整的使用是这样的：做完一件事，按一下，灯先亮、声音先响，截图和识别在后台慢慢跑，晚上 11 点再把一天收成日报。现在按的是屏幕上的桌宠或者快捷键，下一步是一盏真正能按的实体灯。

## 记录多少你说了算

| 模式 | 按下后会发生什么 | 画面去哪儿 | 适合这种时候 |
| --- | --- | --- | --- |
| 仅记录 | 只记下时间，内容之后自己补 | 不截图 | 今天不想折腾任何模型 |
| 本地模型 | 按下时截一次，交给本机 Ollama 猜你做完了什么 | 留在本机 | 想自动一点，也想尽量留在本机 |
| Codex Agent（在线） | 按下时截一次，交给 Codex Agent | 在线处理 | 已经在用 Codex，想少配点东西 |
| 模型 API | 按下时截一次，交给你配置的模型 | 你选择的模型服务 | 想自己决定用哪个模型 |

截图默认只截触发时的那个窗口，默认保留 7 天后自动删除，也可以改成 1 个月、3 个月、6 个月或永不清理，随时能在设置里一键清掉全部截图。仅记录模式不需要屏幕录制权限。

## 桌宠

自带三只：原版 done灯、77（开发者的猫）和闹闹（一只哈士奇）。也可以上传自己的头像，让 Codex 帮你生成八个状态的形象，这一步会把头像发给 Codex。设置最底部的「点亮这盏灯的人」里藏着做这盏灯的几个人。

## 隐私

记录、截图和日报都存在你自己的 Mac 上。只有你选了在线识别，截图才会离开本机，去向取决于你选的方式，见上面的表格。done灯 不做使用统计。每种方式具体发送什么、存在哪里，写在 [PRIVACY.md](./PRIVACY.md)。

## 我为什么想做这盏灯

进入 Agent 时代后，我一天能做的事真的翻了四五倍。我没有夸张。

我的一天也变得很碎。发一个需求，等半小时。切去做别的，又被 Agent 的回复叫回来。几个 Agent 一起跑，额度窗口和重置时间还在旁边催着。看着点，别浪费。

以前做完一件事，至少会关掉一个页面，或者划掉一个待办。现在很多结果只需要扫一眼、点一下、继续跑。事情确实结束了，我的脑子却没收到那个好了、这件做完了的信号。

有天晚上，我看着已经结束的几个任务，脑子里只剩一个问题。**今天到底干了什么？**

这个槽点后来变成了 done灯。

我不想再做一套需要认真维护的效率系统。P 人已经够忙了，别为了记待办，再给记待办建一个待办。

我只想要一个很小的动作。Agent 交付了，按一下。灯亮一下，响一声。好，这件事结束。然后继续去跑下一个。

> 这个按一下的仪式，我想从 Agent 手里抢回来。

我喜欢 Agent 带来的速度。done灯 只补上被速度挤掉的那个动作，让我在继续跑下一个任务之前，知道上一件已经结束。

## 早期设计稿

<details>
<summary><b>展开看 4 张早期设计稿</b></summary>

<br>

done灯 最初只是一个很笨也很直接的念头。做完一件事，按一下，让身体先知道它结束了。下面这些是最早的设计稿，那时它还叫 DoneBlock。有些想法后来真的做进了 App，有些被改掉了，还有一些正在等更好的答案。

最早画的是第一次打开 App 的流程，以及按下之后可能出现的每一种状态。

<img src="./assets/readme/early/onboarding.jpg" width="49%" alt="done灯 早期首次启动设计稿"> <img src="./assets/readme/early/menubar-states.jpg" width="49%" alt="done灯 早期菜单栏交互状态设计稿">

那时我还在想，这盏灯除了亮起来，能不能也有一点自己的脾气。

<img src="./assets/readme/early/pet-states.jpg" width="100%" alt="done灯 早期角色表情设计稿">

连日报也画过一版很满的。现在回头看它有些啰嗦，但把看不见的进展留下来这句话一直没有变。

<img src="./assets/readme/early/daily-report.jpg" width="46%" alt="done灯 早期完成日报设计稿">

这些图不是定稿。你用的时候觉得哪里别扭，或者冒出一个更顺手的做法，都可以[直接告诉我](https://github.com/LearnPrompt/done-lamp/issues/new?template=feature_request.yml)。

</details>

## 反馈

先看看[有没有人遇到同一个问题](https://github.com/LearnPrompt/done-lamp/issues)。没有的话，直接告诉我：[它哪里坏了](https://github.com/LearnPrompt/done-lamp/issues/new?template=bug_report.yml) · [你希望它以后变成什么样](https://github.com/LearnPrompt/done-lamp/issues/new?template=feature_request.yml)。识别失败时可以在设置最底部点「遇到问题？导出诊断包」，里面不含截图、记录正文和密钥，也不会自动上传。

## 关于与许可

done灯 由 Carl 开发，免费下载使用。本仓库用来发布安装包和收集反馈，内容保留所有权利，详见 [LICENSE](./LICENSE)。App 里用到的第三方字体等组件，在 App 的「第三方署名」里列有署名。隐私细节见 [PRIVACY.md](./PRIVACY.md)。

## 致谢

README 的结构参考了 [Dayflow](https://github.com/JerryZLiu/Dayflow) 先给看再解释的写法。界面和日报里的标题用的是站酷快乐体，手写的那句鼓励用的是龙藏体，两款都按 SIL OFL 1.1 授权使用，完整署名见 App 里的关于 done灯。

<p align="right"><a href="#top">↑ 回到顶部</a></p>
