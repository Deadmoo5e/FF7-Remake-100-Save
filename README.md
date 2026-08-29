Create folders if needed. Files should be extracted into following user directory with correct Steam ID

<code>C:\Users\YOUR_WINDOWS_USERNAME\Documents\My Games\FINAL FANTASY VII REMAKE\Steam\YOURSTEAMID</code>

or use following PowerShell command with proper SteamID in "YOURSTEAMID" <br>
<code>New-Item -ItemType Directory -Path "C:\Users\$env:USERNAME\Documents\My Games\FINAL FANTASY VII REMAKE\Steam\YOURSTEAMID" -Force</code>

If you need more help look at https://steamcommunity.com/sharedfiles/filedetails/?id=3413106886
