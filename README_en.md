<a id="top"></a>

[中文](./README.md) | **English** | [日本語](./README_ja.md)

[<img src="./assets/readme/hero.png" width="100%" alt="done lamp: press once when you finish something; at 11pm your day becomes one pretty report">](https://github.com/LearnPrompt/done-lamp/releases/latest)

# done灯 · done lamp

[![Download macOS 0.4.5](https://img.shields.io/badge/Download-macOS%200.4.5-B0590E?style=flat-square&logo=apple&logoColor=white)](https://github.com/LearnPrompt/done-lamp/releases/download/v0.4.5/done-lamp-0.4.5.dmg) [![macOS 14+](https://img.shields.io/badge/macOS-14%2B-111111?style=flat-square)](./INSTALL.md) [![Apple Silicon + Intel](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-111111?style=flat-square)](./INSTALL.md) [![notarized](https://img.shields.io/badge/Apple-notarized-111111?style=flat-square)](./INSTALL.md) [![Release](https://img.shields.io/github/v/release/LearnPrompt/done-lamp?label=release&color=555555&style=flat-square)](https://github.com/LearnPrompt/done-lamp/releases/latest) [![Feedback](https://img.shields.io/badge/Feedback-issues-lightgrey?style=flat-square)](https://github.com/LearnPrompt/done-lamp/issues)

**Agents got faster. The feeling of finishing something did not come along.** done lamp is a small lamp that lives in your macOS menu bar. Finish something, press it once, it lights up and chimes, and that moment gets logged into today. At 11pm, everything you shipped across scattered agents and windows gets pulled into one daily report. No list to keep upfront, no timer, no continuous screen recording.

## Install

1. [Download done-lamp-0.4.5.dmg](https://github.com/LearnPrompt/done-lamp/releases/download/v0.4.5/done-lamp-0.4.5.dmg), then double-click to open it.
2. Drag `done灯.app` into Applications, then launch it from there. Quit the old version before upgrading.
3. Want to try it right away? Just pick Record only during first-run setup. No model needed. One setup step asks for screen recording permission; Record only does not use it, so you can decline or tap Skip and record only.

Full steps in [INSTALL.md](./INSTALL.md), what changed in each version in the [CHANGELOG](./CHANGELOG.md).

| Item | Details |
| --- | --- |
| Version | `0.4.5 (18)` · release candidate |
| Requires | macOS 14.0 or later |
| Supported Macs | Apple Silicon and Intel, one installer for both |
| Signing | Developer ID signed, notarized by Apple, ticket stapled |
| Download | `done-lamp-0.4.5.dmg` · about 26.0 MB |

Install this version manually once to enable future in-app updates. You can disable automatic checks in Settings. Your records and settings carry over when you upgrade. What changed in this version: see the [CHANGELOG](./CHANGELOG.md) or the [release page](https://github.com/LearnPrompt/done-lamp/releases/tag/v0.4.5).

## Why a lamp

**It still counts even if it never made the todo list.** Press after you finish. Something you handled on the spot, or a result an agent just handed you out of nowhere — both deserve a checkmark.

**The feeling of done arrives first, the words come later.** The sound and the light do not wait on AI — you get feedback the second you press. Recognition runs in the background, and even if it fails, the completion time is never lost.

**You decide where the screenshot goes.** You can log just the time: no screenshot, nothing sent anywhere. Or hand it to a local Ollama, Codex, or a model API you configure yourself.

**A pretty report is waiting at night.** At 11pm (while done lamp is running), the day's finished moments are laid out in order. Export it as an image in one of three styles, journal, pixel or cream, starring the desktop pet you picked. It is made to be posted.

## 🔆 Press once, that counts as done

<p align="center">
  <img src="./assets/readme/press.gif" width="720" alt="Press done lamp, the desktop pet lights up, and a new entry appears on today's page">
</p>

An agent delivered, or you finally finished something yourself. Tap the desktop pet, or press `⌃⌥⇧⌘D`. It lights up, chimes once, and the moment lands in today. Pressed it by mistake? Hold for about 2 seconds to undo. If your keyboard has F18 and F19 keys, F18 also records and F19 undoes.

## 📋 Everything you did today, right here

<p align="center">
  <img src="./assets/readme/today.png" width="460" alt="done lamp's Today page, sample data">
</p>

Every press leaves a timestamp, and whatever gets recognized can be edited anytime. It only records the moment you finished — it never guesses how long you spent.

## 🗒️ Collected into one report at 11pm

<p align="center">
  <img src="./assets/readme/report-journal.png" width="32%" alt="Exported report, journal style, sample data">
  <img src="./assets/readme/report-pixel.png" width="32%" alt="Exported report, pixel style, sample data">
  <img src="./assets/readme/report-cream.png" width="32%" alt="Exported report, cream style, sample data">
</p>

Your day is grouped into morning, afternoon and evening, then exported as a 3:4 portrait image with one click (busier days come out a bit taller). Journal looks like a taped-up notebook page, pixel looks like a game quest log, and cream is the cleanest to read. The little character on it follows your desktop pet, so switch pets and the report switches too. Markdown export is still there for weekly reports or Lark. You pick the style right on the Report page, with a live preview first.

<sub>The UI is currently Chinese-only; all screenshots on this page use sample data.</sub>

## 🔌 How the software and the lamp fit together

<p align="center">
  <img src="./assets/readme/early/interaction-storyboard.jpg" width="100%" alt="done lamp interaction storyboard: finish, press, light up, background recognition, report at night">
</p>

A full round looks like this: finish something, press once, the light and the chime come first, the screenshot and recognition run in the background, and at 11pm your day is collected into a report. Today you press the desktop pet or a shortcut. Next comes a real lamp you can press.

## How much gets recorded is up to you

| Mode | What happens when you press | Where the screenshot goes | Good for |
| --- | --- | --- | --- |
| Record only | Just logs the time; you fill in the content yourself later | No screenshot | You don't want to touch any model today |
| Local model (Ollama) | Takes one screenshot on press, hands it to a local Ollama to guess what you finished | Stays on your machine | You want a bit more automation but still want to stay local |
| Codex Agent (online) | Takes one screenshot on press, hands it to Codex Agent | Processed online | You're already using Codex and want less to configure |
| Model API | Takes one screenshot on press, hands it to the model you configured | Whatever model service you chose | You want to pick your own model |

By default only the window that triggered the press is captured, and screenshots are automatically deleted after 7 days. You can change that to 1 month, 3 months, 6 months or never, and clear every screenshot in one click from Settings. Record only never needs the screen recording permission.

## Desktop pets

Three come built in: the original done lamp, 77 (the developer's cat) and Naonao (a husky). You can also upload your own avatar and have Codex generate the eight state images; that step sends your avatar to Codex. At the very bottom of Settings, 「点亮这盏灯的人」 (the people who lit this lamp) opens a small credits card for the team.

## Privacy

Your records, screenshots and reports live on your own Mac. A screenshot only leaves your machine if you pick an online recognition mode, and where it goes depends on that mode, see the table above. done lamp collects no usage statistics. What is sent in each mode and where everything is stored is spelled out in [PRIVACY.md](./PRIVACY.md).

## Why I built this lamp

Since the agent era started, the amount I get done in a day has genuinely quadrupled or quintupled. I'm not exaggerating.

My day also got a lot more fragmented. Send a request, wait half an hour. Switch to something else, then get pulled back by an agent's reply. Run a few agents at once, and quota windows and reset times keep nagging you the whole time. Keep an eye on it, don't waste it.

Used to be, finishing something meant closing at least one page, or crossing off one todo. Now a lot of results just need a glance, a click, and you move on. The thing genuinely ended, but my brain never got the signal that says okay, that one's done.

One night, looking at a few tasks that had already wrapped up, I had only one question left in my head. **What did I actually get done today?**

That itch eventually turned into done lamp.

I didn't want to build another productivity system I'd have to seriously maintain. P-types are busy enough already — no need to make a todo for tracking your todos.

I just wanted one small action. An agent delivers, you press it. The lamp lights up, chimes once. Good, that one's done. Then go run the next one.

> This one small ritual of pressing — I wanted to take it back from the agents.

I like the speed agents bring. done lamp only fills in the one motion that speed crowded out, so before I move on to the next task, I know the last one actually ended.

## Early design drafts

<details>
<summary><b>Expand to see 4 early design drafts</b></summary>

<br>

done lamp started out as a pretty blunt, pretty direct idea. Finish something, press it, let your body know it's over before anything else does. Below are the earliest design drafts, from back when it was still called DoneBlock. Some ideas really did make it into the app, some got changed, and some are still waiting for a better answer.

The earliest sketches covered the first-launch flow, along with every possible state after you press the button.

<img src="./assets/readme/early/onboarding.jpg" width="49%" alt="done lamp's early first-launch design draft"> <img src="./assets/readme/early/menubar-states.jpg" width="49%" alt="done lamp's early menu bar interaction states draft">

Around then I was also wondering — besides just lighting up, could this lamp have a bit of a personality of its own?

<img src="./assets/readme/early/pet-states.jpg" width="100%" alt="done lamp's early character expression draft">

Even the daily report had a very packed early version. Looking back now it feels a bit wordy, but the idea behind it — keeping a record of progress you'd otherwise never see — never changed.

<img src="./assets/readme/early/daily-report.jpg" width="46%" alt="done lamp's early completion report draft">

None of these are final. If something feels off while you're using it, or you come up with a smoother way to do it, just [tell me directly](https://github.com/LearnPrompt/done-lamp/issues/new?template=feature_request.yml).

</details>

## Feedback

First check whether [someone's already run into the same issue](https://github.com/LearnPrompt/done-lamp/issues). If not, just tell me directly: [what's broken](https://github.com/LearnPrompt/done-lamp/issues/new?template=bug_report.yml) · [what you'd like it to become](https://github.com/LearnPrompt/done-lamp/issues/new?template=feature_request.yml). If recognition fails, tap 「遇到问题？导出诊断包」 (export a diagnostic bundle) at the very bottom of Settings. It contains no screenshots, no record text and no keys, and it is never uploaded automatically.

## About and license

done lamp is made by Carl and is free to download and use. This repository is for distributing the installer and collecting feedback; all rights to its contents are reserved, see [LICENSE](./LICENSE). Third-party components such as the fonts used in the app are credited in the app under 第三方署名 (Third-party credits). Privacy details are in [PRIVACY.md](./PRIVACY.md).

## Acknowledgements

The structure of this README borrows Dayflow's show-first, explain-after approach — see [Dayflow](https://github.com/JerryZLiu/Dayflow). Titles in the app and reports use ZCOOL KuaiLe and the handwritten line uses Long Cang, both under the SIL Open Font License 1.1; full credits are in the app under About done灯.

<p align="right"><a href="#top">↑ Back to top</a></p>
