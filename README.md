<p align="center"><img src="assets/WeSync.png" width="160" alt="WeSync icon"></p>

# WeSync

让 Mac 上用来双开的 WeChatting 自动跟随 WeChat 更新。

Keeps WeChatting, a second copy of WeChat on your Mac, at the same version as WeChat.

## 为什么需要它 / Why

双开微信通常要复制一份 WeChat，修改 Bundle ID 后重新签名。这样的副本不能正常自动更新，每次都要手动重做。WeSync 会在 WeChat 更新后自动重做这份副本，并保留它的 Bundle ID、名称、签名权限和自定义图标。

Running two accounts usually means copying WeChat, changing its bundle ID and signing it again. That copy cannot update itself properly, so it has to be rebuilt by hand each time. WeSync rebuilds it after WeChat updates and keeps its bundle ID, name, entitlements and custom icon.

## 安装 / Install

你需要已经有 `/Applications/WeChat.app` 和一份 Bundle ID 不同的 `/Applications/WeChatting.app`。WeSync 负责更新副本，不负责第一次创建。请先备份重要的聊天记录，下载 `WeSync.sh`，然后在终端运行：

You need `/Applications/WeChat.app` and an existing `/Applications/WeChatting.app` with a different bundle ID. WeSync updates that copy but does not create the first one. Back up important chats, download `WeSync.sh`, then run:

```bash
bash ~/Downloads/WeSync.sh install
```

它会在“应用程序”里生成 WeSync.app 并开启自动同步。不要加 sudo，需要密码时它会自己询问。

This creates WeSync.app in Applications and turns on automatic sync. Do not use sudo. The script asks for your password if it needs it.

## 使用 / Use

WeChat 更新时会自动检查，平时每小时检查一次。如果 WeChatting 正开着，WeSync 会等你退出后再更新。双击 WeSync 可以立即检查，右上角的齿轮里可以检查 WeSync 自己的更新、开关自动同步、恢复上一版和查看日志。

WeSync checks when WeChat updates, and once an hour otherwise. If WeChatting is open, it waits until you quit. Open WeSync to check right away. The gear menu checks for updates to WeSync itself, turns automatic sync on or off, restores the previous copy and opens the log.

同样的功能也可以用命令完成：

The same actions are available as commands:

```bash
bash WeSync.sh sync        # check now
bash WeSync.sh status      # show versions
bash WeSync.sh rollback    # restore the previous copy
bash WeSync.sh uninstall   # stop automatic sync
```

## 说明 / Notes

WeSync 不会读取、移动或删除聊天数据，也不会修改 WeChat.app。只有当你点“检查 WeSync 更新”时，它才会联网访问 GitHub，而且只打开下载页，不会自动安装。每次更新后，macOS 可能会重新询问 WeChatting 的麦克风、录屏等权限。

WeSync never reads, moves or deletes chat data, and it does not modify WeChat.app. It contacts GitHub only when you choose to check for WeSync updates, and it only opens the download page without installing anything. macOS may ask again for WeChatting permissions such as microphone and screen recording after an update.

本项目与腾讯无关，也未获得腾讯认可。重新签名的微信不是官方支持的用法，可能给账号带来风险，请自行判断。

This project is not affiliated with or endorsed by Tencent. A signed copy of WeChat is not officially supported and may put an account at risk. Use it at your own discretion.

## License

[MIT](LICENSE). Copyright © 2026 ShinyAkira
