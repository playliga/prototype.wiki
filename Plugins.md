# Overview

LIGA Esports Manager uses the concept of [plugins](https://github.com/playliga/plugins) which are AMX Mod X and SourceMod plugins that help the app manage the state of the match.

In addition to the match management plugins written specifically for the app, it can also use other plugins such as [CSGOBetterBots](https://github.com/manicogaming/CSGOBetterBots) which drastically improve bot behaviors for CS:GO.

## CSGO Better Bots

> [!IMPORTANT]
> Please do not replace the `botprofile.db` in the app's plugins folder. As this is a special file the app uses to dynamically add the bots with the correct names and difficulties as reflected in the app.

Currently, the app ships with a forked version of [CSGOBetterBots](https://github.com/manicogaming/CSGOBetterBots) but if you would like to use the _full_ version with all the bells and whistles, read on.

Each plugin listed below should be placed in:

```
%APPDATA%/LIGA Esports Manager/plugins/csgo
```

- [hallucinogenic/MatchMaking-Ranks-By-Points](https://github.com/hallucinogenic/MatchMaking-Ranks-By-Points)
- [RankMe Kento Edition](https://forums.alliedmods.net/showthread.php?p=2467665)
- [SteamID Converter](https://forums.alliedmods.net/showthread.php?t=333459)
- [REST in Pawn](https://github.com/ErikMinekus/sm-ripext/releases/)
