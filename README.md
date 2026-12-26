[English](README.md) · [简体中文](README.zh-CN.md)　|　[Download for Windows](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26-beta/D2RMate-1.0.26-beta-x64-Setup.exe) · [GitHub Releases](https://github.com/gourmetzzzzzz/D2RMate/releases) · [Gitee Releases](https://gitee.com/gourmetZ/D2RMate/releases)

<p align="center"><img width="360" src="docs/assets/banner.png" alt="D2RMate"></p>

# D2RMate

**A free run counter for Diablo II: Resurrected.** Enter a game to start the clock. Leave it to save your town time, area splits and Herald spawns.

A dozen Andy runs in, I’d always wonder where the time went. Bad Catacombs layouts? Too long at the stash? I built D2RMate to find out without hitting a hotkey every run.

## Your first run

1. Run `D2RMate-1.0.26-beta-x64-Setup.exe` on 64-bit Windows 10 or 11 with the Microsoft Edge WebView2 Runtime installed.
2. Click **Start counter** on the **Dashboard**. Launch D2R through Battle.net as usual.
3. If the area name is missing from the top right, press `Tab` to open the map. Leave the game, then open **Run history** to see your splits.

![The Dashboard shows Start counter below the account cards. The compact overlay is shown beneath the window.](docs/assets/hero-en.png)

<details>
<summary>Upgrading from 1.0.25 or verifying the installer</summary>

Quit both apps. Install over 1.0.25 under the same Windows account to keep your characters, runs, title progress and Herald counts.

Save [SHA256SUMS.txt](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26-beta/SHA256SUMS.txt) next to the installer. Run this in PowerShell from that folder. If you don’t see `SHA-256 OK`, download both files again before installing.

```powershell
$file = 'D2RMate-1.0.26-beta-x64-Setup.exe'
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
$expected = (Get-Content -LiteralPath 'SHA256SUMS.txt' -Raw -ErrorAction Stop).Trim()
if ($expected -ine "$actual  $file") { throw 'SHA-256 mismatch' }
'SHA-256 OK'
```

</details>

## Reading a session

In **32 runs** I saw **37 Herald spawns**, seven of them 5★. **Track Heralds** counts spawn notices in chat. It assigns tiers in order from 1★ each game and checks the name above the health bar when visible. A Herald left alive still counts.

![Herald tiers, splits for run 32 and an earlier game found with the 8PP filter](docs/assets/herald-stats-en.png)

- **Run 32 took 2:28.** That’s 17 seconds in the River of Flame, 2:07 in the Chaos Sanctuary and 4 seconds in town. Town-only games under 15 seconds stay on record but don’t affect your average.
- **Run 10 peaked at 8PP.** The highest player count outside town sticks even if someone leaves. Joined late? Click the PP badge to correct the count.

### Sharing your runs

Pick **Current**, **Career** or **All characters**, then **Save JPG**. The counter remembers whether to hide names, show class and level, or include your character name. It starts in anonymous mode.

**Export CSV** saves the individual runs still on disk. Here that’s 30 of 32. All 32 count toward the totals. Both exports work with the counter closed.

## Choosing an overlay

I keep the compact bar up and switch to the full panel to compare splits. For OBS, try **Overlay → Text only** and drag the fields into place. Click the dot to shrink the panel to **28 × 28 pixels**. Click again to bring it back.

![Full panel, compact bar, text only and status dot after run 32](docs/assets/overlay-toggle-en.png)

## Running a second account

When I leave my BO barb in town, I select **Primary only** on the Dashboard. To track another window, select a running client and click **Link counter**.

<details>
<summary>Sharing an installation and reusing Battle.net</summary>

In same-desktop mode, accounts can share one game installation. Sign in to each account through Battle.net. You can launch from the cards or save a launch order in P1, P2 or P3.

**Launch Game** reuses Battle.net when the account and game folder match, then tries to open the D2R tab and start the game. **Bnet Client Only** stops at Battle.net. Switching accounts may require verification.

</details>

Under **Settings → Window Tags**, enable **Auto-rename game windows** and choose **Note Only**. Labels like “Main” and “Alt” make it easy to tell the windows apart.

![Window Tags with Note Only selected](docs/assets/settings-privacy-en.png)

## Compatibility and privacy

- Menus and game OCR support **English, Simplified Chinese and Traditional Chinese**. D2RMate works with the stock UI and common interface and font mods without editing your files.
- I tested character and Herald recognition with samples from 720p to 4K. Keep at least **1280 × 720** of game content visible. Use matching privileges, preferably standard. `PrintWindow` can help with covered windows. Minimizing pauses recognition.
- The counter uses visible text and Windows connection status. It reads no game memory, injects no DLLs and installs no global hooks. Records stay local. The optional launcher doesn’t broadcast inputs or play your character. I can’t guarantee account safety. [Privacy and safety](PRIVACY_AND_SAFETY.md)

## Closing the app and reporting a missed run

Closing the window keeps tracking in the tray by default. Right-click the tray icon and choose **Quit D2RMate** to save and close both apps.

Tell me the approximate time, window size and whether you took a portal or remade the game. [GitHub Issues](https://github.com/gourmetzzzzzz/D2RMate/issues) · [Gitee Issues](https://gitee.com/gourmetZ/D2RMate/issues)

With the counter running, **Run history → Export diagnostics** saves a local archive. Known paths and email addresses are redacted. Check image crops for names or chat before sharing.

## Buy me a coffee

Every feature is free. If a high rune finally drops and you feel like buying me an iced coffee, thanks! Good luck on the next run.

[Ko-fi](https://ko-fi.com/d2rmate) · [Aifadian](https://ifdian.net/a/D2RMate)　|　[Changelog](CHANGELOG.md)

An independent player project, unaffiliated with Blizzard.
