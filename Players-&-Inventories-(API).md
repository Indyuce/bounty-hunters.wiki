# Player Data
## Getting the player data
To access the player data of an online/offline player, use `PlayerData.get(OfflinePlayer)`.
## Getting player data values
`daa.getClaimedBounties()` returns the player's claimed bounties.\
`data.getSuccessfulBounties()` returns the player's successful bounties.\
`data.getLevel()` returns the player's level.\
`data.getQuote()` returns the player's formatted death quote.\
`data.getTitle()` returns the player's formatted title.\
`data.getUnlocked()` returns the list of the player's unlocked items.\
\
You can also access the player profile item using `data.getProfileItem()`, the level progress bar using `data.getProgressBar()` and the number of bounties needed to level up using `data.getBountiesNeededToLevelUp()`.\
\
You may check if the player has a title/quote before getting it using `data.hasQuote()` and `data.hasTitle()`
## Changing player data values
`data.setClaimedBounties(Integer)`\
`data.setSuccessfulBounties(Integer)`\
`data.setTitle(String)` - be careful, you have to use the title ID as argument (the caps name in levels.yml), and not the name itself\
`data.setQuote(String)` - be careful, you have to use the quote ID as argument\
`data.setLevel(Integer)`

`data.addLevel(Integer)`\
`data.addClaimedBounties(Integer)`\
`data.addSuccessfulBounties(Integer)`\
`data.addUnlocked(String)` unlocks an item. Make sure you use the title/quote ID as argument!
## Manipulating the player level
If you manipulate any value linked to the player level (claimed bounties/level), you might want to update his level. When he is online (only online), you may then use `data.checkForLevelUp(Player)` (use the online `Player` as argument) to let him earn the latest leveling rewards.
***
# Inventories
## Bounty List
Use `new BountyList(Player, Integer).open()` to open the bounty list inventory for a player at the desired page.
## Hunter Leaderboard
Use `new Leaderboard(Player).open()` to open the hunter leaderboard.