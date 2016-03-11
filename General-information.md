# The history of Factions
## What is Factions?
Factions is a famous guild pvp manager created in early 2011 by the Massivecraft team. See [here](http://massivecraft.com/Factions) for more information.

## What is FactionsOne?
In 2013, the plugin has been recoded from scratch. Factions 2.x was born, which has many changes and more features. Unfortunately, the rewrite caused some side effects as well: Many server owners consider Factions 2.x to be junk crowded and too complex. It depends on another library plugin called mCore and it doesn't work with many different Bukkit versions. Old Factions 1.x was easy to understand, standalone and stable at every finished Bukkit implementation and Minecraft versions from 1.3.2 to 1.8. The UUID update 1.7.6 caused that user data is lost when a player changes his name, but fortunately, drtshock updated Factions 1.6.9.5 to support UUIDs. externo6 applied this update to Factions 1.8.2, which is the last version of Factions 1.x.

When the SpigotMC team updated Bukkit to 1.8.3, they changed the internal position of Google's GSON library. externo6's version hasn't been updated to find it at the new position, so we decided to do that ourselves.

To answer the question: FactionsOne is Factions 1.8.2 with UUID support for CraftBukkit 1.8.3 and higher.

# Compatibility
## Server
Bukkit 1.8.3 and higher. Factions doesn't rely on internals and works stable with many versions. It worked from 1.3.x to 1.8 without changes; SpigotMC's 1.8.3 update was the first one that broke it. FactionsOne is updated and optimized for 1.8.3 and higher.

## Java
Builds are compiled against Java 7.

## UUIDs
Supported, thanks to drtshock and his contributors :)

## Known incompatibilities
Good question. I don't know any. Please contact us, if you find anything.

## Factions data
Data of older Factions versions should be migrated automatically. There's no converter for data of Factions 2.

# Addons
## [FactionChat](http://dev.bukkit.org/bukkit-plugins/factionchat/)

> In the most recent versions of the oh so popular Factions (1.7 and above), you may have noticed that the faction chat feature was removed. Faction chat really comes in handy at times to easily talk with whole groups, whether you're planning with your allies to take down that faction you just hate that or discussing top secret plans with your clan. This plugin is there to fill in that gap and bring back this high demand feature, aiming to replicate what has now been removed from Factions.

> The author of FactionChat is constantly updating to make sure that FactionChat is designed to work without any bugs and function at top-notch performance out-of-the-box.

~James137137, author of FactionChat

As of v1.9.10, FactionChat officially supports FactionsOne.
## [FactionMobs](http://dev.bukkit.org/bukkit-plugins/faction-mobs/)
> Want some guards to defend your territory? Faction Mobs allows you to spawn mobs aligned to your faction! They'll attack enemy players and monsters! You can even order your mobs around. Make them follow you or patrol an area.

~Scyntrus, author of FactionMobs

FactionMobs works fine with Factions 1.8.2 and FactionsOne, even though it does not support it.

## [FactionsLWCBridge](https://www.spigotmc.org/resources/factionslwcbridge.18079//)
> FactionsLWCBridge is an addon for FactionsOne and LWC / EntityLWC. It allows faction leaders to remove and / or bypass all protections in their territory.

~Sataniel, author of FactionsLWCBridge

## [Dynmap-Factions](http://dev.bukkit.org/bukkit-plugins/dynmap-factions/)
> Dynmap-Factions provides a simple way to add visibility of Faction territories on Dynmap's maps. The plugin depends on the presence of both Dynmap and Factions, and interacts directly with the Factions API. Updates to territories are automatically processed (on a settable period - default is once per 5 minutes (300 seconds)). By default, the plugin will be active after simply installing it (by unzipping the distribution into the plugins/ directory and restarting the server).

~mikeprimm, author of Dynmap-Factions

Latest versions of Dynmap-Factions do not support Factions 1.8.2 or FactionsOne, but [this one](http://feuerstern.bplaced.net/files/downloads/dynmap-factions-0.72-14-patched.jar) works fine.

## [FactionsAlias](http://dev.bukkit.org/bukkit-plugins/factionsalias/)
> FactionsAlias add's sub-command aliases to the factions "/f" command without the need of modifying the plugin.

> So the configuration guide shows you an example of making /f power point to /f p (as it was changed in Factions 2.x.

> However, you could also make, for example /f arena point to /warp factions_arena - it's easy!

~MarkehMe, author of FactionsAlias

Should work fine with FactionsOne as it supports v1.8.2.

# [Development builds](http://feuerstern.bplaced.net/repo/io/github/dre2n/factionsone/)