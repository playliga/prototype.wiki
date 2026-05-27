# FACEIT Client Anti-cheat

The app is not able to launch CS2 properly when the FACEIT anti-cheat client is running due to permission issues.

Please close out the anti-cheat client before attempting to play any matches with the app.

# CS2 Cannot Join Matchmaking

| <img width="100%" height="auto" alt="cs2 vac" src="./assets/troubleshooting-vac.png" /> |
| :-------------------------------------------------------------------------------------: |

This issue is usually caused by quitting out of CS2 before finishing your matches in the app. Since the app was not able to clean up the VPK it generates that contains the custom bot names and difficulties.

The simple fix is to revalidate your files and you'll be able to join matchmaking again.

# CAppSystemDict:Unable to create interface Source2ServerConfig001 from server (Dependency of application)

This is the same issue as [CS2 Cannot Join Matchmaking](#cs2-cannot-join-matchmaking).

The fix is to revalidate your files and you'll be able to join matchmaking again.

# CS2 Missing Bots

| <img width="100%" height="auto" alt="cs2 bots" src="./assets/troubleshooting-bots.png" /> |
| :---------------------------------------------------------------------------------------: |

CS2 is still kind of buggy so a few things may not work correctly.

Occasionally, your matches may be missing bots for which there is a quick workaround.

Open up the dev console (`~`) and type in the following command.

```bash
exec liga-bots
```

# CS2 Ready Up Not Working

If you type `.ready` and the match is not starting, you may need to install [Visual Studio Redistributables](https://aka.ms/vs/17/release/vc_redist.x64.exe).

This is a dependency of [CounterStrikeSharp](https://docs.cssharp.dev/) which is what the app uses to manage the state of the matches.

# CS2 Bots Buying Wrong Weapons

It has been noted that in CS2 the bots, even when they have enough money, do not buy proper weapons
like the m4 or m4a1s. Instead they buy other guns like the famas.

This is a known issue with the game due to the way the loadout system affects bots. So even with the
bot profile explicitly configured with the proper weapon priority, it is still not respected by the
bots.

# CS2 Workshop Maps Broken

If your workshop maps are broken it may be due to the app not properly cleaning up after itself.

You can fix the issue by cleaning out the contents of your `listenserver.cfg` found in `/path/to/Steam/steamapps/common/Counter-Strike Global Offensive/game/csgo/cfg`.

Alternatively, you can run the following command in Powershell, making sure to replace the path with the correct one pointing to your Counter-Strike installation.

```powershell
Clear-Content -Path "C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\listenserver.cfg"
```

# Game Not Detected

The app automatically detects the path to Steam and your installed games as reported by Steam.

However, Steam may not immediately recognize newly installed games. To resolve this, try restarting Steam and then the app.

Alternatively, it's possible to manually specify the path to Steam and your game's library (if it is in another partition) from the app's settings page.

# Game Not Launching

There is an issue with the game plugins not being extracted properly which prevents the app from properly launching your game.

Navigate to the application logs located in `%APPDATA%/LIGA Esports Manager/logs/main.log` and look for these kinds of entries.

```
[warn]  (plugins)  could not process: plugins/cs2/addons/counterstrikesharp/dotnet/shared/Microsoft.AspNetCore.App/8.0.3/Microsoft.AspNetCore.Mvc.Core.dll
[warn]  (plugins)  could not process: plugins/cs2/addons/counterstrikesharp/dotnet/host/fxr/8.0.3/hostfxr.dll
[warn]  (plugins)  could not process: plugins/cs2/addons/counterstrikesharp/plugins/LigaEsportsManager/LigaEsportsManager.deps.json
[warn]  (plugins)  could not process: plugins/cs2/addons/counterstrikesharp/api/runtimes/win/lib/net8.0/System.Diagnostics.EventLog.dll
[warn]  (plugins)  could not process: plugins/cstrike/models/de_tuscan/tuscan_shade1a.mdl
[warn]  (plugins)  could not process: plugins/cstrike/addons/amxmodx/dlls/amxmodx_mm.dll
[warn]  (plugins)  could not process: plugins/czero/addons/amxmodx/dlls/amxmodx_mm.dll
[warn]  (plugins)  could not process: plugins/csgo/addons/sourcemod/translations/da/antiflood.phrases.txt
[warn]  (plugins)  could not process: plugins/csgo/addons/sourcemod/gamedata/core.games/engine.insurgency.txt
[warn]  (plugins)  could not process: plugins/csgo/materials/panorama/images/icons/skillgroups/skillgroup25.svg
[warn]  (plugins)  could not process: plugins/cssource/custom/liga/botprofile.db
[warn]  (plugins)  could not process: plugins/cssource/addons/sourcemod/scripting/funvotes/voteslay.sp
[warn]  (plugins)  could not process: plugins/cssource/cfg/sourcemod/sm_warmode_on.cfg
```

The workaround for this issue is to navigate to `%APPDATA%/LIGA Esports Manager/plugins` and extract the plugins zip into `%APPDATA%/LIGA Esports Manager`.

You can grab the latest plugins zip from [here](https://github.com/playliga/plugins/releases). It is the one named `plugins-<version>.zip`.

> [!IMPORTANT]
> If you have `%APPDATA%/LIGA Esports Manager/plugins/plugins` then that is _incorrect_. It must be extracted into its parent folder, `%APPDATA%/LIGA Esports Manager`.

# Installation has Failed

| <img width="100%" height="auto" alt="cs2 vac" src="./assets/troubleshooting-install.png" /> |
| :-----------------------------------------------------------------------------------------: |

Please try disabling Antivirus software as it may be blocking the application installer from functioning correctly.

Since the app is not signed yet (it's pricey) this may trigger some Antivirus software.

# No Scheduled Matches

In rare cases, starting a new career may result in no scheduled matches.

Unfortunately, the only workaround is to delete the career and start a new one.

# Windows 11 Insider Preview

There are known issues launching Counter-Strike from within the app on this version of Windows.

Due to this compatibility issue, this Windows version is not supported.

# Counter-Strike Game Session Error: Could not find log file

| <img width="100%" height="auto" alt="logs001" src="./assets/troubleshooting-logs.png" /> |
| :--------------------------------------------------------------------------------------: |

After launching Counter-Strike, the app will wait for the game to create a new log file.

Usually, this happens in under a minute but if you are sporadically running into this error you can try increasing the "Game Launch Timeout" option in the app settings (`Ctrl+,`).

| <img width="100%" height="auto" alt="logs002" src="./assets/troubleshooting-logs-setting.png" /> |
| :----------------------------------------------------------------------------------------------: |

If you continue running into this issue, double check that Counter-Strike is creating a log file as expected. For example, this is how CS2's log folder structure should look like.

```
steamapps/
├─ common/
│  ├─ Counter-Strike Global Offensive/
│  │  ├─ game/
│  │  │  ├─ csgo/
│  │  │  │  ├─ logs/
│  │  │  │  │  ├─ 2025_11_25_120302.log
```

Lastly, please ensure that the following cvars are not being overridden in your configuration either via `autoexec.cfg` or command-line arguments.

- `log on`
- `sv_logsdir logs`
- `sv_logfile 1`
- `sv_logflush 1`
- `sv_log_onefile 0`
- `mp_logdetail 3`

# CSGO Black Screen Then Crash

> [!IMPORTANT]
> If you did not have developer console enabled in settings prior to your game breaking, you will also need to add `-console` to your game launch options from the application settings.

If you are experiencing issues with CS:GO where it launches with a black screen and then suddenly closes try the following workaround.

1. Open `/path/to/Steam/steamapps/common/Counter-Strike Global Offensive/csgo/panorama` in file explorer.

2. Rename the `videos` folder to `videos.bak`.

# Bot Prefix in Scoreboard

There is a localization issue where the app will fail to patch the scoreboard and remove the `BOT` prefix from the bot names.

If you are running into this you can do the following to patch it yourself:

1. Open `/path/to/Steam/steamapps/common/Counter-Strike Global Offensive/csgo/resource/csgo_<language>.txt` in notepad.

2. Locate `SFUI_bot_decorated_name` and change `"BOT %s1"` to `"%s1"`.

3. Locate `SFUI_scoreboard_lbl_bot` and change its value to `"5"`.

4. Save your changes and exit.

# Application Downgrades

If you notice that your application has downgraded, the auto-updater tool that the app uses my be picking the wrong version.

1. Close the application.

2. Open `%LOCALAPPDATA%\liga`.

3. Delete all older version folders as shown below.

| <img width="100%" height="auto" alt="versions" src="./assets/troubleshooting-versions.png" /> |
| :-------------------------------------------------------------------------------------------: |
