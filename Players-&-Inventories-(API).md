# Player Data
## Getting the player data
To access the player data of an online/offline player, use `PlayerData.get(OfflinePlayer)`.
## Getting player data values
`PlayerData.getClaimedBounties()` returns the player's claimed bounties.\
`PlayerData.getSuccessfulBounties()` returns the player's successful bounties.\
`PlayerData.getLevel()` returns the player's level.\
`PlayerData.getQuote()` returns the player's formatted death quote.\
`PlayerData.getTitle()` returns the player's formatted title.\
`PlayerData.getUnlocked()` returns the list of the player's unlocked items.\
\
You can also access the player profile item using `PlayerData.getProfileItem()`, the level progress bar using `PlayerData.getProgressBar()` and the number of bounties needed to level up using `PlayerData.getBountiesNeededToLevelUp()`.\
\
You may check if the player has a title/quote before getting it using `PlayerData.hasQuote()` and `PlayerData.hasTitle()`
## Changing player data values
`PlayerData.setClaimedBounties(Integer)`\
`PlayerData.setSuccessfulBounties(Integer)`\
`PlayerData.setTitle(String)` - be careful, you have to use the title ID as argument (the caps name in levels.yml), and not the name itself\
`PlayerData.setQuote(String)` - be careful, you have to use the quote ID as argument\
`PlayerData.setLevel(Integer)`

`PlayerData.addLevel(Integer)`\
`PlayerData.addClaimedBounties(Integer)`\
`PlayerData.addSuccessfulBounties(Integer)`\
`PlayerData.addUnlocked(String)` unlocks an item. Make sure you use the title/quote ID as argument!
## Manipulating the player level
If you manipulate any value linked to the player level (claimed bounties/level), you might want to update his level. When he is online (only online), you may then use `PlayerData.checkForLevelUp(Player)` (use the online `Player` as argument) to let him earn the latest leveling rewards.
***
# Inventories
## Bounty List
Use `new BountyList(Player, Integer).open()` to open the bounty list inventory for a player at the desired page.
## Hunter Leaderboard
Use `new Leaderboard(Player).open()` to open the hunter leaderboard.