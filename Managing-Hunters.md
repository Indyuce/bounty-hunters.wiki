You may use the `HuntManager` class to check what player each player is hunting.\
You can access the class instance using `BountyHunters.getHuntManager()`.
## Checking a player's target
First make sure the player is targeting someone using `HuntManager.isHunting(OfflinePlayer)` which returns true if the player targets someone. You can then use `HuntManager.getHunted(OfflinePlayer)` which returns the player's target.
## Setting a player's target
Use the method from the `Bounty` class to add a hunter to a bounty: `Bounty.addHunter(OfflinePlayer)`. If you use `HuntManager.setHunting(OfflinePlayer, OfflinePlayer)`, the bounty hunters list will not be updated.
## Clearing a player's target
Use the method from the `Bounty` class to remove a hunter from a bounty: `Bounty.removeHunter(OfflinePlayer)`. If you use `HuntManager.stopHunting(OfflinePlayer)`, the bounty hunters list will not be updated.\
\
\
\
Data about hunters is stored twice in BountyHunters. In order to edit the data at the same time at these two locations, you need to use the methods from the `Bounty` class.\
Hunters are stored both in a **list** in every `Bounty` instance, and in an **map** in the `HuntManager` class. This allows to instantly return the hunter data when using both `Bounty.getHunters()` and `HuntManager.getHunted(OfflinePlayer)`.\
\
\
\
Aside from that, restarting your server will reset **all the data about hunters**, which means players will lose their targets (they can always target them again in the bounty list menu).