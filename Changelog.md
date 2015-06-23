Changelog:

\+ added

\* improved/fixed

\- removed


2.0 (not released yet):
* + Clocks (see [Signs](http://dev.bukkit.org/bukkit-plugins/wireless-redstone/pages/usage/the-different-kind-of-signs/)) 
* + You can now change the storage type in-game with /wra convert \<type (db or yml)\>
* + Purge command to remove channels that have no signs and remove signs in incorrect worlds or worlds that can't be loaded (/wra purge)
* + Metrics plotter that push the different kind of receivers
* + Backwards compatibility (atleast 1.7 - 1.8)
* + Right click on a WR sign automatically add it to  the config (if it didn't exist)
* + Teleport to a specific WR sign (/wri \<channel\> \<signType\>)
* + The plugin will generate the channel name for you if you put '[auto]' instead of the channel name
* * Duplication bug for receivers that are attached to a wall
* * Crash when converting from YAML to DB storage
* * YAML now saves the delay for delayers and clocks
* * Fixed wipedata for YAML
* * Detector rails now turns on the transmitters

1.9.5:
* + Make it work with spigot/CB 1.8
* + Added more translations
* * Changed the way translation is handled. The files are now inside the jar file
