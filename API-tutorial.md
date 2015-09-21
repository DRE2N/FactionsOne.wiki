# Faction and FPlayer
## Get a player as an FPlayer
`FPlayers.i.get(Player)`

Players in a faction have their own instance of FPlayer, players without a faction do not have one.

## Get a Faction
`Factions.i.get(FPlayer)`

`Factions.i.getByTag(String)`

Similarly to getting the FPlayer, you can get a faction using the Factions class. You can get it e.g. by an FPlayer or by the faction tag.

# Events
The API of Factions provides many events for addons to hook into them. Have a look at them in the [JavaDoc](http://feuerstern.bplaced.net/javadocs/f1/com/massivecraft/factions/event/package-summary.html).