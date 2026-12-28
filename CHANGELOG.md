# 更新记录 · Changelog

## v1.0.26.2-beta

- 使者名字较暗、显示为绿字或金字，或两边带装饰时，场记更容易认出完整血条。星号和 Lv1–Lv5 都能识别，等级不明或互相冲突时计入「未分级」。
- 支持「使者将刷新在当前位置周边」这类提示。先看到播报、再看到同一只使者的血条，只记一次。
- 改善小窗口下的地图和难度识别，补上英文牛场名 The Secret Cow Level。右上角有日期、时钟或区域等级时，会分行查找地图名和难度。
- 在秘法圣殿这类明亮场景，场记会结合血球和技能栏边框判断，减少刷图中途误判为离开游戏的情况。

### English

- Herald names are easier to pick up in dim purple, green or gold, even with symbols around them. Both stars and Lv1–Lv5 count. Missing or conflicting ranks go under Ungraded.
- Nearby spawn notices now count. Seeing the same Herald’s health bar after the notice still adds just one spawn.
- Small windows get better area and difficulty detection. The tracker now recognizes The Secret Cow Level and looks past clocks, dates and area levels in the upper right.
- In bright areas like the Arcane Sanctuary, the tracker checks the life globe and the edges of the skill bar to avoid ending a run early.

## v1.0.26.1-beta

- 修复原版和常见界面、字体 Mod 下的地图与难度识别。难度行读到一次，本局就会记住。没显示时保留为未知。
- 在火焰之河看见熔岩、打开背包或短暂看不清技能栏时，场记不再轻易误判为回到选角页。
- 英文原版的职业、地图名和线上／离线标签能识别带十字的 O。角色名和房间名不会自动补字。
- 使者播报和血条会互相核对。没有星号也能计数，星级看不清就列为「未分级」。同一条播报只计一次。

### English

- Fixed area and difficulty detection on the stock client and with common UI and font mods. A single clear reading now holds for the game. A missing difficulty stays unknown.
- Lava in the River of Flame, an open inventory or a brief gap in the skill bar no longer looks like a trip back to character select.
- The English client’s crossed O now works in class names, areas and the Online and Offline tabs. Character and game names are left as read.
- Herald tracking checks chat and health bars together. A spawn can count without a star. Unclear ranks appear as Ungraded, and a lingering notice counts once.

## v1.0.26-beta

- 主程序和场记统一使用 D2RMate 名称。退出旧主程序和场记后，使用同一 Windows 账号覆盖安装，原有数据会保留。识别与分场规则不变。
- 「场景统计」新增使者分档卡片。角色生涯保留这个角色重置本轮前的记录，JPG 战报跟随所选范围，支持匿名、仅职业等级、完整角色三种显示方式。CSV 导出存档保留的逐局明细。
- 同桌面模式下，「启动游戏」优先复用账号和目录匹配的战网。换号时，战网可能要求重新验证。修复了「选择图片」无法打开文件窗口的问题。
- 点击主窗口右上角的关闭按钮，默认缩到系统托盘。右键点击托盘图标选择「退出 D2RMate」，场记会保存记录并一起退出。也可以在设置中让关闭按钮直接退出程序。

### English

- The app is now called D2RMate. Quit both apps and install over 1.0.25 under the same Windows account to keep your records. Run detection and splitting are unchanged.
- Run history shows Herald spawns by tier. JPG reports follow the selected tab and remember how much character information to show. CSV exports include the run details still on disk.
- In same-desktop mode, Launch Game prefers an existing Battle.net client when the account and folder match. Battle.net may ask you to verify a switch. The portrait picker opens again.
- The main window’s close button minimizes to the tray by default. Quit D2RMate saves and closes the counter too. You can change the close action in Settings.

## v1.0.25

单击状态圆点即可收起或恢复悬浮窗。场记可以用血条上方的紫色名字核对使者星级。

Click the status dot to hide or restore the overlay. The counter can check a Herald’s tier against the purple name above its health bar.
