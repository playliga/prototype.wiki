> [!IMPORTANT]
> Before you begin, ensure you have [SQLite Browser](https://sqlitebrowser.org/) installed on your computer.

It is possible to change team and player names using a visual database editor such as SQLite Browser.

It allows you to customize the "root save" database, which LIGA Esports Manager uses as the foundation for generating new game saves.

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

This will give you a table view of the team's tabular data.

In LIGA Esports Manager, there are 5 divisions that teams are grouped into. The higher a team's prestige, the better. So if you would like to modify just the team names in the Premier division, you would only modify the teams with a prestige level of `4`.

| Division     | Prestige |
| ------------ | -------- |
| Open         | 0        |
| Intermediate | 1        |
| Main         | 2        |
| Advanced     | 3        |
| Premier      | 4        |

Clicking on the "prestige" column sorts the teams from highest to lowest prestige. You can also filter teams by a specific prestige value by entering the desired number in the textbox beneath the column header.

For example, if you'd like to display only the teams in the Premier division, you'd type in `4` in the prestige column filter textbox.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams-filter.png" /> |
| :--------------------------------------------------------------------------------------------------: |

# Player Names

TBD

# Team Logos

TBD
