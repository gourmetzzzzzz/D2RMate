[English](README.md) · [简体中文](README.zh-CN.md)　|　[Download for Windows](https://gitee.com/gourmetZ/D2RMate/releases/download/v1.0.26-beta/D2RMate-1.0.26-beta-x64-Setup.exe) · [GitHub Releases](https://github.com/gourmetzzzzzz/D2RMate/releases) · [Gitee Releases](https://gitee.com/gourmetZ/D2RMate/releases)

<p align="center"><img width="360" src="docs/assets/banner.png" alt="D2RMate"></p>

# D2RMate

**A free run counter for Diablo II: Resurrected.** Enter a game to start the clock. Leave it to save your town time, area splits and Herald spawns.

A dozen Andy runs in, I’d always wonder where the time went. Bad Catacombs layouts? Too long at the stash? I built D2RMate to find out without hitting a hotkey every run.

[First run](#your-first-run) · [Character careers and titles](#character-careers-and-titles) · [Two accounts](#two-accounts-on-one-pc) · [Exit and feedback](#exit-and-feedback)

## Your first run

1. Run `D2RMate-1.0.26-beta-x64-Setup.exe` on 64-bit Windows 10 or 11 with the Microsoft Edge WebView2 Runtime installed.
2. Playing one account? Choose **Set up later** if prompted. Click **Start counter** on the **Dashboard** and launch D2R through Battle.net.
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

**Current** covers the runs since your last reset. In **32 runs** I saw **37 Herald spawns**, seven of them 5★. **Track Heralds** counts spawn notices in chat. It assigns tiers in order from 1★ each game and checks the name above the health bar when visible. A Herald left alive still counts.

![Herald tiers, splits for run 32 and an earlier game found with the 8PP filter](docs/assets/herald-stats-en.png)

- **Run 32 took 2:28.** That’s 17 seconds in the River of Flame, 2:07 in the Chaos Sanctuary and 4 seconds in town. Town-only games under 15 seconds stay on record but don’t affect your average.
- **Run 10 peaked at 8PP.** The highest player count outside town sticks even if someone leaves. Joined late? Click the PP badge to correct the count.

## Character careers and titles

Some nights Andy drops nothing worth keeping. I figured my character might as well earn the title **Andy Hunter** for all those trips through the Catacombs. That’s why I added **Career** to D2RMate.

It’s a local record for each character. Resetting **Current** gives you a fresh counter while keeping past runs, splits and Herald totals in **Career**. The titles are just for fun. They only appear in D2RMate and have no effect on your character’s stats or game saves.

Look at the gold line on the level 96 Assassin’s panel below.

![The full panel shows the title and progress bar above the timer. On the right are the compact bar, text layout and status dot.](docs/assets/overlay-toggle-en.png)

- **T4** is her class tier. Her in-game level sets the starting point. A level 96 Assassin starts at T4.
- **S2** is the second tier for her farming route. She spent 59% of her time outside town in the Chaos Sanctuary, often while it was Terrorized. That’s where **Terrorized · Chaos Sweeper** comes from. A regular Andy runner could go from **Catacomb Runner** to **Andy Hunter** and then **Andy Bane**.

To earn title XP, spend at least **15 active seconds outside town in a Hell game**. A higher peak player count gives a bonus. Normal, Nightmare and runs with no confirmed difficulty still count toward your stats.

### On screen and after a session

I keep the compact bar up and switch to the full panel to compare splits. For OBS, try **Overlay → Text only** and drag the fields into place. Click the dot to shrink the panel to **28 × 28 pixels**. Click again to bring it back.

Under **Run history**, pick the scope before clicking **Save JPG**.

- **Current** includes details for the last five runs.
- **Career** covers one character’s total time and top five areas, including earlier sessions.
- **All characters** ranks your roster by runs. It excludes the secondary timer.

JPGs start out anonymous. You can include class and level or your character name. Check before sharing, as the app remembers your choice. **Export CSV** saves the individual runs still on disk. Here that’s 30 of 32, with all 32 counted in the totals.

## Two accounts on one PC

Skip this section if you play one account. Here’s how to leave a BO barb in town and track only the character doing the farming. Both accounts can share one Windows desktop and a single D2R installation.

### Add the accounts

First, make sure D2R launches from Battle.net. Then follow the path that matches your Dashboard.

- **No account cards yet?** In **Set up two accounts**, select the game folder Battle.net uses. It should contain `D2R.exe` and `Diablo II Resurrected Launcher.exe`. Enter two different Battle.net email addresses and click **Save accounts**. If you skipped setup, click **Setup** on the Dashboard.
- **Already have a card?** Open **Settings → Window Tags**, turn on **Same-desktop launch** and save. Go to **Accounts → Add Battle.net account**. Enter the other Battle.net email, choose the same game folder, add a note like “Alt” and save.

To label each window “Main” or “Alt”, enable **Auto-rename Game Windows** and choose **Note Only**.

![Same-desktop launch and automatic window names enabled, with Note Only selected](docs/assets/settings-privacy-en.png)

### Launch both games and track the right one

1. **Sign in once per account.** Select the main card on the Dashboard and click **Bnet Client Only**. Sign in and choose **Keep me logged in** in Battle.net. Repeat for the other card. Only enter passwords and verification codes in the official client.
2. **Launch in order.** Select the main card and click **Launch Game**. Leave the game open at character select. Select the alt card and click **Launch Game** again. D2RMate reuses a matching client. Battle.net may restart or ask you to verify a switch. If D2R hasn’t started after verification, click **Launch Game** again.
3. **Select the main card again.** Choose **Primary only** under **Run counter** and click **Start counter**. If it’s already running, click **Link counter**. Check the linked process ID. Choosing the alt in the dropdown adds a separate timer.

<details>
<summary>Save a launch order with P1, P2 or P3</summary>

Click the pencil beside P1 under **Sequence Presets**. Select the main account and then the alt on the left. Check the order in **Selected Queue** and click **Save & Apply**. Next time, click the play button on P1 and follow the prompts. P2 and P3 can hold other combinations.

If a game is running, cancel and save your progress first. **Auto-Clean & Continue** can close active clients.

</details>

## Compatibility and privacy

- Menus and game OCR support **English, Simplified Chinese and Traditional Chinese**. D2RMate works with the stock UI and common interface and font mods without editing your files.
- I tested character and Herald recognition with samples from 720p to 4K. Keep at least **1280 × 720** of game content visible. Use matching privileges, preferably standard. `PrintWindow` can help with covered windows. Minimizing pauses recognition.
- The counter uses visible text and Windows connection status. It reads no game memory, injects no DLLs and installs no global hooks. Records stay local. The optional launcher doesn’t broadcast inputs or play your character. I can’t guarantee account safety. [Privacy and safety](PRIVACY_AND_SAFETY.md)

## Exit and feedback

- **Keep tracking.** By default, clicking the close button in the top-right corner of the main window sends D2RMate to the system tray.
- **Quit completely.** Right-click the D2RMate tray icon and choose **Quit D2RMate** to save and close both apps. Turn off **Minimize to Tray** in Settings if you want the close button to quit directly.

Tell me the approximate time, window size and whether you took a portal or remade the game. [GitHub Issues](https://github.com/gourmetzzzzzz/D2RMate/issues) · [Gitee Issues](https://gitee.com/gourmetZ/D2RMate/issues)

With the counter running, **Run history → Export diagnostics** saves a local archive. Known paths and email addresses are redacted. Check image crops for names or chat before sharing.

## Buy me a coffee

Every feature is free. If a high rune finally drops and you feel like buying me an iced coffee, thanks! Good luck on the next run.

[Ko-fi](https://ko-fi.com/d2rmate) · [Aifadian](https://ifdian.net/a/D2RMate)　|　[Changelog](CHANGELOG.md)

An independent player project, unaffiliated with Blizzard.
