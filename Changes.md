# Real Time Mod - [1.5.0](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/4469562)
### Minecraft 1.19.2
- Port the modification back to 1.19.2 to apply changes in release 1.4.0

# Real Time Mod - [1.4.0](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/4469542)
### Minecraft 1.18.2
- Backport to Forge 1.18.2 to apply fixes to this game version.
- Added a new command for changing season preference.
- Added support for Serene Seasons (For Forge)
  - This is optional and will automatically run when the mod ID is detected.
  - Season cycles are disabled on the first load.
  - Seasons have support for both the north and south hemispheres on earth.
  - This can be changed using the game rule /gamerule isHemissphere [true/false]
  - If the mod is removed the script will no longer run.
  - There will be support for Astronomical, Meteorological, and Solar season systems.
- Added new calendar day event for April Fools (April 1st). Never be fooled again XD
- Updated texture for the calendar to add more detail.
- Removed temperature and weather components.
- Remove player settings.
- Fixed calendar events not showing when the current day is not the event day.
- Ported changes from 1.3.0 to 1.18.2 in this update.

# Real Time Mod - [1.3.0](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/4134914)
### Minecraft 1.19.2
- Added offset support using new Game Rules.
- Full support for minute, hour, day, month and year offsets.
- Replaced 12h clock with 24h clock.
- Prepared workspace for Fabric migration.
- Reworked entire time and date procedures.
- Removed support for overlays due to it being dependent on player-side variables.
- Removed support for per entity temperature conversion due to dependent on player-side variables.

### Notes
- Fabric will come but currently waiting for the next release that will allow support for Global Map and World variables which this mod uses.
- Serene Seasons support will come after the Fabric version is released, the reason being it would be more work to remove it later on when converting the workspace to Fabric.
- 12h clock was also dropped due to offset support having issues with 12h time formats, 24h formats seemed to work way better with no issues while testing.

# Real Time Mod - [1.2.1](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/4085206)
### Minecraft 1.19.2
- Fixed time being shifted 12 hours ahead.

# Real Time Mod - [1.2.0](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/4073747)
### Minecraft 1.19.2
- Ported 1.1.6 (1.18.2) to (1.19.2)

# Real Time Mod - [1.1.6](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/4052465)
### Minecraft 1.18.2
- Ported 1.1.5 (1.16.5) to (1.18.2)
- Fixed issue with time being off between 12 am and 6 am

# Real Time Mod - [1.1.5](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3857371)
### Minecraft 1.16.5
- Added Temperature mechanics for Nether, End, and Surface.
- Added support for both Celsius and Fahrenheit.
- Added a new overlay for viewing information about the weather, temperature, time and date.
- Added new key bind (X) to toggle the information overlay.
- Added new key bind (V) to change personal preference for temperature type.
- Added a new calendar icon (Gold Star) to indicate when the world creation anniversary is (this will be for new saves old saves will be the day you open the world with the new update.)

# Real Time Mod - [1.1.4](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3857370)
### Minecraft 1.18.2
- Added Temperature mechanics for Nether, End, and Surface.
- Added support for both Celsius and Fahrenheit.
- Added a new overlay for viewing information about the weather, temperature, time and date.
- Added new key bind (X) to toggle the information overlay.
- Added new key bind (V) to change personal preference for temperature type.
- Added a new calendar icon (Gold Star) to indicate when the world creation anniversary is (this will be for new saves old saves will be the day you open the world with the new update.)

# Real Time Mod - [1.1.3](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3856056)
### Minecraft 1.16.5
- Ported the mod to Forge 1.16.5 due to popular request.

# Real Time Mod - [1.1.2](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3856053)
### Minecraft 1.18.2
- Ported the mod to Minecraft Forge 1.18.2

# Real Time Mod - [1.1.1](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3573296)
### Minecraft 1.17.1
- Optimized world tick procedures so perform better.

# Real Time Mod - [1.1.0](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3571641)
### Minecraft 1.17.1
- Added Moon phase support.
- A full moon will happen once a month mid-way through.

# Real Time Mod - [1.0.0](https://www.curseforge.com/minecraft/mc-mods/real-time-mod/files/3571640)
### Minecraft 1.17.1
- Added support for time to be the same as the host of the world.
- Added support for a calendar for viewing some other date and time-related things.
- Added time overlay.