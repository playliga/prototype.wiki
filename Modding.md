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

Once the database loads, click on the "Browse Data" tab and switch to the "Team" table by using the "Table" dropdown.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams.png" /> |
| :-------------------------------------------------------------------------------------------: |

This will give you a table view of the team's table and familiarize yourself with the structure.

Each team belongs to a country which in turn belongs to a continent which in turn belongs to a federation.

In LIGA Esports Manager, there are two main federations which all teams are grouped under:

- Electronic Sports Americas (`id=1`)
- Electronic Sports Europa (`id=2`)

If you'd like to edit just the teams that are under one federation you can run a custom SQL query to do so.

Click on the "Execute SQL" tab right next to the "Browse Data" tab and paste the following query.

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

# Player Names

TBD

# Team Logos

TBD
