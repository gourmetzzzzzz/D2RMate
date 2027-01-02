# 更新记录 · Changelog

## v1.0.29.4-beta

- 在「高级功能」中分别管理高号符文记录、OBS 自动高光切片、TZ / DC 提醒和场次与识别进阶。各模块沿用原设置，新用户按需开启。
- 在「场景统计 → 出货日历」查看本轮、角色生涯及全部角色的掉落。重置本轮只清空悬浮窗的近期显示，先前的记录仍可在生涯中查看。
- 同屏两颗同号高符可以分别记录，OBS 冷却只限制保存回放。改善火光、蓝底选中和背包已满时的判断。
- 点「＋ 补记」添加 1–33 号符文、装备与备注。补记单独标识，不触发 OBS，也不改变生涯统计。
- JPG 战报可以分别选择刷图统计、自动高符、手动补记与装备，并隐藏角色名。CSV 支持掉落明细，个人备份可随整档恢复相应角色的掉落。

**注意**　自动记录依赖连续可见的地面标签。约 0.2 秒内瞬拾偶有漏记，遇到这种情况请到出货日历手动补记。旧版与含补记新版不要交替写同一数据目录。升级前请备份，回退时将旧版数据与新版记录分开保存。

### English

- Manage the high rune log, OBS replay clips, TZ and DClone alerts, and advanced tracking options in **Advanced**.
- Browse this session, one hero’s career or all characters in **Run history → Drop calendar**. Resetting a session clears recent runes on the overlay and keeps earlier entries in the calendar.
- Two identical high runes can be logged separately. The OBS cooldown limits replay saves only. Detection handles fire effects, blue highlights and full inventories more reliably.
- **Add drop** lets you enter runes 1–33 and gear, with an optional note. Manual entries are marked separately. They leave career stats unchanged and never trigger a replay.
- Choose which sections to show in a JPG report, hide character names or export details as CSV. Personal backups include drop history for the characters being backed up.

A ground label that disappears within roughly 0.2 seconds may be missed. Add it manually in the calendar. Back up before upgrading. Keep separate data folders for older builds and builds that support manual entries.

## v1.0.29.3-beta

- 悬浮窗的快捷菜单新增了「出货日历」。选中日期，就能查看当前角色当天见到的高号符文。开启掉落记录后，最近三条共用一行，新增记录时面板高度保持不变。
- 改善了地面符文标签在火光、蓝色选中效果和相邻物品旁的识别。打开背包或仓库查看符文、符文之语时，会暂停检测。
- 修复了部分英文角色名中大写 J 被误读，导致选角时一直显示「待确认」的问题。

### English

- Open the drop calendar from the overlay’s quick menu and pick a day to see which high runes your character spotted. The last three sightings share one row, so the panel stays the same height as you find more.
- Improved rune detection around flames, blue highlights and nearby items. Detection pauses when your inventory or stash is open to avoid counting runes in tooltips.
- Fixed a misread capital J that could leave character selection stuck waiting for confirmation.

## v1.0.29.2-beta

- 新增独立的高号符文记录。开启后，场记会按角色保存野外看到的 26#–33# 符文，不需要 OBS。悬浮窗列出最近三条，在「场景统计」里可查看、删除或清空当前角色的记录。
- 补充了中英文和编号混排的地面标签识别。想留视频的话，可以在设置里查看 OBS 安装和回放缓存指引。

### English

- Keep a per-character log of high runes you spot in the field, from Vex to Zod. No OBS required. The overlay shows your last three sightings. Review them in Run history and delete one entry or clear the selected character’s list.
- The counter can read more labels that mix names and numbers. If you want clips too, Settings now walks you through installing OBS and enabling the Replay Buffer.

## v1.0.29.1-beta

- 添加、编辑账号或首次设置双开时，可以使用邮箱或中国大陆 11 位手机号。手机号请直接填数字，不加区号。
- 启动前会核对完整账号与安装目录。战网只显示部分号码或无法确认时，请在官方客户端手动确认。账号卡片、序列和游戏窗口标题默认隐藏完整账号。

