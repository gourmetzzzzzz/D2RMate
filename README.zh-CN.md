[简体中文](README.zh-CN.md) · [English](README.md)　｜　[下载 Windows 安装包](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26-beta/D2RMate-1.0.26-beta-x64-Setup.exe) · [GitHub 发行版](https://github.com/gourmetzzzzzz/D2RMate/releases) · [Gitee 发行版](https://gitee.com/gourmetZ/D2RMate/releases)

<p align="center"><img width="360" src="docs/assets/banner.png" alt="D2RMate"></p>

# D2RMate（暗黑刷图搭子）

D2RMate 是一款免费的《暗黑破坏神 2：重制版》刷图计时工具。**进房开始计时，退房自动结算**。每张图跑了多久、出了几次使者，刷完都能查。多开时可以只记主号。

我自己几乎天天刷暗黑。连刷十几趟安姐，有时感觉比平时慢，却说不准是地下墓穴的路难找，还是在箱子旁边理装备花了太久。我想把这两段时间分开看，又不想每局都按热键，索性自己写了个场记。

## 三步记下第一局

1. **安装**　下载 `D2RMate-1.0.26-beta-x64-Setup.exe` 并运行。需要 Windows 10 / 11（64 位）和 Microsoft Edge WebView2 运行时。
2. **开场记**　在「游戏大厅」点右侧的 **开始场记**，照常从战网进游戏。
3. **看分时**　进房后，若右上角没显示地名，按 `Tab` 打开地图。退房后点左侧的 **场景统计**，就能看到这一局。

![“开始场记”在账号卡片下方。图底部是开启后的精简横条。](docs/assets/hero.png)

<details>
<summary>从 1.0.25 升级或校验安装包</summary>

等这局结算，退出旧主程序和场记，用原来的 Windows 用户覆盖安装。角色、场次、成长和使者记录都会保留。

要校验安装包，把 [SHA256SUMS.txt](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26-beta/SHA256SUMS.txt) 和安装包放在一起，在该文件夹打开 PowerShell，运行下面的命令。看到 `SHA-256 OK` 再安装。校验失败时请重新下载同一版本的两个文件。

```powershell
$file = 'D2RMate-1.0.26-beta-x64-Setup.exe'
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
$expected = (Get-Content -LiteralPath 'SHA256SUMS.txt' -Raw -ErrorAction Stop).Trim()
if ($expected -ine "$actual  $file") { throw 'SHA-256 mismatch' }
'SHA-256 OK'
```

</details>

## 刷完一轮，怎么看统计？

这轮我刷了 **32 局**，记到 **37 次使者刷新**，其中 **7 次是 5★**。打开「追猎使者」后，场记从聊天播报里数刷新次数，按每局出现的顺序标星，再用血条上的名字校准。刷出来但没打的也算，下一局重新从 1★ 开始。

![上方是本轮使者分布，下方是第 32 局和筛选 8PP 后的第 10 局。](docs/assets/herald-stats.png)

- **第 32 局用了多久？** 火焰之河跑了 17 秒，混沌庇护所刷了 2 分 7 秒，城里待了 4 秒，合计 **2 分 28 秒**。全程在城里、不足 15 秒就退出的局会留档，但不计入均时。
- **第 10 局的 8PP 怎么算？** 取野外刷图时识别到的最高人数。队友提前退房，峰值也会保留。中途进公共房，人数没跟上时，点悬浮窗上的 PP 就能手动校准。

### 导出战报

先选 **本轮、角色生涯或全部角色**，再点 **导出战报 JPG**。默认匿名，也能选「仅职业等级」或「完整角色」。软件会记住上次选择，分享前记得看一眼。

想自己算均时，可以导出 CSV。比如上图这轮共 32 局，存档还留着最近 30 局的明细，CSV 就能导出这 30 局。场记关了，已结算的记录也能导出。

## 悬浮窗怎么摆？

我平时用精简横条。想对比上局和场均用时，就切回完整面板。直播时可以选透明文字，在「直播悬浮」里拖动各项的位置。点右上角圆点就能收成 **28 × 28** 的状态点，再点一次展开。用 OBS 的话，开播前先看一眼捕获预览。

![第 32 局结束后的完整面板、精简横条、透明文字和 28 × 28 状态点](docs/assets/overlay-toggle.png)

## 多开时怎么只记主号？

在「游戏大厅」选 **仅记录主号**。如果副号留在城里撑人数，它的时间不会并入主号。要改记另一个窗口，选中正在运行的账号，点 **绑定计数**。

<details>
<summary>多开设置、战网登录和窗口命名</summary>

同桌面模式可以共用一份游戏文件。先在官方战网分别登录各个账号，之后从账号卡片启动，或用 P1 / P2 / P3 保存常用的启动顺序。

**启动游戏** 优先复用账号和游戏目录都匹配的战网，尝试切到 D2R 页面并启动。**仅开战网** 只打开客户端。换号时仍可能需要官方验证。

</details>

在「系统设置 → 窗口标签」里开启自动命名，选 **仅显示备注**，就能用「主号」「副号」区分窗口。

![窗口命名格式选中“仅显示备注”](docs/assets/settings-privacy.png)

## 兼容性和隐私

- 界面和游戏文字识别支持**简体中文、繁體中文、英文**。兼容原版及常见界面、字体类 Mod，不捆绑或改动你的 Mod 配置。
- 选角和使者识别用 720p 到 4K 的样本做过回放。建议游戏可见区域至少 **1280 × 720**，游戏和场记都用普通权限。两边权限一致时，`PrintWindow` 可以辅助捕获被遮挡的画面。若出现黑屏，请让游戏窗口保持可见。最小化会暂停识别。
- 场记在本机识别画面，结合窗口和网络状态计时，**不读游戏内存、不注入 DLL、不挂全局钩子**。记录不会自动上传。多开功能不广播键鼠，也不替你操作角色。账号风险无法完全排除，详见[隐私与安全](PRIVACY_AND_SAFETY.md)。

## 退出与反馈

点 `×` 默认缩到托盘，场记继续跑。想一起关掉，右键托盘图标选 **退出 D2RMate**。

漏记或多记了一局，欢迎到 [Gitee](https://gitee.com/gourmetZ/D2RMate/issues) 或 [GitHub](https://github.com/gourmetzzzzzz/D2RMate/issues) 留言。请带上大致时间、窗口大小，再说说当时是在回城补药，还是退房后马上重开。

场记运行时，可在「场景统计」点 **导出识别诊断包**，文件只保存在本机。包里已遮掉已知路径和邮箱。上传前请再检查小截图里有没有角色名或聊天内容。

## 请我喝杯咖啡

所有功能都免费。如果用着顺手，刚好又出了枚大号符文，欢迎随缘请我喝杯冰美式。祝各位把把出货！

[爱发电](https://ifdian.net/a/D2RMate) · [Ko-fi](https://ko-fi.com/d2rmate)　｜　[更新记录](CHANGELOG.md)

D2RMate 由玩家独立开发，与暴雪没有隶属关系。
