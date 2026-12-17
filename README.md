<p align="center"><img src="assets/WeSync.png" width="150" alt="WeSync icon"></p>

<h1 align="center">WeSync</h1>

<p align="center">
让 Mac 上双开用的 WeChatting 自动跟随 WeChat 更新<br>
Keeps a second copy of WeChat on your Mac up to date automatically
</p>

<p align="center">
<a href="https://github.com/ShinyAkira106/WeSync/releases/latest"><img src="https://img.shields.io/github/v/release/ShinyAkira106/WeSync?color=07C160" alt="Latest release"></a>
<img src="https://img.shields.io/badge/platform-macOS-lightgrey" alt="Platform: macOS">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center"><img src="assets/preview.png" alt="WeSync window in light mode, dark mode and with the gear menu open"></p>

<p align="center"><sub>界面示意图，实际外观会随 macOS 版本略有不同。Illustration. The real window varies slightly with your macOS version.</sub></p>

## 为什么需要它 / Why

在 Mac 上双开微信，通常要复制一份 WeChat，修改 Bundle ID 后重新签名。这样的副本不能正常自动更新，WeChat 每次升级后都要手动重做一遍。WeSync 把这件事变成自动的。

Running two WeChat accounts on a Mac usually means copying WeChat, changing its bundle ID and signing it again. That copy cannot update itself properly, so it has to be rebuilt by hand after every WeChat update. WeSync does this for you.

## 功能 / Features

| 功能 | Feature |
| --- | --- |
| WeChat 更新后自动重做 WeChatting | Rebuilds WeChatting after WeChat updates |
| 保留 Bundle ID、名称、签名权限和自定义图标 | Keeps the bundle ID, name, entitlements and custom icon |
| WeChatting 开着时不打断，等你退出再更新 | Waits until you quit WeChatting before updating |
| 保留上一版，可以随时恢复 | Keeps the previous copy so you can restore it |
| 原生窗口，支持深色模式和液态玻璃 | Native window with dark mode and Liquid Glass |
| 单个脚本，没有其他依赖 | One script with no other dependencies |

液态玻璃效果需要 macOS 26 或更新的系统，更早的系统会显示普通按钮。

Liquid Glass needs macOS 26 or later. Earlier systems show standard buttons.

## 安装 / Install

