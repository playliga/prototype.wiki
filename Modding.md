# Modding

> [!IMPORTANT]
> Before starting, make sure to download [SQLite Browser](https://sqlitebrowser.org/).

It is possible to change team and player names, as well as team logos using a visual database editor.

It enables you to modify the "root save" that LIGA Esports Manager uses when creating new saves.

## Creating the Root Save

The first thing to do is to create a copy of the "root save" and place it in the app's `custom` folder.

Run the following in a PowerShell terminal window.

```powershell
cd $env:APPDATA'\LIGA Esports Manager'
mkdir custom\databases
cp databases\save_0.db custom\databases\save_0.db
```

## Team Logos

Launch SQLite Browser and open up the custom root save that you just created.

Once the database loads, click on the "Browse Data" tab and switch to the "Team" table by using the "Table" dropdown.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams.png" /> |
| :-------------------------------------------------------------------------------------------: |

## Team Names

TBD

## Player Names

TBD
