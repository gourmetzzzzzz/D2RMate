[English](#english) · [简体中文](#简体中文)　｜　**[Download for Windows](https://github.com/gourmetzzzzzz/D2RMate/releases/download/v1.0.26.2-beta/D2RMate-1.0.26.2-beta-x64-Setup.exe)** · [中国大陆镜像下载](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26.2-beta/D2RMate-1.0.26.2-beta-x64-Setup.exe) · [v1.0.26.2-beta](https://github.com/gourmetzzzzzz/D2RMate/releases/tag/v1.0.26.2-beta)

<p align="center"><img width="360" src="docs/assets/banner.png" alt="D2RMate"></p>

# English

**D2RMate is a free run counter for Diablo II: Resurrected.** It times each game, splits town from farming, and tracks Herald spawns by tier.

A dozen Andy runs in, I’d start wondering where the time went. Bad Catacombs layouts? Too long at the stash? I wrote D2RMate to find out without hitting a hotkey every game.

[First run](#your-first-run) · [Career titles](#career-titles) · [Two accounts](#two-accounts) · [Troubleshooting](#troubleshooting)

## Your first run

1. [Download the installer](https://github.com/gourmetzzzzzz/D2RMate/releases/download/v1.0.26.2-beta/D2RMate-1.0.26.2-beta-x64-Setup.exe) and run it. You’ll need 64-bit Windows 10 or 11 and Microsoft Edge WebView2.
2. Playing one account? Choose **Set up later** if prompted. On the Dashboard, click **Start counter** and launch D2R as usual.
3. Press `Tab` if the area name is missing from the top right. Leave the game, then open **Run history**.

![Start counter below the account cards, with the compact overlay shown below the Dashboard](docs/assets/hero-en.png)

<details>
<summary>Optional · Verify the installer with SHA-256</summary>

Save [SHA256SUMS.txt](https://github.com/gourmetzzzzzz/D2RMate/releases/download/v1.0.26.2-beta/SHA256SUMS.txt) next to `D2RMate-1.0.26.2-beta-x64-Setup.exe`. Open PowerShell in that folder and run the following. If the check fails, download both files again before installing.

```powershell
$file = 'D2RMate-1.0.26.2-beta-x64-Setup.exe'
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
$expected = (Get-Content -LiteralPath 'SHA256SUMS.txt' -Raw -ErrorAction Stop).Trim()
if ($expected -ine "$actual  $file") { throw 'SHA-256 mismatch' }
'SHA-256 OK'
```

</details>

## Run times and Heralds

I finished **32 runs with 37 Herald spawns**, including seven at 5★. Turn on **Track Heralds** to pick up the spawn message in chat or the name above the health bar. Both can refer to the same Herald, so they count once. If the rank is unclear, the spawn goes under **Ungraded**. This counts spawns, including Heralds you left alive.

![Herald distribution, area splits for run 32 and an earlier run under the 8PP filter](docs/assets/herald-stats-en.png)

- **Run 32 took 2:28.** I spent 17 seconds in the River of Flame, 2:07 in Chaos and 4 seconds in town. Town-only games under 15 seconds stay on record but don’t affect your average.
- **Run 10 peaked at 8PP.** The highest player count outside town sticks even if someone leaves early. Joined late? Click the PP badge to correct the count.

## Career titles

Some nights Andy drops nothing worth keeping. I figured my character might as well earn **Andy Hunter** for all those trips through the Catacombs.

That’s why I added **Career**. It keeps each character’s runs, splits and Herald totals across session resets. Titles are just for fun. They only appear in D2RMate and never change your game saves or stats.

![The gold title on a level 96 Assassin, plus the compact bar, text layout and status dot](docs/assets/overlay-toggle-en.png)

Look at the gold line on the left. The Assassin’s level puts her at **T4** for her class. She spent 59% of her field time in Chaos, often while Terrorized. That earned her **Terrorized · Chaos Sweeper**, the second tier (**S2**) for that route.

You start earning title XP after **15 seconds of active farming in a Hell game**. Peak PP adds a bonus. Normal, Nightmare and runs with unconfirmed difficulty still count toward your stats.

## Overlay and reports

Click the dot to shrink the full panel, compact bar or text layout to **28 × 28 pixels**. Click again to restore it. For OBS, drag fields into place under **Overlay → Text only**.

In **Run history**, choose a tab before clicking **Save JPG**.

- **Current** shows your last five runs since the last reset.
- **Career** covers one character’s total time and top five areas.
- **All characters** ranks your roster by runs, excluding the secondary timer.

Reports start anonymous. You can add class and level or your character name. Check before sharing, as the app remembers your choice. **Export CSV** saves the individual runs still on disk. Both exports work with the counter closed.

## Two accounts

I leave my BO Barb in town and track the character doing the farming. Both accounts can share one Windows desktop and a single D2R installation.

**First setup.** Make sure Battle.net can find D2R. On an empty Dashboard, click **Setup**. Select the folder containing `D2R.exe` and `Diablo II Resurrected Launcher.exe`, enter two different Battle.net emails, then click **Save accounts**.

**Already have an account card?** Enable **Settings → Window Tags → Same-desktop launch** and save. Under **Accounts → Add Battle.net account**, enter the second email and choose the same folder. Use **Note Only** to label the windows “Main” and “Alt”.

![Same-desktop launch enabled with automatic window names set to Note Only](docs/assets/settings-privacy-en.png)

1. Select each card in turn and click **Bnet Client Only**. Sign in and choose **Keep me logged in** in the official Battle.net window.
2. Select your main and click **Launch Game**. Leave it at character select. Select your alt and click **Launch Game** again.
3. Select your main again. Under **Run counter**, choose **Primary only** and click **Start counter**. If it’s already running, click **Link counter**.

D2RMate reuses a matching Battle.net client. Switching accounts may restart it or require verification. Complete that in Battle.net, then click **Launch Game** again if needed.

<details>
<summary>Save a launch order in P1, P2 or P3</summary>

Click the pencil beside P1. Select the accounts in order, check **Selected Queue** and click **Save & Apply**. Next time, press play on P1 and follow the prompts.

If a game is running, cancel and save first. **Auto-Clean & Continue** can close active clients.

</details>

## Troubleshooting

- **Window and language.** Keep at least **1280 × 720** of game content visible. Minimizing pauses recognition. Menus and game OCR support English, Simplified Chinese and Traditional Chinese. D2RMate works with the stock UI and common UI or font mods. It leaves your mod files alone.
- **Exit.** The close button in the top-right corner sends the app to the system tray by default. Right-click the tray icon and select **Quit D2RMate** to save and close both apps.
- **Wrong count?** If you ran 8 games and saw 7 or 9, tell me the time, window size and whether you took a portal or remade the game. [GitHub Issues](https://github.com/gourmetzzzzzz/D2RMate/issues) · [Gitee Issues for mainland China](https://gitee.com/gourmetZ/D2RMate/issues)

**Run history → Export diagnostics** saves a local archive while the counter is running. It redacts known paths and email addresses. Check the image crops for names or chat before attaching it.

The counter uses visible game text and Windows connection status. It reads no game memory, injects no DLLs and installs no global hooks. Your records stay local. The launcher doesn’t broadcast inputs or play your character. I can’t guarantee account safety. [Privacy and safety](PRIVACY_AND_SAFETY.md)

## Buy me a coffee

Everything’s free. If an HR finally drops and you feel like buying me a coffee, I’ll count it as a Full Rejuv. Good luck on the next run!

[Ko-fi](https://ko-fi.com/d2rmate) · [Afdian](https://ifdian.net/a/D2RMate) · [Changelog](CHANGELOG.md)

An independent player project, unaffiliated with Blizzard.

---

<div lang="zh-CN">

# 简体中文

**D2RMate（暗黑刷图搭子）** 是我给《暗黑破坏神 2：重制版》写的免费刷图工具。进房开始计时，退房自动结算。每张图跑了多久、出了几次使者，刷完都能查。

我自己几乎天天刷暗黑。连刷十几趟安姐，偶尔觉得比平时慢，却说不准是地下墓穴的路难找，还是在箱子旁边理装备花了太久。我想把这两段时间分开看，又不想每局都按热键，索性自己写了个场记。

[三步上手](#三步上手) · [角色生涯与称号](#角色生涯与称号) · [双开设置](#双开设置) · [退出与反馈](#退出与反馈)

## 三步上手

1. **安装**　[下载 Windows 安装包](https://github.com/gourmetzzzzzz/D2RMate/releases/download/v1.0.26.2-beta/D2RMate-1.0.26.2-beta-x64-Setup.exe) 或用 [中国大陆镜像下载](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26.2-beta/D2RMate-1.0.26.2-beta-x64-Setup.exe)。需要 Windows 10 / 11 64 位系统和 Microsoft Edge WebView2 运行时。
2. **开始场记**　单开玩家看到双开向导时，选「稍后设置」。在「游戏大厅」点 **开始场记**，照常进游戏。
3. **查看用时**　右上角没显示地名时，按 `Tab` 打开地图。退房后点 **场景统计**，就能看到刚才这一局。

![账号卡片下方是开始场记按钮，图底部是开启后的精简横条](docs/assets/hero.png)

<details>
<summary>可选 · 校验安装包 SHA-256</summary>

把 [SHA256SUMS.txt](https://github.com/gourmetzzzzzz/D2RMate/releases/download/v1.0.26.2-beta/SHA256SUMS.txt) 和 `D2RMate-1.0.26.2-beta-x64-Setup.exe` 放在同一文件夹。在这个文件夹打开 PowerShell，运行下面的命令。看到 `SHA-256 OK` 再安装。如果校验失败，请重新下载同一版本的两个文件。

```powershell
$file = 'D2RMate-1.0.26.2-beta-x64-Setup.exe'
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
$expected = (Get-Content -LiteralPath 'SHA256SUMS.txt' -Raw -ErrorAction Stop).Trim()
if ($expected -ine "$actual  $file") { throw 'SHA-256 mismatch' }
'SHA-256 OK'
```

</details>

## 每局用时和使者统计

图里这 **32 局** 一共刷出了 **37 次使者**，其中 **7 次是 5★**。打开「追猎使者」后，场记会看聊天里的刷新提示，也会认血条上的使者名。两处都看到了，只记一次。没有星号也能记，星级看不清就列为「未分级」。这里统计的是刷新次数，没打的也算。

![上方是本轮使者分布，下方是第 32 局和筛选 8PP 后的第 10 局](docs/assets/herald-stats.png)

- **第 32 局用了 2 分 28 秒。** 火焰之河跑了 17 秒，混沌庇护所刷了 2 分 7 秒，城里待了 4 秒。全程在城里、不足 15 秒就退出的局会留档，但不计入均时。
- **第 10 局记为 8PP。** 场记取野外刷图时的最高人数，队友提前退房也不会把峰值拉低。中途加入公共房，人数没跟上时，点悬浮窗上的 PP 就能手动校准。

## 角色生涯与称号

有时候刷了一晚上安姐，想要的东西一件也没掉。我就想，跑了这么多趟地下墓穴，给自己的角色攒个「安姐猎手」也挺有意思。于是我加了 **角色生涯**，让反复刷同一张图也多点盼头。

每个角色都有一份本地记录。重置「本轮」后，过去的场次、地图用时和使者统计仍会保留在「角色生涯」里。**这套称号只在 D2RMate 里显示，不改游戏存档，也不加属性。**

下图左边是我的 96 级刺客。计时器上方那行金字写着 **「恐怖 · 混沌清道夫」暗夜裁决**。

![完整面板的金色称号与成长条，右侧是精简横条、透明文字和收起后的状态点](docs/assets/overlay-toggle.png)

- **暗夜裁决（T4）** 是职业称号。游戏里的人物等级决定起点，96 级刺客从 T4 起步。
- **恐怖 · 混沌清道夫（S2）** 反映刷图习惯。这位刺客有 59% 的野外时间花在混沌庇护所，常刷的又是恐怖地带。常跑地下墓穴的角色则可能从「墓穴行者」变成「安姐猎手」，再到「安姐克星」。

**怎样积累称号经验？** 在地狱难度下，每局在野外有效刷图满 15 秒就能获得称号经验，野外峰值 PP 还有分档加成。普通、噩梦和没识别出难度的局照常统计，不加称号经验。

## 悬浮窗和战报

我平时用精简横条，想和场均用时比一比就切回完整面板。直播时可以在「直播悬浮 → 透明文字」里拖动各项位置，开播前用 OBS 预览。点悬浮窗右上角的圆点就能收成 **28 × 28 像素** 的状态点，再点一次展开。

在「场景统计」选好范围，再点 **导出战报 JPG**。

- **本轮** 从上次重置开始算，战报里有最近 5 局的明细。
- **角色生涯** 看这个角色的累计用时和最常刷的 5 张图。
- **全部角色** 看所有角色的总数和出战排行，副号单独计时的部分不算在内。

战报默认匿名，也可以只显示职业等级，或带上角色名。软件会记住上次的选择，发群前看一眼。想自己做表格就点 **导出 CSV 明细**，保存本机还留着的逐局记录。场记关了也能导出。

## 双开设置

单开可以跳过这节。下面以主号刷图、副号的野蛮人留在城里为例，两个账号共用一份游戏安装文件，不用另建 Windows 用户。

### 添加账号

先在官方战网里确认能找到 D2R，再回到 D2RMate。

- **还没加过账号**　打开「游戏大厅 → 双开向导」，选战网已定位的游戏文件夹。里面应有 `D2R.exe` 和 `Diablo II Resurrected Launcher.exe`。填入主、副号两个不同的战网邮箱，点 **保存两个账号**。
- **已经有账号卡片**　在「系统设置 → 窗口标签」打开 **同桌面免登录双开** 并保存。进入「账号管理 → 添加战网账号」，填另一个战网邮箱，选同一份游戏目录，备注写「副号」再保存。

打开下图中的「自动命名游戏窗口」，再选一种命名方式。我用 **仅显示备注**，切窗口时就能直接看到「主号」和「副号」。

![窗口标签里的同桌面双开、自动命名和仅显示备注](docs/assets/settings-privacy.png)

### 启动两个窗口，只记录主号

1. **分别登录一次**　在「游戏大厅」选主号卡片，点 **仅开战网**，在官方战网窗口登录并勾选「保持登录」。再选副号卡片，同样操作一次。密码和验证码只在官方战网里填。
2. **先开主号，再开副号**　选主号卡片，点 **启动游戏**。等主号到选角页，保留这个游戏窗口，再选副号卡片点 **启动游戏**。
3. **最后选回主号卡片**　在「场景计数」里选 **仅记录主号**，点 **开始场记**。场记已经开着就点 **绑定计数**。想同时看副号的时间，在下拉框选「副号计时」后再点「绑定计数」。

账号和游戏目录都匹配时，会复用已开的战网。换号时战网可能重新打开。即使勾了「保持登录」，也可能需要再次验证。验证完成后如果游戏没开，再点一次「启动游戏」。

<details>
<summary>经常双开，怎么把顺序存到 P1 / P2 / P3？</summary>

在「游戏大厅 → 序列预设」点 P1 旁的铅笔，从左侧依次选主号、副号，核对右侧的「已选队列」，点 **保存并应用**。下次点 P1 的播放按钮，按小窗提示依次启动。P2、P3 可以留给其他组合。

如果提示有游戏或战网正在运行，先点「取消」，保存进度再操作。「自动清理并继续」会强制关闭冲突进程。

</details>

## 兼容性与隐私

- 软件界面和游戏文字识别支持 **简体中文、繁體中文、英文**。兼容原版及常见界面、字体类 Mod，不捆绑也不改动你的 Mod 配置。
- 建议游戏可见区域至少 **1280 × 720**。游戏和场记尽量都用普通权限运行。最小化游戏会暂停识别。
- 场记在本机识别画面，结合窗口和网络状态计时。**不读游戏内存，不向游戏注入 DLL，也不挂全局钩子。** 记录不会自动上传。多开时各个窗口分别操作，不同步鼠标和键盘输入。账号风险无法完全排除，详见[隐私与安全](PRIVACY_AND_SAFETY.md)。

## 退出与反馈

- **继续记录**　默认情况下，点击主窗口右上角的关闭按钮，D2RMate 会缩到系统托盘，场记继续运行。
- **彻底退出**　右键点击 Windows 任务栏通知区域里的 D2RMate 图标，选择 **退出 D2RMate**。场记会保存记录并一起退出。想让关闭按钮直接退出程序，可以在系统设置里关闭「最小化到系统托盘」。

如果你刷了 **8 局**，场记却显示 **7 局或 9 局**，请到 [Gitee](https://gitee.com/gourmetZ/D2RMate/issues) 或 [GitHub](https://github.com/gourmetzzzzzz/D2RMate/issues) 告诉我。写上大概几点、游戏窗口多大，再说说当时是回城补药，还是退房后马上重开。

场记运行时，可以在「场景统计」点 **导出识别诊断包**。文件只保存在本机，其中的已知路径和邮箱已遮去。上传前请再检查小截图里有没有角色名或聊天内容。

## 请我喝杯咖啡

所有功能都免费。如果用着顺手，刚好又出了枚大号符文，欢迎随缘请我喝杯冰美式。祝各位把把出货！

[爱发电](https://ifdian.net/a/D2RMate) · [Ko-fi](https://ko-fi.com/d2rmate) · [更新记录](CHANGELOG.md)

D2RMate 由玩家独立开发，与暴雪没有隶属关系。

</div>
