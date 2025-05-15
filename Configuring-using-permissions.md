As of Villager In A Bukkit 1.2.0 the config options `villager`, `zombie-villager`, `wandering-trader`, `disable-bucket-use-on-disable` and `harm-reputation` have all been deprecated and will be removed in a future update. They are being replaced with permissions instead. Please switch ASAP.

It is recommended to use [LuckPerms](https://luckperms.net/) to configure the plugin with.

`villager` has been replaced with the permission `villagerinabucket.villager.pickup` which is given to all players by default.

`zombie-villager` has been replaced with the permission `villagerinabucket.zombie-villager.pickup` which is given to all players by default.

`wandering-trader` has been replaced with the permission `villagerinabucket.wandering_trader.pickup` which is given to all players by default.

`disable-bucket-use-on-disable` has been replaced with `villagerinabucket.<entity>.place`. The permission lets you place the "X In A Bucket" items when given to a player, which is given to all players by default. Disable the permission through a permission plugin to stop players being able to place them.

`harm-reputation` has been replaced by `villagerinabucket.harm-reputation` and is disabled by default.

## Why?

This allows better configuration of the options, permission plugins such as LuckPerms allows per world configuration and per rank instead of the plugins old "global only" options.