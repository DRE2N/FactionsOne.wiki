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

# Checking for Factions version
To provide the best compatibility, FactionsOne tries to keep everything exactly like in the original Factions 1.8.2. If you need to check if the Factions version is FactionsOne, check for the final strings of the Patch class (as of v1.2):

`com.massivecraft.factions.Patch.NAME`

="FactionsOne".

`com.massivecraft.factions.Patch.VERSION`

=The FactionsOne version, e.g. "1.2".

`com.massivecraft.factions.Patch.MAINTAINER`

=My name: "Sataniel".

`com.massivecraft.factions.Patch.AUTHORS`

=The authors who created Factions and updated it to support UUIDs.

# Repo

```
        <dependency>
            <groupId>io.github.dre2n</groupId>
            <artifactId>factionsone</artifactId>
            <version>1.3-SNAPSHOT</version>
        </dependency>
...
        <repository>
            <id>dre2n-repo</id>
            <url>http://feuerstern.bplaced.net/repo/</url>
        </repository>
```