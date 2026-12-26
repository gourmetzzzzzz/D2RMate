[English](#privacy-and-safety) · [简体中文](#隐私与安全)

# Privacy and safety

## How the counter works

The counter reads visible parts of the selected game window, such as area labels, the selected character card, party indicators, system messages and Herald health bars. It uses local optical character recognition (OCR), window and process metadata, and connection state reported by Windows. Offline detection can also check local settings and save-file timestamps. It does not inspect packet contents, read game memory, inject code, install global hooks or write to character saves.

The optional launcher is a separate feature. When you request an action it can start clients, manage local launch settings, switch windows and manage Windows process handles for multiple clients. These actions may require administrator access. Passive recognition describes the run counter. In same-desktop mode the launcher checks saved account order and the game folder. When switching accounts it can update the saved order and restore the selected local installation configuration. Launch Game uses Windows accessibility controls for the D2R tab and Play button. Account verification stays with Battle.net.

## What stays on your PC

- Account configuration, character history, splits and progress are stored locally. The counter performs recognition on the PC. It does not automatically upload records or screen captures.
- To investigate an issue, you can export a local diagnostic archive. It redacts known identifiers and paths and can include window dimensions, timing events, area text and small recognition crops. Unusual layouts may place private information in those crops.
- Inspect the archive and images yourself. Remove account identifiers, character names, chat, private paths and credentials before sharing. Do not upload your settings or saves. Public issue attachments can be downloaded by others.
- Reports default to anonymous and remember your selection. Full reports can contain character names. The roster ranking can show class and level even in anonymous mode. CSV files may include timestamps.
- Exporting a report or diagnostic file only creates a local copy. You decide whether to share it. Game services and external websites you open have their own data practices.

## Limits

Recognition can miss events or misread text. D2RMate is independent and has no endorsement from Blizzard. Follow the rules for your account, region, game client and mods. No guarantee can be given against restrictions or account penalties.

# 隐私与安全

## 场记如何工作

场记读取选定游戏窗口里可见的地名、选角卡片、队伍信息、系统消息和传令官血条等区域，在本机识别文字。辅助线索包括 Windows 提供的窗口、进程和网络连接状态。离线模式还可检查本地设置和存档修改时间。场记不读取网络通信内容，不读游戏内存，不注入代码，不挂全局钩子，不写入角色存档。

启动器与场记分开工作。应玩家要求，启动器可启动客户端、管理本地启动配置、切换窗口，并为多开管理 Windows 进程句柄。这些操作可能需要管理员权限。纯被动识别指场记的统计过程。同桌面模式会核对战网保存的账号顺序和游戏目录。切换账号时可能调整保存顺序并恢复指定的本地安装配置。「启动游戏」通过 Windows 辅助功能定位 D2R 页签和「进入游戏」按钮，身份验证交由战网处理。

## 哪些数据留在本机

- 账号配置、角色生涯、分时和成长记录保存在本机。文字识别在本机完成，场记不会自动上传记录或截图。
- 排查问题时可以主动导出本地诊断包。导出时会对已知身份标记和路径做脱敏，包内可能含窗口尺寸、事件时间、地名文本和小块识别截图。自定义布局可能让隐私信息进入这些小图。
- 分享前请逐项检查压缩包和图片，移除账号标识、角色名、聊天内容、个人路径及凭据。请勿上传配置文件和存档。公开 Issue 的附件可能被他人下载。
- 战报默认匿名并记住选择。「完整角色」可能包含角色名，全角色排行在匿名时仍显示职业和等级。CSV 可能包含场次时间。
- 导出战报或诊断包只会在本机生成文件，是否分享由你决定。游戏服务和主动访问的外部网站各有自己的数据处理规则。

## 使用边界

识别可能漏记或误读。D2RMate 与暴雪无隶属关系，也未获得其背书。请遵守所在地区、账号、游戏客户端及 Mod 的相关规则。无法保证账号不会受到限制或处罚。
