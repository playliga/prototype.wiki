# Overview

> [!IMPORTANT]
> When installing any plugin, do not replace the `botprofile.db` in the app's plugins folder. This is a special file the app uses to dynamically add the bots with the correct names and difficulties as reflected in the app.

LIGA Esports Manager uses the concept of [plugins](https://github.com/playliga/plugins) which are AMX Mod X and SourceMod plugins that help the app manage the state of the match.

As long as a plugin doesn't explicitly conflict with the app's own match management plugin, it should be installable like any other AMX Mod X or SourceMod plugin.

# CSGO Better Bots

Currently, the app ships with a forked version of [CSGOBetterBots](https://github.com/manicogaming/CSGOBetterBots) but if you would like to use the _full_ version with all the bells and whistles, read on.

Each plugin listed below should be placed in:

```
%APPDATA%/LIGA Esports Manager/plugins/csgo
```

- [hallucinogenic/MatchMaking-Ranks-By-Points](https://github.com/hallucinogenic/MatchMaking-Ranks-By-Points)
- [RankMe Kento Edition](https://forums.alliedmods.net/showthread.php?p=2467665)
- [SteamID Converter](https://forums.alliedmods.net/showthread.php?t=333459)
- [REST in Pawn](https://github.com/ErikMinekus/sm-ripext/releases/)

# CS2 Bot Improver

> [!NOTE]
> Integration with this plugin is still in-progress so some unexpected errors or behaviors may be observed.

| <img width="100%" height="auto" alt="logs001" src="./assets/plugins-cs2-bot-improver.png" /> |
| :------------------------------------------------------------------------------------------: |

Another great initiative that drastically improves bot behaviors for CS2 is [CS2-Bot-Improver](https://github.com/ed0ard/CS2-Bot-Improver).

This is a plugin for [CounterStrikeSharp](https://docs.cssharp.dev/) which is server side modding framework for CS2, much like SourceMod for `CSGO` and `CS:S`.

1. Download the latest [CS2-Bot-Improver release](https://github.com/ed0ard/CS2-Bot-Improver/releases/latest/download/CS2BotImprover.zip).

2. Extract _only_ the `addons` folder into `%APPDATA%/LIGA Esports Manager/plugins/cs2`.

3. Make sure to click **Skip these files** when prompted.

4. Navigate to `%APPDATA%/LIGA Esports Manager/plugins/cs2/addons/counterstrikesharp/plugins`.

5. Rename `BotRandomizer` to `BotRandomizer_disabled`.
