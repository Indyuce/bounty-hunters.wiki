## Getting the player data
To access the player data of an online/offline player, use `PlayerData.get(OfflinePlayer)`.
## Getting data values
`PlayerData#getClaimedBounties()` returns the player's claimed bounties.\
`PlayerData#getSuccessfulBounties()` returns the player's successful bounties.\
`PlayerData#getLevel()` returns the player's level.\
`PlayerData#getQuote()` returns the player's current death quote.\
`PlayerData#getTitle()` returns the player's current title.\
`PlayerData#getUnlocked()` returns the list of the player's unlocked items.
## Changing data values
The `PlayerData` class also has the same corresponding setters and adders for these values.
## Manipulating the levels
If you manipulate any value linked to levels (claimed bounties/level), you'll have to use the `PlayerData.updateLevel(Player)` method to make the player earn the latest leveling rewards.\
The player has to be online for that since he'll be sent messages of his newest rewards.