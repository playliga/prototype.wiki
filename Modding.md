> [!IMPORTANT]
> Before starting, make sure to download [SQLite Browser](https://sqlitebrowser.org/).

It is possible to change team and player names, as well as team logos using a visual database editor.

It enables you to modify the "root save" that LIGA Esports Manager uses when creating new saves.

# Creating the Root Save

The first thing to do is to create a copy of the "root save" and place it in the app's `custom` folder.

Run the following in a PowerShell terminal window.

```powershell
cd $env:APPDATA'\LIGA Esports Manager'
mkdir custom\databases
cp databases\save_0.db custom\databases\save_0.db
```

# Team Names

Launch SQLite Browser and open up the custom root save that you just created.

Once the database loads, click on the "Execute SQL" tab and paste the following query.

```sql
SELECT t.*
FROM Team t
JOIN Country c ON t.countryId = c.id
JOIN Continent co ON c.continentId = co.id
JOIN Federation f on co.federationId = f.id
WHERE f.id = 1;
```

| <img width="100%" height="auto" alt="modding teams sql" src="./assets/modding-teams-sql.png" /> |
| :---------------------------------------------------------------------------------------------: |

This will give you a table view of the team's tabular data.

Each team belongs to a country (`countryId`) which in turn belongs to a continent which in turn belongs to a federation.

In LIGA Esports Manager, there are two main federations which all teams are grouped under:

- Electronic Sports Americas (`id=1`)
- Electronic Sports Europa (`id=2`)

You can edit the query to filter teams by a different federation or even sort the teams by their "prestige" level.

```sql
SELECT t.*
FROM Team t
JOIN Country c ON t.countryId = c.id
JOIN Continent co ON c.continentId = co.id
JOIN Federation f on co.federationId = f.id
WHERE f.id = 1
ORDER BY prestige DESC;
```

The higher a team's prestige, the better. So if you would like to modify just the team names in the Premier division, you would only modify the teams with a prestige level of `4`.

| Division     | Prestige |
| ------------ | -------- |
| Open         | 0        |
| Intermediate | 1        |
| Main         | 2        |
| Advanced     | 3        |
| Premier      | 4        |

# Player Names

TBD

# Team Logos

TBD
