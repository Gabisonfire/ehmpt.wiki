# Basic usage

- First, download the latest EHMPT.zip from https://github.com/Gabisonfire/ehmpt/releases/latest
- Extract the zip file to a folder of yourt choice, should look like this: http://imgur.com/rSiqkbn
- Launch EHMProgressTracker.exe to start the program
- You will see the programs main window: http://imgur.com/QhsBwD8


### Add a player
This is the first step. Click the "Add Player" button, select whether he is a player or a goalie. Fill in the name, date of birth and attributes. Make sure you enter the name properly as the import feature shown later uses it to match the players.
- Ingame Date: This is the date of the game when the snapshot is taken. It will be used to for some calculations between snapshots.

http://imgur.com/he7lK7h


### Add a snapshot
A snapshot is another entry for the tracked player's stats. It is used to check progression. You will see that choosing "Add Snapshot" will lock the player's name and birthdate. You need to select a player first in the treeview.
- Pre-fill using last snapshot: Will use the last snapshot to pre-fill attributes for easier/quicker entry.

http://imgur.com/rZEGCSR

Once saved, the new snapshot is available in the expanded player's treeview: http://imgur.com/KdFDUjr

### Import
You can import the snapshots after a player has been created by using EHMAssistant to create a CSV output.
EHMAssistant: http://www.ehmtheblueline.com/forums/viewtopic.php?f=3&t=13874
With EHM running your game, launch EHMAssitant and go to File -> Options.
In the "Player" tab, you need to select every attributes visible in EHM as the ProgressTracker importer will try to fetch them. If you don't mind, you can just "Select All"

http://imgur.com/BGmTYYe

- Next, click File -> Load Game. This can take a while.
- Once loaded, click the "Players" tab, then "All Players" then "CSV" and save the file somewhere on your pc.

http://imgur.com/M54fJ6S

- Go back to EHMPT and click the "Import" button. You will need to set an Ingame date in the upper right corner.
- Click "Browse" and get the file we saved earlier.
- It should automatically load the matched players form the file.
- Select the players you want to update and click the down arrow button.
- Click "Import" at the bottom.

You should see the new snapshot in the treeview.
http://imgur.com/udXXiEF

If you encounter any error during the import, make sure that the first line in the csv contains all the attributes needed, if not, reimport it from EHMAssistant.
Also make sure that the values are all seperated by a semi-column(;) and not by a comma. This depends usually on your system settings.

### Changing the resolution
- Open the ehmpt.config file with notepad.
- Change the values in (1600 and 900) to fit the size you need.

`<add key="width" value="1600"/>`

`<add key="height" value="900"/>`
