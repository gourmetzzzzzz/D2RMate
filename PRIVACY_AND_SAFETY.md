[English](#privacy-and-safety) · [简体中文](#隐私与安全)

# Privacy and safety

## How the counter works

The counter reads visible parts of the selected game window, such as area labels, the selected character card, party indicators, system messages and Herald health bars. It uses local optical character recognition (OCR), window and process metadata, and connection state reported by Windows. Offline detection can also check local settings and save-file timestamps. It does not inspect packet contents, read game memory, inject code, install global hooks or write to character saves.

The optional launcher is a separate feature. When you request an action it can start clients, manage local launch settings, switch windows and manage Windows process handles for multiple clients. These actions may require administrator access. Passive recognition describes the run counter. In same-desktop mode the launcher checks saved account order and the game folder. When switching accounts it can update the saved order and restore the selected local installation configuration. Launch Game uses Windows accessibility controls for the D2R tab and Play button. Account verification stays with Battle.net.

## What stays on your PC

Statistics backups include hero names and play history. Keep them private. If you choose a synced folder, the sync service you use may copy the files on your behalf. Keep files available locally and use one PC at a time.

- Account configuration, character history, splits and progress are stored locally. The counter performs recognition on the PC. It does not automatically upload records or screen captures.
- To investigate an issue, you can export a local diagnostic archive. It redacts known identifiers and paths and can include window dimensions, timing events, area text and small recognition crops. Unusual layouts may place private information in those crops.
- Inspect the archive and images yourself. Remove account identifiers, character names, chat, private paths and credentials before sharing. Do not upload your settings or saves. Public issue attachments can be downloaded by others.
- Reports default to anonymous and remember your selection. Full reports can contain character names. The roster ranking can show class and level even in anonymous mode. CSV files may include timestamps.
- Exporting a report or diagnostic file only creates a local copy. You decide whether to share it. Game services and external websites you open have their own data practices.

## Optional online alerts

Terror Zone and Diablo Clone checks are off by default. If enabled, a separate process contacts the selected provider over HTTPS while the tracker runs. You can also request a one-time connection test. d2tz.info and D2-Trade (d2-trade.com.cn) receive the corresponding access credential and a time range or region. Like other web services, they can see your IP address. Group filters are applied on this PC. These checks send no game images, character information, chats or statistics.

Windows encrypts each provider credential for your Windows account. The local settings and request ledger stay outside statistics backups and diagnostic archives. Local limits apply across a rolling 24 hours. China allows up to 1,500 requests locally, subject to a combined maximum of 2,000. Usage elsewhere can reduce the allowance available from a provider.

## Optional high rune log

Automatic high rune logging is off by default. A separate local history stores the character identifier, time, run, area and rune number. Manual entries can also include a custom name, category and note. Personal backups contain entries for the characters being backed up. Moving the statistics folder leaves the drop history on this computer. The diagnostic archive excludes the drop log. Check reports, notes and captures before sharing.

## Optional OBS highlights

This feature starts off. Once enabled, it connects only to OBS on this computer. The password is protected by Windows for the current user and stays out of reports, logs, diagnostics and backups. D2RMate checks the Replay Buffer and asks OBS to save a clip. It does not change OBS settings, open replay files or upload footage. OBS captures the sources and audio you chose. Review the clip before sharing it.

Rune detection checks visible item labels in the foreground game window. These samples stay in memory. A visible label alone cannot prove how the item got there. The 5-star option uses the existing Herald tracker.

## Limits

Recognition can miss events or misread text. D2RMate is independent and has no endorsement from Blizzard. Follow the rules for your account, region, game client and mods. No guarantee can be given against restrictions or account penalties.

# 隐私与安全

## 场记如何工作

场记读取选定游戏窗口里可见的地名、选角卡片、队伍信息、系统消息和使者血条等区域，在本机识别文字。辅助线索包括 Windows 提供的窗口、进程和网络连接状态。离线模式还可检查本地设置和存档修改时间。场记不读取网络通信内容，不读游戏内存，不注入代码，不挂全局钩子，不写入角色存档。

启动器与场记分开工作。应玩家要求，启动器可启动客户端、管理本地启动配置、切换窗口，并为多开管理 Windows 进程句柄。这些操作可能需要管理员权限。纯被动识别指场记的统计过程。同桌面模式会核对战网保存的账号顺序和游戏目录。切换账号时可能调整保存顺序并恢复指定的本地安装配置。「启动游戏」通过 Windows 辅助功能定位 D2R 页签和「进入游戏」按钮，身份验证交由战网处理。

## 哪些数据留在本机

统计备份包含角色名和对局记录，请妥善保管。选择同步目录后，你使用的同步软件可能会把其中的文件同步到其他设备。请将文件保留在本机，同一时间只用一台电脑记录。

- 账号配置、角色生涯、分时和成长记录保存在本机。文字识别在本机完成，场记不会自动上传记录或截图。
- 排查问题时可以主动导出本地诊断包。导出时会对已知身份标记和路径做脱敏，包内可能含窗口尺寸、事件时间、地名文本和小块识别截图。自定义布局可能让隐私信息进入这些小图。
- 分享前请逐项检查压缩包和图片，移除账号标识、角色名、聊天内容、个人路径及凭据。请勿上传配置文件和存档。公开 Issue 的附件可能被他人下载。
- 战报默认匿名并记住选择。「完整角色」可能包含角色名，全角色排行在匿名时仍显示职业和等级。CSV 可能包含场次时间。
- 导出战报或诊断包只会在本机生成文件，是否分享由你决定。游戏服务和主动访问的外部网站各有自己的数据处理规则。

## 可选的联网提醒

恐怖地带和地表暗黑提醒默认关闭。开启后，场记运行期间由独立进程通过 HTTPS 查询所选平台。用户也可以单独测试连接。国际服数据由 d2tz.info 提供，国服数据由大菠萝游戏服务（d2-trade.com.cn）提供。所选平台会收到对应的访问凭据和查询时段或区服，也能看到请求来源 IP。赛季等筛选在本机完成。查询不会发送画面、角色、聊天或统计数据。

两套访问凭据分别由当前 Windows 用户加密保存。提醒配置和用量账本不随统计备份或诊断包导出。本机按近 24 小时累计限制请求，国服最多 1,500 次，两平台合计最多 2,000 次。其他设备或软件的使用可能让平台更早限流。

## 可选的高号符文记录

高号符文自动记录默认关闭。角色标识、时间、局次、地图和符文编号单独保存在本机。补记还可包含物品名、分类和备注。个人备份包含备份角色的掉落记录，整档恢复可一并恢复。更换统计目录时掉落记录仍留在本机，诊断包不含掉落历史文件。分享战报或截图前请检查自填文字和角色信息。

## 可选的 OBS 高光切片

高光默认关闭。开启后只连接本机 OBS。密码由 Windows 按当前用户加密保管，不写进日志、战报、诊断包或备份。D2RMate 只查询缓存状态和请求保存，不更改 OBS 设置，不打开或上传回放文件。OBS 会保存你选择的画面和声音，分享前请先检查。

符文识别只看前台游戏窗口内的地面文字，采样画面仅在内存中短暂处理。单凭标签无法区分怪物掉落和玩家扔在地上的物品。5★ 使者选项沿用场记已有的判断。

## 使用边界

识别可能漏记或误读。D2RMate 与暴雪无隶属关系，也未获得其背书。请遵守所在地区、账号、游戏客户端及 Mod 的相关规则。无法保证账号不会受到限制或处罚。
