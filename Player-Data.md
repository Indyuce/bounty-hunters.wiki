## Getting the player data
To access the player data of an online/offline player, use `PlayerData.get(OfflinePlayer)`.
## Getting data values
`PlayerData#getInt("claimed-bounties")` returns the player's claimed bounties.\
`PlayerData#getInt("successful-bounties")` returns the player's successful bounties.\
`PlayerData#getInt("level")` returns the player's level.\
`PlayerData#getString("current-quote")` returns the player's current death quote.\
`PlayerData#getString("current-title")` returns the player's current title.\
`PlayerData#getUnlocked()` returns the list of the player's unlocked items.
## Changing data values
The `PlayerData#set(String, Object)` works like the regular `set` method from the `FileConfiguration` class.\
It can be used to set the player's current title, death quote, level, claimed/successful bounties amount.\
\
`PlayerData#addUnlocked(String)` can be used to make a player unlock an item.\
`PlayerData#add(String, Integer)` can be used to add a number to an existing player numeric value. e.g\
* `PlayerData.add("level", 1)` - adds 1 level
* `PlayerData.add("successful-bounties", 3)` - adds 3 successful bounties
* `PlayerData.add("claimed-bounties", 10)` - adds 10 claimed bounties
## Manipulating the levels
If you manipulate any value linked to levels (claimed bounties/level), you'll have to use the `PlayerData.updateLevel(Player)` method to make the player earn the latest leveling rewards.\
The player has to be online for that, this is why this method requires a `Player` and not an `OfflinePlayer`.