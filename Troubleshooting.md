# FACEIT Client Anti-cheat

The app is not able to launch CS2 properly when the FACEIT anti-cheat client is running due to permission issues.

Please close out the anti-cheat client before attempting to play any matches with the app.

# CS2 Cannot Join Matchmaking

| <img width="100%" height="auto" alt="cs2 vac" src="./assets/troubleshooting-vac.png" /> |
| :-------------------------------------------------------------------------------------: |

This issue is usually caused by quitting out of CS2 before finishing your matches in the app. Since the app was not able to clean up the VPK it generates that contains the custom bot names and difficulties.

The simple fix is to revalidate your files and you'll be able to join matchmaking again.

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

# Game Not Detected

The app automatically detects the path to Steam and your installed games as reported by Steam.

However, Steam may not immediately recognize newly installed games. To resolve this, try restarting Steam and then the app.

Alternatively, it's possible to manually specify the path to Steam and your game's library (if it is in another partition) from the app's settings page.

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
