# 隐私说明

适用于 done灯 0.4.5。[English version below](#privacy-notice)

一句话：记录、截图和日报都放在你自己的 Mac 上。done灯 没有账号体系，不做使用统计。默认每天检查一次新版本，可以在设置中关闭。只有你主动选了在线识别，截图才会发给你选的那个服务。

## 存在你 Mac 上的内容

数据放在 `~/Library/Application Support/DoneBlock/`，包括：

- 完成记录：时间、时区、一句话摘要、识别方式和状态。
- 截图：`Screenshots` 文件夹里的 JPG 文件。每次按下最多一张，选「仅记录」时不会产生。
- 日报、自定义头像和生成的状态图、字体设置。
- 故障诊断日志：`Diagnostics` 文件夹，见下文。

你的偏好设置存在系统的偏好设置文件里。API Key 存在系统钥匙串，不会写进记录、日报或诊断日志。

想彻底清掉：退出 done灯，删除上面的文件夹，再把 App 拖进废纸篓；钥匙串里的 Key 可以在钥匙串访问里删除。

## 截图

- 什么时候拍：只在你按下（短按桌宠或快捷键）且选了识别方式时拍一张。仅记录模式不截图，也不需要屏幕录制权限。
- 拍什么：默认是智能单窗，只截按下瞬间冻结的那个窗口，不含 done灯 自己。你也可以改成当前显示器，这会包含该显示器上其他可见窗口和桌面。
- 留多久：默认 7 天后自动删除。可以改成 1 个月、3 个月、6 个月或永不清理，设置里还有「删除全部截图」。

## 各种方式会发送什么

| 方式 | 发给谁 | 发送的内容 |
| --- | --- | --- |
| 仅记录 | 没有 | 什么都不发送，也不截图 |
| 本地模型 | 你本机的 Ollama（127.0.0.1） | 截图和一段固定的提示词，不离开本机 |
| Codex Agent（在线） | 本机 Codex，再到 Codex 所连接的服务 | 截图文件和一段固定提示词。Codex 以临时会话、只读方式运行。服务默认是官方 Codex，也可能是你在 Codex 里自己配置的服务 |
| 模型 API | 你选的服务：OpenAI（api.openai.com）、OpenRouter（openrouter.ai）或 Cohere（api.cohere.ai） | 截图、一段固定提示词，以及用于认证的 API Key。给 OpenAI 的请求设置了不保存（store 为 false） |

另外，测试连接和刷新模型列表只会带上 API Key，不带截图。第三方服务如何处理收到的数据，以它们自己的政策为准。

固定提示词的内容是让模型只看这张截图，用一句中文写出你刚完成了什么。

安装 Ollama 时，done灯 会从 ollama.com 下载官方 Ollama App，并用系统签名和 Gatekeeper 验证。模型文件由 Ollama 自己下载。

## 自定义桌宠

上传的头像只保存在本机。点击生成状态形象后，头像和生成指令会交给 Codex，由 Codex 所连接的服务逐个状态生成图片再传回。这一步要求 Codex 已安装并登录；不点生成就不会发送。过程中的临时文件用完即删。

## 故障诊断

done灯 在本机自动保留最近 30 天、最多 4000 条、不超过 4 MiB 的诊断日志，从不自动上传。只有你在设置最底部点「遇到问题？导出诊断包」，才会生成一个 ZIP，发给谁由你决定。

里面有：时间、记录编号、识别方式、服务名和模型名、截图范围、屏幕录制权限是否通过、各阶段成功还是失败、错误类别和数字错误码、done灯 版本、macOS 版本和芯片架构。Codex 出错时，还可能带上最多 20 行已经去掉密钥、邮箱和用户目录路径的 Codex 命令行输出。自定义桌宠生成会记录第几次尝试和结果状态。

里面没有：截图、记录正文、API Key 和令牌、模型的回复内容。

## 联网说明

done灯 自己发出的网络请求只有这几类：把截图发给你选的识别服务、测试连接和刷新模型列表、下载 Ollama，以及检查和下载应用更新。源码里没有使用统计或崩溃上报。每次发布前的检查会扫描源码和安装包引用的系统接口，并在禁网环境里跑一遍仅记录流程。

系统自己的行为不在 done灯 控制范围内，比如 macOS 首次打开下载来的 App 时向 Apple 核验公证。Codex、Ollama 和各模型服务也有各自的数据政策。

更新检查通过 Sparkle 从 GitHub（raw.githubusercontent.com）读取已签名的更新清单。检查请求包含应用版本和常规 HTTP 信息（例如 IP 地址），不上传记录、截图、日报、诊断包或密钥，不发送系统信息统计。下载从 GitHub Release 及其下载 CDN 获取安装包；更新清单和安装包均校验签名。默认只自动检查，安装前会提示确认；自动检查可在设置中关闭，手动检查仍可使用。此功能独立于识别方式，包括选择「仅记录」时。

## 有疑问

在 [Issues](https://github.com/LearnPrompt/done-lamp/issues) 里告诉我，请不要附私人截图或密钥。

---

<a id="privacy-notice"></a>

# Privacy notice

Applies to done lamp 0.4.5. [中文在上方](#隐私说明)

In short: your records, screenshots and reports stay on your own Mac. done lamp has no accounts, collects no usage statistics and checks for updates once a day by default; you can turn this off in Settings. A screenshot only leaves your machine if you choose an online recognition mode, and then it goes to the service you chose.

## What is stored on your Mac

Data lives in `~/Library/Application Support/DoneBlock/`:

- Completion records: time, time zone, a one-line summary, the recognition mode and its state.
- Screenshots: JPG files in the `Screenshots` folder. At most one per press, none in Record only mode.
- Daily reports, your custom avatar and its generated state images, font settings.
- A failure diagnostics log in the `Diagnostics` folder, described below.

Preferences are kept in the system preferences file. Your API key is stored in the macOS Keychain and is never written to records, reports or the diagnostics log.

To remove everything: quit done lamp, delete the folder above, move the app to the Trash, and delete the key in Keychain Access if you saved one.

## Screenshots

- When: one screenshot per press, and only when you picked a recognition mode. Record only never captures and does not need the screen recording permission.
- What: by default Smart single window, which captures only the window frozen at the moment you pressed, excluding done lamp itself. You can switch to Current display, which includes the other visible windows and the desktop on that display.
- How long: deleted automatically after 7 days by default. You can change it to 1 month, 3 months, 6 months or never, and Settings has a Delete all screenshots button.

## What each mode sends

| Mode | Sent to | What is sent |
| --- | --- | --- |
| Record only | Nobody | Nothing is sent and nothing is captured |
| Local model | Ollama on your own machine (127.0.0.1) | The screenshot and a fixed prompt; it never leaves your Mac |
| Codex Agent (online) | Codex on your Mac, then whatever service Codex is connected to | The screenshot file and a fixed prompt. Codex runs as a temporary, read-only session. The service is official Codex by default, or one you configured in Codex yourself |
| Model API | The service you pick: OpenAI (api.openai.com), OpenRouter (openrouter.ai) or Cohere (api.cohere.ai) | The screenshot, a fixed prompt and your API key for authentication. Requests to OpenAI ask it not to store the request (store is false) |

Testing a connection or refreshing a model list sends only the API key, never a screenshot. How a third-party service handles what it receives is governed by that service's own policy.

The fixed prompt asks the model to look only at the screenshot and write one short sentence about what you just finished.

When you install Ollama from done lamp, it downloads the official Ollama app from ollama.com and verifies it with the system signature check and Gatekeeper. Model files are downloaded by Ollama itself.

## Custom pets

The avatar you upload stays on your Mac. When you tap generate, the avatar and the generation instructions are handed to Codex, and the service Codex is connected to generates one image per state and sends it back. This requires Codex to be installed and signed in; nothing is sent unless you start generation. Temporary files are deleted when done.

## Failure diagnostics

done lamp keeps up to 30 days, at most 4000 entries and 4 MiB of diagnostics on your Mac and never uploads them automatically. A ZIP is only created when you tap Export diagnostics at the very bottom of Settings, and you decide who receives it.

It contains: timestamps, record IDs, the recognition mode, service and model names, the screenshot scope, whether screen recording permission passed, whether each stage succeeded or failed, error categories and numeric error codes, the done lamp version, the macOS version and the chip architecture. When Codex fails it may also include up to 20 lines of Codex command-line output with keys, emails and user folder paths removed. Custom pet generation records which attempt it was and the outcome.

It does not contain: screenshots, record text, API keys or tokens, or any model reply.

## Network access

The only network requests done lamp makes itself are: sending a screenshot to the recognition service you chose, testing a connection or refreshing a model list, downloading Ollama, and checking for and downloading application updates. The source has no usage analytics or crash reporting. Before each release, checks scan the source and the system interfaces the app binary links against, and run the Record only flow with the network blocked.

Behavior of the system itself is outside done lamp's control, such as macOS checking notarization with Apple the first time a downloaded app is opened. Codex, Ollama and each model service have their own data policies.

Sparkle retrieves a signed update feed from GitHub (raw.githubusercontent.com). Update requests include the application version and ordinary HTTP information such as your IP address, but no records, screenshots, reports, diagnostic archives or credentials. System profile collection is disabled. Updates download from GitHub Releases and its download CDN; both the feed and archive signatures are verified. By default the app checks automatically and prompts before installation. Automatic checks can be disabled in Settings while manual checks remain available. Updates are independent of the recognition mode, including Record only.

## Questions

Tell me in [Issues](https://github.com/LearnPrompt/done-lamp/issues). Please do not attach private screenshots or keys.