### English

- Use an email address or an 11-digit mainland China mobile number when adding, editing or setting up two Battle.net accounts. Enter the number without a country code.
- D2RMate checks the full account and game folder before pressing Play. If the launcher only reports a masked ID or the checks fail, confirm in Battle.net. Account cards, presets and window titles mask account details by default.

## v1.0.29-beta

- 新增「系统设置 → 高光切片（OBS）」。默认关闭。先在本机 OBS 启动回放缓存，点「检测连接」确认就绪。
- 开启后默认识别野外地面上的 26#–33# 符文。整理背包或仓库时暂停检测，符文不写入生涯记录。想留住 5★ 使者的片段，需另行勾选并开启「追猎使者」。
- 默认延迟 5 秒，重复触发冷却 15 秒。视频目录、长度和格式沿用 OBS 设置。看不清的标签可能漏记。「测试保存回放」会实际保存文件。

### English

- **Settings → OBS highlights** is off by default. Start the Replay Buffer in OBS on this PC, then use **Check connection**.
- With highlights enabled, visible ground labels from Vex through Zod can trigger a save. Scanning pauses while the inventory or stash is open. Runes stay out of career stats. For 5-star encounters, enable Herald tracking and the separate 5-star option.
- The default delay is 5 seconds with a 15-second cooldown for repeats. OBS keeps your folder, format and replay length. Brief or obscured labels can be missed. **Test save** writes a clip.

## v1.0.28-beta

- 新增可选的恐怖地带和地表暗黑提醒。到「系统设置 → 刷图提醒」选择平台，填写自己的访问凭据后单独开启。两项默认关闭。
- 恐怖地带按平台提供的实际时段倒计时，缺少下一轮信息时会显示「待更新」。地表暗黑只提醒你选中的区服和模式，达到 4/6 才展开。折叠时看圆点右上角的小红点即可。
- 隐藏刷图计数仍会照常记录。停止场记后，只有手动测试连接才会查询。国际服数据由 d2tz.info 提供，国服数据由大菠萝游戏服务提供。国服暂未开放个人申请，需要已有的合法授权。

### English

- **Settings → Farming alerts** brings Terror Zones and Diablo Clone progress to the existing overlay. Both are off by default. Choose a provider and supply your own access credentials to use them.
- Check the current TZ, the time left and the next rotation. Missing times show as pending. DClone appears at 4/6 for the exact region and mode you pick. When the panel is collapsed, look for a pulsing red dot.
- Hiding the run counter keeps the timer running. Stopping the tracker stops polling. You can still test the connection manually. Global data comes from d2tz.info and China data from D2-Trade. New personal access for China is currently unavailable. Existing authorized users can connect.

## v1.0.27-beta

- 修复了选角后进入公开大厅，偶尔读不到名牌就丢失角色归属的问题。回到选角页换人时仍会重新核对。
- 在「系统设置 → 场记数据」里可备份、整档恢复、合并近期对局或更换统计目录。合并只接收来自共同存档、时间和归属可核实的新局。冲突、缺少依据和仅有汇总的数据会跳过。
- 开启闲置分轮后，满 4 小时没有有效刷图，下一局另起一轮。生涯、头衔和近期明细保留。
- 增加可选的权限不一致提醒和自定义 OCR 词典。词典缺失或损坏时继续使用内置词条。

### English

- If the public lobby briefly hides your nameplate, the counter keeps the hero you selected. Returning to character select still triggers a fresh check.
- Open **Settings → Recorder data** to back up, restore, merge runs or change the save folder. Merging only adds verifiable new runs from a shared save history. Conflicts, incomplete records and totals without individual runs are skipped.
- With idle rounds enabled, your next game starts a fresh round after four hours without farming. Your career, titles and recent runs stay intact.
- Optional settings warn about mismatched Windows privileges and let you extend OCR vocabulary. The built-in words remain available if the file goes missing or fails validation.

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
