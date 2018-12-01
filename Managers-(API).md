# Managing Bounties
You may use the `BountyManager` class to register/unregister bounties or to simply check existing bounties. You can access the class instance using`BountyHunters.getBountyManager()`
## Creating & registering a bounty
To create a bounty, you have to use the `Bounty` constructor.\
`Bounty bounty = new Bounty(creator, target, reward)`
* creator - OfflinePlayer
* target - OfflinePlayer
* reward - Double

To register the bounty, use `Bounty.register()`. It'll trigger the **BountyCreateEvent**.\
_Do not use `BountyManager.registerBounty(Bounty)`, this method does **not** trigger the event._
## Unregistering a bounty
To unregister a bounty, you need to use `Bounty#unregister()`.\
_Do not use `BountyManager.unregisterBounty(Bounty)`, this method does **not** clear the bounty hunters list._
## Getting the list of active bounties
Use `BountyManager.getBounties()` to get a collection of all active bounties.\
You can translate it to an array list using `new ArrayList<Bounty>(BountyManager.getBounties())`
## Getting a bounty
You can use `BountyManager.getBounty(OfflinePlayer)` to get the bounty on a player.\
You will first have to check if there is any bounty on the player using `BountyManager.hasBounty(OfflinePlayer)` because the `getBounty` method will throw an error if the player does **not** have any bounty on him.\
***
# Managing Hunters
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
Data about hunters is stored twice in BountyHunters. If you don't use the methods from the `Bounty` class, you'll most likely only update one part of the data stored in BH, so make sure you use the methods from that class.\
Overall, the `HuntManager` class should be used for getters and the `Bounty` class for adders and setters.