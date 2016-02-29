This plugin is completely managed by commands. Any changes you make to the config.yml at runtime will be overwritten. You may make changes to the config.yml while the plugin is not currently running, but this is discouraged as incorrect settings are not caught by the plugin and may cause ugly things to happen. **I will not give _any_ support if you edited the config.yml manually!**

# Permissions

Currently anyone can create Guard Dogs. The `guarddogs.admin` permission allows you to use the commands listed below. OPs have this permission by default. By default, players with this permission are automatically notified about updates.

# Basic Materials

`/guarddogs materials [create|disable|ignore] [Material]` - set the material used to create or disable Guard Dogs, or have a Guard Dog ignore a player, to the given material. Please use the material names listed [on this page](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) in the "Enum Constant Summary" section.

# Notifications

`/guarddogs [enable|disable] notifyupdates` - choose whether or not players with the `guarddogs.admin` permission should be notified about plugin updates.

# Special Abilities
It is recommended that you first read the [page about special abilities](https://github.com/ArdiMaster/GuardDogs/wiki/Special-Abilities) to get a better understanding of what these options do :) .

## Enabling/Disabling

`/guarddogs [enable|disable] [extradamage|ignitechance|teleport]` - enables or disables the given special ability.

## Setting the maximum

`/guarddogs max extradamage [maximum]` - specifies the _maximum_ amount of extra damage a guard dog is allowed to deal. Counts in half-hearts. Defaults to 2.

`/guarddogs max ignitechance [maximum]` - specifies the _maximum_ chance of igniting an enemy a guard dog is allowed to have. Counts in 10%. Defaults to 6 (= 60%). Maximum obviously is 10 (= 100%).
`/guarddogs max teleport [maximum]` - specifies the _maximum_ amount of times a guard dog is allowed to teleport home when low on health. Defaults to 16.

## Materials

`/guarddogs materials [extradamage|ignitechance|teleport] [Material]` - set the material used for the specified special ability to the given material. Please use the material names listed [on this page](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) in the "Enum Constant Summary" section.