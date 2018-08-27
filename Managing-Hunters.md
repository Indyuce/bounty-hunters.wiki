You may use the `HuntManager` class to check what player each player is hunting.\
You can access the class instance using `BountyHunters.getHuntManager()`.
## Checking a player's target
You can use `HuntManager.getHunted`
## Setting a player target
Use the method from the `Bounty` class to add a hunter to a bounty: `Bounty.addHunter(OfflinePlayer)`. If you use `H untManager.setHunting(OfflinePlayer, OfflinePlayer)`, the bounty hunters list will not be updated.
## Clearing a player target
Use the method from the `Bounty` class to remove a hunter from a bounty: `Bounty.removeHunter(OfflinePlayer)`. If you use `HuntManager.stopHunting(OfflinePlayer)`, the bounty hunters list will not be updated.