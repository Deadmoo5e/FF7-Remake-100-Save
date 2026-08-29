Create folders if needed. Files should be extracted into following user directory with correct Steam ID

C:\Users\YOUR_WINDOWS_USERNAME\Documents\My Games\FINAL FANTASY VII REMAKE\Steam\YOURSTEAMID

or use following PowerShell command with proper SteamID in "YOURSTEAMID" <br>
New-Item -ItemType Directory -Path "C:\Users\$env:USERNAME\Documents\My Games\FINAL FANTASY VII REMAKE\Steam\YOURSTEAMID" -Force

If you need more help look at https://steamcommunity.com/sharedfiles/filedetails/?id=3413106886
