[English](README.md) · [简体中文](README.zh-CN.md)　|　[GitHub downloads](https://github.com/gourmetzzzzzz/D2RMate/releases) · [Gitee downloads](https://gitee.com/gourmetZ/D2RMate/releases)

![D2RMate](docs/assets/banner.png)

# D2RMate — Your Passive D2R Farming Mate

**Built by a D2R player, for D2R players.** I wanted a little counter I could start once, tuck into a corner and forget about for the rest of the night. A dozen Andy runs later, I want to know how much of that time I actually spent in the Catacombs and how much I spent rearranging my stash. So I wrote one.

![Dashboard with the run counter](docs/assets/hero.png)

## Seven things I use it for

**1. Keeping my runs local.** The counter reads what's on screen and a few details Windows exposes, such as connection state. It never reads game memory, injects code or installs global hooks. Recognition and records stay on your PC. I use it myself, but nobody can promise an account is immune to penalties. [Here’s how it works](PRIVACY_AND_SAFETY.md).

**2. Losing count on purpose.** Start a game and the timer starts. Leave and the run goes in the book. A town-only game under 15 seconds stays in the log and drops out of pace calculations. You get separate town and field times, plus peak player count while farming. If you join a public game halfway through, click the PP badge to correct the count.

**3. Checking how often I saw a 5★ Herald.** Turn on tracking to count spawn notices. The name above a monster’s health bar helps check the tier. One small card shows the total, the average per run and all five tiers. It counts spawns. A kill is a different question. Pending checks clear between games.

![Herald tiers, peak player count and run splits](docs/assets/herald-stats.png)

**4. Leaving my BO barb in town.** The optional launcher has account cards and three launch presets. Clients can share the same game files. Pick a primary window and give a second client its own timer if you like. There’s no input broadcasting or automated gameplay. Running one account? Skip the launcher setup.

For same-desktop accounts, sign in to each one through Battle.net first. Use its option to stay signed in if you like. Launch Game reuses a matching client or starts the official launcher. Switching accounts may reopen Battle.net. If it asks you to verify, finish there. The Battle.net-only button leaves the game closed.

**5. Playing in a window that fits my desk.** The counter supports the stock UI in English, Simplified Chinese and Traditional Chinese, plus common UI and font mods. It bundles no mods and leaves your setup alone. I’ve replayed samples from 720p through 4K, including odd window sizes. If you move the map label or change the font, try a short run first.

**6. Sharing the good nights.** Choose a full panel, a compact bar or text only. Click the 28 × 28 dot to tuck it away or bring it back. Check your OBS preview before you go live. Save a JPG for the current session, a character’s career or your whole roster. Reports start out anonymous. You can include class and level or the full character name. CSV exports contain the individual runs still on disk. Older totals can outlive their detailed rows.

![The dot and all three overlay layouts](docs/assets/overlay-toggle.png)

These layouts were captured at different times. The text-only example sits on the app’s stone background so it’s easier to read.

**7. Calling it a night.** Closing the window keeps the counter running in the tray by default. Choose **Quit D2RMate** to save and exit both, or change the close behavior in Settings. If a run goes missing, export diagnostics locally. Known paths and email addresses are redacted. Check the small image crops before posting to [GitHub Issues](https://github.com/gourmetzzzzzz/D2RMate/issues) or [Gitee Issues](https://gitee.com/gourmetZ/D2RMate/issues). A rough time and window size help me replay what happened.

![Settings and privacy](docs/assets/settings-privacy.png)

## Get started

You’ll need Windows 10 or 11 x64 and Microsoft Edge WebView2. Both the app and game text recognition support **English, Simplified Chinese and Traditional Chinese**.

Find **v1.0.26-beta** on [GitHub Releases](https://github.com/gourmetzzzzzz/D2RMate/releases) or [Gitee Releases](https://gitee.com/gourmetZ/D2RMate/releases). Availability may differ between sites. Save `D2RMate-1.0.26-beta-x64-Setup.exe` and `SHA256SUMS.txt` together. Run this in PowerShell in the download folder. Install after you see `SHA-256 OK`. If the check fails, download both files again.

```powershell
$file = 'D2RMate-1.0.26-beta-x64-Setup.exe'
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash
$expected = (Get-Content -LiteralPath 'SHA256SUMS.txt' -Raw).Trim()
if ($expected -ine "$actual  $file") { throw 'SHA-256 mismatch' }
'SHA-256 OK'
```

Upgrading from 1.0.25? Finish your run, exit both apps and install over the existing copy under the same Windows user. Resetting a session keeps its career totals.

Start the counter and press Tab in game so the area name is visible. Aim for at least 1280 × 720 of game content. Keep the game and counter at the same privilege level where possible, preferably standard. The launcher may request elevation separately. Optional `PrintWindow` capture can help when another window covers the game. If it returns a blank frame, keep the game visible. Recognition pauses when minimized.

[Release notes](CHANGELOG.md) · Independent fan project, unaffiliated with Blizzard.

## Coffee is optional

Everything is free. If the counter earns a spot on your second monitor and a high rune finally drops, you’re welcome to buy me an iced coffee. A full rejuv works too.

[Ko-fi](https://ko-fi.com/d2rmate) · [Aifadian](https://ifdian.net/a/D2RMate)

Good luck on the next run.