你需要 `/Applications/WeChat.app`，以及一份 Bundle ID 不同的 `/Applications/WeChatting.app`。如果还没有 WeChatting，请先看下一节。请备份重要的聊天记录并退出 WeChatting，从 [Releases](https://github.com/ShinyAkira106/WeSync/releases/latest) 下载 `WeSync.sh`，然后在终端运行：

You need `/Applications/WeChat.app` and a `/Applications/WeChatting.app` with a different bundle ID. If you do not have WeChatting yet, see the next section first. Back up important chats, quit WeChatting, download `WeSync.sh` from [Releases](https://github.com/ShinyAkira106/WeSync/releases/latest), then run:

```bash
bash ~/Downloads/WeSync.sh install
```

它会在“应用程序”里生成 WeSync.app 并开启自动同步。不要加 `sudo`，需要密码时它会自己询问。如果 macOS 询问是否允许 WeSync 在后台运行或管理其他 App，请选择允许。

This creates WeSync.app in Applications and turns on automatic sync. Do not use `sudo`. The script asks for your password if it needs it. If macOS asks whether WeSync may run in the background or manage other apps, allow it.

## 第一次创建 WeChatting / Creating WeChatting

WeSync 负责更新副本，不负责第一次创建。如果你还没有副本，可以在终端运行下面的命令。Bundle ID 可以换成你自己的，但创建后不要再改，否则 macOS 会把它当成另一个 App。

WeSync updates the copy but does not create the first one. If you do not have one, run the commands below. You can choose your own bundle ID, but do not change it later, or macOS will treat the copy as a different app.

```bash
cp -R /Applications/WeChat.app /Applications/WeChatting.app
/usr/libexec/PlistBuddy -c "Set :CFBundleIdentifier com.example.wechatting" /Applications/WeChatting.app/Contents/Info.plist
xattr -cr /Applications/WeChatting.app
codesign --force --deep --sign - /Applications/WeChatting.app
```

想换图标的话，在访达里选中 WeChatting，按 Command 加 I 打开“显示简介”，把新图标粘贴到左上角的小图标上。请在运行 `install` 之前换好。之后如果又换了图标，重新运行一次 `install`，WeSync 就会记住新的。

To change the icon, select WeChatting in Finder, press Command and I to open Get Info, then paste your image onto the small icon at the top left. Do this before running `install`. If you change the icon later, run `install` again so WeSync remembers the new one.

## 使用 / Use

平时不需要做任何事。WeSync 会在 WeChat 更新时检查，另外每小时检查一次。想立即检查时，打开 WeSync 即可，窗口会显示两个 App 的版本和结果。

Normally there is nothing to do. WeSync checks when WeChat updates, and once an hour as well. To check right away, open WeSync. The window shows both versions and the result.

右上角的齿轮菜单里有这些选项：

The gear menu at the top right has these options:

| 菜单 | What it does |
| --- | --- |
| 检查 WeSync 更新 | Checks GitHub for a new WeSync and offers the download page |
| 立即同步微信 | Updates WeChatting now if it is behind |
| 自动同步 | Turns automatic sync on or off |
| 恢复上一版 WeChatting | Restores the previous copy and turns automatic sync off |
| 查看日志 | Opens the log in Console |
| GitHub 主页 | Opens this page |

同样的功能也可以用命令完成：

The main actions are also available as commands:

```bash
bash WeSync.sh sync        # check now
bash WeSync.sh status      # show both versions
bash WeSync.sh rollback    # restore the previous copy
bash WeSync.sh uninstall   # stop automatic sync
```

## 工作原理 / How it works

安装时，WeSync 会记下 WeChatting 的 Bundle ID、名称、签名权限和自定义图标。发现 WeChat 版本变化后，它先验证 WeChat 的签名，避免复制到更新了一半的文件，再在旁边做好一份新副本，写回原来的信息并重新签名。新副本通过验证后才会替换旧的，旧副本则留作备份。中途任何一步失败，原来的 WeChatting 都会保持不变。

During installation, WeSync records the bundle ID, name, entitlements and custom icon of WeChatting. When the WeChat version changes, it first verifies WeChat's signature so that a half finished update is never copied. It then builds a new copy alongside the old one, restores the recorded details and signs it. The new copy replaces the old one only after it passes verification, and the old one is kept as a backup. If any step fails, your existing WeChatting stays as it was.

## 隐私 / Privacy

WeSync 不会读取、移动或删除聊天数据，也不会修改 WeChat.app。只有当你点“检查 WeSync 更新”、“前往下载”或“GitHub 主页”时，它才会访问 GitHub，而且不会自动安装任何东西。

WeSync never reads, moves or deletes chat data, and it does not modify WeChat.app. It contacts GitHub only when you check for WeSync updates or open the download or GitHub page, and it never installs anything by itself.

## 常见问题 / FAQ

**为什么更新后又要授权麦克风或录屏？ Why does macOS ask for microphone or screen recording access again?**

每次重新签名后，macOS 可能会把 WeChatting 当成改动过的 App，所以会重新询问。重新允许即可。

After the copy is signed again, macOS may treat it as a changed app and ask again. Allow it as before.

**WeChatting 自己提示更新怎么办？ What if WeChatting offers its own update?**

请忽略它。更新 WeChat 就好，WeSync 会处理 WeChatting。

Ignore it. Update WeChat, and WeSync takes care of WeChatting.

**为什么没有更新？ Why has it not updated?**

先确认 WeChatting 已经完全退出，再打开 WeSync 检查一次。如果仍然失败，请从齿轮菜单打开日志，并在 [Issues](https://github.com/ShinyAkira106/WeSync/issues) 里附上相关内容。

Make sure WeChatting has fully quit, then open WeSync and check again. If it still fails, open the log from the gear menu and include the relevant lines in an [issue](https://github.com/ShinyAkira106/WeSync/issues).

## 卸载 / Uninstall

运行下面的命令停止自动同步，再把 WeSync.app 移到废纸篓。WeChatting 和聊天数据都不受影响。设置、日志和上一版备份保存在 `~/Library/Application Support/WeSync`，不再需要时可以手动删除。

Run the command below to stop automatic sync, then move WeSync.app to the Trash. WeChatting and your chats are not affected. Settings, the log and the previous copy are kept in `~/Library/Application Support/WeSync`, which you can delete when you no longer need them.

```bash
bash WeSync.sh uninstall
```

## 免责声明 / Disclaimer

本项目与腾讯无关，也未获得腾讯认可。WeChat 和微信是其各自所有者的商标。重新签名的微信不是官方支持的用法，可能给账号带来风险，请自行判断。

This project is not affiliated with or endorsed by Tencent. WeChat and Weixin are trademarks of their respective owners. A re-signed copy of WeChat is not officially supported and may put an account at risk. Use it at your own discretion.

## 许可证 / License

[MIT](LICENSE)

Copyright © 2026 ShinyAkira
